# 多地图卡墙与连招后段缺声调查（2026-10-24）

> [!NOTE]
> 本页记录两项独立玩家反馈（`MOVE-02` 卡墙软锁与 `AUDIO-02` 战斗连招后段缺声）的初始排查与只读诊断探针构建；后续基于现场采集日志实现的针对性候选分别见 [COLLISION_GUARD.md](COLLISION_GUARD.md) 与 [AUDIO_PROVIDER_POLICY.md](AUDIO_PROVIDER_POLICY.md)。

## 1. 问题定义与既有边界

| ID | 玩家反馈 | 复现判据 |
| --- | --- | --- |
| `MOVE-02` | 贴墙行走或接触场景物体软锁（迷宫窄路及“水之迷宫”中央建筑最明显） | 正常移动后位置向障碍物内偏移停滞且反向无法脱离 |
| `AUDIO-02` | 全角色 F10 / F11 连招后段角色语音与打击音效同时缺失 | 动作继续但对应语音与打击音效未启动或提前结束 |

- 本机基线（提交 `40f040a`）：`runtime/runtime.json` 共 554 项摘要匹配，`motion60_fixture`（996 项）与 `world_gamepad_fixture`（134 项）通过；既有 `field_return_height.cpp`（限定 757/event2）、`dialogue_reveal.cpp`（剧情对白）及连招评分回放均未覆盖上述两项症状。
- 静态发现（`MCAlpha.dll` SHA-256 `7e8649425217d3b99d52d11c679761a88c57b125c241b331aea5c25e00e3b15e`）：
  - 前进函数 `652b4`（`ev_75b77bf13db0e3be8903d84b079fd981a7495217ea7ebad93d80391aaeb46bfa`）；碰撞求解 `6ed4e`（`ev_0b873f8e8220561f9b72a235d5816d845ce79c7d1486fed1a6c112156d894337`）在起点已入实体时直接清零速度。
  - 声音槽分配 `05498`（`ev_8d4269c14c93096e1051809ed133371475a7e43ad708540cd6276f9eed249118`）满槽返回 `-1`，导致 `48f81` / `48e54`（`ev_2768601f4ce520b87777807e3771807a0af2c9a58f9de689b9cce68c593e960f`）跳过播放。

## 2. 可选只读探针（`contact_audio_trace.cpp`）

仅在 `MC_CONTACT_AUDIO_TRACE=1` 时安装（普通 `Play.cmd` 默认关闭，不修改物理参数或声道池）：

- **碰撞观察**：挂接字段场景 `vtable+48`（RVA `c1304 → 6ed4e`），仅观察 `scene+1564` 玩家，记录 Field/Map、输入/输出位置与速度，原函数仅调用一次，不改写碰撞树状态。
- **采样音效观察**：挂接 RVA `48e54`，记录启播前后状态/声道、资源句柄、调用点与混音槽占用。
- **限频与保护**：每秒上限 12 条未改速度碰撞、96 条修正碰撞、128 条音效启动，超出计入 `CONTACT_AUDIO_DROPPED`；保留 `LastError` 与原页保护，支持幂等安装与精确撤回。

## 3. 诊断包构建、验证与回滚

```powershell
cmake --build build/native --config Release --target workspace_profile contact_audio_trace_fixture
build/native/Release/contact_audio_trace_fixture.exe --baseline # 预期退出 1
build/native/Release/contact_audio_trace_fixture.exe            # 预期退出 0
python -m unittest discover -s tests -p test_contact_audio_trace.py -v
python tools/build_contact_audio_update.py --previous SOURCE_OVERLAY.zip --previous-sha256 SOURCE_SHA256 --module build/native/Release/workspace_profile.dll --work build/NEW-contact-audio --output dist/NEW-contact-audio.zip
# 退出游戏后撤回诊断包：
powershell -NoProfile -ExecutionPolicy Bypass -File Contact-Audio-Trace-20261024/Update.ps1 -Action Rollback -Runtime .
```

- 夹具 835 项检查与完整回归 897 项（1 项跳过，315.308 秒）均通过；交付诊断包 `dist/MagnaCarta-contact-audio-diagnostic-20261024.zip`（1,416,549 字节，SHA-256 `1395558485150818f1b409a66b6e3a07497f4b3e3e57f0ed969b8db78736cc91`，适配 `MagnaCarta-clean-game-all-in-one-overlay-v2-20261023.zip`）含 15 项事务，安装后通过 `Play-contact-audio.cmd` 分别采集卡墙与连招缺声的 `cache/profile.log`，独立备份位于 `.contact-audio-trace-20261024`。
