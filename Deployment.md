# 部署与发布

## GitHub Pages 主站

站点：<https://karlmoriaty.github.io/3d-map-everywhere/>

配置位置：仓库 **Settings → Pages**，Source 选 **GitHub Actions**。

工作流 `.github/workflows/pages.yml`：

```yaml
on:
  push:
    branches: [main]
  workflow_dispatch:

concurrency:
  group: map-portfolio-pages
  cancel-in-progress: true
```

**build job**（ubuntu-latest，Node 22）：

1. `npm ci` — 根依赖
2. 三个地图额外 `npm install`：`kyoto-street`、`ordinary-alley`、`myhometown-chongqing`
3. `npm run build` — 全量构建十张图
4. `upload-pages-artifact` 上传 `dist/`

**deploy job**：`deploy-pages` 发布，环境 URL 写回页面。

`concurrency` + `cancel-in-progress` 保证连续推送时只跑最新一次，避免旧构建覆盖新构建。

Actions 全部用 commit SHA 锁定版本（如 `actions/checkout@3d3c42e...`），不用 floats tag。

## 腾讯云镜像

圣诞快乐另有一份 CloudBase 部署，供国内网络直连：

<https://merry-christmas-godfather-d5gue4af7d05465c7.webapps.tcloudbase.com/>

首次访问默认域名会显示测试域名提示，点「确定访问」进入。

## CDN 缓存

GitHub Pages 静态资源响应头：

```
cache-control: max-age=600
```

改完页面拿旧内容时：

1. 先等 10 分钟或加 `?cb=<timestamp>` 破缓存确认
2. 确认 CI 已 success 且产物 hash 真的变了
3. 再怀疑代码

**判断产物是否更新**：抓页面 HTML 里的 chunk 文件名。hash 没变说明构建没有读上新代码，而不是 CDN 缓存。

## 个人主页仓库卡片

GitHub 个人主页的仓库卡片不是动态数据，而是 `karlmoriaty/karlmoriaty` 仓库里的**静态 SVG**：

```
assets/repos/{light,dark}/<repo>.svg
```

由 workflow `contrib.yml` 每天 02:23 生成，也可手动触发：

```bash
gh workflow run contrib.yml --repo karlmoriaty/karlmoriaty
```

脚本 `scripts/generate-repos.mjs` 用 GraphQL 读 `repo.description` 和 `repo.primaryLanguage`：

- **仓库描述**改了 → 卡片描述跟着变
- **主语言**变了 → 卡片语言跟着变
- `DISPLAY_ORDER` 数组控制展示顺序（注意仓库名大小写必须精确匹配）

改完 README 里的图片链接后，若页面仍显示旧图，多半是 raw 域名的 CDN 缓存，换浏览器 profile 或等缓存过期。

## 发布检查清单

推送到 `main` 前建议确认：

- [ ] 6 个含 TS 的地图类型检查通过（`tsc --noEmit`）
- [ ] 根 `npm run build` 全量构建成功，10 个产物齐全
- [ ] 命名四层一致：`map.json` / 地图 HUD / README 中英版 / 封面截图
- [ ] 无外部依赖：CDN、Google Fonts、在线瓦片均为 0
- [ ] md 图片与链接无断链
- [ ] CI success 后线上 10 页 HTTP 200、标题正确

**返回**：[Wiki 首页](Home) · [开发指南](Development)
