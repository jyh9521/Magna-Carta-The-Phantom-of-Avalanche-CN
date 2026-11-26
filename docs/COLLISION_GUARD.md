# 通用移动碰撞修复候选（2026-10-24）

本候选（`MOVE-02`）面向多地图贴墙、窄路及场景物体接触软锁，采用通用物理提交保护，不写死水之迷宫坐标、地图编号或修改存档；剧情 258 开场的正常黑幕与声音后端候选不在此范围内。

## 1. 已确认的锁死链与边界

- 目标 `MCAlpha.dll` SHA-256：`7e8649425217d3b99d52d11c679761a88c57b125c241b331aea5c25e00e3b15e`。
- 原生 `6ed4e` 依次检测八个偏移点与中心点：一旦起点已落入实体，会将结果、速度与反射输出全部清零（包括向外脱离的请求），构成可独立复现的锁死分支。
- 完整玩家物理 `65699` 依次执行中心向上 15 单位探测、X/Y 位移、向下 15 单位探测与 Z 轴运动，因此仅修补 `6ed4e` 单一分支不足以覆盖完整提交过程。
- 水之神殿标签 `614–617` / `736–739` 对应 `Map 27–30`、`GID 28–31`（中央建筑现场资源身份仍待确认）；每份 180 次随机起点扫描未产生新的首次穿入反例。

## 2. 候选实现（`collision_guard.cpp`）

在原生 `65699` 的 9 字节序言处建立可精确撤回的跳板，仍完整执行原物理一次，结束后校验拟提交位置并通过原生 `4cc88` 同步实际与可视坐标，不替换原生加速度、重力、反射、动画或朝向：

- **适用域**：仅作用于 Field 当前玩家（`c11e4`、`scene c12bc`、`mode=2`、`event lock=0`、三场景门均为 `0`、探索 GUI `ready=1`），默认关闭，由专用入口开启。
- **八点偏移**：直接读取 `65c83 → 47bef` 使用的 `((actor+2dc)->140)->58 + 20` 处 96 字节八个向量，并沿用原生 15 单位抬升空间。
- **防新穿入与局部分离**：正常位移原样放行；路径按最大分量不超过 1 单位步进校验，遇新增碰撞二分 14 次仅提交可站立前缀（超 128 单位异常跳变保留原有效起点）。若初始已重叠，则在同高度以 0.5 单位步长、16 方向搜索最近可站立点（最大半径 16 单位，不穿地板/天花板）。
- **状态保护**：单次最多 4,096 次原生点查询；每次调用 `8a6a4` 前后保存并恢复 BSP 树 `tree+14` 起 28 字节临时状态与 `LastError`。`COLLISION_GUARD_STEP` 最多记录 32 次（`1`=截断新穿入、`2`=局部分离、`3`=超分离能力、`4`=无效查询）。

## 3. 离线验证与共享部署

- **Win32 夹具**：`collision_guard_fixture` 在真实 RX 映像执行跳转（`--baseline` 退出 `1`，安装后 39 项通过、退出 `0`，覆盖截断、分离、薄壁、剧情排除、栈/`LastError`、查询缓存恢复与全映像字节撤回）。
- **编译内核→真实 BSP 回放**：`collision_kernel_replay.dll` 经 Unicorn 驱动编译后内核回调真实 `8a6a4` / BSP 递归，在 `GID 28–31` 四组几何上均验证原生四向清零、局部分离判空与阻止再次穿入。
- **回归与部署**：3 项专项与 921 项完整回归（3 项跳过，386.450 秒）及 48 项文档检查通过；共享 14 项事务安装、重复安装、检查与独立撤回均通过，备份位于 `.collision-guard-20261024`，人工入口为 `runtime/Play-collision-fix.cmd`（启用 `MC_COLLISION_GUARD=1` 与接触观察，普通 `Play.cmd` 不变）。

```powershell
cmake --build build/native --config Release --target workspace_profile collision_guard_fixture collision_kernel_replay
build/native/Release/collision_guard_fixture.exe --baseline
build/native/Release/collision_guard_fixture.exe
python tools/replay_collision_guard.py --source runtime/data --kernel build/native/Release/collision_kernel_replay.dll --report build/wall-ingress-20261024/native-kernel.json
python -m unittest discover -s tests -p test_collision_guard.py -v
python tools/build_shared_collision_update.py --runtime runtime --module build/native/Release/workspace_profile.dll --work build/NEW-collision --output dist/NEW-collision.zip
powershell -NoProfile -ExecutionPolicy Bypass -File runtime/Collision-Guard-20261024/Update.ps1 -Action Rollback -Runtime runtime
```

## 4. 剧情位移所有权隔离（2026-10-25）

- **问题发现**：即使处于 `scene+156c=2` 且事件锁为 `0`，原版脚本命令 `202–206`（`7591c` / `75caf` / `7601a` / `76359` / `766a3`，以首参减 `10000` 经 `6f14c` 在 `scene+155c` 角色表按 `actor+328` 查找目标）仍可直接接管玩家位移。旧保护会误拦这类合法剧情穿墙位移（新夹具下旧代码退出 `1`，修正后退出 `0`）。
- **修复**：在原版物理调用前后同时检查事件分配器 `scene+3c` 的 40 字节活动命令槽（含待启动槽）；若命令 `202–206` 指向当前玩家则跳过附加碰撞修正。NPC 移动、普通对白、仅旋转命令 `207` 及已释放槽（`4b6ef` 置 `-1`）不受影响；结构不可读时保守放行原版物理。
- **验证命令与边界**：夹具覆盖 5 种命令各 30 次更新、XYZ 原样保留与全映像回滚；此修正仅解决剧情位移与碰撞保护的边界冲突，不含 CG 悬空独立根因或全量语音字幕。

```powershell
build/native/Release/collision_guard_fixture.exe --scripted-motion
python -m unittest discover -s tests -p test_collision_guard.py -v
```
