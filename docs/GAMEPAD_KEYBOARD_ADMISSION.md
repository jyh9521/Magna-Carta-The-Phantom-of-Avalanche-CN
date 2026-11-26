# 鼠标控件与原生方向键控件的准入差异（2026-10-15）

## 1. 原生准入差异与缺陷复现

- 目标 `MCAlpha.dll` SHA-256：`5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`。
- 原生键盘分发 `55134` 调用虚表 `+1d0 → 565d2`（可见、启用、无独占窗口时仅 `+164 == 0` 接受键盘；有独占窗口时仅该精确对象接受），而鼠标准入 `+1dc → 5663f` 在无独占时允许模式 `0` 与 `1`。全部 21 个受支持类的键盘准入槽均核对为 `565d2`。
- REA 证据：键盘分发 `ev_ec915579162132a156003dc0ad0afba472b004656ae28c9691d4595d74fd02c8`、键盘准入 `ev_96991535e31649f560a68714ee35f8f657b86871e76a55087681f9792db148f1`、空闲计数 `ev_efc0cf54bac778f17ebdd34866afa71f45ff558a6436350b0d3b978c2961f4f3`。
- **修复**：旧收集器漏掉键盘准入检查，导致模式 `1` 控件停掉虚拟导航却又被原生键盘拒绝（旧代码复现失败：`FAIL mouse-only custom control must not take native keyboard ownership and trap virtual navigation`）。现改为仅当键盘准入也通过时才将方向交由原生控件（模式 `1` 保持虚拟导航，模式 `0` 保留原生处理），安装/卸载同步守卫 21 个键盘准入槽。

## 2. 原始指令回放与实机验收

```powershell
python -m pip install -r tools/requirements-native-replay.txt
python -O tools/replay_native_keyboard.py --sample runtime/data/MCAlpha.dll --report build/native-keyboard-report.json
```

25 项离线回放覆盖模式 `0/1/2`、独占对象与兄弟对象、隐藏/禁用及四方向首按/持续/释放；同时记录原生空闲分支事实——Down 空闲分支调用与 Up 相同的虚表 `+c0`（发两次事件 `10` 而非 `14`），本轮保持原版行为。实机测试入口为 `runtime/Play-gamepad.cmd` 与 `runtime/Play-motion-gamepad.cmd`，重点确认右侧菜单与中央自定义箭头区切换不卡死。
