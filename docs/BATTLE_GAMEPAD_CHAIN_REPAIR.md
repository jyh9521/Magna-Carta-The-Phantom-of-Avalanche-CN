# 战斗手柄真实输入链修正（2026-10-23）

## 1. 输入样本与验证边界

本轮沿用共享运行目录，不启动商业游戏、配置程序或游戏 DLL 入口。

- 样本模块：`MCAlpha.dll`（SHA-256 `7e8649425217d3b99d52d11c679761a88c57b125c241b331aea5c25e00e3b15e`）。
- 离线边界：自有 Win32 夹具编译生产输入实现，由可复现采样代入 XInput/前台状态，原生 x86 指令在 Unicorn 中执行；实体手柄、真实渲染与完整剧情仍需玩家实机验收。

## 2. 已验证根因

上一版将整场战斗视为单一输入上下文（A 恒为空格、B/Start 恒为 Esc，且全程关闭菜单聚焦），与原生战斗场景的子菜单交互链不符：

- **对象与分发链**：场景构造 RVA `9D424` 写入虚表 `C1960`，`scene+10FC` 指向战斗 GUI；GUI 构造 `AE3D0` 在 `AE411` 写入 `C203C`，`+1BC` 回指场景，`+190` 保存当前模式。原生输入 `2F95` 更新按键计数，`55134` 分发键盘，`557EE` 分发鼠标，GUI 经 `AF867`/`AF9C2` 与 `A2F7A` 进入场景分支。
- **模式 1（探索/自由行动）**：空格进入 `A3258`/`A3681`；取消/开菜单的真实入口不是 Esc，而是右键释放事件 `40 → A31E7 → A9025(scene,14)`，最终写入 `scene+1980=14`（旧版 B 键回放后该值为 `0`）。
- **模式 4/5/6（命令/能力/物品菜单）**：需要原生控件命中、按下与释放通知，单发空格不会触发按钮 `47`/`48` 及对应控件 ID。模式 4 下在画布中心未命中按钮时按 B，经真实容器原生右键释放写入 `scene+1980=5`（旧版 Esc 为 `0`）。
- **模式 7（结果菜单）**：非蓄力态，保留原生空格确认接口。
- **键盘激活规则**：基类默认构造为 mouse-only，由原生 `55BFB` 激活键盘；回放严格执行原生激活、可见/启用、独占栈与子节点优先规则，不强行篡改 `565D2`。

## 3. 原生未实现分支（模式 6 物品菜单）

模式 6 物品菜单构造确实使用 ID `123`（`AEBDB → 5E260 → AEC42`），但当前样本的 `AF867` 仅分发 `F8..10C`，场景 `A2F7A` 亦无模式 6 处理分支。离线回放三态均无响应，此为原版占位边界，输入层保持原生控件链，不伪造映射。

## 4. 资源与命中矩形

原生 FDI 加载器 `B5C64`、布局 `4D7B9` 与 BGR 构造 `422F0` 生成真实控件结构。按钮 `EE`/`2B`/`35` 的 FDI 矩形标记为 `0`，实际点击区域取自 active/clickable 装饰节点及 BGR `411`/`220`/`228`（原生 `32457` 读取 offset `4` 计数及 offset `8` 的 `count×16` 字节 XYXY）。回放仅对 GPU 创建与外部系统调用使用具名桩，布局、命中、分发与结果字段写入均执行原生指令。

## 5. 修正原则

- 按构造指令校验后的 GUI 模式分流：字段/结果确认保留原生按键，菜单确认走鼠标控件链，B/Start 走原生右键语义。
- 方向聚焦仅选择可见、启用且可接收输入的原生命中区域，不直接绕过控件调用场景分支。
- 上下文切换时抑制持续按住的语义键并保留新按下沿；断开、换设备、失焦或切换上下文时取消自有鼠标按压且不产生释放确认；不覆盖物理键鼠状态，未知上下文不合成战斗操作，不改动连击窗口与固定逻辑周期。

## 6. 可复现构建与全量回放

```powershell
cmake --build build/native --config Release --target workspace_profile battle_gamepad_chain_fixture battle_gamepad_focus_fixture modern_gamepad_fixture gamepad_ui_fixture world_gamepad_fixture
```

- `battle_gamepad_chain_fixture MODE` 输出生产输入逐帧采样；`battle_gamepad_focus_fixture` 经 stdin 接收原生导出的 GUI 结构与矩形并直接运行生产 `navigate()`。
- `tools/prepare_battle_gamepad_replay.py` 固定读取已审计基线提交 `dc742e8bf21e7ec953d1d816a9502794d445dc67`，在全新目录编译基线、修改与隔离回滚三阶段并生成六种模式采样（不复制游戏文件；CMake 未在 PATH 时显式传 `--cmake`）：

```powershell
python tools/prepare_battle_gamepad_replay.py --output build/battle-gamepad-repro
python tools/replay_battle_gamepad.py --sample runtime/data/MCAlpha.dll --values runtime/data/ValueData/0001.val --data runtime/data --trace-dir build/battle-gamepad-repro --bridge-dir build/battle-gamepad-repro --report build/battle-gamepad-repro/native-chain.json
```

原生回放共 **68 项断言**，覆盖 `800×600` 与 `1067×600` 逻辑画布、三阶段、真实菜单命中/返回/选择、角色朝向/连击与结果确认：修改态通过，基线与回滚态复现原缺陷，mode 6 记录为原版边界。

## 7. 生产源码三态与原生状态细项

```powershell
python build/battle-gamepad-chain/input/stage_check.py baseline
python build/battle-gamepad-chain/input/stage_check.py modified
python build/battle-gamepad-chain/input/stage_check.py rollback
```

三阶段退出码分别为 `1 / 0 / 1`，原始命令与输出保存在本地 `build/battle-gamepad-chain/input/input-stage-results.json`。关键原生状态验证包括：

- **角色朝向**：D-pad 与左摇杆采样沿 `A0B7E → 2F95 → 55134 → AF867/AF9C2 → A307F → A421C/A424E` 经角色虚表 `C1644` 调用 `653C6/655A1`，角色 `+104` 角度在左按后由 `0` 变为 `0.15000000596`，右按归 `0`（角色资格 `8E0EF` 使用原 getter）。
- **命令菜单按钮 `105`**：位于 `(10,132)`，局部命中矩形 `(5,3,76,37)`；聚焦至 `(50,152)` 后按下 A 即触发原生确认，写入 `scene+1740=5`、`+1744=0`、`+1980=5`；画布中心未选中时按 A 保持无操作。
- **能力菜单**：由模式 4 进入模式 5 后，原生 `5CA57 → 5C595 → 56910` 构造可选行 `10F`，聚焦至 `(94,154)` 后按 A 沿 `5EB3F → AF867 → AFE91 → A3561 → B1B94 → A8C7E → A9025` 触发 `47(106,10F)` 写入同一命令状态；按 B 使模式 `5 → 4`。
- **取消与结果菜单**：上下文切换时真实 `C00DC` 按钮 `+19C` 经 `5718F` 由 `1` 清 `0`，松开不触发额外确认；混合物理左键与自有右键取消仅清右键计数；结果菜单 A 保留 `A4087` 资格判断使 `scene+16E0=1`。

## 8. 部署与回滚

共享运行目录 12 份自有角色模块统一更新为同一 DLL（SHA-256 `fe432fb247c77d9003db9e1e8243ad67fe0511e39ee4f8243d59e4c7f38a5391`），本地 `build/battle-gamepad-chain/` 保留 `MODIFIED_FILE.dll`、`DIFF_FILE.patch`、`VERIFICATION.txt`、`ROLLBACK.sh` 与真实事务 `deployment-final`。

```powershell
python tools/update_runtime_modules.py apply --runtime runtime --module build/native/Release/workspace_profile.dll --record build/battle-gamepad-chain/NEW_RECORD
python tools/update_runtime_modules.py rollback --record build/battle-gamepad-chain/NEW_RECORD
```

默认 `ROLLBACK.sh` 在隔离副本演示安装与回滚；加 `--active` 才回滚活动运行目录（不触碰存档和设置）。面向玩家的增量包 `dist/MagnaCarta-battle-controller-update-20261023.zip`（衔接连击边沿修正）与累计包 `dist/MagnaCarta-feedback-battle-update-20261023.zip`（自 2026-10-22 基线合并）均通过 PowerShell 更新器的 `Verify` / `Install` / `CheckInstalled` / `Rollback` 全项校验。
