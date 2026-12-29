# 南烛沉舟 · 一个人的机房

个人技术博客。Hugo 静态站，部署在 GitHub Pages，绑定 `blog.opkool.top`。

## 目录

```
hugo.toml                  站点配置
content/
  posts/                   文章（Markdown）
  posts/_index.md          文章列表页
  about.md                 关于页
layouts/                   模板（自写，无第三方主题）
assets/css/main.css        样式（无外部依赖，亮/暗自动）
static/CNAME               自定义域名（绑域名时启用）
.github/workflows/pages.yml  自动构建与部署
public/                    构建产物（不入库）
_tools/                    本地工具（gh 等，不入库）
```

## 本地预览

```powershell
Set-Location -LiteralPath "E:\Octop归档\博客"
& "$env:LOCALAPPDATA\Microsoft\WinGet\Packages\Hugo.Hugo.Extended_Microsoft.Winget.Source_8wekyb3d8bbwe\hugo.exe" server -D
```

浏览器打开 `http://localhost:1313`。

## 写一篇

在 `content/posts/` 新建 Markdown，头部：

```toml
+++
title = "标题"
date = 2026-12-29T09:00:00+08:00
description = "摘要，会进搜索结果和分享卡片"
tags = ["自建服务器", "二手硬件"]
slug = "english-slug-for-url"
+++
```

`slug` 决定 URL，用英文：`/posts/english-slug-for-url/`。

## 发布

```powershell
git add -A
git commit -m "新文章：xxx"
git push
```

推上去后 GitHub Actions 自动构建，约 1 分钟。不用手动跑构建。

## 红线（本站与公众号一致）

- 不写代理、机场、订阅、分流相关
- 内网 IP 打码，端口不写真值
- 客户项目化名，不写客户名
- 密钥、令牌永不上图、不写正文
