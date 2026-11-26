# 战斗菜单宽度断言调查与修正（2026-10-20）

## 1. 现象与证据边界

玩家刚进入下水道时弹出断言窗（`MCBtlMenu.cpp`，Line `169`，Expression `0`），同时报告切尔西及主角偶尔慢走时眼球瞬间外突（两项独立追踪）。本地已保留当次截图、`profile.log` 与 launcher 日志（launcher 退出码 `0` 不代表游戏内无断言）。

## 2. 根因分析与修复实现

- **源模块锁定**：`MCAlpha.dll` SHA-256 `7e8649425217d3b99d52d11c679761a88c57b125c241b331aea5c25e00e3b15e`。
- **原生分支（REA `ev_f254f2fd5d0e505be3a3ebde7d00268c8ec341fde30c689a7baaf08843eb4135`）**：初始化 RVA `ae6e8` 在 `aefcc` 与 `af068` 将全局宽度字段 `f1b48` 与 `640` / `800` 比较，分别选用 `FDI100` / `FDI206`（两份本地 FDI 均存在）；其余宽度在 `af11c` 触发 Line `169`、`Expression 0`。
- **故障触发**：宽屏模块将该字段扩展为 `853` / `1067`，导致进入战斗菜单初始化时命中断言。离线原指令回放确认 `853` / `1067` 均触发同一断言，而 `640` / `800` 正常进入分配边界。
- **修复**：仅将两处 `CMP` 的地址操作数改指向模块保存的原生宽度；常量、条件跳转、资源 ID、未知宽度断言及逻辑画布（`853` / `1067`）均保持不变。两处原始 10 字节纳入既有站点统一预检、事务安装、失败补偿与精确回滚。
- **原生夹具**：旧代码运行 `--battle-width-check` 失败（`BATTLE_WIDTH FAIL physical=640 canvas=853 compare=640 selected=0 expected=1`，退出码 `1`）；修复后 `640` / `800` 正确匹配、`1024` 仍拒绝，13 站点漂移拒绝、写失败补偿、原字节回滚与鼠标往返全部通过；独立源码副本回滚后重新失败。

## 3. 眼球外突追踪：延长晚期动作观察

此前的日志中大量 `world_skipped=0` 仅覆盖前 120 个诊断窗口，约 29 分钟会话的后半段因 `Diagnostics` 自动关闭而缺少统计。本轮改为前 120 窗口至少每秒汇总、此后至少每 10 秒汇总，窗口计数饱和防溢出（仅记录既有标量，不记录姿态数组或对象地址），并补充第 121 窗口回归。此改动仅增强观察能力，尚未修复眼球外突本身。

## 4. 离线重跑、撤回与实机复验

```powershell
$env:PYTHONPATH='runtime/dependencies;tools;tests'
python tools/replay_battle_menu_width.py --sample runtime/data/MCAlpha.dll --report build/NEW-battle-width.json
cmake --build build/native --config Release --target wide_ui_fixture render_timeline_fixture workspace_profile
build/native/Release/wide_ui_fixture.exe --battle-width-check
build/native/Release/wide_ui_fixture.exe
build/native/Release/render_timeline_fixture.exe
python -m unittest test_battle_menu_width test_rigid_motion_native test_motion_queued_world test_configuration_verify_transaction
```

本地 `build/battle-width-evidence/` 保存基线摘要、修改副本、diff、验证记录与隔离源码回滚脚本；共享目录仅更新自有 DLL 与清单，存档、设置与商业资源摘要不变。游戏退出后回滚模块：

```powershell
python tools/deploy_text_runtime.py rollback --runtime runtime --record build/battle-width-evidence/runtime-deployment
```

实机复验由玩家手动启动原 `runtime/Play.cmd`（预计 5–10 分钟，正常菜单退出）：读取最近存档重走下水道入口及首场战斗，观察切尔西与主角慢走是否外突，遇异常及时保留截图与 `cache/` 日志。
