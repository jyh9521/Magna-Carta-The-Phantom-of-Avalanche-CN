# 场景缺失与模型闪烁：DDrawCompat 图形兼容候选（已撤回）

> [!WARNING]
> **候选已撤回**：在补丁驱动基线上读档实测触发闪退（自然退出码 `0xc000041d`，系统 `ddraw.dll` `10.0.26100.8115` 偏移 `0x0003b717`），隔离副本已移除兼容层并恢复无层基线。后续试验依次转向 [D3D11 候选](D3D11_CANDIDATE.md)、[转储分析](CRASH_ANALYSIS.md) 及 [未更新驱动基线](UNPATCHED_DRIVER_TRIAL.md)。

## 1. 问题现象与上游来源

2026-10-12 测试反馈模型闪烁及大面积黑色场景缺失（问题编号 `DISPLAY-01`）。候选单层试验采用 DDrawCompat v0.7.1（固定 commit `2c9a07fdf9308e2b0b117886a7e363b149ee1bc7`，0BSD 许可）：

- [固定发行页](https://github.com/narzoul/DDrawCompat/releases/tag/v0.7.1) · [固定源码与许可](https://github.com/narzoul/DDrawCompat/tree/2c9a07fdf9308e2b0b117886a7e363b149ee1bc7) · [官方配置说明](https://github.com/narzoul/DDrawCompat/wiki/Configuration)
- 发行 ZIP SHA-256：`0c33ecb1c01c1c779063b490a2e818f6d9227b3b4ee827c51790fb0fd59b17c5`
- x86 `ddraw.dll` SHA-256：`f75f0ac48d2782f225c483dc2f1142303a513e8dd8a60793891ade89f64755ea`

仅部署 `ddraw.dll`、`DDrawCompat-MagnaCarta.ini`（`borderless` / `app` 比例与尺寸 / `info` 日志）与 `.graphics-compat.json`，不提交第三方二进制。

## 2. 部署、移除与探针检查

```powershell
python tools/graphics_compat.py apply --workspace build/runtime/game --package build/graphics-research/DDrawCompat-v0.7.1.zip
python tools/graphics_compat.py remove --workspace build/runtime/game
python tools/check_graphics_probe.py --probe build/runtime-native/Release/graphics_probe.exe --dll C:\Windows\SysWOW64\ddraw.dll --repeat 3 --report build/native-graphics-acceptance.json
```

## 3. 历史测试与撤回记录

- 初期 20 秒限时采样（退出码 `124`）确认加载 DDrawCompat v0.7.1、IDirect3D7、D16 与 T&L HAL；新增 `hal` 调查配置验证枚举由 `hal=1 tnl=1` 变为 `hal=1 tnl=0`。
- 重复离屏探针中，`standard` 与 `hal` 均出现绘制标记通过但进程退出失败（`AMDXN32.DLL` `0xc0000409`），此后明确规定必须同时检查绘制标记与最终退出码。
- 撤回恢复验证：31 项单元测试、48 项文档检查、3 次原生离屏探针及独立副本 3 文件回滚均通过，`MC00.sav` 与 `MC01.sav` SHA-256 保持不变。
