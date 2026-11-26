# 换区前 Loading 呈现候选（历史方案）

> [!WARNING]
> **已撤回（2026-10-19）**：需求为提前显示游戏自带的 Loading 界面，而非插入自绘占位画面。
> 自绘候选已从共享运行目录完整撤回，原 `Start.ps1` / 清单逐字节恢复，候选 DLL 已移除。
> 当前路线见 [原生 Loading 提前呈现](NATIVE_LOADING_PRESENTATION.md)（复用游戏原函数与资源）。下文仅作历史离线技术记录保留。

> [!NOTE]
> 记录日期：2026-10-19。适用当前源锁引擎与 D3D7 驱动。该方案仅用于提前呈现过渡提示，并非场景切换崩溃修复，也不减少资源加载总耗时；原有同步清理、读取和初始化顺序保持不变。

## 改动与版本守卫

`src/runtime/scene_loading.cpp` 仅替换 `MCAlpha.dll` RVA `63075` 处的 5 字节 `CALL`（原字节 `e8 e1 00 00 00`，原目标 `6315b`）。该调用位于场景循环返回之后、旧场景清理之前。钩子仅在作业管理器 `f2250+30` 的下一作业为 `1f`（探索 Field）时绘制；返回标题、菜单、战斗及退出保持原行为。新场景首次启动没有旧探索场景清理，不在该钩子覆盖范围内。

预备画面为自有 320×180 深色像素画布，居中显示 `LOADING...` 与静态短线，不伪造进度条。像素在安装钩子时预先准备，不在切换点读取图片、创建纹理、加载字体或申请画布。静态画布按现有后缓冲尺寸填满，最终窗口缩放沿用既有呈现路径。

执行顺序：

1. 校验当前驱动、renderer 虚表、后缓冲、尺寸及函数指针；原生 `BeginScene` 标志须为 `0`。
2. 从现有后缓冲 surface 获取 DC，通过 `StretchDIBits` 写入整帧提示，刷新 GDI 并释放 DC。
3. 调用现有 renderer 虚表 `+14` 的 `UpdateFrame`，保留既有 60 帧节拍与窗口缩放钩子。
4. 恢复 Win32 `LastError`，再原样调用 `6315b` 一次。

实现不引用旧 `World` / `Camera`，不清空纹理表、不跳过析构、不修改资源队列、不新增加载线程。遇到 surface 忙/丢失、`GetDC`/`ReleaseDC` 失败或原生呈现失败时不循环重试，也不阻断原清理；不吞访问违规，线程内重入不重复呈现。

安装前核对以下版本标识（驱动磁盘完整摘要另由共享清单核验）：

- **引擎（`MCAlpha.dll`）**：PE32/I386、`timestamp=3ed73966`、`SizeOfImage=10b000`、循环前缀与原 `CALL`；启动器另校验完整 SHA-256 `7e8649425217d3b99d52d11c679761a88c57b125c241b331aea5c25e00e3b15e`。
- **驱动（`AsrD3DDrv.dll`）**：`timestamp=3c2b7d28`、`SizeOfImage=2c000`、虚表 `1a5a8`、`Clear` 槽指向 `3d3e`、`BackOut` 槽指向 `6522`；完整 SHA-256 `00d443327abf56c94f9f088515ab29be63bab9650771a5cacdcef20ab85eff29`。
- **卸载**：精确核对已安装 `CALL` 并恢复原 5 字节与代码页保护，遇到外来钩子或字节漂移时拒绝。

## 图形调用与原始流程依据（已验证）

- 驱动 `3262 → 3155`：`UpdateFrame` 先调用必要的 `EndScene`，随后执行窗口 `Blt` 或全屏 `Flip`。
- 驱动 `6522` 的 `BackOut` 使用同一后缓冲 wrapper `+38` 与 surface `+4`；`GetDC` 接口偏移 `44`，`ReleaseDC` 接口偏移 `68`。候选采用相同 COM ABI，但不复用原 `GetDC` 包装器的无限重试，也不调用其固定 256 字节 `vsprintf` 路径。
- 管理器 `0ca25` 在外层派发前读取并清空下一作业，因此在旧场景清理前仍可读取下一作业 `1f`。`703de`、`72a55`、`72b56` 等原始调用点均向同一管理器请求 `1f`，支持 `Field → Field` 判定。

REA 证据记录：

- `UpdateFrame`：`ev_df861b91083893022b9a8f85090656520424ae6b202de431e93f2cdeb74b1997`
- `BackOut`：`ev_5eab41651e6a6e1f84e73c7045a8d30de97b6d5a16562eeab819eea965e43b79`
- `ReleaseDC`：`ev_f642bc9a7c6f92a7ecd47b72a470bc7a833c798c60ca7f541cf02030b2e93e42`
- 管理器读取：`ev_521e3eb679e30a50c78d6e4d2484c7974b8a265c819d773ceb9075533d99af1b`

## 离线验证与局限

`scene_loading_fixture` 构造自有 PE 布局、清理函数、COM 边界与真实 GDI 内存 DIB，执行生产 `CALL` 安装与生产钩子，验证整帧像素写入、`ReleaseDC → 呈现 → 清理` 顺序以及 `LastError` 保留，不启动游戏或加载商业 DLL。自有表面通过不等同于实机驱动/兼容层画面验收。

```powershell
cmake --build build/native --config Release --target workspace_profile scene_loading_fixture
build/native/Release/scene_loading_fixture.exe baseline
build/native/Release/scene_loading_fixture.exe modified build/scene-loading-evidence/loading.bmp
build/native/Release/scene_loading_fixture.exe rollback
$env:PYTHONPATH='runtime/dependencies;tools;tests'
python -m unittest test_scene_loading
```

- `baseline`（预期退出码 `1`）：旧帧保留、呈现 0 次、清理 1 次。
- `modified`（预期退出码 `0`）：画面写入，先呈现后清理。
- `rollback`（预期退出码 `1`）：原 5 字节与旧帧行为恢复。

上述失败信号属于自有表面的呈现顺序断言，未在离线环境测量真实加载时延。

## 历史共享入口、撤回与重建记录

接入期间 `runtime/Play.cmd` 仍使用唯一 `runtime/data`，仅新增 `modules/scene-loading.dll` 并更新 `Start.ps1` 与 `runtime.json`；`MC_SCENE_LOADING=1` 仅作用于此候选，父进程环境在退出后恢复，GUI 父节点和楼梯守卫独立保留，`baseline` 配方不启用本候选。

历史单变量关闭与回滚命令：

```powershell
# 临时关闭（保留 GUI / 楼梯守卫）
powershell -NoProfile -ExecutionPolicy Bypass -File runtime/Start.ps1 -WithoutSceneLoading

# 完整撤回
python tools/integrate_scene_loading.py --rollback build/scene-loading-evidence/integration
```

事务全程校验控制文件、候选模块与备份摘要，沿用共享入口互斥锁，部分写入失败自动补偿。重建命令支持 `prepare_shared_runtime.py --scene-loading DLL`；统一包构建器标记 `in_game_verified=false` 及 `scene_transition_crash_fixed=false`，未生成包含该候选的发行 ZIP。

## 历史手动验收流程（约 3–5 分钟）

1. 启动现有 `Play` 入口，读取靠近出口的已有存档，保持当前设置不变。
2. 正常 `A → B → A` 往返 3 轮，录制触发前约 3 秒至新场景恢复控制的过程。
3. 观察旧场景是否立即切为深色 Loading 画面，有无闪烁、拉伸异常或长黑屏（原版后续 Loading 仍可能出现，静态提示不代表卡死）。
4. 若有异常，从菜单退出后使用 `-WithoutSceneLoading` 对照一轮，不覆盖唯一存档。
5. 下一次启动前保存 `runtime/cache/profile.log`：`SCENE_LOADING_PRESENTED` 仅表示呈现调用返回成功，`SCENE_LOADING_SKIPPED` 表示该次可选呈现未生效。
6. 汇总 A/B 名称、往返方向、录屏与日志。
