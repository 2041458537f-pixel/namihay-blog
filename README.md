# namihay 博客

Hugo 静态博客，部署到 Cloudflare Pages，绑定域名 namihay.xyz。

## 写新文章

在 `content/posts/` 里新建一个 `.md` 文件，格式照着 `hello-namihay.md` 写。
写完把 `draft: true` 改成 `draft: false`，提交推送到 GitHub，Cloudflare 会自动重新部署。

## Cloudflare Pages 设置

- Production branch: `main`
- Build command: `hugo`
- Build output directory: `public`
- 环境变量 `HUGO_VERSION` = `0.147.7`

## 本地预览（可选）

装好 Hugo 后在项目目录运行 `hugo server`，浏览器打开 http://localhost:1313/
