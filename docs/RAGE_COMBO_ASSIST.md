# F11 暴走连招辅助

## 1. 操作说明

- 普通节奏继续使用 **F10 / R3**，暴走模式（Apocalypse）使用 **F11**（手柄关闭时键盘 `F11` 仍独立工作，不加载 XInput）。
- 选定攻击与目标后按一次对应辅助键（包含启动节奏的首次原生 Space，已手动首击且时间充足时亦可接管）。
- 每次按键仅服务当前一次攻击；手动按 Space/A/X、失焦、切入菜单/结果页、切换场景/角色/动作、计时回退或同时按下 F10 与 F11 均取消请求。

## 2. 原生暴走机制与 0/3/6 节奏

普通模式使用 `scene+1dcc/1de0/1ddc` 与 `ValueData` 键 `23/24/25`（默认精准记录 `0/10/20`）；暴走为独立分支：

| 字段 / 键 | 原生含义 |
| --- | --- |
| `scene+1de8` / `1dec` / `1df0` / `1df4` | 暴走启动标志 / 按键时间数组 / 已确认次数 / 暴走逻辑 tick |
| `ValueData 39` / `3a` / `3b` | 完成时限（10 tick）/ 确认次数（3 次）/ 最佳等级余量（4 tick） |

- `A412D` 检查技能记录 `+54` 含 `ApocalypseAbility` 且能量等于键 `38`（原版 `3`）时进入暴走；`A3681` 记录确认，`A14B2` 递增时钟，`A519D–A5296` 判定评级（全部确认须在 `<= 10 - 4 = 6` tick 内才达最佳 `grade 3`）。
- **有符号计数器约束**：初版 `0/2/4` 节奏仅留 1 帧松键，导致原生计数器从 `1 → -1 → 0` 未回到 `1` 而漏发按下事件；最终采用 **`0/3/6`** 节奏（每次按下间隔 2 帧松键，第三次恰落在含端点 `6` tick 内），不强写计数器。
- 静态 REA 证据：`ev_517f78079c5e1e4150e9afe0ee4dbd163e8b221d4a8610cc82a1c7d64e64ea75`、`ev_1ea0a854f141d0824417f2b6fe809b965df59aef81b73b4e37f26012e17117ef`；源摘要锁定沿用 [COMBO_ASSIST_CHAIN_REPAIR.md](COMBO_ASSIST_CHAIN_REPAIR.md)。

## 3. 原生闭环验证与玩家增量包

```powershell
cmake --build build/native --config Release --target workspace_profile combo_assist_chain_fixture battle_input_fixture combo_assist_context_fixture
python tools/replay_rage_combo_assist.py --data runtime/data --bridge build/native/Release/combo_assist_chain_fixture.exe --report build/NEW-rage.json --expect-success
python -m unittest discover -s tests -p 'test_rage_combo_assist.py' -v
```

- 8 份 `ApocalypseAbility` 记录（`13→199, 14→200, 22→213, 30→205, 38→201, 46→202, 54→204, 62→203`）在 30/60Hz 共 16 组正例均达成 `0/3/6` 与 `grade 3`，完整回归 869 项（1 项跳过）通过，证据保存在 `build/rage-combo/`。
- 玩家增量包 `dist/MagnaCarta-rage-F11-update-20261023.zip` 面向已安装继续游戏修复包的共享目录（独立目录 `RageCombo-F11-20261023` 与 `.rage-combo-f11-20261023`），解压后双击 `Update-F11.cmd` 看到 `REPAIR PASS` 即完成安装。
