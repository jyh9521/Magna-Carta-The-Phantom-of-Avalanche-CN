# 汉化离线候选增量包

> [!NOTE]
> 本包为离线验证候选包，状态标记为 `release_ready=false`、`in_game_verified=false`，离线校验通过不等同于游戏内实机验收。完整手工验收项见 [QA_CHECKLIST.md](QA_CHECKLIST.md)。

## 使用前提

- 已安装受支持的原版游戏文件与 Python 3。
- 本包不含完整游戏、专有字库或原始媒体，仅包含源摘要锁定的增量数据、启动隔离工具及说明文档。
- SOFTMAX 开头 Logo 与开发人员名单整段原样保留；旧存档角色名及 24 份指定低清装饰资源不做改动。

## 安装与校验

```powershell
python apply_locale.py verify --package PACKAGE_DIR --source ORIGINAL_GAME
python apply_locale.py apply --package PACKAGE_DIR --source ORIGINAL_GAME --output NEW_GAME_COPY
```

- `--output` 必须指向尚不存在的新目录：安装器仅生成独立副本，不覆盖原安装。
- 若源版本、补丁或目标摘要不匹配会直接中止，不跳过未知版本。
- 校验与安装命令均不会启动游戏。

## 回滚独立副本

```powershell
python apply_locale.py rollback --package PACKAGE_DIR --source ORIGINAL_GAME --target NEW_GAME_COPY
```

回滚前会逐项校验目标摘要，如发现额外改动则拒绝写入；确认一致后恢复原始资源字节，并保留隔离工具及记录，不触碰用户存档。

## 启动与图形配置提示

手动入口默认启用独立 Direct3D 设置与 `FocusGuard`，启动前会先校验已验收的 `render1080` 图形层、配置与驱动，缺少匹配兼容层时直接中止。运行 `Start.ps1 -PrepareOnly` 仅准备配置而不启动游戏；退出游戏后桌面分辨率与其他窗口尺寸是否保持正常仍需实机复核。
