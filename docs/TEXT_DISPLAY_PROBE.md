# 最小中文显示探针：资源回写

## 范围与状态

状态：资源定位、版本锁定、结构往返、原版字形覆盖、差异限制与隔离回滚均已静态验证；`Status` 武器栏完整 `中文` 字符串已获实机截图与测试确认，`Item` 列表及其他字体/场景仍待分别验收。

此前 [字形探针](GLYPH_DISPLAY_PROBE.md) 通过替换韩文字形在武器名中显示了 `中`。本阶段保留原版 6 套字库不变，改为直接向同一武器的显示名资源写入明确的 `中文` 两字。该字符串仅作诊断标记，不是正式译名，不计入术语表或翻译进度。

## 资源定位证据

- 截图中的原武器名为 `소울 블레이드`。只读扫描在 `Sgi/0000.sgi` 中命中完整 CP949 字节，位于 `ordinal 0`、ID `5` 的名称字段，绝对文件偏移 `12`。
- `Itm/0000.itm` 不含该完整武器名（仅存在含 `블레이드` 的其他装备名，不按词汇相似度合并）。
- `Sgi/0000.sgi` 总长 14,276 字节，含 87 条 164 字节记录，文件头为 `5700000010000000`，原始 SHA-256 为 `13adf18b88d94bcddd1c444e4ce11175c1a0390396ee475ccae94a17f62fa0a8`。
- 名称字段偏移线索参考 `Nejuf/magnacarta`（固定 commit `9ce77cace0d717f5ad75bb2910517802e55932c8`）中的 `sgi2txt.rb` / `txt2sgi.rb`，并独立以 Python 实现结构解析与原样往返，不沿用上游硬编码头部重写逻辑。
- **已验证**：87 条记录原样往返逐字节一致；名称在记录内偏移 `4` 起的 100 字节候选区内以零终止。ID、文件头、其余 86 条记录及当前记录其余字段均未改动。

## 最小修改内容

旧名 13 字节加 1 字节零终止符占用偏移 `[12, 26)`。仅在该区间写入 `F1 E9 D9 FE`（CP949 编码的 `中文`），剩余原字符串字节置零，不扩大到整个 100 字节候选区。两套原版 `Chi` 字库均包含对应有效字形，宽度与字节消费静态核对通过。

- 修改后 SHA-256：`2da691ceb5a3faae1b5c264be5a66a13178073ce44280beecf3a347a981d7f4f`。
- 通用工具位于 `tools/resource_sgi.py`、`tools/build_text_probe.py`，探针数据位于 `locales/zh-CN/probes/text-display.json`。

## 可复现构建与恢复

需 Python 3.12+，无新增依赖。`SOURCE` 须为原字库、已验收运行配置的独立基线（实际采用 `build/runtime/render1080-game`，不接受含韩文字形覆盖的旧字形探针副本），输出目录须为新目录。

```powershell
python tools/build_text_probe.py build --source SOURCE --spec locales/zh-CN/probes/text-display.json --output build/text-probe
python tools/prepare_workspace.py --source SOURCE --target build/runtime/text-probe-game --manifest build/text-probe-evidence/workspace-copy.json
python tools/build_text_probe.py apply --package build/text-probe --workspace build/runtime/text-probe-game
python tools/build_text_probe.py verify --package build/text-probe --workspace build/runtime/text-probe-game
python tools/build_text_probe.py restore --package build/text-probe --workspace build/runtime/text-probe-game
```

六份字库与程序哈希均被锁定。应用、校验与恢复时均重新核对程序、字库、资源哈希、记录 ID、旧名称与差异边界；越界改动与恢复前内容漂移均会被拒绝，普通部分复制异常自动回退。

## 手动验收与自动测试

独立入口为 `build/runtime/LaunchTextProbe.cmd`（先校验探针，再经隔离启动、`FocusGuard`、异常记录与只读窗口观察启动）：

1. 启动入口并读取此前存档（不覆盖存档）。
2. 依次打开 `Status` 武器栏与 `Item` 装备列表，确认原武器名位置完整显示 `中文`，字形完整、间距正常、无裁切或残影，其余名称与标签保持原样。
3. 确认场景模型与 `Alt+Tab` 无回归后正常退出。

自动化检查：原有 103 项通过，新增 16 项（合计 119 项通过），覆盖 SGI 往返、字段保护、ID/原字节不匹配、越界、控制字节、编码、字库覆盖、旧字形覆盖拒绝、构建一致性、应用/恢复、包内越界篡改、漂移及部分复制异常。实际副本清单核对仅存在 `Sgi/0000.sgi` 与探针标记两处差异，隔离回滚可精确恢复原版 SGI。

## 首轮实机验收结果（2026-10-12）

实机截图确认 `Status` 武器名称区域完整显示 `中文`，无缺字或残余韩文尾部；会话 `session-20261012-163140-743` 日志核对副本驱动加载正常、PID `45920`、退出码 `0`。

该结果证实了本处 SGI 名称加载、CP949 双字节消费与中文字形绘制链路（排除了“该存档完全不读取此名称资源”的假设）。`Item` 列表、对话与两套字库仍需分别验收；后续工作衔接至 [跨作品术语对照](SERIES_TERMS_AUDIT.md)。
