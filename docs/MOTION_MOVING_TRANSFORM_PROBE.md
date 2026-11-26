# 移动抽动排查：世界与相机轨迹观察（2026-10-14）

## 1. 背景与排除项

实机反馈表现为“待机稳定、走动抽动、停步后抽动几下再稳定”，同期日志中骨骼 `unsupported=0`、`resets=0`。只读核对 `Asura.dll`（SHA-256 `f81e7c458d43b77210311499b39b9be2c4895e3a3b356d2e848b6e84210d2557`）确认 `38239` 列主序乘法（`ev_b0f52023014d661bcfc86e698bba7c1df48db287fcdc0a031c81728064dd8ce5`）、`51a01` 队列复制 16 字矩阵（`ev_8b49744e8cca26d79f20d7aabc355954d699a2d44a41eb937ee4a43451597a17`）及 `GetMatrix(0xba6)` 读取 `driver+5c`（`ev_7f9c91e2c264f65160aced8f9920e413d1d826e745649f5b387c06e4e373c6a1`、`ev_bef7ed7743b8d142e5fa05a4fd75c0058a07bce968469acd088ee85935609a83`）均无误。

原日志仅统计骨骼重置，遗漏了 `TransformTrack` 世界/相机轨迹的重置盲区（旧日志回归失败：`FAIL actual world hook exposes reset absent from bone-only diagnostics`）。

## 2. 纯观察字段与采样方案

本轮不改动插值算法，仅在 `MOTION60_DIAG`（限 120 窗口）补充 `world` 与 `camera` 两组标量统计：`draws`、`initial`、`phase`、`cuts`、`unstable`、`skipped`、`max_step`。

264 项钩子与 1,511 项数学检查通过（独立回滚恢复 259/1,503 项）。实机运行 `runtime/Play-motion.cmd`，在两分钟内完成两轮“待机 10 秒 → 走动 10 秒 → 停止 10 秒”，退出后分析 `runtime/cache/profile.log` 中的 `world_unstable` 与 `camera_unstable`。
