# 小派聊AI编程 · SEO 博客

AI 编程入门与 API 报错自查教程站，导流 remux（https://drami.ai/ ，我们自己的服务，国产模型 API）。

- 线上域名：https://xiaopai.dpdns.org （DigitalPlat 免费子域名）
- 域名到期：2027-12-17；免费续费窗口 2027-08-19 起（到期前 120 天内手动续费，别忘）
- 技术栈：Astro + AstroPaper 模板，纯静态，无后端 / 登录 / 评论
- 部署目标：GitHub 仓库 + Cloudflare Pages（尚未建仓库、尚未部署，等 NS 生效后确认再做）

## 本地运行

需要 Node >= 22.23.4。

```bash
npm install
npm run dev        # 本地开发预览
npm run build      # 构建到 dist/（含 sitemap、RSS、Pagefind 搜索索引）
npm run preview    # 预览构建结果
```

## 如何发文

文章在 `src/content/posts/`，一篇一个 Markdown 文件。

1. 复制草稿模板 `src/content/posts/article-template.md`，改名为英文小写连字符，如 `api-401-unauthorized.md`（文件名就是 URL）。
2. 改 frontmatter：`title` 用用户会搜的原话，`description` 一句话带报错原文，`tags` 用中文短词，`pubDatetime` 用北京时间（`+08:00`）。
3. 正文固定结构：第一屏给判断法 → 三步自查 → 常见误会/口诀。结尾承接不用手写，文章页底部有统一 remux 入口（`src/components/RemuxCta.astro`，全站只维护这一处链接）。
4. 写完把 `draft: true` 改成 `draft: false`（或删掉该行），本地 `npm run build` 通过后提交推送，Cloudflare Pages 会自动重新部署。

站点配置在 `astro-paper.config.ts`（标题、描述、域名、语言 zh-CN、时区 Asia/Shanghai）。

## Cloudflare Pages 部署设置

绑定 GitHub 仓库后，构建设置填：

| 设置 | 值 |
|---|---|
| Framework preset | Astro |
| Build command | `npm run build` |
| Build output directory | `dist` |

然后在 Pages 项目的 Custom domains 里绑定 `xiaopai.dpdns.org`（域名 NS 已指向 Cloudflare，绑定时会自动加 CNAME 并签发 HTTPS 证书）。

## 上线后收录

1. Google Search Console 添加 `xiaopai.dpdns.org` 并验证，提交站点地图：`https://xiaopai.dpdns.org/sitemap-index.xml`
2. Bing Webmaster Tools 同样提交 `sitemap-index.xml`。
3. 每篇核心教程发布后，可在 Search Console 里对文章 URL 请求编入索引，加快收录。

## 备注

- 免费子域名不是真正拥有的注册域名，根域规则由 DigitalPlat 控制；文章源码在 Git 里，随时可迁到自有域名。验证有搜索流量后再考虑迁移。
- 文案红线：remux 是国产模型，不要暗示有 GPT / Claude / Gemini；提到 remux 要披露是我们自己的服务。
