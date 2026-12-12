---
title: "LoveIt 主题配置参考"
author: "Ethan Jett"
date: 2026-12-11
tags: ["LoveIt", "配置", "参考"]
categories: ["参考"]
---

本文档按功能模块整理 LoveIt 主题的所有可配置项，每项附说明、默认值和代码示例。修改站点的 `hugo.toml` 时可对照查阅。

主题自带的完整示例文件位于 `themes/LoveIt/hugo.toml`，但**不要直接修改它**，应该在站点根目录的 `hugo.toml` 中按需覆盖。

---

## 一、顶层通用参数

放在 `[params]` 下，影响全站整体行为。

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `defaultTheme` | string | `"auto"` | 默认主题模式，可选 `"auto"`（跟随系统）、`"light"`、`"dark"` |
| `gitRepo` | string | `""` | Git 仓库地址（GitHub 等），用于页脚显示「编辑此页」链接 |
| `fingerprint` | string | `""` | SRI 哈希算法，可选 `"sha256"`、`"sha384"`、`"sha512"`、`"md5"`。为空则不启用 SRI |
| `dateFormat` | string | `"2006-01-02"` | 全站日期格式 |
| `title` | string | `"My cool site"` | 用于 SEO、Open Graph、Twitter Cards 的站点标题 |
| `description` | string | `"This is my cool site"` | 站点描述，用于 RSS 和 SEO |
| `images` | array | `[]` | Open Graph 默认缩略图，元素是路径或 URL |

```toml
[params]
    defaultTheme = "auto"
    title = "Ethan Jett's Blog"
    description = "Ethan Jett's Blog"
    dateFormat = "2006-01-02"
    images = []
```

---

## 二、作者配置

`[params.author]` 定义全站默认作者信息。单篇文章可在 front matter 中用 `author` 或 `authors` 单独指定。

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `name` | string | `"xxxx"` | 作者名 |
| `email` | string | `""` | 邮箱（仅用于站点级配置） |
| `link` | string | `""` | 作者个人主页链接 |
| `avatar` | string | `""` | 头像图片路径或 URL |
| `jobTitle` | string | `""` | 作者职位（用于结构化数据） |
| `sameAs` | array | `[]` | 作者在 GitHub、LinkedIn 等平台的主页 URL 列表 |

```toml
[params.author]
    name = "Ethan Jett"
    email = ""
    link = ""
    avatar = ""
    jobTitle = ""
    sameAs = []
```

### 多位作者

可以在 `[params.authors.xxx]` 下额外定义作者，然后在文章 front matter 中用 `author: alice` 或 `authors: [alice, bob]` 引用。子作者的字段除了 `email` 外和 `[params.author]` 相同。

---

## 三、头部导航栏

`[params.header]` 控制顶部导航栏的布局和显示内容。

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `desktopMode` | string | `"fixed"` | 桌面端导航栏模式：`"fixed"`（固定顶部）、`"normal"`（滚动）、`"auto"` |
| `mobileMode` | string | `"auto"` | 移动端导航栏模式，同上 |

### 子模块 `[params.header.title]`

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `logo` | string | `""` | Logo 图片路径或 URL，显示在标题左侧 |
| `name` | string | `"My cool site"` | 站点标题文字 |
| `pre` | string | `""` | 标题前的 HTML，常用于放图标 |
| `post` | string | `""` | 标题后的 HTML，常用于放图标 |
| `typeit` | bool | `false` | 是否给标题加上打字机动画 |

```toml
[params.header]
    desktopMode = "fixed"
    mobileMode = "auto"
    [params.header.title]
        logo = ""
        name = "Ethan Jett's Blog"
        pre = ""
        post = ""
        typeit = false
```

---

## 四、页脚

`[params.footer]` 控制页面底部的版权和信息区。

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `enable` | bool | `true` | 是否启用页脚 |
| `custom` | string | `""` | 自定义 HTML 内容，会替换默认页脚 |
| `hugo` | bool | `true` | 是否显示 Hugo 和 LoveIt 主题信息 |
| `copyright` | bool | `true` | 是否显示版权信息 |
| `author` | bool | `true` | 是否显示作者名 |
| `since` | number | `2022` | 网站创立年份 |
| `icp` | string | `""` | ICP 备案号（仅中国大陆使用） |
| `license` | string | `""` | 许可协议说明 |

```toml
[params.footer]
    enable = true
    hugo = true
    copyright = true
    author = true
    since = 2026
    icp = ""
    license = ""
```

---

## 五、列表页分页

`[params.section]` 控制 `/posts/` 页面，`[params.list]` 控制 `/tags/` 和 `/categories/` 页面。两者字段相同。

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `paginate` | number | `20` | 每页显示的文章数 |
| `dateFormat` | string | `"01-02"` | 文章日期的月-日格式 |
| `rss` | number | `10` | RSS feed 的文章数量 |

```toml
[params.section]
    paginate = 20
    dateFormat = "01-02"
    rss = 10

[params.list]
    paginate = 20
    dateFormat = "01-02"
    rss = 10
```

---

## 六、应用图标

`[params.app]` 定义浏览器标签、手机主屏添加时的图标和颜色。

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `title` | string | `"My cool site"` | 添加到手机主屏时显示的名称 |
| `noFavicon` | bool | `false` | 是否隐藏 favicon |
| `svgFavicon` | string | `""` | SVG 格式 favicon 路径，比 .ico/.png 更现代 |
| `themeColor` | string | `"#ffffff"` | Android 浏览器主题色 |
| `iconColor` | string | `"#5bbad5"` | Safari 图标颜色 |
| `tileColor` | string | `"#da532c"` | Windows 磁贴颜色 |

```toml
[params.app]
    title = "Ethan Jett's Blog"
    noFavicon = false
    svgFavicon = ""
    themeColor = "#ffffff"
```

---

## 七、安全与搜索

### `[params.security]`

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `contentSecurityPolicy` | string | `""` | CSP meta 标签内容（注释状态，按需启用） |
| `referrerPolicy` | string | `"strict-origin-when-cross-origin"` | `meta name="referrer"` 的值 |
| `mermaidSecurityLevel` | string | `"strict"` | Mermaid 图表安全级别，可选 `"strict"` 或 `"loose"` |

### `[params.search]`

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `enable` | bool | `false` | 是否启用搜索功能 |
| `type` | string | `"fuse"` | 搜索引擎类型：`"fuse"`、`"algolia"`、`"pagefind"` |
| `contentLength` | number | `4000` | 每篇文章参与索引的最大字符数 |
| `placeholder` | string | `""` | 搜索框占位提示文字 |
| `maxResultLength` | number | `10` | 最多显示多少条搜索结果 |
| `snippetLength` | number | `30` | 结果中显示的关键词前后字符数 |
| `highlightTag` | string | `"em"` | 结果高亮部分的 HTML 标签 |
| `absoluteURL` | bool | `false` | 搜索索引中是否使用绝对 URL |

```toml
[params.search]
    enable = false
    type = "fuse"
    contentLength = 4000
    maxResultLength = 10
    snippetLength = 30
```

---

## 八、主页

`[params.home]` 控制首页文章列表和概览卡片。

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `paginate` | number | `6` | 首页显示的文章数 |
| `rss` | number | `10` | 首页 RSS 文章数 |
| `enableSocial` | bool | `false` | 是否显示社交信息卡片 |

### `[params.social]`

首页社交信息的图标和链接，按 `"图标名" = "链接"` 的格式填写。可用图标参见 [Font Awesome Icons](https://fontawesome.com/icons)。

```toml
[params.social]
    GitHub = "https://github.com/你的用户名"
    Twitter = ""
    Email = "mailto:you@example.com"
    RSS = "/index.xml"
```

### `[params.image]`

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `quality` | number | `80` | 自动图片处理的质量 |
| `loading` | string | `"lazy"` | 图片加载模式：`"lazy"`、`"eager"` |
| `resizeFilter` | string | `"Lanczos"` | 缩放算法 |

---

## 九、文章全局设置

`[params.page]` 下包含多项子配置，影响所有文章页面。

### `[params.page.comment]` — 评论系统

支持多种评论系统，**每个子块配置一个**，填上参数即启用。支持的系统：

| 配置块 | 说明 |
|---|---|
| `disqus` | [Disqus](https://disqus.com)，需要 `shortname` |
| `gitalk` | [Gitalk](https://github.com/gitalk/gitalk)，需要 GitHub `owner/repo/clientId/clientSecret` |
| `facebook` | Facebook 评论，需要 `appId` |
| `telegram` | [Telegram Comments](https://comments.app)，需要 `siteID` |
| `utterances` | [utterances](https://utteranc.es)，需要 `repo` |
| `giscus` | [giscus](https://giscus.app)，需要 `repo/repoId/category/categoryId` |
| `twikoo` | [Twikoo](https://twikoo.js.org)，需要 `envId` |
| `waline` | [Waline](https://waline.js.org)，需要 `serverURL` |

示例（启用 Gitalk）：

```toml
[params.page.comment.gitalk]
    owner = "你的 GitHub 用户名"
    repo = "你的仓库名"
    clientId = "xxx"
    clientSecret = "xxx"
```

### `[params.page.seo]`

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `images` | array | `[]` | 文章级 OG 图片，每页 front matter 中也可单独设置 |
| `[params.page.seo.publisher]` | object | — | 出版商信息，`name` 和 `logoUrl` |

### `[params.page.library]`

按需引入额外的 CSS / JS：

```toml
[params.page.library]
    [params.page.library.css]
        # 自定义 CSS 路径，或 https://cdn.example.com/some.css
    [params.page.library.js]
        # 自定义 JS 路径，或 https://cdn.example.com/some.js
```

---

## 十、TypeIt 打字动画

`[params.typeit]` 控制导航栏标题的打字机动画效果（前提是 `[params.header.title.typeit = true]`）。

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `speed` | number | `100` | 每步打字速度（毫秒） |
| `cursorSpeed` | number | `1000` | 光标闪烁速度（毫秒） |
| `cursorChar` | string | `"\|"` | 光标字符，支持 HTML |
| `duration` | number | `-1` | 打字完成后光标持续时间，`-1` 表示无限 |

---

## 十一、SEO、验证、统计

### `[params.seo]`

全站级 OG 图片和缩略图。文章无图片时回退到这里。

### `[params.verification]`

网站所有权验证代码，Google Search Console、Bing、Baidu 等平台提交后填入：

```toml
[params.verification]
    google = ""
    bing = ""
    baidu = ""
    yandex = ""
    pinterest = ""
```

### `[params.analytics]`

流量统计：

```toml
[params.analytics.google]
    id = ""
    respectDoNotTrack = false

[params.analytics.fathom]
    id = ""
    server = ""

[params.analytics.plausible]
    dataDomain = ""
```

### `[params.cookieconsent]`

GDPR Cookie 同意横幅：

```toml
[params.cookieconsent]
    enable = false
    [params.cookieconsent.content]
        message = ""
        dismiss = ""
        link = ""
```

---

## 十二、第三方 CDN

`[params.cdn]` 可以让主题自带的第三方库从 CDN 加载，加快国内访问速度：

```toml
[params.cdn]
    # 可选值: "jsdelivr.yml", "jsdelivr.fastly.yml",
    #         "jsdelivr.cloudflare.yml", "unpkg.yml"
    # 为空则使用本地打包文件
    data = ""
```

主题在 `themes/LoveIt/assets/data/cdn/` 下自带了几种预配置，如需自定义，在项目根目录的 `assets/data/cdn/` 下放同名文件覆盖即可。

---

## 完整配置骨架

将上述模块合起来，`hugo.toml` 的典型结构如下：

```toml
baseURL = 'https://example.org/'
locale = 'zh-cn'
title = "Ethan Jett's Blog"
theme = "LoveIt"
defaultContentLanguage = "zh-cn"

[menu]
    [[menu.main]]
        weight = 1
        name = "首页"
        url = "/"

[params]
    defaultTheme = "auto"
    title = "Ethan Jett's Blog"
    description = "Ethan Jett's Blog"
    dateFormat = "2006-01-02"

    [params.author]
        name = "Ethan Jett"

    [params.header]
        desktopMode = "fixed"
        mobileMode = "auto"
        [params.header.title]
            name = "Ethan Jett's Blog"
            logo = ""
            typeit = false

    [params.footer]
        enable = true
        hugo = true
        copyright = true
        since = 2026

    [params.app]
        title = "Ethan Jett's Blog"

    [params.section]
        paginate = 20
        dateFormat = "01-02"

    [params.list]
        paginate = 20
        dateFormat = "01-02"

    [params.search]
        enable = false
        type = "fuse"

    [params.seo]

    [params.verification]

    [params.analytics.google]
        id = ""
```

不需要的模块可以直接删掉，或整段注释掉。Hugo 仅需显式配置的部分。