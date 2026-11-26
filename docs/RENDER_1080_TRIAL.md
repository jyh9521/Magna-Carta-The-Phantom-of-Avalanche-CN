# 1080 行渲染目标对照

> [!NOTE]
> 后续会话 `session-20261012-141840-658`（退出码 `0`，保存 41 个观察采样）已获当前场景无问题反馈；保留该副本后，下一阶段转入 P0 [文本与字体管线](FONT_PIPELINE_RESEARCH.md)。

## 1. 前置基线与单变量配置

前置 2 倍渲染组合（会话 `session-20261012-140553-985`，PID `18632`，退出码 `0`，31 采样正常保存）保留于 `render-game`，本轮独立复制至 `render1080-game`，仅将 `ResolutionScale` 改为 `1920x1080(-1)`（不改比例、桌面输出、驱动、`AltTabFix` 或 `FocusGuard`）。

- 依据 `narzoul/DDrawCompat` `2c9a07fdf9308e2b0b117886a7e363b149ee1bc7` 的 [Adapter.cpp](https://github.com/narzoul/DDrawCompat/blob/2c9a07fdf9308e2b0b117886a7e363b149ee1bc7/DDrawCompat/D3dDdi/Adapter.cpp) 与 [官方参数说明](https://github.com/narzoul/DDrawCompat/wiki/Configuration#resolutionscale)：在 640×480 原比例输入下，`1920x1080(-1)` 收敛为 2.25 倍即预测 `1440×1080`（正参数 `1` 会取整至 3 倍 `1920×1440`），避免横向拉伸。
- `render1080` 固定配置 SHA-256：`0c49061b62b51e4e4dc91458d8c09650d3233895528aea80fafff06ff6b64ea3`，并加入 `FocusGuard` 白名单（新增原生与 Python 哈希一致性回归）。

## 2. 重建、回滚与验证命令

```powershell
python tools/prepare_workspace.py --source build/runtime/render-game --target build/runtime/render1080-game --manifest build/render1080-evidence/game-copy-manifest.json
python tools/graphics_compat.py select-profile --workspace build/runtime/render1080-game --driver-version unpatched --profile render1080
python tools/predict_render_size.py --base 640 480 --target 1920 1080 --multiplier -1
python tools/graphics_compat.py select-profile --workspace build/runtime/render1080-game --driver-version unpatched --profile render2x
```

80 项单元测试、Win32 构建、8 项隔离检查与隔离回滚均通过；本地入口为 `Launch1080RenderTrial.cmd`。
