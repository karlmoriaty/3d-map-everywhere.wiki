# 素材与许可

## 代码许可

网页源码采用 **MIT 许可证**，版权 © 2026 karlmoriaty。仓库根目录有 `LICENSE`，构建后会复制为 `dist/LICENSE.txt`。

地图的运行资产与第三方素材依各自条款使用，不完全跟随 MIT。

## 第三方素材清单

### 海底世界（Atlantis Resort）

| 素材 | 来源 / 条款 |
| :--- | :--- |
| 主角、海马、螺旋摩托、小丑鱼 | 基于 GPT 生成图片，经 codex 生成 3D 模型 |
| 主角运行动画 | Mixamo（Adobe） |
| 渲染库 | Three.js（MIT）、three-mesh-bvh（MIT）、Draco（Apache 2.0） |

### 木叶祭典（Konoha Night Festival）

| 素材 | 来源 / 条款 |
| :--- | :--- |
| 场景、模型、贴图、截图 | 作者的木叶村工程 |
| 角色与作品标识 | 版权归原权利人岸本齐史；本项目为同人作品 |
| 部分地面 / 建筑 / 树皮基础纹理 | Poly Haven，CC0 |
| 部分材质纹理 | codex AI 生成 |
| 运行动画 | Mixamo |
| 渲染库 | Three.js、Draco |

### 三坊七巷（Ordinary Alley）

| 素材 | 来源 / 条款 |
| :--- | :--- |
| 街巷与建筑轮廓 | OpenStreetMap 快照，© OpenStreetMap contributors，ODbL |
| 20 张实景照片 | Wikimedia Commons，CC BY-SA，作者与来源见 `public/data/photos.json` |
| TopoExport 补充轮廓 | Overture Buildings 2026，未经实地测绘核实 |

照片只做尺寸优化与 JPEG 压缩；预览是容器裁切。照片**不属于**代码的 MIT 许可范围。

### 程序化生成部分

以下地图的几何、纹理、着色器与音效均由代码生成，无外部素材文件：

- 赛博朋克：全部几何 / 贴图 / 字形 / 音效，原生 WebGL 2
- 山城重庆：几何、Canvas2D 纹理、GLSL 着色器、PMREM 环境贴图、WebAudio 音效
- 樱花街角：全部 Canvas2D 程序化贴图，无外部图片
- 一乐面馆：体素模型、纹理、粒子全部代码生成
- 圣诞快乐：音效由 Web Audio API 实时合成；3D 玩偶由 GPT-image 生成后经 `@gltf-transform` 简化与 WebP 压缩

## 原创声明与边界

- 三坊七巷是**风格化建模**，不是摄影全景，也不是测绘级实景；近似坐标标注"位置示意"，虚线路线表示参观顺序而非实地导航。
- 樱花街角的店名「サクラ・マート」、招牌文案、海报、商品包装与瓶身标签**全部自创**，不指向或复制真实品牌。物件尺寸为构图与可读性调出，不作尺寸依据。
- 奇迹再现的时间线依据公开里程碑组织，阶段间生长为示意性插值；局部雕饰为概括性重建。"规划全貌"是设计愿景，不承诺竣工日期。
- 科隆教堂按官方建筑尺寸建模，但周边街区为艺术化环境设计。

完整信息见仓库的 `ASSETS.md`、`LICENSE` 与各地图 README。

**返回**：[Wiki 首页](Home) · [地图图鉴](Map-Guide)
