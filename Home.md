# 3D 地图作品集 · Wiki

十张能直接在浏览器里走进去的 3D 场景。点开链接就能逛，不用下载、不用安装。

- **在线入口**：[karlmoriaty.github.io/3d-map-everywhere](https://karlmoriaty.github.io/3d-map-everywhere/)
- **源码仓库**：[karlmoriaty/3d-map-everywhere](https://github.com/karlmoriaty/3d-map-everywhere)
- **当前版本**：v0.3.3

> 本 Wiki 收录 README 之外的深度资料：逐图档案、构建流水线、契约字段、部署细节与踩坑记录。想快速上手请先读仓库根目录的 README。

## 目录

| 页面 | 内容 |
| :--- | :--- |
| [地图图鉴](Map-Guide) | 十张地图逐一的玩法、按键、技术要点与素材出处 |
| [技术架构](Architecture) | 构建流水线、`map.json` 契约、依赖矩阵、渲染技术分类 |
| [开发指南](Development) | 本地环境、命令、验证工具、跨平台注意事项 |
| [部署与发布](Deployment) | GitHub Pages 工作流、腾讯云镜像、CDN 缓存、主页卡片 |
| [素材与许可](Assets-Licensing) | 第三方素材、授权条款、原创声明 |
| [常见问题](FAQ) | 浏览器要求、离线可用、加载速度、移动端支持 |

## 30 秒了解这个项目

**它是什么**：一个纯静态的 3D 场景作品集。十张地图各自是独立项目，构建后由根脚本统一收拢成一个站点。

**技术底色**：九张用 Three.js，一张（赛博朋克）用原生 WebGL 2 从零手写。几何、纹理、着色器、音效尽可能程序化生成，避免外部素材依赖。

**三条硬约束**：

1. **纯静态** — 零后端、零数据库，构建产物丢到任何静态托管即可运行
2. **零外部依赖** — 无 CDN、无 Google Fonts、无在线地图瓦片；两个单文件教堂甚至把 Three.js 本身也内嵌了
3. **独立部署** — 每张地图既能单独打开，也能作为作品集的一章

## 快速开始

```bash
npm ci
npm run dev
```

需要 Node.js 22.12+。详细命令与单图开发见[开发指南](Development)。

## 一张图看构建链路

```
maps/<slug>/map.json  ──┐
maps/<slug>/src/*     ──┼─→ 各图 npm run build → dist/
maps/<slug>/images/*  ──┘                         │
                                                  ├─→ play/<slug>/   场景
site/index.html + renderGallery ──────────────────┼─→ media/<slug>/   封面
                                                  └─→ index.html     首页
```

细节见[技术架构](Architecture)。
