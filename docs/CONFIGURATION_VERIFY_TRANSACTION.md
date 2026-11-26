# 入口预检恢复显示配置（2026-10-15）

## 1. 问题复现

共享入口 `StartShared.ps1 -VerifyOnly` 此前会在调用原生预检前写入候选显示 INI，但检查结束后未恢复原文件（验证器失败时同样遗留候选 INI）。基于微型自有配置与仅接受 `--verify-only` 的验证器 EXE 的集成测试复现了该缺陷：`b'owned wide4k\r\n' != b'owned baseline\r\n' : VerifyOnly left the selected candidate INI in game data`。

## 2. 事务化修复

在语言无关设置模块中新增 `Invoke-EnhancementDisplayTransaction`，在共享互斥锁保护下执行：

1. 将原显示 INI 读入内存，候选 INI 经同目录临时文件原子替换生效。
2. 原生预检仍面对与所选模式匹配的候选配置，不跳过任何版本或摘要守卫。
3. `VerifyOnly` 无论成功或异常均在 `finally` 中恢复原字节；正常启动则保留所选配置。
4. 若预检期间外部进程将 INI 改写为第三种内容，则保留外部修改并报错，不盲目覆盖。
5. 拒绝目录或重解析点类型；临时文件仅在替换期间存在，不留永久备份。

> [!NOTE]
> PowerShell 5.1 调用 `File.Replace` 时，空备份路径参数须传 `[NullString]::Value`（直接传 `$null` 会被绑定为空路径并报错）。此外，本事务仅覆盖游戏显示 INI，预检仍会更新 `cache/` 中的 `profile.bin` 与验证器日志。

## 3. 验证与实机核对

```powershell
python -m unittest discover -s tests -p test_configuration_verify_transaction.py
```

6 项回归覆盖成功恢复、失败恢复、正常启动保留配置、外部修改保护以及真实共享脚本的成功/失败路径。使用 `runtime/Configure.cmd` 切换模式并点击“检查入口”时，预检应通过且游戏显示 INI 保持原值；仅在点击正常启动后才生效新配置。
