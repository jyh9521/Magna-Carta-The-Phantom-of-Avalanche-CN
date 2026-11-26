# 高级显示首轮实现与证据

> [!NOTE]
> 2026-10-13 第二轮根据玩家反馈新增了 [宽屏 UI 画布](WIDE_UI_CANVAS_CANDIDATE.md)、[标题状态可见性](MENU_VISIBILITY_CANDIDATE.md) 与 [骨骼局部姿态插值](ANIMATION_60_RESEARCH.md)。下文首轮“无插值”描述为历史状态；第二轮仍仅含骨骼局部姿态插值，不包含世界位移、朝向与摄像机插值。

## 1. 第二轮玩家反馈修正（2026-10-13）

首轮 4K 渲染已获确认，同时暴露三项问题：宽屏扩展区色差与 UI 仍停留在旧边界、监控 60 FPS 但人物动作仍像 30 FPS、所有模式下标题按钮在启动/退出过渡期残留。

- **REA 静态证据**：UI 根渲染 `0x52008b34`（`ev_5b8d8ba1ab019c2b13a5c33f9ab30834896f42cf885427d66314b3cf1111479b`）按全局宽高居中变换；过渡色盒构造 `0x520579f3`（`ev_692178bb533aabebe47c643f3c8e17c9532ee563c788dc46a24a032683e2084a`）读取同一全局宽高。扩展全局虚拟画布可覆盖两侧区域，同时保留实体窗口原宽度（色差消除仍待实机复验）。完整 REA 记录位于 `build/display-feedback-evidence/rea-evidence.json`。
- **源锁与幂等边界**：三项补丁仅更新独立运行副本内的自有 DLL 与 launcher，不改动商业模块磁盘字节、资源、译文、存档或原入口。`Asura.dll` 新增全文件源锁 `f81e7c458d43b77210311499b39b9be2c4895e3a3b356d2e848b6e84210d2557`，配合入口/调用点/虚表/IAT 守卫；重复安装幂等，未知状态拒绝，回滚还原上一轮工具。

本轮交付基准、2160 行 4:3、16:9 宽屏 4K、60Hz 呈现与组合五个独立入口，验收与恢复见 [玩家验收指南](ADVANCED_DISPLAY_ACCEPTANCE.md)。

## 2. 源版本与 REA 发现

- 原版 `MCAlpha.dll`：`79e4c3d6af4afb2b75367a2b26fd8450ad25fa9f738612ea96809e312d33cb6f`
- 本轮汉化 `MCAlpha.dll`：`5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`
- 未更新 `AsrD3DDrv.dll`：`00d443327abf56c94f9f088515ab29be63bab9650771a5cacdcef20ab85eff29`

启动器先校验全文件摘要，内存安装时再核对映像、指令及重定位虚表槽，遇未知输入即中止。

- **已验证（REA / Ghidra 12.1.4）**：驱动构造器将虚表设为 `driver+0x1a5a8`；第 352 槽（RVA `0x1ab28`）为 `0x300085cd` 四 `double` 透视函数，将 FOV 转为弧度并传入 `1/aspect`，当 `this+0x58 == 0x1701` 时更新投影矩阵并提交 D3D；第 5 槽（RVA `0x1a5bc`）为 `UpdateFrame`（RVA `0x3262`）。完整证据保存在 `build/advanced-display-evidence/paused-rea-evidence.json`。
- **高置信推断（同 SHA PE 映射 / Capstone）**：`MCAlpha+0x1d4f1` 调用第 352 槽，四个 `double` 来自摄像机对象；此前在 RVA `0x1d4b5`（原 6 字节 `dd5a188b45fc`，即 `fstp double [edx+18]; mov eax, [ebp-4]`）将宽高比写入 `camera+0x18`。全场景裁剪消费者与 UI 比例尚未在实机全量验证。

## 3. 2160 行渲染与 16:9 真宽屏

- **4K 渲染**：仅将 DDrawCompat 渲染目标盒调整为 `3840×2160`（保持 4:3 时预测内部 `2880×2160`，16:9 宽屏预测 `3840×2160`），不修改桌面显示模式；实际尺寸以运行日志为准。
- **宽屏投影**：摄像机存储点 6 字节内存跳转将原 4:3 aspect 转为 16:9，保留其他比例、通用寄存器、EFLAGS 与原字段写入；驱动透视入口另设保底，仅对近似 4:3 且 `mode == projection` 的调用生效，不重复放大已是 16:9 的参数。FOV 与 Near/Far 不变，目标为保持垂直视野并扩展水平视野，驱动其他矩阵/正交入口原样透传。
- **已知边界**：全场景裁剪/遮挡、特殊镜头、菜单/HUD/字幕、视频比例与鼠标坐标在首轮尚未完整覆盖；2160 行渲染也不会将原始贴图或视频变为新高清素材。

## 4. 60Hz 呈现与逻辑计时

- **已验证（REA）**：对象计时器 `0x5200cdc4` 使用 `timeGetTime`，在 `elapsed + accumulator` 超过 `interval` 后累积真实耗时，单次最多执行 5 次固定回调（每次扣除 `interval`），已定位注册间隔均为 33 ms。为避免逻辑加速，不修改 33 ms 注册值，也不虚拟化系统时间。
- **呈现解耦**：仅将 RVA `0xce5c` 的等待分支 `77` 改为 `eb`，保留后续回调比较、消耗与速度倍率；RVA `0xcecc` 的调试 FPS 倒数对 0 ms 特殊返回 0 以防除零。驱动 `UpdateFrame` 返回后，通过 QPC 与高分辨率可等待定时器（[QueryPerformanceCounter](https://learn.microsoft.com/en-us/windows/win32/api/profileapi/nf-profileapi-queryperformancecounter)、[CreateWaitableTimerExW](https://learn.microsoft.com/en-us/windows/win32/api/synchapi/nf-synchapi-createwaitabletimerexw)）按约 16.67 ms 节奏限速，不使用全局 `timeBeginPeriod` 或替换 `Sleep`；暂停或长停顿后重置呈现 deadline。
- **遥测与夹具**：每 120 次 `UpdateFrame` 输出 `RENDER_PACING update_frame_hz`（反映驱动调用节奏而非 GPU 帧率）。1 分钟夹具模拟下，30Hz 绘制 1,800 次与 60Hz 绘制 3,600 次对应的 33 ms 逻辑回调均为 1,818 次。首轮未实现模型/摄像机插值，仅标记为“60Hz 呈现、原逻辑步长候选”。

## 5. 控制开关与离线验证

- `--display-profile` 显式选择五种模式，配置 SHA 须与模式严格匹配，且与 `TextureLifetime`、现代手柄实验互斥；`baseline` 与 `render4k` 不安装透视/计时补丁，进程退出即撤销内存改动，磁盘商业代码不变。
- `advanced_display_fixture` 通过自建 PE32 映像、虚表与调用桩验证摄像机宽高比、驱动投影/正交分流、返回值、等待分支、未知字节拒绝、33 ms 逻辑模型及真实 QPC 限速；Python 回归覆盖五模式哈希、入口守卫、`PrepareOnly`、失败恢复与存档保护。独立源码回滚与配置回滚结果记录在本轮 `VERIFICATION.txt`。
