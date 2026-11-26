# 实际 ANI 资源覆盖与稳定反射/仿射骨骼插值

## 1. 原生 ANI 读取布局与全量审计

- 目标 `MCAlpha.dll` SHA-256：`5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`。
- REA 通过 `Ainim\\%04d.ani` 引用 `2c947` 定位加载器 `2c88a`（`ev_96d77695975230f2874fe05b26f633380fe88d4f370ab3273c9f3d50047a252b`）：先读 5 个 `u32`，再逐骨骼读取 `(samples+1)` 个 64 字节矩阵及变长子引用。首矩阵用于构造逆绑定矩阵并依行列式选择原生插值方法；首字仅读入局部变量，不臆断为文件版本号。
- 只读工具 `tools/audit_bone_animation.py` 严格校验 1,818 份实际 `.ani` 文件的长度、计数、有限数、子引用范围与完整消费（允许原文件 `0xcccccccc`），扫描前后所有文件 SHA-256 一致。

### 非首矩阵采样统计（初轮 Python 审计）

> [!NOTE]
> 下列类别存在重叠，不可直接相加；该统计为离线序列化采样覆盖，不等同于运行时屏幕帧统计。

| 分类 | 数量 |
| --- | ---: |
| 采样矩阵总数 | 2,600,174 |
| 原 proper near-rigid 条件通过 | 2,281,614 |
| 反射矩阵 | 189,551 |
| 可经固定反射轴归一化的 near-rigid 矩阵 | 173,147 |
| 缩放/剪切超出原容差 | 142,329 |
| 绝对行列式接近零（后证实多为均匀小尺度） | 270 |
| 非仿射 | 0 |

例如 `0002.ani` 含 6,048 个动态矩阵，其中 630 个为反射矩阵，说明反射不仅出现在绑定姿态中。

## 2. 稳定反射骨骼插值

- **问题复现**：旧版 `blend()` 仅接受正行列式 near-rigid 矩阵，遇到反射骨骼直接输出最新 30Hz 姿态，与其余已插值骨骼相位错位。旧代码回归失败：`FAIL stable mirrored bone rotates and translates at midpoint instead of 30Hz passthrough` 及 `FAIL real reflected bone hook must interpolate rather than present latest30Hz pose`。
- **修复**：当相邻两帧同为 near-rigid 反射时，两端右乘固定 X 轴反射因子转为 proper 矩阵插值，再还原反射因子（不改变两端相对旋转）；端点逐字节保持，绘制后恢复原生姿态。相机与世界轨迹的 `rigid()` 守卫保持不变，诊断 `unsupported` 改为使用 `poseInterpolatable`。
- **离线验证**：265 项数学检查（覆盖 61 相位、三种反射轴与相机守卫）及 231 项真实骨骼钩子夹具全部通过；独立源码回滚恢复 152/229 项旧行为。

## 3. 伸缩/剪切骨骼极分解分支（2026-10-14）

- **问题复现**：旧数学分支遇到超出原容差的仿射姿态仍旁路输出最新 30Hz 帧（回归报错：`FAIL scaled sheared bone reaches midpoint rather than latest native frame`）。
- **修复**：骨骼分支改用双精度幅值归一化 scaled Newton 极分解（最多 32 步），将 proper 旋转与伸缩/剪切分离后分别插值并重组，配合固定公共反射因子保留负手性。条件数估计超过 `1e6`、归一化行列式 `<= 1e-14`、不收敛、非有限或非仿射仍安全旁路；相机与世界 `TransformTrack` 的 rigid 守卫与原生逻辑计时保持不变。
- **生产代码全量 ANI 遍历（`bone_pose_audit`）**：
  - 1,818 份实际 ANI 校验通过，输入文件 SHA-256 无变化，离线遍历耗时约 4.9 秒。
  - 非首矩阵 `2,600,174` 个：旧 near-rigid + 固定反射资格为 `2,454,761`，新极分解资格覆盖全部 `2,600,174` 个（此前 270 个“绝对行列式接近零”项在相对尺度/条件数检查下均通过，并非真实奇异）。
  - 相邻非首矩阵对 `2,528,835` 个：其中反射符号变化 `12` 对继续安全旁路，不穿越奇异几何；其余中间输出全部有限。
- **回归结果**：1,503 项数学检查、233 项骨骼钩子检查及 451 项 Python 测试全部通过；独立源码回滚可恢复旧行为（注意复制源码后须刷新时间戳或干净重编，避免 MSBuild 复用旧夹具）。

## 4. 复现命令与实机验收入口

```powershell
python tools/audit_bone_animation.py --source runtime/data/AINIM --output runtime/maintenance/animation-audit/ani-report.json
python -m unittest discover -s tests -p test_bone_animation_audit.py
build/native/Release/bone_pose_audit.exe runtime/data/AINIM
```

实机测试使用 `runtime/Play-motion.cmd` 或 `runtime/Play-motion-gamepad.cmd`（对比 `runtime/Play-baseline.cmd`）：同存档待机 30 秒，测试走动、转身、停止、动作切换与换区，观察四肢与衣摆表现，正常退出后留存 `runtime/cache/profile.log`。离线资源遍历与夹具通过不等同于实机画面验收。
