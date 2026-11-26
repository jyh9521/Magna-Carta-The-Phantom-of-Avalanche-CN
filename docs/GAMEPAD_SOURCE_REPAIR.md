# 手柄开场跳过与普通菜单焦点源路径修正

> [!NOTE]
> 探索模式下 A/X 按键映射的后续演进见 [GAMEPAD_WORLD_ACTIONS.md](GAMEPAD_WORLD_ACTIONS.md) 与 [GAMEPAD_USABILITY.md](GAMEPAD_USABILITY.md)。

## 1. 开场跳过路径修正

- 目标 `MCAlpha.dll` SHA-256：`5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`（REA 证据位于 `runtime/maintenance/input-skip/`）。
- 原标题更新 `0x520b71a6` 在 `0x520b71cc` 调用输入更新（返回 `0x520b71d1`，栈帧 `ebp-38` 为标题场景 `this`，虚表 `0x520c22f0`），随后检测新按下的 **Esc（`0x1b`）** 并设置 `scene+64`，`0x520b7571` 在 Logo 状态 `1` 与片头状态 `3` 据此结束播放。
- 旧实现注入 Space 导致无法跳过（夹具复现失败：`logo skip uses source Esc not Space through IAT bridge`）。修复后 A 键在状态 `1/3` 注入 Esc，准备态 `0/2` 与过渡态不注入，交互态 `4/8` 保持点击（`WORLD_GAMEPAD_FIXTURE` 27 项通过）。

## 2. 普通 GUI 方向导航分类修正

- 普通 GUI 虚表 `0x520bec88` 与标题 GUI `0x520c2340` 的 `+c8/+cc/+d0/+d4` 指向基类事件转发函数 `0x52055f0a/55f23/55f3c/55f55`，而非空方法 `55b97/55b8c/55b81/55ba2`。旧 `defaultArrows` 仅识别空方法组，误将普通菜单归为自定义方向控件而跳过焦点收集。
- 修复后同时识别基类转发组与空函数组（旧代码复现失败：`first downward focus and original dispatcher return`，修复后 16 项通过；源码回滚恢复 23/16 项旧行为）。
- 实机入口 `runtime/Play-gamepad.cmd`（模块 `runtime/modules/input-diagnostics.dll`）：验证 Logo/开场跳过、主菜单与游戏内菜单导航及键鼠接管。
