# 实机反馈修正：动作过渡历史与菜单结构（2026-10-14）

## 1. 首轮实机反馈汇总

| 模块 | 首轮反馈 | 状态 |
| --- | --- | --- |
| 完整动作 60 FPS | 模型存在抽搐（60Hz 呈现不等同于 60Hz 逻辑） | 未通过，待本轮复验 |
| Xbox 手柄 | 探索移动通过；菜单导航与 A/X 语义异常 | 部分未通过 |
| 增强配置工具 | 确认可用 | 通过 |
| 纹理生命周期 | 属资源管理候选，非画质增强，无实机崩溃修复证据 | 待定 |
| 环绕视角 | 画面视角通过；旋转后移动方向未跟随 | 部分未通过 |
| 区域地图 | 近乎空白、实用性不足 | 未通过 |
| 标题界面 | 背景与宽屏通过；按钮默认亮度偏高、悬停区分弱 | 待修正 |

## 2. 本轮定位与修复

### 动作过渡历史防重复推进

- **根因（`MCAlpha.dll` SHA-256 `5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`）**：REA/Ghidra 确认 `3b0c0`（`ev_80a717cc5415cd7ba940a922e9878f4a96e0b02d1018d83405679a767e51c35e`）在过渡分支读取并每次渲染前写回对象 `+f0` 的局部骨骼历史；60Hz 下同一 33 ms 逻辑 tick 连续绘制两次会令过渡历史提前推进（新夹具复现旧代码报错：`FAIL same logic tick cannot advance original transition history`）。
- **修复**：缓存每个逻辑 tick 起始时的输入历史，同 tick 重绘复用该输入，下一逻辑 tick 正常推进；按对象、action、历史缓冲、骨骼数与计时器 generation/tick 隔离（上限 128 对象、512 骨骼），不加速逻辑、碰撞、事件或音频。

### GUI 矩形链表容器偏移纠正

- **根因**：此前误将 `GUI+f8`（链表容器头）当成首节点；核对命中函数 `4e686`（`ev_4258c8e1a3e5b351a18c10dc5a737aa3629e01804a313eef47c6500b8a0875c4`）、`02014`、`01ced` 与 `55134` 确认首节点位于容器 `+8`（即 `GUI+100`），子控件首指针 `+18`，兄弟 `next` `+10`。
- **修复**：更正链表遍历入口并同步更新带非零计数的容器夹具（16 项通过）；同时新增每秒一次的 `INPUT_FRAME` 日志辅助排查。A/X 语义、取消绑定与开场跳过仍留待后续轮次修复。

## 3. 构建、共享入口与复验

```powershell
cmake --build build/advanced-display-native --config Release --target workspace_profile motion60_fixture gamepad_ui_fixture
python tools/prepare_feedback_trial.py --workspace build/configurable-modern-game --native build/advanced-display-native/Release --output build/feedback-repair-runtime
```

复用已验证配置副本数据，提供三个独立对照入口（均位于 `build/feedback-repair-runtime/`）：

- `Play-motion-repair.cmd`：仅启用动作过渡历史修正（手柄关闭）。
- `Play-menu-repair.cmd`：仅启用菜单方向导航修正（动作插值关闭）。
- `Play-baseline.cmd`：两项均关闭的基线对照。

复验重点：对照 `baseline` 与 `motion-repair` 观察待机、起步/停步、走跑切换与连续转身是否消除抽搐；用 `menu-repair` 仅验收主菜单/游戏内菜单方向导航循环与禁用项跳过。此外，历史清理脚本保存在 `build/project-cleanup-evidence/Cleanup.cmd` 供人工确认后清理旧完整测试副本。
