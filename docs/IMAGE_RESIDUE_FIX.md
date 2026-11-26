# 贴图文字残痕清理

## 1. 问题与修复

实机状态页与存档页截图显示，身体部位标签与存档提示上沿残留旧字描边碎片——原因是此前将旧字清理区与新字排版框混用，未完整覆盖旧字描边，且部分背景锚点取到了旧字或边框像素。

- 全面复核 170 份单图（248 条译文）与 10 组 32 tile（合计 202 份资源）：将原文擦除轮廓与目标排版框分离，先统一执行清理轮廓再绘制中文，避免邻接清理误擦已绘制文字，严格保护包装、头尾、尺寸及范围外 RGBA。
- 开篇两套誓言同步清理外侧模糊旧字重复带；原画、UI 栏线、字库、结构文本、SOFTMAX Logo、人员名单、旧存档及 24 份保留图均保持原样。

## 2. 复现与验证

`tools/check_image_residue.py` 依据 `locales/zh-CN/image-cleanup-checks.json` 检查身体与存/读档四页的旧描边条带：残留像素由 **985 降至 0**；317 项自动测试通过，202 份资源中 81 份字节更新（其余 121 份不变），独立回滚可精确恢复原 985 像素基线。

```powershell
python tools/build_image_text.py --source SOURCE --plans locales/zh-CN/image-text-plans.json --font OUTLINE --font-sha256 FONT_SHA --output NEW_IMAGES
python tools/build_image_groups.py --source SOURCE --plans locales/zh-CN/image-group-plans.json --font OUTLINE --font-sha256 FONT_SHA --output NEW_GROUPS
python tools/check_image_residue.py --workspace NEW_IMAGES --plans locales/zh-CN/image-cleanup-checks.json
python tools/update_image_candidate.py apply --workspace LOCALE_COPY --old-packages OLD_IMAGES OLD_GROUPS --new-packages NEW_IMAGES NEW_GROUPS --backup NEW_BACKUP
python tools/update_image_candidate.py rollback --workspace INDEPENDENT_ROLLBACK_COPY --backup NEW_BACKUP
```
