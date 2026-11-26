# 提示文本与对话显示修正

记录日期：2026-10-19。对所有提示类显示域执行全量标点排查，不以人物对白替代菜单和原生提示的覆盖范围。

## 提示标点统一（已验证）

全量核查 4,722 个目标字段，其中 474 个属于物品栏、原生通知、设置对话框、系统消息或菜单图片提示：

- 共在 25 个字段中移除 30 个句末中文句号，复查后符合清理规则的剩余字段为 `0`。
- 含中英文逗号、多句、问句、感叹句、分号或省略号的行保持原样。
- 以 `$n` 与实际换行划分独立提示行；格式参数、控制符、源摘要与资源 ID 均保持不变。
- 普通人物对白、开场叙述、视频字幕和参考原文不适用该规则。

变更覆盖范围：ITM 2 条物品说明、13 条原生提示模板（含获得道具、消耗道具、属性提升与卡尔塔亲和度提示）、4 条设置提示、5 条系统消息与 1 条音量图片提示。ABI、SGI、CHA 固定表复查无遗漏。

## 可复现构建与部署

标点策略保存在语言数据中，通用工具不硬编码中文分类。先对旧语言数据生成变化清单，再对当前语言数据应用策略，最后用同一清单构建增量候选：

```powershell
python tools/normalize_prompt_punctuation.py --locale OLD_LOCALE --policy locales/zh-CN/prompt-punctuation-policy.json --report OLD_AUDIT.json
python tools/normalize_prompt_punctuation.py --locale locales/zh-CN --policy locales/zh-CN/prompt-punctuation-policy.json --report CHANGES.json --apply
python tools/build_prompt_update.py --data-root runtime/data --locale locales/zh-CN --changes CHANGES.json --header runtime/build-inputs/system_message_rules.h --font LOCKED_FONT --font-lock assets/font-sources/noto-sans-sc.json --output NEW_TEXT_CANDIDATE
```

- 审计命令发现待修字段时返回退出码 `2` 并写出清单，无待修字段返回 `0`；候选输出须为新目录。
- 构建器保留现有 1,898 字槽映射，不因删除字符重排字库。
- `MCAlpha.dll` 仅更新原生数据槽与 UTF-16 设置资源，`.text` 与 `.rdata` 逐字节不变。
- 音量图片先以旧文案复现当前图像并逐字节比对，再仅重绘提示自身布局框，保留邻近“注意”文字。
- 生成头文件以确定性 ASCII/LF 写出，摘要与落盘文件一致。

原生对话钩子的事件、阶段、分页与离线证据见 [对话补全](DIALOGUE_REVEAL.md)。新 `MCAlpha.dll` 源锁摘要为 `7e8649425217d3b99d52d11c679761a88c57b125c241b331aea5c25e00e3b15e`（标题、光标、键盘离线回放与 Field 只读工具同步批准该摘要，并继续兼容旧版、拒绝未知文件）。构建 `workspace_profile` 前采用候选的 `system_message_rules.h`，构建 `workspace_launcher` 时将 `LOCALE_ENGINE_SHA256` 设为同一摘要，其余字体和开场生成头不变。

部署与增量包打包：

```powershell
python tools/deploy_text_runtime.py apply --runtime runtime --candidate NEW_TEXT_CANDIDATE --native build/native/Release --record NEW_DEPLOYMENT_RECORD
python tools/build_text_runtime_update.py --runtime runtime --record NEW_DEPLOYMENT_RECORD --output dist/NEW_UPDATE.zip
```

部署仅更新 3 份变化资源、8 份自有 profile、launcher 及摘要清单，全量校验通过后写入，失败自动恢复旧字节。小更新包的安装与回滚说明见 [TEXT_RUNTIME_UPDATE_PACKAGE.md](TEXT_RUNTIME_UPDATE_PACKAGE.md)。

## 验证与实机验收范围

- **自动化回归**：覆盖全量文本规则、编码与结构、图片旧渲染复现、原生输入/渐显离线回放、生产钩子 Win32 夹具、小包真实 PowerShell 安装与精确回滚。源基线 540 项、修改后 565 项 Python 测试全部通过；两个独立小型变化文件副本分别验证小包安装/回滚与开发回滚，13 份变化文件均精确恢复旧摘要，本机 13 份存档在部署前后逐份校验不变。
- **实机人工验收**：通过原有 `runtime/Play.cmd` 启动，在文字尚未显示完时点击对话框或按放一次空格，确认当前屏立即补全、再次操作才继续翻页；同时检查长对白分段显示、物品说明与获得道具提示。
