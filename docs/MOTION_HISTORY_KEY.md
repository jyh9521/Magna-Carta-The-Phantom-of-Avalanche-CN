# 过渡历史：完整原生采样请求身份

## 1. 问题与修复

`MCAlpha.dll` `3b0c0`（静态证据见 [MOTION_HISTORY_CAPACITY.md](MOTION_HISTORY_CAPACITY.md)）读取动作 `+4` 总帧数、`+8` 步长、`+18` 资源序列、记录 `+4` 骨骼资源以及对象 `+f4` 过渡计数与 `+f0` 输入历史。

旧 `prepareHistory()` 仅比对动作地址、缓冲地址、数量与逻辑阶段，导致同阶段内切帧或换资源时误写旧历史（旧代码复现失败：`FAIL same-tick changed native frame cannot replay another sample history input` 及 `--render-history-only` 的 `FAIL real render hook frame change uses current native transition history not prior sample input`）。修复后历史键补齐归一化帧号（按原生总帧取模）、总长度、步长、当前骨骼资源地址与过渡计数，仅全部一致时回放。

## 2. 验证与实机核对

229 项完整夹具与 222 项渲染路径检查通过（独立回滚恢复 219 项），证据位于 `runtime/maintenance/motion-history-key/VERIFICATION.txt`。实机使用 `runtime/Play-motion.cmd` 对照 `Play-baseline.cmd`，重点观察走停转身、对话进出与换区首动作。
