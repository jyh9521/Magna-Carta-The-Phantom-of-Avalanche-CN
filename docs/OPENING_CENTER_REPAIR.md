# 开场誓言居中定位与暗色底排清理（2026-10-19）

## 1. 分辨率无关的居中定位

2026-10-19 玩家报告在 2880×1800（16:10）下新游戏开场文字偏离中心。核对 `MCAlpha.dll`（`5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`）`FUN_5204d7b9`（`ev_01113c74ba422ccb306c5b9d61fcdc52d9c7dfc8a55f1d2ffe6837c9f604609e`）：`4e370` 将各装饰节点坐标交予 `4d3f0`，此前 `title_layout.cpp` 仅居中 209/210 标题背景。

按 `FrameData/0237.fdi`（图块 299..310）与 `0236.fdi`（311..316）实际拼图测量亮度 `> 160` 的可见正文边界（存入 `locales/zh-CN/opening-layout.json`）：

| FDI | 正文边界（右下排他） | 正文中心 |
| --- | --- | --- |
| `237` | `(79, 147)..(559, 450)` | `(319, 298.5)` |
| `236` | `(155, 107)..(612, 351)` | `(383.5, 229)` |

通用 C++ 代码经 `OPENING_LAYOUT_DATA_HEADER` 读入生成表，动态按 `dx = currentCanvasWidth / 2 - inkCenterX`、`dy = currentCanvasHeight / 2 - inkCenterY` 偏移全部正文节点（宽屏优先读 `wideUiCanvasWidth()`，不写死 2880 或 16:10）。

```powershell
python tools/audit_opening_layout.py --source runtime/data --layout 236 --layout 237
python tools/build_opening_layout.py --source runtime/data --metadata locales/zh-CN/opening-layout.json --output runtime/build-inputs/opening_layout_data.h
cmake -S src/runtime -B build/native -A Win32 "-DOPENING_LAYOUT_DATA_HEADER=$((Resolve-Path runtime/build-inputs/opening_layout_data.h).Path.Replace('\','/'))"
cmake --build build/native --config Release --target workspace_profile title_layout_fixture
```

1,027 项夹具检查覆盖 236/237、640..1280 宽、480/600/720 高及精确回滚（`--opening-center-check` 由旧 `319,298.5` 修正为 `426.5,300`）。

## 2. 第二次反馈：左下暗色底排残留清理

居中后较高画布把原处于 480 高画布之外的 `0237.fdi` child 8（`BGR/0307.BGR`，原点 `(0, 512)`，非黑区域 `(0,0)..(256,49)`，最高灰度 33）及 `0308/0309` 极暗尾部残留带入屏幕，表现为左下暗条。

- **修复**：元数据升级为 schema 2，新增 256 对齐的整图块原点边界 `source_tile_bounds`（`237` 为 `[0, 0, 1024, 512]`，`236` 为 `[0, 0, 768, 512]`；生成器锁定所有图块哈希并拒绝排除含正文亮度的图块），运行时将界外整节点移至画布右下外侧。
- **像素回归**：`tools/verify_opening_pixels.py` 在 853×600 重拼图上复现旧版 `OPENING_PIXELS FAIL artifact_pixels=12163`（退出 `1`），新版输出 `OPENING_PIXELS PASS artifact_pixels=0`（退出 `0`）：

```powershell
python tools/verify_opening_pixels.py --source runtime/data --metadata locales/zh-CN/opening-layout.json --fixture build/opening-dark-strip/baseline_fixture.exe --output build/opening-dark-strip/baseline
python tools/verify_opening_pixels.py --source runtime/data --metadata locales/zh-CN/opening-layout.json --fixture build/opening-dark-strip/native/Release/title_layout_fixture.exe --output build/opening-dark-strip/modified
```
