# 图片边框、拼接标题与背景修复（2026-10-20）

## 1. 全量 BGR 审计范围

以 CD1 `/SETUP/BGR` 叠加 1.04 补丁得到全部 **422 份 BGR**，与共享运行目录逐项核对来源摘要、包装、头尾、尺寸与全像素 RGBA：

- **204 份**属于当前文字计划（161 单图 + 15 组 43 块纹理）；其中 101 份在本轮修正并做同坐标前后对照。
- **12 份**已验收 4K 标题背景按目标摘要保护（其中 6 份与文字组图 ID 重合，防止被低清输出覆盖）。
- **212 份**保持与原版逐字节一致（含明确保留的 24 份低清/装饰图）。

## 2. 分类缺陷与修复清单

| 资源 ID | 问题与修复措施 |
| --- | --- |
| `0155–0164` | `QUESTION`、`ANSWER`、`CAUTION`、`BATTLE ALERT`、`INFORMATION` 实为 5 组 512×256 跨块标题，此前被误拆为 10 个独立标签并把透明圆角/黑边填成橙色凸角；现按 512 像素拼合排版一次后裁回，恢复透明圆角与黑边 |
| `0084–0095` | 战斗按钮上沿铺平、下半挖空及旧字下伸残留；用干净行重建背景、同源上角镜像补下角，保留绿灯与左轮廓 |
| `0181–0190`、`0265–0276`、`0294–0297`、`0393–0394` | 清理轮廓与排版框分离，保留干净上沿与绿线，全色背景重建消除彩色抗锯齿残痕，文字保留右边距 |
| `0219–0228`、`0410–0411` | 横向透明渐变由行采样改为列向模板，并以源绑定干净绿线恢复被字母下伸遮挡处 |
| `0284–0290`、`0423–0424` | 恢复翻页底板黑底与源 alpha 圆角，按原 91×21 可视跨度排版 |
| `0333–0348` | HP 名牌改取干净行并收窄清理区，保护指示孔与外轮廓 |
| `0215–0218`、`0431–0436` | 修正宽度与干净模板、保留原渐变下部；`0436` 上半光晕从本图 70–121 行无字区镜像重建，主提示与说明分开排版 |
| `0427–0430` | 保护原生数字与三个蓄力格，译文精简为“破击蓄力/层就绪”，彻底清除旧 `OVERCRASH` 上沿 |

## 3. 构建器修复与重建命令

修复了 `build_image_text.render` 中显式 `erase_rects_xyxy` 绕过 `erase_mode` 的缺陷：两条清理路径共用策略，支持 `preserve_background_alpha`、源绑定 `background_repairs` 与 `protected_rects_xyxy`（新字覆盖保护区直接拒绝）。

```powershell
$e='build/NEW_IMAGE_EVIDENCE'
python tools/audit_image_resources.py --iso 'game/Magna Carta CD 1.iso' --patch game/MCV104a.exe --workspace runtime/data --plans locales/zh-CN/image-text-plans.json --groups locales/zh-CN/image-group-plans.json --checks locales/zh-CN/image-integrity-checks.json --report "$e/source-audit.json" --extract-to "$e/source"
python tools/build_image_text.py --source "$e/source" --plans locales/zh-CN/image-text-plans.json --font OUTLINE --font-sha256 a3041811a78c361b1de50f953c805e0244951c21c5bd412f7232ef0d899af0da --output "$e/images"
python tools/build_image_groups.py --source "$e/source" --plans locales/zh-CN/image-group-plans.json --font OUTLINE --font-sha256 a3041811a78c361b1de50f953c805e0244951c21c5bd412f7232ef0d899af0da --output "$e/groups"
python tools/audit_image_resources.py --iso 'game/Magna Carta CD 1.iso' --patch game/MCV104a.exe --workspace runtime/data --plans locales/zh-CN/image-text-plans.json --groups locales/zh-CN/image-group-plans.json --checks locales/zh-CN/image-integrity-checks.json --candidates "$e/images" "$e/groups" --retain-approved --report "$e/candidate-audit.json"
```

## 4. 整合、三态验证与回滚

- 共享目录仅替换 **101 份 BGR 与 `runtime.json` 对应摘要**（原 `0159.BGR` 含 CD 只读属性，更新器已增加属性保留替换与只读回归）。
- 三态校验（旧基线 176 项静态违规 → 修正后 `0` → 隔离回滚重现 176，均退出 `0`）与回滚命令：

```powershell
python tools/check_image_repair.py baseline
python tools/check_image_repair.py modified
python tools/check_image_repair.py rollback
# 撤销本轮图片整合（记录位于 build/image-integrity-evidence/integration-verified/）：
python tools/deploy_image_runtime.py rollback --record build/image-integrity-evidence/integration-verified
```

实机测试沿用 `runtime/Play.cmd`，重点复核五类信息框圆角与标题、战斗命令亮暗态、状态/物品/存档菜单、翻页与连击反馈。
