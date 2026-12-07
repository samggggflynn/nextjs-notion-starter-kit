<p align="center">
  <a href="https://home.real-xc.com/">
    <img alt="示例文章页面" src="https://user-images.githubusercontent.com/552829/160132094-12875e09-41ec-450a-80fc-ae8cd488129d.jpg" width="689">
  </a>
</p>

# Next.js Notion Starter Kit <!-- omit from toc -->

> 使用 Next.js 和 Notion 构建网站的完整起步模板。

[English](./readme.md) | **简体中文**

[![构建状态](https://github.com/samggggflynn/nextjs-notion-starter-kit/actions/workflows/build.yml/badge.svg)](https://github.com/samggggflynn/nextjs-notion-starter-kit/actions/workflows/build.yml) [![代码风格：Oxc](https://img.shields.io/badge/code_style-oxc-brightgreen.svg)](https://oxc.rs)

- [简介](#简介)
- [功能](#功能)
- [在线示例](#在线示例)
- [快速开始](#快速开始)
  - [Vercel 配置](#vercel-配置)
- [URL 路径](#url-路径)
- [图片预览](#图片预览)
  - [Redis](#redis)
- [样式](#样式)
- [深色模式](#深色模式)
- [自动生成社交分享图片](#自动生成社交分享图片)
- [自动生成目录](#自动生成目录)
- [响应式布局](#响应式布局)
- [访问统计](#访问统计)
  - [Fathom Analytics](#fathom-analytics)
  - [PostHog Analytics](#posthog-analytics)
- [环境变量](#环境变量)
- [参与贡献](#参与贡献)
- [许可证](#许可证)

## 简介

本仓库是一个使用 Notion 作为内容管理系统（CMS）的博客与文档站点模板，基于
[react-notion-x](https://github.com/NotionX/react-notion-x)、
[Next.js](https://nextjs.org/) 和 [Vercel](https://vercel.com) 构建。

当前仓库的线上站点为 [home.real-xc.com](https://home.real-xc.com/)。

## 功能

- 只需几分钟即可完成配置（只需修改 [site.config.ts](./site.config.ts)）💪
- 通过 [react-notion-x](https://github.com/NotionX/react-notion-x) 完整渲染 Notion 内容
- 使用 Next.js、TypeScript 和 React 构建
- 优秀的页面加载速度
- 流畅的图片预览
- 自动生成社交分享图片
- 自动生成简洁的 URL
- 自动生成文章目录
- 完整支持深色模式
- 使用 `CMD+K` / `CMD+P` 快速搜索
- 适配不同尺寸的设备
- 针对 Next.js 和 Vercel 优化

## 在线示例

- [当前站点](https://home.real-xc.com/)：由本仓库部署
- [上游默认示例](https://nextjs-notion-starter-kit.transitivebullsh.it)：由上游 `main` 分支部署
- [上游作者站点](https://transitivebullsh.it)：由上游项目的个人分支部署

## 快速开始

**所有配置都在 [site.config.ts](./site.config.ts) 中完成。**

项目要求 Node.js 22 或更高版本。

1. Fork 或克隆本仓库
2. 修改 [site.config.ts](./site.config.ts) 中的基础配置
3. 运行 `pnpm install`
4. 运行 `pnpm dev` 在本地预览
5. 运行 `pnpm deploy` 部署到 Vercel 💪
6. 检查 [Vercel 项目配置](#vercel-配置)

配置过程已经尽量简化，通常只需要修改 `rootNotionPageId` 就能开始使用。

建议复制[默认 Notion 页面](https://notion.so/7875426197cf461698809def95960ebf)作为起点，
也可以直接使用任意一个公开的 Notion 页面。

请确保根 Notion 页面处于**公开**状态，然后复制页面链接。链接最后一段类似
`7875426197cf461698809def95960ebf` 的字符串就是该页面的 Notion ID。

如果需要查找 Notion 工作区 ID（可选），可以在浏览器中打开站点任意页面，然后打开开发者工具。
控制台中可以访问名为 `block` 的全局变量，它保存了当前页面的 Notion 数据。输入
`block.space_id` 即可查看该页面所属的工作区 ID。

建议在首页建立一个集合（Collection），用于汇总所有文章、项目或其他内容。Notion 工作区
本身没有固定的结构限制，可以按照平时使用 Notion 的方式组织内容。

### Vercel 配置

**在 Vercel 上，社交分享预览图片默认无法正常工作。** 需要确保站点不启用访问认证。

请在 Vercel 项目的 `Project -> Settings -> Deployment Protection` 中关闭
**Vercel Authentication**。

![如何关闭 Vercel Deployment Protection](https://github.com/user-attachments/assets/a1eb5a1f-da7a-497e-b4f6-f7e851a6cd8a '关闭 Vercel Deployment Protection，否则社交图片接口会返回 401 Unauthorized')

💡 如果忘记关闭，爬虫在获取分享图片时会收到 `401 Unauthorized` 响应。

## URL 路径

应用在开发环境和生产环境中默认使用略有不同的 URL。不过，将任一环境中的路径粘贴到另一环境
中通常也可以正常访问。

在开发环境中，路径类似
`/nextjs-notion-blog-d1b5dcf8b9ff425b8aef5ce6f0730202`，由页面标题转换成的 slug 和
Notion ID 组成。这样在本地开发时始终可以看到页面 ID，便于调试。

在生产环境中，路径会简化为类似 `/nextjs-notion-blog` 的形式，不再包含额外的页面 ID。

Notion ID 与页面标题 slug 的映射会在构建过程中自动生成。如果之后修改页面标题，建议确认
旧链接仍然可用。目前除 Next.js 内置的
[重定向支持](https://nextjs.org/docs/api-reference/next.config.js/redirects)外，没有自动
检测旧链接的机制。

更多细节请参考 [map-page-url.ts](./lib/map-page-url.ts) 和
[getCanonicalPageId](https://github.com/NotionX/react-notion-x/blob/master/packages/notion-utils/src/get-canonical-page-id.ts)。

可以在 Notion 数据库中为页面添加 `Slug` 文本属性，单独覆盖该页面的默认 slug。

当前仓库还支持父页面与子页面使用相同 slug 的层级路径。例如父页面 `/life` 的子页面
`life` 会生成 `/life/life`，中文页面同样适用，例如 `/测试/测试`。当祖先页面存在同名
slug 时，应用会自动生成层级路径；其他不相关的重复 canonical slug 仍可能产生路径冲突。

也可以在 `site.config.ts` 中使用 `pageUrlOverrides`，将指定的 Notion 页面映射到自定义路径。

## 图片预览

<p align="center">
  <img alt="图片预览示例" src="https://user-images.githubusercontent.com/552829/160142320-35343317-aa9e-4710-bcf7-67e5cdec586d.gif" width="458">
</p>

项目使用 [next/image](https://nextjs.org/docs/api-reference/next/image) 高效提供图片，并可
通过 [lqip-modern](https://github.com/transitive-bullshit/lqip-modern) 生成图片预览。这样可以
获得经过优化的流畅图片体验。

可以在 `site.config.ts` 中通过 `isPreviewImageSupportEnabled` 开启或关闭预览图片。生成
预览图片可能需要较长时间，因此也可以在构建时关闭该功能。

### Redis

如果需要缓存已生成的预览图片以加快后续构建，需要先准备一个外部
[Redis](https://redis.io) 数据存储。在 `site.config.ts` 中将 `isRedisEnabled` 设为
`true`，然后设置 `REDIS_HOST` 和 `REDIS_PASSWORD` 环境变量，使其指向 Redis 实例。

本地可以通过 `.env` 文件进行配置：

```bash
REDIS_HOST='TODO'
REDIS_PASSWORD='TODO'
```

如果不确定选择哪个 Redis 服务商，可以使用 [Redis Labs](https://redis.com)，它提供免费
套餐。

图片预览和 Redis 缓存都是可选功能。如果不需要，可以直接在站点配置中关闭。

## 样式

用于定制 Notion 内容的所有 CSS 样式都位于 [styles/notion.css](./styles/notion.css)。
这些样式主要覆盖 react-notion-x 导出的全局 CSS 类，参见其
[styles.css](https://github.com/NotionX/react-notion-x/blob/master/packages/react-notion-x/src/styles.css)。

每个 Notion 块都有唯一的类名，因此可以针对单个块设置样式：

```css
.notion-block-260baa77f1e1428b97fb14ac99c7c385 {
  display: none;
}
```

## 深色模式

<p align="center">
  <img alt="浅色模式" src="https://transitive-bs.notion.site/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F83ea9f0f-4761-4c0b-b53e-1913627975fc%2Ftransitivebullsh.it_-opt.jpg?table=block&id=ed7e8f60-c6d1-449e-840b-5c7762505c44&spaceId=fde5ac74-eea3-4527-8f00-4482710e1af3&width=2000&userId=&cache=v2" width="45%">
&nbsp; &nbsp; &nbsp; &nbsp;
  <img alt="深色模式" src="https://transitive-bs.notion.site/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2Fc0839d6c-7141-48df-8afd-69b27fed84aa%2Ftransitivebullsh.it__(1)-opt.jpg?table=block&id=23b11fe5-d6df-422d-9674-39cf7f547523&spaceId=fde5ac74-eea3-4527-8f00-4482710e1af3&width=2000&userId=&cache=v2" width="45%">
</p>

项目完整支持深色模式，可以通过页脚的太阳 / 月亮图标切换。

## 自动生成社交分享图片

<p align="center">
  <img alt="社交分享图片示例" src="https://user-images.githubusercontent.com/552829/162001133-34d4cf24-123a-4569-a540-f683b22830d1.jpeg" width="600">
</p>

所有 Open Graph 和社交平台 meta 标签都会根据 Notion 内容自动生成，让页面在社交平台分享时
保持专业、统一的展示效果。

社交分享图片通过
[Vercel OG Image Generation](https://vercel.com/docs/concepts/functions/edge-functions/og-image-generation)
自动生成。可以修改 [route.tsx](./app/api/social-image/route.tsx) 中的 React 模板来定制
图片样式。

可以在[这里](https://transitivebullsh.it/api/social-image?id=dfc7f709-ae3e-42c6-9292-f6543d5586f0)
查看线上示例。

## 自动生成目录

<p align="center">
  <img alt="平滑滚动的目录" src="https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2Fcb2df62d-9028-440b-964b-117711450921%2Ftoc2.gif?table=block&id=d7e9951b-289c-4ff2-8b82-b0a61fe260b1&cache=v2" width="240">
</p>

默认情况下，每篇文章都会在桌面端以 `aside` 的形式显示目录。目录使用 **scrollspy** 逻辑，
会根据用户的滚动位置自动高亮当前章节，方便快速跳转。

如果页面的标题数量少于 `minTableOfContentsItems`（默认值为 3），目录会自动隐藏。首页和
较小的浏览器窗口也不会显示目录。

该目录复用了 Notion 内置目录块所使用的逻辑，底层实现参见
[getPageTableOfContents](https://github.com/NotionX/react-notion-x/blob/master/packages/notion-utils/src/get-page-table-of-contents.ts)。

## 响应式布局

<p align="center">
  <img alt="移动端文章页面" src="https://user-images.githubusercontent.com/552829/160132983-c2dd5830-80b3-4a0e-a8f1-abab5dbeed11.jpg" width="300">
</p>

所有页面都针对常见设备尺寸进行了响应式设计。

## 访问统计

访问统计是可选功能，可以按需启用。

### Fathom Analytics

[Fathom](https://usefathom.com/ref/42TFOZ) 提供了一个轻量的 Google Analytics 替代方案。

设置 `NEXT_PUBLIC_FATHOM_ID` 环境变量即可启用，该变量只会在生产环境中使用。

### PostHog Analytics

[PostHog](https://posthog.com/) 提供了一个轻量且**开源**的 Google Analytics 替代方案。

设置 `NEXT_PUBLIC_POSTHOG_ID` 环境变量即可启用，该变量只会在生产环境中使用。

## 环境变量

如果使用 Redis、访问统计或其他需要环境变量的功能，需要将变量
[添加到 Vercel 项目](https://vercel.com/docs/concepts/projects/environment-variables)。

如果希望通过 GitHub Actions 测试 Redis 构建，需要修改
[默认构建工作流](./.github/workflows/build.yml)，添加 `REDIS_HOST` 和
`REDIS_PASSWORD`。同时需要将这些变量添加到 GitHub 仓库的
[Secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets) 中。

## 参与贡献

请阅读[贡献指南](./contributing.md)。

## 许可证

MIT © [Travis Fischer](https://transitivebullsh.it)

如果这个项目对你有帮助，欢迎在 <a href="https://x.com/transitive_bs">X（Twitter）上关注作者
<img src="https://storage.googleapis.com/saasify-assets/twitter-logo.svg" alt="Twitter" height="24px" align="center"></a>，
支持他的开源工作。
