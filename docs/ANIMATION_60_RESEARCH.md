# 人物动作 60 FPS 首轮调查

> [!NOTE]
> 本文保留 2026-10-13 首轮研究及骨骼局部姿态插值候选记录；后续共享相位、世界变换与摄像机插值进展见 [共享相位动作阶段](ANIMATION_60_COMPLETION.md) 与 [队列世界修正](MOTION_QUEUED_WORLD_REPAIR.md)。

2026-10-13 玩家反馈：帧率监控已达 60 FPS，但人物动作观感仍接近 30 FPS。本轮定位到原因并完成骨骼局部姿态插值候选及离线夹具验证。

## 1. 目标版本与静态证据

- `build/disc-gate-game/MCAlpha.dll`：SHA-256 `5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`（基址 `0x52000000`，下文 RVA 均相对模块基址）。
- REA/Ghidra 计时器证据：`build/advanced-display-evidence/paused-mcalpha-snapshot.json`（`ev_6f06f3157fb7476b9f2e096d31bc3327d407df22676a9a5b70424ef98e9da4f3`）。
- Capstone 5.0.7 指令证据：`build/advanced-display-repair-evidence/animation-static.json`（由 `inspect_animation_static.py` 校验全文件 SHA 后只读解码四个函数）。
- `Asura` `MakeAbsoluteMatrix`（RVA `44f0d`，`ev_e533b891ab95926b916f933578c62d29aa489852b7383415d21003c083205cf8`）：仅做父矩阵相乘及骨骼子树递归。

## 2. 结论与调用链分析

### 已验证：首轮 60Hz 呈现补丁未提升动作更新频率

首轮 `advanced_display.cpp` 解除了计时器等待分支，但保留 33 ms 固定逻辑回调并在驱动层按 60Hz 限速呈现，未对姿态或摄像机做插值，因此 60 次呈现会重复显示约 30 次动作状态。

### 高置信推断：动作推进与事件强耦合（RVA `0x3ea50`）

| 字段 / 位置 | 静态行为 |
| --- | --- |
| `this+0x38` | 当前 action 指针 |
| `this+0x40` | 当前整数帧 |
| `action+8` | `framepersample`（源断言字符串确认） |
| `this+0x4e` | 当前帧除以采样间隔的商（16 位字段） |
| `action+0x20` | 采样帧事件链（当前帧余数为 0 时触发事件） |
| RVA `0x3eb59` | 将当前帧保存至 `this+0x44` |
| RVA `0x3eb65` | 当前帧加 1 并回写 `this+0x40` |

该函数同时驱动事件派发与循环状态，直接将 33 ms 改为 16 ms 或按呈现频率调用会导致动作与事件倍速，不可取。

### 高置信推断：骨骼渲染已有关键帧插值，但相位为整数（RVA `0x3b0c0`）

骨骼绘制函数 RVA `0x3b0c0`（虚表静态引用位于 RVA `0xbd9f8`）：

- 将首参整数帧对动作总长 `object->action+4` 求余，再对 `action+8` 求商/余写入 `object+0xf8` 与 `object+0xfc`。
- 余数为 0 时直接复制 64 字节局部骨骼矩阵；非 0 时调用 `ASRQuatErp1` / `ASRQuatErp2`，插值分子在 RVA `0x3b34b` 读取整数余数（`fild dword ptr [eax+0xfc]`）。
- 局部骨骼矩阵数组位于 `object+0x8c`，骨骼数取自动画资源 `+0x14`，在 RVA `0x3b7e3` 附近传入 `MakeAbsoluteMatrix`。
- 角色绘制 RVA `0x3f00d` 在 `0x3f05b` 读取 `this+0x44` 整数帧，并经 RVA `0x3f06d` 调用骨骼观察对象虚表 `+4`（指向 `0x5203b0c0`），调用链闭合。

## 3. 本轮骨骼局部姿态插值候选

补充 REA 静态证据：骨骼渲染 `ev_ba778b5a7bfbfc3380d19d326da11eccb3b30907ac6e32a5eb45c4e2c7c67c54`、角色绘制 `ev_d792a7dd30a58b301dcdfbd41b4bc179253acbf3f30b1dc30764b60868aee8fc`、动作 tick `ev_2efa186ec4077038ddac7a6610d12bc96e5656e9152f8d6044395ff607790a79`。

- **实现（`src/runtime/motion60.cpp`）**：在骨骼 Render 虚表槽 RVA `0xbd9f8` 建立当前对象与整数帧 TLS 上下文，仅在 `MakeAbsoluteMatrix` 导入返回点 RVA `0x3b801` 介入（原签名 `void __cdecl(Bone*, unsigned rootIndex, Matrix* inOutPose, Matrix* parent)`，源调用传 `rootIndex=0, parent=null`）。
- **缓存与插值**：按对象、action、骨骼树、局部姿态数组、骨骼数与整数帧维护 `previous/current`（最多 128 对象、每对象最多 512 骨骼）；整数帧推进后在约 33 ms 内以最短弧四元数 NLERP 插值旋转、线性插值位移；首帧、动作切换、跳帧、超过 250 ms 停顿或非刚体/镜像/非有限矩阵时重置或保持原值。
- **状态恢复**：先计算未修改的原生绝对矩阵作为恢复基线，再以插值局部姿态调用同一原函数，绘制结束及 SEH `__finally` 精确恢复原生绝对矩阵，确保逻辑与物理不受污染。
- **原生夹具**：`motion60_fixture` 27 项检查全部通过，覆盖半步骨骼姿态、旋转中间态、SEH 恢复、重复安装/移除与源字节漂移拒绝。

## 4. 边界与后续验收

- 本轮仅覆盖骨骼局部姿态插值（增加约 33 ms 视觉延迟），世界位移、朝向与摄像机尚未插值，因此暂不称为全游戏真 60 FPS。
- 实机验收需在同存档固定视角录制至少 2 秒行走/待机对比视频，确认逐帧新增中间姿态，且路径耗时、攻击事件、动作切换、循环末帧、暂停、读档与切场景均无异常。
