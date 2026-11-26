# 固定动画帧号的原生过渡插值（2026-10-14）

## 1. 问题与修复

原生 `MCAlpha` `3b0c0`（`ev_ba778b5a7bfbfc3380d19d326da11eccb3b30907ac6e32a5eb45c4e2c7c67c54`，详见 [MOTION_ACTION_CONTINUITY.md](MOTION_ACTION_CONTINUITY.md)）在过渡期间会保持动画帧号不变，而通过 `object+f4` 过渡计数与 `object+f0` 历史持续改变局部矩阵。旧骨骼缓存的 `sameFrameChange` 仅比较动画帧号与矩阵、未核对引擎逻辑 tick，导致相邻 33 ms 逻辑更新被误判为同帧突变并直接跳变（旧代码报错：`FAIL new logic tick held animation frame must retain previous transition pose instead of snap`）。

- **修复**：在完整动作路径中，将 `sameFrameChange` 严格限定在**同一引擎逻辑 tick 内**；相邻有效逻辑 tick 即使动画帧号相同，仍正常更新 `previous`/`current` 并按引擎余数插值，旧非完整动作路径与原逻辑计时保持不变。

## 2. 离线回归与实机核对

259 项骨骼钩子回归全部通过（覆盖固定 `frame=2` 下连续过渡 `10 → 15 → 17.5`、重复绘制无累积、绘制后精确恢复与同 tick 突变重置；独立源码回滚恢复 248 项基准）。实机使用 `runtime/Play-motion.cmd` 与 `runtime/Play-baseline.cmd` 对照测试停步到待机、起步与动作切换，退出后检查 `runtime/cache/profile.log` 中的 `same_frame` 计数。
