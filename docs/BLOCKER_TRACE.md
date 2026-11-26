# 全屏黑屏与碰撞阻断调查（2026-10-24）

本轮优先排查剧情全屏黑屏（仅有声音，无字幕与头像）及多地图卡死问题，声音后端候选暂缓。本轮仅执行原生离线回放与只读探针接入，未改动游戏玩法逻辑，也未宣称两项症状已修复。

## 1. 全屏黑屏：离线回放与只读探针

- **脚本与淡入回放**：版本 4 存档 CRC 校验通过，场景 `715` 前进后进入 `254`。`254/event1` 的 `502` 命令参数为 `(8, 30, 0, 0, 0)`，原生处理器 RVA `79a21` 启动 `scene+1098` 淡入帘（目标 `0`、时长 `31`，tick 为 `5786c`）。`replay_native_fade.py` 回放正常到达 `percentage=0, complete=1`；显式暂停负例维持 `100 / 0`（仅说明暂停可维持遮罩，不代表现场黑屏系暂停导致）。
- **新增探针（`MC_BLOCKER_TRACE=1`）**：旧日志未记录四个全屏层与场景门状态；新探针在既有玩家碰撞调用后只读采样（不额外调用碰撞），场景或 mode 变化立即输出，其余每 500 ms 至多输出一组，保持返回值、副作用与 `LastError` 不变：
  - `BLOCKER_STATE`：Field/Map、mode、`scene+28/30/2c` 门值、event lock、loading gate、角色位置与状态。
  - `BLOCKER_FADE`：`scene+1098/109c/10a4/10a8`（`curtain_in/out`、`scene_in/out`）的可读性、`d0/d4/d8` 控制字段、`190` 完成标记、`19c` 阶段、`194` 指向 box 的 `1b8` 效果与 `1bc` 百分比，以及 `198` 移动器的 `f0` 活动标记。
- **透明性验证**：Win32 观察夹具 838 项通过（默认旧探针 835 项保持通过）。

## 2. 碰撞阻断：真实 GID / BSP 离线链

- **GID 解析（`resource_gid.py`）**：按原生 `fb56` / `11586` / `14143` / `13710` 读取 1,024 字节保留头、sublevel（12 字节元数据 + 32 字节顶点）、节点数及前序 BSP（叶节点含 `flag`、`solid`；内部节点含 22 字节 polygon、4 个 `float` 平面、共面列表与前后子树），校验计数、深度、有限数与 EOF，并在 96 字节内存节点中重建父指针 `+10`。
- **WRD → GID 绑定**：WRD 末尾 16 字节的末 DWORD 由原生 `2a723` 读入资源 `+44`，`8a3f0` 据此选择 GID（不能按 WRD 同名猜测）。已核对：`MAP106 → GID59`、`MAP109 → GID62`、`MAP111 → GID64`。
- **原生碰撞回放（`replay_native_collision.py`）**：直接执行原生 `8a6a4`、`8a6eb`、`6ed4e` 及 BSP/向量方法。将日志中 38,951 条中心位置（6,945 个去重坐标）重新查询真实资源，6,414 条中心点落入实体内，与现场速度清零关系矛盾数为 **0**（中心查询尚未重建玩家八点偏移）。
- **起始穿入锁死复现**：在自有半空间夹具中，当初始点已在实体内时，原生 `6ed4e` 对四个水平尝试方向（含向外方向）均清零，证实原生起始穿入分支可导致锁死。此外，现场大量 Z 轴清零属正常地面响应；963 个可配对水平步长均接近 `0.03`，不支持“33 ms 计时导致积分步长改为 0.033”的猜测。

## 3. 共享目录探针部署与测试命令

共享目录使用独立构建器 `build_shared_blocker_update.py`（禁止与外部平铺包混用），校验完整文件清单与 `MCAlpha` 摘要后生成 14 项事务（12 个自有模块、`runtime.json` 及 `Play-contact-audio.cmd`），独立备份于 `.shared-blocker-trace-20261024`，普通 `Play.cmd` 与设置不变。测试存档另复制至空闲槽 `MC03`（不覆盖 `MC00/01/02`）。

```powershell
python -m unittest discover -s tests -p test_blocker_replay.py -v
python tools/replay_native_fade.py --engine ENGINE_DLL --field FIELD254
python tools/replay_native_fade.py --engine ENGINE_DLL --field FIELD254 --paused-negative
python tools/replay_native_collision.py --engine ENGINE_DLL --gid GID_RESOURCE --point X Y Z
python tools/build_shared_blocker_update.py --runtime runtime --module build/native/Release/workspace_profile.dll --work build/NEW-shared-blocker --output dist/NEW-shared-blocker.zip
powershell -NoProfile -ExecutionPolicy Bypass -File runtime/Shared-Blocker-Trace-20261024/Update.ps1 -Action Rollback -Runtime runtime
```

完整回归 913 项（3 项按条件跳过，其余通过），后续补充 BSP 父指针与计数检查 9 项专项亦通过。

## 4. 场景 258 开场复测结论

2026-10-24 人工复测日志 SHA-256 为 `4cc680ab9f3892e8d862d0fb82cd1dc4bd787285c6644182a10189ac757b9cba`：流程依次经过 `715 → 254 → 255 → 256 → 257 → 258`（`257 → 258` 发生在 `GetTickCount=347758187`）。玩家描述的两次战斗、吉尔伯特对话、求救声、“那时……”独白及乔克出场恢复对白对应 `258 / map279 / FPB233`，而非最初的 `715 → 254`。

- **脚本序列已验证**：`258/event1/action1` 为 `503(8,1,0,0,100)` 主动拉起 100% 黑幕；`action6/8/11` 为 `603(470,1)`、`603(471,1)`、`603(472,1)` 三段独立语音；`action10` 为 `507(30,0)` 将黑幕退回 `0` 并隐藏；首条 `700` 普通对白在 `action29`（`FPB tag5`、`SVD1342`），与 `FPB233` 前段求救/独白及乔克短句吻合。高置信判定此段“先黑屏纯语音、再恢复对白”属于**原版演出**，而非坏档。
- **原生分发依据**（`MCAlpha` SHA-256 `7e8649425217d3b99d52d11c679761a88c57b125c241b331aea5c25e00e3b15e`，`Field258` SHA-256 `cff00dc78522d6de1845c1c80b5e697abd64cee94a2e9895c2910c6ab9cec9f8`）：分发器 `71b9b` 将 `503 → 79bac`（调用 `5850a` 操作 `scene+109c`）、`507 → 79e34`（调用 `58821` 退幕并隐藏）、`603 → 7ae06`（创建 `49720` 独立声音，`loop=1` 时等待 `49b4c` 完成，不构造 `700` 对白框）。REA 证据：`ev_169f6135ef024267a3d82ac3bf3bbe8d2682363a18507e3fd66f90cb397251cb`、`ev_a351bc6acf0d074af6286252dc1837c0653863b6f420f6aab02f60a35eb0606b`、`ev_7aebcf3018c1e637f9cb489dab694d3feda246da88194c3d46b594ef6bc3fc00`、`ev_8fc8a0fd0d4458ae8d1975744cea67b989ab4b4c569a1e28f897112ae174e90d`。
- **边界**：场景 258 演出期间无后续碰撞采样，未核验黑幕消退与语音字句的精确帧对齐；该结论不外推至其他黑屏或水之迷宫卡死，本轮不强行取消原生黑幕。

```powershell
python tools/audit_story_blackout.py --source runtime/data --trace build/story-black-screen-20261024/profile.log --report build/story-black-screen-20261024/report.json
python -m unittest discover -s tests -p test_story_blackout.py -v
```
