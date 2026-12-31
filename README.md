# 期末复习计划小助手 · 静态站点

单文件网页应用，已部署到 Vercel，公网可访问地址（电脑、手机都能打开）：

- **正式地址：https://fuxi-plan.vercel.app**
- 备用地址：https://review-plan-ivory.vercel.app
- 源码仓库：https://github.com/Chi923/review-plan

## 文件

- `index.html`：整站页面（HTML + CSS + JS 全部内联，无外部依赖，数据存浏览器 localStorage）
- `vercel.json`：Vercel 配置（去掉 .html 后缀访问、基础安全头）

## 部署信息

- Vercel 项目名：`review-plan`，识别为静态站点（Static Site）
- 本地目录已通过 `vercel link` 绑定该项目，改完文件直接重发即可

## 更新网站（改完 index.html 后）

```bash
cd 网站部署
vercel --prod --yes
```

返回的 Production 地址即最新版本，几秒后 `https://fuxi-plan.vercel.app` 自动切到新版本。

> 本机网络出口有代理，`curl https://fuxi-plan.vercel.app` 在本机会报 503，
> 这是本机出口限制，不影响公网访问（已用第三方抓取服务验证返回 200）。

## 方式二：GitHub + Vercel（可持续更新）

```bash
cd 网站部署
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
