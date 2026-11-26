# 手柄菜单焦点与真实鼠标轮询（2026-10-14）

## 1. 原生轮询顺序

- 目标 `MCAlpha.dll` SHA-256：`5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`。
- REA 静态分析（`ev_cd397357c48ad4e2d4c8d4eb83acc3fe3c0a6455558c66b64699cf2193018969`、`ev_76a523e74635d64f08dfa2e8a505268b96c7d40eefd9627441d1a60c016fb3eb`、`ev_fc1e48d8db90daa7664817b6151611d13a456e68c944692d6af2702d82c12b8e`、`ev_ac68d97e8ab3a3f51a415655e08a628dd51182a0353fa1f3328067351ccdb622`）：
  - `02f95` 先调 `02dad`（`GetCursorPos` + `ScreenToClient` 写入 `f20b0/f20a8`），再 `GetKeyboardState` 更新 `f1c9c` 按键计数。
  - `557ee` 子优先分发鼠标事件（`1 → +188`、`>0 → +18c`、`0 → +190`、`-1 → +194`），`55984` 经 `02e02` 命中测试。

## 2. 缺陷修复与验证

- **根因**：此前把手柄写入的虚拟光标当作下一次真实鼠标基线，每帧真实 `GetCursorPos` 刷新后会立刻抹掉手柄焦点（新集成夹具复现旧代码失败：`FAIL native physical mouse polling must not erase controller menu focus`）。
- **修复**：真实鼠标基线仅随实际 OS 采样更新，虚拟光标写入不再调用 `acknowledgeWrite` 或 `SetCursorPos`，从而使手柄焦点与 A 按下/松开坐标跨真实轮询保持，同时真实鼠标移动仍立即接管。
- **回归结果**：集成 53 项、光标 15 项与 GUI 32 项全部通过（源码回滚恢复 51/15 项）。本轮仅修复菜单轮询，60 FPS 骨骼抽动另行追踪；实机入口为 `runtime/Play-gamepad.cmd` 与 `runtime/Play-motion-gamepad.cmd`。
