# 剖切资产接入原生地图绘制回放（2026-10-15）

## 1. 原生 GDI+ 绘制回放

本轮通过实际 `map_overlay.cpp::renderCanvas` 路径将未剖切与高度剖切地形资产分别绘制为 536×584 离屏大图和小图，验证玩家箭头、NPC 圆点、箱体方块与轨迹叠加不受剖切影响：

- 新增 3 项黑盒回归（两层几何 + 同一 MCM1）：地形随剖切变化，但玩家/NPC/箱体像素掩码完全一致（大图按世界坐标投影，小图以玩家为绘图区中心）。
- 实际 `0009` 候选四张对照（测试坐标：玩家 `(-80, 260, 33)`、NPC `(-100, 250, 33)`、箱体 `(-180, 320, 33)`）验证 XY 叠加一致（当前标记暂不按 Z 剖切高度过滤）。

## 2. 严格 CLI 参数与模式输出

收紧 `map_overlay_fixture` 参数检查：仅接受无参自检、`ASSETS OUTPUT.png` 或 `ASSETS OUTPUT.png --mini`，其他参数直接退出 `2`，成功时明确打印 `MAP_OVERLAY_RENDER PASS mode=large|mini size=536x584 source=owned_fixture pixels=rendered game_started=false`。

```powershell
cmake --build build/native --config Release --target map_overlay_fixture
build/native/Release/map_overlay_fixture.exe runtime/maintenance/map-height-cutaway/cutaway-final-atlas build/cutaway-large.png
build/native/Release/map_overlay_fixture.exe runtime/maintenance/map-height-cutaway/cutaway-final-atlas build/cutaway-mini.png --mini
python -m unittest discover -s tests -p test_map_cutaway_native.py
```

独立源码回滚重编确认小图输出像素一致，本轮未改动生产绘制代码、运行模块或现有资产。
