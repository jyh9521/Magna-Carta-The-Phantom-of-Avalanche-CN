# 技术说明

> [!NOTE]
> 新增研究文档遵循 [研究与格式规范](docs/RESEARCH_STANDARD.md)；本页汇总项目各阶段的核心技术事实、版本身份、验证边界与专题文档入口。

## 1. 原版样本与现代 Windows 路线

### 原版样本证据

已取得安装样本、四张完整镜像、最小镜像及 1.04 补丁，安装文件均复制至隔离副本进行只读研究。

- 已验证：PE32 架构、DirectDraw/OpenGL 导入、FPB 结构与原样往返。
- 待进一步或分阶段验证：运行解码、字体映射、原生分辨率和计时机制（详见后续各专题记录）。
- 详细版本对比、差异清单与 `PixelFormat` 错误定位见 [样本调查](docs/SAMPLE_AUDIT.md)。
- 英文汉化项目 `Nejuf/magnacarta` 作为技术参考，其文件树提供了 `Drv` 驱动线索，但不替代本项目实机验证；`MC_PLAY` 依赖与存档路径均以原版样本为准。

### 现代 Windows 与无盘运行路线

- [正式路线](docs/MODERNIZATION_ROADMAP.md)：Windows 10/11 兼容目标、P0–P3 分期、模块分离与独立回滚。
- [静态调查](docs/RUNTIME_RESEARCH.md)：`MC_PLAY`、驱动、兼容层与上游来源版本。
- [运行验收](docs/RUNTIME_TESTING.md)：窗口、显示、无盘、输入、时序与媒体测试项。
- [场景资源分支调查](docs/SCENE_RESOURCE_BRANCHES.md)：场景切换资源队列的 `state`/`type` 分支、同步回退、worker 原始指令模拟边界及手动复现步骤（离线结果不直接声明崩溃根因或修复）。
- 通用记录：文件格式与未知字段见 [FILE_FORMATS.md](docs/FILE_FORMATS.md)，失败路径与踩坑见 [PITFALLS.md](docs/PITFALLS.md)，玩家可见限制见 [KNOWN_ISSUES.md](docs/KNOWN_ISSUES.md)。所有可执行补丁均锁定目标版本、原始哈希与预期字节，并保留回滚验证。

## 2. 运行隔离与显示/渲染演进

### 副本启动隔离

已实现进程级配置重定向（独立测试 8 项通过），两次限时采样确认隔离副本加载 Direct3D 驱动，原安装目录与注册表均保持原状。详见 [副本启动隔离](docs/RUNTIME_ISOLATION.md)。

### 图形兼容层排查与纹理生命周期

1. **DDrawCompat 试验**：针对模型闪烁与场景缺失建立单兼容层候选（[图形候选](docs/GRAPHICS_CANDIDATE.md)）。读档测试触发崩溃后撤回并恢复无层基线。
2. **D3D11（dgVoodoo2）试验**：独立试验（[D3D11 候选](docs/D3D11_CANDIDATE.md)）在读档时同样出现访问违规，撤回并恢复无层基线。
3. **转储分析与纹理解绑**：取得首次读档失败转储并恢复原始异常记录，定位到 `SetTexture` 调用（[转储分析](docs/CRASH_ANALYSIS.md)）。随后实现显式启用的删除前纹理解绑候选（[纹理生命周期候选](docs/TEXTURE_LIFETIME_CANDIDATE.md)），会话可正常退出，但模型与地形显示异常仍在。
4. **几何显示设备与未更新驱动对照**：HAL 设备路径对照（[GEOMETRY_DEVICE_TRIAL.md](docs/GEOMETRY_DEVICE_TRIAL.md)）未见改善；随后引入未更新驱动对照（[UNPATCHED_DRIVER_TRIAL.md](docs/UNPATCHED_DRIVER_TRIAL.md)），实机反馈当前场景画面正常且自然退出码 0，遂作为后续研究的可用显示基线。

### 无边框、焦点恢复与高分辨率缩放

- **无边框窗口与焦点保护**：基于未更新驱动建立 P1 独立无边框候选与窗口遥测（[BORDERLESS_UNPATCHED_TRIAL.md](docs/BORDERLESS_UNPATCHED_TRIAL.md)）。首次运行画面正常，但失焦后持续最小化；针对 `WM_KILLFOCUS` 最小化分支实现默认关闭的 IAT 候选（[FOCUS_GUARD_CANDIDATE.md](docs/FOCUS_GUARD_CANDIDATE.md)），随后结合 `AltTabFix` 对照完成切换验证（[ACTIVATION_CANDIDATE.md](docs/ACTIVATION_CANDIDATE.md)），实测连续切换四五次并正常退出。
- **渲染倍率与 1080p 输出**：先完成 2 倍整数渲染目标验证（[RENDER_SCALE_TRIAL.md](docs/RENDER_SCALE_TRIAL.md)，实测更清晰且退出码 0，31 个观察采样正常保存），再推进 1080 行渲染候选（[RENDER_1080_TRIAL.md](docs/RENDER_1080_TRIAL.md)，上游缩放预测 1440×1080，当前场景反馈正常且退出码 0）。

## 3. 字体、编码与文本/媒体管线

### 字库管线与中文探针

- **字库逆向**：通过 REA/Ghidra 定位实际字体读取、字宽计算、固定编码索引与位图读取，完成六套字库原样往返验证（[FONT_PIPELINE_RESEARCH.md](docs/FONT_PIPELINE_RESEARCH.md)）。
- **字形与文本探针**：先构建四槽中文诊断字形覆盖（[GLYPH_DISPLAY_PROBE.md](docs/GLYPH_DISPLAY_PROBE.md)），首轮截图在属性与装备武器名中确认 `이→中` 命中；随后定位武器名至 SGI ordinal 0 / ID 5，建立显式 `中文` 资源回写候选（[TEXT_DISPLAY_PROBE.md](docs/TEXT_DISPLAY_PROBE.md)），Status 截图确认完整 `中文` 显示且退出码 0。
- **系列术语与全量管线**：建立 SGI 结构化目录与固定版本术语审计（[SERIES_TERMS_AUDIT.md](docs/SERIES_TERMS_AUDIT.md)），并转入 [FULL_TRANSLATION_PIPELINE.md](docs/FULL_TRANSLATION_PIPELINE.md)（11,793 文件清点、3,992 结构字段、376 隔离字串候选及 BGR/TXRS 图片文字调查）。
- **私有原生编码与换行修正**：建立可复现私有字槽映射（[NATIVE_GLYPH_MAPPING.md](docs/NATIVE_GLYPH_MAPPING.md)）及版本锁定进程内文本框换行修正（[TEXT_LAYOUT_COMPATIBILITY.md](docs/TEXT_LAYOUT_COMPATIBILITY.md)，自建镜像夹具与 4,795 个私有码静态模型通过）。
- **灰度字形与高清切片**：原生 BGRA 字形覆盖与 18 字节保存地点完整链路见 [显示反馈修正](docs/UI_READABILITY_FIX.md)；256 像素切块、保留原槽的独立 4 倍纹理、UV 与回收桥接见 [高清字模与切片](docs/SCALED_FONT_COVERAGE.md)。

### 显示域与固定缓冲区约束

- **静态消费者核对**：SGI、ITM、ABI 均按数值 ID 查找，显示名与内部动作/对象标识分离。ITM 说明自记录 `+0xA8` 进入字库测量；ABI 菜单 `%20s - %2dTP` 中的 `20` 为最小宽度而非截断长度；ABI 原生读取 64 字节名称，提取器保留已核对的 60 字节范围与后续原字节。
- **缓冲区容量**：ITM 的 100 字节磁盘槽不等同于安全显示容量。`MCAlpha` `0x5206bbbb` 的双名称提示使用 132 字节局部缓冲区，原格式固定开销 52 字节，两个名称合计最多 79 字节（含末尾 NUL 后余量）；单名称提示另有 90/102 字节限制。回写时须同时校验格式模板与组合容量。
- **多显示域隔离**：`MCAlpha` 原生字库提示模板、`RT_DIALOG 101 / lang 1042`（UTF-16 对话框，1,498 字节、32 控件）与 `MessageBoxA` 系统 ANSI 诊断属于三个独立显示域，私有双字节字槽不得直接写入 ANSI 消息。`MCSetup` 属独立 GDI/系统消息域，`굴림` 为字体查找标识，不作普通文案翻译。
- **保护与视频组件**：`MCBeta` 属保护组件，光盘/驱动/序列号界面保持原样；`MOV/*.BMC` 使用 `BIKi` 魔数，`MOV.pak` 含 3 个连续 Bink 成员（长片尾含烧录署名文字）。开头 SOFTMAX Logo 按直接决定整段原样保留，`MOV/0023.BMC` 不进入补丁清单。

### 结构文本、媒体与无盘候选

- **结构文本**：当前目录 4,137 个字段全部提交源绑定目标（423 份非空 FPB 及 ABI、ITM、SGI、CHA 各一份），仅重写批准的名称与说明槽。
- **媒体与系统消息**：13 处原生字段按 1,898 字形映射编码/逆解码，`MCAlpha` 源大小与 SHA-256 锁定且可执行节逐字节比对（[MEDIA_LOCALIZATION.md](docs/MEDIA_LOCALIZATION.md)）。系统提示 Unicode 候选涵盖 9 字段 6 消息，通过默认关闭的版本锁定 `MessageBoxA` 导入适配实现（[SYSTEM_MESSAGES.md](docs/SYSTEM_MESSAGES.md)）。旧存档角色名与开发人员名单明确不处理，名单 PAK 整份保留原字节；完整增量包整合见 [LOCALE_PACKAGE.md](docs/LOCALE_PACKAGE.md)。
- **无盘启动候选**：5 字节源摘要锁定补丁、光驱检查模型、隔离入口及回滚见 [DISC_GATE.md](docs/DISC_GATE.md)（不挂载镜像，不修改保护驱动）。

## 4. 专项缺陷修复与功能增强（2026-10-19 ～ 2026-10-27）

### 标题版本标识与 ABI 边界（2026-10-27）

双行版本文字首版的 `pNumber != NULL` 现场与原生 ABI 边界修复见 [标题版本标识](docs/TITLE_VERSION_LABEL.md#标题初始化断言修复2026-10-27)，严格区分成功创建对象与成功返回对象指针，保留真正 `NULL` 失败路径与原生断言。

### 区域地图与呈现层（2026-10-25）

- **F9 区域地图**：只读世界快照、F9 三态循环、客户区全屏色键/透明度及 174/176 区域线稿投影见 [地图测试版](docs/MINIMAP_F9_TEST.md)（F8 保留原输入）。
- **呈现层修复**：地图现复用 `frame_overlay` 原生 backbuffer 合成，不再通过窗口 DC 绘制；指南针 FDI 0136 / BGR 0234 与虚拟 UI 高度的源码锁定证据见 [地图呈现修复](docs/MINIMAP_PRESENTATION_REPAIR.md)。

### 剧情字幕与最终画面层（2026-10-25）

全量 Field 音频审计、原黑幕上方字幕、真实音频生命周期、首次 F5 后缓冲提示、60 帧 CG 转场渲染历史隔离及验证边界见 [剧情画面层](docs/STORY_OVERLAY.md)。

### 战斗、伤害显示与连招辅助（2026-10-20 ～ 2026-10-25）

- **战斗菜单宽度断言（2026-10-20）**：资源变体选择与宽屏画布分离，两处源锁 `CMP` 改读原生物理宽度，原指令复现 Line 169 与验收边界见 [战斗菜单调查](docs/BATTLE_MENU_WIDTH_ASSERTION.md)。
- **伤害数字投影与绘制链（2026-10-23）**：实际角色头部类别、模型屏幕位置、原生数字资源、透视 UI 根相机、ASURA 队列与 D3D7 XYZ 提交均纳入离线回放，见 [玩家反馈调查](docs/PLAYER_FEEDBACK_20261023.md) 与 [伤害投影修正](docs/DAMAGE_PROJECTION_REPAIR.md)。
- **技能镜头与独立数字子节点（2026-10-25）**：复现画外弹字隐藏但数字子节点仍绘制的缺陷，通过守卫虚表项同步隐藏与恢复；八角色普通攻击/F10/F11、各级后继、相机及双目标边界见 [完整伤害显示链](docs/COMBAT_DAMAGE_CHAINS.md)。
- **60Hz 战斗输入边沿（2026-10-23）**：修复消息泵与固定逻辑分离导致的短按丢失，记录原生调用链与边沿缓存（[连击输入修正](docs/COMBO_INPUT_EDGE_REPAIR.md)），并撤回关闭攻击者插值的旧候选。
- **一次性连招辅助原生结算（2026-10-23）**：`0x24` 决定按键接受窗、`0x25` 决定精准结算窗，记录三击不等于精准三击；生产辅助读取二者并在 actor/action 或 tick/count 回退时取消请求，详见 [辅助判定链修正](docs/COMBO_ASSIST_CHAIN_REPAIR.md)。
- **战斗手柄输入链（2026-10-23）**：真实 FDI/BGR 控件、原生键鼠分发、场景结果字段与上下文路由见 [战斗手柄输入链修正](docs/BATTLE_GAMEPAD_CHAIN_REPAIR.md)。

### 通用碰撞、音效与控制开关（2026-10-23 ～ 2026-10-24）

- **声音后端与随机遇敌（2026-10-23）**：现场声道饱和、原生 3D 池预算、DS3D7 软件首选、精确后备与 EBP 调用桥见 [声音后端候选](docs/AUDIO_PROVIDER_POLICY.md)。Asura 两条基础 renderer 的直接绝对骨骼调用与 `MCAlpha` 派生实现统一接入显示相位；F5 仅包围随机遇敌判定，不影响剧情战斗，详见 [发布功能调整](docs/RELEASE_CONTROLS_2026-10-23.md)。
- **贴墙与连招声音观察（2026-10-24）**：记录水之迷宫中央建筑吸入、贴墙/物体接触软锁及全角色 F10/F11 后段语音与打击音效同时缺失现象，在原生碰撞返回与采样音效启动处增加默认关闭的只读观察，见 [调查记录](docs/MOVEMENT_COMBAT_AUDIO_INVESTIGATION.md)。
- **通用碰撞提交与局部分离候选（2026-10-24）**：在原生 65699 物理之后补充路径验证，保留原生八点偏移与 15 单位抬升约定，阻止新增穿入并尝试 16 单位内水平分离；仅在探索玩家上可选启用，不按地图坐标特判（[通用碰撞候选](docs/COLLISION_GUARD.md)）。

### 对话、UI 与图片修复（2026-10-19 ～ 2026-10-23）

- **对话点击补全与提示标点（2026-10-19）**：原生事件、渐显与满框阶段、虚表守卫和离线回放见 [对话点击补全](docs/DIALOGUE_REVEAL.md)；全量标点审计、固定映射增量构建与图片旧排版复现见 [提示文本修正](docs/TEXT_DIALOGUE_REPAIR.md)（商业模块代码节保持原字节，对话功能仅安装进程内钩子）。
- **真实对白与原声收尾（2026-10-23）**：新增只读 Field→FPB→SVD 绑定、静音真实 Miles 播放、编译后守卫集成与原生对白→opcode 1 等待→转场请求回放，现有守卫在真实声音上通过（[真实对白链路](docs/DIALOGUE_REAL_CHAIN.md)）。
- **启动 GUI 越界修正（2026-10-19）**：精确类型守卫、生产桥接离线回放与入口事务见 [GUI 父节点守卫](docs/GUI_PARENT_GUARD.md)。
- **原生 Loading 提前呈现（2026-10-19）**：FDI 204 / BGR 354–356、退出门控、正常绘制前置位与精确 CALL 守卫见 [原生 Loading 提前呈现](docs/NATIVE_LOADING_PRESENTATION.md)。
- **图片容器与拼接标题（2026-10-20）**：显式旧字清理绕过擦除策略、五组跨块标题、透明圆角、渐变/名牌/计数图标保护及全量审计边界见 [图片结构修复](docs/IMAGE_INTEGRITY_REPAIR.md)。

## 5. 编译式桌面入口与配置路径

### v1.0 桌面入口与紧凑配置

- `src/desktop/Entry.cs` 分别编译配置与游戏 WinExe（早期轻量包装各 8,192 字节，读取 EXE 所在目录而非调用端工作目录，无控制台窗口，异步写入日志避免管道阻塞）。
- `--verify-only` 在配置入口映射为 WPF `-SelfTest`，在游戏入口映射为 `-VerifyOnly`，两条路径均不启动商业游戏。配置窗口尺寸由 1040×850 收紧为 790×670 DIP。
- 共享目录部署工具 `tools/deploy_desktop_entries.py` 按文件保存原字节与前后摘要，支持独立副本核验后回滚，不触碰存档与配置。

### 用户数据路径与原生缓存边界

- 安装根目录经完整路径规范化、去除末尾分隔符、Invariant 大写后计算 UTF-8 SHA-256，取前 16 位小写十六进制作为安装标识，用户数据根位于 `%LOCALAPPDATA%\MagnaCarta\Installations\<id>`。
- 原生 overlay 启动器保持游戏与模块指纹守卫，profile/log 除原有 cache 布局外仅允许当前 `LOCALAPPDATA` 下项目专属路径及固定文件名，canonical 校验拒绝路径穿越。

### 编译式桌面入口（Revision 4）与根目录配置

- 配置、启动与覆盖校验已全面迁入 `src/desktop/` C# 实现，结构化语言资源在打包时内嵌，详见 [编译式桌面入口](docs/COMPILED_DESKTOP_RELEASE.md)。
- **根目录配置**：revision 4 中 `Settings.PathFor` 指向安装根目录 `enhancements.json`；`Settings.Initialize` 优先保留根目录配置，缺失时依次从旧用户设置和旧 `config/` 目录导入（保留来源原文件）。
- **按需 UAC 提权**：`Elevation` 在写入前探测目录创建权与现有文件写入权，被拒绝时通过 `runas` 重启同一编译式入口，父进程不占用子进程日志或互斥锁；`asInvoker` 清单禁用隐式 VirtualStore，UAC 取消返回退出码 `1223`，已提权实例不会递归重启。受限 ACL 回归与 UAC 人工验收分别记录于 [编译式桌面入口](docs/COMPILED_DESKTOP_RELEASE.md)。
