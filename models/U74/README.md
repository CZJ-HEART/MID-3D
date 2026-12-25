[← 回到总目录](../../README.md)

# MID-3D · 夜萤湾灯塔

[English](README.en.md) · [下载灯塔 ZIP](https://github.com/CZJ-HEART/MID-3D/releases/download/v1.0.0/U74-Firefly-Bay-Lighthouse.zip) · [CC BY 4.0](../../LICENSE)

**U74** 是《视界回声·无垠》里一座可以从中间飞过去的灯塔。两条弧形支架托起灯室，外侧的检修舱沿导轨爬升。站在海面上看，塔身在夜空里圈出一扇窗。

![夜萤湾实机画面，战机从水面飞向拱桥和灯塔](../../previews/harbour.jpg)

*实机画面展示灯塔在港口中的位置。下载包只含灯塔模型，战机、海面、港区、天空和动态光束属于游戏场景。*

## 模型预览

| 塔身与桩基 | 灯室与透镜 | 检修舱与导轨 |
|:---:|:---:|:---:|
| ![完整灯塔](../../previews/tower.jpg) | ![灯室特写](../../previews/lens.jpg) | ![检修舱特写](../../previews/arch.jpg) |

以上三张图由仓库内的 Blender 工程渲染。点击图片可查看大图。

## 选择文件

编辑模型请打开 [U74.blend](U74.blend)。工程保留 71 个网格对象、灯光、相机和定位点，已在 Blender 5.2.6 LTS 中独立打开，无需另找贴图。

导入游戏引擎时，先选一个可见模型。需要碰撞检测时再添加碰撞网格。

| 文件 | 用途 | 三角面 |
|---|---|---:|
| [U74-near.glb](U74-near.glb) | 近距离穿越、特写 | 118,680 |
| [U74-mid.glb](U74-mid.glb) | 中距离飞行 | 59,132 |
| [U74-far.glb](U74-far.glb) | 远景轮廓 | 25,286 |
| [U74-hull.glb](U74-hull.glb) | 碰撞网格，无材质，建议隐藏 | 25,286 |

## 导入提示

- **找不到模型**　工程保留了港区世界坐标。Blender 中选中网格，按小键盘小数点聚焦。塔基参考点为 `(1256, 2788, 0)` 米，glTF 中对应 `(1256, 0, -2788)` 米。移回原点时请一起移动模型与定位点。
- **颜色不对**　可见模型使用顶点色。Blender 中切换到材质预览，或在引擎中让材质读取 `COLOR_0`。
- **比例与方向**　单位为米，Blender 使用 Z 轴向上，glTF 使用 Y 轴向上。

## 许可与署名

[**MID（CZJ-HEART）**](https://github.com/CZJ-HEART) 以 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh-hans) 授权本仓库中的灯塔模型。可以商用、修改和再分发。请保留作者、来源和许可链接，修改后注明改动。预览中的其他游戏内容不在模型授权范围内。

可复制这行放进作品的致谢或说明中。

> 夜萤湾灯塔 U74 · MID（CZJ-HEART） · https://github.com/CZJ-HEART/MID-3D · CC BY 4.0 https://creativecommons.org/licenses/by/4.0/

[完整许可文本](../../LICENSE)
