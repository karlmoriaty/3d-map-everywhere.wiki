# 3D 地图作品集

十张能直接在浏览器里走进去的 3D 场景。点开链接就能逛，不用下载、不用安装。

在线入口：[karlmoriaty.github.io/3d-map-everywhere](https://karlmoriaty.github.io/3d-map-everywhere/)

## 地图一览

| 地图 | 试玩 | 渲染 / 特色 |
| :--- | :--- | :--- |
| 🎄 圣诞快乐 | [进入](https://karlmoriaty.github.io/3d-map-everywhere/play/merry-christmas-miss-ranran/) | Three.js + SparkJS 高斯泼溅、Web Audio 实时合成 |
| 🏙 山城重庆 | [进入](https://karlmoriaty.github.io/3d-map-everywhere/play/myhometown-chongqing/) | Three.js，1:150 三层剖面、三档气候、程序化原声 |
| 🍥 一乐面馆 | [进入](https://karlmoriaty.github.io/3d-map-everywhere/play/narutouzumaki-house/) | Three.js r160 内嵌，体素建模，代码生成全部资产 |
| 🌸 樱花街角 | [进入](https://karlmoriaty.github.io/3d-map-everywhere/play/kyoto-street/) | Three.js，模块化资产按需加载、五种天色 |
| 🕍 科隆教堂 | [进入](https://karlmoriaty.github.io/3d-map-everywhere/play/colognecathedral-germanylegacy/) | Three.js，真实尺寸（1 单位 = 1 米）、昼夜照明 |
| ⛪ 奇迹再现 | [进入](https://karlmoriaty.github.io/3d-map-everywhere/play/great-miracle/) | Three.js，1882–2026 时间线生长动画 |
| 🍜 木叶祭典 | [进入](https://karlmoriaty.github.io/3d-map-everywhere/play/konoha-night-festival/) | Three.js + Draco 压缩模型、烘焙光照 |
| 🌃 赛博朋克 | [进入](https://karlmoriaty.github.io/3d-map-everywhere/play/futuredream-street/) | 原生 WebGL 2，程序化几何/贴图/字形，单文件离线 |
| 🫧 海底世界 | [进入](https://karlmoriaty.github.io/3d-map-everywhere/play/atlantis-resort/) | Three.js，水面着色器、烘焙光照、第三人称漫游 |
| 🏮 三坊七巷 | [进入](https://karlmoriaty.github.io/3d-map-everywhere/play/ordinary-alley/) | Three.js + OpenStreetMap 数据驱动 |

## 快速开始

在线直接点上面链接。本地运行需要 Node.js 22.12+：

```bash
npm ci
npm run dev
```

终端会打印本机地址。也可以只跑某一张：

```bash
cd maps/atlantis-resort && npm install && npm run dev
```

`maps/` 下每个目录都是独立项目，可单独开发。

## 设计原则

- **纯静态**：零后端、零数据库，构建产物丢到任何静态托管就能跑
- **零外部依赖**：所有 JS、CSS、贴图、字体都在仓库内，无 CDN、无 Google Fonts、无地图瓦片服务，断网可用
- **独立部署**：每张地图都能单独打开；`play/<目录>/` 是统一试玩路径

## 加一张新地图

1. 在 `maps/` 下建英文小写目录（只用小写字母、数字、连字符），放入可构建的网页源码和运行素材
2. 目录内放 `package.json` 和 `map.json`；`npm run build` 需输出 `dist/index.html` 并用相对资源路径；封面图放 `images/`
3. 根目录运行 `npm run build`，首页目录、章节、试玩路径自动产生。`map.json` 的 `added` 日期决定展示顺序

## 发布

仓库 **Settings → Pages** 选择 **GitHub Actions** 作为源。推送到 `main` 后，工作流自动构建作品集和全部地图。

## 许可

网页源码 MIT；地图运行资产和第三方素材依各自条款。详见仓库的 `LICENSE` 和 `ASSETS.md`。
