# 现代 Windows 与无盘运行技术路线

> [!NOTE]
> 本文记录 2026-10-12 拟定的现代 Windows 10/11（64 位）分期路线与工程原则；后续各阶段实际进展见 [现代化推进顺序](MODERNIZATION_SEQUENCE.md)、[高级显示实现](ADVANCED_DISPLAY_IMPLEMENTATION.md)、[共享相位插值](ANIMATION_60_COMPLETION.md) 与 [v1.0 使用说明](RELEASE_V1.0.md)。静态依据与测试项分别见 [RUNTIME_RESEARCH.md](RUNTIME_RESEARCH.md) 和 [RUNTIME_TESTING.md](RUNTIME_TESTING.md)。

## 1. 分期优先级与验收门槛

| 优先级 | 目标范围 | 验收门槛 |
| --- | --- | --- |
| **P0** | 稳定启动、韩/中文显示、存读档、无盘运行 | 锁定版本；建立原版对照；全流程无盘；中文样本实测 |
| **P1** | 无边框、1920×1080 输出、比例、DPI、`Alt+Tab` | 区分内部渲染与输出尺寸；鼠标、动画、焦点与多显示器回归 |
| **P2** | Xbox / PlayStation / Nintendo 手柄与自定义映射 | 核实原输入；死区、热插拔、键鼠共存；区分原生与键盘模拟 |
| **P3** | 1440p / 4K、宽屏、60 FPS 与图形配置工具 | 验证时序与摄像机投影；仅暴露经验证的有效选项 |

## 2. 早期里程碑回顾

- 完成原版样本隔离与静态审计（[SAMPLE_AUDIT.md](SAMPLE_AUDIT.md)），通过未更新驱动建立可用显示基线。
- 完成 `FocusGuard` + `AltTabFix` 无边框切窗（[BORDERLESS_UNPATCHED_TRIAL.md](BORDERLESS_UNPATCHED_TRIAL.md)）、2 倍与 1080 行渲染缩放（[RENDER_SCALE_TRIAL.md](RENDER_SCALE_TRIAL.md)、[RENDER_1080_TRIAL.md](RENDER_1080_TRIAL.md)）及六套字库逆向（[FONT_PIPELINE_RESEARCH.md](FONT_PIPELINE_RESEARCH.md)）。
- 2026-10-13 起冻结汉化正文，先后推进首轮 XInput 调查（[MODERN_INPUT.md](MODERN_INPUT.md)、[MODERNIZATION_BUGS.md](MODERNIZATION_BUGS.md)）与 P3 4K/16:9/60Hz 呈现候选（[ADVANCED_DISPLAY_ACCEPTANCE.md](ADVANCED_DISPLAY_ACCEPTANCE.md)）。

## 3. 核心工程约束

- **无盘运行**：目标为硬盘直启，禁止隐藏自动挂载，不修改保护驱动（5 字节光驱检查候选见 [DISC_GATE.md](DISC_GATE.md)）。
- **显示与窗口**：每次仅测单一兼容层（不叠加多个代理 DLL），区分原生渲染倍率与缩放输出，优先保持正确比例而非横向拉伸，尽量不修改桌面显示模式。
- **输入与计时**：先核实原生键鼠与计时器再适配，帧率提升不得加速移动、战斗、剧情或破坏音画同步。
- **模块解耦与可回滚**：汉化资源、字库渲染、图形兼容、输入适配、配置工具与自动化测试分离，各增强项可独立开关与回滚，发布包仅含增量与经核实许可的第三方组件。
