# 自动对白尾部与原声播放同步

> [!NOTE]
> 本文记录 2026-10-23 首轮自动对白提前切句根因与 400-tick 模型回归；后续基于真实 Miles 原声播放与剧情转场屏障的离线证据见 [真实对白链路](DIALOGUE_REAL_CHAIN.md)。

## 1. 根因机制（已验证）

- 源绑定 `MCAlpha.dll` SHA-256：`7e8649425217d3b99d52d11c679761a88c57b125c241b331aea5c25e00e3b15e`。
- **构造与启播（RVA `5ab40`）**：创建声音对象（虚表 `be620`，控件标识 `15c`），读取原声时长（`4a16e` 将毫秒换算为 `ms / 1000 * 30` 逻辑帧）并在 `5afee` 调用 `49ecb` 启动播放（将 `+124` 置为 `2`）；但构造器末尾 `5b06f` 将揭字步长 `+1cc` 写死为 `5`，导致译文揭字速度与原声时长脱钩。
- **完成判定（RVA `5c13e`）**：仅检查等待计数 `+1d0`，归零后直接转 `phase 6`（外层脚本 `785be` / `78e40` 随即清理并推进下一句），未查询原声是否仍在播放。
- **真实播放状态**：原生查询 `6329` 经 `5e27` 定位声道并调用 `AIL_stream_status`，状态 `4` 表示播放中。
- REA 证据：构造 `ev_26bc264f7111ff47cb7fbd395f03a570ee1712b24b84f8c0cc6881e600b27f44`、播放 `ev_e27044e458b621b125613353f30e0ad7158d42e139bd2c530cb1acfe408ec41d`、时长 `ev_7bac0e5590eacf02d6c414d663ade77b80358a0c9d5e3d05772f2f53ea884beb`、状态 `ev_f566d16c9eda318e07d9435bd5cf91bb9e41ccc78e78b08f6d1ca888f08956d3`。

## 2. 修复实现（`dialogue_reveal.cpp`）

在既有对话模块中补充锁定构造器播放调用与音频查询指令：

- 调用桥仅在构造器现场读取 `EBP-64`（对话指针）与 `EBP-2c`（原声帧数）并原样执行原生播放。
- 当对白处于 `phase 3`、自动等待计数归零且关联原声仍返回 `status == 4` 时，临时将等待计数置为 `-1` 执行原生 UI 更新后再恢复 `0`；期间输入分发正常运作，玩家鼠标/空格确认仍可立即推进。
- 关联表上限 64 条，同时绑定对话地址、源缓冲区、声音类/资源、声道与 Miles stream 句柄；额外超时上限为 `原声帧数 × 34 ms + 3000 ms`，防止异常音频永久卡死。`DIALOGUE_VOICE_WAIT` 仅记录 `begin`/`end`，撤回时精确还原 4 个虚表槽与 5 字节播放调用。

## 3. 离线回归

```powershell
cmake --build build/native --config Release --target dialogue_reveal_fixture dialogue_image_fixture workspace_profile
build/native/Release/dialogue_reveal_fixture.exe
build/native/Release/dialogue_image_fixture.exe runtime/data/MCAlpha.dll
python -m unittest discover -s tests -p test_dialogue_autoplay.py
python tools/replay_native_dialogue_autoplay.py --sample runtime/data/MCAlpha.dll --resources runtime/data/Fpb --report build/dialogue-autoplay.json
```

- **三态结果**：旧源码失败（`FAIL autoplay must wait for still-playing original voice`，退出 `1`），修正版输出 `DIALOGUE_AUTOPLAY_VOICE PASS`（退出 `0`），独立回滚源码后重现失败。
- **原生指令回放**：覆盖 4 项无输入揭字/控制码检查、6 项多屏滚动检查与最长 5 条汉化 FPB 台词（434、346、338、326、324 字节，逐字节还原）；在 400-tick 声音模型下旧行为在 tick `0` 结束、修正版在 tick `400` 结束、tick `10` 手动确认仍在 tick `10` 结束。实机音画与长对白体验仍待人工验收。
