# 南烛沉舟 · 一个人的机房

个人技术博客。Hugo 静态站，部署在 GitHub Pages。

- 仓库：`github.com/mintau/mintau.github.io`（public）
- 线上：`https://mintau.github.io/`（自定义域名 `blog.opkool.top` 待绑定）
- 部署方式：GitHub Pages 从 `main` 分支 **`/docs` 目录** 发布（不用 GitHub Actions）

## 为什么是 docs 目录而不是 Actions

gh 拿到的 token 只有 `repo`/`gist`/`read:org`，没有 `workflow` 权限，推 `.github/workflows/*.yml` 会被 GitHub 直接拒绝。改成本地构建、把产物提交到 `docs/`，push 即上线——不需要额外授权，也没有 CI 依赖。

## 目录

```
hugo.toml                  站点配置（baseURL / publishDir=docs）
content/
  posts/                   文章（Markdown）
  posts/_index.md          文章列表页
  about.md                 关于页
layouts/                   模板（自写，无第三方主题）
assets/css/main.css        样式（无外部依赖，亮/暗自动）
static/CNAME               自定义域名文件（绑域名时启用）
docs/                      构建产物（入库，Pages 就发这个目录）
public/                    旧构建目录（已弃用，不入库）
_tools/bin/gh.exe          GitHub CLI 便携版（不入库）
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

## 发布（三步，缺一不可）

```powershell
Set-Location -LiteralPath "E:\Octop归档\博客"
# 1. 构建到 docs/
& "$env:LOCALAPPDATA\Microsoft\WinGet\Packages\Hugo.Hugo.Extended_Microsoft.Winget.Source_8wekyb3d8bbwe\hugo.exe" --minify --cleanDestinationDir
# 2. 提交（源码 + docs 一起）
git add -A
git commit -m "新文章：xxx"
# 3. 推送
git push
```

**关键：`docs/` 必须一起提交**，Pages 只认这个目录，漏了它就等于没更新。

推完等 1～2 分钟。查状态：

```powershell
& "E:\Octop归档\博客\_tools\bin\gh.exe" api "repos/mintau/mintau.github.io/pages/builds/latest" --jq '{status,updated_at}'
```

`built` 就是上线了。

## 账号与凭据

- GitHub 账号：`mintau`
- gh 已授权（scopes：`gist` `read:org` `repo`），token 8 小时过期但自动刷新，refresh 有效期约 6 个月
- git 凭据走 gh：`gh auth setup-git` 已写入全局配置（`credential.https://github.com.helper`），所以 `git push` 不会再弹 Git Credential Manager

## 待办：绑定 blog.opkool.top

1. DNSPod 把 `blog` 的 A 记录（现指 `113.73.74.180`）改成 CNAME → `mintau.github.io`
2. 复制 `static/CNAME`，内容 `blog.opkool.top`
3. `hugo.toml` 的 `baseURL` 改回 `https://blog.opkool.top/`
4. 重建、提交、推送
5. GitHub 仓库 Settings → Pages → Custom domain 填 `blog.opkool.top`，等证书签发

## 红线（本站与公众号一致）

- 不写代理、机场、订阅、分流相关
- 内网 IP 打码，端口不写真值
- 客户项目化名，不写客户名
- 密钥、令牌永不上图、不写正文
