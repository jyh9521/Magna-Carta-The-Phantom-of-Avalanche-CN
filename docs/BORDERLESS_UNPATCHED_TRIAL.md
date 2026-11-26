# 可用驱动基线上的无边框候选

> [!NOTE]
> 后续实测反馈显示运行正常但 `Alt+Tab` 切出后无法切回（会话 `session-20261012-131317-425` 退出码 `1`，原窗口持续最小化、客户区 `0×0`），P1 未通过；针对失焦最小化的独立候选见 [默认关闭的失焦候选](FOCUS_GUARD_CANDIDATE.md)。

## 1. 当前阶段与基线

未更新驱动的当前读档场景画面已收到正常反馈，可用基线保存在 `build/runtime/unpatched-game`。P1 先聚焦无边框窗口、画面比例、点击命中与失焦恢复，不同时引入高分辨率渲染或输入改动。所有新实验在独立副本 `build/runtime/window-game` 中执行，保持原可用副本不变。

本组试验与历史补丁驱动试验严格区分：锁定未更新 `AsrD3DDrv` 与 `AsrGlDrv` 哈希，不启用补丁驱动专用的 `TextureLifetime`；历史补丁驱动组合的读档失败记录继续保留，不自动外推。

## 2. 候选配置与复现命令

复用固定版本 DDrawCompat v0.7.1（来源、包/DLL 哈希及 0BSD 许可详见 [原候选记录](GRAPHICS_CANDIDATE.md)，无边框选项参考 [官方 FullscreenMode 文档](https://github.com/narzoul/DDrawCompat/wiki/Configuration#fullscreenmode)），仅在独立副本中部署单图形层与受控配置/清单：

```powershell
python tools/prepare_workspace.py --source build/runtime/unpatched-game --target build/runtime/window-game --manifest build/borderless-unpatched-evidence/game-copy-manifest.json
python tools/graphics_compat.py apply --workspace build/runtime/window-game --package build/graphics-research/DDrawCompat-v0.7.1.zip --driver-version unpatched
python tools/graphics_compat.py remove --workspace build/runtime/window-game
```

- `graphics_compat.py` 显式区分 `patched` / `unpatched` 输入矩阵（默认 `patched`，拒绝未知驱动）；`unpatched` 同时校验两份驱动，EXE 与 `MCAlpha` 保持原字节。移除操作仅清理新增图形层、配置与清单，保留未更新驱动与存档。
- 固定配置项：`FullscreenMode=borderless`、`DisplayAspectRatio=app`、`ResolutionScale=app`、`LogLevel=info`。不强制 1080p、设备类型、深度或纹理参数，不叠加 dgVoodoo2、DxWnd 或纹理槽候选。

## 3. 只读窗口测量（`observe_window.py`）

`tools/observe_window.py` 为纯只读诊断工具，不启动游戏、不切换焦点、不发送按键、不修改窗口风格或桌面显示模式。启动后根据会话记录的 PID、`IAT_READY` 路径与 EXE 哈希校验目标进程，每秒采样外框、客户区、窗口样式、可见性、显示器坐标、DPI、前台状态与最小化状态（默认最长 120 秒），输出至会话目录的 `window-observation.json`（错误写入 `window-observer.stderr.log`）。

- 明确区分窗口客户区尺寸与内部渲染分辨率，不将小尺寸无边框弹窗误判为全屏无边框。
- 仅手动运行 `LaunchBorderlessTrial.cmd` 时附带启动观察器，默认入口不启用；也可独立运行：

```powershell
python tools/observe_window.py --session build/runtime-launch/session-<时间> --seconds 120
```

## 4. 离线验证与实机验收项

- **离线检查**：69 项单元测试通过（覆盖版本矩阵、负坐标显示器、普通带标题窗口与无边框小窗口判定）；隐藏窗口样本验证 640×480 无边框客户区与销毁（退出码 `0`）；独立回滚确认三项新增文件移除后未更新驱动保持原字节。
- **实机验收步骤**：
  1. 运行 `LaunchBorderlessTrial.cmd` 读取同一存档，确认角色、地形与贴图无回归。
  2. 检查无标题栏、任务栏切换、比例与菜单/移动点击坐标；核对图形日志与 `window-observation.json` 中的 `visible`、`borderless_style`、`covers_monitor`。
  3. 首轮连续 `Alt+Tab` 五次并正常退出（通过后再按主清单扩展至 20 次、多 DPI 与多显示器）。
  4. 如遇闪退、显示回归或鼠标错位立即记录失败，日常仍保留 `LaunchUnpatchedDriver.cmd` 作为可用基线。
