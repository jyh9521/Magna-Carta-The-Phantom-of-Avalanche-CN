# 虚拟光标写入与真实鼠标优先级

## 1. 问题复现

菜单输入每轮都会比对当前与上次的引擎鼠标坐标，一旦变化便暂停手柄方向导航直至回中。旧实现未记录手柄自身写入的坐标，导致 `modernGamepadFocusCursor()` 或右摇杆提交虚拟光标后，下一轮被误判为真实鼠标移动，从而阻断连续导航或连续移动。

在标题→输入→实际 IAT 桥接夹具中按住十字键 Down（焦点由 `(400, 300)` 移至 `(400, 420)`）再轮询，旧代码复现失败：`FAIL controller focus write must not masquerade as physical mouse movement`。

## 2. 修复实现与离线验证

- 新增统一接口 `writeControllerCursor()`：仅在手柄实际提交整数坐标时同步更新导航鼠标坐标基线与 `Cursor::acknowledgeWrite()`，方向焦点与右摇杆共用该路径；确认操作不清除真实鼠标接管状态。
- 外部真实鼠标写入的新坐标仍立即暂停导航与右摇杆所有权，持续偏转无法抢回，须回中后再接管；不调用 `SetCursorPos` 或 `SendInput`，仅操作游戏虚拟光标字段。
- **验证结果**：51 项输入/移动综合夹具（连续 5 次通过）、15 项独立光标夹具、20 项 UI 夹具、229 项动作夹具与 437 项 Python 检查全部通过；独立源码回滚恢复 43/10 项旧行为，证据保存于 `runtime/maintenance/gamepad-cursor-ownership/VERIFICATION.txt`。

## 3. 实机验收要点

使用 `runtime/Play-gamepad.cmd` 测试：主菜单长按十字键/左摇杆应持续逐项切换；右摇杆应连续移动光标；偏转期间移动实体鼠标应立即接管，回中后再推恢复手柄控制；确认 A/B 及游戏内菜单正常后再测 `runtime/Play-motion-gamepad.cmd`。
