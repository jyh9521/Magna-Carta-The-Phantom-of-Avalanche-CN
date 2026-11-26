# 原生光标坐标准备与显示状态（2026-10-15）

> [!NOTE]
> 实际绘制槽修正见 [GAMEPAD_CURSOR_RENDER_BOUNDARY.md](GAMEPAD_CURSOR_RENDER_BOUNDARY.md)。

## 1. 纠正证明范围：位置准备 vs 原生显示状态

- 此前将 `vtable be374+18 → 38c24` 统称为“光标绘制”过于宽泛：原始指令表明该槽调用 `+14 → 38afb` 更新位置缓存并经 `4846b`/`38f6a` 准备矩阵，仅调用该槽不足以证明屏幕已绘制指针。
- `606eb` 经 `02e02` 读取点击全局坐标 `f20b0/f20a8`，由 `4d480` 写入当前 `f2388` 对象的 `+24/+28/+2c`（深度常量 `bdcccccc`）后调 `+18`（无父节点时 `38afb` 复制至 `+f4/+f8/+fc`；`357a0` 仅透传参数，不重 poll 系统鼠标）。
- **独立原生显示状态**：`60735` 经虚表 `+44 → 38941` 将 `+118` 置 `-1`、`d9c3c` 置 `0`（隐藏）；`60777` 置 `0`/`1`（显示）；`607b9` 切换光标类型时隐藏旧对象，且仅原状态为 `1` 时显示新对象；`38a62` 检查 `+118/+11c`。因此“手柄未跳过准备”与“原生显示状态允许绘制”属两个独立条件。
- REA 证据：位置入口 `ev_9e2bb0d19a7dd80d5594e3cb864cad6598e54c3fd6242695305128e9ff8512c4`、坐标读取 `ev_2f4ea3062041677901960280e5ab3dce6b3453bdb9825c01469d734129532cc1`、位置准备 `ev_bbaedbbe62c0eff6877650c9928b57846f600f5aaeb85bcaca8fd4fb441ae7ae`、显示状态 `ev_f70ddf14c50b3ba21dfd17e5d864e362cc9408ec514de3c7e7edf0b6ee5137c8` / `ev_3bcb2383af70dd71044c5455c82c1f40548d7f09c1c094720b3e16b6ca4e63e4`、类型切换 `ev_28c08f666626c4c1463a673f2924b746412fd3945ab8f469a257d91eb940c099`。

## 2. 离线回放命令与结果

```powershell
python -m pip install -r tools/requirements-native-replay.txt
python -O tools/replay_native_cursor.py --sample runtime/data/MCAlpha.dll --report build/native-cursor-report.json
```

11 项离线回放（覆盖 5 组坐标含 4K 与负坐标、隐藏/显示及类型切换、隐藏/可见绘制分支，在 `4846b` 前停止，不调用图形 API）输出：

```text
NATIVE_CURSOR_REPLAY PASS cases=11 click_coordinates=matched native_visibility=preserved graphics_APIs_executed=false game_started=false
```
