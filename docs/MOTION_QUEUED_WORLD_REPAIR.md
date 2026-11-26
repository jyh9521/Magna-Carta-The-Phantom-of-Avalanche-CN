# 队列世界矩阵与延后相机：移动抽动修正（2026-10-14）

## 1. 原生渲染队列闭合调用链（已验证）

目标 `MCAlpha.dll`（`5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`）与 `Asura.dll`（`f81e7c458d43b77210311499b39b9be2c4895e3a3b356d2e848b6e84210d2557`）静态反编译确认：

1. `3a200` 构造骨骼观察对象（虚表 `bd9f4`，`+4` 槽 `bd9f8 → 3b0c0`），`3df5a` 存入 `actor+5c`（`ev_2844610b41ef561d32b911a1660f002d7a118573fdc0d137d86a3f7c432de45c`、`ev_d2cec64384ce051ea1a2ff8625ff6f0fe7e241eb3b8024ff738f17baee6ef8e1`）。
2. `47416` 在临时 push/pop 保护区内用相机算屏幕坐标，退出保护区后再调 `3f00d → 3b0c0`（`ev_d792a7dd30a58b301dcdfbd41b4bc179253acbf3f30b1dc30764b60868aee8fc`、`ev_63db265cb920775fce43f8dcab480f49d48f9ef0405bfff8f70d9c0c1c9db43e`）。
3. 区域 `631a0` 先经 `63322` 登记世界矩阵（`3b0c0` 写入 `parent * object+4c` 并由 `ASRRegRender` 复制入队），随后 `1d604`/`1d9d9` 才加载相机，最后 `ASRRender`（RVA `516fd` 转发 `4eec1`/`4f8d9`/`50047`/`50b89`）在消费队列时再乘队列 `+0x364`（字节 `+d90`）矩阵（`ev_bf8406c4b0c93ac6fe7e0990932e57a9a652417a4f036646f7bc49b30cfc91d3`、`ev_5afe63cc759964c3f18ba8aed409265c0fa91c03d9d9dd90eb0aa33baeb95bcd`、`ev_50e96a78e8135f048c43ada981fe09cacbf1c579f56213572e7e54d1e3558fa6`、`ev_432fcea834005559e841cadb0455ef74f19f1d6b9fc700d5d1e5571d0be2139a`、`ev_c6a0ad80508bc5caf35cd49e81618653cf1b6bbbea1ad3281de37e9f82b655c9`、`ev_43abee2c7f1511b1121b62b79f6e7b002d4293baa4a56bef047cab89f596ee80`、`ev_5cf6c51306dea307686eab8bf6ec11fa9e985e111647be4e5b5af43a1ca44e8d`）。

## 2. 根因修复与离线验证

- **原缺陷**：旧非空父矩阵分支误以为登记矩阵含相机，先求逆相机再插值、恢复时又乘回相机，导致移动时世界轨迹被相机污染且 `object+c` 被恢复成错误空间（旧代码在新夹具报错：`FAIL queued parent world matrix restores exact native world not inverse-camera result`）。
- **修复**：非空父矩阵分支改为直接插值登记世界矩阵并逐字节恢复原 `object+c`，不再逆相机，也不依赖 `cameraState.valid`；相机继续在驱动钩子中独立插值。
- **验证结果**：893 项钩子检查全部通过（`QUEUED_WORLD_REPLAY PASS samples=32 camera_motion=true camera_rotation=true queue_before_camera=true world_restore=exact game_started=false`，独立回滚恢复 264 项）；日志标识更新为 `source_space=queued_world`。实机用 `runtime/Play-motion.cmd` 与 `Play-motion-gamepad.cmd` 验证待机/直走/转身/停步表现。
