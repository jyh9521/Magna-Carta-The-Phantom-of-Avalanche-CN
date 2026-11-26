# 镜头相对 XInput 与界面导航候选

记录日期：2026-10-14。本候选用于替代首轮坦克式方向键适配；4K、宽屏、标题画面与汉化数据保持不变，完整动作 60FPS 沿用既有候选。

## 静态分析边界（已验证）

锁定 `MCAlpha.dll` SHA-256：`5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`。

- **探索输入与玩家控制**：探索逻辑 `6b2d8` 在输入轮询后处理键鼠并更新场景（角色指针 `scene+1564`，主窗口 `+10c8`）；事件处理 `6e6d8` 以事件 `1`/`5` 转向、`9` 前进、`12` 停止，构成原版坦克操作（REA `ev_4a09b11f608153f6fa5e3ff8b19888348722143949586410ed789cd6e0bc94f1`、`ev_078c19477170d8be1e072f40c4ad26c458307637d2fc1dacf81e0e414a0cfacf`）。
- **玩家虚表槽位**：构造 `64440` 绑定虚表 `c11e4`，探索更新槽 `c12c0 → 6b2d8`、前进槽 `c1258 → 652b4`、方向槽 `c12a0 → 65504`。钩子仅作用于当前探索场景的当前玩家且返回点匹配 `6e781`，未知字节或身份直接拒绝。
- **原生方向与前进接口**：`65504`（`ret 0xc`）接收 12 字节向量并读取 X/Y 计算水平方向，`652b4` 生成原移动向量写入角色 `+16c..174` 并进入原生动作与碰撞流程，不直接改写坐标（REA `ev_1c6f61386cef8b72d3faab339fae968f86e4631f27746b6b6ee15b9bb5b442e6`、`ev_d0b9065d1534a8ab34fec155778bf4b2a8c2fcd4ad3b43f605fb29025d660516`）。
- **GUI 命中与独占窗口栈**：命中函数 `4e686` 遍历 `GUI+f8` 矩形链表（首 DWORD 为矩形指针，次 DWORD 为 `next`）并叠加 `GUI+24`/`+28`（REA `ev_4258c8e1a3e5b351a18c10dc5a737aa3629e01804a313eef47c6500b8a0875c4`、`ev_45918c6e2eee83289420b6b190ad56e570c3539492a7f481bc54f09f38e3d9a9`、`ev_7bb49d8228959a5ffa6d32eeab200fb0a6939ed61e4a18103c6d6978daad7cbf`）。GUI 管理器 `f220c` 的 `+34` 为独占窗口栈（计数 `+38`、头节点 `+3c`），存在独占窗口时优先导航顶层窗口并禁用探索摇杆（REA `ev_16a16f228705b7a06061586c3b8d31f6757618039749f14d835e5dc8b3c8916d`、`ev_24aa43181d3677e5252a317abcaeb58fdd5cda7af407b0d5237aa1bd203151ae`）。
- **可导航控件筛选**：21 类 GUI 的键盘分发槽原指向 `55134`。导航仅识别这些绑定类及原生可见/启用标志与命中矩形，保留已有原生方向键行为的控件，实际点击沿用原生鼠标分发。

## 键位映射方案

| 手柄控件 | 探索模式 | 菜单 / 对话框 |
|---|---|---|
| 左摇杆 / 十字键 | 镜头相对移动（方向连续，速度按推杆幅度缩放） | 按实际控件矩形导航（支持连发与循环） |
| 右摇杆 | 游戏内虚拟指针 | 游戏内虚拟指针（不移动系统鼠标） |
| `A` | 原 `Space` 交互 | 原左键点击（标题开场阶段映射为 `Space`） |
| `B` / `Start` | 原右键取消 / 菜单路径 | 原右键取消 / 菜单路径 |
| `X` | 原左键点击虚拟指针目标 | 原左键点击 |
| `Y` | 原 `Tab` 路径 | 原 `Tab` 路径 |
| `LB` / `RB` | 暂未绑定 | 界面左/右导航 |
| `LT` / `RT` | 暂未绑定 | 原滚轮字段（上/下滚动） |

输入在原生 `GetKeyboardState` 边界内合并，不使用 `SendInput` 或全局键鼠注入。真实键鼠始终优先；连接、断开、失焦或切换设备后均要求双摇杆与扳机回中一次。方向参考原逻辑相机视图，小幅推杆下的步频观感以及战斗、滚动列表和特殊交互均需实机逐项确认。

## 构建与独立验收入口

```powershell
cmake --build build/advanced-display-native --config Release --target workspace_profile workspace_launcher world_gamepad_fixture gamepad_ui_fixture camera_relative_input_fixture gamepad_cursor_fixture ui_focus_fixture modern_gamepad_fixture modern_input_probe
python tools/prepare_gamepad_trial.py --source build/disc-gate-game --native build/advanced-display-native/Release --locale locales/zh-CN --output build/xinput-modern-game
```

`--native-gamepad` 显式启用新路径并支持与高级显示组合（旧 `--modern-input` 仍与高级显示互斥）；未启用时清空 `MC_GAMEPAD_NATIVE`。预检支持 `-PrepareOnly` 与 `-VerifyOnly`。

独立入口目录 `build/xinput-modern-game` 包含：

- `Play-Xbox.cmd`：宽屏 4K + 完整动作插值候选 + 新 XInput。
- `Play-Xbox-30fps.cmd`：同画质 30FPS，用于隔离帧率影响。
- `Play-keyboard-mouse.cmd`：同显示/动作配置，关闭手柄模块。
- `Rollback-motion.cmd`：恢复候选基准配置（不改写存档与原正常副本）。

## 手动验收清单

1. 连接 Xbox/XInput 手柄，启动后将双摇杆回中并松开所有按钮一次。
2. 标题界面用十字键上下切换按钮、`A` 确认，用右摇杆移动指针并用 `A`/`X` 点击；确认禁用状态的“继续”按钮无法触发。
3. 读取存档进入探索：左摇杆四向与斜向直接朝画面对应方向移动，比较轻推/满推速度并检查墙边碰撞。
4. 逐项测试交互、`B`/`Start` 菜单、取消、状态、物品、存/读档、滚动列表及右摇杆指针命中精度。
5. 在战斗中逐项核对角色选择、技能与目标选择、发动及取消操作。
6. 测试键鼠交替、手柄断开重连与按住状态接入后的回中保护（`Alt+Tab` 鼠标问题另案处理）。

正常命中时，日志应包含 `MODERN_INPUT_READY route=native_world_and_ui`、`WORLD_GAMEPAD_READY`、`GAMEPAD_UI_READY`，以及首次探索与导航命中时的 `WORLD_GAMEPAD_APPLIED`、`GAMEPAD_UI_FOCUS_APPLIED`。
