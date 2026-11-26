# 对话字体、居中排版、音量界面与存档地点修正

记录日期：2026-10-13。针对实机截图中暴露的对话字体可读性、誓言图片偏心、音量界面残影及存档地点名称乱码/未汉化四类问题完成修复；原安装、存档、开发名单与 SOFTMAX 品牌保持原字节。

## 原生灰度字体覆盖（已验证）

目标模块：原版 `MCAlpha.dll`（SHA-256 `79e4c3d6af4afb2b75367a2b26fd8450ad25fa9f738612ea96809e312d33cb6f`）及汉化模块（SHA-256 `5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`）。原版 14/22 像素 1-bit 栅格在放大后无法恢复笔画细节。

原生绘制链：

- `0x5201fb39`：逐像素写入 BGRA（REA `ev_1eb17b365091313f26aceb6d58e5dc14ca48bf1f0d208db79322a1b37686742e`）
- `0x5201f86f`：绘制四向黑边后于 `(0, 1)` 绘制前景（REA `ev_dd47583765cbc5ef56a41e97a434c62ce9128a348368579655870c39c900eab2`）
- `0x5201f5ad`：测宽（REA `ev_e94c1869f443c1edce72b549bb13042750de78f61f92beb30f115dc1658fd3d1`）
- 颜色格式：REA `ev_546209a71b93d630f280522772ea4fc5edda657b48d3434984b5b324064665a1`

自有 `workspace_profile` 对全部 1,898 个私有码启用 Noto Sans SC 500 灰度覆盖与直通 BGRA `source-over` 混合，保留原生 14/22 步进、映射、四向黑边与文字颜色；ASCII、韩文与未知字形走原函数，磁盘商业 DLL 保持不变。因前景绘制存在原生 `y=1` 偏移，全部 3,796 个灰度单元均逐一核验源末行留空，防止底笔画被裁切。

安装前校验完整模块 SHA、PE32/I386/`SizeOfImage` 与三处 32 字节上下文，仅将 6 字节位置无关序言移入 trampoline，全部就绪后再安装并支持失败恢复。自建夹具已验证灰度混合、步进、裁剪、回退、未知上下文拒绝与原序言恢复。

## 图片居中与音量界面清理（已验证）

- **誓言图片居中**：首套誓言 `299`/`300`/`301` 与 `303`/`304`/`305` 的存储画布宽 768 像素，实际可见宽 640 像素；中文排版中心由 `384` 修正为 `320`，原文清理仍覆盖完整 768 宽；第二套保持独立布局。
- **音量界面（`0191`）**：黑条位于 `y=64..83`、`89..108`、`114..133`，清理与新标签均限定在条内并从内部黑底取样，保护圆角、滑条与 `MAX`；底部旧 `ATTENTION` 及残影改用完整橙底模板整体清除。

## 存档地点名称链（已验证）

原生读写链路：

- Field 加载器 `0x52065f90` 从文件偏移 `252` 读取 18 字节至 `FieldInfo+0x110`；`0x52068bfd` 传入 `Level+0x10cc`（名称位于 `Level+0x11dc`）。
- 保存器 `0x5206fdac` 在版本 4 字段之后写入该 18 字节；存档列表 `0x520844b9`、`0x520b8572` 读取标签并按 `       %s (%d:%d)` 格式化（调用参数经实际指令核对）。
- REA 证据：`ev_6a146f8ea8b36e452fb3dcd4995b5aaf88257eaed2facdb80a34db54f58e8cd2`、`ev_9b7268ff898e57db79eaabc65e78e05dc2f27c186d1108def049db37554db3b9`、`ev_4da05a10afb9d501dd5b87bbd7170d2a69f8ed8b5088d4ccbfec3432d5f9b602`、`ev_d238c7d3e090d99fcfd28b34cb2c3eccce62d8df87e83c1e1c61e4fd97b7df53`、`ev_6e0610f57dbcf37f73ec3e43fb62438844de6945f620d69f2296d465fde23750`。

按完整 SHA 与 18 字节槽向 178 份 Field 回写 21 个地点名（最长 8 字 / 16 字节加 NUL，沿用既有字库映射；ID、脚本、未知尾部、空名与两个调试标签保留；施瓦茨总部在槽位限制内采用简写，不改动组织正式术语）。新存档直接由原保存器写入中文地点标签及校验；既有旧存档不改文件、不重算校验，由测宽与绘制钩子对完整旧地点标签加严格时间后缀进行实时转换，保留空格与时间，不误伤相似对白。

## 构建与验证命令

```powershell
python tools/build_field_labels.py --source SOURCE --plans locales/zh-CN/field-label-plans.json --font-package FULL_FONT_PACKAGE --output NEW_FIELDS
python tools/build_font_coverage.py --font FONT --font-sha256 LOCKED_FONT_SHA --font-package FULL_FONT_PACKAGE --labels locales/zh-CN/field-label-plans.json --module LOCALIZED_MODULE --module-sha256 LOCKED_MODULE_SHA --output NEW_COVERAGE
cmake -S src/runtime -B NEW_NATIVE -A Win32 -DLOCALE_ENGINE_SHA256=LOCKED_MODULE_SHA -DSYSTEM_MESSAGE_RULES_HEADER=ABSOLUTE_SYSTEM_HEADER -DNATIVE_FONT_DATA_HEADER=ABSOLUTE_COVERAGE_HEADER
cmake --build NEW_NATIVE --config Release --target workspace_profile workspace_launcher native_font_fixture
NEW_NATIVE/Release/native_font_fixture.exe
```

单图与组图沿用原构建器，完整资源包共计 813 项，既有 launcher、免 CD EXE 与图形配置保持不变；升级工具先核验新旧包与新增资源再写入，支持失败回滚与独立恢复并保留存档。
