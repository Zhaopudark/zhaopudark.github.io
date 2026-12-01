# AGENTS.md — Little Train's Blog

## 项目概述

基于 **Hexo 8** + **Butterfly 主题** 的个人技术博客源码仓库（作者"纯洁的小火车"，中英文，内容偏 ML/DL/医学影像/Python/Windows）。push 到 `main` 后经 GitHub Actions 构建并部署到 GitHub Pages，通过 CNAME 以自有域名对外服务：

- 站点主域（canonical）：`https://little-train.com` / `www.little-train.com`（`_config.yml` 的 `url` + `source/CNAME`）
- GitHub Pages 默认域 `zhaopudark.github.io` 仅作为 Pages 后端存在，不作为内容 canonical 地址

## 部署策略（硬性规范）

**本仓库彻底摒弃外部云存储/对象存储（阿里云 OSS 等）托管静态网页，部署方案唯一收束为 GitHub Pages。**

- 任何新增的托管/部署目标（OSS、COS、Vercel、Netlify 等云存储或托管服务）均**不得**引入，workflow 只保留 Pages 构建与 `deploy-pages`。
- 同理，**不得**依赖对象存储型图床/CDN 子域（历史遗留的 `raw.little-train.com` 即 OSS 图片桶，已废弃）。文章与页面图片一律使用仓库内 `source/assets/`（站内相对路径 `/assets/<hash>.<ext>`）。
- 自有域名 `little-train.com` 继续保留，但解析目标为 GitHub Pages（DNS CNAME/A@ 指向 Pages），由 `source/CNAME` 声明，不再指向 OSS。
- 涉及"中国大陆托管"的产物已随存储退役一并移除：OSS 工作流、ICP/公安备案页脚（`custom_butterfly_beian.js`）、百度/搜狗/360 站点验证、`push_baidu_seo.py`。**不得重新引入**。

## 常用命令

```bash
npm ci                    # 安装 Node 依赖（依赖变更后必须执行）
npx hexo server           # 本地预览（默认 4000 端口）
npx hexo clean && npx hexo generate   # 本地构建，产物在 public/
npx hexo new "文章标题"    # 新建文章（使用 scaffolds/post.md 模板）
```

本地构建还需要 conda 环境 `blog_dev`（定义见 `etc/environment.yml`：nodejs>=20.9、pandoc>=3.1、pandoc-filter 等），以及 PATH 上的三个 pandoc 过滤器可执行文件：`md2html-hash-anchor-and-internal-link-filter`、`md2html-increase-header-level-filter`、`md2html-enhance-footnote-filter`。

## 目录结构

```
├── _config.yml                  # Hexo 站点配置（permalink/feed/search/hide_posts/pandoc）
├── _config.butterfly.yml        # Butterfly 主题配置（主题本身是 npm 包，见下）
├── package.json                 # hexo 8.x + 插件依赖；Dependabot 自动提升级 PR
├── .github/
│   ├── workflows/build_and_deploy.yml   # CI/CD：GitHub Pages 单一部署（OSS 已废弃）
│   └── dependabot.yml
├── scaffolds/                   # post/page/draft 新建模板
├── scripts/injector.js          # hexo.extend.injector：注入自定义 JS/CSS、
│                                #   Google/Bing 站点验证、GA、AdSense
├── python/                      # 辅助脚本（conda 环境内运行）
│   ├── pandoc_md2md_filter.py   #   外部笔记 → 文章 Markdown 转换（含 abbrlink 生成）
│   ├── sitemaps.py              #   生成 sitemap（配合 source/_data/sitemap*）
│   └── push_{google,bing}_seo.py        # 发布后 SEO 主动推送
├── etc/                         # environment.yml / requirements.txt（Python 依赖）
├── themes/                      # 仅 .gitkeep 占位——主题不在这里！
└── source/
    ├── _posts/                  # 博客文章（Markdown，多为中文文件名）
    ├── _data/                   # link.yml（朋友圈/友链数据）、robots.txt、sitemaps
    ├── about/ link/ categories/ tags/ 404/   # 独立页面（各含 index.md）
    ├── js/ css/                 # custom_* 前缀的自定义脚本/样式（被 injector 引用）
    ├── assets/                  # 文章图片资源（哈希命名）
    ├── CNAME                    # little-train.com 域名绑定
    └── ads.txt                  # AdSense 广告授权
```

## 渲染管线（hexo generate）

1. `hexo-renderer-pandoc` 调用 pandoc 渲染 Markdown（`--mathjax` + 上述 3 个自定义过滤器处理锚点/标题层级/脚注）；代码高亮由 highlight.js 负责，`mermaid` 语言被排除以交给主题渲染。
2. 主题 `hexo-theme-butterfly`（npm 包，配置全在根目录 `_config.butterfly.yml`）+ 各 generator（index/archive/tag/category/feed/search/wordcount）。
3. `scripts/injector.js` 向 `<head>`/`<body>` 尾部注入脚本、样式与元标签。
4. `hexo-hide-posts` 按 front-matter `hide: true` 过滤文章（blocklist `'*'`，不进任何生成器）。
5. 产出 `public/`。

## CI/CD（.github/workflows/build_and_deploy.yml）

push main / 手动触发 → conda `blog_dev` + `npm ci` → `hexo generate`（url 取 `_config.yml`，即 little-train.com；`source/CNAME` 随产物进入 Pages）→ 上传 Pages artifact → `deploy-pages` 部署。**只构建一次、只部署到 GitHub Pages**；历史"构建② + ossutil 同步 OSS"分支已废弃，应从 workflow 中删除（包括 `environment: name: oss` 与相关注释代码、OSS Secrets 依赖）。

## 关键约定与注意事项

- **主题修改**：永远通过 `_config.butterfly.yml` 配置 Butterfly，不要把主题解压进 `themes/`。
- **前端定制**：自定义 JS/CSS 放 `source/js/`、`source/css/`，以 `custom_` 命名（并区分 any_theme / butterfly / fluid 前缀），统一在 `scripts/injector.js` 中注册注入，不要改主题文件。
- **文章规范**：front-matter 需含 `title`、`date`、`updated`、`abbrlink`、`tags`、`categories`。`abbrlink` 为标题 UTF-8 的 crc32 十六进制（见 `python/pandoc_md2md_filter.py`），permalink 为 `posts/:abbrlink.html`——**改标题会改 URL**，谨慎。
- **隐藏文章**：front-matter 加 `hide: true`。
- **文件名编码**：文章多为中文文件名，Windows 终端操作前先 `[Console]::OutputEncoding=[Text.Encoding]::UTF8`；git 配置已处理，勿重命名成 ASCII。
- **图片资源**：统一放 `source/assets/`（哈希文件名），站内引用一律用相对路径 `/assets/...`；**禁止**新增对 `raw.little-train.com`（OSS 图床，已废弃）或其他对象存储的引用。
- **域名/部署变更**：站点 canonical 域名只写在 `_config.yml` 的 `url` 一处，`source/CNAME`（little-train.com / www）与之保持一致即可；不再存在 workflow 内替换 url 的逻辑。改域名需同步这两处 + DNS 指向 GitHub Pages + 重生成 `source/_data/` 下的 sitemap/robots。
- **SEO**：sitemap 数据在 `source/_data/`，由 `python/sitemaps.py` 维护；发布后可用 `python/push_google_seo.py` / `python/push_bing_index_now.py` 主动推送（需相应凭证）；百度侧已随国内托管退役移除。
- **依赖升级**：优先走 Dependabot PR（hexo / hexo-theme-butterfly 等），合并后本地 `npm ci`；主题小版本升级后留意 `_config.butterfly.yml` 是否有新增/废弃配置项。
