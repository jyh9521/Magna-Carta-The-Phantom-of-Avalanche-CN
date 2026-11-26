# 60 FPS 候选：保留原生轻微缩放与剪切

## 1. 问题与修复

`render_timeline.cpp` 的 `rigid()` 容差接受 1.008 倍均匀缩放，但旧 `blend()` 将矩阵直接转为四元数后重建单位旋转矩阵，导致中间绘制帧丢失缩放而在端点恢复，造成模型周期性伸缩呼吸（旧代码复现失败：`FAIL intermediate pose must preserve accepted native stretch instead of breathing to unit scale`）。

修复后对已接受的近刚体矩阵通过极分解分离旋转与伸缩/剪切残差，旋转用四元数插值、残差线性插值后重组，端点 `0`/`1` 精确保留，逻辑时钟与原生姿态写回不变。

## 2. 离线验证与实机核对

103 项数学检查（覆盖 1.008 缩放 61 相位与剪切 Gram 矩阵）、82 项真实骨骼钩子检查与 432 项 Python 测试通过（独立回滚恢复 29/80 项），证据保存在 `runtime/maintenance/motion-stretch/VERIFICATION.txt`。实机通过 `runtime/Play-motion.cmd` 对照 `Play-baseline.cmd` 观察肩膀、四肢与衣摆表现。
