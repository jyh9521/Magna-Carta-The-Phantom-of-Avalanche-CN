# 2160 行渲染与增强变量隔离候选（早期配置模块）

本模块（2026-10-13）仅负责 DDrawCompat 配置矩阵生成与独立回滚，投影/摄像机与 60Hz 计时由原生模块协同完成（后续整合见 [ADVANCED_DISPLAY_IMPLEMENTATION.md](ADVANCED_DISPLAY_IMPLEMENTATION.md)）。所用 DLL 固定为 DDrawCompat v0.7.1（SHA-256 `f75f0ac48d2782f225c483dc2f1142303a513e8dd8a60793891ade89f64755ea`，参考 [DDrawCompat 官方配置](https://github.com/narzoul/DDrawCompat/wiki/Configuration)）。

## 1. 配置矩阵与摘要

全部预设保留 `FullscreenMode=borderless`、`LogLevel=info`、`AltTabFix=noactivateapp(0)`：

| 模式 | 相对基线变化 | 用途 | SHA-256 |
| --- | --- | --- | --- |
| `baseline` | 无 | 1080 行对照基线 | `0c49061b62b51e4e4dc91458d8c09650d3233895528aea80fafff06ff6b64ea3` |
| `render4k` | `ResolutionScale=3840x2160(-1)` | 2160 行 4:3（预测 2880×2160） | `ece87e97b2333081e5ef1fda202aa479c8fe14e9aac2fbae4df8adfea0519975` |
| `wide4k` | 同上 + `DisplayAspectRatio=16:9` | 需配合投影适配的宽屏草稿 | `558b2404afbc166d13b87dd182cfebc2cd1e0c9add5a52e82287d9b762fa5223` |
| `fps60` | 基线 + `FpsLimiter=flipend(60)` | 呈现上限实验 | `1a16654d038fe4ab2ba34db1e6ab5c495750a67eb9d66025ba4a236d0e58cb18` |
| `combined` | `wide4k` + `FpsLimiter=flipend(60)` | 需配合投影与计时模块的组合草稿 | `6360e39cac131e79393d160ba340d23aa75278038ffe022b60173a3fbf010149` |

## 2. 预检、应用与回滚命令

```powershell
python tools/render_candidate.py preflight --source build/disc-gate-game
python tools/render_candidate.py generate --source build/disc-gate-game --output build/render-4k-configs
python -m unittest discover -s tests -p test_render_candidate.py -v
python tools/render_candidate.py apply --source build/disc-gate-game --workspace build/render-4k-game --profile render4k
python tools/render_candidate.py rollback --workspace build/render-4k-game
```

应用前须先建立独立副本，回滚恢复基线哈希并清除 `.render-candidate.json`（遇外部修改中止）；不修改原始图形安装清单或存档。
