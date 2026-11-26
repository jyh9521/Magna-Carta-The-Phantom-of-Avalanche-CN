# 配置工具接入共享运行入口（2026-10-15）

> [!NOTE]
> 2026-10-16 共享入口已升级支持 `schema=2` 与专用配置模块，新版界面与 24 份显示预设见 [CONFIGURATION_MATERIAL.md](CONFIGURATION_MATERIAL.md)；预检期间显示 INI 的临时切换与恢复见 [CONFIGURATION_VERIFY_TRANSACTION.md](CONFIGURATION_VERIFY_TRANSACTION.md)。

## 1. 问题定位与修复

迁移至共享运行布局后，`runtime/config/Configure.ps1` 仍尝试调用同目录不存在的 `StartEnhanced.ps1`（实测 `-VerifyOnly` 返回 `-196608`），而旧版仅检查控件值的隐藏自检未能发现此断链。

- 新增语言无关函数 `Get-EnhancementLaunchSpec`：当父目录存在 `runtime.json` 时强制走父目录 `Start.ps1 -Recipe configured`（缺失时直接报错，不回退旧脚本）；无共享清单的旧独立布局仍保留 `StartEnhanced.ps1` 兼容。路径与参数分离传递，支持含空格与非 ASCII 路径，并在写配置前校验入口存在性。
- `StartShared.ps1` 新增显式 `SettingsFile` 参数（默认 `config/enhancements.json`），确保配置工具与启动入口读写同一文件；日志提示按布局区分 `cache/profile.log` 与 `session-*/profile.log`。
- 中文配置页同步标明 `X` 为原生空格、右摇杆为菜单指针，并说明菜单保留定位指针；游戏汉化正文、字库与标题资源不变。

## 2. 离线验证与入口测试

```powershell
python -m unittest discover -s tests -p test_configuration_launch_route.py
```

- `tests/test_configuration_launch_route.py` 覆盖共享优先、旧布局回退、缺失拒绝，以及隐藏表单经真实 `Run-Entry` 路径向自有验证脚本透传 `configured`、设置文件与 `VerifyOnly`。
- `Configure.ps1 -SelfTest -VerifyEntry` 要求显式传入独立测试配置文件，隐藏执行且仅走 `VerifyOnly`；离屏预览确认四行按键说明无裁切。
- 实机检查入口为 `runtime/Configure.cmd`：保存设置并重开确认持久化，点击“检查入口”通过且不启动游戏。本轮仅更新配置脚本、文案与清单摘要，所有角色 DLL、游戏数据、存档与默认设置不变。
