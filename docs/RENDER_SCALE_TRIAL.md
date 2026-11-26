# 渲染尺寸提升首轮对照（2 倍整数缩放）

> [!NOTE]
> 后续会话 `session-20261012-140553-985`（退出码 `0`）已确认 `ResolutionScale=app(2)` 清晰度显著提升且观察器完整保存 31 个采样；保留该副本后转入 [1080 行渲染目标](RENDER_1080_TRIAL.md)。

## 1. 单变量配置

在已通过首轮切窗验收的 `build/runtime/window-game`（会话 `session-20261012-135617-225`，PID `65368`，退出码 `0`）基础上独立复制至 `render-game`，仅将 `ResolutionScale = app` 改为 `ResolutionScale = app(2)`（SHA-256 `ddfc51a2b79757204c67e41d840cca035e0f5b1a0794108905a65f6948a2ebfc`，加入 `FocusGuard` 白名单；依据 [DDrawCompat ResolutionScale](https://github.com/narzoul/DDrawCompat/wiki/Configuration#resolutionscale)，在 640×480 基线上预期内部渲染 `1280×960`）。

```powershell
python tools/prepare_workspace.py --source build/runtime/window-game --target build/runtime/render-game --manifest build/render-scale-evidence/game-copy-manifest.json
python tools/graphics_compat.py select-profile --workspace build/runtime/render-game --driver-version unpatched --profile render2x
python tools/graphics_compat.py select-profile --workspace build/runtime/render-game --driver-version unpatched --profile activation
```

## 2. 窗口观察器退出竞争修复

针对上轮会话退出时观察器误报 `Target identity changed` 丢弃 JSON 的问题，改为全程保持进程句柄，先查退出状态再核对映像路径，确保目标正常退出时完整保留已有采样并记录 `target_ended`。74 项单元测试、隐藏窗口样本与 8 项隔离回归全部通过。
