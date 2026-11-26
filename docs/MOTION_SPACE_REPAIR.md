# 动作插值：局部矩阵与父矩阵分支分流

> [!WARNING]
> **2026-10-14 空间解释更正**：后续已确认非空父参数的登记矩阵本身仍是纯队列世界变换（相机在 `ASRRender` 消费时另乘），下文非空分支的逆相机方案已由 [队列世界修正](MOTION_QUEUED_WORLD_REPAIR.md) 取代。本文保留空父矩阵本地分支的分流记录。

## 1. 空父矩阵分支发现与修复

核对 `MCAlpha.dll`（SHA-256 `5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`）`3b0c0`（`ev_4619b0a189cd9f82fc85ff25026b459f7306cb33dc540011ecfeb7ce5b500ca8`）：传入父矩阵为空时，原渲染器直接将 `object+4c` 局部矩阵复制到 `+c`，并不含摄像机矩阵。旧实现无条件逆相机导致恢复出错（旧钩子报错：`FAIL local source branch restores local matrix not camera-converted matrix`）。

修复后在渲染上下文区分父矩阵是否为空：空父矩阵分支直接插值局部变换并逐字节恢复原局部矩阵，且与非空分支使用独立轨迹避免混采。68 项原生检查通过，日志分别输出 `MOTION60_WORLD_APPLIED source_space=local` 或 `source_space=view_composed`，模块对应 `runtime/modules/motion-space.dll`（入口 `runtime/Play-motion.cmd`）。
