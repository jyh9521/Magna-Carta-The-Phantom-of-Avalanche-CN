# 增强配置工具（早期 Windows Forms 版）

> [!NOTE]
> **历史文档**：2026-10-16 起配置界面已升级为 WPF Material 3 风格（详见 [CONFIGURATION_MATERIAL.md](CONFIGURATION_MATERIAL.md)），并进一步迁入编译式 C# 桌面入口（详见 [COMPILED_DESKTOP_RELEASE.md](COMPILED_DESKTOP_RELEASE.md)）；共享布局入口衔接记录见 [CONFIGURATION_SHARED_ENTRY.md](CONFIGURATION_SHARED_ENTRY.md)。本页保留 2026-10-14 初版 Windows Forms 配置工具设计与验证记录。

## 1. 初版界面与选项（`schema=1`）

使用 Windows 自带 PowerShell + Windows Forms 构建，通用逻辑位于 `src/configuration/`，语言文本位于 `locales/<locale>/configuration-ui.json`：

- **显示预设（5 项）**：1440×1080 原比例、2880×2160 原比例、3840×2160 宽屏，以及 1080 行 / 宽屏 4K 的 60Hz 呈现候选。
- **完整动作插值候选**：仅在选择 60Hz 预设时可勾选，30Hz 时自动关闭并禁用。
- **现代 XInput 候选**：独立开关，默认关闭；关闭不影响汉化与显示预设。
- 界面不放未实现的占位开关；`enhancements.json` 严格校验四字段（`schema`、`display_profile`、`motion60`、`native_gamepad`），采用临时文件 + 原子替换 + 回读校验，不写注册表。

## 2. 按钮行为与状态区分

- **保存设置 / 恢复默认**：默认恢复为 4K 宽屏、30 FPS、键鼠，不触碰存档。
- **检查入口 / 启动游戏**：前者仅执行版本与配置预检不启动游戏；后者调用匹配原生入口，运行期间禁用控件。脚本结果严格区分 `launcher_invoked`、`verify_only` 与 `game_started`。

## 3. 历史构建与验证命令

```powershell
python tools/prepare_configuration_trial.py --source build/disc-gate-game --native build/advanced-display-native/Release --locale locales/zh-CN --output build/configurable-modern-game
powershell.exe -NoProfile -ExecutionPolicy Bypass -STA -File build/configurable-modern-game/.advanced-runtime/Configure.ps1 -SelfTest
powershell.exe -NoProfile -ExecutionPolicy Bypass -STA -File build/configurable-modern-game/.advanced-runtime/StartEnhanced.ps1 -VerifyOnly
```

隐藏表单自检覆盖 12 个控件、5 个选项、值转换与门槛逻辑；五份配置均通过 `VerifyOnly` 预检。
