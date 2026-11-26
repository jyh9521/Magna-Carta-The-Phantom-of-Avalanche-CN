# 无盘启动候选

## 1. 静态分析与 5 字节补丁

- 目标文件：原版 45,056 字节 `MagnaCarta.exe`（SHA-256 `be2ae107373835defc6ec33643eaf435dcc5c882ea0b6e3c47032cd013690651`）。
- 原生流程（VA `0x401000`）：遍历驱动器 `A`–`Z` 检查 `GetDriveTypeA == 5` 并查找根目录 `\MC_03`（非 `MC_PLAY` 卷标）；找到后 `FindClose`，加载 `MCAlpha.dll` 并以 `/job:51 /file:0` 调用 `_GameMain@16`（返回非零时重载）。`MCBeta.dll` 与 `protect.dll` 不在此启动链中；`MCAlpha` 初始化 `0x5200b8df` 则经 `GetModuleFileNameA` 与 `ASRGetPathOnly` 传入 `ASRInitFile`。
- **补丁内容（`patches/disc-gate.json`）**：仅改写文件偏移 `0x1025` 处 5 字节：`BB 41 00 00 00` → `E9 A7 00 00 00`（从 VA `0x401025` 跳转至 `0x4010D1` 原 `LoadLibrary` 入口），跳过光驱枚举与 `FindClose`，目标 SHA-256 为 `6046b29600b5e009903b3495bd11df0b4d89fc3545adde028193ea9fbff8d4de`（导入表、大小、资源与其余代码不变）。
- Ghidra 12.1.4 静态证据：`ev_8ccb07bc493bce8e07988ac176b63428cfb711228379e7248777b5c2adb91a08`、`ev_f8aacd90360e11f2ee6db6d79c19c157634e13ba1087d2b1bdd57ba6c00c0595`、`ev_ac721a95425918f6af2371471682897648bd5483ae4b702e7ce980028929b854`。

## 2. 离线指令模拟验证

`tools/check_disc_gate.py`（`pefile 2024.8.26` + `Unicorn 2.1.4`）模拟原启动函数机器指令，以记录桩替代 Windows API 与 `GameMain`：

- 无盘原版：26 次光驱检查、1 次提示，取消返回 `1` 且不调用 `GameMain`。
- 有盘原版：检出 `MC_03` 并关闭句柄，调用 `GameMain` 两次。
- 无盘补丁版：0 次光驱/文件检查、0 次提示，保留原参数与模块重载流程调用 `GameMain` 两次；DLL 缺失仍走原报错退出路径；反向回滚与无盘原版完全一致。

## 3. 构建、安装与回滚

```powershell
python tools/patch_binary_plan.py apply --plan patches/disc-gate.json --source ORIGINAL/MagnaCarta.exe --output NEW/MagnaCarta.exe
python tools/check_disc_gate.py --source ORIGINAL/MagnaCarta.exe --plan patches/disc-gate.json --output MODEL.json
cmake -S src/runtime -B NATIVE -A Win32 -DWORKSPACE_EXE_SHA256=6046b29600b5e009903b3495bd11df0b4d89fc3545adde028193ea9fbff8d4de -DLOCALE_ENGINE_SHA256=5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427
cmake --build NATIVE --config Release --target workspace_launcher
python tools/build_disc_gate_bundle.py --launcher NATIVE/Release/workspace_launcher.exe --output NEW_BUNDLE
```

解压增量包后在独立副本应用与回滚（不覆盖原安装，不修改汉化资源、Logo、名单或存档）：

```powershell
python install_disc_gate.py apply --package PACKAGE --source ORIGINAL_OR_LOCALE_COPY --output NEW_GAME_COPY
NEW_GAME_COPY/.locale-runtime/workspace_launcher.exe --workspace NEW_GAME_COPY --verify-only
python install_disc_gate.py rollback --target NEW_GAME_COPY
```

> [!NOTE]
> 启动入口继承 OpenGL 导致 `PixelFormat` 失败的排查与修复见 [START_PROFILE_FIX.md](START_PROFILE_FIX.md)。当前入口在独立会话中固定使用 Direct3D、`FocusGuard` 并预检已验收的兼容层摘要。
