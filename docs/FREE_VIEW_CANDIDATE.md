# 渲染层环绕视角候选

> [!NOTE]
> 自由视角属于研究性候选功能，正式 v1.0 已归档且默认关闭。

## 1. 实现与验证范围

- **开关与边界**：`MC_FREE_VIEW=1` 接入已锁定的相机 `LoadMatrix`/`Multiply` 路径，仅传递局部矩阵副本，不写入 `activeCamera+80`、角色、碰撞或存档；失焦、相机身份变化或计时世代变化时自动重置，UI 投影及其他矩阵不受影响。
- **离线验证**：纯数学样本 19 项 + 驱动槽完整动作样本 57 项通过（覆盖开启视角、原相机不变、F7 复位与关闭恢复）。候选固定搭配 4K 宽屏 / 60Hz 完整动作（关闭纹理生命周期候选以防叠加）。

## 2. 已知限制与操作方式

- 本候选为基于原相机观察轴前方 400 单位枢轴的**环绕视角**（非自由飞行）；未替换原引擎场景剔除、近裁剪与遮挡，转动后可能出现边缘模型缺失。
- **探索场景快捷键**（需开启 NumLock）：`F6` 开关、`F7` 关闭并复位；按住 `Ctrl+Alt` 配合小键盘 `4/6` 环绕（±120°）、`8/2` 俯仰（±70°）、`+/-` 缩放距离（16–4,096 单位）。
- 历史独立生成入口：`python tools/prepare_free_view_trial.py --workspace build/configurable-modern-game --native build/advanced-display-native/Release --output build/free-view-runtime`（提供 `Play-free-view.cmd` 与 `Play-without-free-view.cmd` 对照）。
