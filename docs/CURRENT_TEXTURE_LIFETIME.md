# 正常驱动纹理生命周期候选

> [!NOTE]
> **2026-10-19 复核结论**：在真实 Windows D3D7 上，绑定中的 surface 会持有 COM 引用；原生 Bind/Delete 连续 200 轮测试中，原路径与解绑候选均未发生访问违规。此前 hazard 模型仅证明删除时仍处于绑定状态，并不能直接推导为 UAF 或崩溃，因此该候选保持**默认关闭**。详见 [场景切换调查与真实 COM 反证](SCENE_TRANSITION_INVESTIGATION.md)。

## 1. 驱动结构与候选设计

- 目标未更新驱动 `AsrD3DDrv.dll` SHA-256：`00d443327abf56c94f9f088515ab29be63bab9650771a5cacdcef20ab85eff29`。
- REA 静态定位：`DeleteTextures` RVA `52c8`（虚表槽 `1a6ac`），`BindTexture` RVA `7a67`，资源表 `object+100ea0`，分配标记 `object+104ea0`。原生删除直接释放标记为 `1` 的 surface 并清零，未先核对设备绑定状态。
- **改进实现**：旧版仅靠跟踪 `BindTexture` 容易漏掉未经过钩子的绑定；新候选直接调用 `GetTexture` 扫描全部 8 个纹理阶段，匹配待删除 surface 时先解绑，并对查询获得的临时 COM 引用调用 `Release`（依据 COM 约定与 [Wine Direct3D7 实现](https://github.com/wine-mirror/wine/blob/master/dlls/ddraw/device.c)）。
- **容错与边界**：仅修改内存 `DeleteTextures` 虚表槽（校验 PE32/I386/`SizeOfImage`/原槽/15 字节指令与整文件 SHA），保留原 `Bind` 槽；若查询或解绑失败则整批暂缓删除并记录 `TEXTURE_CURRENT_DELETE_DEFERRED_*`，避免明知解绑失败仍强行释放。

## 2. 独立测试入口（历史）

```powershell
python tools/prepare_engine_bug_trial.py --source build/disc-gate-game --native build/advanced-display-native/Release --locale locales/zh-CN --output build/engine-bug-game
```

低磁盘容量时可使用 `tools/prepare_texture_overlay.py` 仅将独立模块输出至 `build/texture-guard-runtime`。入口提供 `Play-texture-guard.cmd`（开启）与 `Play-without-texture-guard.cmd`（关闭），均共用同一增强配置与互斥锁；验收时需对照开关前后的反复读档、切场景与返回标题，核对 `TEXTURE_LIFETIME_READY` 及真实解绑触发的 `TEXTURE_CURRENT_UNBOUND_BEFORE_DELETE`。
