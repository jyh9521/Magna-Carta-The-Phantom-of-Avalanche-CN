# 许可与来源

> [!NOTE]
> 组件清单与归属记录规范见 [许可清单规范](docs/LICENSING_STANDARD.md)。本页及正式许可文件决定实际授权与署名，规范同步不改变既有许可条款。

## 1. 仓库与原创内容授权

- **原创代码与文档**：采用根目录 `LICENSE` 中的 **MIT** 许可证（文件内另有单独声明的除外）。
- **原创译文**：采用 **CC BY-SA 4.0**，详见 [LICENSE-translations.md](LICENSE-translations.md)。
- **商业游戏权利边界**：原始游戏文本、可执行文件、动态库、档案、媒体及专有字体的权利不因提取、修改或增量生成而转移。仓库仅分发源码、译文、补丁与增量变换数据，不分发完整商业 EXE/DLL、原始档案、商业媒体或专有字体。
- **独立历史与参考项目**：本仓库使用独立提交历史。英文汉化工具参考 [Nejuf/magnacarta](https://github.com/Nejuf/magnacarta)（版本与署名见 [运行调查](docs/RUNTIME_RESEARCH.md)），其 BSD-2-Clause 许可仅适用于上游原创工具，不覆盖商业游戏驱动。系列参考术语表只读引用，继承译名均记录来源与 commit。

## 2. 字体与字形覆盖

- **Noto Sans SC**：字形构建基于 Google Fonts 固定版本的 Noto Sans SC，来源锁见 `assets/font-sources/noto-sans-sc.json`，完整 SIL Open Font License 1.1 见 `assets/licenses/NotoSansSC-OFL.txt`。
- 仓库不提交完整轮廓字体或商业字库；衍生字形采用 `Locale Glyph Overlay`（原生位图）及 `Locale Glyph Coverage`（原生灰度覆盖与单色字形）名称，保留上游版权与 OFL 许可声明，不使用保留字体名称宣称原创。
- 原版游戏 `Font` 与 `Field` 文件仅以源摘要锁定的增量形式交付。

## 3. 图形兼容层与驱动研究输入

- **DDrawCompat v0.7.1**：已撤回的图形候选，固定源码 commit、0BSD 许可、发行资产 SHA-256 及使用范围见 [图形候选](docs/GRAPHICS_CANDIDATE.md)。第三方 DLL 仅存放于被忽略的本地研究/运行目录，不纳入仓库或玩家发布包。
- **dgVoodoo2 2.87.5**：后续独立试验使用，不作为开源组件描述，适用作者专有条款；来源与哈希见 [D3D11 候选](docs/D3D11_CANDIDATE.md)，未纳入项目 MIT，亦未捆绑或公开发行。
- **未更新驱动对照（`Drv_unpatched`）**：读取自 `Nejuf/magnacarta` 固定 commit，来源与哈希见 [未更新驱动对照](docs/UNPATCHED_DRIVER_TRIAL.md)。商业游戏驱动不因上游仓库包含而视为本项目 MIT 内容，仅保存在被忽略的本地研究与测试副本中，不提交也不再分发。

## 4. 视频压缩与标题美术

- **Bink1 离线压缩研究**：使用 RAD 官方 `RADTools.7z`（`https://www.radgametools.com/bnkdown.htm`），归档 SHA-1 `dace86bb00b755fea8a0002538fad79e3faebdd6`（1,101,490 字节）；2026.09 工具签名为 Epic Games Inc. 且验证有效，`radvideo64.exe` SHA-256 `b405986b11fdc214033bcf385f4c7c3d126a9899815391b96af955618139a1ce`。仅从归档提取本地压缩器，未运行安装程序，不捆绑或再分发工具及商业视频。命令参数依据官方帮助与 FAQ（`https://www.radgametools.com/binkhlp2.htm`、`https://www.radgametools.com/binkfaq.htm`），`/V100` 选择 Bink1、`/#` 不等待 Done 窗口。第三方工具不属于项目 MIT；字幕字体实例命名为 `Locale Video Overlay`，保留来源版权与 OFL 记录。
- **主界面标题美术**：中文艺术字标作为原创透明 RGBA 素材独立保存；背景修复仅提交源摘要锁定的增量，不提交完整原游戏背景。原画、品牌、版权字卡与名称权利归原权利人所有；设计与可复现构建见 [标题美术](docs/TITLE_ARTWORK.md)。

## 5. 桌面图标

桌面封装使用的 `MC.ico` 为用户提供的独立构建输入，SHA-256 为 `0bdb54b9098c2d53e060a81c9c280aa6b9729573c21e4bb0ab81b2b0d55fd3ce`。图标原文件不提交至仓库，内嵌至可执行文件不改变其权利归属。最终构建保留全部字体、兼容层及第三方模块的许可文件。
