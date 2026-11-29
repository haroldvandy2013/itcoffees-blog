# IT coffee — IT咖啡馆

从 WordPress 迁移而来的纯静态个人博客，基于 **Hugo + PaperMod + Pages CMS + GitHub Pages** 构建。

## 如何在网页后台发布/编辑文章（无需写 Markdown）

1. 打开 [Pages CMS](https://app.pagescms.org/) 并使用你的 **GitHub 账号** 登录授权。
2. 选择本仓库后，即可在可视化富文本界面中：
   - 新建、编辑或删除 **文章 (Posts)**
   - 拖拽或点击上传图片（自动保存到 `static/images/uploads/`）
   - 修改 **关于页面 (About)**
3. 点击保存/发布后，Pages CMS 会自动提交到 `main` 分支，GitHub Actions 会在约 20–30 秒内自动完成构建并上线。

## 项目结构

- `content/posts/`：所有博客文章
- `content/about.md`：关于页面
- `static/images/uploads/`：文章配图与媒体资源
- `hugo.yaml`：Hugo 与 PaperMod 主题配置
- `.pages.yml`：Pages CMS 网页后台配置
- `.github/workflows/hugo.yaml`：GitHub Pages 自动构建与部署工作流

## 绑定自定义域名 (`www.itcoffees.com`)

1. 在 GitHub 仓库的 **Settings -> Pages** 中，将 **Source** 设为 **GitHub Actions**。
2. 在 **Custom domain** 中填入 `www.itcoffees.com` 并保存，等待 DNS 验证通过后勾选 **Enforce HTTPS**。
3. 在域名 DNS 解析服务商（如 Cloudflare 或 GoDaddy）中配置：
   - `www` 记录：`CNAME` 指向 `<你的GitHub用户名>.github.io`
   - 根域名 `@`（`itcoffees.com`）：4 条 `A` 记录指向 GitHub Pages IP：
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`
4. 确认网站与自定义域名访问正常后，再在 GoDaddy 取消原 Web Hosting 主机的自动续费（**保留域名本身**）。
