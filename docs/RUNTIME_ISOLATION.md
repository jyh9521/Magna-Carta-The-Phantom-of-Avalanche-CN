# 副本启动与进程配置隔离

## 1. 隔离机制与安全边界

为在不修改原版安装目录、HKLM 安装登记与 HKCU VirtualStore 的前提下运行隔离工作副本（`build/runtime/game/`），x86 启动器创建进程专属的 HKCU 临时配置会话，在会话内覆盖 `Directory`（指向工作副本）与 52 字节 Direct3D `MCSetting`。

- 进程启动前载入 `workspace_profile.dll`，仅对主程序、`MCAlpha.dll`、`Asura.dll` 或 `MCSetup.exe` 的注册表导入表执行内存重定向：拦截 `SOFTWARE\Softmax\MagnaCarta` 及其子键访问并指向独立会话键，进程退出后自动清理会话（`MCBeta.dll` / `protect.dll` 不参与重定向，不修改磁盘 EXE/DLL）。
- 启动器强制 Win32 构建，校验 `MagnaCarta.exe` 与 `MCAlpha.dll` SHA-256（见 [SAMPLE_AUDIT.md](SAMPLE_AUDIT.md)），禁止工作区或日志落入原安装目录，拒绝无法在 ANSI 代码页无损表示的路径，并通过独立 Job 对象管理测试子进程。
- API 语义参考 [CreateRemoteThread](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-createremotethread) 与 [Registry Virtualization](https://learn.microsoft.com/en-us/windows/win32/sysinfo/registry-virtualization)。

## 2. 构建、验证与恢复

```powershell
cmake -S src/runtime -B build/runtime-native -G "Visual Studio 17 2022" -A Win32
cmake --build build/runtime-native --config Release
python tests/check_runtime_isolation.py --bin build/runtime-native/Release --profile build/runtime/MCSetting.direct3d.bin --output build/runtime-isolation-new
```

- **自动化检查**：`tests/check_runtime_isolation.py` 8 项检查全部通过（基线只读、重定向读、隔离写、原 HKLM/VirtualStore 摘要不变、退出清理、错误配置拒绝、原安装目录拒绝、越界会话清理拒绝）。
- **副本采样**：两次 20 秒限时采样（主动终止退出码 `124`）确认加载副本 `MCAlpha.dll`、`Asura.dll`、`AsrD3DDrv.dll` 与 Direct3D 分支，原安装 11,784 文件与注册表摘要均保持不变。
- **启动与异常清理**：手动入口为 `& tools/launch_workspace.ps1` / `build/runtime/LaunchDirect3D.cmd`（`-Timeout 20` 仅用于限时采样）；若父进程异常终止遗留会话键，可运行 `workspace_launcher.exe --cleanup-session PID-TICK` 清理。
