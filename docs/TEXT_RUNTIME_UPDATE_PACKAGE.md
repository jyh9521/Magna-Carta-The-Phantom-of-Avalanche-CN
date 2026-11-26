# 文本与对话运行模块小更新包

## 构建方式

构建器读取部署后的共享运行目录及同次部署记录 `changes.json`（格式与 `tools/update_configuration_runtime.py` 一致：相对路径映射到 `before`/`after` SHA-256，原文件保存在记录目录的 `original/` 下），核验两侧摘要后仅打包实际变化文件：

```powershell
python tools/build_text_runtime_update.py --runtime runtime --record build/text-dialogue-repair/deployment --output dist/text-runtime-update.zip
```

输出须为新的独立 ZIP 路径。包内 `Update.cmd` 调用 Windows PowerShell，玩家无需安装 Python：

- **自有模块**：`modules/` 下的 DLL、`workspace_launcher.exe` 与 `runtime.json` 以完整文件交付。
- **商业资源增量**：采用 `MCD1` 稀疏替换增量格式（小端 `u64` 目标长度，后接重复的 `u64` 偏移、`u32` 长度与替换字节），仅保存最长 4,096 字节的差异段，未变化区间依赖玩家现有文件；拒绝包含整个目标资源字节的退化增量。
- **允许路径白名单**：仅限 FPB、固定 `ITM`/`ABI`/`SGI`/`CHA` 表、`MCAlpha.dll` 文本槽修改及 BGR 图片提示修改，不触碰字库、影视、存档或设置。

## 安装与回滚命令

解压后对目标共享运行目录执行：

```powershell
./Update.cmd -Action Verify -Runtime "D:\Games\MagnaCarta-Runtime"
./Update.cmd -Action Install -Runtime "D:\Games\MagnaCarta-Runtime"
./Update.cmd -Action CheckInstalled -Runtime "D:\Games\MagnaCarta-Runtime"
./Update.cmd -Action Rollback -Runtime "D:\Games\MagnaCarta-Runtime"
```

- **`Verify`**：仅校验原状态、载荷与重建结果，不写入磁盘。
- **`Install`**：全量预检后，先将待修改文件备份至运行目录 `.text-runtime-update/original/`，再原子替换各文件并写入安装标记。
- **`CheckInstalled`**：核验安装标记与所有目标摘要。
- **`Rollback`**：在全部目标与备份通过摘要预检后恢复原字节，并移除原目录不存在的新增自有模块；备份与回滚标记保留作记录。同一更新包仅在精确回滚且旧备份再次通过摘要校验后允许重新安装，不静默覆盖其他包的更新记录。

任何后续文件漂移、未知版本、符号链接、重复路径或损坏载荷均会被拒绝；玩家安装后变更的存档与配置不在白名单内，回滚时自动保留。

## 自动化验证

```powershell
python -m unittest discover -s tests -p test_text_runtime_update.py -v
```

测试基于合成资源实际调用 Windows PowerShell，覆盖只读预检、安装、安装校验、精确回滚、新增模块清理、存档/设置保留、损坏载荷/备份、安装前后漂移、非法路径与损坏增量。实际对话与提示显示效果仍需实机验收。
