# 技术陷阱与踩坑记录

> [!NOTE]
> 新增失败路径遵循 [RESEARCH_STANDARD.md](RESEARCH_STANDARD.md)；本文按主题整理项目开发全周期的真实踩坑教训，避免同类假阳性与回归重复出现。

## 1. 桌面封装、权限与构建环境

- **干净源码检出与本机验证分离（2026-10-26）**：旧测试曾隐式打开被忽略目录中的 `MCAlpha.dll` 或假设原生夹具已预构建；缺失商业/预构建输入应显式跳过而非报错，依赖统一收敛至 `tools/requirements-dev.txt`，GitHub Release 状态以远端实际对象为准（详见 [BUILDING.md](../BUILDING.md)）。
- **包外基础库与完整载荷审计（2026-10-26）**：旧审计把包内缺失输入回退到 `source_files`，导致缺少 `Asura.dll` 等 9 项基础库仍误报通过；且旧安装存在 297 项原版差异/缺失。现所有固定运行依赖与兼容资源均实际打入统一包，`CheckInstalled` 同步校验 `overlay.files` 与 `runtime.data`。最小硬链接回滚视图恢复时必须以新文件原子替换，不可原地写穿正常修改副本（[COMPILED_DESKTOP_RELEASE.md](COMPILED_DESKTOP_RELEASE.md)）。
- **受保护目录写入与按需 UAC（2026-10-25 ～ 2026-10-26）**：现有 `DDrawCompat-MagnaCarta.ini` 可写不代表父目录允许创建临时文件（会抛 `UnauthorizedAccessException`），需对权限拒绝路径提供受锁原位写兜底；而当 INI 本身无写权限时，仅靠迁移用户 JSON 也无法绕过，须由桌面 revision 4 根目录设置 + 按需 UAC 处理（绝不修改生产目录 ACL；Windows ACL 测试夹具须明确指定 `Access` 避免请求 `SeSecurityPrivilege`）。
- **编译式配置器自检**：离屏 `Measure`/`Arrange` 不自动触发 `Window.Loaded`（自检须显式覆盖），`ContentRoot` 是 `StackPanel` 而非 `Grid`；桌面集成测试因共享全局原生空闲锁须串行运行。
- **清理脚本保护运行清单入口（2026-10-19）**：清理旧脚本不得仅按 `.cmd`/`.ps1` 通配删除，必须排除 `runtime.json` 中 `data`/`files` 引用的当前入口；删除 `build/` 前须先检查并解除指向共享目录的目录联接。
- **共享启动器日志复用（2026-10-14）**：`workspace_launcher` 拒绝已存在的 `profile.log`，而旧 `--verify-only` 在该检查前返回导致假阳性；共享入口现于互斥锁内仅在真实启动前移除单份旧日志，并把 `--verify-only` 移至全部无副作用预检之后（平铺覆盖版同样校验原安装路径关系）。
- **发布归档双端一致（2026-10-23）**：归档手柄/自由视角快捷方式时，须同时从载荷与 `runtime.json.files` 移除，避免回读不一致。
- **文本模式生成头文件换行符**：Windows 文本模式写出 C++ 头文件会把 `LF` 转 `CRLF` 导致内存摘要与落盘摘要不符，生成器须以二进制明确写出 ASCII 字节。

## 2. 逆向、ABI、渲染与显示兼容

- **标题版本回调与非理想 ABI（2026-10-27）**：首版双行文字将首个指针缓存在 `ESI`，跨第二次原生构造被清零触发 `MCTitle.cpp:282 pNumber != NULL`；V2 钩子保护 `EBX/ESI/EDI` 并通过 900 次寄存器干扰回放，同时拒绝 `TITLE_VERSION_V1`（[TITLE_VERSION_LABEL.md](TITLE_VERSION_LABEL.md#标题初始化断言修复2026-10-27)）。
- **原生回调后缓存指针与寄存器分配（2026-10-23）**：继续游戏完整转储暴露对白钩子跨回调缓存 `ESI=0`；仅拆 `noinline` 仍可能由编译器把对象放进 `ESI` 造成静默跳过清理，须同时用 `volatile` 栈槽与独立后置函数并核验生成 x86 代码（[CONTINUE_GAME_EXCEPTION.md](CONTINUE_GAME_EXCEPTION.md)）。
- **DLL 映像不是单一 `VirtualQuery` 区域（2026-10-19）**：真实 PE 头、代码与数据节分属不同内存区，单块 `VirtualAlloc` 夹具会掩盖退出码 `125` 拦截，须逐段查询并增加 `DONT_RESOLVE_DLL_REFERENCES` 真实映射回归（[DIALOGUE_REVEAL.md](DIALOGUE_REVEAL.md)）。
- **宽屏 `f1b48` 共享存储与战斗菜单断言（2026-10-13 ～ 2026-10-20）**：`f1b40` 为 `ASRCreateInfo` 首址，`f1b48` 同时承担物理显示宽、UI 画布宽及战斗菜单资源选择（仅认 640/800，扩为 853/1067 触发 Line 169 断言），须为 `CreateAsura` 与战斗菜单两处 `CMP` 分别保留原生宽度（[BATTLE_MENU_WIDTH_ASSERTION.md](BATTLE_MENU_WIDTH_ASSERTION.md)）。
- **窗口化放大客户区与后台面尺寸（2026-10-19）**：在设备初始化前放大窗口会令驱动按 `GetClientRect` 分配大后台面而引擎仅绘逻辑区（缩在左上角），须拦截后台面创建点返回逻辑尺寸；且 `PrintWindow` 对 DirectDraw 可能返回空白图，不可当画面证据（[CONFIGURATION_MATERIAL.md](CONFIGURATION_MATERIAL.md)）。
- **DDrawCompat 窗口 DC 与隐藏窗口缓存（2026-10-23 ～ 2026-10-25）**：地图 `WM_PAINT` 窗口 DC 易入虚拟屏幕路径造成左上角残影，已改由 `EndScene` 后原生 backbuffer 按 `map → caption → notice` 合成（[MINIMAP_PRESENTATION_REPAIR.md](MINIMAP_PRESENTATION_REPAIR.md)）；DDrawCompat 0.7.1 仅缓存已登记可见窗口的 `UpdateLayeredWindow` 位图，隐藏期上传会被跳过。
- **标题坐标、4K 纹理重采样与按钮颜色（2026-10-13 ～ 2026-10-14）**：标题装饰图块独立加载坐标（[WIDE_TITLE_LAYOUT.md](WIDE_TITLE_LAYOUT.md)）；2048 纹理走质量 1 路径会被重采样至 256（[TITLE_BACKGROUND_4K.md](TITLE_BACKGROUND_4K.md)）；BGR `0x102` 按钮变色取决于队列 RGBA 状态而非 `ASRRegRender` 第 8 参（[TITLE_STYLE.md](TITLE_STYLE.md)）。
- **原生 Loading 与通用 GUI 根节点（2026-10-19）**：FDI 204 含 3 张图，清理前独立 Present 会导致旧场景回闪，改为正常绘制前置位 `scene+1730`（[NATIVE_LOADING_PRESENTATION.md](NATIVE_LOADING_PRESENTATION.md)）；通用 GUI 根节点仅 `0x54` 字节，不能当作含 `+f4/+100` 的空间父节点（[GUI_PARENT_GUARD.md](GUI_PARENT_GUARD.md)）。
- **绑定纹理 COM 引用与渲染标记退出码**：真实 Windows D3D7 绑定会 `AddRef`（1→2），原生 Bind/Delete 200 轮无 UAF，不能将“仍绑定”直接判为崩溃（[SCENE_TRANSITION_INVESTIGATION.md](SCENE_TRANSITION_INVESTIGATION.md)）；离屏探针 stdout 打印 `PASS` 后进程仍可能 `0xc0000409` 异常退出，须以最终退出码为准（[GRAPHICS_CANDIDATE.md](GRAPHICS_CANDIDATE.md)）。
- **高清字模 C 方案与输出门控（2026-10-20）**：D3D 驱动 `TexImage2D` 存在独立通道顺序，须用彩色 32 位 BGRA 读回验证；门控须区分内部逻辑 800×600 与兼容层输出 2880×1800（[SCALED_FONT_COVERAGE.md](SCALED_FONT_COVERAGE.md)）。
- **黑幕不透明度与对白遮挡**：全不透明幕布可能绘于原生对白框之后，不能单靠不透明度推定需叠字，须核对显式隐藏状态。

## 3. 60Hz 动作、战斗、音频与碰撞

- **60Hz 骨骼、队列世界与相机采样陷阱**：
  - 骨骼夹具不可依赖 `Sleep(17)` 命中半帧，应在测试宏下注入确定性时钟。
  - 近刚体容差允许的轻微缩放/剪切不可用纯四元数重建（丢缩放，[MOTION_STRETCH_REPAIR.md](MOTION_STRETCH_REPAIR.md)）或用转置替代逆矩阵（[MOTION_INVERSE_REPAIR.md](MOTION_INVERSE_REPAIR.md)）。
  - 过渡历史容量 128 须回收过期阶段条目（[MOTION_HISTORY_CAPACITY.md](MOTION_HISTORY_CAPACITY.md)）；资源地址变化不等同骨架拓扑变化（[MOTION_ACTION_CONTINUITY.md](MOTION_ACTION_CONTINUITY.md)）；固定动画帧号跨逻辑 tick 仍可过渡（[MOTION_HELD_FRAME_TRANSITION.md](MOTION_HELD_FRAME_TRANSITION.md)）。
  - 非空父矩阵仍是队列世界变换而非含相机矩阵（[MOTION_QUEUED_WORLD_REPAIR.md](MOTION_QUEUED_WORLD_REPAIR.md)）；同一相机指针存在临时投影与最终场景两类调用，仅最终场景可写入历史（[CAMERA_SCENE_SAMPLE_REPAIR.md](CAMERA_SCENE_SAMPLE_REPAIR.md)）；限帧须沿固定 60Hz 纪元递增并带分数 tick（[FRAME_PACING_DEADLINE.md](FRAME_PACING_DEADLINE.md)）。
  - 蒙皮（`3b0c0`）与刚性（`3d12f`）渲染器分离（[RIGID_MOTION_PHASE.md](RIGID_MOTION_PHASE.md)），带缩放/反射的模型世界矩阵需单独放行（[AFFINE_MODEL_WORLD_REPAIR.md](AFFINE_MODEL_WORLD_REPAIR.md)），Asura 基础 renderer 直接调用同样须接入（[RELEASE_CONTROLS_2026-10-23.md](RELEASE_CONTROLS_2026-10-23.md)）。
- **60Hz 战斗输入与连招辅助陷阱（2026-10-23）**：
  - 60Hz 额外消息泵会在两次 33 ms 逻辑轮询之间吞掉短按释放，须缓存 `GetMessageA` 按下沿；战斗场景真实虚表为 `c1960` 而非 `c195c`（[COMBO_INPUT_EDGE_REPAIR.md](COMBO_INPUT_EDGE_REPAIR.md)）。
  - 失败按键也可能递增连击计数，不能仅看 `count=3` 判成功（[COMBO_ASSIST_CHAIN_REPAIR.md](COMBO_ASSIST_CHAIN_REPAIR.md)）；暴走模式使用 `0/3/6` 节奏（`0/2/4` 因有符号计数器 `-1→0` 漏发按下事件，[RAGE_COMBO_ASSIST.md](RAGE_COMBO_ASSIST.md)）。
- **伤害数字投影与绘制链陷阱（2026-10-23 ～ 2026-10-25）**：
  - D3D 驱动未实现光栅位置查询，返回成功但输出未赋值；UI 根相机 `8B34` 为透视（FOV `34.51588°`）而非正交；`FVF=0x1e2` 为未变换 XYZ。
  - 隐藏模型跳过 `47416` 导致读旧缓存；画外弹字 `Hide(-1)` 未同步隐藏数字子节点；普通攻击与部分 F11 伤害来自战斗模型 `kind 9` 命中帧而非 `EFS 800`；角色夹具须用原生 `59BD2` 构造器（[DAMAGE_PROJECTION_REPAIR.md](DAMAGE_PROJECTION_REPAIR.md)、[COMBAT_DAMAGE_CHAINS.md](COMBAT_DAMAGE_CHAINS.md)）。
- **Miles 音频、长对白与声道池（2026-10-23 ～ 2026-10-25）**：
  - SVD 多数为 56 字节 compact 头，不可统一按 108 字节裁切（[DIALOGUE_REAL_CHAIN.md](DIALOGUE_REAL_CHAIN.md)）。
  - 声道池受 3D 后端报告上限约束（不可盲改数组常量，[AUDIO_PROVIDER_POLICY.md](AUDIO_PROVIDER_POLICY.md)）；本机离线夹具遇 DirectSound COM 异常时通过 `AIL_set_preference(15, 1)` 与 WinMM 边界隔离测试环境。
- **碰撞、楼梯与地图状态（2026-10-19 ～ 2026-10-25）**：
  - `65699` 物理含升降探测，且 `8a6a4` 点查询会改写 BSP 树 `+14` 起 28 字节临时状态，须保存恢复（[COLLISION_GUARD.md](COLLISION_GUARD.md)）；`0757` 楼梯事件有完整解锁 `8`，问题在 `202` 丢弃插值 Z（[STAIRWELL_RETURN_HEIGHT.md](STAIRWELL_RETURN_HEIGHT.md)）。
  - 宝箱是否在链表或 `+d4` 禁用不能代表未领取，须查全局开关（状态 `4` 为缺钥匙而非已领）；出口须同时匹配 Field、WRD 与玩家 `actor+328`（[MAP_POINTS_RESEARCH.md](MAP_POINTS_RESEARCH.md)、[MAP_EXIT_POINTS.md](MAP_EXIT_POINTS.md)）。

## 4. 文本、字体、图片与手柄输入

- **格式与编码陷阱**：183 个 4 字节零值 FPB 为合法空表；InstallShield `DATA1.CAB` 非标准 MS CAB；CP932 终端打印韩文会报 `UnicodeEncodeError`（报告一律写 UTF-8）；`pycdlib 1.14.0` 拒绝最小镜像字节序差异；不同批次私有字槽映射严禁混用；固定字段扩长遇非零尾部数据须拒绝；`MCAlpha` 字体绘制把 `CA..FF` 当双字节而文本框步长函数仅把 `A4..C9` 当双字节（[NATIVE_GLYPH_MAPPING.md](NATIVE_GLYPH_MAPPING.md)）；`신기` 须区分武器“神器”与普通形容词（[TRANSLATING.md](../TRANSLATING.md)）。
- **图片与字体对齐陷阱**：显式 `erase_rects_xyxy` 曾绕过 `erase_mode` 破坏透明圆角，且只读 CD 图片须保留属性替换（[IMAGE_INTEGRITY_REPAIR.md](IMAGE_INTEGRITY_REPAIR.md)）；已汉化图片微调文字不可重复套用原图清理框以防擦掉邻接标签；768 拼图填充不等同 640 可见域，翻页图 128 存储宽不等同 91 可见宽，字幕须全字符集共用字号与基线（[UI_READABILITY_FIX.md](UI_READABILITY_FIX.md)、[UI_ALIGNMENT_FIX.md](UI_ALIGNMENT_FIX.md)）。
- **手柄与 Alt+Tab 陷阱**：`Alt+Tab` 切回窗口不等同鼠标点击恢复（`INPUT-01`）；非活动 GUI 子节点不遮蔽父按钮，活动无 listener 子节点仍消费输入（[GAMEPAD_INACTIVE_CHILDREN.md](GAMEPAD_INACTIVE_CHILDREN.md)）；虚拟光标写入须与真实 OS `GetCursorPos` 基线分离（[GAMEPAD_CURSOR_OWNERSHIP.md](GAMEPAD_CURSOR_OWNERSHIP.md)、[GAMEPAD_PHYSICAL_POLL.md](GAMEPAD_PHYSICAL_POLL.md)）；鼠标空闲（`0`）与释放（`-1`）及左右键断连取消须分别处理（[GAMEPAD_DISCONNECT_CONFIRM.md](GAMEPAD_DISCONNECT_CONFIRM.md)、[GAMEPAD_CANCEL_RELEASE.md](GAMEPAD_CANCEL_RELEASE.md)）；`be374+18` 是位置准备而非实际绘制槽 `+c/48774`（[GAMEPAD_CURSOR_RENDER_BOUNDARY.md](GAMEPAD_CURSOR_RENDER_BOUNDARY.md)）；战斗菜单控件命中来自 BGR 包装 `count×16` 矩形表而非图片宽高（[BATTLE_GAMEPAD_CHAIN_REPAIR.md](BATTLE_GAMEPAD_CHAIN_REPAIR.md)）。
