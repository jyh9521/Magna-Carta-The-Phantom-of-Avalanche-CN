# 无边框失焦自动最小化候选（FocusGuard）

> [!NOTE]
> 后续会话 `session-20261012-134848-617` 确认 `FocusGuard` 正常安装并命中抑制，但切出后仍无法切回（退出码 `1`）。单独抑制 `WM_KILLFOCUS` 最小化不足以解决问题，下一轮保留本候选并联合调整 DirectDraw 激活通知配置，详见 [ACTIVATION_CANDIDATE.md](ACTIVATION_CANDIDATE.md)。

## 1. 失败现场与静态定位

- **失败记录**：会话 `session-20261012-131317-425`（PID `26368`，未更新驱动 + DDrawCompat `standard`）运行正常，但 `Alt+Tab` 切出后无法切回（退出码 `1`）。55 个窗口采样显示初始无边框窗口覆盖 `2880×1800`（DPI `192`），原窗口 `HWND 0x3a1aa0` 自约 `13.11` 秒起持续最小化（客户区 `0×0`）直至结束。
- **静态分支**：`MCAlpha.dll`（SHA-256 `79e4c3d6af4afb2b75367a2b26fd8450ad25fa9f738612ea96809e312d33cb6f`，`SizeOfImage 0x10b000`）窗口过程 RVA `0xbea8` 将 `WM_KILLFOCUS`（`8`）路由至 `0xbf3d`、`WM_ACTIVATEAPP`（`0x1c`）路由至 `0xbf83`。`0xbf3d` 在全局字段 RVA `0xf1b40 == 1` 时，于 `0xbf46` 压入 `SW_MINIMIZE`（`6`）并经 IAT `0xbd420` 调用 `ShowWindow`（返回地址 `0xbf54`）。为保持单变量对照，本轮暂不修改 [DDrawCompat AltTabFix](https://github.com/narzoul/DDrawCompat/wiki/Configuration#alttabfix)。

## 2. 候选实现

- **开关与范围**：默认关闭，仅在传入 `--focus-guard` / `-FocusGuard` 时启用；仅替换 `MCAlpha` 进程内 `ShowWindow` IAT 槽，不修改磁盘文件、系统库或窗口过程。
- **精确拦截条件**：仅当返回地址为 `MCAlpha+0xbf54`、命令为 `SW_MINIMIZE` 且目标窗口属当前进程时抑制调用，按 `ShowWindow` 语义返回窗口先前可见性；其他调用原样转发，不抢焦点也不发送按键。
- **版本守卫**：启动前锁定 EXE、`MCAlpha`、未更新 `AsrD3DDrv`、DDrawCompat DLL 与 `standard` 配置哈希（与 `TextureLifetime` 互斥）；日志输出 `FOCUS_GUARD_READY` 与 `FOCUS_MINIMIZE_SUPPRESSED`，退出时恢复原槽。

## 3. 测试与入口

```powershell
& tools/launch_workspace.ps1 -Workspace build/runtime/window-game -CaptureException -FocusGuard -ObserverPython <Python路径>
```

本地提供 `LaunchBorderlessTrial.cmd`（开启 `FocusGuard`）、`LaunchBorderlessBaseline.cmd`（对照关闭）与 `LaunchUnpatchedDriver.cmd`（无层基线）。离线验证通过 69 项单元测试、8 项注册表隔离测试、异常采集回归及隐藏窗口/合成 PE 回归。
