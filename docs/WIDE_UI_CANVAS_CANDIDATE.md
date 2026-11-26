# 宽屏 UI 虚拟画布候选

记录日期：2026-10-13。实机截图显示 4:3 右边界仍限制罗盘与系统菜单位置，宽屏扩展区也存在全屏色层遗漏。本模块仅在显式宽屏候选启用，`baseline`、`render4k`（4:3）与 `fps60`（4:3）保持原行为，汉化数据与磁盘游戏模块不变。

## 启动回归修正：`SetDisplayMode`（2026-10-13）

初版宽屏/组合启动报错 `DDERR_UNSUPPORTED - SetDisplayMode`。REA/Ghidra 静态证据（`ev_459484388a111bcd0c873a3c5d49d3d439f0d923ddb9c2e4fdb7459b9e386bd0`）确认：`engine+0xb8df` 将共用结构指针 `engine+0xf1b40` 直接传给 `CreateAsura`，其中 `+8` 字段恰好是被扩展后的宽度 `f1b48`，导致 `800×600` 被错误传入为 `1067×600`。

修复方案：在调用点 RVA `0xb95b` 新增第 11 个指令守卫。`cdecl` 钩子向 `CreateAsura` 传入独立的线程生命周期持久 7 DWORD `ASRCreateInfo` 副本（同版本 `Asura.dll` RVA `0x1650` 复制构造器执行 7 次 `movsd`，对应 28 字节结构），仅将宽度还原为 `800`/`640`，其余 6 个字段原样复制，同时 UI 全局画布继续保持 `1067`/`853`；未知指针直接走原函数。补丁预检与写失败回滚数组同步扩展至全部 11 个站点。

受控回归结果：

- `wide_ui_fixture --baseline-mode-check`：`width=1067, height=600, ui_width=1067, result=DDERR_UNSUPPORTED`（退出码 `1`）。
- `wide_ui_fixture --mode-check`：`width=800, height=600, ui_width=1067, result=SUPPORTED`（退出码 `0`）。

## 虚拟画布与输入映射实现

锁定 `MCAlpha.dll` SHA-256：`5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`（PE 映射与 Capstone 指令证据见 `build/advanced-display-evidence/wide-ui-static.json`）：

- **虚拟画布尺寸**：宽高位于 `engine+f1b48`/`f1b4c`，配置初始化与恢复写入位于 RVA `983b`/`99de`。宽屏模式仅将受支持的 `640`/`800` 宽度扩展为 `853`/`1067`，高度保持不变。
- **UI 渲染与系统菜单**：UI 渲染 RVA `8b34` 依据画布宽高计算中心位移与相机深度，右锚与居中元素自动适配宽画布而不横向拉扁；系统菜单初始化 `7fbc3` 使用 `width - 197`、裁剪 `7fd2b` 使用其负值，绘制、父坐标与裁剪同步右移。
- **罗盘定位**：初始化 `70810` 与目标链接更新 `70b79` 中的 4 处立即数写入（`7083a`/`70843`/`70cd4`/`70cdd`，原值 `540`/`700`）改为 `canvaswidth - 100`，平面与指针共用原坐标，旋转逻辑不变。
- **实体窗口尺寸隔离**：实体窗口构造 RVA `c0dd` 在 `c15b` 处的宽度读取单独保留 `originalwidth`，确保 `CreateWindowEx`/`AdjustWindowRect` 与驱动初始化不接收宽屏虚拟尺寸。
- **鼠标坐标映射**：轮询 `2dad` 获取窗口虚拟坐标并在 `2dec` 写入前按 `canvaswidth / originalwidth` 缩放；warp 调用 `2ea5`（从 `EBP` 局部 `POINT` 取窗口原点）与 `2f45`（从中心 `POINT` 减 `canvaswidth / 2` 取原点）经独立 `stdcall` thunk 仅对 `x - origin` 执行逆比例映射再加回原点，不修改全局 Win32 API 或系统鼠标灵敏度。

全部写入点均带重定位预期字节守卫，全量预检后安装，任一站点写失败自动回滚此前已写字节，进程退出即撤销内存补丁。

## 离线与待实机验证范围

`wide_ui_fixture` 在自有 PE32 映像与可执行 x86 桩上验证 `640 → 853`、`800 → 1067`、不支持尺寸原样保留、鼠标往返一致、未知字节拒绝与逐站点失败回滚。`DDrawCompat` 对真实 `GetCursorPos` 的虚拟化以及对话、战斗、菜单、过场与全屏过渡色层等完整宽屏体验仍需实机逐项验收。
