# 编译式桌面入口与 v1.0 封装修订

> [!IMPORTANT]
> **当前正式版覆盖包**：`MagnaCarta-zh-CN-v1.0-release.zip`（desktop revision 4），已整合完整汉化、修复模块、固定运行依赖、旧安装兼容资源与按需 UAC 入口，无需叠加任何单项修复包。源码构建入口与外部输入说明见 [BUILDING.md](../BUILDING.md)；下文中的历史路径（如 `V:`）与早期单项记录仅供追溯。

## 1. 设计与模块边界

2026-10-25 起，配置界面、启动路由与覆盖包校验全部从外置 PowerShell 迁入 C# 编译程序集，保留底层原生兼容模块：

- `src/desktop/CompiledEntry.cs`：`Configure.exe` 与 `Game.exe` 桌面入口。
- `src/desktop/Configuration.cs`：WPF 设置界面、直接点选、保存、恢复默认与子进程状态反馈。
- `src/desktop/RuntimeCore.cs`：配置校验、启动路由、资源摘要核对与回滚。
- `modules/DesktopRuntime.dll`：上述公共实现，所有静态资源（图标、标题图、XAML、语言目录、显示预设、52 字节配置模板与两份清单）均以 `mc/` 前缀内嵌程序集，分发包不再携带外置脚本、`config/`、`runtime.json` 或 `Overlay-Manifest.json`。
- 运行时仅依赖 Windows 自带 .NET Framework 4.x / WPF，不再依赖 PowerShell；原生模块、地图与字体仍作为运行数据保留。公共 DLL 不在自身内嵌清单做递归自摘要，完整归档由最终 ZIP SHA-256 校验（摘要用于完整性校验，不等同于代码签名）。

v1.0 覆盖包通过 [GitHub Release](https://github.com/jyh9521/Magna-Carta-The-Phantom-of-Avalanche-CN/releases/tag/v1.0) 发布，玩家使用说明见 [RELEASE_V1.0.md](RELEASE_V1.0.md)。

## 2. 配置文件路径与界面布局

- **设置与日志**：当前配置保存于游戏根目录 `enhancements.json`；日志与临时缓存位于 `%LOCALAPPDATA%\MagnaCarta\Installations\<安装目录标识>\cache\`（标识为标准化安装路径的 UTF-8 SHA-256 前 16 位）。根目录已有配置优先；缺失时依次尝试从旧用户目录配置或旧 `config/enhancements.json` 导入（保留旧文件不删除），均缺失时生成默认值（`1080P / 无边框窗口化 / 60 帧`）。损坏配置直接报错，不静默重置；存档位置与游戏目录显示 INI 保持原位置。
- **窗口布局**：默认 `720×600 DIP`（较初版 `790×670` 收紧），支持小工作区滚动与窗口化尺寸选择；顶部栏采用 `* / 220 / *` 对称列使 LOGO 严格居中；底部快捷键改为单行横排（相邻项间隔两个空格）：

```text
F5切换随机遇敌  F9切换小地图  F10普通自动连招  F11暴走模式自动连招
```

## 3. 玩家命令与恢复

```powershell
./Configure.exe
./Game.exe --verify-only
./Game.exe --check-installed
./Game.exe --check-baseline "ORIGINAL_GAME"
./Game.exe --rollback "ORIGINAL_GAME"
./Game.exe --without-test-candidates
```

- `--verify-only` 执行预检且不启动游戏；`Configure.exe --self-test` / `--verify-only` 仅执行隐藏 WPF 自检。
- `--rollback` 先预检全部被覆盖资源的原版摘要，再恢复原版文件并清理新增文件，同时保留用户配置与存档（非跨文件事务，中途 I/O 失败可按日志排查）。
- 覆盖解压至旧版脚本安装时不会自动删除旧脚本；确认新入口正常后，可将旧 `config/`、`Start.ps1`、`Verify-Overlay.ps1`、`runtime.json` 与 `Overlay-Manifest.json` 移出备份。

## 4. 历史 centered 封装与安全告警记录

```powershell
python tools/build_compiled_release.py --source dist/MagnaCarta-zh-CN-v1.0.zip --source-sha256 44875140bcb101c017aa3759a3570f80949d8d1f7b99ad41989977f70eb38911 --icon V:/MC.ico --runtime runtime --work build/compiled-release-v1-header --output dist/MagnaCarta-zh-CN-v1.0-desktop-centered.zip
python tools/verify_compiled_release.py --archive dist/MagnaCarta-zh-CN-v1.0-desktop-centered.zip --icon V:/MC.ico
python -m unittest discover -s tests -p test_compiled_desktop.py
python -m unittest discover -s tests -p test_configuration_material.py
```

- 审计工具校验 ZIP CRC、外置源码缺失、资源清单、原生 ICO 帧、窗口图标与 814 项游戏资源（使用 `ReflectionOnlyLoadFrom`，不执行被审计程序集）；集成测试须串行运行以避免触发全局原生进程空闲保护。
- **2026-10-25 安全软件告警记录**：测试机安全软件拦截并删除了临时反射校验程序 `native-preflight/OwnedEntry.exe`（报 `HEUR:Trojan/MSIL.Loader.d`，属临时测试工具，不在分发包中）。该次真实原生入口校验按未执行记录；正式包文件审计不等同于杀毒软件扫描通过。
- 回归与布局迭代记录（1,076 项全套通过，顶部栏居中容差 `0.5 DIP` 等）保存于本地 `runtime/maintenance/compiled-desktop-v1-20261025/`。

## 5. 包外基础库版本差异与错误提示改进（2026-10-26）

- **现场定位**：centered 包内 938 项载荷全部匹配，但目标目录原有包外 `Asura.dll` 为 499,712 字节（SHA-256 `f9b6c605843add37eb527f3bccc696b7c041715956d98d102fdd459ccf020795`），而增强模块要求 516,096 字节（SHA-256 `f81e7c458d43b77210311499b39b9be2c4895e3a3b356d2e848b6e84210d2557`）。
- **改进**：`Game.exe --check-installed` 同步校验全部内嵌基础输入（可变显示 INI 除外），摘要不匹配日志同时打印期望值与实际值；配置界面读取本轮新写入的 `Game.log` 首行直接显示不匹配文件名。本轮覆盖 1,081 项测试（1,078 通过、3 跳过），证据保存于 `runtime/maintenance/entry-hash-repair-20261026/`。

## 完整统一覆盖与旧安装兼容（2026-10-26）

为彻底消除对安装目录现存基础库或旧版资源的隐性依赖，构建器将全部必要依赖纳入统一包：

- 枚举源清单 53 项原生二进制并合并运行输入，形成 191 项固定依赖（较前版增加 57 项），取消“包外但原版清单存在”的回退。
- 全量比对发现旧安装另有 130 项原版资源缺失、167 项内容不同；全部 **297 项**路径与摘要记录在 `assets/release/baseline-compatibility.json`，按受支持基线补齐，不改动既有的 814 项汉化/修复资源。统一包共含 **488 项**固定输入（总计 2,115 项文件、182,457,991 字节，72 个 PE 导入模块全部可解析；原版清单 11,784 项中 1,168 项由 ZIP 提供，10,616 项原位核对无差异）。
- `tools/verify_unified_overlay.py` 在最小稀疏目录复现旧 `Asura.dll` 退出 `1`，单次覆盖统一 ZIP 后真实原生预检与 24 组显示预检全部退出 `0`，306 项硬链接独立回滚恢复旧行为。全套回归 `1,094` 项通过（3 项跳过，603.390 秒）；并清理 14 项过时 ZIP 释放 1,057,028,889 字节，证据位于 `runtime/maintenance/complete-overlay-20261026/`。

## 6. 根目录设置与按需 UAC（Revision 4，2026-10-26）

针对受保护目录（如 `Program Files`）中 `DDrawCompat-MagnaCarta.ini` 无写权限抛出 `UnauthorizedAccessException` 的问题，revision 4 引入按需提权机制：

- **写入探测与提权**：`Configure.exe` 与 `Game.exe` 在迁移设置、加锁或开日志前，先以 `DeleteOnClose` 探针检测根目录创建权及现有设置/INI 写入权。权限不足且未提权时，经 `ShellExecute/runas` 重启同一入口并透传绝对路径、配方、参数及原调用者 `LOCALAPPDATA`（避免跨账户读错设置）。
- **克制边界**：EXE 内嵌 `asInvoker` 清单禁用 VirtualStore，绝不修改目录或文件 ACL；已提权实例不递归重启；取消 UAC 返回退出码 `1223` 并给出明确提示；仅首次运行生成 `enhancements.json`（不打入 ZIP，重复覆盖不重置设置）；写入前临时解除并恢复只读属性。
- **只读命令免提权**：`--check-installed`、`--check-baseline` 与配置隐藏自检不请求 UAC；`Game.exe --verify-only` 因验证真实 INI 写入事务，在受保护目录中按需请求 UAC 但不启动游戏。

```powershell
$env:PYTHONPATH=(Resolve-Path runtime/dependencies).Path
python tools/build_compiled_release.py --source dist/MagnaCarta-zh-CN-v1.0.zip --source-sha256 44875140bcb101c017aa3759a3570f80949d8d1f7b99ad41989977f70eb38911 --icon ICON_PATH --runtime runtime --compatibility-plan assets/release/baseline-compatibility.json --work build/compiled-release-v1-uac --output dist/MagnaCarta-zh-CN-v1.0-unified-uac-20261026.zip
python tools/verify_compiled_release.py --archive dist/MagnaCarta-zh-CN-v1.0-unified-uac-20261026.zip --icon ICON_PATH
python -m unittest discover -s tests -p "test_compiled*.py"
```

- **验证结果**：全套 `1,106` 项（3 项跳过）及 9 项真实 Windows ACL 权限回归全部通过；归档 2,115 项中仅两份桌面 EXE、`DesktopRuntime.dll` 与说明 4 项变动，其余 2,111 项与前一完整统一包逐字节一致。详细记录位于 `runtime/maintenance/display-access-20261026/VERIFICATION.txt`（系统 UAC 交互与游戏实测由人工验收）。
