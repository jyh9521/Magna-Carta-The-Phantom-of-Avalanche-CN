# 手柄导航：按实际分发结果提交输入状态

## 1. 根因复现与原生顺序

旧导航函数进入后立即写入 `consumed = serial` 并推进连按计时，随后才检查 GUI 活动状态与焦点目标，导致非活动根节点提前吞掉同帧方向输入（旧源码复现失败：`FAIL inactive root must not consume same-frame direction intended for active menu`）。

核对 `MCAlpha.dll`（SHA-256 `5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`）的 `55134`、`565d2`、`567ed`、`4d3a0`（REA `ev_157d116052ecd271a7da32655d4da26c6b9c57066014e4ece83ac9129df751d9`）：原生 `55134` 先分发子 GUI 再检查自身 `+160`/`+e8` 资格，子节点或自身消费返回 `1`、否则返回 `0`。旧收集器在遍历前即跳过非活动父节点，与原生子优先顺序矛盾（中间版本复现失败：`FAIL inactive parent must retain active descendant navigation like native child-first dispatcher`）。

## 2. 修复实现与验证

- 无效、非活动或无目标的根节点不再提前提交序号或推进连按时间；仅在实际移动焦点后提交（保持 350 ms 首次延迟与 100 ms 重复间隔）。
- 原生分发返回 `1` 时记录本帧已消费，防止键盘专用界面被其他根节点抢走输入；原生方向消费者按实际返回值判断消费，返回 `0` 时允许后续界面继续处理。
- 收集器改为先递归子节点再过滤父节点自身，保留非活动父节点下活动子节点的独立资格。
- **验证结果**：32 项 UI 夹具、51 项输入/移动夹具、IAT 守卫与 229 项动作夹具全部通过；独立源码回滚恢复 20 项旧行为，证据保存于 `runtime/maintenance/gamepad-dispatch-routing/VERIFICATION.txt`。

## 3. 实机验收

使用 `runtime/Play-gamepad.cmd` 测试主菜单方向/连按/A/B，反复切入状态、保存、读取、音频页再返回，确认打开后首次方向不丢失、原生列表窗口不被虚拟焦点抢占；通过后再测 `runtime/Play-motion-gamepad.cmd`。
