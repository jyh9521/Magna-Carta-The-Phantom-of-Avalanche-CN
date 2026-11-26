# 手柄入口的输入修订一致性（2026-10-15）

## 1. 问题与修正

共享运行包中 `gamepad` 与 `motion-gamepad` 使用最新的 `input-diagnostics` 模块，但 `camera-gamepad` 与 `maps-gamepad` 此前仍绑定历史 `camera`/`maps` DLL，缺少后续的方向独占与光标绘制槽修正。

打包器现改为：当显式提供 `input-diagnostics` 时，将四个手柄入口统一绑定至该模块（该 shim 内置受环境变量控制的相机与地图观察器，各配方保留独立开关）；无手柄入口继续使用既有已验收模块。

## 2. 验证与实机核对

- 新回归在原打包器失败于 `camera-gamepad`，修复后 5 项打包测试通过（源码回滚重现失败）；四个入口均通过 `Start.ps1 -Recipe NAME -VerifyOnly` 预检，证据位于 `runtime/maintenance/gamepad-entry-consistency/VERIFICATION.txt`。
- 实机依次测试 `Play-gamepad.cmd` 及按需测试 `Play-motion-gamepad.cmd`、`Play-camera-gamepad.cmd`、`Play-maps-gamepad.cmd`，若指针异常则留存 `runtime/cache/profile.log` 结合 `INPUT_CURSOR_DRAW` 与 `INPUT_UI_FOCUS` 进一步定位。
