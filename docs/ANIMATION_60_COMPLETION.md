# 共享相位人物与摄像机插值候选

> [!WARNING]
> **2026-10-14 空间解释更正**：非空父参数的登记矩阵仍是队列世界变换，相机在 `ASRRender` 消费时另乘。下文的逆相机方案与旧完整副本入口均为历史记录，不再作为当前实现或部署方式。当前使用唯一 `runtime/data` 与 `runtime/Play-motion.cmd`，详见 [队列世界修正](MOTION_QUEUED_WORLD_REPAIR.md)。

2026-10-13 完整 60 FPS 动作阶段候选实现（实机游玩验收待执行；汉化数据、已验收 4K 标题及正常副本保持不变）。

## 1. 源绑定静态事实

- `MCAlpha.dll` SHA-256：`5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`
- `Asura.dll` SHA-256：`f81e7c458d43b77210311499b39b9be2c4895e3a3b356d2e848b6e84210d2557`
- `AsrD3DDrv.dll` SHA-256：`00d443327abf56c94f9f088515ab29be63bab9650771a5cacdcef20ab85eff29`

| 模块 / 位置 | 静态机制与 REA 证据 |
| --- | --- |
| `MCAlpha` RVA `cdc4` / `cf61` | 逻辑调度器在 `cf61` 消耗 callback 后读取调度信息（守卫原字节 `8b55f88b45ec`，返回 `cf67`）。`+8` 为间隔、`+10` 为余留、`+4` 为 callback；`ebp-4` 为消耗次数、`ebp-10` 为时钟差。仅观察控制器 `engine+f2250` 的 33 ms 任务（`ev_d7610017603ab2eb108705959301d42cebbbf3ec9c2b530ceb8faffbded109a9`） |
| `MCAlpha` RVA `1d810` / `1db27` | 活动相机指针 `f2290`，矩阵 `camera+80` 由 LookAt 构造后经 load/multiply 进入 MODELVIEW（非投影矩阵；`ev_506c02d6b379708a3cfd40dbd94655b683a7efd2e8d30f3307ae5a01710bc2b4`、`ev_61567de627f9e447aeccdf05d0b88ec0cd34f357efa325261a86aac254118000`、`ev_9703932f6c7173790587a94e9a7b358ac1723a588288e70b71693bab08f5734b`） |
| `AsrD3DDrv` 虚表 `1a5a8` | `+290` 为 load（槽 `1a838`、函数 `356a`），`+2d0` 为 multiply（槽 `1a878`、函数 `7036`）。仅在模式 `1700` 且输入指针为活动相机 `+80` 时介入（`ev_1b0b1513086539736458a7a9e70a08a9f790de6bf2d85ea2964f305cf7642ed8`）；UI、纹理与投影原样透传 |
| `Asura` 矩阵与 `ASRRegRender` | 矩阵列主序，乘法为 `left * right`（`ev_b0f52023014d661bcfc86e698bba7c1df48db287fcdc0a031c81728064dd8ce5`）；`ASRRegRender`（RVA `5182f`）逐项复制 16 个矩阵元素至渲染记录（`ev_57d32aa885bdfbc76d1622b27958331a4d4cc5a72f9cb2c07039bfe8bd0740d8`），提交后恢复对象矩阵不影响已提交帧 |

上述证据均为静态反编译与数据流分析，完整记录位于本地 `build/motion60-complete-evidence/`。

## 2. 历史实现设计

- `render_timeline` 为平台无关的数学模块：插值相位直接取 `逻辑余留 / 33`，tick 仅随原 callback 消耗推进，不引入独立墙钟猜测相位。
- 相机按逆视图刚体姿态插值后再求逆提交；人物矩阵（历史方案）先移除平滑相机、插值纯世界变换再重新合成，绘制及 SEH 结束路径恢复原逻辑姿态与 modelview，相机原数据保持只读。
- 首次初始化、任务身份变更、超过 250 ms 停顿、5 次追帧上限、跳 tick、非刚体/非有限矩阵、超过 256 单位传送与大幅切镜时重置并保持当前值；逻辑仍维持约 30Hz（增加最多 1 逻辑 tick 视觉延迟），粒子与材质动画未改造。

## 3. 构建与历史独立副本

```powershell
cmake --build build/advanced-display-native --config Release --target workspace_profile motion60_fixture render_timeline_fixture
build/advanced-display-native/Release/motion60_fixture.exe
build/advanced-display-native/Release/render_timeline_fixture.exe
python tools/prepare_motion_trial.py --source build/disc-gate-game --native build/advanced-display-native/Release --locale locales/zh-CN --output build/motion60-complete-game
```

`MC_MOTION60_COMPLETE=1` 仅在独立入口开启，旧入口保持上一版骨骼插值；进程退出时卸载全部内存钩子。

## 4. 玩家验收项（历史入口）

在 `build/motion60-complete-game` 目录中提供四个入口：

1. `Play-30fps.cmd`：同 4K 宽屏画质下的 30Hz 对照。
2. `Play-60fps-legacy.cmd`：仅骨骼插值（世界/相机不变）的上一版对照。
3. `Play-60fps-complete.cmd`：共享相位骨骼、位移/转向与相机候选。
4. `Rollback-motion.cmd`：退出后恢复基准配置，不改动原正常副本。

同存档同站位录制至少 2 秒走路、原地转身、待机与镜头跟随，确认逐帧出现新增中间姿态且耗时、攻击、战斗事件与剧情音画不加速；日志须包含 `MOTION60_COMPLETE_READY`、`MOTION60_CLOCK_APPLIED`、`MOTION60_CAMERA_APPLIED`、`MOTION60_WORLD_APPLIED`。
