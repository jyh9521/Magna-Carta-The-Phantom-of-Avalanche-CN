# 未更新驱动对照试验

## 调查背景

社区关于模型、森林几何及纹理消失的同类报告见 [GameFAQs 讨论帖](https://gamefaqs.gamespot.com/boards/582633-magna-carta-the-phantom-of-avalanche/79418682)；[Nejuf 安装指南](https://github.com/Nejuf/magnacarta-installguide/blob/main/InstallGuideForMagnaCartaThePhantomOfAvalanche.md#applying-the-patch) 收录了恢复升级补丁前 `Drv` 目录的方法。鉴于 HAL 设备参数对照未改善 `DISPLAY-01`，本轮单变量切换驱动版本进行验证。

## 驱动来源与二进制比对

参考仓库 `Nejuf/magnacarta`（维护者 Nejuf，固定 commit `9ce77cace0d717f5ad75bb2910517802e55932c8`）的 [Drv_unpatched 目录](https://github.com/Nejuf/magnacarta/tree/9ce77cace0d717f5ad75bb2910517802e55932c8/Drv_unpatched) 提供了两份未更新驱动（仓库不提交或分发商业游戏 DLL）：

| 文件 | 补丁后驱动 SHA-256 | 上游未更新驱动 SHA-256 |
|---|---|---|
| `AsrD3DDrv.dll` | `27db21dee7dde8ca3463e11fab57cc0b7cf6a7ed3338c950b6b1181eed7959ed` | `00d443327abf56c94f9f088515ab29be63bab9650771a5cacdcef20ab85eff29` |
| `AsrGlDrv.dll` | `ad6b5cafdcebcecf41754dbd0b225fe898a08282b917c2205a00da4317ca4e46` | `54d037a13d2e76dc06b6eff47219ca25f0af8cc1ec66683bd856b07088a518fc` |

两组驱动体积分别为 `155,648` 与 `45,056` 字节，均为 PE32/x86，6 项导出名称与序号完全一致；候选驱动对本地 `Core`、`Asura`、`MSVCP60`、`MSVCRT` 的全部导入（含 `AsrD3DDrv` 对 `Asura` 的 267 项导入）均在当前依赖导出表中命中。因原版 CD1 的 InstallShield `DATA1.CAB` 暂未独立解包，此处标注为“上游未更新驱动”。

## 隔离部署与回滚命令

从无兼容层工作基线复制至独立目录 `build/runtime/unpatched-game`，仅替换 `Drv/` 下两份 DLL，其余程序、引擎、存档与资源保持不变：

```powershell
python tools/prepare_workspace.py --source build/runtime/game --target build/runtime/unpatched-game --manifest build/unpatched-driver-evidence/game-copy-manifest.json
python tools/driver_candidate.py apply --workspace build/runtime/unpatched-game --source build/unpatched-driver-evidence/upstream
python tools/driver_candidate.py rollback --workspace build/runtime/unpatched-game
```

`driver_candidate.py` 按固定哈希校验两份源文件，拒绝未知游戏/引擎哈希、未知驱动、符号链接、已有兼容层或重复应用；应用前将原驱动备份至 `.driver-trial-original` 并在 `.driver-trial.json` 记录状态与哈希，回滚时全量校验后恢复原字节。专用入口 `LaunchUnpatchedDriver.cmd` 显式选用该副本与 Direct3D 配置，启用异常采集但不启用 `TextureLifetime`（旧槽位地址仅适用于补丁驱动）。

65 项单元测试全部通过，覆盖两驱动往返、未知输入、图形层冲突、历史状态、篡改拦截与写入失败恢复。

## 首轮实机验收结果（2026-10-12）

实机测试反馈**读档场景模型与地形显示恢复正常**。对应会话 `session-20261012-122543-833`（PID `37588`，目录 `build/runtime/unpatched-game`）日志确认加载副本 `Drv/AsrD3DDrv.dll`，自然退出码 `0`，未启用 `TextureLifetime` 且无额外图形层 DLL，驱动哈希与固定来源一致。

未更新驱动由此确立为当前可用显示基线；后续无边框、高分辨率与输入增强均基于独立副本叠加，不直接污染该基线。补丁驱动导致异常的具体指令尚未逐条定位，多场景切换、长时间运行、新游戏与音视频等项目留待后续系统回归。
