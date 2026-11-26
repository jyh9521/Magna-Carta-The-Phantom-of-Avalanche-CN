# 读档崩溃：真实转储分析与完整对象取证

> [!NOTE]
> 后续已通过 `capture_helper.exe` 成功采集 PID `11760` 完整内存转储，恢复首次读取 `0xC` 异常与设备旧绑定对象字段；对应的删除前纹理解绑候选实现与验证详见 [纹理生命周期候选](TEXTURE_LIFETIME_CANDIDATE.md)。

## 1. 首次异常与次生异常分离

针对 DDrawCompat 读档失败会话（PID `79424`）的 Windows 转储分析发现：

- **最终异常**：`0xc000041d`（系统 `ddraw.dll` RVA `0x3b717`），栈帧经系统 `ddraw.dll`、兼容层 `ddraw.dll`、`user32.dll` 与 `Core.dll` RVA `0x21b4`（异常对话框路径）。
- **最早原始异常（从线程栈恢复的 x86 异常记录与 `CONTEXT`）**：
  - 异常码 `0xc0000005`，读取地址 `0x78`（`EAX=0`）。
  - 故障位置：`d3dim700.dll` RVA `0x9984`（与 `Core.dll` 对话框缓冲区记录的 `0x68ec9984`、目标 `0x78` 吻合）。
  - 调用栈返回点依次为 `AsrD3DDrv.dll` RVA `0x7bb6`、`MCAlpha.dll` RVA `0x2649f`、`0x27f2e` 等。

因此 `ddraw.dll` 处的 `0xc000041d` 是异常弹窗期间的次生异常，并非最早故障点。

## 2. 直接调用点定位与缺口

- 锁定版本 `AsrD3DDrv.dll` 在 RVA `0x7bb0` 经设备虚表偏移 `0x8c` 调用 `IDirect3DDevice7::SetTexture`（返回点 `0x7bb6`），传入纹理阶段 `0` 与非零纹理表项。
- 本机 `d3dim700.dll` 与转储时间戳、`SizeOfImage` 一致，反汇编确认该处先取纹理内部指针再读偏移 `0x78`，与 `EAX=0` 吻合。
- 小转储未包含设备与纹理堆内存，无法判断纹理对象是被释放、创建失败残留还是接口混用；同时该分析不直接套用于 D3D11 会话或无层基线。

## 3. 转储解析工具与完整内存采集器

- **`tools/inspect_minidump.py`**：校验 minidump 流目录、x86 架构与模块基址，从异常线程栈恢复原始异常与 `CONTEXT`（附合成回归测试）：

```powershell
python tools/inspect_minidump.py --dump LOCAL_DUMP --report build/crash-analysis.json
```

- **`graphics_probe`**：补充 A1R5G5B5 托管纹理 6 次重建、120 次绑定及 `--device-tnl` 用例（原生 HAL、T&L 与 D3D11 探针均通过，尚未复现游戏对象故障）。
- **`capture_helper.exe`**：依据 [Microsoft MiniDumpWriteDump](https://learn.microsoft.com/en-us/windows/win32/api/minidumpapiset/nf-minidumpapiset-minidumpwritedump) 采用外部进程写完整内存转储。常规入口默认关闭；显式 `--capture-exception` 时锁定 `Core.dll`（SHA-256 `72c91c8102ee268ef491c41b56180babca90760df31a00075f63aed018d62571`），在异常对话框前生成 `engine-PID-TICK.dmp` 并记录 `ENGINE_FULL_CAPTURE_PASS`，随后保留原对话框与返回值（不吞异常）。

```powershell
& tools/launch_workspace.ps1 -Workspace build/runtime/diagnostic-game -CaptureException
python tools/inspect_minidump.py --dump LOCAL_FULL_DUMP --report build/full-crash-analysis.json
```

- 非交互验证：50 项单元测试、8 项注册表隔离检查及 `capture_core_fixture.cpp` 模拟异常（恢复堆标记、首次读取 `0x78`、返回 `42` 与三项路径守卫）均通过。
