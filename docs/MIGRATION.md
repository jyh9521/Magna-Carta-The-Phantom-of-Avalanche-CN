# 汉化基准 2.1 迁移记录

- **日期**：2026-11-17
- **仓库**：`Magna-Carta-The-Phantom-of-Avalanche-CN`（分支 `main`，迁移前提交 `c4b9e16170c53858a01f42ae1f52021291c85218`）

## 1. 迁移范围

本轮将通用汉化工程基准 2.1 文档与任务入口纳入 Git 管理（保留商业原件、生成产物与私有数据的 `.gitignore` 边界）。此次为纯文档规范同步，不改动既有译文、数据结构、程序、测试、构建配置、正式许可、发布包或历史通关反馈；当前项目状态继续由 [README.md](../README.md) 与 [ARCHIVAL_HANDOFF.md](ARCHIVAL_HANDOFF.md) 维护。

## 2. 单一事实来源映射

| 主题 | 现行文档入口 |
| --- | --- |
| 通用工程原则、输入身份与多语言分层 | [LOCALIZATION_STANDARD.md](LOCALIZATION_STANDARD.md) |
| 验收门槛、覆盖率与完成声明 | [ACCEPTANCE.md](ACCEPTANCE.md) |
| 数据语义与翻译工作流 | [DATA_CONTRACT.md](DATA_CONTRACT.md)、[TRANSLATION_STANDARD.md](TRANSLATION_STANDARD.md) |
| 项目术语、数据入口与编辑约定 | [TRANSLATING.md](../TRANSLATING.md) |
| 中文句号与标点风格 | [locales/zh-CN/STYLE.md](../locales/zh-CN/STYLE.md) |
| 构建规范 / 实际构建命令 | [BUILD_STANDARD.md](BUILD_STANDARD.md) / [BUILDING.md](../BUILDING.md) |
| 安装、升级与恢复规范 | [INSTALLATION_STANDARD.md](INSTALLATION_STANDARD.md) |
| 字体、图片与媒体本地化 | [ASSET_LOCALIZATION.md](ASSET_LOCALIZATION.md) |
| 研究规范 / 项目技术事实 | [RESEARCH_STANDARD.md](RESEARCH_STANDARD.md) / [TECHNICAL.md](../TECHNICAL.md)、[FILE_FORMATS.md](FILE_FORMATS.md)、[PITFALLS.md](PITFALLS.md) |
| 问题生命周期 / 项目已知问题 | [ISSUE_STANDARD.md](ISSUE_STANDARD.md) / [KNOWN_ISSUES.md](KNOWN_ISSUES.md) |
| README 写作与校验规范 | [README_STANDARD.md](README_STANDARD.md) |
| 组件清单规范 / 项目正式许可 | [LICENSING_STANDARD.md](LICENSING_STANDARD.md) / [LICENSING.md](../LICENSING.md) |

## 3. 句号规则与旧检查器差异

- 后续中文文本编辑以 [STYLE.md](../locales/zh-CN/STYLE.md) 的**内容角色 + 逐逻辑句**规则为准，旧版“无其他标点”“多句整段豁免”“按排版行切句”不再作为现行标准。
- 旧实现 `tools/normalize_prompt_punctuation.py` 与 `tests/test_prompt_punctuation.py` 自动化适配状态记为 `not_run`，仅作历史阶段重放；在新适配与正反回归用例就绪前，不批量使用旧脚本改写译文。
- README 及说明文档的解释性正文不受游戏内句号规则约束；引述的游戏译文与示例仍须遵守。

## 4. 基准 2.1 来源指纹

| 基准源文件 | SHA-256 |
| --- | --- |
| `AGENTS.md` | `df23644a0e05a03cf75637fd18bf10c0f40cabf04e20b2ca0e6fcaa99e0378ac` |
| `BUILDING.md` | `1275df2ec0f6ffeb6cea61daa80fe029936e506215817a2c4b5c49d54761d394` |
| `TRANSLATING.md` | `238a1499b008465a38508ef204a05c451741c3b3288e981e04a79b81eea254fa` |
| `TECHNICAL.md` | `115ff100e97c0a9280cd0beb369050c1c82624e11c2ef63e7d6fdd7a30c8b1b6` |
| `LICENSING.md` | `3baa7ac2a9d51fb0c0db7b6b09c63eeb1c860adfd9cc853948a2c8411e272aef` |
| `locales/zh-CN/STYLE.md` | `aaaf61479b726b38e2fbb8f03b1f44b236e34c1804f101bf75951b2c1eb12ca6` |
| `docs/LOCALIZATION_STANDARD.md` | `e9364c20605fc72191265e9d23e2bc13762a2847277ebc65b86dba30b5cf44e7` |
| `docs/ACCEPTANCE.md` | `68d1e7da63be7074b34ad4b4d7dd8f5c5aa9ea43f0c55be4e5beaca9da0b524b` |
| `docs/DATA_CONTRACT.md` | `f24ed1579c346330e0a6e16bfc41273bfd15801e94322de0df2b1a515d48c339` |
| `docs/INSTALLATION_STANDARD.md` | `90299ea6f0d89ce792b6c224ef8c2a1ffcab699c0d3da293f05a0a6cf20b02e5` |
| `docs/ASSET_LOCALIZATION.md` | `bb37be474398f8ac6f41370d745ced4167902d7700c867bcfc1dcd864b080138` |
| `docs/README_STANDARD.md` | `13f08811aa5148dc8c419af9c8932eeadbf005d1b71e108b9a32a7793f8aa63d` |
| `docs/FILE_FORMATS.md` | `44ee525a41821f6a523a983c90bf44026336265ac4983b7d5c822ace08ec705c` |
| `docs/PITFALLS.md` | `3b995fa73cc2d1705b4b535c6c2fbf8c8db06a6a8a58ea4164cb54edd06773ae` |
| `docs/KNOWN_ISSUES.md` | `abc45e1b86946e3680c48757f958e16d7c835463e9d4ab6a764de88a31a6435b` |
| `docs/MIGRATION.md` | `1009093f2399edb417896a3b0b2c361289bad7f1e99f7567497c52f2040bfadd` |
