# 全文候选整合与离线增量包

> [!NOTE]
> 本文记录早期全量离线增量包（634 → 813 资源）的构建、校验与回滚流程；后续各项修正详见 [START_PROFILE_FIX.md](START_PROFILE_FIX.md)、[IMAGE_RESIDUE_FIX.md](IMAGE_RESIDUE_FIX.md)、[TITLE_ARTWORK.md](TITLE_ARTWORK.md)、[UI_READABILITY_FIX.md](UI_READABILITY_FIX.md) 与 [RELEASE_V1.0.md](RELEASE_V1.0.md)。

## 1. 范围边界与明确不处理项

用户范围决策记录在 `locales/zh-CN/scope-decisions.json`：

- **保留原样**：SOFTMAX 开头 Logo（`MOV/0023.BMC`）、开发人员名单所在 `MOV/MOV.pak`（防有损重编码破坏名单）、旧存档角色名及 24 份指定低清英文/装饰图均不改动。
- **整合内容**：
  - 结构目录 4,137 字段（4,091 译文 + 46 保留项）、427 份结构资源与 2 份 1,898 字形原生字库。
  - 170 份单图 + 10 组 32 tile（共 202 份图像，含第一套誓言可读 tile `299/300/301/303/304/305`；`302/306` 为空白、`307` 为背景）。
  - 2 段 BMC 视频（5,267 帧，原压缩音频保留）。
  - 13 条原生模块提示、UTF-16 设置对话框与系统消息 Unicode 适配器（支持合法 CP949 与私有字对双解码，1,898 字形逐一验证）。

## 2. 构建、安装与回滚命令

```powershell
python tools/build_system_messages.py --source SOURCE/MCAlpha.dll --plans locales/zh-CN/system-message-plans.json --module-candidate MODULE_PACKAGE/MCAlpha.dll --domain-plans locales/zh-CN/text-domain-plans.json --font-package FONT_PACKAGE --output NEW_SYSTEM_PACKAGE
cmake -S src/runtime -B NEW_NATIVE -A Win32 -DSYSTEM_MESSAGE_RULES_HEADER=ABSOLUTE_HEADER -DLOCALE_ENGINE_SHA256=VERIFIED_CANDIDATE_SHA
cmake --build NEW_NATIVE --config Release --target workspace_profile workspace_launcher system_messages_fixture
python tools/locale_package.py build --source SOURCE --candidates STRUCTURED_IMAGES_AND_MODULE_PACKAGES --runtime NEW_NATIVE/Release --scope locales/zh-CN/scope-decisions.json --output NEW_PACKAGE
```

应用至全新副本与回滚（LPD1 为源引用 + literal 的 zlib 压缩增量，不覆盖原安装与存档；`.locale-runtime/Start.ps1` 仅手动启动）：

```powershell
python PACKAGE/apply_locale.py verify --package PACKAGE --source SOURCE
python PACKAGE/apply_locale.py apply --package PACKAGE --source SOURCE --output NEW_GAME_COPY
NEW_NATIVE/Release/workspace_launcher.exe --workspace NEW_GAME_COPY --verify-only
python PACKAGE/apply_locale.py rollback --package PACKAGE --source SOURCE --target NEW_GAME_COPY
```

## 3. 离线验证与后续演进

- 首版 634 资源包通过全量重建、安装读回、独立回滚及 303 项单测（未知模块退出 `125`，`--verify-only` 报告 `game_started=false registry_changed=false`）。
- 后续依次迭代至 635 资源（[TITLE_ARTWORK.md](TITLE_ARTWORK.md)）与 813 资源（2026-10-13 灰度字形覆盖、誓言居中、178 份 Field 保存地点与 21 条旧地点规则，见 [UI_READABILITY_FIX.md](UI_READABILITY_FIX.md)）。
