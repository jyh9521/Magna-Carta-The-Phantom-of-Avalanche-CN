# 动作循环边界绘制缓存修复

## 1. 根因与修复

- 目标 `MCAlpha.dll` SHA-256：`5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`。
- 原动作更新 `0x5203ea50` 在 `actor+3c == 1` 且帧达 `action+4` 时将 `actor+40` 归零循环。旧 `absoluteHook` 仅放行同帧或 `frame + 1`，导致末帧到 `0` 时错误重置插值缓存并产生跳变（4 帧回放 `3 → 0` 时旧代码报错：`native loop wrap begins at previous last pose, not first-frame snap`）。
- 修复后新增 `Cache.clipLength`，仅在同一动作、相同总长且相邻逻辑阶段时允许 `length - 1 → 0` 连续插值（用 64 位整数防溢出），倒退、跳帧、时钟或资源变更仍按原规则重置。

## 2. 验证与实机核对

77 项原生夹具与 432 项 Python 检查通过（独立回滚恢复 68 项）。实机使用 `runtime/Play-motion.cmd`（`motion-space.dll`）对照 `Play-baseline.cmd`，观察待机 30 秒循环回起点与走停转身是否仍有跳变或拖影。
