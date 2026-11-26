# 60Hz 战斗短按边沿修正

## 1. 输入锁定与验证方法

- `MCAlpha.dll` SHA-256：`7e8649425217d3b99d52d11c679761a88c57b125c241b331aea5c25e00e3b15e`
- `ValueData/0001.val` SHA-256：`1433183acb6763aae110e6b1da7362704c9be30978eef7b6dbe46fd44edff58c`（实际配置 `0x23=10`、`0x24=6`，不改动原生判定窗）
- 原生指令在 Unicorn 中执行，Win32 键盘队列与音画设备使用显式夹具，不启动商业游戏或注入系统按键。

## 2. 根因机制与同墙钟差分

战斗主循环 `8ae8a` 经 `8aebc → cdc4` 执行 33 ms 固定逻辑，在 `8aec4` 绘制后通过 `8afda → bdbe` 排空消息队列（循环 `PeekMessageA` / `GetMessageA` / `TranslateMessage` / `DispatchMessageA`），而原生键盘采样 `2f95` 仅在 33 ms 逻辑帧中运行。60Hz 解锁额外绘制帧的同时多跑了一次消息泵，导致短按的按下与松开消息可能在两次逻辑采样之间全部出队；依据 [Microsoft GetKeyboardState 文档](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getkeyboardstate)，下一次采样只看到松开状态，Space 计数无法达到 1，GUI 不发 `0x13` 按下事件，`a3681` 漏掉该次操作。

示例（20 ms 按下、40 ms 松开）：30Hz 在 33 ms 取出按下，66 ms 采样仍见按下；60Hz 在 50 ms 额外帧已提前取出松开，66 ms 采样丢失边沿。三次短按（按下 `20 / 400 / 760 ms`，松开 `40 / 420 / 780 ms`）差分如下：

| 路径 | 原生处理时刻 (ms) | 原生记录 tick | 成功声音次数 |
| --- | --- | --- | ---: |
| 30Hz 原版 | `66 / 433 / 800` | `0 / 11 / 22` | 3 |
| 60Hz 原版 | `433` | `0 / 未记录 / 未记录` | 1 |
| 60Hz 修正 | `66 / 433 / 800` | `0 / 11 / 22` | 3 |

33 种短按相位扫描中，原版 30Hz 与 60Hz 各捕获 20 种（其中 13 种仅 30Hz 收到、60Hz 丢失），修正后 33 种全部捕获；过早按键负对照仍保持失败，不将窗外按键延迟凑数。

## 3. 修复边界与早期假设纠正

- **边沿缓存**：原生 `GetMessageA` 返回桥仅记录消息泵取出的真实 Space 按下沿并原样透传消息，下一次原生战斗键盘采样消费一次（长按重复消息不新增边沿），在退出场景、失焦、键盘失败或超时时清空。不自动连击，不修改伤害、速度、判定窗、配置或存档。
- **战斗作用域**：由真实战斗调用栈与构造写入的虚表 `c1960`（纠正此前误用的 `c195c`，后者为前一虚表末槽）建立，供战斗输入与辅助共用；首次普通攻击允许 `active=1, timed=0`。
- **撤回旧降采样候选**：上一轮关闭当前攻击者插值的兼容候选已移除，`battle_rhythm_fixture` 改为验证保留平滑插值。
- **反证记录**：通用节点 `+4/+8` 为更新、`+c/+10` 为绘制；Combo 数字 `ab371` 与通用计时 `4c7c6` 均在更新链，额外绘制不会使其倍速；成功/失败音效由 `a3681` 触发，并非额外绘制的预测节拍。

## 4. 复现命令与更新包

```powershell
cmake --build build/native --config Release --parallel 4
cmake -S src/runtime -B build/battle-edge-bridge -A x64 -DBATTLE_EDGE_BRIDGE_ONLY=ON
cmake --build build/battle-edge-bridge --config Release
python tools/replay_battle_message_queue.py --sample runtime/data/MCAlpha.dll --values runtime/data/ValueData/0001.val --latch-bridge build/battle-edge-bridge/Release/battle_edge_bridge.dll --report build/NEW-combo-queue.json
```

- 桥接 DLL 仅含自有边沿类，架构须与运行回放的 Python 一致；详细三态验证（旧源失败 / 修正通过 / 恢复旧源失败）保存在 `build/combo-root-cause/VERIFICATION.txt`。
- 玩家小更新包：`dist/MagnaCarta-feedback-combo-update-20261023.zip`（面向 2026-10-22 统一包）与 `dist/MagnaCarta-combo-edge-update-20261023.zip`（面向前序反馈更新），均仅替换 12 份自有 DLL 与清单，通过 `Update.cmd -Action Verify/Install/CheckInstalled/Rollback` 管理，活动目录回滚记录为 `build/combo-root-cause/deployment-final`。
