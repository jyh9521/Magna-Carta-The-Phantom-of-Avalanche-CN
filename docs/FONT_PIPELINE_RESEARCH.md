# 文本与字体管线首轮逆向

## 1. 背景与分析对象

1080 行显示候选已完成首轮场景反馈（会话 `session-20261012-141840-658` 退出码 `0`，保存 41 个窗口采样），P0 随即转入中文文本与字库管线。

- **分析对象**：`MCAlpha.dll`（x86，SHA-256 `79e4c3d6af4afb2b75367a2b26fd8450ad25fa9f738612ea96809e312d33cb6f`）。使用 Ghidra 12.1.4 只读 headless 分析，证据保存在本地 `build/font-research-evidence/main/`。下文静态 VA 减去 ImageBase `0x52000000` 即得 RVA。

## 2. 已验证的字库函数路径

| 功能 | 静态 VA | REA Evidence |
| --- | --- | --- |
| 两套 Eng/Kor/Chi 字体加载 | `0x5201e9e0` | `ev_486d7eefd7c583e872cf986b5af989601f0ef33aa57dc5b37c5a8e5f8375bb7e` |
| Kor 文件读取 | `0x5201f1b0` | `ev_742e16b69218502e7b8bc1de6582e4085bf269c385c4a1f57505a1b42c074bda` |
| Eng 文件读取 | `0x5201f2c1` | `ev_c1392059549b714889ee22de16e6584a97473d37e7c26e8b8a6a484297eb19d6` |
| Chi 文件读取 | `0x5201f3dd` | `ev_a5473fdf2c57e6696e4b6ce241c8264f5f0ba6364eb5d3c9d9e1b604a61dcdc8` |
| 字宽计算与字节消耗 | `0x5201f5ad` | `ev_e94c1869f443c1edce72b549bb13042750de78f61f92beb30f115dc1658fd3d1` |
| 字体选择与单字绘制 | `0x5201fb39` | `ev_1eb17b365091313f26aceb6d58e5dc14ca48bf1f0d208db79322a1b37686742e` |
| 逐像素 LSB-first 位图读取 | `0x5201fd21` | `ev_4098707aeb9f542b54fb8d2205108923cb7b95110318456e34040c91d65f0bb6` |

## 3. 字库结构与运行时字节路由

引擎同时加载 `Font/Eng0/1.dat`、`Kor0/1.dat` 与 `Chi0/1.dat`：

- 100 字节头：`height = u16@88`（`14` / `22`）、`pitch = u8@90`（`2` / `3`）、`count = u32@92`（Eng `351`、Kor `6,239`、Chi `13,151`）、`bitmap_size = u32@96`（`count × height × pitch`）。
- `Eng` 头 `byte@42 == 1`（位图起于 `451`，advance 范围 `4..14` / `4..22`）；`Kor`/`Chi` 为 `0`（位图起于 `100`）。逐像素寻址：`slot * pitch * height + y * pitch + x/8`，掩码 `1 << (x % 8)`（LSB-first）。
- `u16@86` 为 `A3A0`/`B0A0`/`CAA0`，但索引函数使用硬编码常量，仅改头部无法改变编码规则。

| 首字节范围 | 目标字库 | 消耗字节与槽位公式 |
| --- | --- | --- |
| `< 0xA4` | Eng | 1 字节：`b0 - 0x20` |
| `0xA4..0xAF` | Eng | 2 字节：`u16_be - 0xA3A0` |
| `0xB0..0xC9` | Kor | 2 字节：`u16_be - 0xB0A0` |
| `>= 0xCA` | Chi | 2 字节：`u16_be - 0xCAA0` |

索引函数 Evidence：Kor `ev_ca82a3944675dff84415817d7d2929c31f127b6e1b84b2a5292a0dd72e3e1117`、Chi `ev_a26c984df79d092e1ecf1349b74e95e415a0ab010ab58d95aaef0766fcb805f3`、Eng `ev_28cf5c688ed267f1c195903bc36766fcdad4fa00b1e133401a98f91c01b86b39`。注意 CP949 扩展区（如首字节 `0x81`）会被按单字节处理，不能直接用 GBK/UTF-8 或默认 CP949 写入简体中文。

## 4. 字符覆盖初步验证与检查命令

原字库中“中”（CP949 `F1E9`，Chi 槽 `10057`）与“文”（`D9FE`，Chi 槽 `3934`）存在有效字形，而“测”“试”“汉”“龙”等常用简体字无法按 CP949 原样编码，因此后续需设计私有字槽映射与可复现字库构建。

```powershell
python tools/resource_font.py --source build/runtime/render1080-game/Font --report build/font-research-evidence/main/font-roundtrip.json --text "中文测试"
python -m unittest discover -s tests -p "test_*.py"
```

6 份原生字库原样往返逐字节一致，89 项单元测试全部通过。
