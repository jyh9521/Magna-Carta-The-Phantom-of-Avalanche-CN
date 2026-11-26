# 2026-10-19 显示与混合动画运行模块热修候选

面向旧版统一测试包 `MagnaCarta-unified-test-20261017` 的增量运行模块更新（仅更新 8 份自有 DLL 与 `runtime.json`，不触碰商业游戏资源、存档与增强设置）。

## 1. 玩家安装与回滚

解压 `MagnaCarta-display-motion-hotfix-20261019.zip` 后运行 `Update.cmd`，指定包含 `runtime.json` 与 `Play.cmd` 的安装根目录（不可指向 `data/` 子目录或原版目录）：

```powershell
Update.cmd -Target "D:\MagnaCarta-PlayerTest"
Update.cmd -Action CheckInstalled -Target "D:\MagnaCarta-PlayerTest"
Update.cmd -Action Rollback -Target "D:\MagnaCarta-PlayerTest"
```

回滚备份保存在 `.runtime-updates/display-motion-20261019`（9 份小型运行文件），保留存档与设置。

## 2. 包含改动与重建命令

- 合并 [刚性动画同相位](RIGID_MOTION_PHASE.md) 与 [开场誓言居中](OPENING_CENTER_REPAIR.md) 两项修正，14 个共享入口均通过 `VerifyOnly` 预检。
- 重建热修包（变更记录保存于 `build/eye-vow-repair/runtime-deployment`）：

```powershell
python tools/build_runtime_hotfix.py --runtime runtime --record build/eye-vow-repair/runtime-deployment --metadata locales/zh-CN/opening-layout.json --output dist/NEW_HOTFIX
python -m unittest discover -s tests -p test_runtime_hotfix.py
```
