# 临时投影与最终场景相机采样分离（2026-10-14）

## 1. 玩家反馈与现场日志

上一轮实机反馈显示人物模型已不抽搐，但镜头仍会抽动。核查 2026-10-14 14:41:56 `profile.log`（区域任务 `c0f20`）：`world_unstable=0`、多数骨骼 `resets=0`，但 `camera_draws` 高达约 2,970–3,046 次/秒、`camera_unstable` 约 29–31 次/秒（呈现约 60Hz、逻辑约 30Hz），说明同一相机矩阵被大量临时投影加载复用。

## 2. 源提交点定位（已验证）

- 目标 `MCAlpha.dll` SHA-256：`5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`。
- REA/Ghidra 对 RVA `1d9d9` 静态分析（`ev_5afe63cc759964c3f18ba8aed409265c0fa91c03d9d9dd90eb0aa33baeb95bcd`）：
  - 活动相机 `+80` 传入 MODELVIEW Multiply（`vtable+2d0`），`CALL` 位于 RVA `1da20`（6 字节 `ff92d0020000`），返回地址 RVA `1da26`。
  - 静态直接调用者包括 `60dcb`、`6187b`、`62159`、`631a0`、`8ae8a`、`b1914`、`b64df`。
  - 区域渲染 `631a0` 先登记场景，再经 `1d9d9` 设置最终相机并由 `ASRRender` 消费队列；而 `47416` 中的相机加载仅用于物体屏幕位置计算的临时 push/pop（前后顺序见 [MOTION_QUEUED_WORLD_REPAIR.md](MOTION_QUEUED_WORLD_REPAIR.md)）。
  - `1db27` 通过 LookAt 重建原生 `camera+80`（`ev_506c02d6b379708a3cfd40dbd94655b683a7efd2e8d30f3307ae5a01710bc2b4`）。

## 3. 根因复现与修复实现

- **根因**：旧钩子在所有 `camera+80` 的临时 Load/Multiply 调用处均写入同一 `TransformTrack`。新 tick 的临时投影先读到旧相机值 `0`，随后原生刷新为 `-20`，导致同 tick 最终场景加载时被误判为“同 tick 源突变”，丢弃历史并直接跳变显示 `-20`。
- **复现与修复**：自有 x86 桩在 `engine+1da20` 发出真实虚表 `CALL`（返回 `engine+1da26`），旧核心回归失败：`FAIL temporary projection must not commit stale camera as new tick interpolation endpoint`。修正后**仅在 `scene_commit` 精确返回点（`1da26`）提交相机历史**；临时投影与未知调用点原样透传，不改历史、不触发 `freeOrbit` 积分、不改原相机数组，安装时严格校验 6 字节源 `CALL` 指令。
- **离线回归**：996 项钩子检查全部通过（32 个余数相位、每相位插 48 次临时投影、晚刷新 `0 → -20 → -40`、临时 `-999` 隔离、源漂移拒绝与 SEH 恢复）；独立三文件源码回滚重编恢复 893 项旧基准。

## 4. 实机复验要点

使用 `runtime/Play-motion.cmd` 读取同一存档，依次待机 10 秒 → 直走 10 秒 → 转身 10 秒 → 停步 10 秒（重复两轮），重点观察镜头跟随与停步后是否仍跳动；正常退出后核对日志应出现 `sample_source=scene_commit return_rva=1da26`，且 `camera_draws` 仅统计最终场景样本。再补充切区与正常切镜检查（真实切镜仍允许保护性重置）。
