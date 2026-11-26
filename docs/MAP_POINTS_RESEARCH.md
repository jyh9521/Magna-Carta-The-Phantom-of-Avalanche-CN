# 地图物件与领取状态：静态证据

> [!NOTE]
> 当前地图操作与构建见 [MINIMAP_F9_TEST.md](MINIMAP_F9_TEST.md)，换区出口点见 [MAP_EXIT_POINTS.md](MAP_EXIT_POINTS.md)。本页记录物件分类、全局开关表与领取状态的底层静态依据。

## 1. 目标模块与活动对象链表

- 目标 `MCAlpha.dll`（PE32/x86，时间戳 `0x3ed73966`，`SizeOfImage 0x10b000`）：SHA-256 `7e8649425217d3b99d52d11c679761a88c57b125c241b331aea5c25e00e3b15e`。
- 加载分支 `0x68996` 将 Field object `kind 3` 实例化为 `FNPC`（`0x16a`），`kind 6/7` 实例化为 `FBOXOBJ`（`0x168`）。活动对象链表位于 `scene+0x1594`（头节点 `+0x159c`，节点 `+0` 对象、`+4` 下一节点），实时坐标位于对象 `+0x48/+0x4c/+0x50`。对象 `+0xd4`（`0x4ca82` 检查）仅表示禁用状态，已开箱体仍可能留在链表中，不能据此判断领取状态。

## 2. 记录布局与全局开关数组

| 字段 | 位置与类型 | 说明 |
| --- | --- | --- |
| 当前 Field / WRD ID | `scene+0x10cc` / `+0x10d0` (`int32`) | 嵌入 `FieldInfo` 前两字段 |
| object 记录数与数组 | `scene+0x1514` / `+0x1518` | 内存步长 `0x48`（文件记录 `0x38`） |
| 记录主键 / 种类 | `record+0` / `record+8` (`int32`) | `0x63450` 写入 live `+0xf0`；`0x6bbbb` 按种类分派 |
| 奖励物品 / 开关索引 / 钥匙 | `+0x24` / `+0x26` / `+0x28` (`int16`) | `0x71520` 授予；`0x71670`/`0x715e0` 查/消钥匙 |

- **全局开关管理器**：`*(engine+0xf2304)`（虚表 `0xbe774`），`manager+0x24` 为 `int32* m_pSwitch`，`manager+0x28` 为开关数（启动 `0x5fc1a` 分配 `0x7d0 = 2000` 个；`0x4a714` 分配、`0x4a91e` 清零、`0x4a96b` 释放）。观察器严格校验 `0 <= index < count <= 2000`、主键唯一、虚表 `0xc12bc` 及最多 4,096 条记录。

## 3. 箱体与 NPC 奖励状态机

| 类型 | 可领取 / 进行中 | 已消耗 | 备注 |
| --- | --- | --- | --- |
| `kind 6` 普通箱 | `0` 未触发、`1` 开箱中 | `2` 已执行授予（`0x6c080` / `0x6c1e1`）、`3` 提示结束 | 未知值返回 `Unknown` |
| `kind 7` 钥匙箱 | `0/1` 同上、`4` 缺钥匙提示（结束回 `0`） | `2/3` 同上（`0x6c8ca` / `0x6ca84`） | `4` 非已领取 |
| `kind 3` NPC 赠物 | `item != -1` 且开关 `0` | 赠物（`0x6d79d`）后写 `1` | `item == -1` 无奖励 |

> [!NOTE]
> `0x71520` 搜索 1,024 背包槽，背包满时返回 `0` 但交互路径仍推进开关，故“已消耗”代表原生交互已完成，不保证实际入包。未确认状态的箱体仅画空框；NPC 绿点随活动状态显示，奖励可用额外加金圈。

## 4. 覆盖统计与离线接口

- 572 份可解析 Field 静态前缀含 69 条 `kind 6`、22 条 `kind 7`、53 条 `kind 3`（28 条含奖励物品）；`kind 4` 仅写 `scene+0x1714`，独立地面亮点与脚本授予不在本只读集合内。
- `src/runtime/map_collectibles.h` 导出 `classifyMapCollectible(engine, scene, objectId, nativeType)`（返回 `ContainerAvailable` / `ContainerConsumed` / `NpcReward` / `NoReward` / `Unknown`），`map_collectibles_fixture` 覆盖全部正反边界与不可读内存保护；本地证据保存在 `runtime/maintenance/minimap-f9-20261025/collectible-source-evidence.json`。
