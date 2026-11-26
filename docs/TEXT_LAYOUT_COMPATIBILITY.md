# 原生文本框字符步长适配

## 静态差异分析（已验证）

适用目标：`MCAlpha.dll`（大小 1,089,536 字节，SHA-256 `79e4c3d6af4afb2b75367a2b26fd8450ad25fa9f738612ea96809e312d33cb6f`）。完整函数位于 RVA `0x1efcd`，长 72 字节（本样本原始文件偏移恰与 RVA 相同）。

原生 `Font` 的 `Chi` 路由按双字节绘制，但文本框字符步长函数仅对 `A4..C9` 返回 `2`，对 `CA..FF` 返回 `1`。自动换行构造前缀时会因此拆断私有双字节码（两条函数与调用证据见 [字形映射](NATIVE_GLYPH_MAPPING.md)）。

最小修改位于 RVA `0x1f000`：将立即数 `CA` 改为 `00`（指令 `83 FA CA` → `83 FA 00`）。由于此前执行了 `MOVSX`，比较按有符号数进行：

| 首字节 (`lead`) | 原步长 | 候选步长 |
|---|---:|---:|
| `00..A3` | 1 | 1 |
| `A4..C9` | 2 | 2 |
| `CA..FF` | 1 | 2 |

`CA..FD` 中仅允许写入编码器明确分配且字槽有效的编码；`FE`/`FF` 虽在分支上返回 `2`，但字库并不支持，编码器不生成这两个首字节。`81..A3` 行为保持不变，不放宽为 UHC 支持。

## 运行时实现与恢复

`src/runtime/native_text_step.cpp` 为显式启用的进程内内存补丁模块：

- 启动器保留完整的 EXE/DLL 摘要校验；模块自身另行校验 PE32、I386、`SizeOfImage` 及整函数 72 字节，仅允许原立即数 `CA` 或已安装的 `00`，其余上下文不匹配时直接拒绝。
- 写入后刷新指令缓存并恢复页权限；写入或恢复失败时自动回退原字节。
- CLI `--native-text-step` / PowerShell `-NativeTextStep` 默认关闭，仅作用于启动器新建的隔离进程，与注册表夹具模式互斥。上下文校验失败时记录 `NATIVE_TEXT_STEP_REJECTED` 并终止隔离进程，防止加载半字符乱码。
- 磁盘上的 `MCAlpha.dll` 始终保持原摘要，进程退出即丢弃内存补丁；模块亦提供关闭恢复接口用于测试与受控生命周期校验。全文资源与字库部署时须同步启用该选项。

## 验证结果

Win32 Release 构建通过。自建内存镜像夹具覆盖全部 256 个首字节、单字节变化、重复安装、精确恢复、截断镜像、未知立即数、变更上下文及错误架构拒绝：

```text
NATIVE_TEXT_STEP_FIXTURE PASS leads=256 changed_bytes=1 rollback=exact mismatch_rejected=true commercial_code_executed=false game_started=false
```

静态验证实际 DLL 的摘要、大小与 72 字节上下文：4,795 个候选私有码原步长为 `1`、修改后步长为 `2`，ASCII 及 `A4..C9` 保持不变，混合 ASCII 与控制码前缀不拆对：

```text
TEXT_LAYOUT_STATIC PASS leads=256 private_pairs=4795 baseline_step=1 modified_step=2 source_unchanged=true commercial_code_executed=false game_started=false
```

复跑命令（只读，不启动游戏）：

```powershell
python tools/verify_text_layout.py --module ORIGINAL_WORKSPACE/MCAlpha.dll
python -m unittest discover -s tests -p "test_*.py"
```

新增 4 项回归与原有 161 项合计 165 项通过；焦点、注册表隔离与纹理夹具分别回归通过。

## 已知边界

- 控制码静态调查确认 `$n`/`$N` 占 2 字节、`$dNN`/`$DNN` 占 4 字节（延迟 `1..99`）；其余控制码保持原值与顺序。
- 自动换行不依赖空格，仍无中文标点避头尾规则；极窄文本框可能产生空前缀，需在最终布局校验中覆盖。
- 文本缓存 `strlen`/`strcpy` 与 `Font` 绘制静态链未见代码页转换；渐显逻辑按像素宽度推进，不二次按 CP949 解码。实际对话分页、跳过、延迟、混排、超长串与存档兼容留待完整流程后的实机统一验收。
