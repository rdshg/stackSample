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
    ```gitignore
    # ./.gitignore

    # Hugo 构建输出与缓存
    public/
    resources/_gen/
    .hugo_build.lock

    # 依赖与模块（如果使用 Hugo Modules 可按需调整）
    node_modules/

    # 编辑器与系统文件
    .DS_Store
    Thumbs.db
    *.swp
    *.swo
    .vscode/
    .idea/

    # 本地草稿或私密文件（按需启用）
    # content/drafts/
    # .env
    ```
3. [Dart Sass](https://sass-lang.com/dart-sass/), 实现 sass / css 转译

### 设置
1. 站点设置
    - `mainSections` 默认值 `["post"]` ：放置在此章节/这些章节下的页面将显示在主页和归档页面上。 Stack 默认直接把首页作为 `post/` 的文章卡片流，因此左侧菜单不需要单独设“文章”入口。
    - `favicon` ：站点 favicon 路径。默认父路径是 `your-site-project/assets/`