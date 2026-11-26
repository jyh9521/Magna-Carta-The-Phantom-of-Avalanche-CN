# 过渡历史容量：回收过期逻辑阶段

## 1. 问题与修复

REA 核对 `MCAlpha.dll`（SHA-256 `5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`）的 `3b0c0`、`3ea50`（`ev_9e4ac834cbafe693bcacffb9558926eed296bca6165bcd65dd427b632431e51f`）：原生渲染器每次绘制都会经 `object+f0` 过渡并写回，同逻辑阶段重绘须复用起始输入历史。

旧 `prepareHistory()` 上限 128 个对象且填满后永不回收过期逻辑阶段/场景代次的条目，导致新角色失去历史回放保护（旧源码复现失败：`FAIL expired history capacity must admit new actor and replay same-tick transition input`）。修复后在容量满时仅淘汰已过期的非当前阶段/代次条目，当前阶段历史全部保留，上限维持 128 不变。

## 2. 离线验证与实机核对

219 项原生夹具通过（独立回滚恢复 213 项），证据位于 `runtime/maintenance/motion-history-capacity/VERIFICATION.txt`。实机通过 `runtime/Play-motion.cmd` 与 `runtime/Play-baseline.cmd` 对照，连续跨区后观察是否仍出现抽搐并检查 `runtime/cache/profile.log`。
