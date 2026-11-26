# 60 FPS 候选：近刚体相机逆变换修正

## 1. 根因复现

`motion::rigid()` 允许轻微缩放与剪切（如 1.008 缩放、0.005 剪切），但旧 `inverseRigid()` 仅对左上 3×3 做转置。矩阵非严格正交时转置不等于逆矩阵，导致相机/位姿往返与静止人物首帧偏位（旧源码报错：`FAIL near-rigid inverse cancels native stretch and shear on both sides` 与 `FAIL real camera hook near-rigid first frame preserves native modelview`）。

## 2. 修复与验证

保留原 API 与近刚体准入范围，改用双精度 3×3 余子式与行列式求精确逆矩阵及平移，结果输出为 `float`（非有限或不受支持矩阵原样透传）。

- 152 项数学检查、86 项真实钩子检查与 19 项环绕视角核心检查通过（独立回滚恢复 103/82 项），证据保存于 `runtime/maintenance/motion-inverse/VERIFICATION.txt`。
- 实机使用 `runtime/Play-motion.cmd` 与 `Play-baseline.cmd` 对照待机、走停、转身与换区表现。
