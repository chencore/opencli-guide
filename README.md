# OpenCLI 完整安装与使用指南

> 原文：[jackwener/OpenCLI](https://github.com/jackwener/opencli) ⭐ 8,700+
>
> OpenCLI 把网站、浏览器会话、Electron 应用和本地工具，统一变成适合人类与 AI Agent 使用的确定性 CLI 接口。无需服务器，运行时不消耗 token，100+ 站点开箱即用。

---

## 目录

- [什么是 OpenCLI](#什么是-opencli)
- [快速开始](#快速开始)
- [安装步骤详解](#安装步骤详解)
- [Browser Bridge 扩展安装](#browser-bridge-扩展安装)
- [核心功能使用](#核心功能使用)
- [AI Agent 集成](#ai-agent-集成)
- [内置命令参考](#内置命令参考)
- [CLI 枢纽](#cli-枢纽)
- [桌面应用控制](#桌面应用控制)
- [下载功能](#下载功能)
- [配置与环境变量](#配置与环境变量)
- [故障排除](#故障排除)
- [更新与维护](#更新与维护)

---

## 什么是 OpenCLI

OpenCLI 是一个**零服务器、零 token 消耗**的 CLI 工具，帮你把各种网站和应用变成可编程的命令行接口。

### 它能做什么

| 类型 | 说明 | 示例 |
|------|------|------|
| **网站适配器** | 100+ 站点已内置命令 | `opencli bilibili hot` / `opencli twitter timeline` |
| **浏览器自动化** | AI Agent 通过你的登录态操作任意网站 | 安装 skill 后让 Agent 帮你查小红书通知 |
| **Electron 应用控制** | 通过 CDP 直接控制桌面应用 | Cursor IDE、ChatGPT App、Notion 等 |
| **CLI 枢纽** | 统一管理本地工具 | `opencli gh pr list` / `opencli docker ps` |
| **下载器** | 下载图片、视频、文章 | `opencli xiaohongshu download <url>` |

### 核心特性

- **账号安全** — 复用 Chrome/Chromium 登录态，凭证不离开浏览器
- **零成本** — 运行时不消耗任何 LLM token
- **确定性输出** — 相同命令，相同结构，每次一致，管道友好
- **AI Agent 友好** — 安装 skill 后，Agent 可自主操作任意网站

---

## 快速开始

### 环境要求

- **Node.js >= 21**（必须）
- **Chrome 或 Chromium**（用于浏览器自动化命令）

```bash
# 检查 Node 版本
node --version

# 安装 OpenCLI
npm install -g @jackwener/opencli

# 安装 Browser Bridge 扩展（见下一节）
# ...

# 验证安装
opencli doctor

# 查看所有可用命令
opencli list

# 跑第一个命令
opencli hackernews top --limit 5
opencli bilibili hot --limit 5
```

---

## 安装步骤详解

### 第一步：安装 Node.js

OpenCLI 要求 Node.js >= 21。如果版本过低，先升级：

```bash
# macOS 使用 Homebrew
brew install node

# 或使用 nvm 管理多版本
nvm install 21
nvm use 21

# 验证
node --version
```

### 第二步：安装 OpenCLI

```bash
# npm 全局安装
npm install -g @jackwener/opencli

# 验证
opencli --version
opencli doctor
```

### 第三步：安装 Browser Bridge 扩展

OpenCLI 通过 Browser Bridge 扩展连接 Chrome。**有两种安装方式：**

#### 方式 A：从 Chrome Web Store 安装（推荐）

1. 打开 [OpenCLI - Chrome Web Store](https://chromewebstore.google.com/detail/opencli/ildkmabpimmkaediidaifkhjpohdnifk)
2. 点击"添加到 Chrome"
3. 确认安装

#### 方式 B：手动安装

1. 到 [GitHub Releases](https://github.com/jackwener/opencli/releases) 下载最新版 `opencli-extension-v{x.x.x}.zip`
2. 解压到本地目录
3. 打开 `chrome://extensions`
4. 开启右上角**开发者模式**
5. 点击"加载已解压的扩展程序"
6. 选择解压后的目录

### 第四步：验证连通性

```bash
opencli doctor
```

输出类似以下内容表示正常：

```
✅ OpenCLI 已就绪
✅ Browser Bridge 已连接
```

---

## 核心功能使用

### 浏览器管理

```bash
# 查看当前浏览器状态
opencli browser state

# 在浏览器中打开网址
opencli browser open https://www.bilibili.com

# 截图
opencli browser screenshot

# 执行 JavaScript
opencli browser eval "document.title"
```

### 多 Profile 管理

如果你有多个 Chrome Profile：

```bash
# 查看已连接的所有 Profile
opencli profile list

# 给 Profile 起别名
opencli profile rename <contextId> work

# 使用指定 Profile
opencli profile use work

# 指定 Profile 运行命令
opencli --profile work bilibili hot
```

### 输出格式

所有命令支持多种输出格式：

```bash
opencli bilibili hot -f json    # JSON
opencli bilibili hot -f yaml    # YAML
opencli bilibili hot -f csv     # CSV（适合表格软件）
opencli bilibili hot -f md      # Markdown
opencli bilibili hot -f table   # 表格（默认）

# 查看详细管道信息
opencli bilibili hot -v
```

### 环境变量配置

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `OPENCLI_DAEMON_PORT` | `19825` | Daemon 监听端口 |
| `OPENCLI_PROFILE` | — | 默认使用的浏览器 Profile |
| `OPENCLI_BROWSER_CONNECT_TIMEOUT` | `30` | 连接浏览器超时（秒） |
| `OPENCLI_BROWSER_COMMAND_TIMEOUT` | `60` | 浏览器命令超时（秒） |
| `OPENCLI_VERBOSE` | `false` | 开启详细日志 |

```bash
# 示例：指定 Profile 运行
OPENCLI_PROFILE=work opencli bilibili hot

# 示例：开启调试模式
OPENCLI_VERBOSE=1 opencli bilibili hot -v
```

---

## AI Agent 集成

OpenCLI 的核心价值之一是让 AI Agent 能够操作任意网站。

### 安装 Skill

```bash
# 安装全部 skills
npx skills add jackwener/opencli

# 或只安装需要的
npx skills add jackwener/opencli --skill opencli-adapter-author
npx skills add jackwener/opencli --skill opencli-browser
```

### Skill 说明

| Skill | 用途 |
|-------|------|
| **opencli-adapter-author** | 让 Agent 实时操作网站或编写新适配器 |
| **opencli-autofix** | 修复坏掉的适配器 |
| **opencli-browser** | 浏览器自动化参考 |
| **opencli-usage** | 命令速查 |
| **smart-search** | 搜索 OpenCLI 已有能力 |

### 使用示例

安装 skill 后，直接用自然语言让 Agent 帮你操作：

```
"帮我查一下小红书有没有新通知"
"写一个获取抖音热榜的适配器"
"把这个页面的前10个商品标题抓下来"
```

Agent 会自动调用 `opencli browser open`、`click`、`type`、`extract` 等命令完成操作。

---

## 内置命令参考

### 常用站点

```bash
# B站
opencli bilibili hot --limit 10
opencli bilibili ranking
opencli bilibili search "关键词"
opencli bilibili user-videos <uid>

# 知乎
opencli zhihu hot
opencli zhihu search "问题"

# 小红书
opencli xiaohongshu search "关键词"
opencli xiaohongshu user <user_id>
opencli xiaohongshu notifications

# Twitter/X
opencli twitter trending
opencli twitter timeline
opencli twitter search "关键词"

# Reddit
opencli reddit hot
opencli reddit popular
opencli reddit search "关键词"

# HackerNews
opencli hackernews top
opencli hackernews new
opencli hackernews ask
```

### 下载功能

```bash
# 小红书帖子下载（图片+视频）
opencli xiaohongshu download "https://xhslink.com/..." --output ./download

# B站视频下载（需先安装 yt-dlp）
brew install yt-dlp
opencli bilibili download BV1xxx --output ./videos

# Twitter 媒体下载
opencli twitter download elonmusk --limit 20 --output ./twitter

# 知乎文章导出
opencli zhihu download <article-url> --output ./articles
```

### 完整站点列表

| 站点 | 命令数 | 说明 |
|------|--------|------|
| xiaohongshu | 14 | 小红书搜索、笔记、评论、下载等 |
| bilibili | 13 | B站热门、搜索、下载、评论等 |
| twitter | 30+ | Twitter/X 全功能操作 |
| zhihu | 7 | 知乎热榜、搜索、下载等 |
| reddit | 13 | Reddit 热帖、搜索、评论等 |
| hackernews | 8 | HackerNews top/new/best/ask/show/jobs |
| amazon | 8 | Amazon 搜索、畅销榜等 |
| 1688 | 5 | 1688 商品搜索、下载 |
| gitee | 3 | Gitee Trending、搜索 |
| nowcoder | 20+ | 牛客网热榜、求职、薪资等 |

**[→ 查看全部 100+ 站点的完整命令列表](https://github.com/jackwener/opencli/blob/main/docs/adapters/index.md)**

---

## CLI 枢纽

OpenCLI 可以统一管理本地安装的命令行工具：

```bash
# 查看所有可用命令（包括外部工具）
opencli list

# 使用 GitHub CLI
opencli gh pr list --limit 5
opencli gh issue list

# 使用 Docker
opencli docker ps
opencli docker images

# 使用 Obsidian
opencli obsidian search query="AI"

# 注册自己的工具
opencli external register mycli
```

---

## 桌面应用控制

OpenCLI 支持通过 CDP 控制 Electron 桌面应用：

### 支持的应用

| 应用 | 说明 |
|------|------|
| **Cursor** | 控制 Cursor IDE — Composer、聊天、代码提取 |
| **Codex** | 驱动 OpenAI Codex CLI Agent |
| **ChatGPT App** | 控制 ChatGPT macOS 桌面端 |
| **Notion** | 搜索、读取、写入 Notion 页面 |
| **Discord** | 消息、频道、服务器管理 |
| **Doubao** | 控制豆包 AI 桌面端 |

详细使用方式请查阅各应用的文档：
[桌面应用适配器文档](./docs/adapters/desktop/)

---

## 下载功能

OpenCLI 支持从多个平台下载内容：

| 平台 | 内容类型 | 命令 |
|------|----------|------|
| xiaohongshu | 图片、视频 | `opencli xiaohongshu download <url>` |
| bilibili | 视频 | `opencli bilibili download <bv_id>`（需 yt-dlp）|
| twitter | 图片、视频 | `opencli twitter download <handle>` |
| zhihu | 文章（Markdown）| `opencli zhihu download <url>` |
| 1688 | 图片、视频 | `opencli 1688 download <item_id>` |
| xiaoyuzhou | 音频、转录 | `opencli xiaoyuzhou download <episode_id>` |

**视频下载依赖 yt-dlp：**

```bash
brew install yt-dlp
```

---

## 配置与环境变量

### 配置文件目录

```
~/.opencli/
├── clis/              # 自定义适配器
├── sites/             # 站点知识缓存
├── xiaoyuzhou.json    # 小宇宙凭证
└── plugins/           # 插件
```

### 环境变量

```bash
# Daemon 端口（默认 19825）
OPENCLI_DAEMON_PORT=19825

# 默认浏览器 Profile
OPENCLI_PROFILE=work

# 浏览器连接超时（秒）
OPENCLI_BROWSER_CONNECT_TIMEOUT=30

# 浏览器命令超时（秒）
OPENCLI_BROWSER_COMMAND_TIMEOUT=60

# 开启调试日志
OPENCLI_VERBOSE=1

# Chrome DevTools Protocol 端点（远程浏览器）
OPENCLI_CDP_ENDPOINT=http://localhost:9222
```

### Debug 模式

```bash
# 终端查看详细日志
OPENCLI_VERBOSE=1 opencli bilibili hot -v

# 查看 DOM 快照调试信息
DEBUG_SNAPSHOT=1 opencli browser state

# 保持浏览器窗口在前台
opencli browser open https://example.com --focus
```

---

## 故障排除

### 常见问题

#### "Extension not connected"

Browser Bridge 扩展未连接：

1. 确认扩展已从 Chrome Web Store 安装
2. 打开 `chrome://extensions` 检查扩展状态
3. 尝试重新启动 Chrome

#### "Cannot access a chrome-extension:// URL"

可能有其他扩展干扰：

1. 暂时禁用其他扩展
2. 重新加载 OpenCLI 扩展

#### 空数据或 "Unauthorized"

登录态过期：

1. 在 Chrome 中手动打开目标网站
2. 重新登录
3. 再次尝试命令

#### "Node API errors / missing fetch"

Node.js 版本过低：

```bash
node --version  # 确认 >= 21
```

### Daemon 诊断

```bash
# 检查 Daemon 状态
curl localhost:19825/status

# 查看日志
curl localhost:19825/logs
```

---

## 更新与维护

### 更新 OpenCLI

```bash
# 升级到最新版
npm install -g @jackwener/opencli@latest

# 刷新 Skills
npx skills add jackwener/opencli
```

### 从源码安装

```bash
git clone git@github.com:jackwener/opencli.git
cd opencli
npm install
npm run build
npm link
```

加载源码版 Browser Bridge 扩展：
1. 打开 `chrome://extensions`
2. 启用**开发者模式**
3. 点击**加载已解压的扩展程序**
4. 选择本仓库的 `extension/` 目录

---

## 相关链接

- 官方仓库：https://github.com/jackwener/opencli
- npm 包：https://www.npmjs.com/package/@jackwener/opencli
- Chrome 商店：https://chromewebstore.google.com/detail/opencli/ildkmabpimmkaediidaifkhjpohdnifk
- 内置命令列表：[docs/adapters/index.md](https://github.com/jackwener/opencli/blob/main/docs/adapters/index.md)
- 扩展指南：[docs/guide/extending-opencli.md](https://github.com/jackwener/opencli/blob/main/docs/guide/extending-opencli.md)