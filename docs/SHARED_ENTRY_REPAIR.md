# 共享运行入口与当前候选打包修复

## 发现的问题（已验证）

游戏数据迁移至 `runtime/data` 后，部分常用 `.cmd` 入口仍指向 `.advanced-runtime` 中的历史 `StartMotion`/`StartGamepad` 脚本与旧 DLL，而 `runtime/Play-motion.cmd` 则使用摘要锁定的新模块。两条路径加载的二进制不一致，导致无法仅凭新源码测试结果判断旧入口的表现。

此外，打包脚本 `prepare_shared_runtime.py` 此前将动作、手柄和组合配方固定映射到 `modern`，即便显式传入 `motion-space` 与 `input-diagnostics` 也不会选用。新增回归测试在旧源码上直接复现该问题：`AssertionError: 'modern' != 'motion-space'`，同时缺失 `motion-gamepad` 配方。

## 修复内容

- **`prepare_shared_runtime.py`**：新增可选参数 `--motion`、`--gamepad`，分别打包为 `motion-space.dll` 与 `input-diagnostics.dll`，配方与配置映射跟随显式输入；未传入时保留显式 legacy `modern` 输入的原有兼容路径。
- **新增 `motion-gamepad` 配方**：同时启用组合显示、完整动作候选与手柄支持，不开启自由视角或地图；原有默认配置不变。
- **`retarget_shared_entries.py`**：校验共享清单摘要、已知脚本字节与固定目标路径，全部核验通过后再写入；遇到未知自定义脚本时原样保留并中止迁移。支持只读规划与幂等执行，不复制也不启动游戏。
- **入口迁移**：实际迁移 11 个 `Play` 入口与 1 个 `Configure` 入口至共享运行器/配置工具——完整 60fps 入口 → `motion`，Xbox 入口 → `motion-gamepad`，Xbox 30fps 入口 → `gamepad`。`fps60`/`combined` 继续作为显示对照入口；显式 `LegacyPose` 与历史 `Rollback` 入口未迁移，不作为当前验收入口。
- **清单摘要**：已迁移脚本同步纳入运行清单摘要，常用入口不再加载历史 `.advanced-runtime` DLL。

8 项打包与迁移测试全部通过，覆盖候选选择、组合开关、不复制源文件、只读规划、幂等性以及未知脚本/模块漂移拦截；独立源回滚恢复原 3 项打包检查。两个 `.cmd` 入口携带 `-VerifyOnly` 预检通过。

## 维护命令

```powershell
python tools/prepare_shared_runtime.py --source USER_LOCALIZED_GAME --display build/native/Release/workspace_profile.dll --modern runtime/modules/modern.dll --motion build/native/Release/workspace_profile.dll --gamepad build/native/Release/workspace_profile.dll --texture runtime/modules/texture.dll --camera build/native/Release/workspace_profile.dll --maps build/native/Release/workspace_profile.dll --launcher build/native/Release/workspace_launcher.exe --atlas USER_MAP_ATLAS --output NEW_SHARED_RUNTIME
python tools/retarget_shared_entries.py --runtime runtime
python tools/retarget_shared_entries.py --runtime runtime --apply
```

首条命令仅生成小型运行包（输入需满足工具既有的版本、本地化与标题摘要前置条件），不复制游戏数据也不覆盖现有运行目录；后两条命令仅重定向已识别的自有脚本，不强行改写自定义入口。

## 手动验收入口

- **完整动作**：`runtime/Play-motion.cmd`
- **手柄单独对照**：`runtime/Play-gamepad.cmd`
- **动作 + 手柄**：`runtime/Play-motion-gamepad.cmd`

测试前先退出旧游戏实例，三个入口共享同一 `runtime/data`。建议先验证动作待机/行走/转身，再按顺序检查 Xbox 手柄的开头跳过、主菜单上下/确认/取消、游戏内菜单以及 A/X 键位绑定。本次修复仅针对入口与打包路径，回滚验证记录保留于 `runtime/maintenance/shared-entry-repair/VERIFICATION.txt`。
