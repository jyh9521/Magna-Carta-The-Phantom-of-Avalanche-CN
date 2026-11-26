# 独立 D3D11 图形候选（dgVoodoo2，已撤回）

> [!WARNING]
> **试验结果：读档闪退，候选已撤回。** 同存档实测载入后进程（PID `54120`）以 `3221225477`（`0xc0000005` 访问违规）自然退出，不同于此前 DDrawCompat 的 `0xc000041d`。四个候选文件已移除并恢复无层基线，下文保留为历史试验与许可记录。

## 1. 背景与撤回后策略

撤回 DDrawCompat 后游戏恢复可启动与读档，但模型闪烁与地形缺失仍在；遂引入 dgVoodoo2 2.87.5 作为独立单变量对照，不叠加 DDrawCompat 或 DxWnd，不改动游戏 EXE、原驱动、资源或存档。本次读档访问违规后，停止继续盲目轮换图形层，转而通过会话哈希记录与 `tools/runtime_failure_report.py` 先获取真实崩溃上下文再做定向修复。

## 2. 来源、哈希与许可边界

- 上游：Dege [dgVoodoo2 v2.87.5 发布页](https://github.com/dege-diosg/dgVoodoo2/releases/tag/v2.87.5) 及 [作者说明](https://dege.freeweb.hu/dgVoodoo2/ReadmeGeneral/)，仅取 x86 DirectX 1–7 组件。

| 文件 | SHA-256 |
| --- | --- |
| `dgVoodoo2_87_5.zip` | `5ffde6927f7355ca3fdd5d785b581256a8e6539fa13e395a891ade6ba1040850` |
| `MS/x86/DDraw.dll` | `612a24408a090a3c6f886557fa18034ee742e94ad0a40ebdf854d2816176c2e` |
| `MS/x86/D3DImm.dll` | `93c534f2d17419ea78f15551f7e0aac78b3c503733a840914fa063708a5afe8e` |

dgVoodoo2 属作者专有条款，不纳入本项目 MIT，仅作本地研究试验，不提交仓库也不再分发二进制。

## 3. 历史配置与离屏验证

- 配置要点：显式选用 `d3d11_fl11_0` 与虚拟显卡 `geforce_9800_gt`，保持内部渲染 `unforced`、原比例与水印可见，候选无边框 `borderless/fullscreensize`。
- 部署与移除命令（仅操作 `build/` 副本，逐文件校验后写入/清理 `DDraw.dll`、`D3DImm.dll`、`dgVoodoo.conf` 与清单，不触碰存档）：

```powershell
python tools/graphics_candidate.py apply --workspace build/runtime/game --package build/dgvoodoo-research/dgVoodoo2_87_5.zip
python tools/graphics_candidate.py remove --workspace build/runtime/game
```

- 离线验证：37 项单元测试与 48 项文档检查通过；Win32 离屏探针连续 3 次 × 120 帧 16 位深度遮挡检查均退出 `0` 并确认加载 D3D11（未加载 D3D12）。
