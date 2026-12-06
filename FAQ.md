# 常见问题

## 需要什么浏览器？

支持 **WebGL 2** 的现代浏览器（Chrome / Edge 推荐，开启硬件加速）。十张图都已实测 WebGL 2 可用。

> "圣诞舱启动失败，请使用支持 WebGL 2 的浏览器并刷新"这句提示是**兜底文案**，并不一定是浏览器问题。`run()` 里任何异常都会显示它。该问题曾在 2026-12-06 真实出现，原因是打包器删掉了 `Reflector` 的相机属性，不是浏览器不支持。已修复。

## 能离线打开吗？

分两类：

- **单文件型**：科隆教堂、奇迹再现、赛博朋克、一乐面馆 —— 双击 HTML 即可，完全离线。其中赛博朋克是纯原生 WebGL 2，无任何外部资源；两个教堂和一乐面馆把 Three.js 内嵌了。
- **多文件型**：其余六张 —— 需通过 HTTP 服务打开（ES 模块和相对资源的限制），但资源都在本地，不联网也能跑。CI 构建的站点有 CDN，但页面本身无外部请求。

## 国内访问慢怎么办？

- 主站 GitHub Pages 在国内偶有波动
- 圣诞快乐有[腾讯云镜像](https://merry-christmas-godfather-d5gue4af7d05465c7.webapps.tcloudbase.com/)
- 所有地图都可以本地构建后自行托管，零后端零数据库

## 为什么有的图加载好几秒？

樱花街角的公开实测：公网暖机中位 **7.2–7.5 s**（800×500），本地 **6.15 s**（1600×900）。原因是：

- `import.meta.glob` 把资产切成约 100 个 lazy chunk，公网要上百次往返
- 首次加载有 shader / 磁盘缓存预热，冷启动首轮可读到 9.5–12 s

优化措施：启动即并发预热 chunk、装配期三个提交层批处理（形状原型归一 + 静止件合并 + 摆动件合并），把唯一几何从 10,432 压到 4,225。

## 移动端能用吗？

大部分支持触屏单指旋转、双指缩放。但体验因图而异：

- 樱花街角、奇迹再现、山城重庆、三坊七巷明确支持触控
- 圣诞快乐、赛博朋克偏桌面交互，手机可看但操作有限
- 地图普遍会按屏幕尺寸降低贴图分辨率与采样数

## 为什么某张图的字体看起来不一样？

为了消除 Google Fonts 依赖，奇迹再现改用系统字体栈：

```css
--serif: 'Cormorant Garamond', 'Songti SC', 'STSong', 'SimSun', 'Times New Roman', serif;
--sans: 'Noto Sans SC', 'PingFang SC', 'Microsoft YaHei', 'Hiragino Sans GB', sans-serif;
```

macOS 用宋体 / 苹方，Windows 用中易宋体 / 雅黑，视觉接近但不完全一致。

## 跨 chunk 的 tree-shaking 会毁掉库代码吗？

**会，而且真的发生过。**

2026-12-06 圣诞快乐线上启动失败：`deck.camera` 是 undefined。排查发现 CI 把 Three.js 拆成独立 chunk 后，Rollup 的跨 chunk 副作用分析看不到本页对 `Reflector` 实例属性的读取，把构造函数里的 `this.camera = new PerspectiveCamera()` 当成死代码删了。

**判定方法**：比对本地与线上产物的 chunk 结构。若库代码被拆到另一 chunk、且线上行为异常，优先怀疑这类误删。

**处理方式**：圣诞快乐关闭了 `manualChunks`，全部打成一个 3.5 MB chunk。代价是失去 Three.js 的独立缓存，但正确性优先。

**兜底**：代码里也加了 `if (!deck.camera) deck.camera = new T.PerspectiveCamera()`。注意这只救得了这一行——`Reflector` 内部的 `const virtualCamera = this.camera` 是构造时捕获的闭包变量，兜底改不到它。

## 怎么确认"零外部依赖"是真的？

三条都要查：

1. **源码 grep**：`importmap`、`@import`、`new URL()`、`https://`，不能只查 `src=`
2. **产物检查**：构建后的 HTML/CSS 里没有外部资源 URL
3. **运行时抓包**：无头浏览器监听 `Network.requestWillBeSent`，确认只有本站域名

⚠️ 抓包时**必须加 `--disable-extensions`**。浏览器扩展（如 Edge 内置的某些功能）会发起自己的请求，容易被误判成页面请求。

## 改了东西但页面没变？

按顺序排查：

1. 产物 hash 是否变了？没变 → 构建没读上新代码（本机可能是 safe-delete 中断了构建）
2. CI 是否 success？看 Actions 日志
3. CDN 缓存 `max-age=600`，加 `?cb=<timestamp>` 破缓存
4. 软刷新不够，试 `Ctrl + Shift + R`

## 个人主页的卡片为什么不更新？

那不是动态数据，是静态 SVG，需要 workflow 重新生成。详见[部署与发布](Deployment)。

**返回**：[Wiki 首页](Home) · [技术架构](Architecture)
