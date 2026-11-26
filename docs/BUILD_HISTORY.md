# 历史构建与实验记录

> [!NOTE]
> 本页归档各开发阶段的构建命令、实验记录与早期发布流程，命令默认以仓库根目录为工作目录。文中的日期、路径、候选状态与早期发布措辞仅反映对应历史阶段，不作为当前默认下载或重建步骤；当前构建入口、外部输入与验证流程请以 [BUILDING.md](../BUILDING.md) 为准。

## 1. 近期功能与专项回归（2026-10-19 ～ 2026-10-26）

### 地图呈现与 F9 区域地图（2026-10-25）

- **呈现层修复**：使用 `map_presentation_fixture` 与 `frame_overlay_fixture` 验证原生帧合成、缓存与指南针锚点，详见 [地图呈现修复](MINIMAP_PRESENTATION_REPAIR.md)（仅部署共享测试 runtime，不重建发行包）。
- **F9 地图测试版**：174/176 区域线稿地图、F9 小图/全屏半透明/关闭三态循环、增量部署与回滚见 [地图测试版构建](MINIMAP_F9_TEST.md)。

### 伤害显示链与空间标记（2026-10-24 ～ 2026-10-25）

- **八角色伤害显示链（2026-10-25）**：技能脚本、战斗模型命中帧、原生相机、多目标及画外数字的 40 条回放与构建命令见 [完整伤害显示链](COMBAT_DAMAGE_CHAINS.md)；新增数字子节点隐藏/恢复修正，模块标记为 `revision=numeric_visibility_v3`。
- **全队伤害入口与空间标记（2026-10-24）**：八名队伍记录、两个数值伤害生产入口、隐藏模型及父层空间标记复现见 [伤害投影修正](DAMAGE_PROJECTION_REPAIR.md)，模块就绪标记为 `revision=spatial_flags_v2`。
- **技能隐藏模型弹字回归**：构建 `damage_projection_fixture`、`damage_projection_bridge` 与 `workspace_profile` 后执行 `python -m unittest discover -s tests -p "test_damage*.py" -v`（原生资源链 11 组，含隐藏模型、父级变换、旧缓存与回血）。
- **伤害数字离线绘制夹具（2026-10-23）**：`damage_projection_bridge` 与 `damage_projection_gpu_fixture` 输出隔离在 `build/native/Release/damage-render-fixture/`，不进入共享模块或玩家包；同目录 `AsrD3DDrv.dll` 为 `/NOENTRY /NODEFAULTLIB` 自有数据夹具，严禁复制到游戏目录：

```powershell
cmake --build build/native --config Release --target damage_projection_bridge damage_projection_gpu_fixture
$env:PYTHONPATH="$PWD/runtime/dependencies"
python -m unittest discover -s tests -p 'test_damage*.py' -v
```

### 碰撞保护、音效诊断与阻断排查（2026-10-24）

- **通用移动碰撞修复候选**：完整玩家物理提交保护、Win32 夹具、编译后内核→真实 BSP 回放、共享 14 项安装/撤回与人工入口见 [通用碰撞候选](COLLISION_GUARD.md)（`MC_COLLISION_GUARD` 默认关闭）。
- **贴墙与连招声音可选诊断**：`workspace_profile`、`contact_audio_trace_fixture` 与纯净版 v2 专用诊断增量包构建与回滚见 [碰撞与声音调查](MOVEMENT_COMBAT_AUDIO_INVESTIGATION.md)。
- **采样声音后端候选**：真实 Miles 原生夹具、构建、诊断版专用更新及撤回见 [声音后端候选](AUDIO_PROVIDER_POLICY.md)（默认关闭）。
- **黑屏与卡墙专项**：真实 GID 原生离线链与共享 `data/` 布局专用更新见 [阻断问题调查](BLOCKER_TRACE.md)（共享更新与平铺更新分开使用，载荷不含复现存档）。

### 连招辅助、手柄链与战斗反馈（2026-10-23）

- **F11 暴走辅助**：生产输入桥、原生暴走计时/评分与 8 份原技能后续动作离线闭环见 [F11 暴走辅助](RAGE_COMBO_ASSIST.md)。
- **一次性连招辅助闭环回归**：新增 `combo_assist_chain_fixture` 与 `combo_assist_context_fixture`，构建后执行 `python -m unittest discover -s tests -p "test_combo*.py" -v`，详见 [辅助判定链修正](COMBO_ASSIST_CHAIN_REPAIR.md)。
- **真实对白与 Miles 播放夹具**：`dialogue_audio_fixture`、`dialogue_voice_chain_fixture` 及原声采样/剧情 barrier 回放见 [真实对白链路](DIALOGUE_REAL_CHAIN.md)。
- **战斗手柄输入链夹具**：`battle_gamepad_chain_fixture` 与 `battle_gamepad_focus_fixture` 构建与验证见 [战斗手柄输入链修正](BATTLE_GAMEPAD_CHAIN_REPAIR.md)。
- **战斗反馈运行模块**：新增 `battle_input_fixture`、`battle_rhythm_fixture`、`damage_projection_fixture` 与 `workspace_profile`，12 份角色模块更新与撤回见 [玩家反馈调查](PLAYER_FEEDBACK_20261023.md)。
- **发布功能调整**：手柄与自由视角归档、四条模型路径插帧及 F5 随机遇敌开关见 [发布功能调整](RELEASE_CONTROLS_2026-10-23.md)。

### 剧情字幕、图片、高清文字与早期热修（2026-10-19 ～ 2026-10-25）

- **剧情字幕数据重建**：CMake 自动调用 `tools/build_story_captions.py` 从 `locales/zh-CN/story-captions.json`（可用 `STORY_CAPTION_CATALOG` / `STORY_CAPTION_SOURCE_ROOT` 覆盖）生成字幕头文件，详见 [剧情画面层](STORY_OVERLAY.md)。
- **图片结构与全量审计（2026-10-20）**：422 份 BGR 源绑定审计、204 份图片计划重建与回滚见 [图片结构修复](IMAGE_INTEGRITY_REPAIR.md)（`check_image_repair.py` 三态验证不启动游戏）。
- **高分辨率文字 C 方案（2026-10-20）**：4 倍覆盖、原生独立纹理桥与 D3D7 三态夹具见 [高清字模接入](SCALED_FONT_COVERAGE.md)。
- **换区前 Loading 呈现候选（2026-10-19）**：自绘占位候选已撤回（目标 `workspace_profile scene_loading_fixture`，历史记录见 [场景 Loading 呈现](SCENE_LOADING_PRESENTATION.md)），改为提前呈现游戏原生 Loading（见 [原生 Loading 提前呈现](NATIVE_LOADING_PRESENTATION.md)）。
- **场景切换调查探针（2026-10-19）**：`scene_texture_probe` 直接调用源锁驱动的 Bind/Delete 与系统 D3D7，三态结果与关键反证见 [场景调查](SCENE_TRANSITION_INVESTIGATION.md)。
- **启动 GUI 越界修正（2026-10-19）**：目标 `workspace_profile gui_parent_guard_fixture`，共享目录支持 `--gui-parent-guard`，详见 [GUI 父节点守卫](GUI_PARENT_GUARD.md)。
- **总部楼梯返回高度候选（2026-10-19）**：目标 `workspace_profile field_return_height_fixture`（`--baseline` 预期退出 `1`），经 `tools/integrate_field_return.py` 接入，详见 [楼梯退回高度](STAIRWELL_RETURN_HEIGHT.md)。
- **提示文本与对话显示修正（2026-10-19）**：旧标点配置 `locales/zh-CN/prompt-punctuation-policy.json`、`tools/normalize_prompt_punctuation.py`、`tools/deploy_text_runtime.py` 与玩家小更新包分别见 [文本与对话修正](TEXT_DIALOGUE_REPAIR.md) 与 [增量更新包](TEXT_RUNTIME_UPDATE_PACKAGE.md)。
- **刚性附件与开场居中（2026-10-19）**：见 [混合动画相位](RIGID_MOTION_PHASE.md)、[开场居中](OPENING_CENTER_REPAIR.md) 及 [2026-10-19 热修候选](RUNTIME_HOTFIX_20261019.md)（目标 `rigid_motion_fixture`、`motion60_fixture`、`title_layout_fixture`）。

## 2. 共享布局、测试包与本地化管线（2026-10-14 ～ 2026-10-19）

### 统一玩家测试补丁包（2026-10-17）与纯净版平铺覆盖（2026-10-24）

- **MCD1 增量测试包**：`python tools/build_player_test_bundle.py --source ORIGINAL_GAME --runtime runtime --output dist/NEW_TEST_PACKAGE`，玩家端通过 `Install.cmd -Source ORIGINAL_GAME -Target NEW_TEST_GAME` 安装，详见 [统一测试包](PLAYER_TEST_PACKAGE.md)。增强配置界面构建见 [配置工具构建](CONFIGURATION_MATERIAL.md)。
- **纯净版直接覆盖格式**：2026-10-24 完整测试集合支持 `build_clean_overlay.py --test-candidates`（包内 `Play.cmd`/`Configure.cmd` 默认启用卡墙/声音候选，`Play-stable.cmd` 为稳定对照），平铺覆盖与回滚详见 [纯净版覆盖测试包](CLEAN_GAME_OVERLAY.md)。
- **清理生成产物**：`Clean-generated.cmd` 清理旧包、`build/`、`out/` 与缓存，同时保留原盘、共享运行目录、存档与必要重建依赖（详见 [共享运行布局](SHARED_RUNTIME_LAYOUT.md)）。

### 共享数据布局与现代化候选（2026-10-14）

自 2026-10-14 起全面切换至 [共享数据布局](SHARED_RUNTIME_LAYOUT.md)（单一 `runtime/data`，详见 [共享入口修正](SHARED_ENTRY_REPAIR.md)）。历史独立副本实验入口分别见 [ENHANCEMENT_CONFIGURATION.md](ENHANCEMENT_CONFIGURATION.md)、[CURRENT_TEXTURE_LIFETIME.md](CURRENT_TEXTURE_LIFETIME.md)、[FREE_VIEW_CANDIDATE.md](FREE_VIEW_CANDIDATE.md) 与 [MAP_OVERLAY_CANDIDATE.md](MAP_OVERLAY_CANDIDATE.md)。

地图离线构建依赖 `tools/requirements-localization.txt` 中的 Pillow（玩家端仅使用系统 GDI+/GDI32）：

```powershell
python -m pip install -r tools/requirements-localization.txt
python tools/build_map_atlas.py --source USER_GAME/MAP --output build/map-atlas --size 2048
python tools/prepare_map_trial.py --workspace build/configurable-modern-game --native build/advanced-display-native/Release --atlas build/map-atlas --locale locales/zh-CN --output build/map-overlay-runtime
```

### 高级显示第二轮与只读动画姿态审计

- 高级显示第二轮构建目标：`workspace_profile`、`workspace_launcher`、`wide_ui_fixture`、`menu_visibility_fixture`、`motion60_fixture`、`advanced_display_fixture`。对已有独立验收副本更新运行工具：

```powershell
python tools/refresh_advanced_trial.py --workspace build/advanced-display-game --native build/advanced-display-native/Release
```

- 只读动画姿态审计：构建 `bone_pose_audit` 后运行 `build/native/Release/bone_pose_audit.exe runtime/data/AINIM`（配合 `tests/test_bone_pose_native.py`）。

### 离线原生回放与开篇居中数据生成

开发者可选依赖：`python -m pip install -r tools/requirements-native-replay.txt`。

- 标题原生准入回放：`python -O tools/replay_native_title.py --sample runtime/data/MCAlpha.dll --report build/native-title-report.json`（[GAMEPAD_NATIVE_ADMISSION.md](GAMEPAD_NATIVE_ADMISSION.md)）。
- 光标准备/可见性回放：`python -O tools/replay_native_cursor.py --sample runtime/data/MCAlpha.dll --report build/native-cursor-report.json`（[GAMEPAD_NATIVE_CURSOR_PATH.md](GAMEPAD_NATIVE_CURSOR_PATH.md)）。
- 键盘准入与阶段回放：`python -O tools/replay_native_keyboard.py --sample runtime/data/MCAlpha.dll --report build/native-keyboard-report.json`（[GAMEPAD_KEYBOARD_ADMISSION.md](GAMEPAD_KEYBOARD_ADMISSION.md)）。
- 增量地图与旧版 WRD 审计：`python tools/build_map_atlas.py --source runtime/data/MAP --output build/map-legacy-candidate --size 2048 --ids 22 31 32 39 128`（可加 `--clip-z-max 30` 做高度剖切，见 [MAP_HEIGHT_CUTAWAY.md](MAP_HEIGHT_CUTAWAY.md) 与 [MAP_CUTAWAY_NATIVE_REPLAY.md](MAP_CUTAWAY_NATIVE_REPLAY.md)）及 `python tools/audit_map_geometry.py --source runtime/data/MAP --report build/map-coverage.json`（[MAP_LEGACY_GEOMETRY.md](MAP_LEGACY_GEOMETRY.md)）。
- Field 静态前缀审计：`python tools/resource_field.py --source runtime/data/Field --maps runtime/data/MAP --engine runtime/data/MCAlpha.dll --report build/field-prefix-report.json`（[FIELD_STATIC_PREFIX.md](FIELD_STATIC_PREFIX.md)）。
- 开篇居中头文件生成（[OPENING_CENTER_REPAIR.md](OPENING_CENTER_REPAIR.md)）：

```powershell
python tools/build_opening_layout.py --source runtime/data --metadata locales/zh-CN/opening-layout.json --output runtime/build-inputs/opening_layout_data.h
$openingHeader=(Resolve-Path runtime/build-inputs/opening_layout_data.h).Path.Replace('\','/')
cmake -S src/runtime -B build/native -A Win32 "-DOPENING_LAYOUT_DATA_HEADER=$openingHeader"
cmake --build build/native --config Release --target workspace_profile title_layout_fixture
build/native/Release/title_layout_fixture.exe --opening-center-check
```

## 3. 早期样本调查与全文汉化管线

### 样本只读调查（Python 3.12+，验证版本 3.12.14）

```powershell
python -m pip install -r tools/requirements-research.txt
python tools/prepare_workspace.py --source ORIGINAL_DIR --target build/runtime/game --manifest build/runtime/installation-manifest.json
python tools/inspect_game.py --workspace build/runtime/game --images game --report build/runtime/static-survey.json
python tools/compare_inputs.py --workspace build/runtime/game --iso "game/Magna Carta CD 4.iso" --patch game/MCV104a.exe --report build/runtime/input-comparison.json
python tools/resource_fpb.py --source build/runtime/game/Fpb --report build/runtime/fpb-roundtrip.json --catalog build/runtime/fpb-catalog.json
python -m unittest discover -s tests -p "test_*.py"
```

- 原生启动隔离、离屏深度探针 `graphics_probe.exe` 与异常采集测试（`python tests/check_exception_capture.py --bin build/runtime-native/Release --output build/capture-test`）分别见 [RUNTIME_ISOLATION.md](RUNTIME_ISOLATION.md)、[GRAPHICS_CANDIDATE.md](GRAPHICS_CANDIDATE.md) 与 [CRASH_ANALYSIS.md](CRASH_ANALYSIS.md)；共享目录重建可追加 `--capture-helper build/native/Release/capture_helper.exe` 生成 `Play-diagnostic.cmd`。
- 字形与文本早期探针及术语对照见 [GLYPH_DISPLAY_PROBE.md](GLYPH_DISPLAY_PROBE.md)、[TEXT_DISPLAY_PROBE.md](TEXT_DISPLAY_PROBE.md)、[SERIES_TERMS_AUDIT.md](SERIES_TERMS_AUDIT.md)、[NATIVE_GLYPH_MAPPING.md](NATIVE_GLYPH_MAPPING.md) 与 [TEXT_LAYOUT_COMPATIBILITY.md](TEXT_LAYOUT_COMPATIBILITY.md)。

### 结构译文与媒体候选重建

```powershell
python tools/translation_data.py --catalog CATALOG --translations TARGET_FILES --terms locales/zh-CN/terms.json --links locales/zh-CN/linked-text.json --require-complete --report NEW_REPORT
python tools/collect_translation_corpus.py --catalog CATALOG --translations TARGET_FILES --terms locales/zh-CN/terms.json --links locales/zh-CN/linked-text.json --output NEW_CORPUS_PACKAGE
python tools/build_font_overlay.py --source SOURCE_GAME/Font --font OUTLINE_FONT --font-sha256 LOCKED_FONT_SHA --translations NEW_CORPUS_PACKAGE/corpus.json --output NEW_FONT_PACKAGE
python tools/build_text_resources.py --source SOURCE_GAME --catalog CATALOG --coverage COVERAGE --translations TARGET_FILES --font-package NEW_FONT_PACKAGE --terms locales/zh-CN/terms.json --links locales/zh-CN/linked-text.json --output NEW_RESOURCE_PACKAGE
```

固定表回写需追加 `--fixed-decisions locales/zh-CN/fixed-field-decisions.json`，局部研究可加 `--allow-partial`（不可作为全文发布）。其余资源管线详见 [FULL_TRANSLATION_PIPELINE.md](FULL_TRANSLATION_PIPELINE.md)、[MEDIA_LOCALIZATION.md](MEDIA_LOCALIZATION.md)、[SYSTEM_MESSAGES.md](SYSTEM_MESSAGES.md)、[LOCALE_PACKAGE.md](LOCALE_PACKAGE.md)、[DISC_GATE.md](DISC_GATE.md)、[UI_READABILITY_FIX.md](UI_READABILITY_FIX.md)、[UI_ALIGNMENT_FIX.md](UI_ALIGNMENT_FIX.md) 与 [TITLE_BACKGROUND_4K.md](TITLE_BACKGROUND_4K.md)。

## 4. v1.0 桌面封装演进与完整统一覆盖（2026-10-25 ～ 2026-10-26）

### 早期轻量 EXE + 外置脚本封装

```powershell
python tools/build_desktop_entries.py --output build/desktop-entries
python tools/build_release_v1.py --source dist/ACCEPTED_OVERLAY.zip --source-sha256 ACCEPTED_SHA256 --entries build/desktop-entries --output dist/MagnaCarta-zh-CN-v1.0.zip
```

- 保留式本地清理：`python tools/cleanup_release.py`（预览清单）与 `python tools/cleanup_release.py --apply`（根目录 `Clean-generated.cmd` 调用此脚本）。
- 用户数据迁移构建（要求 `workspace_launcher.exe` 含 `USER_DATA_CACHE_V1` 标记）：

```powershell
cmake --build build/native --config Release --target workspace_launcher
python tools/build_desktop_entries.py --output build/desktop-entries
python tools/build_release_v1.py --source dist/ACCEPTED_OVERLAY.zip --source-sha256 ACCEPTED_SHA256 --entries build/desktop-entries --launcher build/native/Release/workspace_launcher.exe --output dist/MagnaCarta-zh-CN-v1.0.zip
```

现有运行目录可通过 `tools/deploy_user_storage.py apply/rollback` 更新与回滚。

### 编译式桌面封装与完整统一覆盖（2026-10-26）

```powershell
$env:PYTHONPATH=(Resolve-Path runtime/dependencies).Path
python tools/build_compiled_release.py --source dist/MagnaCarta-zh-CN-v1.0.zip --source-sha256 44875140bcb101c017aa3759a3570f80949d8d1f7b99ad41989977f70eb38911 --icon ICON_PATH --runtime runtime --compatibility-plan assets/release/baseline-compatibility.json --work build/compiled-release-v1-unified --output dist/MagnaCarta-zh-CN-v1.0-unified-20261026.zip
python tools/verify_compiled_release.py --archive dist/MagnaCarta-zh-CN-v1.0-unified-20261026.zip --icon ICON_PATH
python -m unittest discover -s tests -p test_compiled_complete.py
```

- 所有固定输入与源清单原生二进制均打入统一 ZIP，取消旧版“包外但原版清单存在”的回退；详情见 [完整统一覆盖](COMPILED_DESKTOP_RELEASE.md#完整统一覆盖与旧安装兼容2026-10-26)。
- Desktop revision 4（根目录设置 + 按需 UAC）使用 `build/compiled-release-v1-uac` 生成 `dist/MagnaCarta-zh-CN-v1.0-unified-uac-20261026.zip`，权限回归命令为 `python -m unittest discover -s tests -p test_compiled_permissions.py`。

## 5. 初版脚本封装归档记录（已由编译式 v1.0 取代）

> [!WARNING]
> 以下为本地初版脚本封装（`MagnaCarta-zh-CN-v1.0.zip`）的历史记录，旧文件名、外置脚本命令与当时远端状态均不代表当前正式版；当前玩家说明请见 [v1.0 正式版说明](RELEASE_V1.0.md) 与 [编译式桌面入口](COMPILED_DESKTOP_RELEASE.md)。

- **背景与输入**：2026-10-25 收到完整流程通关反馈；本轮通关输入包为 `MagnaCarta-clean-game-caption-complete-test-20261025.zip`（SHA-256 `3d4a6961b4225619b459dfcd568048860c5dd88cca632ad63b60ce87642691a0`），814 份已修改游戏资源与修复模块保持原字节。
- **使用方式**：解压至 `MagnaCarta.exe` 所在目录，保留外置 `config/`、`modules/`、`fonts/`、`maps/`、`Start.ps1` 及清单文件；两份桌面 EXE 各 8 KiB，依赖 .NET Framework 4.x、PowerShell 5.1 与 WPF；默认 1080P、无边框、60 帧、键鼠，配置窗口 790×670 DIP（150% 缩放离屏画布 1185×1005 像素）。
- **旧校验与恢复命令**：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File Verify-Overlay.ps1 -Action CheckInstalled
powershell -NoProfile -ExecutionPolicy Bypass -File Verify-Overlay.ps1 -Action Rollback -Source "ORIGINAL_GAME"
```

- **同期两项底层修订（2026-10-25）**：
  - **受保护安装目录启动修正**：当显示 INI 可写但父目录禁止创建临时文件时，改用受锁原位写入、摘要回读与失败补偿（不修改目录权限）。
  - **用户配置与日志迁移**：将可变配置与日志迁至 `%LOCALAPPDATA%\MagnaCarta\Installations\<安装标识>`（含 `enhancements.json`、`installation.json` 与 `cache/`），首次运行仅在用户配置缺失时从旧 `config/enhancements.json` 导入，不移动游戏存档。
