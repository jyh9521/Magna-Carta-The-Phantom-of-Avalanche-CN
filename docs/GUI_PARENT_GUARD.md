# 启动期 GUI 根节点越界修正（2026-10-19）

> [!NOTE]
> 本次修正针对启动期光标构造时的通用 GUI 根节点越界读取，离线回放与集成回归均通过，实机表现仍待玩家验收；**`SCENE-01` 场景切换崩溃尚未复现、根因未定且未修复**。

## 1. 根因分析与离线复现

- **越界根因**：启动光标构造链在 `MCAlpha+38afb` 的空间继承路径中，将全局通用 GUI 根节点（`f220c`，由 `ba4c` 的 `push 54h` 分配，仅 `0x54` 字节，虚表 `bd604`、类型 `+4=2`、父节点 `+8=0`）误当成空间父节点读取 `+f4/+100`，导致 `1e94f` 访问越界地址 `baf024`（转储与调用链详见 [SCENE_TRANSITION_INVESTIGATION.md](SCENE_TRANSITION_INVESTIGATION.md)）。
- **离线回放**：生产 C++ 编码器输出的 76 字节桥接代码在 Unicorn 中执行原生空间变换与向量相加指令：原基线精确复现故障，修正后保留本地位置 `[10, 20, 30]`、缩放 `[2, 3, 4]`（普通空间父节点仍继承至 `[110, 220, 330]` / `[6, 12, 20]`，空父节点不变），恢复原 6 字节后重现故障。

## 2. 修正实现与版本守卫

`src/runtime/gui_parent_guard.cpp` 校验 `38b45` 处原 6 字节 `83 7a 08 00 74 72` 并替换为 6 字节 `JMP`/`NOP`：

- 仅当父指针同时满足“等于全局根指针 `f220c`、虚表 `bd604`、类型 `2`、无父节点”四个条件时，同空父节点一样跳往 `38bbd` 跳过空间继承（只读根节点前 12 字节）；其他父节点仍走 `38b4b` 原继承路径。
- 桥接代码保护 EAX、EDX、其他通用寄存器与栈，先 RW 写入再切 RX 并刷新指令缓存。
- 安装前校验 PE32/I386、时间戳 `3ed73966`、`SizeOfImage 10b000`、原分支、向量函数前缀、根节点分配尺寸与虚表首项，启动器同时校验 `MCAlpha.dll` 全文件 SHA-256 `7e8649425217d3b99d52d11c679761a88c57b125c241b331aea5c25e00e3b15e`。

## 3. 构建、集成与撤回

```powershell
cmake --build build/native --config Release --target workspace_profile gui_parent_guard_fixture
$env:PYTHONPATH='runtime/dependencies;tools;tests'
python tools/verify_gui_parent_guard.py --sample runtime/data/MCAlpha.dll --fixture build/native/Release/gui_parent_guard_fixture.exe --output build/gui-parent-proof
python -m unittest test_gui_parent_integration test_gui_parent_replay test_scene_crash_evidence test_inspect_minidump
```

共享目录集成与撤回（要求前置楼梯基线 `dc4568c4d5312a0b2c68211c923c53bc9d234420b5b07347ab59cf450e12cb24`，新增 `modules/gui-parent-guard.dll`，非 baseline 配方默认开启 `MC_GUI_PARENT_GUARD=1`，`Start.ps1 -WithoutGuiParentGuard` 可临时关闭）：

```powershell
python tools/integrate_gui_parent.py --runtime runtime --module build/native/Release/workspace_profile.dll --record out/gui-parent-default-integration-20261019
# 退出游戏后撤回：
python tools/integrate_gui_parent.py --rollback out/gui-parent-default-integration-20261019
```
