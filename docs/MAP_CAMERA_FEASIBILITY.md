# 地图与自由视角接入调查

> [!NOTE]
> 2026-10-14 起第一帧实例投影、区域大/小图候选与渲染层环绕视角候选均已实现，最新进展详见 [区域地图候选](MAP_OVERLAY_CANDIDATE.md) 与 [环绕视角候选](FREE_VIEW_CANDIDATE.md)。本文保留早期格式调研起点。

## 1. WRD 地图格式首轮解析

- 安装样本含 176 个 `MAP/*.wrd`、597 个 `Field/*.fld`、99 个 `Camera/*.cam`。
- `MCAlpha.dll`（SHA-256 `5c701de93af6267b959c49e6927bee525bc0f3c68c8c6f51413515d13809d427`）地图加载器 RVA `2a723` 读取 `Map\%04d.wrd`；头加载器 `190ff` 读 108 字节头（`+104` 为纹理数），随后逐纹理读 12 字节字段、28 字节记录与 `dimension² × 3` 像素，接 256 字节保留区后进入静态网格（顶点 `stride=28`）、三角索引（`3 × u16`）、64 字节动画矩阵与尾表（纹理变体计数见 `1a190`）。
- `tools/resource_wrd.py` 只读解析并通过全部 169 份 `1.400000` 版本文件（初轮显式拒绝 7 份 `1.300000` 文件）；新增 8 项格式回归，`0009.wrd` 解析得 1,939 顶点、694 三角形。

```powershell
python tools/resource_wrd.py --input build/disc-gate-game/MAP/0009.wrd --output build/map-research/0009.json --preview build/map-research/0009.svg
```

## 2. 早期开放问题

初轮原始网格预览尚未应用实例变换、楼层分离、碰撞与区域连接，不可直接当作可行走地图；自由视角渲染层接入需额外处理原相机剔除、角色恢复与探索/剧情/战斗切换。
