# 候选启动配置修正

## 问题定位

候选启动曾出现 `Cannot Match PixelFormat` 报错。核查对应会话的 52 字节 `profile.bin` 发现，偏移 `1` 处的 `renderer` 字段为 `1`，日志实际加载了 `Drv/AsrGlDrv.dll`；而此前已验收的 Direct3D 配置该字段为 `0`，两份配置仅此 1 字节不同。日志同时记录配置隔离、原生文本与系统消息适配均已正常加载，但未启用 `FocusGuard`。

DDrawCompat DLL、`render1080` 无边框配置及未更新 Direct3D 驱动的摘要均与已验收输入一致，因此问题根因在于候选启动入口直接继承了 OpenGL 设置并将 `FocusGuard` 误设为可选，与免 CD 校验无关。

## 修正内容

- **`Start.ps1`**：读取原设置后，仅在独立会话副本中将 `renderer` 字段置为 Direct3D（`0`），默认启用 `FocusGuard`，原注册表/配置项及其他 51 字节保持不变。
- **`PrepareProfile.ps1`**：支持自动验证配置转换，拒绝未知长度或未知 `renderer` 值。启动前先校验已验收图形 DLL、`render1080` 配置及 Direct3D 驱动完整摘要，缺少匹配图形层时直接停止，不静默回退到可能打乱桌面布局的旧显示路径。
- **`-PrepareOnly` 与检查工具**：`-PrepareOnly` 仅生成会话配置与 `preparation.json` 即返回，不创建游戏进程或注册表会话；`tools/check_start_profile.py` 以只读方式核查已记录或预准备的设置，区分真实运行日志与预准备配置。
- **独立回滚**：无盘包更新已有汉化副本的启动脚本时，会保留先前脚本以便独立回滚，不覆盖原安装、Logo、人员名单或存档。

## 实机验证结果

后续实机测试已可正常进入游戏场景。会话 `session-c2f7611b471645b788c08035c14495d0` 日志确认成功加载 `Drv/AsrD3DDrv.dll` 且输出 `FOCUS_GUARD_READY`，说明已命中修正后的 Direct3D 图形分支。退出后桌面与其他窗口布局是否完全保持尚未获得专门反馈，暂不据此归为已验收。
