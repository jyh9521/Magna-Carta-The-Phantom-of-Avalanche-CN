# v1.0 · 《真名法典：冰之魅影》简体中文汉化 + 全面增强补丁

**Magna Carta: The Phantom of Avalanche Simplified Chinese Localization & Enhancement Patch**

面向初代 PC 版《真名法典：冰之魅影》的简体中文汉化与现代 Windows 增强补丁。v1.0 将全量汉化、高清宽屏、流畅度增强、区域地图、战斗连招辅助与兼容性修复整合为单一覆盖包，解压即可使用，无需叠加历史测试补丁。

- **[项目原始发布页 · 伯翎飞云](https://blog.blfy.cc/posts/magna-carta-the-phantom-of-avalanche-cn/)**

## 1. 主要内容

### 简体中文汉化

- **剧情与资料文本**：覆盖主线、支线、教程及人物、地点、物品、技能等全部结构化文本（4,137 个字段：4,091 条译文、46 条明确保留项）。
- **界面与系统提示**：汉化菜单、存取档、装备、战斗反馈与系统提示文字/图片，配套私有字槽编码、灰度覆盖与排版修正。
- **标题与视频文字**：原创中文标题字标、4K 标题背景及开场/Game Over 视频字幕，完整保留原版配音与音轨。
- **标题版本标识**：右下角以原生字体和描边显示 `Original: v1.04a` 与 `CN Localization & Enhancement Patch: v1.0.0`。
- **显示细节打磨**：清理旧字残影、修复跨图拼接标题、长句收尾、黑幕剧情字幕与高分辨率高清字形。

### 画面与流畅度增强

- **高分辨率与 16:9 真宽屏**：支持 1080P、2K、4K 与自适应分辨率，扩展水平视野而非拉伸画面。
- **多窗口模式**：支持全屏、窗口化（可独立选择窗口分辨率）与无边框窗口化。
- **30 / 60 帧切换**：60 帧模式涵盖人物、怪物通用模型与镜头平滑插值，同时保持原版 33 ms 游戏逻辑与事件节奏不变。
- **免光盘启动与现代 Windows 兼容**：内置匹配版本免盘启动、图形/切窗兼容、完整运行依赖及旧安装兼容资源。

### 地图、操作辅助与体验修复

- **区域地图（`F9`）**：覆盖 174 个区域线稿，在小地图、全屏半透明地图与关闭间循环切换。
- **随机遇敌开关（`F5`）**：随时开关探索随机遇敌，不影响剧情战斗、强制战斗与已进入的战斗。
- **战斗连招辅助（`F10` / `F11`）**：支持普通连招（`F10`）与暴走模式连招（`F11`）一次性精准辅助。
- **核心缺陷修复**：整合对白即时补全、长对白等语音收尾、战斗菜单宽屏断言、伤害数字投影与技能镜头数字显隐、探索碰撞防卡墙与连招声道池扩展等修正。

### 编译式桌面配置与启动

- **`Configure.exe`**：图形化配置工具，支持调整显示/帧率、恢复默认、入口预检与直接启动。
- **`Game.exe`**：直接启动游戏，并内置安装完整性检查与原版回滚命令。
- 全部逻辑编译封装，无需安装 Python 或运行外部脚本；个人配置保存在游戏根目录 `enhancements.json`（覆盖更新不重置配置、不移动存档）；在 `Program Files` 等受保护目录中按需请求管理员授权，日志与缓存存放于当前用户本地目录。

## 2. 下载与安装

下载附件：**`MagnaCarta-zh-CN-v1.0-release.zip`**（不含完整游戏本体，需自备匹配版本的原版游戏；GitHub 自动生成的 `Source code` 压缩包为工程源码，非玩家补丁）。

1. 退出游戏与配置工具，妥善保留一份独立的原版备份与个人存档备份。
2. 将 `MagnaCarta-zh-CN-v1.0-release.zip` 的**全部内容**解压至 `MagnaCarta.exe` 所在目录并覆盖同名文件（保持目录结构）。
3. 运行 `Configure.exe`，点击“检查入口”，通过后按需调整选项并保存。
4. 点击“启动游戏”或直接运行 `Game.exe`。

> [!NOTE]
> **默认配置：1080P / 无边框窗口化 / 60 帧**。运行环境要求 Windows 10/11 及系统自带 .NET Framework 4.x / WPF。旧版补丁用户直接完整覆盖即可，无需手动清理旧脚本。

## 3. 快捷键与范围说明

| 快捷键 | 功能说明 |
| --- | --- |
| `F5` | 开启 / 关闭随机遇敌（每次启动默认开启） |
| `F9` | 小地图 → 全屏半透明地图 → 关闭 |
| `F10` | 普通连招辅助 |
| `F11` | 暴走模式连招辅助 |

- 区域地图为线稿参考（非寻路导航，多层几何可能叠合，`0084`/`0096` 区域暂不显示）。
- v1.0 面向键鼠操作，手柄与自由视角研究功能未纳入正式发行。
- SOFTMAX Logo、开发人员名单、部分装饰文字及旧存档角色名按原样保留。
- 此前完整补丁已收到通关反馈，后续桌面封装与地图呈现修订均通过离线回归；不同硬件、显示器或特定场景如遇问题欢迎附日志反馈。

## 4. 排错与恢复原版

如遇入口检查失败，请核对解压层级与覆盖完整性，勿混用不明 DLL 或重复叠加旧测试包。在游戏目录打开终端可执行以下维护命令：

```powershell
.\Game.exe --check-installed
.\Game.exe --verify-only
.\Configure.exe --self-test
```

如需恢复原版游戏文件，准备独立且匹配版本的原版备份目录后执行（保留存档、个人设置、显示 INI 与检查工具）：

```powershell
.\Game.exe --check-baseline "D:\原版备份目录"
.\Game.exe --rollback "D:\原版备份目录"
```

- 排查碰撞或声音问题时，可用 `Game.exe --without-test-candidates` 启动稳定对照；排查动作或显示问题时，可在配置工具中切换 30 帧对比。
- 运行日志位于 `%LOCALAPPDATA%\MagnaCarta\Installations\<安装标识>\cache`。反馈问题请附版本、场景、复现步骤、显示设置、截图与日志，提交至 [项目原始发布页](https://blog.blfy.cc/posts/magna-carta-the-phantom-of-avalanche-cn/) 或 [GitHub Issues](https://github.com/jyh9521/Magna-Carta-The-Phantom-of-Avalanche-CN/issues)。

## 5. 源码与致谢

仓库保留完整结构化译文、资源工具、原生模块、自动化测试与技术文档；开发者构建流程见 [BUILDING.md](https://github.com/jyh9521/Magna-Carta-The-Phantom-of-Avalanche-CN/blob/main/BUILDING.md)。感谢英文汉化项目 [Nejuf/magnacarta](https://github.com/Nejuf/magnacarta)（Talbain / Lakuuna、Sobodash、Nejuf）的开源参考；字体及第三方组件许可详见 [LICENSING.md](https://github.com/jyh9521/Magna-Carta-The-Phantom-of-Avalanche-CN/blob/main/LICENSING.md) 与包内 `licenses/` 目录。
