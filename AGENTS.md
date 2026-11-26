# Magna-Carta-The-Phantom-of-Avalanche-CN 维护入口

本仓库按可复用、多语言本地化工程维护。动手前先阅读 [README](README.md) 与 [规范迁移记录](docs/MIGRATION.md)，确认当前版本状态与事实来源。

## 按任务查阅文档

| 任务类型 | 推荐阅读 |
| --- | --- |
| 工程架构 / 新语言 / 输入核验 | [本地化工程规范](docs/LOCALIZATION_STANDARD.md) |
| 翻译 / 回填 / 校对 | [项目翻译说明](TRANSLATING.md)、[翻译工作流](docs/TRANSLATION_STANDARD.md)、[数据合同](docs/DATA_CONTRACT.md)、[中文风格](locales/zh-CN/STYLE.md) |
| 字体 / 图片 / 字幕 | [资源本地化规范](docs/ASSET_LOCALIZATION.md) 及对应专题研究文档 |
| 文件格式 / 补丁 / 运行时 | [技术说明](TECHNICAL.md)、[文件格式](docs/FILE_FORMATS.md)、[研究规范](docs/RESEARCH_STANDARD.md)、[技术陷阱](docs/PITFALLS.md) |
| 构建 / 安装 / 恢复 | [源码构建说明](BUILDING.md)、[构建规范](docs/BUILD_STANDARD.md)、[安装规范](docs/INSTALLATION_STANDARD.md) |
| 验收 / 发布 / 问题排查 | [验收标准](docs/ACCEPTANCE.md)、[问题生命周期](docs/ISSUE_STANDARD.md)、[已知问题](docs/KNOWN_ISSUES.md)、[许可与来源](LICENSING.md) |
| README / 文档维护 | [README 写作规范](docs/README_STANDARD.md) 及对应事实来源文档 |

## 协作与执行准则

1. 先核对当前分支状态、未提交改动、实际输入与既有工具，按任务范围推进，不重复返工历史成果。
2. 保留原版输入与可运行基线；先做可复现的小范围验证，再在独立副本上操作。
3. 保持通用工具、游戏适配层与 `locales/` 语言数据分离，保留稳定 ID、源摘要绑定、未知字段与既有术语。
4. 运行相关测试并如实记录命令、输入、输出、退出码与恢复方式；离线测试通过不等同于游戏内实机验收。
5. 同步更新单一事实来源文档；报告实际验证层级、改动范围、遗留项与恢复手段。

项目专属约定与已批准例外优先于通用默认规范；若存在冲突须显式说明，不以旧阶段规则静默覆盖现行中文风格。文档规范同步本身不改变已发布补丁、许可或历史验收结果。提交前检查实际文件清单，保留无关工作区改动；完整原版游戏、存档、私有构建输入与本地缓存一律留在本地。
