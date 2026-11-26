# 运行环境、兼容层与无盘运行静态调查（2026-10-12）

本页记录项目初期对上游工具、兼容层方案与运行依赖的静态调研，后续实测进展见 [SAMPLE_AUDIT.md](SAMPLE_AUDIT.md)、[UNPATCHED_DRIVER_TRIAL.md](UNPATCHED_DRIVER_TRIAL.md)、[BORDERLESS_UNPATCHED_TRIAL.md](BORDERLESS_UNPATCHED_TRIAL.md) 与 [GRAPHICS_CANDIDATE.md](GRAPHICS_CANDIDATE.md)。

## 1. 固定参考来源

| 上游仓库 | 固定 commit | 许可与用途 |
| --- | --- | --- |
| [Nejuf/magnacarta](https://github.com/Nejuf/magnacarta/tree/9ce77cace0d717f5ad75bb2910517802e55932c8) | `9ce77cace0d717f5ad75bb2910517802e55932c8` | BSD-2-Clause（Derrick Sobodash 2003, 2012）；英文工具与格式线索参考，不适用于商业 DLL |
| [narzoul/DDrawCompat](https://github.com/narzoul/DDrawCompat/tree/2c9a07fdf9308e2b0b117886a7e363b149ee1bc7) | `2c9a07fdf9308e2b0b117886a7e363b149ee1bc7` | 0BSD；DirectX 1–7 兼容层与无边框配置参考（[Wiki](https://github.com/narzoul/DDrawCompat/wiki/Configuration)） |
| [FunkyFr3sh/cnc-ddraw](https://github.com/FunkyFr3sh/cnc-ddraw/tree/279a057ee7e1e4d584b56141c014ab01f3c6ee6d) | `279a057ee7e1e4d584b56141c014ab01f3c6ee6d` | MIT；面向 2D DirectDraw 游戏的参考对比 |

其他外部参考：[dgVoodoo2 作者说明](https://dgvoodoo2.dege.freeweb.hu/dgVoodoo2/ReadmeGeneral/)（专有条款，非开源）、[DxWnd](https://sourceforge.net/projects/dxwnd/)、[SDL3 Gamepad 文档](https://wiki.libsdl.org/SDL3/CategoryGamepad)。

## 2. 兼容层评估汇总

| 候选 | 定位与适用条件 | 本作评估 |
| --- | --- | --- |
| **DDrawCompat** | DirectX 1–7，支持 `FullscreenMode=borderless`，明确不支持与其他兼容层叠加 | 适合 Direct3D 分支单层试验 |
| **dgVoodoo2** | Glide / DirectX 1–9 转 D3D11/12 | Direct3D 独立对照候选；作者专有许可，不纳入 MIT |
| **cnc-ddraw** | 经典 2D DirectDraw 重实现 | 不假定适用于本作 3D 渲染 |
| **DxWnd** | 窗口化/兼容钩子工具 | 许可与副作用未核查，不打包 |

## 3. 初期无盘与运行待查项

- 需核实 `MC_PLAY` 是否仅作存在性检查、盘上是否含必需媒体/资源、完整硬盘安装路径机制及保护模块触发条件（主机注册表 `build 26300.9550 / DisplayVersion 26H2`、`ProductName` 仍为 Windows 10 Home）。
- 完整测试输入包括原版安装、光盘/补丁、各阶段存档、音视频样本及硬件/DPI/刷新率环境记录。
