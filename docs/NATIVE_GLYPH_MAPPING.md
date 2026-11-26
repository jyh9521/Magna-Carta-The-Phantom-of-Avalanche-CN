# 原生私有字形映射与字库覆盖构建

## 1. 私有编码区间设计

原版 CP949 无法覆盖全部常用简体中文。依据 [FONT_PIPELINE_RESEARCH.md](FONT_PIPELINE_RESEARCH.md)，`MCAlpha` 在首字节 `>= 0xCA` 时按 `u16_be - 0xCAA0` 索引两套 14/22 像素 `Chi` 字库（各 13,151 槽）。

- `tools/native_text_codec.py` 在 `首字节 0xCA..0xFD`、`尾字节 0x40..0xA0`（排除反斜线、花括号、零、换行、`$`、`%`、尖括号及全部合法 CP949 双字节）内规划出 **4,795 个**确定性私有字槽（按 Unicode 码点排序，保留全部合法 CP949 与 ASCII/控制符）。
- 实测高尾字节槽在两套原版字库中并非全空，故不依赖“零位图自动可用”假设，而是由显式映射表管理编码与逆解码。

## 2. 轮廓字体来源锁与构建命令

- 固定轮廓字体：Google Fonts commit `bd8f81ddb5c74d5c8897b36ad88b440266245103` 的 `ofl/notosanssc/NotoSansSC[wght].ttf`（17,772,300 字节，SHA-256 `a3041811a78c361b1de50f953c805e0244951c21c5bd412f7232ef0d899af0da`），来源锁见 `assets/font-sources/noto-sans-sc.json`，SIL OFL 1.1 见 `assets/licenses/NotoSansSC-OFL.txt`（SHA-256 `1c05c68c34f9708415aada51f17e1b0092d2cea709bf4a94cd38114f9e73d7d9`）；可变字重显式锁定 `wght=500`。
- 构建依赖：`tools/requirements-localization.txt`（`Pillow 12.3.0`、`fonttools 4.61.1`，仅构建期使用）。

```powershell
python -m pip install -r tools/requirements-localization.txt
python tools/fetch_locked_asset.py --manifest assets/font-sources/noto-sans-sc.json --output build/font-source/NotoSansSC.ttf
python tools/build_font_overlay.py --source ORIGINAL/Font --font build/font-source/NotoSansSC.ttf --font-sha256 a3041811a78c361b1de50f953c805e0244951c21c5bd412f7232ef0d899af0da --weight 500 --text 中文测试汉龙 --output build/font-overlay-candidate
```

全量输入使用 `--translations TRANSLATIONS.json`（每项含唯一 `id` 与 `target`）替代 `--text` 以规避命令行长度限制；80,004 字符重复构建两次逐字节一致，194 项单元测试通过。

## 3. 文本框步长差异与兼容修正

原版 `MCAlpha.dll`（`79e4c3d6af4afb2b75367a2b26fd8450ad25fa9f738612ea96809e312d33cb6f`）的字符步长函数 `0x5201efcd` 仅对 `0xA4..0xC9` 返回 2，对 `0xCA..0xFF` 返回 1（REA `ev_d54a3925a053c39d8e4f8367c3f508429c4aca6231347e3df9ac3ce5f0711e28`、`ev_cec64502987d07a59107abb48bac53f1b67a78f9e6b9903e1f1c896af381b780`），会导致 `0x5205b9af` 自动换行截断私有双字节码。对应的进程内步长适配见 [TEXT_LAYOUT_COMPATIBILITY.md](TEXT_LAYOUT_COMPATIBILITY.md)。
