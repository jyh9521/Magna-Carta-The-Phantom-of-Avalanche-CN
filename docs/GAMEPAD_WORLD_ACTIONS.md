# 探索交互与鼠标移动分离

> [!NOTE]
> 后续已将 X 键统一映射为原生空格（用于 NPC 交互与对话推进），详见 [GAMEPAD_USABILITY.md](GAMEPAD_USABILITY.md)；下文“探索 X 未绑定”为本阶段历史状态。

## 1. 原生路径分析

- 目标 `MCAlpha.dll` SHA-256：`5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`。
- 原生 `0x5206e6d8` 接收世界场景 `this`、发送者 GUI（ID 须为 `0x42`、探索态 `+190 == 1`）与事件编号，事件 `0x11` 仅在 `scene+15b8` 存在邻近交互提示时置 `+15bc` 请求。
- 全局注入 Space 易被其他 GUI 消费，而 X 映射左键会触发 `0x5206e8da`/`6e8fa` 的鼠标定向移动。

## 2. 修复与验证

- 探索模式下 A 键不再注入全局 Space，改为按下沿触发一次性交互请求：在原世界 tick 结束后复核探索可控条件与 GUI ID，直接调用 `0x5206e6d8`（入口字节守卫 `55 8b ec 83 ec 08 89 4d fc`）发送事件 `0x11`，保留原生邻近门槛；空地或长按不重复触发，原键盘 Space 与菜单 A/开场 A 保持不变。
- 旧代码配合新测试失败：`exploration A dispatches interaction without injecting menu Space`；修改后 35 项世界手柄夹具通过（独立回滚恢复 27 项）。实机入口为 `runtime/Play-gamepad.cmd`。
