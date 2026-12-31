# 期末复习计划小助手 · 静态站点

单文件网页应用，部署到 Vercel 即可获得公网访问地址（任何电脑、手机都能打开）。

## 文件

- `index.html`：整站页面（HTML + CSS + JS 全部内联，无外部依赖）
- `vercel.json`：Vercel 配置（去掉 .html 后缀访问、基础安全头）

## 方式一：Vercel CLI（最快）

```bash
npm i -g vercel        # 只需一次
cd 网站部署
vercel                 # 首次会要求登录，按提示在浏览器确认
vercel --prod          # 发布到生产环境，返回 https://xxx.vercel.app
```

## 方式二：GitHub + Vercel（可持续更新）

```bash
cd 网站部署
git init
git add .
git commit -m "init: 期末复习计划小助手"
git branch -M main
git remote add origin https://github.com/<你的用户名>/review-plan.git
git push -u origin main
```

然后在 vercel.com → Add New → Project → 选择该仓库 → Framework 选 Other → Deploy。
之后每次改完 `index.html` 推送到 main，Vercel 会自动重新部署。

## 绑定自有域名

1. 在域名注册商（阿里云 / 腾讯云 / Namecheap 等）买好域名；
2. Vercel 项目 → Settings → Domains → 添加域名（如 `review.yourdomain.com`）；
3. 按 Vercel 提示到注册商处添加解析：
   - 根域名 `@` → A 记录 → `76.76.21.21`
   - 子域名 → CNAME → `cname.vercel-dns.com`
4. 等待生效（几分钟到 24 小时），Vercel 会自动签发 HTTPS 证书。

> 提示：用国内注册商的域名指向境外主机（Vercel），不需要备案也能访问，但国内访问速度一般；
> 如果域名需要长期国内高速访问，要备案并换成国内主机。
