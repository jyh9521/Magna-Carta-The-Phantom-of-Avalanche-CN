# 真实对白、原声与剧情收尾的离线证据（2026-10-23）

本轮在不启动商业游戏的前提下，使用现有 Miles/MP3 组件以音量 `0` 实播原声，结合 Field → FPB → SVD 全量资源审计与原生指令回放，验证现有对白语音守卫在真实音频流下的行为（本轮未修改生产模块，也不将未指明场景的剩余漏句标为已解决）。

## 1. 核心结论

- **已验证**：原生自动结束逻辑确实会在真实原声仍在播放时释放对白 action、越过 `opcode 1` 等待并请求转场；现有 `dialogue_reveal.cpp` 守卫在真实 Miles `HSTREAM` 下可正常等待至播完，且所测台词在删行或结束前均已完整揭字。
- **待查项**：仍有待确认玩家反馈是否发生在当前模块上，以及是否存在并行动作覆盖、提前停音等其他漏句成因。

## 2. 资源审计与 SVD 格式发现

`tools/audit_dialogue_resources.py` 按 FLD 中的 FPB tag 精确绑定文本：在 565 份可解析 Field 中，全部 2,706 条 `opcode 700` 均命中文本（2,354 条含语音，352 条为 `-1` 无声），最长 12 条已绑定语音完成全量解码。

- 2,509 份 SVD 采用 56 字节 compact 头：`storage = u32@8`、`filter = u32@12`、40 字节参数 `@16`（`+4` 为保留未知字段）；另有 2 份旧 SoftMax 签名变体物理载荷始于偏移 `108`（`storage`/`filter` 位于 `60`/`64`）。
- `filter == 18` 表示不安装滤波器（不读参数数组）；原生 Miles 打开回调 `4c30` 改写扩展名并固定 seek `56`。

## 3. 三条真实原声完整实播

`dialogue_audio_fixture` 以 `DONT_RESOLVE_DLL_REFERENCES` 映射引擎（不执行入口），绑定真实 Miles 并在静音播完期间每 ~20 ms 记录 `wall / position / total / status` 与原生 `6329` 结果：

| 真实绑定 | Miles 总时长 (ms) | 自然结束 `wall_ms` | 采样数 |
| --- | ---: | ---: | ---: |
| `FPB0298 tag8 → SVD1961` | 37,251 | 37,297 | 1,201 |
| `FPB0258 tag5 → SVD1598` | 41,744 | 41,766 | 1,344 |
| `FPB0738 tag42 → SVD1500` | 54,413 | 54,453 | 1,754 |

三条均自然完成 `status 4 → 2`，每行 `native 6329` 与 Miles 状态一致（播放结束时 `position` 可能略小于 `total`，不能用相等判断结束）。

## 4. 同实例文字、等待与转场回放

主例 `0766.fld / event1 / action50`（`FPB0738 tag42`，310 字节，`SVD1500`，视口 `460×52`，自动等待 `975 tick`，真实尾序列 `700 → 1 → 4(target 663)`）在同一 Unicorn 实例串联 `5b1ef/5b9af/5b735` → `78209` → `4ba72`（`opcode 1` 等待）→ `4b6ef` 清理 → `71b9b`/`729b9` → 在 `c9fd` 捕获 `31:663` 转场请求后停止：

| 分支 | 文字完成 (ms) | 清理/转场请求 (ms) | 实播结束 (ms) | 提前量 (ms) |
| --- | ---: | ---: | ---: | ---: |
| 原生无守卫 | 16,900 | 49,433 | 54,453 | 5,020 |
| 现有守卫适配 | 16,900 | 54,466 | 54,453 | 无 |

`SVD1598` 例提前 `2,233 ms`；阴性对照 `SVD1961` 在 `37,600 ms` 完成（晚于 `37,297 ms` 播完），证明并非每条长对白都会提前截断。

编译后生产守卫另经 `dialogue_voice_chain_fixture` 与真实 Miles 集成交叉验证：`--unguarded` 在 `status 4` 即转 `phase 6`（退出 `1`），生产钩子在 `1598` / `1500` 上维持 `phase 3` 至 `status 2` 后才转 `phase 6`（退出 `0`），撤回后精确恢复 4 虚表槽、5 字节播放调用与 5 个 Miles IAT 槽。

## 5. 复现命令与后续调查方向

```powershell
cmake --build build/native --config Release --target dialogue_audio_fixture dialogue_voice_chain_fixture
python tools/audit_dialogue_resources.py --source runtime/data --decode selected --cache build/dialogue-chain-evidence/decode-cache --report build/dialogue-chain-evidence/NEW-resource-audit.json
python -m unittest discover -s tests -p 'test_dialogue*.py' -v
```

完整实播 `SVD1500`（需校验源 SHA-256 `372737488d2a96574cadd69faae58e1db9393b8da8f933a6ebf270adff415cff`，固定音量 `0`）及场景回放：

```powershell
$root=(Get-Location).Path
$out="$root/build/NEW-dialogue-audio"
New-Item -ItemType Directory -Path $out -ErrorAction Stop | Out-Null
$svd="$root/runtime/data/SVD/1500.SVD"
if ((Get-FileHash $svd).Hash.ToLower() -ne '372737488d2a96574cadd69faae58e1db9393b8da8f933a6ebf270adff415cff') { throw 'SVD source mismatch' }
$raw=[IO.File]::ReadAllBytes($svd)
[IO.File]::WriteAllBytes("$out/voice1500.mp3",[byte[]]$raw[56..($raw.Length-1)])
$sha=(Get-FileHash "$out/voice1500.mp3").Hash.ToLower()
& "$root/build/native/Release/dialogue_audio_fixture.exe" --dll "$root/runtime/data/Mss32.dll" --audio "$out/voice1500.mp3" --expected-audio-sha256 $sha --native-engine "$root/runtime/data/MCAlpha.dll" --trace "$out/audio1500.csv" | Tee-Object "$out/audio1500-traced.txt"
python tools/replay_native_dialogue_chain.py --source runtime/data --trace build/dialogue-chain-evidence/audio1500.csv --audio-log build/dialogue-chain-evidence/audio1500-traced.txt --report build/dialogue-chain-evidence/NEW-scene-chain.json
python tools/replay_native_dialogue_scene.py --sample runtime/data/MCAlpha.dll --field runtime/data/Field/0766.fld --report build/dialogue-chain-evidence/NEW-scene.json
```

本地验证证据保存在 `build/dialogue-chain-evidence/VERIFICATION.txt`。由于部分剧情存在刻意并行动作（无 `opcode 1` 屏障），后续不全局强插等待，若再遇漏句需记录文本源、phase、音频流状态与 action 游标做精确定位。
