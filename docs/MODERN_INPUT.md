# 现代输入：首轮 XInput 候选（已由原生移动候选取代）

> [!NOTE]
> 2026-10-13 首轮实测反馈“摇杆仍为坦克操作、按键不便”，本候选已归档为历史记录；2026-10-14 恢复开发的镜头相对移动、虚拟指针与 GUI 导航候选见 [XINPUT_NATIVE_CANDIDATE.md](XINPUT_NATIVE_CANDIDATE.md)（正式 v1.0 中手柄研究功能已整体归档）。

## 1. 原生输入边界（REA 静态分析）

目标原版 `MCAlpha.dll`（SHA-256 `79e4c3d6af4afb2b75367a2b26fd8450ad25fa9f738612ea96809e312d33cb6f`）：

- `0x52002f95`：读取鼠标坐标后经 IAT `0x520bd3dc`（返回 `0x52002fd5`）调用 `GetKeyboardState` 写入 256 字节表 `0x520f1b94`，按高位维护每键按下计数与释放态。
- `0x52002d10`：独立 `GetAsyncKeyState` 查询；`0x52002dad`：`GetCursorPos` + 按全屏标志决定 `ScreenToClient`；`0x520019ea`：返回主窗口句柄 `0x520f1b44`；`0x5200bea8`：窗口过程（含 `WM_KILLFOCUS` 最小化与 `WM_MOUSEMOVE` 隐藏光标）。

## 2. 首轮实现与离线验证

- `modern_input` 为与平台解耦的状态机（摇杆 16000 进入 / 10000 退出滞回阈值，启用/切窗/换设备需先回中）；`modern_gamepad` 通过进程内 `GetKeyboardState` IAT 适配将方向映射至方向键、A 映射 Space、B 映射 Esc（延迟加载 XInput，默认关闭，`--modern-input` 启用；参考 [Microsoft XInput 文档](https://learn.microsoft.com/en-us/windows/win32/xinput/getting-started-with-xinput) 与 [SDL3 Gamepad 文档](https://wiki.libsdl.org/SDL3/CategoryGamepad)）。
- 构建与验证命令：

```powershell
cmake --build NATIVE_BUILD --config Release --target modern_input_probe modern_gamepad_fixture workspace_profile workspace_launcher
NATIVE_BUILD/Release/modern_input_probe.exe --fixture
NATIVE_BUILD/Release/modern_gamepad_fixture.exe
NATIVE_BUILD/Release/modern_input_probe.exe --snapshot
python -m unittest discover -s tests
```

纯状态机枚举全部 65,536 轴值与 65,536 按钮掩码，IAT 桩验证安装、失焦回中、断线与精确恢复。
