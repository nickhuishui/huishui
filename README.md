# 辉水先生的个人网站 · 开发与维护

网站基于 Astrofy，用 Astro 生成静态页面，通过 GitHub Pages 发布。日常修改在 `nickhuishui/huishui` 仓库完成。[打开网站](https://nickhuishui.github.io/huishui/)

## 我要改哪一处？

| 要修改的内容 | 仓库里的位置 | 页面如何使用 |
| --- | --- | --- |
| 个人介绍与联系方式 | [首页](src/pages/index.astro)、[个人介绍页](src/pages/cv.astro) | 修改年级、研究方向或邮箱时，检查两个页面对应的文字和邮件链接。 |
| 头像、分享预览和导航 | [头像](public/images/avatar.jpg)、[页面元数据](src/components/BaseHead.astro)、[侧栏](src/components/SideBar.astro)、[导航菜单](src/components/SideBarMenu.astro) | 默认分享预览图使用头像。社交平台可能缓存旧预览，部署后重新生成分享卡片或等待缓存更新。 |
| 博客与随笔 | [文章目录](src/content/blog/)、[文章字段定义](src/content/config.ts) | 每篇文章一个 Markdown 文件。首页按发布日期展示最新三篇。 |
| PDF 知识文档 | [PDF 文件目录](public/files/knowledge/)、[文档清单](src/data/knowledge.ts) | 每个条目的 `file` 指向对应的 PDF，读者从知识文档页打开。 |
| 公众号合集 | [合集清单](src/data/wechat.ts) | 按已有条目的格式填写标题、介绍和微信合集分享链接。 |
| IMA 知识库 | [IMA 清单](src/data/ima.ts) | 每条记录包含标题、主题、简介、标签、分享链接和来源，页面按清单顺序展示。 |
| 首页与导航 | [首页](src/pages/index.astro)、[导航菜单](src/components/SideBarMenu.astro) | 桌面使用头像侧栏，手机使用顶部按钮展开同一菜单。首页分两排展示主要栏目及资源与项目。 |
| 资源导航 | [资源页](src/pages/resources.astro)、[合集清单](src/data/wechat.ts)、[IMA 清单](src/data/ima.ts) | 两组链接从清单读取，原来的独立页面保留完整简介和标签。 |
| 工具箱与项目 | [工具箱](src/pages/toolbox.astro)、[项目页](src/pages/projects.astro) | 工具箱当前显示筹备状态，项目页展示本站及源码链接。 |
| 我的图书馆 | [站点配置](src/config.ts) | 首页简介和侧栏共用 `LIBRARY_URL`，在新标签页打开独立的图书馆网站。 |

页面入口在 [src/pages](src/pages/)，公共布局在 [src/layouts](src/layouts/)。`.astro` 文件可以在顶部的 `---` 区域导入数据，再在下方的页面模板中展示。首页的文档数、文章数和资源链接数分别来自 PDF 清单、博客内容集合和两份资源清单。[资源计数](src/data/siteStats.ts)

## 新增内容

**发布随笔**　在文章目录中新建 `.md`，填写文件开头的元数据，然后在第二个 `---` 下面写正文。首页使用 `pubDate` 排序。

```markdown
---
title: "谐振子学习笔记"
description: "记录一次推导中用到的递推关系。"
pubDate: 2026-12-08
tags: ["量子力学"]
---

从这个问题说起……
```

**上传 PDF**　把文件放进 `public/files/knowledge/`，再按现有条目填写 `knowledge.ts`。例如文件位于 `public/files/knowledge/lecture-notes.pdf` 时，条目写 `file: "files/knowledge/lecture-notes.pdf"`。同时填写实际大小和更新日期；系列笔记可以填写 `series` 和 `order`。

**添加 IMA 或公众号合集**　把完整分享链接填入相应清单的 `url`。IMA 链接要保留 `?shareId=...`，例如可以对照清单里的“考研英语”。本地预览时点开新条目，核对实际打开的知识库或合集。

内容测试会校验三份清单的数量、PDF 文件路径以及 PDF 分类顺序。增减条目时，在同一提交中按实际内容更新对应断言。[内容测试](src/data/content.test.ts)

## 链接分享预览图

网页侧栏头像、链接分享卡片图片和手机分享卡片的小图标是三处独立设置。链接分享大图由 Open Graph 元数据控制，默认使用 `public/images/avatar.jpg`。手机分享卡片左侧小图标及 iPhone 添加到主屏幕时的图标使用 `public/images/avatar-icon.png`，浏览器标签页也优先读取这个 PNG。相关声明位于 [BaseHead.astro](src/components/BaseHead.astro)，`public/favicon.svg` 作为支持 SVG 的浏览器备用图标。

更换全站头像时，同时更新 `public/images/avatar.jpg` 和 `public/images/avatar-icon.png`。前者用于分享卡片大图，后者用于手机小图标。分享图片地址必须能从公网直接访问。部署后检查首页源代码里的 `og:image` 是否指向 `https://nickhuishui.github.io/huishui/images/avatar.jpg`，并单独打开两个图片地址确认能正常加载。

若网站页面已更新而分享卡片仍显示旧图，先确认 GitHub Actions 的 `build` 和 `deploy` 均成功，再重新分享链接。微信、浏览器或其他平台可能缓存旧卡片，可以等待缓存刷新，或使用该平台提供的链接预览刷新工具重新抓取。

## 本地预览与验证

在仓库根目录执行以下命令。当前部署工作流使用 Node.js 22 和 pnpm 11.10.0。

```sh
pnpm install --frozen-lockfile
pnpm dev
```

打开终端给出的本地地址，进入 `/huishui/`。推送前运行 `pnpm test` 和 `pnpm build`。构建产物位于 `dist/`，运行 `pnpm preview` 可检查构建后的页面和下载链接。

## 部署与排查

1. 把本次修改的文件提交并推送到 `main`。在 GitHub 仓库中查看该提交，确认新的数据条目和对应文件都已上传。
2. 在 Actions 中打开对应提交的 **Deploy to GitHub Pages**。工作流安装依赖、构建网站并上传 `dist/`，随后由 `deploy` 发布。首次配置 Pages 时，发布来源选择 **GitHub Actions**。[部署工作流](.github/workflows/deploy.yml)
3. 等这次运行的 `build` 和 `deploy` 均成功，再从部署结果进入网站。比如更新 IMA 后，可以直接打开 [线上 IMA 页面](https://nickhuishui.github.io/huishui/ima/) 核对标题和链接。

若首页可以打开但文件返回 404，核对仓库文件名的大小写，以及链接是否包含项目路径 `/huishui/`。生成站内链接时使用 `withBase()`，它读取 Astro 配置中的部署路径。[路径函数](src/lib/paths.ts) · [站点配置](astro.config.mjs)

## 文档如何同步

网站功能、路由、内容字段、维护命令或部署步骤变更时，在**同一次提交**更新本手册对应章节。上表链接直接指向当前分支的内容清单和文章目录，日常新增条目后即可从这里查阅。早期方案保存在 [建站计划](docs/superpowers/plans/2026-07-05-personal-site-astrofy.md) 和 [知识库设计稿](docs/superpowers/specs/2026-07-05-knowledge-library-design.md)。
