# 发布功能调整：输入归档、通用模型插帧与 F5 遇敌开关（2026-10-23）

## 1. 发布范围取舍与研究归档

- 手柄支持与自由视角从正式设置及玩家配方中移除（历史源码、夹具与文档在基点 `efa303e` 完整保留）。
- 编译定义 `RELEASE_ARCHIVED_INPUT`：旧 `schema 1/2` 配置仍可读，但运行时强制 `native_gamepad=false`、`free_view=false`（普通相机插帧、F10/F11 连招辅助及键鼠输入均保留）。

## 2. 四条模型绘制路径统一插帧

此前 `motion60.cpp` 仅挂接 `MCAlpha` 两个派生 renderer（蒙皮 `3b0c0`、刚性 `3d12f`），遗漏了 `Asura` 基础类实现 `ASRObsPhysique::Render`（RVA `4b6c2`，直接调用 `MakeAbsoluteMatrix` 返回 `4be55`）与 `ASRObsStatic::Render`（RVA `4d6c3`，返回 `4dbdc`；REA `ev_1ba3ad2a585163bd6f3fff76cb082005456276d822238b9ae4cb07fad5fd7dc8`）。

- 锁定 `Asura.dll`（SHA-256 `f81e7c458d43b77210311499b39b9be2c4895e3a3b356d2e848b6e84210d2557`，`SizeOfImage 74d000`）与 `MCAlpha.dll`（`7e8649425217d3b99d52d11c679761a88c57b125c241b331aea5c25e00e3b15e`），将两条基础类入口及调用点接入同一 33 ms 余数相位与绘制后恢复链，并按 `GetASRBoneAnim` 资源句柄表解析基础 action 序列。
- 离线回放与全量 1,818 份 `AINIM` 审计（2,600,174 动态矩阵、2,528,835 相邻对，12 次手性变化安全旁路）通过。

## 3. F5 随机遇敌开关与 HUD 提示修订

- **遇敌判定钩子**：包围原生随机遇敌判定 `MCAlpha` RVA `6e07d`（调用者 `6b483`，REA `ev_9b46733e233347eed3390143bb70c8500756c0835025e89297262f218705302d`、`ev_7d846efc782b7b4257d192c9dba42fc1f6d58d4b330151c5ad42e590e862b0d5`）。启动默认开启，按 `F5` 切换开关（不写存档，关闭时不推进随机计数，不影响剧情/强制战斗）。
- **紧凑短提示修订**：针对旧版顶部常驻条幅与左上角闪字反馈，改为仅在 `F5` 切换后于右下角显示 1.8 秒（离屏 32 位 DIB + `UpdateLayeredWindow`，文案来自 `locales/zh-CN/encounter-ui.json`）。
- **DDrawCompat 可见后补交**：依据 [DDrawCompat v0.7.1 Gdi/Window.cpp](https://github.com/narzoul/DDrawCompat/blob/v0.7.1/DDrawCompat/Gdi/Window.cpp) 与 [WinProc.cpp](https://github.com/narzoul/DDrawCompat/blob/v0.7.1/DDrawCompat/Gdi/WinProc.cpp)，隐藏期提交的位图会被兼容层忽略；修订为窗口显示后再补交一次位图，并记录 `ENCOUNTER_HUD_WINDOW_READY` / `REQUEST` / `PRESENT` 日志（后续进一步迁入后缓冲统一绘制，见 [STORY_OVERLAY.md](STORY_OVERLAY.md)）。

## 4. 构建、回归与更新工具

```powershell
cmake --build build/native --config Release --target workspace_profile encounter_control_fixture encounter_hud_fixture native_actor_motion_fixture motion60_fixture rigid_motion_fixture
build/native/Release/encounter_control_fixture.exe
build/native/Release/encounter_hud_fixture.exe
build/native/Release/native_actor_motion_fixture.exe
build/native/Release/motion60_fixture.exe
build/native/Release/rigid_motion_fixture.exe
build/native/Release/bone_pose_audit.exe runtime/data/AINIM
$env:PYTHONPATH=(Resolve-Path runtime/dependencies).Path
python -m unittest discover -s tests
python tests/check_runtime_docs.py --expect modified
```

全套 882 项测试（1 项跳过）通过；本地部署、去重更新与撤回工具包括 `tools/update_release_controls.py`、`tools/build_release_controls_update.py`、`tools/build_encounter_hud_update.py`、`tools/refresh_player_package.py` 与 `Release-Controls-20261023/Update.ps1 -Action Rollback -Runtime .`（证据保存在 `build/release-controls-evidence/`、`build/encounter-hud-repair/` 与 `build/encounter-hud-visibility/`）。
