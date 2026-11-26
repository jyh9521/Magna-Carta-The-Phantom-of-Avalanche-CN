# 原生动作时钟链路与受限诊断

## 1. 源绑定静态时钟链路

目标 `MCAlpha.dll` SHA-256：`5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`（REA 证据：注册引用 `ev_3c2f8f3a8ffb5e08b7254e2ae3da55dfb332d7f2bd4d6ffee7bd1b5a2d052899`、周期字段 `ev_4d24a94d76bd4d40fb41b3867585a012d434950ebe1e234beb90495c3541c077`、区域任务虚表 `ev_ec3456f45f6a7af19c1f820abb89ed00d005beeea8727147af7f1d4e4fe59c48`、场景转发 `ev_67fbc488168829550f1b11cb5ed13e073de783cc931084dba12aa8fc50a569fc`、绘制循环 `ev_274a1fe23a0844297b899e87e719b060dc91dbe721080b182e979a708f7cf9fb`、调度器 `ev_e3f8af461b64e146be8ba6dc8c9a7cacf77ede74e6944b38cd6ad01d62d5e78f`）：

- `0c990` 通过任务工厂表切换任务；`0cb4f` 建 `0x24` 字节调度记录，`0cc69` 写周期 `+8`（已核 8 处直接注册 `608d2`、`60faa`、`61ba7`、`63047`、`8ab17`、`8ad13`、`b1412`、`b62d2` 均传入 `0x21 = 33 ms`，约 30.3 Hz）。
- `0cdc4` 逐记录调用 `vtable+8`（每轮最多补 5 次）；区域任务 `62fc0`（虚表 `c0f20`）经 `6333e → 02b16 → 6b2d8` 更新逻辑，绘制循环 `631a0` 另经 `63322` 调用 `vtable+10` 提交画面。因此逻辑周期固定 33 ms，60Hz 呈现靠插值补齐中间态（含 1 逻辑 tick 视觉延迟）。

## 2. 受限只读诊断字段（`motion_diagnostics.h`）

每至少 1,000 ms 输出一行 `MOTION60_DIAG`（上限 120 行，纯标量不录骨骼数组或绝对地址）：

- `clocks` / `updates` / `owner_switches` / `generation_changes` / `invalid`：33 ms 调度记录、消耗更新与任务切换计数。
- `draws` / `midpoints`：到达插值路径与 `0 < alpha < 1` 次数。
- `resets` / `resource` / `phase` / `same_frame` / `jumps`：缓存重置分类统计。
- `bones` / `unsupported` / `near_stretch`：骨骼矩阵总数、拒绝近刚体数及轴长平方误差 `> 0.0005` 计数。
- `job_vtable_rva`：窗口末任务虚表 RVA（区域任务为 `c0f20`）。

213 项夹具验证通过（独立回滚恢复 86 项），证据保存在 `runtime/maintenance/motion-clock/VERIFICATION.txt`；实机通过 `runtime/Play-motion.cmd` 采样 `runtime/cache/profile.log`。
