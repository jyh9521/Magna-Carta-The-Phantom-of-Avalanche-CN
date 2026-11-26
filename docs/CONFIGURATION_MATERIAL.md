# 增强配置工具：分段选择与 Material 3 风格

> [!NOTE]
> 本页为配置界面与窗口化适配的专项历史记录；当前源码构建、外部输入与正式发布状态请以 [BUILDING.md](../BUILDING.md) 与 [COMPILED_DESKTOP_RELEASE.md](COMPILED_DESKTOP_RELEASE.md) 为准。

## 1. 界面设计与选项（2026-10-16）

早期入口为 `runtime/Configure.cmd`，标题为《真名法典：冰之魅影》增强配置工具，基于 Windows 自带 WPF 实现（替代旧 Windows Forms，无额外 GUI 依赖），风格参考 [Material 3](https://m3.material.io/get-started) 的冰蓝色调、圆角卡片、选中勾选与胶囊分段按钮；顶部复用 `locales/zh-CN/art/title-wordmark.png`，右下角“伯翎飞云”链接至 `https://blog.blfy.cc/`（仅点击时打开）。

- **分辨率**：1080P（1920×1080）、2K（2560×1440）、4K（3840×2160）、自适应屏幕分辨率。
- **窗口模式**：全屏、窗口化、无边框窗口化。
- **窗口分辨率**（仅窗口化可见）：960×540、1280×720（默认）、1600×900、1920×1080、2560×1440。
- **帧数**：30、60。
- **使用手柄 / 自由视角**：开、关（后续正式版已归档）。

界面支持系统关闭动画时自动停用渐变、原生 `RadioButton` 键盘焦点与滚动布局。

## 2. 配置模式（`schema=2`）与驱动对接

- `schema=2` 保存 `resolution`、`window_mode`、`frame_rate`、`native_gamepad`、`free_view` 与白名单校验的 `window_resolution`（缺省仅在内存中补 1280×720，打开界面不写盘）；兼容读取 `schema=1`，旧 4:3 配方保存后按对应高度转为 16:9 预设。
- `tools/build_configuration_profiles.py` 生成 4×3×2 共 24 份显示 INI 及原生摘要白名单：自适应使用 DDrawCompat v0.7.1 的 `ResolutionScale=display(-1)`（保持 16:9，参考 [官方说明](https://github.com/narzoul/DDrawCompat/wiki/Configuration#resolutionscale) 与 [v0.7.1 源码](https://github.com/narzoul/DDrawCompat/blob/v0.7.1/DDrawCompat/Config/Settings/ResolutionScale.cpp)），全屏使用 `exclusive`，无边框使用 `borderless`。
- **原生窗口模式标志**：`MCAlpha.dll`（SHA-256 `5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`）在 RVA `0x99cf` / `0x9a0e` 无条件将 `engine+0xf1b40` 写为 `1`（REA 证据：`ev_5a0a842a6667e9a0889f2fcb923b39da2d7b8abbc291ee15d64659f93a56687b`、`ev_7706f5a329ade6def3a6711876fb0b0a55c1eb90c52f18b22bc28632e3d72166`、`ev_d375492a426613e8b5922b9a0da4d115e28b87f96fc4521382ed500aa1abbc2a`）。专用配置模块在校验完整 10 字节指令后仅将立即数 `1` 改为 `0`（原窗口创建 RVA `0xc0dd` 已具备带边框样式 `0x12ca0000`）。
- `configuration.dll` 专供 `schema=2` 使用，自由视角（`MC_FREE_VIEW`）在 30 帧下也会安装所需相机钩子而不解锁 60Hz 绘制；所有环境变量与预检 INI 均在结束时恢复。

## 3. 构建、部署与回滚

```powershell
python tools/build_configuration_profiles.py --output build/configuration-profiles --header src/runtime/configuration_display_presets.h
cmake --build build/native --config Release --target workspace_profile workspace_launcher configuration_display_fixture
python tools/update_configuration_runtime.py apply --runtime runtime --native build/native/Release --record build/configuration-deployment
python tools/update_configuration_runtime.py rollback --runtime runtime --record build/configuration-deployment
```

更新器仅替换 33 份小型脚本、配置、字标与自有模块，不触碰游戏目录与存档；回滚若检测到后续改动或新设置保存则整批拒绝。自动测试覆盖 96 种设置组合、24 份原生预设、`VerifyOnly` 及 119 项专用原生夹具。

## 4. 窗口尺寸与后台面缩放修正（2026-10-19）

- **窗口客户区与指针缩放**：原版 RVA `0xc0dd` 仅按逻辑宽高建窗。新模块通过 `MC_WINDOW_RESOLUTION` 在导入槽 `0xbd418` 建窗后按所选 16:9 尺寸居中（计入显示器工作区边界），在 `AsrD3DDrv` `OffsetRect` 导入槽 `0x1a55c`（返回地址 `0x31fd`）将 `Blt` 目标矩形映射至实际客户区，并在 `MCAlpha` `GetCursorPos`/`SetCursorPos` 导入槽 `0xbd3e8`/`0xbd3e4` 做双向坐标缩放（先于宽屏钩子安装）。
- **修复画面缩在左上角**：实机反馈 1920×1080 窗口画面仍缩在左上角。根因为 `AsrD3DDrv` RVA `0x2a2f` 在 `0x2a4c`（返回 `0x2a52`）调用 `GetClientRect` 并按物理客户区创建后台面，而引擎仍只绘制逻辑区域。修复在导入槽 `0x1a560` 仅对该返回点返回逻辑客户区尺寸，使源矩形保持逻辑画布（如 `640×480`）、目标矩形保持物理客户区（如 `1920×1080`）。实机标题启动日志已确认 `WINDOW_BACKBUFFER_SIZE logical=640x480 physical=1920x1080` 与 `WINDOW_PRESENT_SIZE source=640x480 destination=1920x1080`。

## 5. 编译式封装与紧凑布局修订

最新源码将配置窗口收紧至 `720×600 DIP`，顶部栏移除“高清标题 · 汉化保持当前版本”并以左右等宽弹性列居中 LOGO，底部四项快捷键改为横排（间隔两个空格）；共用 `Configure.xaml`，正式玩家包内嵌至 C# 程序集，详见 [COMPILED_DESKTOP_RELEASE.md](COMPILED_DESKTOP_RELEASE.md)。
