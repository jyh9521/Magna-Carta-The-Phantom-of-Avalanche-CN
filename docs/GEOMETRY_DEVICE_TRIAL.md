# 几何显示设备路径对照（HAL vs T&L HAL）

## 1. 背景与前提

2026-10-12 会话 `session-20261012-120122-401`（退出码 `0`）确认 `TEXTURE_LIFETIME_READY` 与四次 `TEXTURE_LIFETIME_UNBOUND_BEFORE_DELETE`，但模型闪烁与地形缺失依旧存在。DDrawCompat 日志显示实际设备为 `IID_IDirect3DTnLHalDevice`（D16、sysmem 顶点缓冲），驱动 RVA `0x1c450` 存有 HAL GUID 并在 `0x2b5d` 用于 `EnumZBufferFormats`。

## 2. 单变量对照配置

保持固定版 DDrawCompat v0.7.1（[GRAPHICS_CANDIDATE.md](GRAPHICS_CANDIDATE.md)）、纹理删除前解绑候选（[TEXTURE_LIFETIME_CANDIDATE.md](TEXTURE_LIFETIME_CANDIDATE.md)）、原资源与窗口配置不变，仅在 `hal` 组增加 `SupportedDevices = hal`（依据 [DDrawCompat SupportedDevices](https://github.com/narzoul/DDrawCompat/wiki/Configuration#supporteddevices)），`standard` 组恢复原配置：

```powershell
python tools/graphics_compat.py select-profile --workspace build/runtime/diagnostic-game --profile hal
python tools/graphics_compat.py select-profile --workspace build/runtime/diagnostic-game --profile standard
```

启动对照使用 `tools/launch_graphics_trial.ps1 -Python <Python路径> -DevicePath hal`（或 `standard`），对应本地 `LaunchHalTextureFix.cmd` / `LaunchTextureFix.cmd`。

## 3. 验证与实机验收要点

- **工具测试**：58 项单元测试通过（覆盖 `standard → hal → standard` 字节往返、篡改拒绝与原子写失败回滚，隔离回滚恢复 53 项）。
- **实机对照**：读取同一存档在相同镜头观察至少 60 秒，日志须确认实际选中 `IID_IDirect3DHALDevice` 与 `TEXTURE_LIFETIME_READY`；若 HAL 无改善则保持 `DISPLAY-01` 未修复并恢复 `standard`。
