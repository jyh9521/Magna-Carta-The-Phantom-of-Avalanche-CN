# 现代化缺陷台账（早期基线）

2026-10-13 起与汉化数据分离维护，仅登记具备明确反馈、日志或源绑定静态依据的问题（后续演进与解决状态见 [KNOWN_ISSUES.md](KNOWN_ISSUES.md)）：

| ID | 现象与证据 | 当时状态 | 下一步验收信号 |
| --- | --- | --- | --- |
| `INPUT-01` | 多次 `Alt+Tab` 后双指针且鼠标点击失效，空格仍有效，重启恢复 | 未复现、未定位、未修复 | 同场景连续切换记录原 HWND/呈现 HWND、焦点、捕获、坐标与鼠标按键态 |
| `WINDOW-01` | 旧会话失焦持续最小化；REA 确认 `WM_KILLFOCUS` 调用 `SW_MINIMIZE` | 首轮组合有限通过 | 至少 20 次切换及键鼠共同验收 |
| `DISPLAY-01` | 补丁驱动下场景/模型缺失；未更新驱动反馈正常 | 保留可用基线，指令级根因未定 | 同存档多场景、长时间渲染回归 |
| `LOAD-01/02` | 旧 DDrawCompat / D3D11 图形候选读档闪退及转储 | 失败候选已撤回 | 需同版本同输入转储对照 |
| `RESEARCH-INPUTREAD` | REA 在 `0x52002f95` 观察到 `GetKeyboardState` 未检查返回值 | 静态事实，与 `INPUT-01` 因果未证 | 捕获失败返回与 256 字节表前后快照 |

## 输入调查与高级增强门槛

- 原生输入并非 DirectInput，而是 `GetKeyboardState` / `GetAsyncKeyState` / `GetCursorPos`（见 [MODERN_INPUT.md](MODERN_INPUT.md)），窗口过程仅在 `WM_MOUSEMOVE` 隐藏系统指针。
- 缺陷修复遵循“版本锁定 → 复现样本 → REA 追踪 → 最小单变量候选 → 同输入原版/候选/回滚 → 实机验收”；高分辨率、真宽屏与 60 FPS 分开验证，不通过拉伸或倍速逻辑替代真正兼容。
