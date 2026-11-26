# 图片、模块与视频文字本地化管线

> [!NOTE]
> 2026-10-20 全量 422 份 BGR 审计已将单图/组图计划更新为 161 单图 + 15 组 43 块（共 204 份，详见 [IMAGE_INTEGRITY_REPAIR.md](IMAGE_INTEGRITY_REPAIR.md)），12 份已验收 4K 标题背景单独锁定。下文保留媒体管线通用构建命令、多显示域规则及阶段复核记录。

## 1. 重建命令

依赖 `Pillow`、`fontTools`、`pefile`（视频另需 `FFmpeg`/`ffprobe` 与锁定摘要的便携 Bink1 压缩器）；所有输出须为全新独立目录，模块原生字槽须与完整字库映射配套：

```powershell
python tools/build_image_text.py --source SOURCE_GAME --plans locales/zh-CN/image-text-plans.json --font OUTLINE --font-sha256 FONT_SHA --output NEW_IMAGES
python tools/build_image_groups.py --source SOURCE_GAME --plans locales/zh-CN/image-group-plans.json --font OUTLINE --font-sha256 FONT_SHA --output NEW_IMAGE_GROUPS
python tools/patch_text_domains.py --source SOURCE_GAME/MCAlpha.dll --plans locales/zh-CN/text-domain-plans.json --font-package COMPLETE_FONT_PACKAGE --output NEW_MODULE
python tools/build_video_text.py --source SOURCE_GAME --plans locales/zh-CN/video-text-plans.json --font OUTLINE --font-sha256 FONT_SHA --encoder PORTABLE_BINK1_ENCODER --encoder-sha256 ENCODER_SHA --output NEW_VIDEOS
```

## 2. 首轮构建范围与复核修正

- **图片（单图 + 组图）**：首轮构建 170 份单图（248 处文字）与 9 组 26 tile（15 处文字，含第二套开篇誓言、载入与 Game Over 艺术图）；艺术图采用透明叠加中文标题，保留原背景与英文品牌像素。24 份低清英文与装饰书页/符号按决策保留（登记于 `locales/zh-CN/image-text-preserve.json`）。
- **模块与对话框**：13 处原生字库提示原槽回写（保留格式参数与顺序）；`RT_DIALOG 101 / 1042` 标题及 28 控件 UTF-16 回写（保留 32 控件元数据与 `.text` 可执行节逐字节不变）。系统消息 Unicode 适配见 [SYSTEM_MESSAGES.md](SYSTEM_MESSAGES.md)。
- **视频**：2 段 BMC（开场词典与 Game Over，共 5,267 帧）双行安全区排版并保留原压缩音频（PCM 逐样一致）；18 段原始 BIKi 往返逐字节一致；SOFTMAX 开头 Logo（`MOV/0023.BMC`）与开发人员名单 PAK 整段原样保留。
- **典型复核修正**：修正 `0180` 误标（实际为红点标记，状态按钮起于 `0181`）、消除灰白笔画彩色抗锯齿残影、解除 `0409` 遮罩重叠、补齐 `0171/0261/0278/0279/0262` 遗漏及修复首次视频双行字幕底边裁切。
- 后续残痕清理、主界面艺术字与完整增量整合分别见 [IMAGE_RESIDUE_FIX.md](IMAGE_RESIDUE_FIX.md)、[TITLE_ARTWORK.md](TITLE_ARTWORK.md) 与 [LOCALE_PACKAGE.md](LOCALE_PACKAGE.md)。
