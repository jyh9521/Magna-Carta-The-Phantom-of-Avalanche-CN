# 最小中文显示探针：字形层

> [!NOTE]
> 本探针属于早期 P0 技术诊断（仅替换 2 个韩文字槽为原版 Chi 字形），**不是剧情翻译，也不代表完整简体字库已支持**。首轮实机截图已确认装备名中 `이 → 中` 命中，后续转入显式资源回写（[TEXT_DISPLAY_PROBE.md](TEXT_DISPLAY_PROBE.md)）。

## 1. 设计与构建

依据 [FONT_PIPELINE_RESEARCH.md](FONT_PIPELINE_RESEARCH.md) 的 CP949 索引规律，通用工具 `tools/build_glyph_probe.py` 读取语言配置 `locales/zh-CN/probes/glyph-display.json`，将 14/22 像素两套 `Kor0.dat` / `Kor1.dat` 中的 `이`（FPB 出现 2,858 次）与 `다`（1,634 次）字槽替换为同尺寸原版 Chi 字库中的 `中` 与 `文`（不改动字库头、advance、Chi/Eng 文件或可执行文件）：

```powershell
python tools/build_glyph_probe.py build --source SOURCE --spec locales/zh-CN/probes/glyph-display.json --output build/chinese-probe
python tools/prepare_workspace.py --source SOURCE --target build/runtime/glyph-probe-game --manifest build/chinese-probe-evidence/workspace-copy.json
python tools/build_glyph_probe.py apply --package build/chinese-probe --workspace build/runtime/glyph-probe-game
python tools/build_glyph_probe.py verify --package build/chinese-probe --workspace build/runtime/glyph-probe-game
python -m unittest discover -s tests -p "test_*.py"
```

回滚恢复两个原版字库并删除标记（校验全部哈希与漂移）：

```powershell
python tools/build_glyph_probe.py restore --package build/chinese-probe --workspace build/runtime/glyph-probe-game
```

## 2. 首轮实机反馈与离线验证

- **2026-10-12 实机截图**（会话 `session-20261012-161129-547`，PID `44688`，退出码 `0`，独立副本 `build/runtime/glyph-probe-game`，入口 `LaunchGlyphProbe.cmd`）：8 张界面截图中，属性与装备页武器名显示为 `소울 블레中드`，确认动态文本 `이 → 中` 位图命中；`文` 与对话大字尚未取得截图命中。
- **离线验证**：103 项单元测试通过（含 14 项新增用例覆盖两套字库、字节范围、哈希拒绝、重复应用与部分写入异常恢复），六份源字库哈希不变，隔离恢复通过。
