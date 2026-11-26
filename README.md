# 《真名法典：冰之魅影》简体中文汉化 + 全面增强补丁

**Magna Carta: The Phantom of Avalanche Simplified Chinese Localization & Enhancement Patch**

初代 PC 版《真名法典：冰之魅影》（마그나카르타: 눈사태의 망령）的简体中文汉化与现代 Windows 兼容性增强工程。

## 当前状态与下载

- **v1.0 正式版**：[GitHub Release 发布说明与下载](https://github.com/jyh9521/Magna-Carta-The-Phantom-of-Avalanche-CN/releases/tag/v1.0)（玩家下载包为 `MagnaCarta-zh-CN-v1.0-release.zip`）。功能汇总、安装步骤、默认配置和快捷键见 [v1.0 使用说明](docs/RELEASE_V1.0.md)。
- **归档状态**：2026-10-27 项目完成开发并进入归档维护阶段。源码与文档保存在 GitHub，原盘镜像、构建输入、存档及本地证据另行妥善保存，恢复方式见 [归档交接说明](docs/ARCHIVAL_HANDOFF.md)。
- **汉化覆盖**：结构化译文目录共 4,137 个字段（4,091 条译文、46 条明确保留项），并配套图片、视频、字库及原生运行模块的重建工具。
- **桌面入口**：当前源码对应编译式桌面入口 **revision 4**，支持根目录配置文件、按需 UAC 提权、完整运行输入校验及旧版安装配置迁移。
- **实机反馈**：2026-10-25 已收到此前完整补丁的通关反馈；后续地图与桌面入口修订的离线检查和游戏实测记录均保存在 `docs/` 下对应文档中。

> [!NOTE]
> 仓库源码以及 GitHub 自动生成的 `Source code` 压缩包仅供开发与构建参考，不能直接作为玩家补丁使用。玩家请直接从 Release 页面下载 `MagnaCarta-zh-CN-v1.0-release.zip`。

## 玩家快速说明

解压 `MagnaCarta-zh-CN-v1.0-release.zip` 到游戏目录后：

- 运行 `Configure.exe` 调整游戏根目录下的 `enhancements.json` 配置。
- 运行 `Game.exe` 启动游戏。运行日志写入当前用户的本地缓存目录。
- 若存在旧版用户目录配置或旧版 `config/` 配置，首次启动时会自动迁移；根目录已有 `enhancements.json` 时以根目录配置为准。

完整安装、排查与卸载回滚步骤见 [v1.0 使用说明](docs/RELEASE_V1.0.md) 与 [编译式桌面入口说明](docs/COMPILED_DESKTOP_RELEASE.md)。

## 开发与从源码构建

从 [构建说明](BUILDING.md) 开始，按需选择对应层级：

1. **干净源码检出验证**：安装公开 Python 依赖，运行源码树检查与微型测试夹具；无需游戏原盘或旧构建缓存。
2. **编译式桌面封装重建**：从当前 C# 源码编译 `Configure.exe`、`Game.exe` 和 `DesktopRuntime.dll`；如需打包完整玩家补丁，还需准备摘要锁定的外部输入。
3. **原生模块与资源管线**：原版资源、轮廓字体、生成头文件与本地实机输入需另行准备，克隆仓库后不包含这些忽略目录。

## 仓库目录结构

| 目录 | 说明 |
| --- | --- |
| `locales/zh-CN/` | 源绑定译文、术语表、语言配置与原创美术素材 |
| `tools/` | 文本提取、校验、字库、资源重建与打包工具 |
| `src/` | 原生兼容模块、编译式桌面入口与配置界面源码 |
| `patches/`、`assets/` | 补丁计划、项目素材与来源/许可记录 |
| `tests/` | 自动化回归测试、微型样本与可选原生资源回放 |
| `docs/` | 文件格式、逆向分析、专项修复与历史构建记录 |

`build/`、`dist/`、`out/`、`runtime/`、`game/` 为本地输入或构建产物目录，仓库不提交完整商业游戏、存档、缓存或构建产物。

## 文档导航

- **构建与协作**：[构建与依赖](BUILDING.md) · [贡献与版本管理](CONTRIBUTING.md)
- **翻译与术语**：[翻译规范](TRANSLATING.md) · [术语表](GLOSSARY.md) · [中文风格](locales/zh-CN/STYLE.md)
- **逆向与格式**：[技术说明](TECHNICAL.md) · [文件格式](docs/FILE_FORMATS.md) · [技术陷阱](docs/PITFALLS.md)
- **资源管线**：[全文管线](docs/FULL_TRANSLATION_PIPELINE.md) · [媒体管线](docs/MEDIA_LOCALIZATION.md)
- **状态与历史**：[已知问题与历史证据](docs/KNOWN_ISSUES.md) · [历史构建记录](docs/BUILD_HISTORY.md)

历史研究工具与回归测试均已保留，方便追溯文件格式、失败路径与修复依据；历史实验命令不作为当前默认操作。新增其他语言时只需独立维护 `locales/<locale>/` 数据，无需重写通用工具。

## 维护规范

本项目文档已接入汉化工程基准 **2.1**（纯文档规范同步，不改变现有补丁版本、发布包内容或实机验收状态）。参与维护前建议先阅读 [维护入口](AGENTS.md) 与 [规范迁移说明](docs/MIGRATION.md)，再按具体任务查阅 [工程规范](docs/LOCALIZATION_STANDARD.md)、[验收标准](docs/ACCEPTANCE.md) 及 [README 写作规范](docs/README_STANDARD.md)。

## 许可与致谢

- **仓库与参考**：本项目采用独立仓库与提交历史。英文汉化工具参考 [Nejuf/magnacarta](https://github.com/Nejuf/magnacarta)（署名 Talbain / Lakuuna、Sobodash、Nejuf），固定引用版本与验证范围见 [运行调查](docs/RUNTIME_RESEARCH.md)。
- **授权范围**：原创代码与文档采用 MIT 许可证，原创译文采用 CC BY-SA 4.0，字体与第三方组件遵循各自原许可。原始游戏文本与商业资源不受上述原创授权覆盖。详见 [许可与来源](LICENSING.md) 及 [译文许可](LICENSE-translations.md)。
