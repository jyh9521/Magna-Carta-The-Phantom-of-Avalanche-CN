# DirectDraw 激活路径对照

> [!NOTE]
> 后续会话 `session-20261012-135617-225`（退出码 `0`）已通过首轮焦点切换验收：实机连续切换四五次正常，日志核实 `activation` 配置与五次 `FocusGuard` 抑制。旧失败记录保留如下；后续独立渲染缩放实验见 [独立渲染尺寸对照](RENDER_SCALE_TRIAL.md)。

## 1. 上一轮确认的失败

会话 `session-20261012-134848-617`（PID `15744`）记录到 `FOCUS_GUARD_READY` 与一次 `FOCUS_MINIMIZE_SUPPRESSED`，但实机仍表现为切出后无法切回。40 个采样中，约 `10.032` 秒起原窗口 `HWND 0x90ffe` 持续最小化（客户区 `0×0`），最终退出码 `1`。

该结果排除了“候选未生效”的可能，同时说明仅抑制 `MCAlpha` 已知的 `SW_MINIMIZE` 调用不足以解决问题。其他最小化来源尚未捕获实时调用栈，不直接断定具体模块。

## 2. 上游源码依据

核对 `narzoul/DDrawCompat` 固定 commit `2c9a07fdf9308e2b0b117886a7e363b149ee1bc7` 的 [DDraw/DirectDraw.cpp](https://github.com/narzoul/DDrawCompat/blob/2c9a07fdf9308e2b0b117886a7e363b149ee1bc7/DDrawCompat/DDraw/DirectDraw.cpp)：

- `handleActivateApp` 在 `AltTabFix=off` 时会调用系统 DirectDraw 原窗口过程。
- `noactivateapp` 分支绕过该激活处理、保留资源，并接管窗口显示与焦点管理。
- `Config/Settings/AltTabFix.h` 明确参数 `PassToApp` 取值范围为 `0..1`。
- [官方配置说明](https://github.com/narzoul/DDrawCompat/wiki/Configuration#alttabfix) 指出 `noactivateapp(0)` 不向 DirectDraw 与应用转发激活通知，可能影响失焦暂停与后台声音。

## 3. 单变量调整

保留上一轮未更新驱动、同一版 DDrawCompat、`FocusGuard`、异常采集与观察器，仅新增一行配置：

```ini
AltTabFix = noactivateapp(0)
```

- `graphics_compat.py` 的 `activation` 配置由 `standard` 原四项加此行组成，SHA-256 为 `9e9c39e6f51eee015fb90533fa67cd4bd66e076908c1a12ff15f70b28a1ead31`。
- 启动器 `FocusGuard` 仅白名单放行 `standard` 与 `activation` 两个固定配置哈希，不放宽未知配置；正常未更新驱动副本保持无层状态。

```powershell
python tools/graphics_compat.py select-profile --workspace build/runtime/window-game --driver-version unpatched --profile activation
python tools/graphics_compat.py select-profile --workspace build/runtime/window-game --driver-version unpatched --profile standard
```

- 第二条命令用于单独回退本轮变量并保留 `FocusGuard`；完整返回可用基线使用 `LaunchUnpatchedDriver.cmd`。
- 本地入口 `LaunchBorderlessTrial.cmd` 显式选用 `activation` 并启用 `FocusGuard`；`LaunchFocusStandard.cmd` 作为上一轮对照入口。配置校验失败时不启动游戏。

## 4. 验证与复测要点

- **离线验证**：Win32 构建通过；70 项单元测试涵盖 `activation → standard` 字节往返、隐藏窗口 `FocusGuard` 样本、错误图形层拒绝与注册表隔离回归。
- **实机复测要点**：先测单次切出/切回，再扩展至连续五次，检查点击、读档、模型、音画及后台是否继续运行或发声；日志须确认 `AltTabFix=noactivateapp(0)` 与 `FOCUS_GUARD_READY`。
- **首轮通过结果**：会话 `session-20261012-135617-225` 正常退出（退出码 `0`），连续切窗四五次均正常；观察器退出竞争另行修复。
