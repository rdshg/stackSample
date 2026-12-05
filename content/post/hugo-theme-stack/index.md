---
title: "Hugo Theme Stack"
description: 
date: 2026-12-05T02:01:55Z
image: 'hugo-theme-stack.png'
tags:
    - hugo
    - blog
    - theme
categories:
    - Hugo
---

## Stack 主题使用备忘

### 条件
1. [Hugo](https://gohugo.io) extended 版本（最新版 hugo 不分 stardard / extended 版本了）， min_version = "0.157.0" (Stack v4.0.3)。使用 apt 等安装，可能不是最新版 hugo。
2. [Git](https://git-scm.com/)，方便版本管理及 git submodule 方式安装使用主题。
3. [Dart Sass](https://sass-lang.com/dart-sass/), 实现 sass / css 转译