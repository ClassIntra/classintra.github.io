---
layout: home

hero:
  name: ClassIntra
  text: 校园内网 WebOS
  tagline: 校园内网 WebOS 平台 · 类 iOS 设计 · 横屏平板优化 · v2.0 全新升级
  actions:
    - theme: brand
      text: 🚀 10 分钟部署
      link: /deployment/beginner
    - theme: alt
      text: 🧰 运维控制台（零命令行）
      link: /ops/
    - theme: alt
      text: 🧑‍💻 写第一个应用
      link: /development/first-app
    - theme: alt
      text: 📖 使用指南
      link: /quick-start/basic-usage
    - theme: alt
      text: GitHub
      link: https://github.com/ClassIntra/ClassIntra

features:
  - icon: 🖥️
    title: 桌面系统
    details: 类 iOS 启动台，应用图标分页排列、壁纸切换、锁屏、通知中心（超能岛），专为横屏平板优化。
    link: /quick-start/basic-usage
    linkText: 基本使用 →
  - icon: 💬
    title: 即时通讯
    details: 公共聊天、班级群聊（管理员/审批/禁言/群昵称/多公告回执）、私聊、@ 提及、表情回应、撤回与已读，基于 WebSocket 实时通信。
    link: /concepts/websocket
    linkText: WebSocket 通信 →
  - icon: 👤
    title: 个人主页
    details: 从聊天、社区头像点入的个人详情页：封面大图、头像、统计数据、帖子流与关注操作一览。
    link: /quick-start/basic-usage
    linkText: 基本使用 →
  - icon: 📝
    title: 社区论坛
    details: 发帖、评论、点赞、收藏、Markdown + LaTeX 渲染，签到、发帖获取经验与排行榜。
    link: /concepts/
    linkText: 核心概念 →
  - icon: 📁
    title: 资源仓库
    details: 文件浏览与搜索、PDF 在线预览、MKV/MP4 视频流播放（自研 ffmpeg 流式转码）、云盘与客上传。
    link: /deployment/
    linkText: 部署运维 →
  - icon: 🎵
    title: 音乐播放
    details: 在线播放列表、LRC 歌词同步、背景播放、超能岛快捷控制。
    link: /quick-start/basic-usage
    linkText: 基本使用 →
  - icon: 🌐
    title: 超能岛浏览器
    details: 内嵌网页浏览 + 服务端无头渲染的兼容模式，Chrome 80 / X5 等老内核平板也能打开网页。
    link: /quick-start/basic-usage
    linkText: 基本使用 →
  - icon: 🔗
    title: 跨班协作
    details: 跨班转账与红包（账本两阶段结算）、跨班公告、消息中继与延迟择优；班与班之间像同班一样协作。
    link: /releases/2.0.0
    linkText: 2.0 发布说明 →
  - icon: ⚙️
    title: 管理后台
    details: 用户管理、广播通知、班干委任、应用管控（远程启用/禁用桌面应用）、操作日志。
    link: /concepts/app-control
    linkText: 应用管控 →
  - icon: 🧰
    title: 运维控制台
    details: ClassIntraOps 桌面工具（测试版）——服务状态仪表、密钥配置、跨班对端探活、一键安装更新，单文件免安装。
    link: /ops/
    linkText: 使用指引 →
---

## 快速导航

| 板块 | 描述 | 链接 |
|------|------|------|
| 🎉 2.0 发布说明 | 新能力、升级注意事项与发布前验证结果 | [进入](/releases/2.0.0) |
| 🚀 10 分钟部署 | 零基础保姆级部署：装、初始化、让全班平板连上（含 Ops 图形界面方式） | [进入](/deployment/beginner) |
| 🧰 运维控制台 | ClassIntraOps 桌面工具：下载、图形界面完成部署与日常运维（测试版） | [进入](/ops/) |
| 🧑‍💻 写第一个应用 | 第三方开发者教程：从脚手架到发布上架 | [进入](/development/first-app) |
| 🚀 快速开始 | 安装、启动、基本使用 | [进入](/quick-start/) |
| 🧠 核心概念 | 架构、应用、Manifest、主题、WebSocket、认证 | [进入](/concepts/) |
| 🛠 应用开发 | 写应用 / 插件 / 主题 / 小组件，含 SDK 与兼容红线 | [进入](/development/) |
| 🌐 市场与生态 | 发布上架、包格式规范、与外部系统集成 | [进入](/development/) |
| ⚙️ 平台开发 | 改 ClassIntra 主仓库本身（内核、CLI、工具链） | [进入](/development/) |
| 🚢 部署运维 | 生产部署、教育场景、配置项、监控 | [进入](/deployment/) |
| 📡 API 参考 | 服务端 API、前端 API、类型定义 | [进入](/api/) |
| 🎨 UI & 主题 | 组件库、主题定制、图标系统 | [进入](/ui/) |

## 宣传片

<iframe src="https://player.bilibili.com/player.html?bvid=BV1EMhG65Eky&page=1&danmaku=0" scrolling="no" border="0" frameborder="no" framespacing="0" allowfullscreen="true" loading="lazy" style="display:block;width:100%;aspect-ratio:16/9;border:0;border-radius:12px;box-shadow:0 8px 28px rgba(0,0,0,.12);"></iframe>

> 或前往 B 站观看：[【ClassIntra —— 一款简单易用的校园内网 WebOS 平台】](https://www.bilibili.com/video/BV1EMhG65Eky/)

## 为什么选择 ClassIntra？

ClassIntra 为班级教室场景而生 —— 一台服务器 + 一台平板 = 完整的班级数字平台。无需外网，局域网即可运行。基于 **Vue 2.7 + Vite 6** 构建，采用类 iOS 设计语言，专为横屏平板（960×600）优化，同时适配桌面浏览器。

### 核心优势

- **校园内网优先**：局域网即可运行，无需外网，数据不出校
- **横屏平板优化**：专为 960×600 横屏平板设计，触控优先，最小触摸区域 44px
- **类 iOS 设计**：自研 `ios/` 组件库，启动台、Dock 栏、超能岛通知中心
- **完整班级生态**：聊天、社区、云盘、音乐、课表、日历、天气、计算器等十余个内置应用，覆盖班级日常
- **跨班级联动**：WebSocket 中继实现消息/公告实时同步，跨班支付与红包两阶段结算，局域网与 Tailscale 双地址按实测延迟择优
- **细节体验**：@ 高亮与键盘选人、toast 生命周期进度、收藏心跳、撤回轻文案、Unsplash 授权实景壁纸；全站不绘制焦点轮廓，触控目标 ≥44px
- **应用管控**：管理员/班干可远程启用或禁用桌面上的每个应用
- **Chrome 80 兼容**：通过 `@vitejs/plugin-legacy` 适配老旧教育终端
- **深色/浅色主题**：跟随系统自动切换或手动选择

### 技术栈

| 层级 | 技术 |
|------|------|
| **前端框架** | Vue 2.7 + Vue Router 3 + Vuex 3 |
| **构建工具** | Vite 6 + `@vitejs/plugin-vue2` + `@vitejs/plugin-legacy` |
| **UI 风格** | 类 iOS 设计系统（自研 `ios/` 组件库） |
| **后端框架** | Express 4 |
| **数据库** | better-sqlite3（嵌入式，零配置） |
| **实时通信** | ws（WebSocket） |
| **认证** | JWT（RS256 非对称签名，jsonwebtoken + bcryptjs） |
| **Markdown** | marked + highlight.js + KaTeX + Mermaid |
| **视频** | 自研流式转码（ffmpeg + fragmented MP4）+ Video.js |
| **包管理** | pnpm workspace（monorepo） |

### 适用场景

- 🏫 **班级教室**：一台服务器 + 多台平板，构建班级数字平台
- 🖥️ **机房部署**：Chrome 80 老旧教育终端兼容，局域网运行
- 📱 **横屏平板**：960×600 横屏优化，触控优先
- 🎓 **校园内网**：无需外网，数据不出校，安全可控
- 🔗 **跨班级联动**：多班级公共聊天室实时同步，Tailscale 组网

## 快速开始

::: tip 💡 零基础用户看这里
如果你不想碰命令行，请直接使用 **[运维控制台 ClassIntraOps](/ops/)** —— 下载一个 exe（免安装），图形界面完成「定位仓库 → 配置密钥 → 启动服务」全套操作，**无需任何开发经验**。Ops 主要面向零基础用户；下面的命令行步骤面向开发者与需要本地调试的场景。
:::

只需 4 步即可在本地启动 ClassIntra（开发者 / 本地调试方式）：

```bash
# 1. 克隆仓库
git clone https://github.com/ClassIntra/ClassIntra.git
cd ClassIntra

# 2. 安装依赖
pnpm install

# 3. 配置环境变量
cp server/.env.example server/.env
# 编辑 server/.env（可选：RS256 密钥对首次启动自动生成，JWT_SECRET 仅作过渡/兜底）

# 4. 启动开发服务器（前后端并行）
pnpm dev
```

启动后访问 <http://localhost:20001>，首次使用请访问 `/setup` 完成班级初始化。

::: tip 完整指南
详细安装步骤、环境变量、首次配置、常见问题请参考 [安装指南](/quick-start/installation)。
:::

## 获取帮助

- 📌 **[GitHub Issues](https://github.com/ClassIntra/ClassIntra/issues)** — 提交 Bug 报告或功能建议
- 💬 **[GitHub Discussions](https://github.com/ClassIntra/ClassIntra/discussions)** — 讨论与问答
- 👥 **[加入 QQ 群【ClassIntra】](http://qm.qq.com/cgi-bin/qm/qr?_wv=1027&k=y_6ndZUGpNu6dTuvpI4U3NQDs5FtIzIx&authKey=Tbq7hC6Ppe2r2WPKpvqLw1xnzjET5sfWBE45XjSvKOSJagX2WkkTx1Pat2EbqshZ&noverify=0&group_code=1074276021)** — 交流使用问题与项目动态
- 📖 **[官方文档](/quick-start/)** — 完整使用与开发指南
- 🔧 **[部署文档](https://github.com/ClassIntra/ClassIntra/blob/main/DEPLOY.md)** — 多机中继、Tailscale 组网、HTTPS 配置

## 社区与贡献

ClassIntra 采用 **Vibe Coding** 开发模式：人类负责构思产品形态、交互体验与功能规划，AI 辅助完成编码实现、测试与文档。欢迎社区贡献：

1. Fork 仓库并创建特性分支：`git checkout -b feature/your-feature`
2. 遵循 Vue 2 Options API 与 ES2017 JavaScript 风格
3. 单引号、2 空格缩进、kebab-case 文件名
4. 提交信息使用 conventional commits（`feat:` / `fix:` / `docs:` / `refactor:`）
5. 发起 Pull Request 并关联 issue

::: info 许可证
ClassIntra 基于 [MIT 协议](https://github.com/ClassIntra/ClassIntra/blob/main/LICENSE) 开源，可自由使用、修改、分发。
:::
