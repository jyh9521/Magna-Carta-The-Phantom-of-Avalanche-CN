# 区域大地图与小地图候选（早期双键版）

> [!NOTE]
> **2026-10-25 新版变更**：新版已改为 `F9` 单键三态循环（小地图 → 全屏半透明地图 → 关闭，`F8` 保留原输入）并覆盖 174/176 区域线稿，当前使用与构建见 [MINIMAP_F9_TEST.md](MINIMAP_F9_TEST.md)；实时 NPC/箱体对象层与轨迹见 [MAP_LANDMARKS.md](MAP_LANDMARKS.md)，1.3 旧版 WRD 扩展见 [MAP_LEGACY_GEOMETRY.md](MAP_LEGACY_GEOMETRY.md)。下文保留初版双键地形候选的底层机制与验证记录。

## 1. 原生场景与坐标观察机制

- **区域与地图 ID 双重核对**：探索场景 `scene+10d0` 经 `8a3f0 → 430d0 → 2a673 → 2a723` 加载 `Map/%04d.wrd`；`scene+1558 → +f0 → +124` 首字段为当前地图资源 ID。观察器同时核对两处 ID，不一致时拒绝绘制。
- **玩家坐标只读采样**：位置 setter `5a773` 与 getter `5ab10` 读写 `actor+154`（12 字节 XYZ），探索玩家指针取自 `scene+1564`。观察器在世界 tick 后只读采样，快照超 250 ms 或切入菜单/标题时自动隐藏。
- **地形图与 `MCM1`**：初版 169 份 `1.400000` WRD（18,409 组单网格/单变换）经列主序矩阵投影生成 2048px 地形图与 40 字节 `MCM1`（`magic`、宽高、XY 包围框、`origin`、`scale`），均带 SHA-256 锁定。

## 2. 早期窗口覆盖与输入路由

- 初版使用独立 `NOACTIVATE / TOOLWINDOW / LAYERED / TRANSPARENT` 窗口（返回 `HTTRANSPARENT` 与 `MA_NOACTIVATE`），异步启动避免 `DllMain` 持锁，UI 线程显式释放 GDI+ 资源；`F8`（`View/Back`）开大图、`F9`（`R3`）开小图，独立 33 ms 刷新（后续已迁移至原生帧合成，见 [MINIMAP_PRESENTATION_REPAIR.md](MINIMAP_PRESENTATION_REPAIR.md)）。
- 离线验证：原生数学/守卫 13 项、隐藏窗口/穿透/绘制 19 项、世界输入 23 项及控制器透传回滚均通过。构建与历史入口由 `tools/build_map_atlas.py` 与 `tools/prepare_map_trial.py` 生成（`Play-maps.cmd` / `Play-without-maps.cmd`）。
