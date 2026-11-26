# 战斗伤害数字投影修正

> [!NOTE]
> 本文按时间倒序/专题汇总三轮伤害数字投影修复：第三轮（2026-10-25，技能镜头与画外数字子节点同步隐藏，详见 [COMBAT_DAMAGE_CHAINS.md](COMBAT_DAMAGE_CHAINS.md)）、第二轮（2026-10-24，隐藏模型即时投影与节点空间标记 `revision=spatial_flags_v2`）与首轮（2026-10-23，D3D 驱动光栅查询补全及离屏 GPU 像素校验）。

## 1. 第三轮：技能镜头与数字子节点（2026-10-25）

在完整执行八角色初始普通攻击及 F10/F11 连招族（含战斗模型命中命令、EFS 原生镜头、双目标与完整弹字生命周期）后，定位并修复了“画外弹字对象已隐藏，但数字子节点仍继续绘制”的独立缺陷，模块升级为 `revision=numeric_visibility_v3`，详见 [完整伤害显示链](COMBAT_DAMAGE_CHAINS.md)。

## 2. 第二轮：全队入口、隐藏模型与空间标记（2026-10-24）

### 技能期间隐藏模型的旧缓存缺口

- 原生 `38A2F` 检查模型 `+114/+118`，模型隐藏时 `47416` 直接返回，三处驱动查询桥无机会执行；而 `AC590` 无条件返回 `+138/+13c` 旧缓存（伤害、回血等 9 处弹字入口共用），导致零缓存隐藏模型的伤害数字（如 `1706`）被创建在 `(0, 0)`（可见头部实为 `(572, 163)`）。
- **修复**：保留三处驱动查询桥，同时将 9 个弹字读取 `CALL`（`AA0BA`、`AA398`、`AA629`、`AA916`、`AAB88`、`AB128`、`AB453`、`AB6E1`、`ABA34`）接入即时投影桥：按模型头部 `+12c`、本体 `+b4`、当前及父级 `+4c`（最多 64 级并防环）以及场景相机 `f2290 → +80` 与 `+4` 投影参数实时计算（无效投影输出原生隐藏标记 `(-1, -1)` 而非钳位至左上角；有效结果同步更新缓存）。12 处指令整批预检、失败补偿与精确撤回，Win32 夹具 353 项通过。

### 全队入口清点与节点空间标记（`revision=spatial_flags_v2`）

- 原生保存分支表 `B37CD`（`B315F`）对应全部 8 名持久化队伍角色：`0, 3, 2, 1, 4, 6, 5, 20`。`tools/audit_damage_roster.py` 从源锁引擎读取该表并清点各角色初始技能槽与 ABI 暴走后继；普通数值伤害的两处生产入口 `8C3C6` / `8C87E`（`8C1EB`）均传受击者至 `A9EF0 → AA044 → AC590`。
- **空间标记缺陷**：原生模型 `392FD → 39AA0` 在节点 `+10C` 或 `+110` **恰等于 1** 时跳过该节点的 `+4C` 空间矩阵；上一版即时锚点无条件乘入矩阵，使隐藏受击模型 `318` 在 `(+10C,+110)=(1,0)` 时从 `(572, 163)` 而非正确位置 `(400, 172)` 创建数字。修正后在全部 9 个弹字入口逐层遵循原生 `== 1` 标记语义（不跳过 `+B4`），日志输出 `revision=spatial_flags_v2` 供重启后确认版本。

```powershell
cmake --build build/native --config Release --target damage_projection_fixture damage_projection_bridge workspace_profile
$env:PYTHONPATH="$PWD/runtime/dependencies;$PWD/tools"
python tools/audit_damage_roster.py --data runtime/data --report build/damage-roster-evidence/roster.json
python -m unittest discover -s tests -p 'test_damage*.py' -v
python tools/replay_damage_render_chain.py --data runtime/data --bridge build/native/Release/damage-render-fixture/damage_projection_bridge.exe --report build/damage-skill-evidence/native.json
python tools/replay_damage_pixels.py build/damage-skill-evidence/native.json --gpu build/native/Release/damage-render-fixture/damage_projection_gpu_fixture.exe --case-index 7 --case-index 8 --output build/damage-skill-evidence/pixels
```

共享模块更新、平铺包构建（`dist/MagnaCarta-clean-game-skill-damage-fix-20261024.zip`）与撤回命令：

```powershell
python tools/update_runtime_modules.py apply --runtime runtime --module build/native/Release/workspace_profile.dll --record build/damage-skill-evidence/runtime-transaction
python tools/build_clean_overlay.py --previous dist/MagnaCarta-unified-test-hud-fix-20261023.zip --previous-sha256 e75802844d12b01368a63383c4174baec67652c08431ab134791dcdf8bbc966a --runtime runtime --output dist/MagnaCarta-clean-game-skill-damage-fix-20261024.zip --test-candidates
# 游戏退出后撤回：
python tools/update_runtime_modules.py rollback --record build/damage-skill-evidence/runtime-transaction
```

## 3. 首轮：D3D 驱动光栅查询缺失与真实绘制链（2026-10-23）

### 原版驱动根因

- 锁定输入：`MCAlpha.dll` SHA-256 `7e8649425217d3b99d52d11c679761a88c57b125c241b331aea5c25e00e3b15e`；`AsrD3DDrv.dll` SHA-256 `00d443327abf56c94f9f088515ab29be63bab9650771a5cacdcef20ab85eff29`。
- `MCAlpha` `474cf → 474ec → 47509` 依次调用驱动虚表 `+394 RasterPos3fv`、`+1b4 GetFloatv(0xb07)`、`+1a4 GetBooleanv(0xb08)`。但原版 D3D 驱动中 `GetFloatv`（RVA `80a4`）仅处理 `0xba6`，`GetBooleanv`（RVA `9b8c`）仅处理 `0xb60`，`RasterPos3fv`（RVA `1897c`）为空实现，导致调用者消费未初始化栈值。
- `src/runtime/damage_projection.cpp` 改写上述 3 处 6 字节 `CALL`：使用调用时的 `driver+5c`（modelview）与 `driver+9c`（projection）按逻辑画布 `f1b48/f1b4c`（640/800/853/1067 均支持）计算光栅坐标并保留原生 Y 翻转与浮动。依据原生透视生成 RVA `c765` 的 RH 深度范围（`near=-1 → z=0, w=1`；`far=-1000 → z≈1000, w=1000`），采用 `0 <= z <= w` 裁剪。

### 离线坐标与离屏 GPU 像素校验

```powershell
$env:PYTHONPATH="$PWD/runtime/dependencies;$PWD/tools"
python tools/replay_damage_projection.py --engine runtime/data/MCAlpha.dll --driver runtime/data/Drv/AsrD3DDrv.dll --report build/damage-projection-evidence/native.json
build/native/Release/damage_projection_fixture.exe --baseline
build/native/Release/damage_projection_fixture.exe
cmake --build build/native --config Release --target damage_projection_bridge damage_projection_gpu_fixture
python tools/replay_damage_render_chain.py --data runtime/data --bridge build/native/Release/damage-render-fixture/damage_projection_bridge.exe --report build/damage-render-chain/native-final.json
python tools/replay_damage_pixels.py build/damage-render-chain/native-final.json --gpu build/native/Release/damage-render-fixture/damage_projection_gpu_fixture.exe --output build/damage-render-chain/pixels-final
```

- **坐标夹具（56 项通过）**：基线输出 `x=0, y_top=600`（退出 `1`），修正后输出 `x=600, y_top=150`（退出 `0`），撤回接口 `setDamageProjection(image, available, false)` 逐字节恢复。
- **真实绘制链与离屏 GPU**：串联 `B216C` / `65CA6` / `65E80`（角色 7/72/82 对应头高 40/70/60）、`47416`、`AA044`/`AA2D1`、`4C6FF → 55AA7/4E651 → 42503`、UI 根透视相机（`8B34` / `1D050 → 1D440`，垂直 FOV `34.51587677001953°`、`near=9`、`far=20000`、800×600 距离约 `965.68536`）及 D3D `FVF=0x1e2` XYZ 提交（保留 `COLORARG2/ALPHAARG2=TFACTOR` 与真实 BGR 纹理）。
- 在 640×480、800×600、853×480、1067×600 四种逻辑画布下，800×600 伤害 `760` 头部像素为 `(572, 162)`，数字原点 `(572, 163)`，三字形包围盒为 `(574,165)-(587,176)`、`(588,165)-(601,176)`、`(602,165)-(615,176)`。本机离屏 HAL 设备在 3840×2160 返回 `88760082`（`DDERR_INVALIDOBJECT`）/ `80070057`（`E_INVALIDARG`），4K 仅做原生 viewport/队列回放，实机全场景与遮挡由人工复测确认。
