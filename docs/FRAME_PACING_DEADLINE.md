# 60Hz 限帧截止时间误差修正（2026-10-14）

## 1. 根因复现

`advanced_display.cpp` 的 `presentHook` 此前在每次等待醒来后将下一截止时间设为 `now + frequency/60`，导致每次晚醒的毫秒误差持续累积，且当 QPC 频率不能被 60 整除时引入长期向下取整漂移。

在可控时钟夹具（`frequency = 60,000,000`，每次晚醒 `60,000 ticks` 即 1 ms，3,601 次呈现跨 3,600 间隔）下，旧算法输出 `PACING_DRIFT observed_ticks=3816000000 expected_ticks=3600060000 frequency=60000000`（63.600 秒 vs 预期 60.001 秒），回归报错：`FAIL present hook accumulates waiter overshoot instead of retaining exact60Hz epoch`。

## 2. 固定纪元与分数补偿修复

- 截止时间改为沿同一 60Hz 纪元递增，不再以实际醒来时刻重置目标；将 `frequency % 60` 累积至 `deadlineFraction`，每满 60 补 1 个 QPC tick，消除周期取整漂移。
- 错过槽位时直接跳过，不连发补帧；保留 250 ms 长暂停重置与设备切换重置，不改动 33 ms 逻辑回调、动作相位、碰撞、事件或音频。
- `RENDER_PACING` 日志每窗口精确统计 120 个真实间隔（不含起点帧本身）。

## 3. 离线验证与实机核对

```powershell
cmake --build build/native --config Release --target workspace_profile advanced_display_fixture motion60_fixture
build/native/Release/advanced_display_fixture.exe
build/native/Release/motion60_fixture.exe
$env:PYTHONPATH=(Resolve-Path runtime/dependencies).Path
python -m unittest discover -s tests
```

- 在 `60,000,000` 与 `10,000,003` 两组 QPC 频率下各跑 3,601 帧（含 40 ms 短阻塞跳槽、1 秒暂停重置、设备切换与 61 次真实 QPC 等待），7,335 项夹具检查全部通过（30Hz 与 60Hz 一分钟逻辑回放均为 1,818 次更新）；独立源码回滚恢复 103 项旧基准，上轮队列世界修正 893 项保持通过。
- 实机测试继续使用 `runtime/Play-motion.cmd` 与 `runtime/Play-motion-gamepad.cmd` 核对 `profile.log` 中的 `RENDER_PACING` 频率与画面表现。
