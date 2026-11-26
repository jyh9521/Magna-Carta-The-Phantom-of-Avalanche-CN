# 小地图呈现、视距与性能修复（2026-10-25）

## 1. 针对玩家反馈的五项修复

1. **消除大图左上角小图闪烁**：彻底移除独立 HWND、`WM_PAINT` 窗口 DC 与定时器循环，改由既有 `frame_overlay` 在 `EndScene` 后、原生 `Present` 前统一合成（地图占槽位 2，绘制顺序 `map → caption → notice`）。
2. **小地图视距三倍扩展**：玩家居中裁剪范围由 `240` 增至 `720` 世界单位。
3. **消除掉帧**：引入三块复用 DIB 缓冲（地形、动态标记、预乘 alpha），整张地形仅在换图/改尺寸/切模式时重绘（大图移动不再重绘地形，小图直接裁剪源图），地图像素至多每 33 ms 刷新一次，不再每帧建位图或调 `SetWindowPos`。
4. **精准锚定指南针下方**：改用原生 backbuffer 虚拟 UI 坐标（顶部 `108` UI 单位、右边距 `6`、宽 `152`），避免缩放或黑边偏移。
5. **贴合原作视觉风格**：小图采用铜金细框、折角、深褐底与浅铜线稿，大图仅留半透明线稿与标记，去除调试网格、大标题、图例与坐标。

## 2. 指南针尺寸与源码依据

- 目标 `MCAlpha.dll` SHA-256：`7e8649425217d3b99d52d11c679761a88c57b125c241b331aea5c25e00e3b15e`。
- 指南针路径 `MCAlpha+0x70810` / `+0x7083a` 加载 `FrameData/0136.fdi`（SHA-256 `175056f4553947d5b2b6725d9f93d24b7271676220ea79adba16a01d40b54254`，右侧水平定位由 `wide_ui` 设为 `virtualWidth - 100`），有效绘制节点类型 `3`、资源号 `234` 指向 `BGR/0234.BGR`（SHA-256 `a17914d8c60bc0014830c6d8d1920974f8bb6004a4f1040b8883e13f694159aa`，128×128 画布，非零 alpha 外接矩形 `[0, 0, 97, 97)`）。`108` 顶部坐标在指南针下方留出 11 个 UI 单位间距；UI 高度基准确认读取 `MCAlpha+0xf1b4c`（异常回退 `480`）。

## 3. 离线验证与性能对比

```powershell
cmake --build build/native --config Release --target workspace_profile map_overlay_fixture map_presentation_fixture frame_overlay_fixture
build/native/Release/map_presentation_fixture.exe runtime/maps
build/native/Release/frame_overlay_fixture.exe
python -m unittest discover -s tests -p 'test_map*py'
python -m unittest discover -s tests -p 'test_minimap_deployment.py'
```

- **离线性能对比（1280×720 移动 60 帧）**：旧版基线约 `28.625 ms/帧`（1 次窗口 DC 拷贝 + 60 次重复建位图）；新版缓存绘制约 `0.306 ms/帧`（窗口 DC 与重复建位图均为 `0`），provider + alpha blend 探针约 `1.980 ms/帧`（实机帧率仍以游戏测试为准）。
- **回归结果**：全套 1,058 项测试（3 项跳过）及 48 项文档检查通过，24 组帧尺寸 × UI 高度边界检验通过，部署仅改模块与清单两项（11,815 项原资源/存档/设置摘要不变），撤回记录保存在 `runtime/maintenance/minimap-polish-20261025/`。
