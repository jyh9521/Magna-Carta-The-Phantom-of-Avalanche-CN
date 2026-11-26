# 同骨架动作切换的显示连续性（2026-10-14）

## 1. 原生结构与缺陷复现

- 目标：`MCAlpha.dll`（SHA-256 `5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`）、`Asura.dll`（`f81e7c458d43b77210311499b39b9be2c4895e3a3b356d2e848b6e84210d2557`）。
- REA 确认 `MCAlpha` `3b0c0`（`ev_ba778b5a7bfbfc3380d19d326da11eccb3b30907ac6e32a5eb45c4e2c7c67c54`）与 `Asura` `44f0d`（`ev_e533b891ab95926b916f933578c62d29aa489852b7383415d21003c083205cf8`）：`ASRBone` 步长 12（`+4` 子数、`+8` 子索引数组），按根 `0` 递归合成绝对矩阵，因此不同动作资源地址只要骨骼树拓扑一致即可平滑过渡。
- 旧缓存在 `action`/`bones` 指针变化时无条件重置，导致同骨架相邻动作切换跳变（旧代码报错：`FAIL compatible native action switch begins at previous local pose instead of resource snap`）。

## 2. 拓扑校验桥接与验证

- 新路径逐项比对根 `0` 完整层级子索引序列：仅当同模型、同姿态缓冲、同骨骼数、无环单根树、同计时世代、相邻逻辑 tick 且未超时（≤ 250 ms）时，允许跨动作延续一帧延迟插值（同地址层级变化、越界、循环、模型变化、追帧或同 tick 突变仍重置）。
- 248 项骨骼钩子检查通过（独立回滚恢复 233 项），`MOTION60_DIAG` 新增 `compatible_switches` 计数。实机使用 `runtime/Play-motion.cmd` 与 `runtime/Play-motion-gamepad.cmd` 测试待机/走停/转身与动作切换，退出后检查 `runtime/cache/profile.log`。
