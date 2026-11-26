# F9 小地图与全屏半透明地图测试版（2026-10-25）

> [!NOTE]
> 本文记录 F9 三态区域地图测试版的构建、部署与验收流程；原生帧合成、缓存与指南针锚点修复见 [MINIMAP_PRESENTATION_REPAIR.md](MINIMAP_PRESENTATION_REPAIR.md)。早期双键候选见 [MAP_OVERLAY_CANDIDATE.md](MAP_OVERLAY_CANDIDATE.md)。

## 1. 操作与界面表现

- **单键三态循环**：默认关闭，每次有效按下 `F9` 依次切换 **小地图 → 全屏半透明地图 → 关闭**（长按仅切换一次，`F8` 保留原输入语义；输入桥缓存 F9 按下沿防短按丢失）。
- **小地图**：锚定于右上角指南针下方，玩家居中，可视范围约 720 世界单位（原 240 的三倍），采用铜金细框与深褐底。
- **全屏半透明地图**：等比覆盖原生帧，空白像素全透明、线稿与标记不透明度 `150/255`，隐藏调试网格/标题/图例。
- **自动隐藏与无干扰**：图层不暂停游戏、不抢焦点、点击穿透；菜单、战斗、切场、标题及失焦期间自动隐藏。

## 2. 地形线稿与实时标记

- **线稿地形**：176 份 WRD 中 **174 份**完成 `feature-edges` 线稿生成（保留边界、折边与高度轮廓，减少共面内边；`0084`/`0096` 因索引越界保持拒绝，详见 [MAP_LEGACY_GEOMETRY.md](MAP_LEGACY_GEOMETRY.md)）。多层几何仍叠合，不代表自动楼层或寻路。
- **实时标记含义**：
  - **橙色箭头**：玩家实时位置与朝向（直接读取原生 `59e29` 刷新的 `+148/+14c/+150` 方向向量，原地转身同步更新）。
  - **绿点 / 金圈**：实时活动 NPC；金圈表示原生记录中尚未领取的 NPC 赠物。
  - **紫色实方 / 空框**：未消耗的宝箱容器（已消耗后隐藏；状态未明画空框，依据全局开关表，见 [MAP_POINTS_RESEARCH.md](MAP_POINTS_RESEARCH.md)）。
  - **黄线**：本次会话内存移动轨迹（不写存档）。
  - **青色菱形（实心/空心）**：从 Field 条件 `304` + 动作 `4/5` 提取的候选换区口（565 份解析 Field 生成 379 个点，覆盖 182 场景；含额外条件、多目标或次数限制画空心菱形，见 [MAP_EXIT_POINTS.md](MAP_EXIT_POINTS.md)）。

## 3. 构建、部署与回滚

```powershell
# 1. 构建原生模块与离线地图资产
cmake --build build/native --config Release --target workspace_profile map_overlay_fixture map_collectibles_fixture modern_gamepad_fixture map_presentation_fixture frame_overlay_fixture
$env:PYTHONPATH="$PWD/runtime/dependencies"
python tools/build_map_atlas.py --source runtime/data/MAP --output build/map-f9-atlas --size 2048 --style feature-edges --labels locales/zh-CN/map-ui.json
python tools/build_map_points.py --source runtime/data/Field --engine runtime/data/MCAlpha.dll --output build/map-f9-atlas/points

# 2. 部署至共享测试目录并预检
python tools/deploy_minimap.py apply --runtime runtime --native build/native/Release/workspace_profile.dll --atlas build/map-f9-atlas --record runtime/maintenance/map-f9-deployment
powershell -NoProfile -ExecutionPolicy Bypass -File runtime/Start.ps1 -Recipe configured -VerifyOnly
powershell -NoProfile -ExecutionPolicy Bypass -File runtime/Start.ps1 -Recipe maps -VerifyOnly
powershell -NoProfile -ExecutionPolicy Bypass -File runtime/Start.ps1 -Recipe baseline -VerifyOnly

# 3. 撤回部署（退出游戏后）
python tools/deploy_minimap.py rollback --runtime runtime --record runtime/maintenance/map-f9-deployment
```

`--labels` 生成无 BOM UTF-16LE 的 `label.txt`、`legend.txt`、`hint.txt`（最长 255 代码单元）。新清单字段为 `map_overlay={schema:1,enabled:true,module:"minimap"}`（`configured` / `maps` 使用 `modules/minimap.dll`，`baseline` 不启用）；重建共享包时可向 `prepare_shared_runtime.py` 追加 `--minimap`。

## 4. 离线回归与人工验收

```powershell
build/native/Release/map_overlay_fixture.exe --cycle-self-test
build/native/Release/modern_gamepad_fixture.exe --map-edge
build/native/Release/map_collectibles_fixture.exe
build/native/Release/map_overlay_fixture.exe build/map-f9-atlas build/map-f9-mini.png --mini
build/native/Release/map_overlay_fixture.exe build/map-f9-atlas build/map-f9-full.png --full
python -m unittest discover -s tests -p test_map_f9_native.py -v
python -m unittest discover -s tests -p test_map_feature_edges.py -v
python -m unittest discover -s tests -p "test_map_points*.py" -v
python -m unittest discover -s tests -p test_minimap_entry.py -v
python -m unittest discover -s tests -p test_minimap_deployment.py -v
```

人工复测重点核对：`F9` 三态顺序与防连跳、移动/转身箭头朝向、NPC/箱体领取变化、全屏无左上角闪烁与帧率对比、多分辨率下指南针下方对齐、换区/菜单/失焦隐藏及青色出口菱形刷新（日志含 `MAP_F9_CYCLE_V1` 与 `MAP_OVERLAY_MODE mini/full/off`）。
