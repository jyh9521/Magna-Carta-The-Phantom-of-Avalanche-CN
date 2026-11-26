# 可选高度剖切地形候选（2026-10-15）

> [!NOTE]
> 原生 GDI+ 大/小图绘制与标记像素对照已补充，详见 [MAP_CUTAWAY_NATIVE_REPLAY.md](MAP_CUTAWAY_NATIVE_REPLAY.md)；本候选暂仅作离线研究，未部署至现用游戏入口。

## 1. 背景与实现

未剖切的 `0031` 离线图易被大块上层屋顶面遮挡内部轮廓；`0009` 静态对象中 NPC/箱体 Z 约 `0.5`，地面约 `0`，上层常见 `70/100`。

- `build_map_atlas.py --clip-z-max HEIGHT` 可将渲染多边形裁切至 `Z <= HEIGHT`：跨平面三角形按边求交保留下方多边形、去除重复边界顶点并按平均高度排序。
- 完整场景 XY 包围框、`origin`/`scale` 与 `MCM1` 元数据不随剖切重算，确保玩家坐标域不漂移；清单显式记录 `render_filter.clip_z_max` 与 `geometry_only=true`，拒绝非有限高度及全裁空输出。

```powershell
python tools/build_map_atlas.py --source runtime/data/MAP --output build/map-cutaway-candidate --size 2048 --ids 9 31 --clip-z-max 30
```

## 2. 验证与局限

- 生成的 2048px `0009`/`0031` 中 `0031` 清晰显现内部墙线与柱体，且 `MCM1` 与未剖切原图逐字节一致；8 项回归全部通过，独立回滚可复现默认基准图。
- 该参数为手动高度上限，并非自动楼层分离或可行走导航区域提取。
