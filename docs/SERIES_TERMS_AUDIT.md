# 跨作品术语对照：首轮 SGI 范围与后续人物世界观审查

## 后续人物与世界观术语范围

首轮 SGI 范围记录保留在后文。后续已完成 110 个人物、地点、组织与世界观设定用词的审查，并登记至结构化术语表及根目录 [GLOSSARY.md](../GLOSSARY.md)：其中 101 项本作中文译名已定稿，9 项待定。跨作品“系列同一性”与“本作用词定稿”分字段独立记录，当前确认继承 0 项、自动合并 ID 0 项；另有 525 个结构名称已单独语义审查，暂不直接据候选回写。

| 韩文完整词面 | 固定参考行 | 复用中文词面 | 语义核对状态 |
|---|---:|---|---|
| 칼린츠 | 25 | 卡林兹 | 本作全名卡林兹·杰尔比南及第 7 组身份独立记录，同名不自动视作同一人物 |
| 라드린느 | 192 | 拉德琳娜 | 本作全名含莫蕾·伦·吉拉特，参考全名含米莉娅·欧文，不合并身份 |
| 지라트 | 142 | 吉拉特 | 本作为王国名，参考表为人物/商店语境，不强制视作同一实体 |
| 마라카트 | 183 | 马拉卡特 | 本作政治集团与太阳纹章关系，跨作品对应待复核 |
| 바이에르 | 157 | 拜耶尔 | 本作政治集团与月之纹章关系，不按地名/魔法师标签自动确认 |
| 카르타 | 229 | 卡尔塔 | 本作力量承载/组合及象形文字，与参考系统机制需语义比对 |
| 마그나 카르타 | 389 | 真名法典 | 标题词面与本作禁忌仪式含义分离，不将全部“卡尔塔”替换为标题 |
| 마그나카르타 | 167 | 真名法典 | 无空格源形独立记录，不合并资源 ID |
| 신기 | 168 | 神器 | 本作力量承载武器状态与参考含卡恩融合物含义分别保留 |

仅复用中文词面时，不标记为“继承自《真红的圣痕》”。每条记录均保留实际 FPB 上下文 ID 与固定参考行号；源文已明确给出“妖石”“灵印”“灵印士”等汉字对应时以源文证据为准，不采用未经核实的英文二次译名覆盖。

## 固定参考来源

- **参考仓库**：[jyh9521/Magna-Carta-Tears-Of-Blood-CN](https://github.com/jyh9521/Magna-Carta-Tears-Of-Blood-CN)
- **固定文件**：[GLOSSARY.md](https://github.com/jyh9521/Magna-Carta-Tears-Of-Blood-CN/blob/7c1d155ced5770458d02e2bd7d61b865565a3996/GLOSSARY.md)
- **固定 Commit**：`7c1d155ced5770458d02e2bd7d61b865565a3996`
- **文件 SHA-256**：`9263d0138d1698c25f49f5a5f4015a9bfeec9915a8b2deb936c0947c62615507`（锁定元数据位于 `locales/zh-CN/reference-terms.json`）

完整参考副本仅保存在忽略目录 `build/` 中，仓库内不另行维护上游译名副本。参考表中的“已统一”代表该作既定译名，但不能自动推导两作概念一致；对照时坚持完整短语优先、同名异义分离，显示名、内部 identifier 与资源 ID 互不自动合并。

## 首轮 SGI 输入与结果（2026-10-12）

输入为原版 `Sgi/0000.sgi`（SHA-256：`13adf18b88d94bcddd1c444e4ce11175c1a0390396ee475ccae94a17f62fa0a8`），而非写入“中文”的探针文件。

- 原样提取 87 个名称，完整保存 `resource`、`ordinal`、`identifier`、独立记录 ID、字段偏移、原始 CP949 十六进制与解码文本（`target` 初始为空），原始字节往返一致且不裁剪空白。
- 从固定参考主术语表解析出 2,021 条记录（性别/代词表不混入名称表）。
- 完整源文精确匹配候选 0、已确认共享概念 0、自动合并 ID 0，87 条均保持 `pending`。本轮不做子串、相似度、大小写或括号后缀归一化匹配，拼写变体、英文名与实际语义均留待后续人工核对。
- 同步建立本作 [GLOSSARY.md](../GLOSSARY.md) 初表。

## 构建与校对命令

需 Python 3.12+，无新增第三方依赖。工具校验参考文件 SHA-256 与锁定值一致，避免在线变动静默影响结果。

```powershell
Invoke-WebRequest -Uri https://raw.githubusercontent.com/jyh9521/Magna-Carta-Tears-Of-Blood-CN/7c1d155ced5770458d02e2bd7d61b865565a3996/GLOSSARY.md -OutFile build/reference-GLOSSARY.md
python tools/audit_series_terms.py --sgi ORIGINAL/Sgi/0000.sgi --glossary build/reference-GLOSSARY.md --lock locales/zh-CN/reference-terms.json --catalog build/sgi-catalog.json --report build/series-comparison.json
python -m unittest discover -s tests -p "test_*.py"
```

输出文件须为新路径；工具仅提取与比对，不修改游戏、参考表或资源 ID。完整 catalog 与复核报告不提交仓库。

## 已确认概念的自动一致性检查

显式决策通过 `--decisions DECISIONS.json` 传入，待检查译文通过 `--translations TRANSLATIONS.json` 传入，两者均为列表且所有 `id` 必须来自当前 catalog（拒绝重复或未知 ID）。

决策项格式示例（`reference_line` 填写固定版本实际行号）：

```json
{
  "id": "RESOURCE:name:ORDINAL:IDENTIFIER",
  "relation": "confirmed_shared",
  "source": "EXACT_CURRENT_SOURCE",
  "reference_line": 0,
  "reference_source": "EXACT_REFERENCE_SOURCE",
  "evidence": "CONCEPT_MATCH_EVIDENCE"
}
```

确认跨作品共享概念时，须附匹配依据并保留原名，且参考项状态必须为“已统一”；工具直接读取参考项既定中文，不接受英文译名覆盖，也不因字符串相同自动生成确认决策。

译文项格式为 `{"id": "RECORD_ID", "target": "TARGET_TEXT"}`。已确认共享项若使用不同中文，工具将写入 `conflicts` 并返回退出码 `2`；待复核项不强制套用参考译名。当源文或参考定位变化时，旧决策会被拒绝并要求重新复核。

## 自动验证与后续步骤

原有 119 项单元测试全部通过，新增 15 项测试（合计 134 项通过），覆盖固定哈希、完整 commit、主表识别、转义分隔符、同名异义、完整词匹配、证据要求、旧决策拒绝、已统一状态、继承一致性与冲突检测、待复核不强制、重复 ID 及原始字段保护。

后续工作将依次推进其他专名资源定位、英文/语义依据补充、共享概念人工确认与术语表更新，再接入正式翻译导入。
