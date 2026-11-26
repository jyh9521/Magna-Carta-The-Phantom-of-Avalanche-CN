# 对话点击即时显现

## 1. 启动校验回归修正（2026-10-19）

首版实机启动时曾因 `DIALOGUE_REVEAL_REJECTED`（退出码 `125`）被拦截，根因是整映像可读校验错误地要求单次 `VirtualQuery` 覆盖全部 PE 节。改为逐段校验 PE 头、代码与虚表区间后问题消除，并新增 `dialogue_image_fixture` 使用真实 Windows 加载器映射当前 DLL（不执行入口）进行回归。

```powershell
cmake --build build/native --config Release --target workspace_profile dialogue_reveal_fixture dialogue_image_fixture
build/native/Release/dialogue_image_fixture.exe runtime/data/MCAlpha.dll
python -m unittest discover -s tests -p test_dialogue_image_mapping.py
```

更新后实机启动记录 `DIALOGUE_REVEAL_READY` 并正常退出（退出码 `0`）；针对已安装旧更新包的环境另提供了 `MagnaCarta-dialogue-startup-fix-20261019.zip`。

## 2. 原生对话状态机分析

- 调查样本 `MCAlpha.dll`（1,089,536 字节）：调查版 SHA-256 `5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`，标点候选版 SHA-256 `7e8649425217d3b99d52d11c679761a88c57b125c241b331aea5c25e00e3b15e`；两者 `.text` 节（RVA `0x1000`，770,048 字节）逐字节一致，SHA-256 `1902718249d9783d5035c6640c101916030029cdd62930f03be5261fdaa07928`。
- **REA 静态分析**（事件 `ev_cfb931435cfb7fdd517390e4c57790e319437cd838ba58c3acad1ab25bdd34a2`、渐显/布局 `ev_5ae540fd07c78f0818d298ed9e7dfe388c1491f180db3a17d16fbe2d3f85e3f8`、鼠标发送 `ev_662e4fce197820f3401e314d5ba73c2606e51ddc0143975d9c80bd58f1339c72`）：
  - 事件函数 `0x5205c277`（至 `0x5205c305`）仅在 `sender == this`、`event` 为 `0x14`（Space 释放）或 `0x3b`（左键按下）且 `+0x190 == 3` 时进入结束状态 `6`，渐显状态 `2` 无即时补全分支。
  - 更新函数 `0x5205b9af`（至 `0x5205c13d`）负责控制码、换行与像素渐显（`+0x1bc == 1` 时按 `+0x1cc` 递增可见宽度）：状态 `2` 为渐显，`3` 为整段等待，`4` 为满框滚动。
  - 两个对话虚表位于 RVA `0xbfcec`、`0xbfee4`（更新槽 `+4`，事件槽 `+36`，全镜像仅 `0xbfd10` 与 `0xbff08` 两处事件槽）。

## 3. 实现设计

`src/runtime/dialogue_reveal.cpp` / `.h` 在字符步长适配成功后默认安装（不改动磁盘 DLL，`MC_DIALOGUE_REVEAL=0` 可关闭，退出进程自动卸载）。当对象收到自身左键/Space 确认且处于状态 `2` 或 `4` 时：

1. 临时将像素步长置为 `32767`，循环调用原生布局更新（上限 `4096` 次），不重写文本解析。
2. 到达状态 `3` 时停止；到达状态 `4`（满框）时补全当前末行并暂停更新，保留剩余源文本指针与滚动状态，避免跳过长对白前文。
3. 恢复原步长并消费本次输入，绝不在同一次点击中直接切走对白；第二次独立输入在状态 `3` 结束对白，在状态 `4` 解除暂停继续滚动。

安装时校验 PE32/I386/`SizeOfImage`、指令上下文、事件函数全部 143 字节 FNV-1a 与 4 处虚表槽；`removeDialogueReveal` 精确还原四槽。

## 4. 离线验证与实机验收

```powershell
python tools/replay_native_dialogue.py --sample runtime/data/MCAlpha.dll --report build/text-dialogue-repair/dialogue-native-replay.json
python tools/replay_native_dialogue.py --sample build/prompt-punctuation/candidate/MCAlpha.dll --report build/text-dialogue-repair/dialogue-localized-replay.json
python -m unittest discover -s tests -p test_native_dialogue_replay.py
build/native/Release/dialogue_reveal_fixture.exe
```

输出（退出码均为 `0`）：

```text
NATIVE_DIALOGUE_REPLAY PASS cases=6 mouse_space=original_dispatch baseline_phase=2 modified_phase=3 prefix=5_to_639 second_input=phase6 source_unchanged=true game_started=false
DIALOGUE_REVEAL_FIXTURE PASS inputs=mouse_space reveal=complete advance=separate long_page=paused_resume bounds=4096 rollback=exact guards=2 game_started=false
```

- 原生回放另验证 `ABCDEFGHIJKL` 满框截断在 `ABCD`（游标 `4/12`、状态 `4`）及 `AB$nCD$d12EF` 控制码三段解析（游标 `12/12`、状态 `3`）。
- 实机验收（`runtime/Play.cmd`）：对话渐显时单击左键或轻按 Space 立即补齐当前框且不切句；长按 Space 不连跳；再次确认继续或结束；多页长对白首次停在满框、再次确认续播后文；带 `$n`、等待码、私有码及人像的对白均正常。
