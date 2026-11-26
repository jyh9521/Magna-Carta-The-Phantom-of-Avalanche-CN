# 系统提示 Unicode 适配候选

9 处源字段对应 6 类系统消息：OBS 槽/图片索引错误、存档损坏、存档版本不符、队伍对象缺失以及跟随摄像机通知。语言数据位于 `locales/zh-CN/system-message-plans.json`，通用匹配、编码与导入表适配位于 `src/runtime/system_messages.*`，避免将中文私有字槽直接交给 `MessageBoxA`。

## 源绑定与运行行为

静态分析确认：致命消息经 `MCAlpha.dll` 的 `FUN_52001270` 格式化后调用 `USER32!MessageBoxA`，随后由原函数抛出异常；摄像机通知经 `FUN_52001395` 调用 `MessageBoxA`。致命正文由固定韩文前缀、额外换行与格式化载荷组成，标题由 `Critical`、`Magna Carta` 及 `%s - %s` 组成。

- **构建器校验**：锁定原模块 SHA-256、文件大小、9 处原字节及终止符，校验格式参数的类型与顺序，要求重复来源的目标译文一致。生成的语言头文件仅写入 `build/` 目录，不提交商业模块。
- **运行开关**：默认关闭，仅在显式设置 `MC_SYSTEM_MESSAGES=1` 时针对 `MCAlpha.dll` 导入槽启用。先校验磁盘文件完整 SHA-256，通过后将 `MessageBoxA` 导入替换为受控分派；未知版本或导入槽缺失时退出 `125`，不绕过启动器版本锁。
- **Unicode 分派**：已识别消息经显式 CP949 解码后调用 `MessageBoxW` 显示，原样保留窗口句柄、按钮/图标标志与返回值；未识别、过长、非法编码或异常情况回退原 ANSI 接口。异常抛出、关闭或继续流程完全交由原调用者处理，不吞异常，也与 `Core.dll` 异常采集路径隔离。

```powershell
python tools/build_system_messages.py --source ORIGINAL_GAME/MCAlpha.dll --plans locales/zh-CN/system-message-plans.json --output NEW_SYSTEM_PACKAGE
cmake -S src/runtime -B NEW_NATIVE_BUILD -A Win32 -DSYSTEM_MESSAGE_RULES_HEADER=ABSOLUTE_PACKAGE_PATH/system_message_rules.h
cmake --build NEW_NATIVE_BUILD --config Release --target workspace_profile system_messages_fixture
NEW_NATIVE_BUILD/Release/system_messages_fixture.exe
```

上述命令执行自建记录器夹具，不启动游戏，也不弹出真实系统弹窗。

## 离线测试结果

- 9 处源字段的重复头文件构建逐字节一致，原 `MCAlpha.dll` 保持未改。
- **直接分派夹具**：9 条普通消息、9 条带致命前缀消息与 1 条空标题消息共 19 次 Unicode 记录；未知、附加前缀、过长、非法编码 4 次保持 ANSI 回退，句柄、标志与返回值一致。
- **真实 IAT 夹具**：以自建 DLL 模拟 `MCAlpha.dll` 并生成匹配摘要的规则头，实际加载自建 profile。基线 9 条 + 未知消息共 10 次 ANSI；修改后 9 次 Unicode + 未知 1 次 ANSI，均退出 `0`。
- **防篡改反例**：向自建 DLL 追加尾部字节后被全 SHA-256 门禁拦截并退出 `125`。
- 夹具修正记录：初版测试因编译器缓存 `LoadLibraryW` 地址未能命中导入钩子，改为读取实际导入槽后正常命中。

## 与全文候选的整合关系

独立初版规则头锁定原版 `MCAlpha.dll` 摘要 `79e4c3d6af4afb2b75367a2b26fd8450ad25fa9f738612ea96809e312d33cb6f`。后续全文整合版本重新校验了全部声明修改、绑定新候选摘要并加入 1,898 字形私有字对解码，详见 [LOCALE_PACKAGE.md](LOCALE_PACKAGE.md)（两套规则头与引擎版本不可混用）。旧存档角色名按既定方案不作处理；实机错误弹窗与异常退出流程仍待真机验收。
