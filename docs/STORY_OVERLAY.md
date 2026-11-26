# 剧情语音字幕、首次 F5 提示与 CG 转场历史

## 资源范围与译文校验（已验证）

全量扫描 597 份 Field 文件：565 份按受支持原生前缀与事件尾精确解析至 EOF；其余 32 份为旧版、截断或不匹配格式，已逐件记录拒绝原因与摘要，并额外逐 DWORD 检查 `603`/`604` 标记，未发现额外独立音频调用，原文件内容保持不变。

- 原生 `603` 音频路径：`7ae06 → 49720 → 49864 → 5a69 → AIL_start_3D_sample`。
- 67 处调用共引用 48 个 SED 音频：其中 21 个为有语义语音，对应 52 条字幕；其余 27 个为音效、非词语发声或静音。
- 普通 `700`/`704` 对白另生成 2,374 条有语音对白绑定，仅在原对白框或对白根节点明确隐藏时启用字幕后备。全屏黑幕本身不代表对白被遮挡——原生对白可能绘制在黑幕之上，此时保留原框并禁止重复字幕。
- `701`/`705` 构造的对话框语音参数为 `-1`；`702`/`703` 为选择框，不视作独立语音。

字幕数据位于 `locales/zh-CN/story-captions.json`，由通用工具 `tools/build_story_captions.py` 编译与审计。每项记录包含音频 SHA-256、总时长、韩文核对文本、中文译文、分段毫秒与状态：

- 既有译文按 FPB 来源直接复用；新增结尾旁白沿用既定人物、家族与组织术语，完整覆盖结尾 `473` 至 `479`（其中 `476` 对应克罗伊斯自治权）。
- 对低音量语音另行执行增益归一化与关闭 VAD 的复核，补全了普通 VAD 漏检的 `193`、`470`、`471`，并与同场 FPB 原句交叉核对；噪声中误识别的“字幕设置”“感谢观看”等高无语音概率文本一律剔除。
- 生成器拒绝缺词、空译文、重复资源、越界/重叠时间以及原音频摘要漂移，不重编码或改写任何原音频、黑幕、剧情事件与游戏资源。

## 音频时钟与生命周期（已验证）

- **独立 SED 语音**：挂钩实际 Miles 3D `start`/`stop`/`end`/`release` 入口记录播放时钟，不按渲染帧累计，也不将游戏暂停标志误判为语音暂停。真实 `stop` 冻结计时，真实 `start` 归零换代，`end`/`release` 立即清除；状态返回 `8` 或 `2` 时结合 `stop` 记录区分暂停与自然播放结束。
- **帧级一致性核对**：每帧同时核验当前 Field 帧号、场景、事件槽、完整参数指纹、声音对象、通道句柄与播放状态。发生跳过、事件释放、音频结束、通道复用、场景销毁或切至其他场景类型时，立即清除旧字幕。
- **普通对白后备**：读取实际 SVD 流身份与 Miles 毫秒位置，原框可见时不重复绘制；`$n` 仅在字幕显示副本中转为换行，不改写 FPB 原数据。因 Miles 流暂停同样返回状态 `2`，额外观察 `AIL_pause_stream` 入口以冻结并恢复剩余超时，避免长暂停期间被误判结束。

离线夹具覆盖暂停长等、重新开始、跳过、切场、空白间隙、句柄复用、销毁与原框/遮幕后备；另以受支持原 Miles 和原 SVD 静音回放验证暂停时流游标冻结与超时等待逻辑（仅映射受控原生方法，不执行游戏入口）。

## 最终画面顺序与 F5 提示（已验证）

早期 F5 提示使用外部 Layered 窗口，首次入场依赖包装层窗口合成注册。新路径改为在引擎 `c20c` 原生 `present` 之前，直接向受支持驱动的既有后缓冲提交 DIB 像素：

- 不创建外部提示窗口，不向窗口 DC 绘字，无需 `Alt+Tab`，不增加额外 `present`。
- 焦点判断取原驱动实际呈现的 `HWND` 及其根窗口，兼容渲染子窗口。
- 原驱动 `BackOut`（`3155`）会先对活动 D3D 场景调用 `EndScene`；新路径保留该顺序，在同一次 `EndScene` 之后、同一次 `present` 之前提交字幕与 F5 像素。无面板时直接走原生路径，表面丢失不循环重试，失焦不绘制。
- 字形仅绘入自有内存 DIB，后缓冲 DC 仅接收 `StretchDIBits` 并配对释放，同时保存/恢复 FPU/SIMD 状态与 `LastError`。

冷启动首帧、活动 D3D 场景、原黑幕之上、焦点切换、表面丢失、原生 `present` 次数与全映像字节回滚均已由离线夹具验证。

## CG 转场插帧历史隔离（已验证）

旧版 60 帧插帧以模型、动作、骨骼缓冲和逻辑时钟为身份键。切换新场景或 CG 时若复用了这些对象，旧世界坐标与根骨骼高度会被沿用为插值起点，产生跨场重放旧位置的瞬间跳变。

新实现引入真实的 Field `draw`/销毁边界，在场景、Field 编号或场景模式变化时清空旧渲染历史，保留原逻辑时钟与 60 帧呈现；同时核对原生镜头命令 `500`/`501`，在单帧切镜与立即模式切换时清理历史，持续镜头运动与同命令后续更新则不重复清理。

离线夹具在相同模型、动作、骨骼分配与逻辑 tick 条件下复现了跨场重放旧位置的问题（基线退出码 `1`）；加入边界后躯干与部件 XYZ 高度立即采用新场景值、帧间稳定且原矩阵精确恢复（退出码 `0`）。原有剧情位移与碰撞保护所有权隔离保持不变，不降帧、不做地图坐标特判、不强制贴地。

## 重建、测试与撤回

```powershell
python tools/build_story_captions.py --catalog locales/zh-CN/story-captions.json --source runtime/data --output build/native/story_caption_data.h --report build/story-overlay-evidence/full-audit.json
cmake --build build/native --config Release --target workspace_profile frame_overlay_fixture story_captions_fixture sample_clock_fixture rigid_motion_fixture dialogue_voice_chain_fixture
python -m unittest discover -s tests -p test_story_captions.py -v
```

- CMake 支持通过 `STORY_CAPTION_CATALOG` 指定其他 locale 目录数据，通过 `STORY_CAPTION_SOURCE_ROOT` 指定原资源目录；字体族由 locale 数据提供。不得将自有 Miles 桩 DLL 放入游戏目录或测试包。
- 统一模块更新沿用摘要守卫事务，回滚可还原原 12 模块及清单，保留游戏数据、存档和设置。
- 完整测试包显式通过构建器 `--frame-rate 60` 指定 60 帧，不导出本机个人配置，也不改动通用构建器默认的 30 帧。

## 回归修正：原生对白与黑幕重复显示

此前将 4 个遮幕槽位的不透明度 `>= 95` 直接当作对白不可见依据，导致黑幕上可见的原生对白与后备字幕同时出现。现已删除该推断，仅在原对白框或对白根节点真正隐藏时启用后备字幕；独立 `603` 语音字幕及暂停/跳过/切场逻辑不变。夹具覆盖全部 4 槽位、`0`/`94`/`95`/`100` 不透明度及隐藏到可见的即时切换。

## 全语音尾句与全路径仲裁复核

- **尾句补全与切片校正**：`472` 原音时长 `7.105` 秒，在 `4.38–6.56` 秒仍有“아니, 부를 수 없었다.”（`FPB0233/tag4` 已有完整两段译文）。此前仅截取了前半句，现已补齐后半句并持续至段末。全部 48 个 SED 重新解码并结合原 PCM 活动、完整已有译文与无 VAD 材料交叉核对：21 段语义语音共形成 52 条字幕，8 条既有 FPB 引用逐一核对完整词句，另校正 16 段切片起点/终点。生成器拒绝删除任一句、截断已复核尾段或偏离既有完整译文。
- **普通对白与音频全量审计**：`tools/audit_story_caption_coverage.py` 逐条校验 2,374 条 `700`/`704` 绑定的完整译文与已安装 FPB 全部字节（含 44 处 `$n` 换行）以及 1,660 个字形映射一致性；2,297 个不同 SVD 原音完整载荷均离线解码通过且摘要匹配。
- **全局显隐仲裁**：已解析脚本含 `700` 共 2,706 处、`701` 共 107 处、`704` 共 23 处，24 个 Field 同时存在 `603` 与原生对白路径。全局仲裁先检查所有活动的原生 `700`/`701`/`704`/`705` 及选择框（Choice 问题位于 `GUI+1a4`、question 子框在 `+1dc`，原生构造/分发见 `MCAlpha` RVA `78209`/`78634`/`78eb6`/`7906e`/`79226`/`79498`/`5dbe0`，选择框 vtable `c04e8`），再决定是否显示独立语音或隐藏对白后备。可见的原生框与选择框始终优先。
- **矩阵回放覆盖**：自有回放覆盖全部 2,374 条普通对白、两种 vtable、`phase 2–4`、四遮幕槽/四透明度、框/根/GUI 显隐与完整显示文本，共 109,204 项；独立语音逐条验证每条字幕起点、中点、末点及暂停/跳过/换帧/换场/释放/结束。

```powershell
python tools/audit_story_caption_coverage.py --catalog locales/zh-CN/story-captions.json --source runtime/data --baseline dist/MagnaCarta-clean-game-subtitle-dedup-test-20261025.zip --report build/story-coverage.json --decode --fixtures build/story-fixtures
build/native/Release/story_captions_fixture.exe --matrix build/story-fixtures/ordinary.bin
build/native/Release/story_captions_fixture.exe --voice-matrix build/story-fixtures/standalone.bin
```

> [!NOTE]
> 离线解码需外部 `ffmpeg`；报告记录解码器摘要、每个原音与 PCM 摘要及完整解码结果。复核元数据属于完整文本约束，普通构建不应从当前切片自动重置。
