# Xbox 标题确认的监听器契约回放（2026-10-14）

本轮不改动活动运行模块与配置，仅补充标题菜单的请求级监听器契约回放证据。

## 1. 原生标题监听器行为（已验证）

- 目标 `MCAlpha.dll` SHA-256：`5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`。
- `566cb` 从 `widget+17c` 取 `listener`，经 `02c01` 调 `listener vtable+24(sender, event, 0, 0)`（`ev_fd5a3a44ffa43749002317aab916f1fa3dfb8fc1a8d67772ffd708adff4f2fc5`、`ev_b158e8b60729290ddb2f83837b0b685ebf9cffb3bb06685d312c2551b2ae5c62`）。
- 按钮 `bee80` 的 `+188`（`56aac`）发首按事件 `3b`，`+194`（`56ac7`）发**松开事件 `3c`**（`ev_83d2569c621e6fadb9447cfedf04e314c665e162085284d261164aa554bf7ae1`、`ev_a4c946e1fd91c550ca1d9584a65c339419e18f0823d0693c2a0a880626a7ce4f`）。
- 标题 GUI `c2340` 的 `vtable+24` 为 `b7ceb`（`GUI+1a8` 为标题场景，要求 `scene+70 > 3`），**仅在松开事件 `3c` 响应四个 ID**：`16c` 开始 → 请求 `6`、`16d` 读取 → `7`、`16e` 继续 → `9`、`16f` 退出 → `11`（`ev_6afc626504fcaaf42f1d6e232f3a9d73a9ac08e2feb1b5d0818b8f35acea4a20`）；随后进入 `b874a`（`ev_e05cb6b37b850754bb4e22bedc60db14c180478152ab14114996a8c64ec77104`）。

## 2. 回放增强与验证结果

旧夹具仅统计通用按钮回调（新增请求级断言报错：`FAIL A release must reach source-shaped title listener commands not only a generic button callback`）。扩展后按原生类地址、四个 ID 与 `+17c → vtable+24` 转发构建自有 listener（标记 `transition_executor=not_run`）：验证首按/持续不触发、释放准确触发对应请求、禁用项与 `phase 1` 拒绝、鼠标接管继续项；菜单回放由 51 增至 59 项，完整回放由 61 增至 69 项，独立源码回滚恢复 51 项基准。实机测试需在 `runtime/Play-gamepad.cmd` 中完整按下并松开 A 键核对四项标题功能。
