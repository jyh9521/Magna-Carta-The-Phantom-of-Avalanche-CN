# 单份游戏数据与共享运行模块

> [!NOTE]
> 本页为目录布局专项与历史迁移记录；当前源码构建、外部输入和发布状态以 [BUILDING.md](../BUILDING.md) 为准。

记录日期：2026-10-14。该布局用于取代历史上分散的 `build/*-game` 验收副本。各历史研究文档保留作参考，其中的旧本机入口、调试输出和冗余回滚副本不再保留。

## 本机运行目录结构

```text
runtime/
  data/                   唯一可运行游戏数据，含当前使用的存档
  modules/                自有 launcher 与显示 / 现代输入动作 / 纹理 / 相机 / 地图模块
  config/                 可编辑增强设置、GUI、五种显示配置、52 字节基础设置
  maps/                   地图功能实际使用的 169 份图层与元数据
  art/                    当前 4K 标题资产母版及对应资源摘要，供重建与后续美术修改
  saves-import/           旧副本中去重后的独有存档与来源索引
  build-inputs/           重建原生字体与系统消息所需的两个生成头文件
  dependencies/           研究与验证所需的 Python 依赖副本
  cache/                  最近一次运行的小型设置与日志（覆写使用，不累积 session 副本）
  maintenance/            小型迁移与清理验证记录（无完整游戏备份）
  Play.cmd
  Configure.cmd
  Play-motion.cmd
  Play-gamepad.cmd
  Play-texture.cmd
  Play-camera.cmd
  Play-maps.cmd
```

所有功能入口均指向同一份 `runtime/data`，避免为每个特性重复复制整套游戏。各模块独立维护版本与文件摘要：

- `Play.cmd` 读取当前增强配置，`Configure.cmd` 修改同一份配置。
- `Play-baseline.cmd` 关闭现代动作/手柄候选，用于对照。
- `Play-render4k.cmd` / `Play-wide4k.cmd` / `Play-fps60.cmd` / `Play-combined.cmd` 用于单独对照显示配置。
- 纹理、相机和地图入口分别启用对应模块及功能开关；环境变量在启动结束后恢复。
- 所有入口共用游戏运行状态检测与会话互斥锁，防止同时启动同一游戏目录。

## 校验与重建

启动器校验受支持的游戏版本、标题资源、模块、配置代码与显示配置，仅修改已知显示 INI，不再依赖第二份原版目录的实时比对。当前游戏与模块摘要记录在本机 `runtime/runtime.json` 中。

预检命令（`-VerifyOnly` 仅校验不启动游戏）：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File runtime/Start.ps1 -Recipe configured -VerifyOnly
powershell -NoProfile -ExecutionPolicy Bypass -File runtime/Start.ps1 -Recipe motion -VerifyOnly
powershell -NoProfile -ExecutionPolicy Bypass -File runtime/Start.ps1 -Recipe maps -VerifyOnly
```

原生模块重建与测试：

```powershell
cmake -S src/runtime -B build/native -A Win32 -DNATIVE_FONT_DATA_HEADER="$PWD/runtime/build-inputs/native_font_data.h" -DSYSTEM_MESSAGE_RULES_HEADER="$PWD/runtime/build-inputs/system_message_rules.h" -DWORKSPACE_EXE_SHA256=6046b29600b5e009903b3495bd11df0b4d89fc3545adde028193ea9fbff8d4de -DLOCALE_ENGINE_SHA256=5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427
cmake --build build/native --config Release --target workspace_profile workspace_launcher
$env:PYTHONPATH="$PWD/runtime/dependencies"
python -m unittest discover -s tests
```

`tools/prepare_shared_runtime.py` 仅生成小型运行包，不复制或删除游戏数据。`game/` 中的原版安装光盘镜像与升级补丁作为重建来源保留。仓库仅提交源码、语言数据、依赖许可与美术源资产，不提交完整商业数据或编译产物 DLL。

## 空间清理边界

为释放磁盘空间，先确保源码已推送且与远端 `HEAD` 一致、必要数据与独有存档已迁移，再清理 `build/`、`out/`、`dist/` 中除最新统一测试 ZIP 外的历史产物，以及旧入口、历史 session 和备份运行目录。原版 `game/` 光盘与补丁、`runtime/data` 及必要构建输入保留在本地。

## Shared Launcher Log Reuse (2026-10-14)

`StartShared` previously reused `cache/profile.log` across runs, while `workspace_launcher` rejects an existing log file. Because the verify-only branch returned before that check, engine hash preflight did not guarantee launch readiness. The shared entry now removes only that single prior session log under the existing session mutex and running-game guard immediately before a real launch, while `-VerifyOnly` preserves it. Directories and reparse points are rejected, and all other logs, saves, and game assets remain untouched. Repeated-cache tests execute the actual PowerShell preparation block without launching the game.

## 单份最新测试包清理（2026-10-19）

`Clean-generated.cmd` 保留 `dist/MagnaCarta-unified-test*.zip` 中修改时间最新的一份（时间相同时按名称升序选取；未找到统一测试 ZIP 时停止），删除旧包、已解压目录、构建/隔离测试/回滚副本及工具与测试的 Python 缓存。原版 `game/`、`runtime/data`、存档、配置、模块、依赖、研究记录及运行清单引用的 `data/*.cmd` 均受保护。

```powershell
# 预览清理计划（不删除文件）
powershell -NoProfile -ExecutionPolicy Bypass -File tools/CleanupGenerated.ps1 -PlanOnly

# 运行清理脚本单元测试（在临时本地 Git 仓库中验证）
python -m unittest discover -s tests -p test_cleanup_generated.py -v
```

实际执行清理前会核验源码已提交且与远端 `main` 一致、游戏与启动器已退出、运行资源与存档摘要通过；清理记录保存保留包的路径与 SHA-256，并在清理后二次校验包摘要。
