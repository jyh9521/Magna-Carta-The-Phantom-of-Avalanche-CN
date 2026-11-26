# 总部楼梯：触发逻辑与返回高度修正（2026-10-19）

## 当前结论

已定位 `0751 → 0757` 总部走廊至地下牢梯间的下层退回事件，在原生指令回放中确认了一个确定的 Z 轴坐标写回缺陷，并实现了限定该事件的精准修正。修正已整合至默认 `Play.cmd`、配置工具启动路径及统一测试包，同时保留原有 8 份模块与 `Play-baseline.cmd`，游戏资源、翻译、配置与存档均未改动。

> [!NOTE]
> 本轮尚未在实机中复现实际软锁（离线回放不包含碰撞体、落地判定与真实对话输入，原版与候选在回放中均可到达解锁命令）。因此默认加载仅代表代码整合完成，实际软锁消除仍待正常游玩推进至该场景后完成实机验收。

## 来源与事件触发（已验证）

- **原始 CD1 InstallShield 资源 `Field/0757.fld`**：3,796 字节，SHA-256 `7b92ac0c7fe82aa2d63761c6442ff40f43c0b947644e4f03ea3b48e868b91a87`。
- **当前 `Field/0757.fld`**：SHA-256 `13d92e10cddf9bb490bbcfd76c81cf6b7c90b12afebc34a7dd1ba3fd6dff21cf`，仅显示标签与光盘不同，事件尾部完全一致；`MCV104a.exe` 不包含 `0757`/`0751` 载荷。
- 固定参考 `Nejuf/magnacarta`（`9ce77cace0d717f5ad75bb2910517802e55932c8`）未修改 Field 文件，本项事件解码与原生分析为独立完成。
- `0751` 使用 `WRD13` / `FPB0723` 且出口指向 `0757`；`0757` 使用 `WRD17` / `FPB0729`。
- 原生加载器 RVA `65f90` 记录 Field ID，`4ab93` 读取动态事件；597 份 Field 中有 565 份同时满足既有静态前缀与完整事件尾部 EOF 检查。

`0757` 事件 2 位于文件偏移 `0xC28`，重复次数限制为 `0`（不限），触发条件位于 `0xC30`：`304(10000, 1)`。`71af6 → 727e6` 将角色 0 坐标加上身体高度后对 `region1` 六面逐一判定，与摄像机或楼梯贴图无关。

| 文件偏移 | 命令 | 原生代码核实的行为 |
|---|---|---|
| `0xC70` | `7` | `72bc9 → 6e4b1`，增加剧情控制锁计数，首次切入模式 `6` |
| `0xCAC` | `202(10000, 5, 1)` | 为角色 0 向 `marker5` 建立 XYZ、速度 `1` 的原生位置插值 |
| `0xCE8` | `1` | 等待本事件异步命令计数归零 |
| `0xD24` | `700` | 显示 `FPB0729/tag1` 的禁止进入提示 |
| `0xD60` | `1` | 等待对话命令完成 |
| `0xD9C` | `8` | `72bfe → 6e4f4`，减少控制锁计数，满足条件时返回探索模式 `2` |

脚本末尾存在完整解锁命令（事件 3 的 `502`/`515`/`701` 为独立事件）。修正不删除禁入条件、不改动剧情开关、不强制清零锁计数，也不修改存档。

## 原生 XYZ 写回缺陷（已验证）

分析对象为锁定引擎 `MCAlpha.dll`（SHA-256 `7e8649425217d3b99d52d11c679761a88c57b125c241b331aea5c25e00e3b15e`）：

- `7591c` 读取命令 `202` 的第三参数：为 `1` 时以 `marker` 完整 XYZ 调用 `4f989`，否则保留角色当前 Z。
- `4fdea` / `4fb87` / `4fc9b` 正常推进三轴插值，完成判定 `4fb52` / `125f0` 也比较全部三个分量。
- 但在写回角色位置前，`75BEB–75BEE` 无条件用角色旧 Z 覆盖插值结果的 Z，随后 `75C0A` 调用 `5a773` 写回坐标。这导致“插值内部到达目标”与“角色实际写回完整目标”脱节。

`marker5` 坐标约为 `(250.237, -442.234, -96)`。以 `WRD17` 真实水平踏步的两个重心为初始坐标重放原生调度、命令 `202` 与插值：

| 输入 Z | 原版写回 Z | 候选写回 Z | 原生锁计数 / 探索模式 |
|---:|---:|---:|---|
| `-116.422699` | `-116.422699` | `-96` | 两者均 `0 / 2` |
| `-121.447800` | `-121.447800` | `-96` | 两者均 `0 / 2` |

此外，沿返回 XY 竖线检索全可视几何，命中三个面：`mesh0/triangle17` 水平 `Z = -101.347295`、`mesh6/triangle17` 水平 `Z = -101.492502` 以及向下斜面 `mesh10/triangle0`。旧 Z（`-116.422699`）位于两水平面下方约 15 单位，而目标 `-96` 在其上方约 5 单位。在楼梯退回时丢失高度写回，存在将角色留在踏步下方并触发后续卡死的风险，这是该软锁报告的高置信候选原因（实机碰撞恢复、对话显隐与操作恢复仍待游玩验证）。

## 修正范围与守卫条件

`field_return_height.cpp` 仅在内存中替换命令 `202` 内部 `RVA 75C0A` 处的位置写回 `CALL`，不修改磁盘上的游戏 DLL。启动器先核验完整文件 SHA-256，运行时再校验 PE32/I386/映像大小、`CALL` 原字节与函数指令前缀；仅在 `MC_FIELD_RETURN_HEIGHT=1` 时安装，遇到版本不匹配或冲突直接拒绝。

每次写回前必须同时满足全部条件才会生效：

- 当前为 `0757` 场景、玩家角色 `0`、事件 `2`、原生对象类型匹配；
- 唯一活动 `202` 命令、精确参数指针、完整六命令 FNV `B82B40D0`、原条件匹配；
- `marker5` 与插值目标逐字节一致，且坐标均为有限值。

生效时仅将本次插值 Z 传入原生写回，其余输入全部透传；其他区域、事件、二维移动、剧情开关、完成判定及锁计数均不受影响。日志最多记录 8 条实际修正记录。原生场景在 `68BC1` 分配 150 个命令槽，夹具与回放严格按该容量和最后保留槽边界扫描。

默认 `Play`/`Configure` 及非 `baseline` 配方统一加载 `modules/field-return-height.dll` 并设置 `MC_FIELD_RETURN_HEIGHT=1`；`baseline` 配方保持原 `display` 模块且开关为 `0`。

## 构建、整合与恢复

```powershell
# 仅历史独立试用迁移需先恢复旧记录：
python tools/prepare_field_return_trial.py --rollback out/stairwell-return-height-20261019

# 从干净基线整合到现有入口（record 须为新路径且位于 runtime 之外）：
python tools/integrate_field_return.py --runtime runtime --module build/native/Release/workspace_profile.dll --record out/stairwell-default-integration-20261019
powershell -NoProfile -File runtime/Start.ps1 -VerifyOnly
powershell -NoProfile -File runtime/Start.ps1 -Recipe baseline -VerifyOnly

# 维护用临时关闭（不改保存设置）：
powershell -NoProfile -File runtime/Start.ps1 -WithoutFieldReturnHeight -VerifyOnly

# 完整恢复原启动脚本与清单，撤回新增 DLL：
python tools/integrate_field_return.py --rollback out/stairwell-default-integration-20261019
```

整合器在写入前核验原脚本版本、全部组件摘要与输出路径，回滚时核验全部当前文件与原件，遇漂移拒绝整批操作，写入失败自动补偿，且不覆盖设置、存档和原有模块。干净重建共享目录时可通过 `prepare_shared_runtime.py --field-return-height DLL` 写入相同默认路由。

## 自动验证与实机验收

```powershell
# 先按 BUILDING.md 配置 Win32 本地构建，保留已有生成头
cmake --build build/native --config Release --target workspace_profile field_return_height_fixture
build/native/Release/field_return_height_fixture.exe --baseline  # 预期 exit 1，旧 Z 不匹配
build/native/Release/field_return_height_fixture.exe             # 合成 CALL 现场、作用域与回滚
build/native/Release/field_return_height_fixture.exe --image runtime/data/MCAlpha.dll
python tools/replay_native_field_return.py --sample runtime/data/MCAlpha.dll --field runtime/data/Field/0757.fld --report build/NEW-baseline.json
python tools/replay_native_field_return.py --sample runtime/data/MCAlpha.dll --field runtime/data/Field/0757.fld --candidate --report build/NEW-candidate.json
python -m unittest discover -s tests -p 'test_field_return*.py'
python -m unittest discover -s tests -p test_resource_field_script.py
```

真实 DLL 测试仅以 `DONT_RESOLVE_DLL_REFERENCES` 映射，检查真实 PE 分页下的 `CALL` 安装与精确恢复；合成夹具执行相同 RVA 的调用槽（含 `ECX`、三 `float` 参数与栈清理），与 Unicorn 原生指令回放互补。

正常流程实机验收：从走廊进入楼梯并走到下层禁入区，确认角色平滑退回、显示原提示且关闭后可正常移动、打开菜单与返回走廊；反复触发、绕边接近和重新进入各检查一次，并观察日志是否出现 `FIELD_RETURN_HEIGHT_APPLIED`（可用 `baseline` 配方或 `-WithoutFieldReturnHeight` 对照）。

## 本地研究证据与来源

忽略目录 `build/stairwell-research/` 保留资源、几何、选择性 CD 解压与比较报告。CD 解压器参考 `twogood/unshield`（固定 commit `feaa32f6227fb306a87f4249a6618aa2ddd49966`）的容器布局独立实现，仅读取两份成员共 1,744 压缩字节并在解压后校验 HDR 中的 MD5，未复制上游源码。

REA 证据记录（完整导出位于 `build/stairwell-fix-evidence/rea-evidence-complete.json`）：

- 加载器：`ev_b8cec24e5fb02126fa22bf482c98bfd40d0a3c60eefa3238345326dd3c1005c5`
- 脚本读取：`ev_96eaca45a46facb66c3914c52224bf837ed93a71e106ca23f72dcb49ba77950b`
- 命令 `202`：`ev_17f2d6750b2d92e3063a524a4e96c1864914a9dbf230f58f8d4418e972fe8631`
- 区域条件：`ev_f7595fbad1ab35b4ac5bb1a4d5ed166fe26bab7b31becacc7d735552380497e7`
