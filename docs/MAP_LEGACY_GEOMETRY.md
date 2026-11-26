# 旧版 WRD 离线地形覆盖（2026-10-15）

## 1. 原生读取与覆盖扩展

- 原生 `2a723` 与头加载器 `190ff`（`0x108` 头、纹理表、28 字节材质、RGB 与网格/索引/实例矩阵）未按 `1.3` / `1.4` 标题字符串分流（REA：`ev_e1c0f5a56eaa433fd3c63e878c996039ddaa6d05dae6085895dc692517d592c7`、`ev_4a1ef4e23161baec292a4cd2b558d93101f771afbdce18b9e5c668f9860bd9c9`）。
- 解析器扩展为显式接受 `MC File Version 1.300000\0` 与 `1.400000\0`，继续执行坐标有限性、步长、索引边界、实例矩阵与完整 EOF 校验，并保留真实 `source_version` 与原字节 SHA-256。
- **176 份本地 WRD 核对结果**：由 `169 通过 / 7 拒绝` 增至 **`174 通过 / 2 拒绝`**，新增通过区域为 `0022`、`0031`、`0032`、`0039`、`0128`（均生成 2048px 地形图与 `MCM1`）。`0084`（偏移 `4757218`）与 `0096`（偏移 `2246434`）仍触发索引越界检查，保留拒绝状态，不静默丢弃三角形。

## 2. 复现命令与边界

```powershell
python tools/audit_map_geometry.py --source runtime/data/MAP --report build/map-coverage.json
python tools/build_map_atlas.py --source runtime/data/MAP --output build/map-legacy-candidate --size 2048 --ids 22 31 32 39 128
```

本轮仅更新离线工具与增量候选清单，未直接部署至运行入口；上层屋顶遮挡、楼层分离与导航问题另行研究。
