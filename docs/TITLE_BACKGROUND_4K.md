# 4K 标题背景扩展候选

在确认前序标题坐标无误后，本轮独立扩展 16:9 标题背景，输出至 `build/title-background4k-game`，保持既有的 `advanced-display-game` 目录与运行库不变。

## 离线重建

```powershell
python tools/build_title_background.py --source build/disc-gate-game --native build/advanced-display-native/Release --locale locales/zh-CN --output build/title-background4k-game
```

输入背景参考实机截图将深青/灰橄榄色旋涡布纹与暗色装饰自然延展至 16:9（原图 `1672×941`，经离线 Lanczos 重采样至 `3840×2160` 母图）；现有透明中文主标作为独立层等比合成，不修改按钮资产。可复现配置位于 `locales/zh-CN/title-background-plan.json`，锁定背景源、透明字标与 12 份原资源的 SHA-256，构建无网络依赖。

## 显示与纹理切分路径

独立入口通过 `StartTitle.ps1` 校验 12 项标题资源 SHA-256 后设置 `MC_TITLE_BACKGROUND4K`，底层继续由 `StartAdvanced` 校验引擎、驱动与运行库（脚本采用 `.NET` SHA-256 实现，不依赖 `Get-FileHash` 模块自动加载）。

- 两套标题布局维持各 6 个 BGR 节点（`0357`–`0362` 与 `0363`–`0368`）。母图切分为重叠的 `2048×2048` 纹理（源 `x = 0 / 1280 / 2560`，`y = 0 / 1080`），重叠区取自同一母图、边缘透明填充，避开单张 3840 纹理上限（每组未压缩纹理约 96 MiB）。
- 仅在布局 `209`/`210` 初始化时设置节点 `x`/`y` 与 `+40`/`+44` 等比缩放（`scale = 物理宽度 / 2880`，即原 4:3 高度 / 2160），保留 `z` 与其余节点；16:9 下铺满宽屏，4:3 下按母图中心裁切；关闭该标志时恢复既有的 `107`/`134` 偏移。按钮沿用原布局与点击命中逻辑。

受控离线验证已导出 `3840×2160`、`1920×1080`、`1280×720`、`640×480` 与 `800×600` 预览，核对居中裁切、重叠区逐像素一致、透明边缘、源漂移拒绝、旧标志回退及原生缩放恢复。

## 验收与回滚

- 使用目录中的 `Play-wide4k.cmd` / `Play-combined.cmd` 验证 16:9 背景延展，使用 `Play-render4k.cmd` / `Play-baseline.cmd` 验证 4:3 居中裁切。
- 检查标题左右背景自然延伸、无黑边或拼接缝、字标比例与按钮点击正常，并测试进入游戏后再返回标题。
- 关闭游戏后运行 `Rollback-title.cmd` 可恢复 12 份原标题资源并关闭 HD 标志；完整摘要与独立副本回滚记录见 `build/title-background4k-final/VERIFICATION.txt`。

## 英韩装饰文字迭代记录

### 1. 英韩装饰名称重绘

交叉检索确认本作（2001 年 PC 版）英文名为 `MagnaCarta: The Phantom of Avalanche`（亦作 `Magna Carta`），韩文名为 `마그나카르타 ~눈사태의 망령~`（参考：[Wikipedia](https://en.wikipedia.org/wiki/Magna_Carta%3A_The_Phantom_of_Avalanche)、[GameMeca 报道](https://www.gamemeca.com/view.php?gid=119517)、[设定集书目](https://www.aladin.co.kr/shop/wproduct.aspx?itemid=316586073)）。重绘版以低对比暗色衬线 `MAGNACARTA` / `THE PHANTOM OF AVALANCHE` 与韩文书法替代随意墨迹，保留旋涡布纹与前景中文标题、按钮及原生代码不变。

`tools/refresh_title_background.py --workspace build/title-background4k-game --replacement build/title-names4k-game` 在校验新旧 12 项资源、来源一致性、母图 SHA 与启动互斥锁后，仅替换标题资源与预览并逐项备份上一版 HD 背景（`Restore-previous-background.cmd` 恢复上一版 HD，`Rollback-title.cmd` 恢复最初标题）；验证记录见 `build/title-names4k-evidence/VERIFICATION.txt`。

### 2. 纠正英韩名称相对位置

根据原图对照反馈，移除误置于左半幅的韩文并恢复布纹：英文保持在右后方上层，韩文改为从 `MAGNACARTA` 的 `N` 附近下方起笔并沿同一斜向向右展开。布局意图记录在 `layout_intent` 字段中（验证记录见 `build/title-name-alignment-evidence/VERIFICATION.txt`）。

### 3. 韩文小字校正与旋涡曲面形变

按反馈将背景韩文副标题校正为 `눈사태의 유령`（网页检索原名保留为 `reference_korean_from_web` 历史字段），并将平面斜贴文字重绘为顺应布纹的非线性 S 形曲面形变，笔画随褶皱局部拉伸、收缩、倾斜并渐隐（设计意图记录在 `typography_treatment` 字段）。

后续更新标题资产无需复制整套游戏，可仅导出资产并刷新：

```powershell
python tools/build_title_background.py --assets-only --source build/disc-gate-game --locale locales/zh-CN --output build/title-vortex-assets
python tools/refresh_title_background.py --workspace build/title-background4k-game --replacement build/title-vortex-assets
```

`--assets-only` 仅生成 12 份纹理、母图、预览与摘要清单（验证记录见 `build/title-vortex-evidence/VERIFICATION.txt`）。

## 游戏内模糊根因与修复：上传前纹理质量限制

实机截图显示 4K 标题背景与字标在游戏内出现明显像素化，与清晰度正常的离线 PNG 不符。

**静态分析（已验证）**：锁定 `Asura.dll`（SHA-256 `f81e7c458d43b77210311499b39b9be2c4895e3a3b356d2e848b6e84210d2557`）中，`ASRLoadTexture(CImage*)`（RVA `53341`）在 `5338f` 调用 `51dd2` 选择纹理尺寸，其质量表 `74fd0` 固定为 `512 / 256 / 128`；而引擎 BGR 加载点 `326e6` 固定传入 `quality = 1`。因此 `2048×2048` 纹理在上传设备前就被强制缩至 `256×256`（像素预算降至 `1/64`）。未更新驱动虚表 `1a5a8` 的 `+5d0` 函数 `9665` 仍会按设备能力上限约束最终尺寸。

**修复实现**：新增 `title_texture` 补丁，仅在 HD 标题标志开启时安装，且仅对满足“BGR 加载返回地址 `MCAlpha+326ec` + `2048` 方形输入 + `quality = 1`”的组合请求 `2048`，其余所有调用、尺寸与质量级别均走原选择函数；原质量表、驱动 `GetSuitableTextureSize` 与设备上限均不改动或绕过。安装前预检 PE 尺寸、原调用指令、BGR 导入槽与质量表，失败自动回滚。

**受控验证**：自有 x86 回放中，基线输出 `TITLE_TEXTURE_BASELINE FAIL source=2048 selected=256 pixel_budget=1/64`（退出码 `1`）；修正后 20 项检查全部通过，正常请求 `2048`，模拟 512 设备上限时仍正确回落至 `512`，其余纹理不受影响，回滚后恢复 `256`。实机日志新增 `TITLE_TEXTURE_REQUEST` 与 `TITLE_TEXTURE_DEVICE`（后者 `selected` 反映驱动按硬件能力选定的实际尺寸，预期为 `2048`）。

REA 静态证据 ID（`ASRLoadTexture`）：`ev_4109dfcafcfd4da775ac8fd7cd7c9a861759268766a4ede8abb198cf2bc1745c`（完整验证与备份见 `build/title-texture-resolution-evidence`）。
