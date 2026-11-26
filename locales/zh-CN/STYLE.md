# Personal Chinese Translation Style

This document captures the maintainer's Chinese-language punctuation and style preferences. Apply it to Simplified or Traditional Chinese catalogs selected by the project while keeping generic engine code locale-neutral. Other locales define separate punctuation policies.

## Sentence-Ending Punctuation Rule

> 故事文本、人物对话以外的文本里，只要一句话中间没有逗号和顿号，这个句子的最后就不要加句号。

Operational rules:

1. **Classify by content, not resource name**: `story` and `dialogue` are exempt; `other` follows this rule. Resolve any `unknown` classification before approval.
2. **Evaluate per logical sentence**: Do not judge an entire record, paragraph, or file as a single unit.
3. **Comma definitions**: A comma means `，` or `,`; an enumeration comma means `、`.
4. **Omit trailing full stop**: If a sentence contains none of those marks, omit its trailing full stop `。` (and any ASCII `.` acting as a sentence-ending full stop).
5. **Commas permit but do not force full stops**: Having a comma or enumeration comma allows standard punctuation choices without requiring a trailing full stop.
6. **Preserve other punctuation and non-sentence dots**: Keep question marks, exclamation marks, ellipses, decimal points, version numbers, file paths, extensions, and other non-sentence dots intact.
7. **Ignore invisible tokens**: Skip verified invisible control/formatting tokens when locating the visible sentence ending, while preserving the tokens verbatim.
8. **Quotes, brackets, colons, and semicolons**: A closing quote or bracket after a full stop does not exempt that full stop. A colon or semicolon does not count as a comma.

The rule operates on logical sentences rather than visual line breaks. A newline or ellipsis alone does not prove a new sentence has begun; preserve both without discarding an earlier comma in the same sentence. Independent messages or ellipsis-ended sentences should be split into verified spans when context establishes a boundary.

The plain-text checker treats `。！？!?` and unambiguous ASCII sentence-ending periods at the current quote/bracket depth as sentence boundaries. Punctuation inside a nested quote does not reset the enclosing sentence, and commas in a preceding sentence do not exempt the following one. Mixed narrative/UI strings require role-specific spans, and ambiguous quotes or periods require manual review rather than blind global deletion.

## Examples

| Role | Before | Result |
| --- | --- | --- |
| other | 保存成功。 | 保存成功 |
| other | 请选择一个存档。 | 请选择一个存档 |
| other | 提高攻击力；持续十秒。 | 提高攻击力；持续十秒 |
| other | 保存完成，请继续。 | 保存完成，请继续。 |
| other | 获得药草、铁矿石。 | 获得药草、铁矿石。 |
| other | 保存完成，请继续。按键返回。 | 保存完成，请继续。按键返回 |
| other | 「保存成功。」 | 「保存成功」 |
| other | 是否覆盖？ | 是否覆盖？ |
| other | 正在加载…… | 正在加载…… |
| other | 版本 1.2.3 | 版本 1.2.3 |
| other | 保存完成，〈换行〉请继续。 | 保留句号；换行属于同一句的排版 |
| other | 保存完成，请稍候……然后继续。 | 保留句号；省略号属于同一句 |
| other | 请确认，选择“成功！”按钮。 | 保留末尾句号；内层感叹号不切断外层句子 |
| story | 夜色渐深。 | 夜色渐深。 |
| dialogue | 我马上回来。 | 我马上回来。 |

System, tutorial, and item-description strings normally use `other`; lore passages or spoken tutorial lines may be classified as `story` or `dialogue` based on actual content. Never insert artificial commas solely to keep a trailing full stop.

## 本项目适配与验证

本次文档同步未改动现有译文、locale JSON、检查脚本或构建产物。旧版检查器的通过记录不能证明完全符合新版逐逻辑句规则（差异见 [迁移记录](../../docs/MIGRATION.md)）。后续编辑相关文本时，先按内容分类并补充游戏控制码与可见文本 span 的适配及正反用例；适配完成前逐条人工复核，不直接用旧版自动脚本批量回写。

回归用例应至少覆盖：中英文逗号、顿号、冒号/分号不豁免、同记录多句、换行/省略号不自动断句、嵌套引号、混合故事/系统片段、受保护 token、小数/版本号/文件名以及有歧义的 ASCII 末尾点。存在歧义时标记为待复核，保留问号、感叹号、省略号与机器语法；有意例外须记录字符串 ID、理由及维护者批准。

README 与其他项目说明的解释性正文不受游戏内句号规则约束；引述的游戏译文与翻译示例仍须遵守该规则，错误/修改前示例须明确标注。

## 项目用语与排版

继续沿用 [TRANSLATING.md](../../TRANSLATING.md) 中约定的术语源、人物口吻、字体、换行、数值与单位格式。新增其他语言时应在各自的 `locales/<locale>/` 目录维护规则，不将中文规则写入通用引擎代码。
