# 手柄导航：非活动 GUI 子节点不遮蔽父按钮

## 1. 原生分发顺序与缺陷复现

- 目标 `MCAlpha.dll` SHA-256：`5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`。
- 原生 `55134` 先逐个分发子 GUI（返回 `1` 即停），否则检查自身 `vtable+1d0 → 565d2`（经 `567ed` 读 `+160`、`4d3a0` 读 `+e8`）。注意无 `listener` 的活动子 GUI 仍可能消费输入并返回 `1`（`566cb` 仅在有 listener 时转发）。
- REA 证据：`ev_2235540c5ccbe8a18cb39bf80f9edaaaae19cb9a1d964c585e9bc3843fe3831d`（`55134`）、`ev_eb4998222866a6f376edd2ce1e5de8f2ee5120042493a6a17c58441fd10c0d76`（资格槽）、`ev_6a600210f52b842f9e1176a43939ed3a7c1672bfbb1b1f6fcd5f79ccf18a345f`（`565d2`）、`ev_098cd18a3d21893a2dcdd01781e9fa5ef1e373af057295661a9a21e5aa0a5ac9`（资格字段）、`ev_7c5ab776c8815c194a388c16cef06a9223080bd5b71e41f7867dd106cc4477e3`（listener 转发）。
- **旧缺陷**：方向焦点收集器只要看到任意已知 GUI 子节点就排除父按钮，即便该子节点 `+160 == 0` 或 `+e8 == 0` 处于非活动装饰状态（旧代码复现失败：`FAIL decorative GUI child cannot hide actionable parent button`）。

## 2. 修复与验证

- 递归收集改为返回子树是否存在满足活动条件的 GUI：仅当存在活动子节点（含无 listener 的活动子 GUI）时排除父按钮，隐藏或禁用的装饰子节点不再遮蔽父按钮。
- 20 项原生 UI 夹具与 437 项 Python 检查通过；独立源码回滚恢复 16 项旧行为，证据位于 `runtime/maintenance/gamepad-decoration/VERIFICATION.txt`。
- 实机测试 `runtime/Play-gamepad.cmd`（主菜单、状态/保存/读取/音频页往返，留意图文按钮是否漏选），通过后再测 `runtime/Play-motion-gamepad.cmd`。
