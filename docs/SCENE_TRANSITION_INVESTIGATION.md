# 场景切换崩溃调查（2026-10-19）

> [!NOTE]
> - 后续资源状态续查见 [资源状态分支与手动复现](SCENE_RESOURCE_BRANCHES.md)。
> - 文中提及的历史转储、探针报告及旧基线路径为当时本地记录，已在后续清理中移除。
> - 启动期 GUI 父节点越界已独立修复并合入默认启动与统一包，详见 [GUI 父节点守卫](GUI_PARENT_GUARD.md)。场景切换崩溃本身仍未复现、未定根因、未修复。

## 当前结论

**场景切换崩溃根因尚未确定，未部署相关修复。** 未经实机崩溃复现验证的纹理强制解绑、固定延迟或异常吞掉逻辑均不合入默认启动。既有的正常 `Play`/`Configure` 入口、楼梯高度修正、8 份原模块、`baseline` 配方及统一测试包均保持原字节。

## 背景输入与样本版本

参考材料 [InstallGuideForMagnaCartaThePhantomOfAvalanche.md](https://github.com/Nejuf/magnacarta-installguide/blob/main/InstallGuideForMagnaCartaThePhantomOfAvalanche.md) 提到快速往返分区可能触发加载问题，但未给出具体 Field、异常地址、调用栈或稳定复现步骤；该指南同时将“开始/读档时 abnormal program termination”归因于更新版驱动，两类现象不能自动合并为同一根因。

本轮核对的模块版本：

| 模块 | SHA-256 | PE Timestamp / `SizeOfImage` |
|---|---|---|
| 当前 `MCAlpha.dll` | `7e8649425217d3b99d52d11c679761a88c57b125c241b331aea5c25e00e3b15e` | 既有源锁 |
| 当前 `Drv/AsrD3DDrv.dll` | `00d443327abf56c94f9f088515ab29be63bab9650771a5cacdcef20ab85eff29` | `3c2b7d28` / `2c000` |
| 原安装更新版驱动 | `27db21dee7dde8ca3463e11fab57cc0b7cf6a7ed3338c950b6b1181eed7959ed` | `3ed6137b` / `2c000` |

## 真实 COM 纹理生命周期反证（已验证）

`scene_texture_probe` 以 `DONT_RESOLVE_DLL_REFERENCES` 映射当前驱动，直接调用原生 `BindTexture`（RVA `7a67`）和 `DeleteTextures`（RVA `52c8`），不执行 `DllMain` 或游戏入口。探针使用独立隐藏窗口与真实 Windows Direct3D7 HAL 设备执行纹理创建与 COM 调用，并在每轮创建新纹理前特意保留上一纹理的设备绑定，再交由原生 `Bind` 替换。

| 模式 | 原生 Bind / Delete 次数 | 删除后仍绑定次数 | 访问违规 |
|---|---:|---:|---|
| 原始槽 | 200 | 200 | 未发生 |
| 既有解绑候选 | 200 | 0 | 未发生 |
| 安装后精确撤回槽 | 200 | 200 | 未发生 |

实测中，`SetTexture` 会将 surface 引用计数从 `1` 增至 `2`。原生 `DeleteTextures` 释放应用侧引用后，设备仍合法持有有效引用，并在下一次原生 `Bind` 或最终解绑时正常释放。因此，**删除后未立即解绑并不等于 UAF，合法的 COM 引用计数不是崩溃证据**。解绑候选虽然能将“删除后仍绑定”降至 0，但并未对应任何已复现的崩溃，因此不默认整合；早期基于“删除后必须无绑定”的人工断言与 `current_texture_lifetime_fixture` 的 hazard 标记也均不代表真实访问违规。

复现命令（需先按 [BUILDING.md](../BUILDING.md) 完成 Win32 配置并保留生成头）：

```powershell
cmake --build build/native --config Release --target scene_texture_probe current_texture_lifetime_fixture
python tools/check_scene_texture_lifecycle.py --driver runtime/data/Drv/AsrD3DDrv.dll --probe build/native/Release/scene_texture_probe.exe --ddraw C:/Windows/SysWOW64/ddraw.dll --mode baseline
python tools/check_scene_texture_lifecycle.py --driver runtime/data/Drv/AsrD3DDrv.dll --probe build/native/Release/scene_texture_probe.exe --ddraw C:/Windows/SysWOW64/ddraw.dll --mode candidate
python tools/check_scene_texture_lifecycle.py --driver runtime/data/Drv/AsrD3DDrv.dll --probe build/native/Release/scene_texture_probe.exe --ddraw C:/Windows/SysWOW64/ddraw.dll --mode rollback
```

三种模式均预期退出码 `0`；可附加 `--report build/NEW.json` 记录完整命令、输入 SHA-256、系统 `ddraw.dll` 版本/哈希及输出。工具仅接受当前完整驱动摘要，不同显卡或兼容层环境下的结果可能存在差异。

## 场景与资源调用链（已验证）

在 REA/Ghidra 中对锁定 `MCAlpha.dll` 重新核对：

- `62fc0`：注册作业 → `630cb` 分配 `0x1738` 字节探索场景 → `68996` 载入 Field → 运行作业循环 → `6315b` 清理 → 析构作业。
- `68996 → 8a3f0 → 430d0 → 2a673`：同步地图加载链；`65f90` 负责读取 Field 及 FPB。
- `6aa2c`：依次释放事件、窗口、`World`、`Camera`、`Light` 等对象，并清空全局 `World`/`Camera` 指针。
- `2a673`：查询 `type = 8` 后台项；不存在则同步加载，已完成则取结果，未完成则等待。
- `32bbe`：后台资源线程；`type = 1` 读启动图片，`type = 3` 走 `29c9d`，未见该 worker 加载 `type = 8` 地图。
- 入队 `328dc`、删除 `3299f` 和查询 `32b3e` 均持有 mutex，但 worker 遍历未见同一锁；这是待继续验证的并发线索，尚未构成已确认的换区竞态。
- 60 帧历史与自由视角仅持有矩阵副本并以旧地址作身份键，未发现确定的跨场景旧指针解引用。

## 历史现场与当前版本的差异

仓库早期记录中的首次异常位于 `d3dim700`，对应旧版驱动 `SetTexture` 直接调用点 `7bb0` / 返回 `7bb6`；历史快照显示旧绑定内部字段损坏，但缺少释放历史且原始 dump 未留存。当前运行使用的是另一版本驱动，不能直接套用旧驱动地址，详见 [CRASH_ANALYSIS.md](CRASH_ANALYSIS.md) 与 [TEXTURE_LIFETIME_CANDIDATE.md](TEXTURE_LIFETIME_CANDIDATE.md)。

## 未决问题与本地证据

目前尚未抓到包含“具体切换 Field 对 → 清理/后台任务 → 首次异常栈”的真实崩溃现场，因此暂不引入换区冷却、全局解绑或吞异常方案。三模式探针报告、系统 `ddraw.dll` 哈希及完整 REA 导出均保存在忽略目录 `build/scene-transition-evidence/` 中。

本阶段 REA 证据 ID：

- 原生删除：`ev_1d4a76cf2b6519d15d70f9e357e09e3a3002d27625a9cc40d4189f7c63b0ae29`
- 原生绑定：`ev_7fc5328f56c18d47ce7789530c94df6fb886667c1dbc37091406767a2d751bad`
- 场景作业：`ev_957e6b89ab2027cb0707ea71bce855f34336b22c53e2d5687e6d49684a4d19f1`
- 场景清理：`ev_6440612b7a38a80381aa04f212ea9acfda7cad3cff2d60c4310dc96b51cd28a9`
- 地图获取：`ev_853908adb72024fceacb7e899f3047a567d5e8f35c77bdb56aa874f4875d0b18`
- 资源 worker：`ev_37ab928f44862a90a935f346acfdea74af305ee81c93e93256678e31d59254a6`

## 既有启动转储的离线续查：GUI 父节点类型越界

### 异常归属（已验证，不计作换区复现）

既有转储 `engine-27520-20162859.dmp`（SHA-256 `ad9d1520fbfa76fbac0c602529353bd8ac09635609d819d52b3232fe0c9797d0`）不含 `ExceptionStream`，从异常线程栈恢复的故障点为 `MCAlpha+1e94f` 读取 `0xbaf024`，返回链为 `38b6c → 38c38 → 38595 → 482a1 → 5ffbe → 5fbcc → 101f → 10ee`。

`5ff4b` 由 `5f7a7` 初始化调用，负责创建鼠标光标 GUI 节点并设置 `g_pMouseCursor`。因此该异常发生在**启动期光标节点构造**，而非 Field/地图切换。

### 根因：节点布局混用（已验证）

- `0b8df` 为全局根节点分配 `0x54` 字节，调用 `8990` 构造并存入 `MCAlpha+f220c`。
- `8990` 设置 `vtable = MCAlpha+bd604`、节点类型 `2`、`parent = 0`；这是一个通用节点，不含空间变换字段。
- `5ff4b` 将全局根节点作为 `48250` 的 `parent`，`384b0` 构造空间节点并经 `38c24` 更新变换。
- `38afb` 对任何非空 `parent` 都直接读取 `parent+0xf4`（位置）与 `+0x100/+0x104/+0x108`（缩放），未校验 `parent` 是否为空间节点。
- 在该转储中 `root = 0xbaef30`，`root + 0xf4` 恰好为故障地址 `0xbaf024`；快照 `MemoryInfo` 显示 `0xbaf000` 页在采集时为 `MEM_RESERVE` / `protect 0`。

这说明只要通用根节点毗邻未提交页，无需释放也会触发越界读，并非纹理 UAF。

### 离线指令重放与修正提案

`tools/replay_native_gui_parent.py` 在 Unicorn 中重放锁定引擎的 `38afb` 与 `1e940` 原始指令（两个虚通知以显式 `RET` 桩替代）。原始路径在 `1e94f` 读取 `0xbaf024` 处复现越界；修正提案仅在 `parent` 指向全局根节点（`vtable = bd604`、`type = 2`、`parent = 0`）时跳过不存在的父空间字段，保留子节点 `parent`、本地平移/缩放与两个原生虚通知；普通空间父节点和空父节点行为与原版完全一致。撤回模拟器内 6 字节分支后，原故障精确重现。

```powershell
$env:PYTHONPATH='runtime/dependencies;tools;tests'
python tools/audit_scene_crash_evidence.py --dump LOCAL_RETAINED_DUMP --engine runtime/data/MCAlpha.dll --report build/NEW-attribution.json
python tools/replay_native_gui_parent.py --sample runtime/data/MCAlpha.dll --report build/NEW-replay.json
python -m unittest test_inspect_minidump test_gui_parent_replay test_scene_crash_evidence
```

- `--mode baseline`：预期退出码 `1`（复现原越界）。
- `--mode proposal`：预期退出码 `0`。
- `--mode rollback`：预期退出码 `1`（精确恢复原行为）。
- 默认 `verify` 模式核验上述三者及普通父节点对照后返回 `0`。

报告固定标记 `scene_transition_verified=false` 和 `proposal_deployed=false`。31 项纯离线测试通过；通用 minidump 读取器同步新增了带严格边界校验的 `MemoryInfo` 查询。

离线续查 REA 证据 ID：

- 光标初始化：`ev_c6332711fa59921f7f2b0810d877be71c9efb3f375fa1f7699b6f72f9540ffa5`
- 空间基类构造：`ev_76c221ffc21aabc03d67b5f85cdfae9dff25b2becc2f6f2606bfb91e865c8ccc`
- 变换继承：`ev_65de3aceccdc5779d6a6619e3486638b2023f4c3679a3b22a21aae6467dc4a32`
- 通用根构造：`ev_2a21ba9cfdcd973719fd78b62d99980c71ef35565fac46fa2c08f4a85143b2f3`
- 全局根分配：`ev_c70960b0e19264530ef39ec00d45723e8e893b8ca187887c49edf612fbe7264e`

### 本地既有转储与日志检索

只读检查 `%LOCALAPPDATA%\CrashDumps` 中的 `MagnaCarta` 命名转储及系统 WER `ReportArchive`/`ReportQueue`，未发现新的目标转储；Application 事件日志按 `EventID = 1000`、`AppName = MagnaCarta.exe` 过滤（最多 30 条），仅返回历史 PID `79424` 的系统 `ddraw` 次生异常（与 [CRASH_ANALYSIS.md](CRASH_ANALYSIS.md) 一致）。受限于系统日志保留策略，这仅代表检索范围内无新转储，仍需实机换区现场来定位实际换区崩溃。
