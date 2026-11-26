# 纯净版直接覆盖测试包

> [!NOTE]
> 本页记录 2026-10-24 平铺覆盖测试包格式及原安装路径启动修订；当前正式版请见 [v1.0 使用说明](RELEASE_V1.0.md) 与 [编译式桌面入口](COMPILED_DESKTOP_RELEASE.md)。

## 1. 2026-10-24 全修复统一测试集合

`MagnaCarta-clean-game-all-fixes-test-20261024.zip` 可直接解压覆盖受支持的纯净原版目录，无需叠加早期全合一包或各项小更新。包内交付 814 项变化资源与最新自有模块（11,784 项源资源映射与共享数据逐项核对无遗漏），不含存档、日志与维护端个人设置。

使用 `--test-candidates` 生成的测试默认值仅作用于包内副本，不影响本机共享目录：

- `Play.cmd` 与 `Configure.cmd` 共用 `Start.ps1` 路由，默认启用通用碰撞保护、采样声音后端候选及接触观察（声音后端不可用时自动回退原生逻辑）。
- `Play-stable.cmd` 通过 `-WithoutTestCandidates` 仅关闭上述两项候选与观察探针，保留其余已验证修复；`baseline` 配方亦不启用候选；正常剧情黑幕不修改。
- 三个进程环境变量纳入保存/恢复事务，正常退出或异常均还原；默认配置为 1080P、无边框、30 帧、键鼠（手柄与自由视角保持归档）。

```powershell
python tools/build_clean_overlay.py --previous dist/MagnaCarta-unified-test-hud-fix-20261023.zip --previous-sha256 e75802844d12b01368a63383c4174baec67652c08431ab134791dcdf8bbc966a --runtime runtime --output dist/MagnaCarta-clean-game-all-fixes-test-20261024.zip --test-candidates
python -m unittest discover -s tests -p 'test_overlay*.py' -v
```

## 2. 使用与回滚步骤

1. 退出游戏，确保留有独立的纯净原版备份（不要覆盖唯一备份）。
2. 将 ZIP 全部内容直接解压到 `MagnaCarta.exe` 同级目录并替换同名文件（无需 Python、无需 `Install.cmd` 或 `data/` 子目录）。
3. 双击 `Play.cmd` 启动，或用 `Configure.cmd` 调整分辨率、窗口模式与 30/60 帧。
4. 可选运行 `Verify-Overlay.cmd` 检查完整性（个人设置与活动显示 INI 允许变动）。
5. 如需还原，运行 `Restore-Original.cmd` 并输入独立纯净备份路径：预检全部源/目标摘要后恢复原版资源并清理新增运行文件，同时保留存档、个人设置、显示 INI 与日志。

## 3. 构建机制与平铺布局

- `tools/build_clean_overlay.py` 基于摘要锁定的既有统一增量包与运行清单，仅输出实际变化的 814 项资源及自有运行文件，未修改的商业资源不打包。
- 包内 `runtime.json` 设 `data_root="."`；`StartShared.ps1` 仅接受 `data`（共享运行目录）或 `.`（平铺覆盖），其余值拒绝，不创建目录联接或修改注册表。
- 离线验证：12 项平铺/候选/恢复回归及既有 921 项（3 项跳过）基础回归全部通过；实际归档通过 CRC、逐项 SHA-256 及虚拟合并清单核验，本地证据保存在 `build/clean-overlay-evidence/`。

```powershell
python tools/build_clean_overlay.py --previous <统一包ZIP> --previous-sha256 <SHA256> --runtime runtime --output dist/<覆盖包ZIP>
python -m unittest discover -s tests -p test_overlay_bundle.py
python -m unittest discover -s tests -p 'test_configuration*.py'
```

## 4. 原安装路径启动修订

- **问题根因**：首版覆盖包在注册表 `Directory` 恰好指向覆盖目录时被原生启动器拒绝（`Original install must not be used as workspace`），而旧版 `--verify-only` 在路径检查前返回导致假阳性。
- **修复**：平铺启动脚本显式传入 `--in-place-overlay`（仅允许锁定的免 CD EXE 与本地化引擎，同根目录放行而祖先/子目录仍拒绝，旧隔离模式保持原约束）；同时将 `--verify-only` 移至全部无副作用预检之后（目录关系、版本、图形组合、ANSI 路径与 52 字节配置检查均覆盖，写入与子进程计数均为 `0`）。
- **验证与小修复**：自有 `overlay_launch_fixture` 直接调用生产 `wmain` 复现旧错并验证新行为；`tools/build_overlay_launch_repair.py` 可为首版覆盖 ZIP 生成仅含 4 份自有文件的小修复包。修订后的 `Fix-Overlay-Launch.cmd` 无论成功或失败均显示退出码并等待按键，同时将完整输出写入同层 `Overlay-Launch-Fix.log`。
