# 高分辨率文字：C 方案高清字模与纹理桥接入

## 1. 2880×1800 输出门控修正（2026-10-20）

实机反馈在 2880×1800 笔记本屏幕（`ResolutionScale=display(-1)`）下文字仍有颗粒感，日志仅出现 `SCALED_FONT_READY` 而无 `SCALED_FONT_TEXTURE`。根因是旧版按 `GetRenderTarget`/`GetSurfaceDesc` 的内部逻辑尺寸（如 800×600）判断是否开启高清字模，导致高分屏被挡住。

- **修复**：启动器在注入前调用 [EnumDisplaySettingsW](https://learn.microsoft.com/zh-cn/windows/win32/api/winuser/nf-winuser-enumdisplaysettingsw) 读取物理桌面尺寸，结合显示配方与窗口尺寸生成 `MC_SCALED_FONT_OUTPUT`（实际输出宽 `>= 2560` 或高 `>= 1440` 时开启，1080p 与 1080p 窗口保持原字模）；新增 `SCALED_FONT_GATE` 诊断日志与 72 组组合测试 `scaled_font_output_fixture`。
- **更新与回滚**：

```powershell
cmake --build build/native --config Release --target workspace_launcher workspace_profile scaled_font_runtime_fixture scaled_font_output_fixture
python tools/update_scaled_font_output.py --runtime runtime --native build/native/Release --record build/scaled-font-output-evidence/integration
python tools/check_scaled_font_runtime.py baseline --presentation
python tools/check_scaled_font_runtime.py modified --presentation
python tools/check_scaled_font_runtime.py rollback --presentation
python tools/update_scaled_font_output.py --rollback build/scaled-font-output-evidence/integration
```

## 2. C 方案原生纹理链接入与回收

C 方案已接入共享入口 `Play.cmd → Start.ps1 → modules/scaled-font.dll`（锁定引擎 `7e8649425217d3b99d52d11c679761a88c57b125c241b331aea5c25e00e3b15e`，六处 `CALL` 契约见 `assets/runtime/scaled-font-contract.json`）：

- 仅挂接 `31bce` 文字缓存构建中的 `31d97`（`1ef9f`）、`3200e`/`321b3`（`27d21`）、`32056`/`321fb`（`27eb7`）与 `322de` 回收中的 `3235e`（`27e4d`），不修改 `4526e` 原生绘制、测量、切块或磁盘 DLL。
- 14/22 像素逻辑字模使用 4 倍轮廓重栅格（56/88 像素，仍用 Noto Sans SC `wght=500`、统一字号与共享基线，衍生名 `Locale Scaled Glyph Coverage`），保留原文字槽并另建独立 4 倍 BGRA 纹理（单次 CPU 线缓冲 ≤ 16 MiB、GPU 预算 64 MiB / 最多 128 槽、保留 ≥ 32 个空闲驱动 ID；单行任一块失败则整行退回原槽）。
- `SGC1` 缓存（格式见 [FILE_FORMATS.md](FILE_FORMATS.md)）启动时从 `fonts/` 读入一次并由生成头锁定摘要。

## 3. 完整重建、集成与离线 GPU 校验

```powershell
# 1. 从锁定轮廓字体重建 4 倍 SGC1 缓存并生成 A/B/C 对比预览
$env:PYTHONPATH="$PWD/runtime/dependencies;$PWD/tools;$PWD/tests"
python tools/build_scaled_font_coverage.py build --font OUTLINE.ttf --source-lock assets/font-sources/noto-sans-sc.json --font-license assets/licenses/NotoSansSC-OFL.txt --native-header runtime/build-inputs/native_font_data.h --mapping-header runtime/build-inputs/system_message_rules.h --sample locales/zh-CN/probes/scaled-font-preview.json --output build/scaled-font-cache --scale 4
cmake --build build/native --config Release --target scaled_font_fixture
python tools/render_scaled_font_preview.py --cache build/scaled-font-cache --fixture build/native/Release/scaled_font_fixture.exe --font OUTLINE.ttf --output build/scaled-font-preview

# 2. 生成绑定头、编译并运行三态离屏 D3D7 GPU 读回测试
$env:PYTHONDONTWRITEBYTECODE='1'
python tools/integrate_scaled_font.py --cache build/scaled-font-evidence/cache --header build/scaled-font-runtime-evidence/scaled_font_binding.h
cmake -S src/runtime -B build/native -DSCALED_FONT_DATA_HEADER=ABSOLUTE_BINDING_HEADER
cmake --build build/native --config Release --target workspace_profile scaled_font_fixture scaled_font_runtime_fixture
python tools/check_scaled_font_runtime.py baseline
python tools/check_scaled_font_runtime.py modified
python tools/check_scaled_font_runtime.py rollback
python -m unittest discover -s tests

# 3. 共享目录集成、临时关闭对照与完整撤回
python tools/integrate_scaled_font.py --runtime runtime --module build/native/Release/workspace_profile.dll --cache build/scaled-font-evidence/cache --record build/scaled-font-runtime-evidence/integration
powershell -NoProfile -ExecutionPolicy Bypass -File runtime/Start.ps1 -WithoutScaledFont
python tools/integrate_scaled_font.py --rollback build/scaled-font-runtime-evidence/integration
```

三态离屏 3840×2160 D3D7 夹具覆盖 24 组尺寸边界（14/22、1/255/256/257/512/513 宽）共 40 个高清纹理 GPU 读回全部逐像素一致，另验证 1080p 退回与第 128 槽耗尽整行退回；实机 4K 画面需同时核对日志中的 `SCALED_FONT_READY` 与 `SCALED_FONT_TEXTURE`。
