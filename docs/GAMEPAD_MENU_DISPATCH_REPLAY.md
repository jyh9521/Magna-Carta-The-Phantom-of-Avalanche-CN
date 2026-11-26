# A 键原生菜单事件整链受控回放（2026-10-14）

> [!NOTE]
> 后续已扩展至标题 listener 请求级契约（含原生 ID、`listener+24` 转发与 release-only 触发），详见 [GAMEPAD_TITLE_LISTENER_CONTRACT.md](GAMEPAD_TITLE_LISTENER_CONTRACT.md)。

## 1. 原生输入与鼠标分发链

- 目标 `MCAlpha.dll` SHA-256：`5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`。
- `02f95` 先读取真实鼠标，再调用 `GetKeyboardState` 将 256 个按键转为状态计数；`557ee` 按子优先分发：键 1 首按（`== 1`）调 `+188`（`5641e`，发事件 `3b`）、持续（`> 0`）调 `+18c`（`56437`，发 `39`）、空闲（`== 0`）调 `+190`（`56450`，发 `3a`）、松开（`== -1`）调 `+194`（`56469`，发 `3c`）；`03099` 检查 `0`、`030cf` 检查 `-1`。
- REA 证据：`ev_662e4fce197820f3401e314d5ba73c2606e51ddc0143975d9c80bd58f1339c72`、`ev_b0bc73849e1e036505b80928e80bcd073ad5b195dbc1ddbae8a91bf318287a08`、`ev_87b63eac5074096683f4f93f5b98809bebfc6cae43d9b8582a9091df0d7b9c6a`、`ev_25c927a34b67fd888afa6b82835f9645ccdef7b3d10613aebb9d978760e6ae04`、`ev_84e7976a0d201f0b3e59627384f2d85a59b3c699949d43cf0e0c0294e29fd5bd`、`ev_c4af5009c08f239874f99d17dfeed10822863658993b6900ffa716d905ce7759`。

## 2. 整链回放与复现命令

`world_gamepad_fixture` 串联真实鼠标恢复 → 生产 XInput IAT 桥 → 生产方向焦点钩子 → 原生键计数 → 子优先鼠标命中 → 虚表回调（完整检查由 53 增至 61 项，记录首按 3 次、松开 3 次、持续 4 次）。历史旧源码重编失败：`FAIL A must reach selected native button first-press callback after physical poll`；当前源码及 452 项 Python 测试通过，独立回滚恢复 53 项基准。

```powershell
build/native/Release/world_gamepad_fixture.exe --menu-dispatch-only
python -m unittest discover -s tests -p test_gamepad_menu_dispatch.py
```

实机仍使用 `runtime/Play-gamepad.cmd` 验证主菜单与游戏内菜单的方向/A/B 及真实鼠标接管。
