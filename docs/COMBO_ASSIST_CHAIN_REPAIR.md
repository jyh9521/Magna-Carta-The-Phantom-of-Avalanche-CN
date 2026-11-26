# 一次性连招辅助：原生判定链修正

> [!NOTE]
> 暴走模式节奏现已新增 **F11** 辅助，普通连招 **F10 / R3** 保持本文所述的精准窗算法；暴走独立计时与 0/3/6 节奏详见 [F11 暴走辅助](RAGE_COMBO_ASSIST.md)。

## 1. 根因分析与三态对照

旧版辅助按宽松接受窗中心发送第二、三次确认。核查真实 `ValueData/0001.val`：`0x23 = 10` 为节拍间隔，`0x24 = 6` 为接受窗，`0x25 = 2` 为精准窗。因此旧序列 `[0, 12, 22]` 虽然触发三次接受，却全部错过半开精准窗 `[10, 12)` 与 `[20, 22)`。

| 构建阶段 | 原生记录 tick | 成功数 | 精准标志 | 最终动作 |
| --- | --- | ---: | ---: | ---: |
| 原源码构建 | `0 / 12 / 22` | 3 | 0 | 10 |
| 修正源码构建 | `0 / 10 / 20` | 3 | 1 | 7 |
| 独立副本恢复原源码重编 | `0 / 12 / 22` | 3 | 0 | 10 |

- 以上输入为普通攻击动作 3 的真实 ABI 记录（能量等级 3 / 消耗等级 0）；精准路径产生原生 popup `kind 3` 与音效 `0x239`，普通成功音效为 `0x237`。由于失败按键也可能递增计数，仅看 `count=3` 不足为凭。
- **同期修复的两项生产缺陷**：
  1. **手动优先接管**：原输入合并位于辅助之后，持续按住 A/X 会覆盖松键帧；现改为物理 Space 与手柄 A/X 均优先接管并取消辅助。
  2. **同场景生命周期取消**：战斗场景地址可复用；现当 `actor`/`action` 变化、`tick`/`count` 回退、离开 Field 模式、失焦、设备断开或切换设备时立即取消请求，返回后需重新触发按下沿。

## 2. 原生闭环验证与锁定输入

`combo_assist_chain_fixture` 编译生产 `modern_gamepad.cpp` 与 `battle_input.h`，实际安装并撤回键盘/消息 IAT，每个轮询周期向原生指令提供完整 256 字节键盘快照，串联完整原生链：`33 ms 任务调度与消息泵 → 键盘计数 → GUI 分发 → a2f7a 战斗监听 → a3681 连击处理 → a14b2 计时 → a1764 结算 → a57a0 精准判定 → a58ba 动作选择 → a7303 后续动作`（真实执行 `a40df/a412d`、`8e0ef`、`b5b0e/b5967`）。

- `MCAlpha.dll`：`7e8649425217d3b99d52d11c679761a88c57b125c241b331aea5c25e00e3b15e`
- `ValueData/0001.val`：`1433183acb6763aae110e6b1da7362704c9be30978eef7b6dbe46fd44edff58c`
- `Abi/0000.abi`：`4ec8bf4949f3a2cc62a15e0a7b0b57ab34fd641e05c60999c131703303fd0a85`
- `Att/0000.att`：`557dece3f750327e4826064e435951994241d87980a3a8ee5ed82f4b233f7916`

30/60Hz × F10/R3 四条正例均获得精准结算；A/X 持续按住、失焦与断连八条负例仅保留首击，不被误补成精准；双 IAT 关闭后逐字节与页保护精确恢复。

## 3. 构建、重放与用法

```powershell
cmake --build build/native --config Release --target workspace_profile combo_assist_chain_fixture combo_assist_context_fixture battle_input_fixture
python tools/replay_combo_assist_chain.py --sample runtime/data/MCAlpha.dll --values runtime/data/ValueData/0001.val --abilities runtime/data/Abi/0000.abi --bridge build/native/Release/combo_assist_chain_fixture.exe --report build/NEW-assist-chain.json --expect-perfect --include-negative
python -m unittest discover -s tests -p 'test_combo*.py' -v
```

- **操作方法**：先选定普通攻击与目标，松开 Space / A / X，再轻按一次 `F10`（或已启用手柄的 `R3`）；辅助不代选菜单，按住不连发，关闭手柄时 `F10` 仍可独立工作且不加载 XInput。
- **回归汇总**：完整 Python 回归 846 项通过（1 项跳过），连招专用 10 项、身份传递 12 条原生正反例、生产辅助类 46 项及输入上下文 14 项均通过；详细证据位于 `build/combo-assist-chain/VERIFICATION.txt`。

## 4. 增量与累计测试包

- **增量包**：`dist/MagnaCarta-combo-assist-update-20261023.zip`（仅含 12 份自有模块与清单，使用 `Update.cmd -Action Verify/Install/CheckInstalled/Rollback -Runtime <共享目录>`）。
- **面向 2026-10-22 统一包的累计包**：`dist/MagnaCarta-feedback-assist-update-20261023.zip`（9,650,972 字节，SHA-256 `f8dad7517e55a4eebdd51ce93d868c2e2111be08862e360422079272533c861a`），四态隔离验证通过，证据位于 `build/feedback-assist-release/VERIFICATION.txt`。
