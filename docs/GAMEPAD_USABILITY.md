# 手柄指针切换、菜单精度与原生空格映射（2026-10-14）

> [!NOTE]
> 后续两项策略修订已覆盖下文部分规则：菜单中现恢复显示原生定位指针（见 [GAMEPAD_MENU_LOCATOR.md](GAMEPAD_MENU_LOCATOR.md)），菜单摇杆已支持强反向直接翻转与轴释放换轴（见 [GAMEPAD_STICK_REVERSAL.md](GAMEPAD_STICK_REVERSAL.md)）。

## 1. 光标隐藏切换（初版）

- 目标 `MCAlpha.dll` SHA-256：`5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`。
- 原生 `606eb` 读取 `02e02` 坐标、`4d480` 定位当前 `f2388` 光标并调用 `be374+18 → 38c24`（`be38c` 槽，首 9 字节 `55 8b ec 83 ec 08 89 4d f8`；REA 证据：`ev_cc2bc5536abd0dc84a565039a9742b353846b6db3399b6d8ef500158dbeb4f3d`、`ev_115c3e0384f5e7034515f43a5b989553f9c145ccc31aa87937b680c70ef88530`、`ev_51e571a28805897c3ee902281411c2cbac7a536aad9d63180864c7d8579270a1`、`ev_a6e9f25554db22c818e94473e12cdf3d45c2abdb8dc17b4160e3f6e41ce6a599`、`ev_b44020af212490d6fabba2563aed7e48e875ebc610ed7eb08e4cd71e4c12d89e`）。
- 手柄接管时过滤当前 `f2388` 光标，真实鼠标移动/点击/滚轮立即恢复原生绘制并释放虚拟坐标所有权，不修改 `ShowCursor` 或系统指针，保留原场景 `d9c3c` 隐藏标志。

## 2. 菜单导航精度与 X 键原生空格映射

- **菜单精度**：修复 `chooseFocus` 在无同轴目标时跨行乱跳（旧代码失败 `UI_FOCUS FAIL check=5`），环绕仅限请求轴反向端；`MenuDirection` 采用 19000 触发 / 11000 释放阈值与 400 ms 首次延迟 / 150 ms 重复间隔，十字键优先并抵消反向输入。
- **X 键映射原生 Space**：修复探索未绑定、菜单误映左键（旧代码失败 `FAIL X must map original Space for interaction and dialogue`）；X 按住合并 `VK_SPACE` 高位（`02f95` 证据 `ev_4272971f1246dd45b88d5a7751c4157da433c272ee8cfce6562c2dedcd614de6`），用于 NPC 交互与对话推进，A 键保留探索交互且在 X 按住时不重复触发。

## 3. 离线验证与实机核对

世界 112 项、GUI 35 项、焦点 12 项与 Python 完整 457 项通过（源码回滚恢复 92/32/10 项）。实机使用 `runtime/Play-gamepad.cmd` 与 `runtime/Play-motion-gamepad.cmd` 核对指针切换、菜单精度、A/B/Start/X 与鼠标接管。
