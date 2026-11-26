# 标题画面双行版本文字

## 目标与范围

将标题画面右下角原有的 `v1.04a` 改为右对齐双行文字：

```text
Original: v1.04a
CN Localization & Enhancement Patch: v1.0.0
```

该改动仅替换文案与排版，完全复用游戏原生字体、暖金色、描边、透明纹理与渲染顺序，不绘制额外底板、圆角框或独立窗口层，标题背景、菜单按钮与点击区域均保持不变。第二行保留原版版本文字的底边位置，两行共享原版文字的右边界。

## 原生实现路径（已验证）

目标模块：`MCAlpha.dll`（SHA-256 `7e8649425217d3b99d52d11c679761a88c57b125c241b331aea5c25e00e3b15e`，PE32，`SizeOfImage = 0x10b000`，时间戳 `0x3ed73966`）。

- 标题初始化 `RVA 0xb690c` 从配置格式化版本号（格式串位于 `RVA 0xf1748`：`v%.2f%s`）。原局部缓冲区仅容纳短版本号，保持缓冲区与 `sprintf` 原样，不直接写入长字符串。
- `RVA 0xb6fad`（`e8 8e e0 f8 ff`）调用 `0x45040` 创建原生文字对象（大小 `0x15c`，ID `0x155`）。钩子在相同字体与颜色状态下创建两份文字对象：第二份沿用原生分配器与同一父节点，匿名 ID 为 `-1`，均交由原生父节点管理生命周期，不缓存跨场景指针。
- `RVA 0xb7046`（`e8 35 64 f9 ff`）调用 `0x4d480` 定位，原坐标为 `(canvas_width - 52, canvas_height - 20, z)`。钩子通过 `0x1ee51` 测量原版本号宽度，以 `原 x + 原文宽度` 作为共同右边界；两行新文字尺寸取自各对象 `+0x12c`/`+0x130`，上行上移 `max(行高) + 4`，下行保持原 `y`，深度 `z` 不变。
- 两份文字继续通过原生 `+0x18` 虚方法更新矩阵，不使用 `frame_overlay` 或系统 GDI 绘字。
- 两个调用点在写入前同时校验，遇到错误版本、改动字节或回滚漂移一律拒绝；安装与卸载均幂等，退出游戏后文件回滚可恢复原单行显示。

REA 证据记录：

- 原生测宽：`ev_89a3766a9d0907f39c86885f1b0631b4c508e442a8d91ba02ad9ecb92e915dda`
- 定位：`ev_c64d500e118d2383ad760f11f3b3485cc134e18271e8987fd0561dea904dbb22`
- 父节点登记：`ev_52a6347c68b19260b90b2b243ad36de2cd8f86283dc0fe20a2f7f353f8239e4e`

## 构建、测试与发行

文案定义位于 `locales/zh-CN/title-version.json`（CMake 可通过 `TITLE_VERSION_CATALOG` 指定其他 locale 目录），由 `tools/build_title_version.py` 编译并拒绝控制符、超长字符串与未知字段。该原生 ASCII 字体路径仅接受可打印 ASCII 字符。

```powershell
cmake --build build/native --config Release --target title_version_fixture workspace_profile
build/native/Release/title_version_fixture.exe --baseline
build/native/Release/title_version_fixture.exe --modified
build/native/Release/title_version_fixture.exe --rollback
build/native/Release/title_version_fixture.exe --legacy-abi
python -B -X utf8 -m unittest discover -s tests -p test_title_version.py
```

离线夹具覆盖 15 组画布尺寸、45 次标题重建、原生参数、测宽与右对齐、颜色与深度、父节点登记、未知文本旁路、分配失败及精确回滚；本地存在游戏资源时另校验实际 DLL 的哈希、调用点与格式串。

发行整合流程：

1. 共享目录先经 `tools/update_runtime_modules.py` 更新 12 个角色模块，再经 `tools/deploy_minimap.py` 更新默认地图入口模块（两步分别保留事务记录，回滚顺序相反，无需重建地图图集）。
2. 编译式发行构建器从已验证共享清单刷新全部 13 个角色模块，任一角色漏带新文字、版本过旧或文案不一致时中止构建。
3. 当前版本标记为 `TITLE_VERSION_V2`，清单要求 `native_abi=preserve-ebx-esi-edi`；含 `TITLE_VERSION_V1` 的旧模块一律拒绝重打包。既有 814 项已验收游戏资源与 488 项固定输入摘要保持不变，不打包玩家设置与存档。

手动验收：通过 `Game.exe` 进入标题画面，核对双行文字、原生描边、右下边距且无背景底板；读档后返回标题复查，并分别检查窗口化/无边框与 30/60 帧设置。

## 标题初始化断言修复（2026-10-27）

早期 `8c6574a` 首版钩子曾触发原生断言 `MCTitle.cpp:282 / pNumber != NULL`。原有夹具的 C++ 回调严格遵守寄存器约定，遗漏了实际原生调用可能改写非易失寄存器的情况。

### 故障现场与指令定位（已验证）

经授权采集的故障转储保留了原生断言参数：返回地址 `0x520b6ffb`、行号 `282`。标题栈帧中原始分配指针非空，但构造返回槽与 `pNumber` 均为 `0`；两份文字对象均具备正确的 `0x520bdeb4` 虚表、`0x155`/`-1` 标识与同一父节点，且第二份已链到第一份，尺寸分别为 `111×14` 与 `324×14`。因此故障并非资源缺失、内存分配失败或节点未登记。

检查故障模块编译产物发现，第二次原生构造前执行了 `mov esi, eax`，随后将 `ESI` 同时写入暂存的第一对象指针和返回 `EAX`。现场暂存状态为 `first=0, second=有效节点, originalWidth=45`；在夹具中让原生回调返回时清零 `ESI`，即可稳定复现未修正钩子返回 `NULL` 并触发同一断言。

### 修复与回归

在分配、测宽、构造、定位、激活五个原生调用边界显式保存并恢复 `EBX`、`ESI`、`EDI`，同时保持 `EAX` 返回值、`ECX` 对象指针与原有 `thiscall`/`cdecl` 栈清理；原生断言与失败分支保持不动，真实 `NULL` 返回仍由负向测试捕获。

- `--legacy-abi` 覆盖 5 个边界、4 种寄存器干扰组合与 900 次标题重建，完整校验返回指针、父子链、双行文案、右对齐、深度、激活计数、旁路、分配失败与精确撤回；正常三态夹具继续覆盖 15 种画布与 45 次重建。
- 诊断期间共执行两次限时授权取样（不读存档，设置与存档摘要不变）：首次旧抓取器不支持平铺目录结构输出 `ENGINE_FULL_CAPTURE_FAILED`，第二次由校验目标路径与哈希的只读抓取器取得现场并保存至本地忽略目录；修正版交由测试者使用新包完成实机标题确认。
