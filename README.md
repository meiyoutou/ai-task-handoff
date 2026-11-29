# AI Task Handoff：用一条链接或 MCP，让 AI 唤醒你的专业工作台

> **把「想清楚」和「做出来」分层——像 Super Agent 的分工思路，但用于跨应用协作。**
>
> 💡 **核心观点**：说了这么多，并不是说 URL 唤醒有多么高深或完美（它也受限于容量和单向传参，有自己的优缺点，只是一个务实的折中方案）。**真正想表达的是：我们不必拘束于把所有工具都硬塞进同一个应用、造一个臃肿的「超级大应用」；而是把大模型当作「大脑」，让各种独立的专业应用像工具一样通过接口或协议接入大脑联调。**
>
> - 📕 **小红书实践笔记**：[我用一条链接，让 AI 唤醒我的工作台](https://xhslink.cn/o/2Zt6RyPPoCE)
> - 📝 **在线技术博客长文**：[https://meiyoutou.github.io/ai-task-handoff/](https://meiyoutou.github.io/ai-task-handoff/) ｜ [Markdown 稿件（含外链图，可直发知乎/掘金/公众号）](./blog/ai-task-handoff-blog.md)
> - 🔗 **在线 HTTPS 跳板页 Demo**：[点击体验唤醒跳板页](https://meiyoutou.github.io/ai-task-handoff/open/?prompt=%E8%B5%9B%E5%8D%9A%E6%9C%8B%E5%85%8B%E9%9B%A8%E5%A4%9C%E9%9C%93%E8%99%B9%E8%A1%97%E6%99%AF&size=1024x1024&model=flux&auto=0)

![架构总览](./assets/slide-04.png)

---

## 为什么做这件事？

在日常使用 AI 时，我们经常遇到一个两难问题：

- **通用 AI 聊天应用（如手机版 / 网页版 ChatGPT、Claude、豆包、DeepSeek）**：多轮上下文好、随时随地聊创意很顺手，但在执行专业任务（比如精细生图、分镜视频、复杂排版）时，缺乏专业画布与参数控制，手机端也无法自由接入自己的 API Key。
- **自己开发的专业工作台（如生图 Studio、视频工具、垂直 Agent）**：参数可控、功能专业、支持自带 API Key，但没有必要为了「聊方案」把整套聊天界面和上下文系统从头复刻一遍。

与其造一个什么都塞进去的臃肿大应用，不如让每个工具**保持单一、纯粹、专业**，再用轻量标准的方式把它们连接起来：

| 层级 | 角色定位 | 负责内容 | 类比 Super Agent |
| :--- | :--- | :--- | :--- |
| **上游：任务协调层** | 通用 AI 聊天客户端 | 理解需求、多轮推敲方案、整理提示词与结构化参数 | `Router / Planner` |
| **中游：任务交接层** | **URL 传入信息** / **MCP 控制工具** | 把整理好的参数投递进应用，或由客户端直接调用工具 | `Handoff / Protocol` |
| **下游：专业执行层** | 独立专业工作台 | 画布控制、模型与参数微调、使用本地/自有 API Key 执行 | `Specialist Worker` |

---

## 两种连接方式：URL 传入信息 vs. MCP 控制工具

这套方案在桌面端和移动端把 **URL 唤醒** 与 **MCP 接口** 结合互补：

| 维度 | 方式 A：URL 唤醒（传入信息） | 方式 B：MCP 接口（控制工具） |
| :--- | :--- | :--- |
| **核心作用** | 单向把整理好的提示词与参数投递进工作台 | 让 AI 客户端直接调用并操作工作台能力 |
| **适用客户端** | **所有能聊天的 AI**（手机/网页版 ChatGPT、豆包、Kimi、DeepSeek 等） | 支持 MCP 的客户端（Claude Desktop、Cursor、Windsurf 或远程鉴权 MCP） |
| **后台常驻要求** | **零后台常驻**（系统协议注册，点击链接直接冷启动拉起应用） | 需要工作台进程运行（本地 HTTP）或部署远程 HTTPS MCP 服务 |
| **跨设备能力** | **天然随云端聊天记录同步**（电脑点拉起电脑版，手机点拉起移动版） | 本地 `127.0.0.1` 仅限本机；跨设备需配合隧道或远程 OAuth 部署 |
| **交互深度** | 轻量传参（默认填入输入框，支持检查后提交或设置自动执行） | 双向通信（支持直接传参考图、触发执行、查询状态、取回结果） |

---

## URL 唤醒四步链路（静态 HTTPS 跳板页 → 原生协议）

为什么不让聊天 AI 直接输出 `myapp://...` 自定义协议？因为大多数 AI 客户端的 Markdown 渲染器只会把 `https://` 识别为可点击链接。

因此采用 **「静态 HTTPS 跳板页 + 原生自定义协议 / Android Intent」** 四步转发：

```text
[1. AI 聊天窗口]
   输出 URL 编码后的跳板链接：
   https://meiyoutou.github.io/ai-task-handoff/open/?prompt=...&size=1024x1024&model=flux&auto=0
          │
          ▼ 用户点击链接
[2. 静态 HTTPS 跳板页 (GitHub Pages)]
   解析 Query 参数 → 组装自定义协议 URL (如 myapp://open?...) 与 Android Intent
   尝试自动唤起应用，并在页面提供三个兜底按钮：
   [仅填入 (auto=0)]   [立即执行 (auto=1)]   [复制指令]
          │
          ▼ 系统协议拉起 (冷启动或热唤醒)
[3. 桌面端 / 移动端原生层]
   - 桌面端 (Tauri / Electron)：注册 Deep Link 协议，捕获启动参数或单实例事件
   - 安卓端 (MainActivity)：注册 VIEW + BROWSABLE Intent Filter，缓存冷启动链接并投递给前端
          │
          ▼ 前端解析并接管
[4. 工作台输入流程]
   解析 prompt / model / size / auto 等参数 → 自动填入现有输入框
   默认仅填入待用户确认；若开启自动执行且链接未显式指定 auto=0，则直接提交执行
```

> 📦 本仓库 [`docs/open/index.html`](./docs/open/index.html) 已内置一份**零依赖、开箱即用的静态 HTTPS 跳板页模板**，开启 GitHub Pages 即可直接使用。

---

## 一键复用：给编码 AI 的开发需求提示词

如果你想让自己的应用（Tauri / Electron / Flutter / React Native / 原生桌面与移动应用）也接入这套 **URL 唤醒 + 跳板页 + 剪贴板兜底 + AI 引导词复制** 能力，直接把下面这段提示词发给负责改你项目代码的 **编码 AI（Cursor / Claude Code / GitHub Copilot）**：

```text
请结合当前项目，实现外部 AI 聊天点击链接唤醒本应用，并将提示词与参数带入现有输入流程。

通过静态 HTTPS 跳板页转发自定义协议与移动端 Intent（页面提供仅填入、立即执行、复制指令按钮），打通双端协议注册、原生冷热启动缓存投递，并支持输入框粘贴与剪贴板解析。

默认仅填入，可在设置中切换自动执行，并提供图标按钮一键复制 AI 引导词（引导 AI 输出 URL 编码后的跳板链接；需参考图或附件时不放进 URL，在正文中提醒用户添加）。
```

> 💡 **注意区分两段提示词**：
> 1. **上面这段**是发给 **编码 AI** 帮你改项目代码用的（见 [`prompts/coding-ai-prompt.md`](./prompts/coding-ai-prompt.md)）。
> 2. 项目改造完成后，你的应用设置里会多出一个**「复制 AI 引导词」按钮**——点它复制出来的那段话，才是发给 **ChatGPT / 豆包 / DeepSeek** 等聊天 AI 用的（模板见 [`prompts/chat-ai-guide-template.md`](./prompts/chat-ai-guide-template.md)）。

---

## 工程边界与安全设计

1. **任务交接 ≠ 完整上下文共享**：URL 传递的是收敛整理后的提示词与结构化参数，保持轻量可控。
2. **参考图与大附件不塞进 URL**：URL 长度有限，不适合塞 Base64 大图。需要参考图时，引导词会让 AI 在正文提醒用户手动添加，或通过「复制图片 → 切到应用粘贴 / 系统分享菜单 (`ACTION_SEND`)」配合使用。
3. **跨设备同步 ≠ 自动远程控制**：云端聊天记录里的链接在电脑和手机都能点，但默认由**点击链接的那台设备**唤醒对应端工作台并执行。
4. **绝不把 API Key 放进 URL**：API Key 只保存在工作台本地配置中；且默认行为是「仅填入 (`auto=0`)」，防止点击外部链接被静默扣费。
5. **生图结果如何回传给聊天 AI**：普通 URL 是单向唤醒；若想把产出图片发回原对话继续讨论，最顺手的方式是在工作台点「复制图片」后切回聊天框直接粘贴，或在移动端调用系统原生分享 (`Intent.ACTION_SEND`)。

---

## 未来展望：专业可以独立，能力可以连接

未来的 AI 应用生态，未必都要变成包揽一切的超级单体软件。

- **AI 像大脑一样负责理解与调度**（多轮沟通、拆解需求、规划方案）
- **专业工具通过标准接口提供硬核能力**（URL 传入信息 / MCP 控制工具 / 授权 API）

**开放接口 ≠ 开放源码 ≠ 免费白嫖。**
独立开发者与垂直团队完全可以保留核心代码与专业壁垒，通过授权或付费接口向 AI 开放能力——让每个应用保持纯粹，也让它们不再彼此孤立。

---

## 图文详解（10 张完整架构与流程卡片）

<p align="center">
  <img src="./assets/slide-01.png" width="48%" />
  <img src="./assets/slide-02.png" width="48%" />
</p>
<p align="center">
  <img src="./assets/slide-03.png" width="48%" />
  <img src="./assets/slide-04.png" width="48%" />
</p>
<p align="center">
  <img src="./assets/slide-05.png" width="48%" />
  <img src="./assets/slide-06.png" width="48%" />
</p>
<p align="center">
  <img src="./assets/slide-07.png" width="48%" />
  <img src="./assets/slide-08.png" width="48%" />
</p>
<p align="center">
  <img src="./assets/slide-09.png" width="48%" />
  <img src="./assets/slide-10.png" width="48%" />
</p>

---

## 目录结构

```text
.
├── README.md                              # 架构说明、方案对比与完整指南
├── docs/
│   └── open/
│       └── index.html                     # 零依赖静态 HTTPS 跳板页模板（可直接部署 GitHub Pages）
├── prompts/
│   ├── coding-ai-prompt.md                # 发给编码 AI 的一键改造提示词
│   └── chat-ai-guide-template.md          # 发给日常聊天 AI 的引导词模板
└── assets/
    └── slide-01.png .. slide-10.png       # 10 张架构与交互图解卡片
```

## License

MIT License
