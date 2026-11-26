# 八角色普通攻击与 F10/F11 伤害显示链

## 1. 画外目标数字子节点残留缺陷（2026-10-25）

在完整执行技能脚本、战斗模型命中帧与原生镜头回放时，定位到第三个独立显示缺陷：

- **根因**：`AA2D1` 在即时锚点为 `(-1, -1)` 时仅对弹字对象调用 `Hide(-1)`，但数值图形 `popup+F4` 及其数字子节点另挂在战斗 GUI 下，未同步隐藏；仅隐藏数值父控件也不够，因为各数字子节点拥有独立的绘制标记。
- **复现**：角色 `3`、普通攻击 `14`、EFS `192` 双敌人原生指令回放的第 11 逻辑帧中，目标 `7` 的 `107` 伤害在画外，目标 `72` 的 `47` 伤害在画内。修复前仍提交 **5** 个数字（正确应为 **2** 个，多出的 3 位系画外目标残留）。
- **修复**：`damage_projection.cpp` 在伤害弹字虚表 `C19B0+28 = C19D8` 增加 4 字节守卫替换，在执行原生 `Hide`/`Show` 后同步隐藏或恢复数值控件及其最多 16 个数字子节点，不改动伤害值、浮动轨迹、数字资源、生命周期或其他目标的数字。原 12 处 `CALL` 与新虚表项纳入同一安装事务；新就绪标记为 `revision=numeric_visibility_v3 digit_visibility=popup_state`。
- **三态对照**：原始源码复现 `5/2` 差异，新源码仅提交 `2` 位并在回切入画后恢复，独立副本回滚源码重编后重新出现 `5/2` 差异。

## 2. 40 条显示链回放矩阵

回放严格走完原生链路：

1. 从原生保存分支获取 8 名角色，经 `B1B94(row, 0)` 取得各自初始普通攻击。
2. F10 / F11 经编译后生产输入适配器执行原生按键计数、处理、计时、评级与后继技能选择（同时修复旧 F10 回放固定技能 3 的缺口）。
3. 执行对应 ATT / EFS 加载、条件/异步等待、目标解析、移动/转向、显隐、CAM 加载与逐帧推进（每五帧插入一次受控回切检验画外隐藏与重现，并恢复源镜头状态）。
4. 通过 `B1CB1(row, 1)` 加载真实战斗模型，完整覆盖动画 `kind 9` 命中（`3EA50 → 476A8 → 403 → 401`）与 `EFS 800 → 401` 两条伤害路径。
5. 经 `8C1EB` / `8E810` 结算与 `A9EF0` 构造弹字，走完完整原生浮动/销毁生命周期及 FDI/BGR 数字绘制，由原生模型可见 Draw、ASURA 矩阵与驱动投影独立计算预期坐标。

| 角色 ID | 战斗模型 | 普通攻击 | F10 最高后继 | F11 后继 | 另执行的两级后继 |
| ---: | ---: | ---: | ---: | ---: | --- |
| 0 | 321 | 13 | 132 | 199 | 130、131 |
| 3 | 320 | 14 | 135 | 200 | 133、134 |
| 2 | 32 | 30 | 141 | 205 | 139、140 |
| 1 | 35 | 22 | 138 | 213 | 136、137 |
| 4 | 165 | 38 | 144 | 201 | 142、143 |
| 6 | 78 | 54 | 150 | 204 | 148、149 |
| 5 | 124 | 46 | 147 | 202 | 145、146 |
| 20 | 97 | 62 | 155 | 203 | 152、153 |

40 条回放（24 条主链 + 16 条较低级后继）全部通过：共覆盖 265 个原生弹字、4,505 次逐弹字帧检查（含 1,055 次画外检查）、1,690 个实际绘字帧与 16 条原生 F10/F11 输入链（覆盖初始普通攻击的完整连招族，不含存档全部已学技能）。

## 3. 复现命令与验收边界

```powershell
cmake --build build/native --config Release --target damage_projection_fixture damage_projection_bridge combo_assist_chain_fixture workspace_profile
$env:PYTHONPATH="$PWD/runtime/dependencies;$PWD/tools"
python tools/replay_combat_damage.py --data runtime/data --bridge build/native/Release/damage-render-fixture/damage_projection_bridge.exe --input-bridge build/native/Release/combo_assist_chain_fixture.exe --suite --report build/combat-damage-evidence/combat-routes-verified.json
python -m unittest discover -s tests -p test_combat_damage.py -v
python -m unittest discover -s tests -p 'test_damage*.py' -v
```

- 完整本地证据保存在 `build/combat-damage-evidence/VERIFICATION.txt`；商业输入保持只读，不提交仓库。
- 离线回放以 Unicorn 执行源锁引擎，骨骼变形、粒子、幕布、音频与纹理上传为明确叶边界；60Hz 插帧/自由视角整帧合成与实机画面仍需手动测试。
- 对应测试包为 `dist/MagnaCarta-clean-game-combat-damage-verified-20261025.zip`，请按上表逐角色实测普通攻击、F10/F11、双目标、镜头回切及目标隐藏期间的弹字显隐。
