# MID-3D

[English](README.en.md) · [全部下载](https://github.com/CZJ-HEART/MID-3D/releases/tag/v1.0.0) · [灯塔示例](models/U74/README.md) · [CC BY 4.0](LICENSE)

**《视界回声·无垠》的 93 组科幻模型**，由 **MID（CZJ-HEART）** 制作。从云端的浮空艇到海底的巨兽遗骸，每组都可以单独下载，包含可编辑的 Blender 工程、三档可见模型和独立碰撞网格。

**先试一个**　[夜萤湾灯塔](https://github.com/CZJ-HEART/MID-3D/releases/download/v1.0.0/U74-Firefly-Bay-Lighthouse.zip) · [银涡云鳐](https://github.com/CZJ-HEART/MID-3D/releases/download/v1.0.0/U47-Sky-Ray.zip) · [云城浮空艇](https://github.com/CZJ-HEART/MID-3D/releases/download/v1.0.0/U41-Cloudship.zip)

## 按主题浏览

点击图片进入图册。每组有三张预览图、三角面数量和独立 ZIP 下载链接。

| [![轨道港与空间站](previews/U06/U06-1.jpg)](catalog/orbital.md) | [![浮空城与飞行器](previews/U41/U41-1.jpg)](catalog/clouds.md) | [![异星生物与化石](previews/U47/U47-2.jpg)](catalog/life.md) |
|:---:|:---:|:---:|
| **[轨道港与空间站](catalog/orbital.md)** · 9 | **[浮空城与飞行器](catalog/clouds.md)** · 8 | **[异星生物与化石](catalog/life.md)** · 7 |

| [![望远镜与采冰设备](previews/U51/U51-2.jpg)](catalog/instruments.md) | [![冰原与极地观测](previews/U04/U04-1.jpg)](catalog/ice.md) | [![卫星与彗核](previews/U34/U34-1.jpg)](catalog/rings.md) |
|:---:|:---:|:---:|
| **[望远镜与采冰设备](catalog/instruments.md)** · 6 | **[冰原与极地观测](catalog/ice.md)** · 11 | **[卫星与彗核](catalog/rings.md)** · 7 |

| [![海岸与洞穴](previews/U67/U67-1.jpg)](catalog/coast.md) | [![森林与礁群](previews/U72/U72-1.jpg)](catalog/flora.md) | [![港口与船只](previews/U74/U74-1.jpg)](catalog/port.md) |
|:---:|:---:|:---:|
| **[海岸与洞穴](catalog/coast.md)** · 9 | **[森林与礁群](catalog/flora.md)** · 7 | **[港口与船只](catalog/port.md)** · 3 |

| [![火山与地热](previews/U62/U62-1.jpg)](catalog/lava.md) | [![风蚀地貌与晶体](previews/U93/U93-1.jpg)](catalog/salt.md) | [![盐城与天渠](previews/U90/U90-2.jpg)](catalog/canal.md) |
|:---:|:---:|:---:|
| **[火山与地热](catalog/lava.md)** · 12 | **[风蚀地貌与晶体](catalog/salt.md)** · 10 | **[盐城与天渠](catalog/canal.md)** · 4 |

## 使用方法

1. **下载**　在图册或 Releases 里选择模型的 ZIP。GitHub 绿色按钮 **Code → Download ZIP** 只包含目录、预览图和 U74 灯塔示例。
2. **编辑**　全部 93 份 `.blend` 已在 Blender 5.2.6 LTS 中独立打开。选中网格，按小键盘小数点聚焦。部分模型由分散的零件或标本组成，`model.json` 记录了包围盒中心。
3. **导入**　显示模型请从 `near`、`mid`、`far` 中选一档。`hull` 只用于碰撞检测。可见网格使用顶点色 `COLOR_0`。单位为米，Blender 以 Z 轴向上，glTF 以 Y 轴向上。重新定位时请整体移动各档网格和定位点。
4. **布置场景**　下载的是静态资产。水面、天气、运动和游戏专用着色器需在自己的引擎中设置。大型地形建议先加载远景版。

[灯塔示例](models/U74/README.md) 可对照查看模型渲染与游戏里的实际效果。

<details>
<summary>用 GitHub CLI 一次下载 93 个 ZIP（约 4.56 GB）</summary>

安装并登录 [GitHub CLI](https://cli.github.com/) 后，在空文件夹中运行下列命令。它也会下载校验清单。

```sh
gh release download v1.0.0 --repo CZJ-HEART/MID-3D --pattern "U*.zip" --pattern "SHA256SUMS.txt"
```

</details>

## 授权与署名

**MID（CZJ-HEART）** 以 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh-hans) 授权本库模型。可以商用、修改和再分发。请在作品说明或致谢中保留作者、来源和许可链接，有修改时注明改动。游戏代码、音乐及实机截图中的其他场景不在模型授权范围内。

> MID-3D · MID（CZJ-HEART） · https://github.com/CZJ-HEART/MID-3D · CC BY 4.0 https://creativecommons.org/licenses/by/4.0/

[许可全文](LICENSE) · [下载包校验值](https://github.com/CZJ-HEART/MID-3D/releases/download/v1.0.0/SHA256SUMS.txt) · [模型数据表](catalog.json)
