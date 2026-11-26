# 文件格式汇总

> [!NOTE]
> 新增格式文档遵循 [研究与格式规范](RESEARCH_STANDARD.md)；本页汇总本项目已验证的原生游戏格式与自有派生格式。解析器均执行边界、溢出与截断检查，未知字段按原样保留。

## 1. 文本与结构化数据格式

### FPB（剧情与对白表）

基于 606 份安装样本验证（线索参考 `Nejuf/magnacarta` `9ce77cace0d717f5ad75bb2910517802e55932c8`，Python 实现独立编写）：

- 全部数值为 little-endian `u32`：记录数 `N` 后接 `N` 组 12 字节 `(tag, offset, length)`，表尾为字符串区总长度；字符串区始于 `8 + 12*N`，`offset` 相对字符串区起点，`length` 包含末尾 NUL。
- 606 份样本中 183 份为空表（仅 4 个零字节，无表尾总长字段）；其余 423 份共 3,524 条记录均通过严格 CP949 解码与原样往返逐字节一致（`tools/resource_fpb.py`）。

### SGI / ITM / ABI / CHA（固定记录表）

各表均以 8 字节头（`count` + 保留 `u32`）起始，后接 `count × record_size` 字节记录：

| 格式 | 记录数 | 记录长度 (B) | 文本字段范围 | 备注 |
| --- | ---: | ---: | --- | --- |
| `0000.sgi` | 87 | 164 | 名称 `[4, 104)` | 头部第二字段为 `16`（原样保留）；见 [TEXT_DISPLAY_PROBE.md](TEXT_DISPLAY_PROBE.md) |
| `ITM` | 88 | 264 | 名称 `[4, 104)`、说明 `[164, 264)` | 中间属性原样保留；见 [FULL_TRANSLATION_PIPELINE.md](FULL_TRANSLATION_PIPELINE.md) |
| `ABI` | 205 | 344 | 名称 `[4, 64)` | 回写保守上限 59 字节 + NUL，保留最后 4 字节 |
| `CHA` | 145 | 267 | 名称 `[4, 104)` | 头 `(145, 58)`，SHA-256 `e288b79f95e5b72c2ea66c1695584f025ce44743157afa06b669b85e3ff8662a`；加载器 `0x520b216c`，旧存档读档会覆盖 `+8` 名称 |

- **防御式回写（`tools/resource_fixed_text.py`）**：ITM/SGI/CHA 名称保守上限 39 字节（双名称合计 ≤ 78 字节，低于原提示 79 字节预算）；ITM 说明上限 99 字节 + NUL；扩长遇非零填充即拒绝。

### Field（静态前缀、显示标签与事件尾部）

- **静态前缀（[FIELD_STATIC_PREFIX.md](FIELD_STATIC_PREFIX.md)）**：偏移 `0` 对应 `FieldInfo+4 / scene+10d0`（WRD 地图 ID），偏移 `8` 为 PlayBook ID，偏移 `252` 为 18 字节显示标签（含 NUL，对应 `FieldInfo+0x110` 与版本 4 存档标签，见 [UI_READABILITY_FIX.md](UI_READABILITY_FIX.md)）。
- **事件尾部（2026-10-19）**：静态前缀后由原生 RVA `4ab93` 读取 `i32` 事件数，每事件含 `i32` 次数限制（`4b7a4` 检查，`0` 为不限，`4b5cb` 递增）、条件数 × 60 字节与动作数 × 60 字节（每条命令为 `i32 opcode` + 14 个 `i32` 参数）。`tools/resource_field_script.py` 在 597 份样本中通过 565 份，见 [STAIRWELL_RETURN_HEIGHT.md](STAIRWELL_RETURN_HEIGHT.md)。

### UTF-16 设置对话框（`DLGTEMPLATEEX`）

`resource_dialog.py` 完整解析并原样往返 1,498 字节、32 控件的 `DLGTEMPLATEEX`（DWORD 对齐、UTF-16LE 文本）；回写仅缩短原分配并更新资源目录 `Size`，可执行节保持不变。

## 2. 字体、图像与媒体格式

### Font DAT（MCAlpha 原生字库）

100 字节固定头：`height = u16@88`（14 / 22）、`pitch = u8@90`（2 / 3）、`count = u32@92`、`bitmap_size = u32@96`（`count × height × pitch`）。`byte@42 != 0` 时紧接 `count` 字节逐槽 advance 表（`Eng0/1` 含 advance 表，`Kor/Chi` 不含），随后为逐行 LSB-first 1-bit 位图。6 份样本原样往返逐字节一致，详见 [FONT_PIPELINE_RESEARCH.md](FONT_PIPELINE_RESEARCH.md)。

### BGR（图片包装与命中矩形）

- **像素包装（`tools/resource_image.py`）**：404 份 TGA（12/24/40/56 字节包装 + 18 字节头 + 32 位底行优先 BGRA + 26 字节 `TRUEVISION-XFILE` 尾）与 18 份 BMP（24 字节包装 + 24 位底行优先 `BI_RGB` + 尾部 2 零字节，含于 `bfSize`）。全部 422 份图片 RGBA 编解码逐字节往返一致（与 Pillow 像素 422/422 吻合）。
- **命中矩形（2026-10-23）**：原生 `32457` 读取包装 offset `4` 矩形计数与 offset `8` 起 `count × 16` 字节小端有符号 XYXY 表（存入 GPU 对象 `+10/+14`），见 [BATTLE_GAMEPAD_CHAIN_REPAIR.md](BATTLE_GAMEPAD_CHAIN_REPAIR.md)。
- **翻页素材边界**：284/285/423/424 原 128×128 源像素的非零 alpha 外框为 91×21，详见 [UI_ALIGNMENT_FIX.md](UI_ALIGNMENT_FIX.md)。

```powershell
python tools/resource_image.py --source ORIGINAL_WORKSPACE/BGR --report build/bgr-roundtrip.json
```

### Bink1（视频容器）与 SVD（原声包装）

- **Bink1（`resource_bink.py`）**：18 个成员均为 `BIKi` 魔数，44 字节后含每轨 12 字节参数及带关键帧标志的 `N+1` 个 `u32` 帧偏移；18 份原样往返逐字节一致。`MOV.pak` 串接完整成员。
- **SVD（`audit_dialogue_resources.py`）**：魔数 `19 93 12 25`。2,509 份为 56 字节 compact 头（`storage=u32@8`、`filter=u32@12`、40 字节参数 `@16`，`+4` 保留），2 份旧 SoftMax 签名头载荷始于 `108`（`storage/filter @60/64`）；`filter=18` 为无滤波器哨兵；原生回调 `4c30` 固定 seek `56`。详见 [DIALOGUE_REAL_CHAIN.md](DIALOGUE_REAL_CHAIN.md)。

## 3. 几何、碰撞与动画格式

### GID（BSP 碰撞树）与 WRD 1.3/1.4（地图几何）

- **GID（`resource_gid.py`）**：加载器 `fb56` 读取 1,024 字节保留头、sublevel（3 DWORD + `count×32` 顶点）、节点数及前序 BSP（叶 2 DWORD；内节点含 `flag`、22 字节 polygon、16 字节平面、共面列表与前后子树），内存节点需重建父指针 `+10`。WRD 末尾 16 字节末 DWORD 为 Guide ID（如 `106→59`、`109→62`、`111→64`）。见 [BLOCKER_TRACE.md](BLOCKER_TRACE.md)。
- **WRD 1.3 / 1.4**：有界读取器接受 `1.300000` 与 `1.400000` 头并保留实际版本号与摘要（额外通过 5 份 1.3 样本，2 份索引校验失败不静默修补），详见 [MAP_LEGACY_GEOMETRY.md](MAP_LEGACY_GEOMETRY.md)。

### ANI（骨骼动画只读布局）

对应加载器 `2c88a`：5 个 little-endian `u32`（opaque tag、总帧、步长、采样数、骨骼数）→ 每骨骼 `(samples+1)` 个 16-float 矩阵（首项为绑定参考）→ 每骨骼 opaque 父字段（根可为 `0xcccccccc`）、子引用数与变长 `u32` 引用。1,818 份本地文件全部完整解析，详见 [ANIMATION_POSE_COVERAGE.md](ANIMATION_POSE_COVERAGE.md)。

## 4. 自有派生与调试格式

- **图片清理计划（2026-10-20）**：分离 `erase_rects_xyxy` 与 `mask_xyxy`，支持 `preserve_background_alpha`、`background_repairs`、`protected_rects_xyxy` 及 0155–0164 跨块 512×256 拼接排版，见 [IMAGE_INTEGRITY_REPAIR.md](IMAGE_INTEGRITY_REPAIR.md)。
- **`SGC1`（缩放字形覆盖缓存）**：20 字节头（`SGC1`、`version=1`、逻辑高度 `14/22`、倍数 `1..4`、字形数 `1..4096`，上限 64 MiB）→ 递增 `u16` 字形 ID 表 → 连续 8 位灰度覆盖，总长 `20 + count*2 + count*(height*scale)^2`，见 [SCALED_FONT_COVERAGE.md](SCALED_FONT_COVERAGE.md)。
- **`MCP1`（场景出口点，2026-10-25）**：16 字节头 `<4sIII>`（`MCP1`、Field ID、WRD ID、记录数 ≤ 64）+ 每条 36 字节 `<iiiiiIfff>`（事件索引、区域 ID、目标 Field/WRD、触发 actor、条件标志、中心 XYZ），见 [MAP_EXIT_POINTS.md](MAP_EXIT_POINTS.md)。
- **`LPD1`（原型增量）**：魔数 `LPD1` + zlib 流（`u64` 目标长、`u32` 操作数；op `0` 源引用、op `1` literal，64 字节块合并，解码上限 512 MiB）。
- **`DGP3`（自有离屏伤害绘制夹具输入）**：头 `<7I48f6I`（魔数 `0x33504744`、宽高、viewport、WORLD/VIEW/PROJECTION 矩阵、计数）+ `D3DLVERTEX`（`<3f3I2f`）+ BGRA 像素 + renderstate/stagestate 列表。
- **Minidump `MemoryInfoList`（Stream 16）**：16 字节头（`u32 header_size`、`u32 stride`、`u64 count`）+ 每项 ≥ 48 字节区段描述，`Dump.memory_region` 仅离线查询转储快照。
