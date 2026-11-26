# 带缩放模型世界变换的相位修正（2026-10-19）

玩家复验上一轮后反馈两项现象：左下角出现暗条，走动时人物眼球仍会外突。上一轮“补齐刚性 renderer”仅覆盖其中一条路径，并未解决带缩放部件的分离问题。

## 1. 现场日志与根因分析

开始排查前先将 `runtime/cache/profile.log` 备份至 `build/affine-world-repair/player-profile.log`：

- 日志中未出现 `MOTION60_RIGID_APPLIED`，说明不能依据上一轮双 renderer 夹具推断眼球走了刚性路径。
- 多个统计窗口记录到 `draws=480, world_draws=240, world_skipped=240` 及 `draws=540, world_skipped=300`：骨骼已处于插值中间相位，但大量世界变换因未通过 rigid 守卫而被旁路。
- **根因**：此前世界变换轨迹只接受近单位尺度的 proper rigid 矩阵，而骨骼分支早已支持缩放、剪切与反射。同属蒙皮对象时，身体完成插值而带缩放部件的 world 矩阵仍停留在当前原生 tick，从而在移动时产生分离。

> [!NOTE]
> `world_skipped` 不输出具体矩阵数值，无法仅从日志确认具体眼球模型 ID 或缩放系数。

## 2. 复现夹具与修复实现

### 最小复现夹具

在 `rigid_motion_fixture` 中新增 `--affine-skin` 与 `--reflected-skin`：

- 两个对象共用真实安装的 skin 虚表入口与同一逻辑时钟；部件世界矩阵带有 `0.5` 尺度（局部坐标做对应补偿，两个原生端点精确重合，该 `0.5` 仅为复现参数）。
- **修复前**：在 tick 起点输出 `body=0, part=20`，退出码 `1`。
- **修复后**：遍历 `0..32` 全部余数相位，部件与身体始终对齐，世界尺度与原生 pose/world 逐字节恢复；`--reflected-skin` 覆盖负 X 尺度，且对象缓冲区紧贴 `NOACCESS` 页以校验内存边界。

### 生产代码改动

- `TransformTrack` 新增 `sampleAffine`（仅供模型世界轨迹使用），复用已验证的极分解与稳定反射插值，保留缩放、剪切、手性、同 tick 稳定性及切场景/追帧保护。
- 保留原 `sample` 的 rigid 守卫与全部相机行为，不将相机改为可缩放矩阵；奇异、非仿射、非有限或病态矩阵仍原样旁路。
- 骨骼、模型世界变换与相机继续共用同一 33 ms 余数相位，不改动逻辑计时、事件、碰撞或存档。
- 新增一次性日志 `MOTION60_AFFINE_WORLD_APPLIED` 记录命中骨骼数（不输出姿态数组或对象地址）。

## 3. 验证与复验入口

```powershell
cmake --build build/native --config Release --target rigid_motion_fixture motion60_fixture render_timeline_fixture
build/native/Release/rigid_motion_fixture.exe --affine-skin
build/native/Release/rigid_motion_fixture.exe --reflected-skin
build/native/Release/render_timeline_fixture.exe
```

- 数学夹具 2,309 项检查全部通过，蒙皮/刚性/缩放/反射钩子及 SEH / 三槽恢复均通过。
- 在独立源码副本中恢复三个原文件重编后，重新复现 `body=0 / part=20` 失败，确认回归有效。
- **验证边界**：该机制高度吻合移动时带缩放部件与身体分离的现象，但眼球实际归属与最终画面表现仍以玩家使用原 `runtime/Play.cmd` 实机复验为准。
