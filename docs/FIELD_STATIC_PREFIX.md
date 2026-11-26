# Field 静态前缀与地图关联审计（2026-10-15）

## 1. 原生读取链（已验证）

- 目标 `MCAlpha.dll` SHA-256：`5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`。
- `65f90` 将 Field 文件首 DWORD 读入 `FieldInfo+4`，`68996` 将 `FieldInfo` 置于 `scene+10cc` 后以 `scene+10d0` 调用 `8a3f0` 加载区域，因此**首字段为 WRD 地图资源 ID**（非 Field 文件编号）；文件 `+8` 读入 `FieldInfo+c` 对应 `FPB/%04d.fpb`。
- REA 证据：Field 路径 `ev_b39f5df301c5146e03539db39d4bfd9ce36be23e3156e91d3abdf3bf0ed0803c`、完整读取顺序 `ev_dc0796cb41c75e46bd7c97a182b4e97389bd3c3aa1d91b67097caccc039d690b`、场景实例化 `ev_6fae70035077092bc33e7e86d7712fd93214acedef345430260204e6444c8cdd`。

1,060 字节固定前缀之后依次为以下静态表（注意文件长度与运行时内存步长并非总相等）：

| 记录类型 | 文件长度 (B) | 内存步长 (B) | 解析处理 |
| --- | ---: | ---: | --- |
| `light` | 76 | 76 | 有界跳过 |
| `actor` | 52 | 60 | 读取资源 ID 与 XYZ |
| `object` | 56 | 72 | 读取资源 ID、`kind` 与 XYZ |
| `CCTV` | 124 | 124 | 有界跳过 |
| `region` | 112 | 232 | 中心、ID 与 8 角点（6 平面运行时计算） |
| `event camera` | `20 + (samples+1)*76` | 头 24 + 动态数组 | 有界跳过 |
| `wave` | `204 + points*samples*36` | 动态结构 | 有界跳过 |

`wave` 数量取自 `+244`，18 字节显示标签位于 `+252`。在已核原生加载分支中，`kind=3` 对象实例化为 FNPC，`kind=6/7` 实例化为宝箱类对象。静态区之后仍存在由场景虚函数读取的动态脚本尾部，工具显式输出 `full_file_parsed=false` 与 `remaining_opaque_bytes`。

## 2. 只读样本统计与命令

在 597 份本地 Field 文件中，**572 份**通过静态前缀解析（共含 1,886 条 actor、3,319 条 object、446 个 region 体积，其中 543 份首字段指向现存 WRD 文件），另有 25 份触发长度/计数/坐标/样本数守卫被拒绝（可能为旧布局或未使用资源）。

```powershell
python tools/resource_field.py --source runtime/data/Field --maps runtime/data/MAP --engine runtime/data/MCAlpha.dll --report build/field-prefix-report.json
python -m unittest discover -s tests -p test_resource_field.py
```

工具先校验引擎完整 SHA-256，全程只读，8 项单元测试覆盖截断、未知尾部、计数上限、非有限坐标、`-1` 哨兵与报告路径保护。本轮为地图数据层准备，不改动现用入口或运行模块。
