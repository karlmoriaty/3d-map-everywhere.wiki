# 技术架构

## 构建流水线

根脚本 `scripts/build.mjs` 把十个独立项目收拢成一个静态站点。流程：

1. **扫描** `maps/` 下所有合法 slug 目录（正则 `^[a-z0-9]+(?:-[a-z0-9]+)*$`）
2. **读取并校验** 每个 `map.json`：必填字段、日期格式、views 数组、图片文件名、图片实际存在
3. **构建每张地图**：在该地图目录内执行 `npm run build`（直接在目录内跑，不依赖 `npm --workspace`，因为 FAT32 盘无法建立 workspace 符号链接）
4. **分装**：地图构建产物 → `dist/play/<slug>/`；声明的封面与场景图 → `dist/media/<slug>/`
5. **渲染首页**：`site/index.html` 模板 + `renderGallery()` 注入章节目录 → `dist/index.html`
6. **原子发布**：先 rename 旧 `dist` 到备份，再 rename 新产物到 `dist`；失败则回滚

产物结构：

```
dist/
├── index.html            作品集首页（章节目录由 map.json 生成）
├── play/
│   ├── atlantis-resort/  每张地图的构建产物
│   └── ...
├── media/
│   ├── atlantis-resort/  该图声明的封面与场景图
│   └── ...
├── LICENSE.txt
└── assets/               首页自身资源
```

## map.json 契约

每张地图必须提供。字段与校验规则：

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `title` | string | 英文名，如 `Atlantis Resort` |
| `name` | string | 中文短名，如 `海底世界` |
| `summary` | string | 一句话简介 |
| `added` | `YYYY-MM-DD` | 上线日期，决定首页展示顺序（升序） |
| `cover` | string | 封面图文件名，必须是本地 `png/jpg/webp` |
| `views` | array | 至少一张；每项含 `label` / `file` / `alt` |

校验失败会直接抛错并中止构建。完整示例见源码 `maps/atlantis-resort/map.json`。

**文件名约束**：`cover` 与 `views[].file` 必须匹配 `^[a-z0-9-]+\.(png|jpe?g|webp)$`，且文件真实存在于 `images/`。相对路径不允许。

## 依赖矩阵

| 地图 | 构建依赖 | 说明 |
| :--- | :--- | :--- |
| 樱花街角 | three, vite | TS 源码，102 个资产模块 |
| 山城重庆 | three, typescript, vite, vite-plugin-singlefile | 离线单文件 |
| 一乐面馆 | *无 package.json 依赖* | Node 内置模块打包，`three-r160.min.js` 是仓库内文件 |
| 圣诞快乐 | three, spark, gltf-transform, meshoptimizer, sharp, playwright-core, vite | 依赖最多 |
| 海底世界 | three, three-mesh-bvh, vite | |
| 木叶祭典 | three, vite | |
| 三坊七巷 | three, vite | |
| 科隆教堂 / 奇迹再现 / 赛博朋克 | *无* | 单文件 HTML，Three.js 已内嵌 |

CI（`pages.yml`）只对三个地图显式 `npm install`：`kyoto-street`、`ordinary-alley`、`myhometown-chongqing`。其余依赖由各自 `npm run build` 或根 `npm ci` 覆盖。

## 渲染技术分类

**Three.js 系（9 张）**

- 标准 WebGL 渲染器：海底世界、木叶祭典、樱花街角、科隆教堂、奇迹再现、一乐面馆、三坊七巷
- 高斯泼溅：圣诞快乐（SparkJS，`woobles.spz`）
- 单文件内嵌：科隆教堂、奇迹再现、一乐面馆

**原生 WebGL 2（1 张）**

- 赛博朋克：不依赖任何库，几何 / 贴图 / 字形 / 音效全部代码生成。单 HTML 离线可用。

**后处理**：UnrealBloom（圣诞、科隆）、自定义 toon 内核（樱花街角）、反射探针（圣诞的甲板反射）。

## 程序化生成策略

作品集尽量减少外部素材，手段包括：

- **Canvas2D 贴图**：樱花街角全部纹理、山城重庆路面与石材
- **GLSL 着色器**：雨滴涟漪、湿润路面、水波、霓虹倒影
- **Web Audio 合成**：圣诞快乐交互音效、山城重庆雨声与五声音阶旋律（零音频文件）
- **代码建模**：一乐面馆体素、赛博朋克街景、科隆石材细节

真实素材仅用于：高斯泼溅模型、Draco 压缩角色、OSM 地理数据、Wikimedia 实景照片。来源与许可见[素材与许可](Assets-Licensing)。

## 零外部依赖约束

2026-12-06 完成全量核验：十张地图**均无外部资源请求**。

| 类别 | 状态 |
| :--- | :--- |
| jsDelivr / unpkg / CDN | 0 |
| Google Fonts | 0（改用系统字体栈） |
| 在线地图瓦片 | 0（OSM 数据随站点打包） |
| 外部图片 / 音频 | 0（全部本地化或程序化） |

两个单文件教堂曾依赖 CDN，现已把 Three.js 及所需 addons 打成 IIFE 内嵌。详见[常见问题](FAQ)的相关条目。

## 已知工程取舍

**跨 chunk 的 tree-shaking 陷阱**：Webpack/Rollup 在模块拆到独立 chunk 后，副作用分析看不到其他 chunk 对实例属性的读取，可能删掉库构造函数里的赋值。圣诞快乐因此把 `manualChunks` 关掉，全部打成一个 3.5 MB chunk。详见[常见问题](FAQ)。

**FAT32 与 workspace**：构建脚本刻意不在根目录用 `npm --workspace`，而在每个地图目录内直接 `npm run build`，以兼容无法建符号链接的文件系统。

**返回**：[Wiki 首页](Home) · [地图图鉴](Map-Guide) · [开发指南](Development)
