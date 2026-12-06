# 开发指南

## 环境要求

- **Node.js 22.12+**（CI 固定 22；樱花街角用 Vite 7 需要较新版本）
- npm 随 Node 安装即可
- 无需 Rust、无需全局构建工具

## 常用命令

仓库根目录：

```bash
npm ci          # 装根依赖
npm run dev     # 构建 + 启动预览（地址由终端打印）
npm run build   # 全量构建，输出到 dist/
npm run preview # 只启动预览
```

单独开发某张地图：

```bash
cd maps/atlantis-resort
npm install
npm run dev
```

每张地图都是独立项目，有自己的 `package.json`。部分地图（科隆教堂、奇迹再现、赛博朋克）是纯单文件，双击 `index.html` 即可打开，不需要构建。

## 各地图的构建特点

| 地图 | `npm run build` 产出 | 备注 |
| :--- | :--- | :--- |
| 山城重庆 | `dist/index.html` + `dist-wall/index.html` | 后者是离线单文件 |
| 一乐面馆 | `preview.html`（单文件） | 由 `shell.html` + `core.ts` 等打包生成 |
| 樱花街角 | `dist/`（Vite） | 默认不压缩，发布用 `npx vite build --minify` |
| 科隆 / 奇迹 / 赛博朋克 | 无构建步骤 | 源码即产物 |

> 一乐面馆的 `preview.html` 是**构建产物**，不要直接改它；改标题等模板内容要改 `shell.html`。

## 验证工具

作品集里有几套针对特定地图的深度验证工具，可作为写新地图时的参考。

**一乐面馆 · 碰撞审计**

```bash
cd maps/narutouzumaki-house
node audit-ramen.cjs
```

OBB + SAT 分离轴，覆盖 480.3 秒全周期 1921 个采样点，检查 240 个运动网格与 433 个静态障碍的穿模、互撞、越界。结果写进 `collision-report.json`。

**樱花街角 · 39 个无头脚本**（`tools/`）

```bash
npm run check            # 逐模块 import + build()，校验导出契约与几何有限性
npm run check:boot       # 无头启动：built、加载层摘除、无 pageerror
node tools/shoot.mjs --views=hero,store,interior   # 固定机位实拍
node tools/perf.mjs      # 8 秒真实拖拽，测交互帧率与 draw calls
node tools/flicker.mjs   # 逐帧亮度差，判定有无频闪
node tools/weather-check.mjs  # 真按键逐档切天气并断言状态
node tools/img-diff.mjs  # 与固定基线逐像素比对
```

`npm run check` 跑在 Node（`HAS_DOM === false`），不执行任何 canvas 代码——浏览器里的 `ReferenceError` 可能让资产静默消失而检查全绿。所以还需要 `check:placed` 对账落位表与场景实际资产。

**圣诞快乐 · 本地运行**

```bash
cd maps/merry-christmas-miss-ranran
npm run dev     # http://127.0.0.1:5173
npm run build
```

## 加一张新地图

1. 在 `maps/` 下建英文小写目录（只用小写字母、数字、连字符）
2. 放入可构建的网页源码与运行素材
3. 目录内放 `package.json` 和 `map.json`；`npm run build` 必须输出 `dist/index.html`，并用**相对资源路径**（`base: './'`）
4. 封面与场景图放 `images/`，文件名符合 `^[a-z0-9-]+\.(png|jpe?g|webp)$`
5. 根目录 `npm run build`，首页目录、章节、试玩路径自动产生

`map.json` 字段契约见[技术架构](Architecture)。

## 跨平台注意事项

**Windows + 本机 safe-delete**：`npm run build` 收尾可能报 `node-safe-delete-shim` trash 失败（exit=1），此时 `dist` 可能保留旧内容。处理办法：

- 先停掉占用 4173 端口的 preview 服务（Windows 锁目录会导致 `EPERM: rename dist`）
- 把 `maps/*/dist` 和 `.portfolio-build-*` 挪进临时目录，再重新构建
- CI 在 Ubuntu 上跑，不受此问题影响

**FAT32 盘**：根目录构建脚本故意不用 `npm --workspace`（该文件系统无法建符号链接），而是逐目录执行 `npm run build`。

**大小写不敏感的文件系统**：Windows 上改目录大小写要两步（先改成临时名，再改成目标名），直接 `Move-Item` 会报"参数错误"。

## 调试建议

- **验证"零外部依赖"**：无头浏览器必须加 `--disable-extensions`，否则扩展请求会被误判成页面请求。同时要检查 `importmap`、`@import`、`new URL()`，不能只 grep `src=`。
- **本地能跑线上崩**：优先比对两边构建产物的 chunk 结构。chunk 不同说明打包器行为有差异，见[常见问题](FAQ)。
- **CDN 缓存**：GitHub Pages `Cache-Control: max-age=600`。改完页面拿旧内容，先加查询参数破缓存或等 10 分钟，再怀疑代码。

**返回**：[Wiki 首页](Home) · [技术架构](Architecture) · [部署与发布](Deployment)
