## Anawaert Website
[Anawaert 官方网站](https://www.anawaert.com)仓库，基于 [Hugo](https://gohugo.io/) 构建，主要用于展示工作室介绍、导航入口与联系信息。

### 技术信息
* Hugo (Extended)
* Hugo Modules
* `hugo-fresh` 主题（通过 Git Submodule 引入）
* Bulma（由主题引入）
* Formspree（联系表单提交）

### 快速开始
#### 克隆仓库（含子模块）
``` bash
git clone --recurse-submodules https://github.com/Anawaert/Anawaert-Website.git
cd Anawaert-Website
```

如果已经克隆过但没有子模块：
``` bash
git submodule update --init --recursive
```

#### 本地预览
``` bash
hugo server
```

默认访问：`http://localhost:1313/`

#### 生产构建
``` bash
hugo
```

构建产物位于 `public/`。

### 目录结构

``` text
.
├─ hugo.yaml                 # 站点主配置（导航、首页区块、联系表单、页脚等）
├─ content/
│  └─ about/
│     └─ index.md            # “关于 Anawaert Studio”页面内容
├─ static/
│  └─ images/                # 站点使用的 logo、插图、favicon
├─ themes/
│  ├─ hugo-fresh/            # 主题子模块
│  └─ bulma/                 # CSS 框架子模块
└─ archetypes/
   └─ default.md             # 新页面默认 Front Matter 模板
```

### 常见问题
#### 子模块拉取失败
`themes/*` 的子模块 URL 当前为 SSH 形式，即 `git@github.com:...`，  
请确认本机已配置可访问对应仓库的 GitHub SSH Key，否则请改用 HTTPS 形式。

#### Hugo 缓存目录权限报错（在 Windows 上可能会出现）
若出现缓存目录写入报错，可在当前终端指定项目内缓存目录再执行以下 PowerShell 命令：
``` PowerShell
$env:HUGO_CACHEDIR = ".\\.hugo_cache"
hugo
```

### 写在最后
欢迎关注 Anawaert！😄
