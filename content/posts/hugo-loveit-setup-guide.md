---
title: "网站各部分及修改说明"
author: "Ethan Jett"
date: 2026-12-10
tags: ["Hugo", "LoveIt", "指南"]
categories: ["建站"]
---

## 概述

本网站使用 Hugo 静态站点生成器，主题为 LoveIt。所有页面内容来自 `content/` 目录下的 Markdown 文件，样式和布局由主题模板控制。下面逐一说明各部分的修改方法。

---

## 目录优先级与修改原则

根目录和 `themes/LoveIt/` 下有几个同名目录，容易混淆。Hugo 的规则很简单：**根目录优先于主题目录**。两个地方同时存在同名文件时，Hugo 用根目录的版本。

### 哪些目录只能改根目录

根目录独有的、主题里不会有对应项的目录：

| 目录 | 存放内容 |
|---|---|
| `hugo.toml` | 全局配置，整个站点只有一个 |
| `content/` | 所有页面和文章，主题里没有这个目录 |

### 哪些目录两边都有，但应该改根目录

Hugo 会自动**合并**这几个目录，根目录同名文件**覆盖**主题同名文件：

| 两边都有的目录 | 应该改哪里 | 原因 |
|---|---|---|
| `layouts/` | **根目录** | 改主题会被后续主题更新覆盖。想覆盖主题模板，就把同名文件放在根目录的 `layouts/` 下 |
| `static/` | **根目录** | 放你自己的图片、自定义 CSS 等。主题的 `static/` 提供主题自带资源，一般不动 |
| `i18n/` | **根目录** | 想改主题的中文翻译（比如 404 提示文字），就在根目录建 `i18n/` 覆盖 |
| `archetypes/` | **根目录** | 文章骨架模板，改了影响 `hugo new` 生成的 front matter |

### 哪些目录只在主题里，不直接改

| 目录 | 说明 |
|---|---|
| `themes/LoveIt/layouts/` | 主题的模板源文件，不建议直接修改 |
| `themes/LoveIt/static/` | 主题自带的 CSS、JS、字体，不建议直接修改 |
| `themes/LoveIt/i18n/` | 主题自带的多语言翻译 |

### 一句话总结

```
内容改根目录 content/
配置改根目录 hugo.toml
模板/样式/翻译想覆盖主题 → 在根目录的 layouts/ static/ i18n/ 下建同名文件
主题里的文件尽量不动
```

### 覆盖示例

想改 404 页面的样式：

```
themes/LoveIt/layouts/404.html    ← 主题的原始文件，不要改
layouts/404.html                  ← 在根目录创建这个文件，Hugo 会用你的版本
```

想改主题自带的翻译：

```
themes/LoveIt/i18n/zh-CN.toml     ← 主题的翻译文件，不要改
i18n/zh-CN.toml                   ← 在根目录创建，只写你想覆盖的翻译键
```

---

## 全局配置文件

所有全局设置集中在根目录下的 `hugo.toml` 文件。

### 站点标题

以下三个字段需要保持一致，分别影响不同场景下的标题显示：

| 字段 | 作用 |
|---|---|
| `title` | 浏览器标签页的 `<title>` |
| `params.title` | SEO 和 Open Graph 元信息 |
| `params.header.title.name` | 页面 **左上角** 显示的标题文字 |
| `params.app.title` | 添加到手机主屏时的 PWA 应用标题 |

当前配置：

```toml
title = "Ethan Jett's Blog"

[params]
    title = "Ethan Jett's Blog"
    [params.header.title]
        name = "Ethan Jett's Blog"
    [params.app]
        title = "Ethan Jett's Blog"
```

### 左上角 Logo 图片

在 `params.header.title.logo` 字段填入图片路径：

```toml
[params.header.title]
    logo = "/images/logo.png"
```

图片文件放在 `static/images/logo.png`，Hugo 会自动把 `static/` 下的文件原样复制到网站根目录。

### 左上角标题的图标与动画

```toml
[params.header.title]
    pre = "<i class='fas fa-coffee'></i>"   # 标题前显示的 Font Awesome 图标 HTML
    post = ""                                # 标题后显示的 HTML
    typeit = true                            # 是否给标题加上打字机动画
```

### 语言设置

```toml
locale = "zh-cn"
defaultContentLanguage = "zh-cn"
```

---

## 右上角导航菜单

菜单定义在 `hugo.toml` 的 `[menu]` 块中：

```toml
[menu]
    [[menu.main]]
        weight = 1        # 排序权重，数字越小越靠前
        name = "首页"
        url = "/"
    [[menu.main]]
        weight = 2
        name = "文章"
        url = "/posts/"
```

### 各菜单项对应的文件/文件夹

| 菜单项 | url 字段 | 对应文件或目录 |
|---|---|---|
| 首页 | `/` | `content/_index.md`（可选，用于自定义首页内容） |
| 文章 | `/posts/` | `content/posts/` 文件夹，自动列出其中所有文章 |
| 标签 | `/tags/` | Hugo 根据文章 front matter 中的 `tags` 字段自动生成 |
| 分类 | `/categories/` | Hugo 根据文章 front matter 中的 `categories` 字段自动生成 |
| 关于 | `/about/` | `content/about/index.md` |

### 新增一个菜单项

以添加「友情链接」为例：

**第一步**：在 `content/` 下创建目录和 Markdown 文件：

```
content/links/index.md
```

**第二步**：在 `hugo.toml` 的 `[menu]` 块中添加：

```toml
    [[menu.main]]
        weight = 6
        name = "友情链接"
        url = "/links/"
```

### 带图标的菜单项

```toml
    [[menu.main]]
        weight = 7
        name = ""
        url = "https://github.com/你的用户名"
        pre = "<i class='fab fa-github'></i>"
        title = "GitHub"
```

---

## 文章的添加与修改

### 文章存放在哪里

所有文章统一放在 `content/posts/` 目录下，每篇文章一个 `.md` 文件。

### 创建新文章

在项目根目录执行：

```powershell
hugo new posts/文章标题.md
```

Hugo 会自动生成带 front matter 的模板文件。也可以直接手动创建 `.md` 文件。

### 文章文件结构

```markdown
---
title: "文章标题"
date: 2026-12-11
draft: false
tags: ["标签1", "标签2"]
categories: ["分类名"]
---

这里是文章正文，使用 Markdown 语法编写。
```

### Front Matter 常用字段

| 字段 | 类型 | 说明 |
|---|---|---|
| `title` | string | 文章标题 |
| `date` | date | 发布日期 |
| `draft` | bool | `true` 时文章不会出现在线上 |
| `tags` | array | 标签，用方括号包围，字符串用引号或无引号 |
| `categories` | array | 分类 |
| `description` | string | 摘要，用于 SEO |
| `cover` | string | 封面图片路径 |
| `author` | string | 作者名 |

### 文章列表页

访问 `/posts/` 时，Hugo 会自动列出 `content/posts/` 下所有 `draft = false` 的文章，按日期倒序排列。

---

## 关于页面

文件位置：`content/about/index.md`

直接编辑该文件的 Markdown 内容即可更新「关于」页面。它是一个普通单页，不属于文章列表。

---

## 目录结构总览

```
ethan/
├── hugo.toml                 全局配置文件（站点标题、菜单、主题参数）
├── content/                  所有页面内容
│   ├── about/
│   │   └── index.md          关于页面
│   └── posts/
│       ├── 文章A.md          文章列表
│       └── 文章B.md
├── static/                   原样复制到网站根目录的静态资源
│   └── images/
│       └── logo.png
├── themes/
│   └── LoveIt/               主题文件（通常不要直接修改）
│       ├── layouts/          主题模板
│       ├── static/           主题自带的 CSS/JS/字体
│       └── i18n/             主题的多语言翻译
├── layouts/                  可选，覆盖主题模板（优先于 themes/LoveIt/layouts/）
└── public/                   Hugo 构建产物（运行 hugo 后自动生成，不要手动编辑）
```

---

## 常用命令

| 命令 | 作用 |
|---|---|
| `hugo server -D` | 本地预览，`-D` 参数包含草稿文章 |
| `hugo new posts/文章.md` | 创建新文章 |
| `hugo` | 构建网站到 `public/` 目录 |
| `hugo config` | 打印所有实际生效的配置（调试用） |
| `hugo list all` | 列出所有内容文件 |

---

## 运行机制简述

```
浏览器请求某 URL
    │
    ▼
Hugo 根据 URL 在 content/ 下找到对应 .md 文件
    │
    ▼
根据文件所在目录和类型，选择 layouts/ 或 themes/LoveIt/layouts/ 下的模板
    │
    ▼
把 .md 的 front matter 和正文注入模板，生成 HTML
    │
    ▼
public/ 目录下生成最终页面，由 web 服务器提供访问
```

`hugo server` 会启动一个本地服务器并监听文件变化，任何文件保存后页面自动刷新。