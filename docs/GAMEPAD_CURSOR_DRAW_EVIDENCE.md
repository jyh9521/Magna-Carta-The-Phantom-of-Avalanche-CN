# 光标绘制入口的只读诊断（2026-10-15）

## 1. 背景与观测字段

此前输入日志中的 `cursor_hidden=0` 仅表示手柄模块未主动隐藏指针，不足以判断原生光标对象是否自行隐藏或是否进入精灵绘制槽。本轮在 `f2388` 光标对象的 `be380 → 48774` 实际绘制入口补充只读日志 `INPUT_CURSOR_DRAW`：

- `decision=skip/original`：手柄模块跳过提交或调用原生绘制。
- `x/y`：原生点击全局坐标；`sprite_x/sprite_y`：对象本地浮点位置（非有限值仅在日志中规范为 `0`，不改原对象）。
- `native_block/native_order`：对象 `+114/+118` 原值；`native_blocked` 按原生 `38a2f` 非零条件计算。
- `observation=draw_entry pixels=not_observed`：仅记录到达绘制入口的状态，不代表像素输出验收。

相同状态自动去重，每次实际安装最多输出 64 条状态记录与 1 次 `INPUT_CURSOR_TRACE_LIMIT`（幂等安装不重置预算，独立于原有 256 条菜单事件预算），写入 `runtime/cache/profile.log`。

## 2. 回归与排查指南

旧源码配合新断言失败：`FAIL cursor decision evidence must distinguish actual draw entry from input readiness`。新夹具验证跳过/原生分支、去重、忽略无关精灵、原对象不变与 64 条上限，未改动任何手柄映射、焦点规则或绘制决定。

使用 `runtime/Play-gamepad.cmd` 复现后，按 `runtime/cache/profile.log` 分流定位：

1. 无 `INPUT_CURSOR_DRAW` 记录 → 排查原生遍历是否进入该绘制槽。
2. `decision=original native_blocked=1` → 排查原生显示状态来源。
3. `decision=original native_blocked=0` → 核对坐标准备、纹理与图形提交。
