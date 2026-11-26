# 纹理删除前解绑候选

## 完整转储现场证据

诊断会话 PID `11760` 采集到约 380 MiB 完整转储（22 个线程）：

- 恢复的首次异常位于 `d3dim700.dll` RVA `0x71b8`，读取地址 `0xC`（通过内部引用读取引用计数时对应指针为 `0`）。
- 调用来自 `AsrD3DDrv.dll` RVA `0x7bb0` 处的 `SetTexture`，返回地址 `0x7bb6`。
- 当前设备阶段为 `0`，新纹理 ID 为 `301`，新 surface 虚表位于系统 `ddraw.dll`；设备旧绑定指针指向以 `0xff000000` / `0xffffffff` 开头的数据，内部偏移 `0x2c`/`0x30` 均为 `0`。

仅凭单次内存快照无法确定是释放后重用、越界写还是其他损坏，因此不将释放历史或根因标为已确认。`tools/analyze_texture_state.py` 锁定 `d3dim700.dll` 时间戳、`SizeOfImage`、故障 RVA 与驱动调用点，遇到未知布局或索引时拒绝读取。

## 候选机制

静态分析表明，该驱动 `DeleteTextures` 路径会释放纹理表项并归零，但未先对设备调用 `SetTexture` 解绑。本候选跟踪 `BindTexture` 绑定的阶段与纹理 ID，在删除匹配 ID 前先对对应设备阶段设置空纹理，再调用原删除函数。

- 仅解绑删除列表命中的阶段，不清空其他绑定、不跳过绘制、不吞异常，原参数、调用次数与返回值保持不变；设备对象变化时清空跟踪表。
- 该机制仅针对绑定生命周期，其他创建/上传路径与未跟踪绑定仍需现场验证。

## 版本锁与启用方式

- **目标驱动**：`AsrD3DDrv.dll`，SHA-256 `27db21dee7dde8ca3463e11fab57cc0b7cf6a7ed3338c950b6b1181eed7959ed`。
- **虚表槽位**：驱动虚表 RVA `0x1a5a8`，`BindTexture` 槽 `0x2c` 指向 RVA `0x7b2f`，`DeleteTextures` 槽 `0x104` 指向 RVA `0x5390`。
- 启动前校验文件哈希，加载后校验 PE32、`SizeOfImage`、原槽位值与预期指令；仅在进程内存中替换两个虚表槽并恢复页保护，不改动磁盘 DLL。
- 默认关闭，仅在显式传入 `--texture-lifetime` / `-TextureLifetime` 时启用。加载成功输出 `TEXTURE_LIFETIME_READY`，实际解绑输出 `TEXTURE_LIFETIME_UNBOUND_BEFORE_DELETE`，失败输出 `TEXTURE_LIFETIME_UNBIND_FAILED`。

```powershell
& tools/launch_workspace.ps1 -Workspace build/runtime/diagnostic-game -CaptureException -TextureLifetime
```

该候选仅用于独立诊断副本（专用入口 `LaunchTextureFix.cmd`），正常入口始终关闭；移除参数或退出进程即恢复原行为。

## 验证与实机观测结果

- **离线验证**：自建夹具验证删除前解绑、保留无关绑定、双阶段处理、返回值保持以及合成 PE 下的未知映像拒绝、双槽安装/重复安装、页保护恢复与精确回滚；53 项单元测试与 8 项注册表隔离回归通过。
- **实机观测**：后续会话 `session-20261012-120122-401` 日志记录了 `TEXTURE_LIFETIME_READY` 与 4 次删除前解绑并正常退出（退出码 `0`），实测未再报错，但模型显示异常未见改善。几何显示问题转入 [设备路径对照](GEOMETRY_DEVICE_TRIAL.md) 继续排查。
