# 战斗输入、伤害定位与长对白综合调查（2026-10-23）

本轮针对 2026-10-23 玩家集中反馈的五项问题完成离线定位、Win32 夹具与 Unicorn 原生回放（锁定 `MCAlpha.dll` SHA-256 `7e8649425217d3b99d52d11c679761a88c57b125c241b331aea5c25e00e3b15e`），各项专题详情如下：

1. **60Hz 连击短按丢失**：定位为额外呈现帧消息泵提前取出松开消息，已新增 `GetMessageA` 真实按下沿缓存并撤回关闭攻击者插值的旧候选（同时纠正战斗虚表 `c195c → c1960`），详见 [COMBO_INPUT_EDGE_REPAIR.md](COMBO_INPUT_EDGE_REPAIR.md)。
2. **战斗手柄输入链**：按真实战斗 GUI 模式分流（模式 1/7 保留 Space，模式 4/5/6 走原生左键控件，B/Start 走原生右键释放），详见 [BATTLE_GAMEPAD_CHAIN_REPAIR.md](BATTLE_GAMEPAD_CHAIN_REPAIR.md)。
3. **一次性连招辅助（F10 / R3）**：读取原生连击阶段、计数、tick 与 `0x23/0x24/0x25` 在精准窗内发送 Space 边沿（物理输入优先，离开战斗/失焦/断连取消；关闭手柄时 F10 仍可用），详见 [COMBO_ASSIST_CHAIN_REPAIR.md](COMBO_ASSIST_CHAIN_REPAIR.md)。
4. **战斗伤害数字定位**：补齐原 D3D 驱动缺失的光栅位置/有效标志查询并保留原生 Y 翻转与浮动，详见 [DAMAGE_PROJECTION_REPAIR.md](DAMAGE_PROJECTION_REPAIR.md)。
5. **长对白自动推进截断原声**：在 `phase 3` 等待计数归零且关联 Miles 原声仍在播放时暂缓切句（手动确认仍立即推进），详见 [DIALOGUE_AUTOPLAY_VOICE.md](DIALOGUE_AUTOPLAY_VOICE.md) 与 [DIALOGUE_REAL_CHAIN.md](DIALOGUE_REAL_CHAIN.md)。

## 共享模块更新、玩家小更新包与回归结果

```powershell
cmake --build build/native --config Release --parallel 4
python tools/update_runtime_modules.py apply --runtime runtime --module build/native/Release/workspace_profile.dll --record build/NEW-module-update
python tools/update_runtime_modules.py rollback --record build/NEW-module-update
python tools/build_text_runtime_update.py --runtime runtime --record build/NEW-module-update --output dist/NEW-feedback-update.zip
```

- 完整 Python 回归 779 项（1 项跳过）与 46 组离线检查均通过，证据保存于 `build/player-feedback-20261023/`。
- 面向 2026-10-22 统一测试包的小更新 `dist/MagnaCarta-feedback-update-20261023.zip` 仅含 12 份自有 DLL 与清单（支持 `Update.cmd -Action Verify/Install/CheckInstalled/Rollback -Runtime <共享目录>`），四态隔离验证通过，不触碰存档与个人设置。
