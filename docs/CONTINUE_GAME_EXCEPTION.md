# 继续游戏首帧异常调查与修复（2026-10-23）

> [!NOTE]
> **最终状态**：通过独立诊断入口获取完整内存转储后，已定位并修复对白钩子后置空指针读取缺陷（模块 SHA-256 `5230b57e4220d1f91fce33b4bb13bdf07cf10cd4cff8e50cec8922685833abfd`），测试者实机复测确认所报继续游戏故障已解决。

## 1. 现场现象与取证链补齐

首次实机日志记录标题 `phase 11 → 12`、4 次高清文字纹理创建、`world=1` 后失焦退出，截图出现 `Exception` 对话框（地址 `0x7003a52c`）。由于原生 `Core.dll` 异常弹窗后直接 `exit(0)`，启动器退出码 `0` 不代表读档成功；且常规入口默认关闭 `--capture-exception`，初次未生成转储。

为此扩展了共享目录取证链：

- `capture_helper.exe` 新增 `modules/capture_helper.exe → data/MagnaCarta.exe → cache/engine-*.dmp` 布局支持，锁定游戏、Core.dll 与 MCAlpha.dll 全文件 SHA-256，输出限定在 `cache/` 下新建文件。
- `Start.ps1 -CaptureException` 与 `Play-diagnostic.cmd` 显式启用 Core 异常钩子，在原异常框前保存完整转储，保留原对话框与退出行为（普通入口不变）。
- 非交互红绿验证（使用返回 `42` 的测试 `Core.dll`）与 852 项完整回归（1 项跳过）+ 7 项集成事务均通过，证据位于 `build/continue-game-crash/VERIFICATION.txt`。

```powershell
cmake --build build/native --config Release --target capture_helper capture_core_fixture workspace_profile
python tools/verify_shared_capture.py --bin build/native/Release --helper build/native/Release/capture_helper.exe --output build/NEW-shared-capture
python -m unittest discover -s tests -p 'test_shared*.py' -v
```

## 2. 完整转储定位与修复实现

人工复现捕获完整内存转储（线程 `57468`，读取异常 `0xc0000005`）：

- **精确故障点**：`scaled-font.dll`（基址 `0x70010000`）于 `0x7003a52c`（RVA `0x2a52c`）执行 `cmp dword ptr [esi], 6`，此时 `ESI=0` 导致空指针读取；`EDI` 指向的对白对象 `0x1f9649f8` 完好可读（`phase=2`，文本源长度 `1`），栈中保存的 `0x1f964b88` 正为 `object+0x190`。
- **根因**：旧版 `tickHook` 在调用原生更新前将 `object+0x190` 缓存在寄存器 `ESI` 中；原生回调返回后虽复核对象可读，却继续经已被清零的 `ESI` 读取 `phase`。
- **修复**：将后置检查与语音清理逻辑迁入 `noinline finishTick`，将对象指针存入 `volatile` 栈槽并在原生回调返回后重新加载（语音等待的 `finally` 计时器恢复同样读取该槽），不关闭对白增强或语音等待，也不吞掉异常。
- **模块摘要**：原模块 `2d259d2b58c907b64d5691286ebff93043a8fcc5ca1773f3a546591f3ba7a01a` → 修正模块 `5230b57e4220d1f91fce33b4bb13bdf07cf10cd4cff8e50cec8922685833abfd`。

### 离线三态与语音链验证

```powershell
cmake --build build/native --config Release --target dialogue_post_tick_fixture workspace_profile dialogue_reveal_fixture dialogue_voice_chain_fixture
build/native/Release/dialogue_post_tick_fixture.exe
python -m unittest discover -s tests -p 'test_dialogue*.py' -v
```

- `dialogue_post_tick_fixture` 主动构造 `ESI=0` 条件：原源码 4 项失败（空读且缺失 confirmed 清理），修正版 4 项通过，独立回滚源码重编后重新失败。
- `tools/replay_captured_dialogue_tail.py` 使用转储真实寄存器与对象回放旧模块尾部精确复现空读，新 DLL 从 `[ebp-1c]` 重载对象正确读取 `phase 2`。
- `dialogue_voice_chain_fixture` 经原版 Miles 静音播放 1598 号语音尾段（`49ecb` 启播、`6329` 查状态），确认保持 45 次更新，状态 `4 → 2` 后 `5c13e` 完成并将 `phase 3 → 6`。
- **已知边界**：转储为故障瞬间快照，尚未定位首次破坏 `ESI` 的最底层间接调用。详细证据位于 `build/continue-game-fix/`。

## 3. 修复交付包

针对已安装上一版玩家包的共享目录，由 `tools/build_continue_game_update.py` 构建增量修复包 `MagnaCarta-continue-game-fix-20261023.zip`（仅替换 12 份自有模块及清单对应摘要，使用独立 `ContinueGame-Fix-20261023` 与 `.continue-game-fix-20261023` 备份目录，不与旧 `.text-runtime-update` 冲突）。关闭游戏后解压至共享运行目录并双击 `Repair-ContinueGame.cmd`（需看到 `REPAIR PASS`），支持重复运行检查与完整回滚。验证证据位于 `build/continue-game-release/`。
