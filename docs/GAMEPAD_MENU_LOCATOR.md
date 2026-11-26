# 菜单可见定位指针（2026-10-14）

> [!NOTE]
> **2026-10-15 边界更正**：下文早期验证实际挂在原生位置与矩阵准备槽，尚未涵盖独立绘制槽与游戏原生隐藏状态；后续原始指令回放与绘制槽修正详见 [GAMEPAD_NATIVE_CURSOR_PATH.md](GAMEPAD_NATIVE_CURSOR_PATH.md) 与 [GAMEPAD_CURSOR_RENDER_BOUNDARY.md](GAMEPAD_CURSOR_RENDER_BOUNDARY.md)。

## 1. 策略调整与实现

此前手柄接管后全面隐藏原生光标，导致菜单中缺乏清晰焦点提示。本轮调整策略：

- **菜单中恢复原生定位指针**：直接复用 `f2388` 光标对象原生绘制，位置即 `f20b0/f20a8` 对应的 A 确认命中点；探索场景继续按手柄/鼠标所有权隐藏与恢复，保留原游戏自身的隐藏条件。
- **状态记录**：在键盘轮询时记录 `cursorMenu = !worldScope`（避免绘制阶段读取已在 `finally` 复位的 `thread_local worldScope`），`modernGamepadCursorHidden` 返回 `cursorHidden && !cursorMenu`。

## 2. 验证与实机核对

- 旧源码配合新回归失败：`FAIL menu must expose its exact native click position instead of hiding all focus feedback`（退出 `1`）。修改后光标回放 114 项、方向独占 44 项与 Python 完整 459 项均通过；独立源码回滚恢复 112 项旧行为。
- 实机测试 `runtime/Play-gamepad.cmd`（仅更新 `input-diagnostics.dll`）：确认主菜单与状态页定位指针可见且与 A 确认命中一致，探索中手柄隐藏、动鼠标恢复，且右侧菜单与中央绿色箭头互不联动。
