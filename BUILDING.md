# 源码构建与验证

> [!NOTE]
> 通用构建规范、安装恢复及验收标准分别见 [构建规范](docs/BUILD_STANDARD.md)、[安装与恢复](docs/INSTALLATION_STANDARD.md) 和 [验收标准](docs/ACCEPTANCE.md)。本页记录本作实际构建输入、命令与验证方法；旧阶段构建命令已归档至 [历史构建记录](docs/BUILD_HISTORY.md)，不再作为当前默认步骤。

## 1. 源码与发布包状态

- **v1.0 正式版**：采用编译式桌面入口 revision 4，玩家发布包为 `MagnaCarta-zh-CN-v1.0-release.zip`。
- **标题版本标识**：采用原生双行标识；文案源、全角色模块刷新与离线回放说明见 [标题版本标识](docs/TITLE_VERSION_LABEL.md)。
- **玩家入口**：下载、功能清单与安装步骤见 [v1.0 发布说明](docs/RELEASE_V1.0.md) 与 [GitHub Release](https://github.com/jyh9521/Magna-Carta-The-Phantom-of-Avalanche-CN/releases/tag/v1.0)；本页面向开发者与源码维护者。

干净克隆的仓库可直接运行源码树检查、微型测试夹具与编译式桌面回归；如需从源码完整重建玩家补丁包，则必须准备下文列出的外部输入。GitHub 仓库不包含原版游戏文件、已验收覆盖包、图标、运行数据或生成头文件。源码回归通过仅代表工具与封装逻辑正常，不等同于全量资源从零重建或游戏内实机画面验收。

## 2. 干净源码检出验证

### 环境要求

- Windows 10/11
- Python 3.12+（实际验证环境为 Windows + Python 3.14）
- Git
- 桌面集成测试另需系统自带的 .NET Framework 4.x、WPF 及 Windows PowerShell 5.1
- 编译原生模块另需 Visual Studio 2022 Build Tools（桌面 C++ 工作负载）、Windows SDK 及 CMake 3.20+（编译目标必须为 **Win32**）

### 运行验证

在新克隆的仓库根目录执行：

```powershell
git clone https://github.com/jyh9521/Magna-Carta-The-Phantom-of-Avalanche-CN.git
cd Magna-Carta-The-Phantom-of-Avalanche-CN
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r tools/requirements-dev.txt
$env:PYTHONPATH = ''
$env:PYTHONDONTWRITEBYTECODE = '1'
.\.venv\Scripts\python.exe -B -X utf8 tools/check_source_tree.py
.\.venv\Scripts\python.exe -B -X utf8 -m unittest discover -s tests -p 'test_*.py'
```

- `tools/requirements-dev.txt` 统一汇总三份固定版本依赖清单，不依赖 `runtime/dependencies`。
- 测试须串行运行：桌面集成夹具共享原生进程空闲检查，并行执行会导致互相干扰。
- 测试使用微型夹具编译桌面入口，覆盖设置迁移、错误版本拒绝、提权调度、完整包审计与回滚。依赖商业资源或预构建原生夹具的用例在输入缺失时会显式跳过（跳过不计为通过）；准备齐对应输入后重跑同一命令即可补全验证。

仅验证编译式桌面入口（从当前 C# 源码编译测试用 EXE/DLL 并使用微型载荷运行，不生成玩家包，也不启动游戏）：

```powershell
.\.venv\Scripts\python.exe -B -X utf8 -m unittest discover -s tests -p 'test_compiled*.py'
```

## 3. 完整桌面覆盖包的外部输入与打包

| 输入项 | 身份与用途 | 是否随源码提供 |
| --- | --- | --- |
| 本地初版 `MagnaCarta-zh-CN-v1.0.zip` | SHA-256 `44875140bcb101c017aa3759a3570f80949d8d1f7b99ad41989977f70eb38911`；含 814 项已验收变更及旧封装清单 | 否（历史构建输入，非当前玩家附件） |
| `MC.ico` | SHA-256 `0bdb54b9098c2d53e060a81c9c280aa6b9729573c21e4bb0ab81b2b0d55fd3ce`；桌面可执行文件图标 | 否（需显式指定文件路径） |
| 共享运行输入目录 | `runtime.json`、清单登记的 `modules/`、`maps/`、`config/` 等文件及 `data/` 固定输入（构建器逐项校验摘要） | 否（不可用空目录代替） |
| 兼容资源计划 | `assets/release/baseline-compatibility.json`；绑定原版清单与 297 项资源身份 | 是 |
| 桌面与语言源码 | `src/desktop/`、`src/configuration/`、`locales/zh-CN/` | 是 |

> [!IMPORTANT]
> `--runtime` 不是可选缓存：当前地图与完整输入均来自该清单，省略后会构建出基于旧输入的不同组合。`--source-game` 可额外指定匹配的固定游戏输入（默认读取共享目录的 `data/` 子目录）。遇到未知或缺失输入时构建器会立即中止。

准备好全部外部输入后，在源码根目录执行（请将示例路径替换为实际绝对路径，工作目录与输出 ZIP 必须为全新路径）：

```powershell
$Python = (Resolve-Path .venv/Scripts/python.exe).Path
$Accepted = 'C:\INPUTS\MagnaCarta-zh-CN-v1.0.zip'
$Icon = 'C:\INPUTS\MC.ico'
$Runtime = 'C:\INPUTS\shared-runtime'
& $Python -B -X utf8 tools/build_compiled_release.py --source $Accepted --source-sha256 44875140bcb101c017aa3759a3570f80949d8d1f7b99ad41989977f70eb38911 --icon $Icon --runtime $Runtime --compatibility-plan assets/release/baseline-compatibility.json --work build/desktop-rebuild --output dist/MagnaCarta-zh-CN-v1.0-rebuilt.zip
if ($LASTEXITCODE -ne 0) { throw 'Desktop build failed' }
& $Python -B -X utf8 tools/verify_compiled_release.py --archive dist/MagnaCarta-zh-CN-v1.0-rebuilt.zip --icon $Icon --report build/desktop-rebuild/package-audit.json
if ($LASTEXITCODE -ne 0) { throw 'Package audit failed' }
```

- 构建器编译两份 EXE 与公共 DLL，保留已验收资源并补齐固定依赖；最终 ZIP 不包含外置脚本、XAML 或松散清单。
- 审计器逐项校验归档结构、清单、图标、814 项游戏资源与 488 项固定输入。
- 由于托管编译时间戳、构建提交标识与许可文档差异，同一功能版本跨环境构建的 ZIP 哈希可能不同。建议保留 `build-report.json`、`package-audit.json` 与 ZIP SHA-256 以便逐项比对。
- 玩家侧桌面入口行为与原生预检方式详见 [编译式桌面入口](docs/COMPILED_DESKTOP_RELEASE.md)。

## 4. 原生模块与资源管线

原生模块工程位于 `src/runtime/CMakeLists.txt`。完整构建需传入以下生成头文件与数据源参数，而非仅运行默认 CMake 配置：

| CMake 参数 | 生成入口与来源 |
| --- | --- |
| `NATIVE_FONT_DATA_HEADER` | `tools/build_font_coverage.py`（固定字槽映射、轮廓字体、原生字体、地点译文与源锁引擎） |
| `SYSTEM_MESSAGE_RULES_HEADER` | `tools/build_system_messages.py`（系统消息计划、同一字槽映射与源锁模块） |
| `OPENING_LAYOUT_DATA_HEADER` | `tools/build_opening_layout.py`（开篇资源与 `locales/zh-CN/opening-layout.json`） |
| `SCALED_FONT_DATA_HEADER` | `tools/integrate_scaled_font.py --cache CACHE --header NEW_HEADER`（已验证高清字模缓存） |
| `STORY_CAPTION_SOURCE_ROOT` | 匹配的 Field/SED 源资源（CMake 自动调用 `tools/build_story_captions.py` 生成字幕头） |
| `TITLE_VERSION_CATALOG` | 默认 `locales/zh-CN/title-version.json`（生成双行版本文字头，复用原生字体） |

字体来源锁与许可见 `assets/font-sources/noto-sans-sc.json` 和 `assets/licenses/NotoSansSC-OFL.txt`。请勿重排已冻结的私有字槽，也不要用默认空映射替代完整模块。字形与系统消息细节见 [原生映射](docs/NATIVE_GLYPH_MAPPING.md)、[灰度覆盖](docs/UI_READABILITY_FIX.md)、[系统消息](docs/SYSTEM_MESSAGES.md) 及 [高清字模](docs/SCALED_FONT_COVERAGE.md)。

```powershell
cmake -S src/runtime -B build/native -A Win32 "-DNATIVE_FONT_DATA_HEADER=C:/INPUTS/headers/native_font_data.h" "-DSYSTEM_MESSAGE_RULES_HEADER=C:/INPUTS/headers/system_message_rules.h" "-DOPENING_LAYOUT_DATA_HEADER=C:/INPUTS/headers/opening_layout_data.h" "-DSCALED_FONT_DATA_HEADER=C:/INPUTS/headers/scaled_font_binding.h" "-DSTORY_CAPTION_SOURCE_ROOT=C:/INPUTS/source-game" -DWORKSPACE_EXE_SHA256=6046b29600b5e009903b3495bd11df0b4d89fc3545adde028193ea9fbff8d4de -DLOCALE_ENGINE_SHA256=7e8649425217d3b99d52d11c679761a88c57b125c241b331aea5c25e00e3b15e
cmake --build build/native --config Release --target workspace_profile workspace_launcher
```

- 原生模块编译完成后，须通过对应部署工具更新清单，不要直接将新 DLL 覆盖进已锁定的清单目录。
- 完整资源构建顺序：原版版本核验 → [文本与字体](docs/FULL_TRANSLATION_PIPELINE.md) → [图片/视频/模块](docs/MEDIA_LOCALIZATION.md) → [地图](docs/MINIMAP_F9_TEST.md) → 原生模块 → 覆盖包审计。
- 仓库保留所有历史阶段工具与技术记录，但未提供将上述全部外部输入从零一键生成完整玩家包的单一脚本。

## 5. 仓库清理与产物保留

- 源码仓库保留全部有效测试、逆向记录、语言数据、原创素材、来源许可及历史重建工具。
- `tools/check_source_tree.py` 会拦截误提交的构建产物、游戏副本、缓存、失效文档链接及冗余 `.gitkeep` 占位符。
- 本地历史生成产物可通过 `Clean-generated.cmd` 或 `tools/cleanup_release.py` 先预览再清理；清理过程会保留共享运行数据、存档、原盘、必要构建输入、回滚证据及最新正式发布包。
- 提交与推送流程见 [贡献说明](CONTRIBUTING.md)。
