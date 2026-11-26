# 蒙皮与刚性动画绘制同相位修正（2026-10-19）

> [!NOTE]
> 实机复验显示移动时眼球仍会外突，且日志未命中 `MOTION60_RIGID_APPLIED` 而存在大量非刚性世界矩阵旁路；后续针对带缩放/反射世界变换的修正见 [AFFINE_MODEL_WORLD_REPAIR.md](AFFINE_MODEL_WORLD_REPAIR.md)。

## 1. 双动画渲染器相位差定位

- 目标 `MCAlpha.dll` SHA-256：`5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`。
- 原插值仅挂接蒙皮 renderer（RVA `3b0c0` / 槽 `bd9f8`，`MakeAbsoluteMatrix` 返回点 `3b801`），漏掉了刚性动画 renderer（RVA `3d12f` / 槽 `bda18`，返回点 `3d534`，派生自 `ASRObsStatic` 构造 `3cd4a`，不含蒙皮专属的 `f0/f4/f8/fc` 历史字段；REA `ev_d9e5eed237706a97e3872ae279ce9f178a2e637e962ed497bccd76cb30e5e8ce`、`ev_c428cc2d14d5cba0eb635623e5069037f53ccdb5a7e8f53745597310e684369f`）。
- 双对象同输入夹具中旧代码在 tick 起点出现整帧分离（`body=0, part=30`），修复后为刚性 renderer 建立独立 TLS 入口并共用同一 33 ms 余数相位（三槽统一安装/撤销，SEH 与结束路径精确恢复原生骨骼与世界矩阵）。

## 2. 复现命令

```powershell
cmake --build build/native --config Release --target rigid_motion_fixture motion60_fixture
build/native/Release/rigid_motion_fixture.exe
build/native/Release/motion60_fixture.exe
python -m unittest discover -s tests -p test_rigid_motion_native.py
```
