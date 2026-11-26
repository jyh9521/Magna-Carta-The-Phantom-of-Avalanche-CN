# 首轮样本审计与 PixelFormat 启动错误定位（2026-10-12）

## 1. 隔离副本与核心版本指纹

原版安装目录只读，完整复制到隔离工作区 `build/runtime/game/`（11,784 个文件、2,669,674,586 字节，复制前后清单与哈希一致）：

| 文件 | 字节数 | SHA-256 |
| --- | ---: | --- |
| `MagnaCarta.exe` | 45,056 | `be2ae107373835defc6ec33643eaf435dcc5c882ea0b6e3c47032cd013690651` |
| `MCAlpha.dll` | 1,089,536 | `79e4c3d6af4afb2b75367a2b26fd8450ad25fa9f738612ea96809e312d33cb6f` |
| `Drv/AsrD3DDrv.dll` | 155,648 | `27db21dee7dde8ca3463e11fab57cc0b7cf6a7ed3338c950b6b1181eed7959ed` |
| `Drv/AsrGlDrv.dll` | 45,056 | `ad6b5cafdcebcecf41754dbd0b225fe898a08282b917c2205a00da4317ca4e46` |
| `MCV104a.exe` | 5,500,831 | `527ec4ae3fce5b9dc03e5af338a397c413e74af3a24397fe0dff9e2452ffd4e0` |

- `MCV104a.exe`（ZIP 自解压容器，882 条目）与安装目录对比：878 项一致，3 项不同（`Net.dll`、`Protocol.dll`、`Replacer.dll`），1 项未安装（`MCAutoCopy.exe`）。
- 全部 18 个 EXE/DLL 均为 **x86 PE32**；`AsrD3DDrv.dll` 导入 `DDRAW.dll`，`AsrGlDrv.dll` / `Asr3dfxGl.dll` 导入 `OPENGL32.dll` / `GLU32.dll`；`MCAlpha.dll` 导入 Bink 1.2a 与 Miles 6.1a。

## 2. `Cannot Match PixelFormat` 启动错误定位

挂载最小镜像直接启动原版报错 `Unknown Error - Cannot Match PixelFormat`：

- 该错误字符串位于 `AsrGlDrv.dll` 与 `Asr3dfxGl.dll`，不存在于 `AsrD3DDrv.dll`。
- 注册表虚拟化位置保存 52 字节 `MCSetting`（默认 offset 1 为 `1` 即 OpenGL，分辨率 640×480×16）；`MCAlpha.dll` RVA `0x961A` 读取 offset 1，`1` 选 OpenGL、`0` 选 Direct3D。
- `tools/runtime_settings.py` 将 offset 1 由 `01` 改为 `00` 生成 Direct3D 候选（其余 51 字节不变），后续经隔离会话成功加载 Direct3D 分支（见 [RUNTIME_ISOLATION.md](RUNTIME_ISOLATION.md)）。

## 3. 光盘镜像、保护组件与文本资源概览

| 镜像 | 字节数 | SHA-256 |
| --- | ---: | --- |
| CD1 | 568,008,704 | `4b7a5c26687b9214c61f5d2da8830d82407c30c7ee33201e4e09ab9b21aada95` |
| CD2 | 689,387,520 | `6b1838e45dcce643be973ad95508354b930f26009325716b505a4cd390adba94` |
| CD3 | 681,816,064 | `f289cf84d88b212adfa82e1e2277959c855dd9c2ba2c3c149a2552129ec07088` |
| CD4 | 674,539,520 | `af768a772fbf20326e8077aa751e56cb2b8aff33be0f17c90dd39a56ca0e03fa` |
| CD4 最小镜像 | 925,696 | `e5973103419e58eee72a06daa7ee2721b7cdfad88de1a96d656a80bb24b20c0b` |

- 完整 CD4 卷标 `MAGNA_CARTA_CD_4`（含 `MC_03` 标记与 2,722 条目，其中 2,710 项与安装一致）；最小镜像卷标 `MC_PLDSK`（`pycdlib 1.14.0` 因双字节序字段拒绝解析）；`MCBeta.dll` / `protect.dll` 标记为 Star Force 保护模块。
- 首轮资源统计：FPB 606 文件 / 3,524 记录（183 空表，原样往返 606/606 一致且严格 CP949 解码通过）、ITM 88 / ABI 205 / SGI 87、BGR 422 文件、Font 6 文件（`Chi0/1`、`Eng0/1`、`Kor0/1`）。参考 `Nejuf/magnacarta` `9ce77cace0d717f5ad75bb2910517802e55932c8` 后以 Python 独立实现全部解析器，17 项单测与 48 项文档检查通过。
