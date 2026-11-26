# 原生卡尔塔 Loading 正常帧呈现候选（2026-10-19）

## 1. 首轮失败教训与原生帧调用链

首轮候选在 `63075` 清理前额外独立调用 `71085`、Render 与 Present，导致实机出现“黑屏 → 旧场景回闪 → Loading 一闪”的时序异常，现已撤回。

- **原生资源**：`FrameData/0204.fdi`（787 字节）前三个有效记录指向 `BGR/0354.BGR`–`0356.BGR`（各 128×128，合计 384×128）。
- **正常帧链路**：`631a0`（清屏/清队列 → `0cdc4` 固定更新 → `631da CALL 63322` → 场景绘制 → 世界 Render → GUI/状态恢复 → UI Render → 原 Present）→ `63322 → 02b60 → 6b3bc`：当未暂停、模式 `7` 且 `scene+1730 != 0` 时调用 `71085` 隐藏旧 GUI、清旧队列并绘制 FDI 204，随后自然进入原 UI 提交流程。普通切场 `6e36e` 转模式 `7` 但未将 `1730` 置 `1`。

## 2. 第二轮修正：在正常绘制前置位原生门控

`src/runtime/native_scene_loading.cpp` 替换 **RVA `631da`** 处 5 字节 `CALL`（`e8 43 01 00 00`，原目标 `63322`），在原固定更新之后、原绘制之前：

1. 校验待处理作业 `f2280 == 0x1f`（下一 Field）、旧场景虚表 `c12bc`、模式 `7`、`scene+1730 == 0` 及 GUI 父节点守卫就绪。
2. 仅写 `scene+1730 = 1`，随后调用原 `63322(job)` 一次；不再额外调用 `71085`/Render/Present，也不修改 33 ms 时钟、退出计数或加载次序。
3. 安装校验 `MCAlpha.dll`（SHA-256 `7e8649425217d3b99d52d11c679761a88c57b125c241b331aea5c25e00e3b15e`）、PE 身份 `3ed73966/10b000`、清理点 `63075 CALL 6315b` 完整原字节、`71085` 前缀与常量 `71136: 68 cc 00 00 00`。

## 3. 离线验证与撤回

```powershell
cmake --build build/native --config Release --target workspace_profile native_scene_loading_fixture
build/native/Release/native_scene_loading_fixture.exe baseline  # 预期退出 1
build/native/Release/native_scene_loading_fixture.exe modified  # 预期退出 0
build/native/Release/native_scene_loading_fixture.exe rollback  # 预期退出 1
$env:PYTHONPATH="$PWD/runtime/dependencies;$PWD/tools;$PWD/tests"
python tools/replay_native_loading_frame.py --sample runtime/data/MCAlpha.dll --report build/native-loading-frame.json
python -m unittest discover -s tests -p test_native_loading.py
# 退出游戏后撤回部署：
python tools/integrate_native_loading.py --rollback build/native-loading-order-evidence/integration-verified
```

- 旧生产代码在新夹具报错：`FAIL loading flag must be armed BEFORE original draw, not after cleanup`（退出 `5`）；新代码与 Unicorn 原生帧回放均通过。
- 实机使用 `runtime/Play.cmd` 在 A/B 场景往返三次确认不再闪回旧场景（日志记录 `NATIVE_LOADING_ARMED flag=1730 before=native_draw standalone_present=false`）；对照关闭可使用 `Start.ps1 -Recipe configured -WithoutNativeLoading`。
