# 统一玩家测试补丁包（MCD1 增量格式）

> [!NOTE]
> 本页为 2026-10-17 ～ 2026-10-22 统一增量测试包的历史记录；当前正式版请以 [BUILDING.md](../BUILDING.md) 与 [RELEASE_V1.0.md](RELEASE_V1.0.md) 为准。

## 1. 增量格式与打包内容

- 校验 `runtime.json` 全部摘要并与原版 11,784 项逐文件比对，商业资源仅以小端 **MCD1** 块增量交付（4 字节魔数 + `u64` 目标长 + 有序 `(u64 offset, u32 length, literal)`，块长 ≤ 4,096 字节），应用后校验完整 SHA-256。
- 包含免 CD（`0x1025` 分支）、未更新驱动增量、DDrawCompat v0.7.1（附许可）、汉化与高清标题增量、自有共享模块及 Material 风格配置工具；发行默认配置为 1080p、无边框、30 帧、键鼠、自由视角关闭、窗口 1280×720（不导出维护端个人设置，SOFTMAX Logo 与人员名单保持原字节）。
- 2026-10-19 起默认整合 `0757/event2` 楼梯返回高度修正（`Start.ps1 -WithoutFieldReturnHeight` 可临时关闭，见 [STAIRWELL_RETURN_HEIGHT.md](STAIRWELL_RETURN_HEIGHT.md)）；2026-10-22 版本进一步纳入战斗菜单宽屏宽度、图片结构修复、高清字模门控与原生 Loading 候选（见 [BATTLE_MENU_WIDTH_ASSERTION.md](BATTLE_MENU_WIDTH_ASSERTION.md)、[IMAGE_INTEGRITY_REPAIR.md](IMAGE_INTEGRITY_REPAIR.md)、[SCALED_FONT_COVERAGE.md](SCALED_FONT_COVERAGE.md)）。

## 2. 安装、恢复与构建命令

- 玩家端通过 `Install.cmd`（支持 `-Source` / `-Target`，默认在上级目录生成 `MagnaCarta-PlayerTest`，先写入 `.assembling` 完成后再重命名）执行安装、`-Action Verify`、`-Action CheckInstalled` 与 `-Action Rollback`（从原版恢复 813 份资源并保留存档与设置）。
- 构建与回归：

```powershell
python tools/build_player_test_bundle.py --source ORIGINAL --runtime runtime --output dist/NEW_NAME
python -m unittest discover -s tests -p "test_player*.py"
```
