# 菜单选择与确认输入的事件日志（2026-10-15）

> [!NOTE]
> 光标实际绘制入口与原生隐藏状态现另有独立的 64 状态有界预算，详见 [GAMEPAD_CURSOR_DRAW_EVIDENCE.md](GAMEPAD_CURSOR_DRAW_EVIDENCE.md)。

## 1. 新增只读事件

本轮不改动焦点算法、方向归属、摇杆阈值或按键映射，仅经既有 trace 回调向 `runtime/cache/profile.log` 追加两类事件（每次实际安装合计上限 256 条，满额后发一次 `INPUT_UI_TRACE_LIMIT`）：

- `INPUT_UI_FOCUS`：记录每次成功虚拟选项移动的 `serial`、`root_class/root_id`、`target_class/target_id`、起止坐标与命中矩形（类地址为 `MCAlpha` RVA，`observation=virtual_selection`）。
- `INPUT_UI_CLICK`：合并输入左/右键计数为 `1` 或 `-1` 时，在键盘分发作用域内、原鼠标分发前记录根类/ID、坐标与计数（`phase=before_mouse source=merged_input`）。

## 2. 离线回归与使用

- 旧源码配合新断言失败：`FAIL selected target identity and native coordinates must be observable, not only first-use readiness`（退出 `1`）。修正后 GUI 夹具 48 项（含连续 300 次选择限额校验）、世界夹具 120 项及 Python 完整 461 项均通过；独立两文件回滚恢复 44 项原行为。
- 实机继续使用 `runtime/Play-gamepad.cmd`（仅更新 `input-diagnostics.dll`）：正常操作后如遇菜单定位异常，直接结合本地 `runtime/cache/profile.log` 排查。
