# 采样声音后端候选（2026-10-24）

## 1. 现场输入与饱和证据

原始日志与存档仅只读复制到本地忽略目录，不提交仓库。

| 输入文件 | 字节数 | SHA-256 |
| --- | ---: | --- |
| `profile.log` | 11,197,607 | `39a86b984c9051984ece8733c7f7ff22a9371c305d74ce0f63a7647429c7cc06` |
| `MC01.sav` | 23,514 | `5770414ea21d7fb5686b440551e541206dda229d801666001cf198b61235ddf3` |

- 43,149 行日志包含 1,881 次采样启动与 38,951 次碰撞观察；其中 **455 次**采样启动后仍为 `state_after=0, channel_after=-1`，且快照全部显示 `slots_busy = slots_capacity = 8`（首条见原日志第 1,303 行，调用点 RVA `4943a`），确认为原生 3D 声道池饱和导致的分配失败。
- `sample_handle` 实为资源对象 `+4` 的数据指针而非 Miles 3D 句柄，不能据此误判声道复用异常；455 条失败记录尚未逐一映射至具体角色、技能段位与音频文件。
- `tools/analyze_contact_audio_log.py` 重新核验日志统计、版本 4 存档 CRC 及场景切换摘要（`--assert-no-audio-failures` 对原日志返回退出码 `1`）。
- 源模块锁定：`MCAlpha.dll` SHA-256 `7e8649425217d3b99d52d11c679761a88c57b125c241b331aea5c25e00e3b15e`；Miles SHA-256 `d0db426ebac97dc410b5130c9c74d19bc04151236df85b012823d6cb3d7fb87c`。

## 2. 原生声音链与 3D 池容量计算

- **后端枚举（RVA `6685`）**：打开数字驱动后按优先表 `9/1`、`8/1`、`3/1`、`2/0`、`4/0` 尝试。本地 EAX2、EAX、DS3D 硬件均失败，随后选中 Dolby Surround（报告上限 16）。
- **预算算法**：软件类别 `0` 按后端上限扣除原有 2D、流及保留预算，得到 3D 池容量 `maximum - 8`（Dolby Surround 下为 `8`）；类别 `1` 算法不同。
- **声道分配与释放**：RVA `52ae` 按 `manager+68` 分配 12 字节记录及真实 Miles 句柄；`5498` 查找空闲槽（满时返回 `-1`）；`54f9` 释放。声音对象 `48f81` 分配失败后维持 `0/-1`，导致 `48e54` 不播放。
- **软件后端验证**：游戏自带的 `DirectSound3D 7+ Software - Pan and Volume` 在本地成功打开并报告上限 `64`，按原生软件预算可得 **56** 路 3D 声道；实测 56 个 3D 句柄、原生 2D 池与两个静音 WAV 流可共存（仅打开不播放，未启动游戏）。

## 3. 候选实现与精确后备

`audio_provider_policy.cpp` 替换 RVA `6875` 处的 6 字节 IAT 调用（IAT RVA `bd518`）：

- **守卫**：校验 x86 PE、时间戳 `3ed73966`、映像大小 `10b000`、初始化/分配函数前缀及原始调用字节；桥接严格保持 `stdcall` 栈、非易失寄存器与 `LastError`，并只读取原 EBP 帧内的有界枚举表。
- **选择与回退**：仅在首轮且原 20 个优先表 DWORD 完全匹配时，按完整名称查找上述 DS3D7 软件后端并调用原打开函数；成功后将首行改写为实际枚举索引与类别 `0`，并更新 `manager+400870` 句柄，后续容量查询、分配、播放与释放完全走原逻辑。若失败或名称缺失，不修改优先表，直接回落原首选及全部五个后备。
- **克制边界**：不强行超额分配、不抢占声道、不改动音量/速度/事件时间或声音文件；各机器后端报告上限可能不同，不保证一律为 56。
- **开关**：默认关闭，仅在 `MC_AUDIO_PROVIDER_POLICY=1` 或使用 `Play-audio-fix.cmd`（同时开启既有探针，以 `setlocal` 隔离环境）时启用，原 `Play.cmd` 不受影响。

## 4. 原生离线测试（红/绿/回退/回滚）

`native_audio_pool_fixture` 以 `DONT_RESOLVE_DLL_REFERENCES` 映射源锁映像（不运行 `DllMain`），绑定真实 Miles 与必要 CRT，仅将过滤器枚举替换为有界空桩，直接执行原生 `6685`、`52ae`、`509a`、`51de`、`5498` 与 `54f9`：

| 模式 | 3D 池容量 | 16 路并发请求（成功/失败） | 退出码 |
| --- | ---: | --- | ---: |
| `baseline` | 8 | 8 / 8 | 1 |
| `modified` | 56 | 16 / 0 | 0 |
| `fallback`（强制新首选失败） | 8 | 8 / 8 | 0 |
| `rollback`（初始化前撤回） | 8 | 8 / 8 | 0 |

```powershell
cmake --build build/native --config Release --target workspace_profile native_audio_pool_fixture
build/native/Release/native_audio_pool_fixture.exe ENGINE_DLL MILES_DLL --baseline
build/native/Release/native_audio_pool_fixture.exe ENGINE_DLL MILES_DLL --modified
build/native/Release/native_audio_pool_fixture.exe ENGINE_DLL MILES_DLL --fallback
build/native/Release/native_audio_pool_fixture.exe ENGINE_DLL MILES_DLL --rollback
python -m unittest discover -s tests -p test_audio_provider_policy.py -v
```

离线结果证明受支持后端可解除 8 声道瓶颈，但佩里西亚 F11、全角色连招段位与超过 56 路峰值仍需实机复测，退出后核对 `cache/profile.log` 中的 `SELECTED`/`FALLBACK`、`slots_capacity` 与失败计数。

## 5. 安装与撤回

`MagnaCarta-audio-provider-candidate-20261024.zip` 仅适用于已安装上一版诊断包的平铺目录（来源诊断 ZIP 须匹配 `1395558485150818f1b409a66b6e3a07497f4b3e3e57f0ed969b8db78736cc91`），包含 15 项事务（12 个自有模块、两份清单与新入口），独立备份在 `.audio-provider-fix-20261024`，不触碰存档、设置与旧备份。

```powershell
python tools/build_audio_provider_update.py --previous DIAGNOSTIC_ZIP --previous-sha256 DIAGNOSTIC_SHA --module build/native/Release/workspace_profile.dll --work build/NEW-audio-policy --output dist/NEW-audio-policy.zip
powershell -NoProfile -ExecutionPolicy Bypass -File Audio-Provider-Fix-20261024/Update.ps1 -Action Rollback -Runtime .
```

## 6. 同期开放问题（黑屏与卡墙）

- 存档版本 4（场景 715）CRC32 计算值与尾值均为 `9981b2f7`。`FLD715/event3` 条件含 `304(10000,1)`、`101(27,0,2)`，动作末尾为 `4(254,0,0)`；日志两次记录 `715 → 254`（末次在 `254/map109` 持续约 7.4 秒）。
- DDraw 日志未见设备丢失错误，但探针未捕获淡入淡出、相机或最终帧，黑屏根因尚未定论（不套用旧读档异常修复）；碰撞尾部的纯 Z 轴重力/落地亦不足以构成水之迷宫吸入卡死证据。
