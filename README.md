# 第三方 AI 工具收藏 👁️

本项目是为个人核心 AI Agent（如 Claude Code, Cursor, Windsurf, Antigravity 等）构建的能力扩展收藏库。我们从互联网上搜集优秀的第三方 Skill、MCP 服务、CLI 脚本及提效工具，确保存档内容的完整性与技术专业性。

---

## 📂 仓库结构

本项目采用扁平化的物理目录结构，便于直接在 GitHub 或本地快速访问各个工具：

```text
第三方AI工具收藏 (ai-tools)/
├── README.md                   # 全局工具索引概览（本文件）
└── tools/                      # 统一的分类工具/技能存放目录
    ├── antigravity-tools/      # Antigravity tools 专属分类目录
    │   └── chuanban-antigravity-theme-patch/
    ├── mcp-servers/            # MCP 工具分类目录
    │   ├── enquire-mcp/
    │   ├── fast-note-sync-service/
    │   ├── mcp-toolbox/
    │   └── windows-mcp/
    ├── web-retrieval/          # 网络与检索工具分类目录
    │   ├── agent-reach/
    │   ├── anysearch-skill/
    │   ├── bili-note/
    │   ├── last30days-skill/
    │   ├── last30days-skill-cn/
    │   ├── maigret/
    │   ├── scrapling/
    │   ├── shy-downloader/
    │   ├── video-batch-download/
    │   └── z-skills/
    ├── office-creative/        # 办公与设计工具分类目录
    │   ├── aham-voice/
    │   ├── ai-write-flow/
    │   ├── cangjie-skill/
    │   ├── claude-for-legal-ZH/
    │   ├── dashi-ppt-skill/
    │   ├── figedit/
    │   ├── gorden-ppt-skill/
    │   ├── humanizer-zh/
    │   ├── markitdown/
    │   ├── taste-skill/
    │   ├── ten-step-learning/
    │   └── vibe-resume-skill/
    ├── productivity-developer/ # 效能与开发工具分类目录
    │   ├── agency-agents/
    │   ├── agent-skills/
    │   ├── agy-powertools/
    │   ├── ai-website-cloner-template/
    │   ├── andrej-karpathy-skills/
    │   ├── awesome-llm-apps/
    │   ├── codegraph/
    │   ├── craft-anything/
    │   ├── easy-vibe/
    │   ├── godogen/
    │   ├── headroom/
    │   ├── marketingskills/
    │   ├── ponytail/
    │   ├── prompt-optimizer/
    │   ├── qima/
    │   ├── skill-creator-cn/
    │   ├── skill-doctor/
    │   ├── skills/
    │   └── superpowers/
    ├── finance-investment/     # 金融理财分类目录
    │   ├── cyberagent/
    │   └── uzi-skill/
    └── entertainment-lifestyle/# 趣味生活与个人助理分类目录
        ├── cyber-divination/
        ├── mingli-master/
        ├── nihaixia/
        └── ziwei-doushu/
```

---

## 🛠️ 收藏工具索引

所有的工具均统一扁平化放置于 `tools/` 目录下，并按以下逻辑分类进行归纳：

### 🚀 Antigravity tools

专为 Google Antigravity 客户端打造的主题美化、汉化、统计看板与原生体验增强工具：

| 工具名称 | 核心功能 | 触发场景 | 详细说明 |
| :--- | :--- | :--- | :--- |
| **chuanban-antigravity-theme-patch** | 面向 Google Antigravity 的轻量级主题美化、四层字体排版、2,228 条母语级汉化与本地只读 SQLite 实时指标胶囊/Token 统计补丁，支持五段式日夜配色、中英一键双切与 2.5s 热重载无损定制 | 需要美化 Antigravity 界面配色与中西文字体排版、启用中文界面汉化、查看实时上下文速率与多维 Token 统计时 | [👉 详细配置与使用指南](tools/antigravity-tools/chuanban-antigravity-theme-patch/README.md) |
| **agy-powertools** | Antigravity 2.0 原生全能增强插件，提供九种界面语言、上下文与速度统计、本地用量与请求看板、紧凑排版与阶段汇报、会话分支与原位编辑、全文检索、多账号切换、免 TUN 独立代理及 SSH/WSL2 支持 | 需要为 Antigravity 2.0 增强中文/多语言界面、查看用量与 Token 热力图看板、使用会话分支/原位编辑/全文搜索、管理多账号或配置免 TUN 独立代理时 | [👉 详细配置与使用指南](tools/antigravity-tools/agy-powertools/README.md) |

### 🔌 MCP 工具 (MCP Servers)

通过 Model Context Protocol 向 AI 客户端提供可调用的外部工具接口与服务：

| 工具名称 | 核心功能 | 触发场景 | 详细说明 |
| :--- | :--- | :--- | :--- |
| **enquire-mcp** | 厂商中立、时效感知的 Obsidian 长期记忆与检索 MCP 服务，支持 BM25 + 本地向量检索与重排、Louvain 社区图谱增强，零云端调用 | 将个人 Obsidian 仓库配置为 AI 客户端（Cursor、Claude Code等）的本地时效感知长期记忆库时 | [👉 详细配置与使用指南](tools/mcp-servers/enquire-mcp/README.md) |
| **fast-note-sync-service** | 支持原生 MCP 协议和 REST API 的高性能 Obsidian 多端实时同步与网页管理服务平台，打通 AI 对个人知识库的读写通道 | 将本地 Obsidian 笔记仓库发布或同步到远端，或接入 Cursor 等 AI 客户端的 MCP 协议读写笔记时 | [👉 详细配置与使用指南](tools/mcp-servers/fast-note-sync-service/README.md) |
| **mcp-toolbox** | 数据库 MCP 服务与自定义工具框架，支持一键连接 PostgreSQL、MySQL 等关系型及非关系型数据库，提供安全 SQL 执行和 NL2SQL 能力 | 当 Agent 需要直接读取、查询或操作数据库（AlloyDB, BigQuery, Spanner, Postgres, MySQL 等），或需要构建安全的数据库交互工具时 | [👉 详细配置与使用指南](tools/mcp-servers/mcp-toolbox/README.md) |
| **windows-mcp** | 专为 Windows 系统打造的原生 Computer Use MCP 服务，通过 Windows UI Automation (UIA) 深度整合鼠标、键盘、窗口管理、进程操控与浏览器 DOM 交互，支持无视觉大模型端到端操控 Windows | 让 AI 客户端（Claude Desktop、Cursor、Antigravity 等）拥有原生操控 Windows 桌面应用、模拟键鼠操作、自动化回归测试与跨软件协作能力时 | [👉 详细配置与使用指南](tools/mcp-servers/windows-mcp/README.md) |

### 🌐 网络与检索工具 (Web & Retrieval Tools)

专注于网页数据爬取、实时检索、音视频内容抓取与过滤：

| 工具名称 | 核心功能 | 触发场景 | 详细说明 |
| :--- | :--- | :--- | :--- |
| **Agent-Reach** | 一键为 Agent 接入全网（推特、Reddit、B站等）免 API 费用的阅读与搜索能力 | 当 Agent 需要阅读/搜索推特、总结视频字幕、刷小红书等，且不想折腾繁琐 API 时 | [👉 详细配置与使用指南](tools/web-retrieval/agent-reach/README.md) |
| **Scrapling** | 高性能自适应网页抓取与解析框架，内置防爬绕过（Cloudflare）、无头浏览器自动化、并发 Spider 及 AI 友好 MCP 服务 | 需要对复杂网页（强动态加载、有反爬限制）进行大规模爬取，或为 AI 客户端提供网页数据提取 MCP 服务时 | [👉 详细配置与使用指南](tools/web-retrieval/scrapling/README.md) |
| **anysearch-skill** | 为 AI 智能体提供统一的搜索引擎层，支持通用全网检索、社交媒体垂直发现、多句并发批量搜索，以及网页内容纯净化提取 Markdown | 当 Agent 需要实时上网检索多条背景信息、总结网页内容、或在社交平台上进行深度舆情发现时 | [👉 详细配置与使用指南](tools/web-retrieval/anysearch-skill/README.md) |
| **last30days-skill** | 基于点赞、预测赔率等真实反馈对信息加权打分，提供过去 30 天跨社交平台（Reddit、X、YouTube 视频转录等）的聚类搜索与舆情提炼 | 需要对人物、产品、事件或技术进行深度近况侧写，或者对近期社交媒体上的爆点与趋势进行横向监控时 | [👉 详细配置与使用指南](tools/web-retrieval/last30days-skill/README.md) |
| **last30days-skill-cn** | 专门面向中国 8 大主流平台（小红书、知乎、抖音、微信、B站、百度、微博、头条）最近 30 天内容深度研究与热度加权分析，生成 Swiss 风格离线 HTML 研报 | 针对国内主流社交/视频平台进行近期热点研究、品牌舆情监控及生成可视化 HTML 报告时 | [👉 详细配置与使用指南](tools/web-retrieval/last30days-skill-cn/README.md) |
| **maigret** | 基于公开用户名跨 3000+ 站点进行公开账号查找与关联信息提取，生成 HTML 交互地图与 PDF 档案报告 | 根据已知用户名发现其公开社交账号、生成公开档案及进行跨平台轨迹提炼时 | [👉 详细配置与使用指南](tools/web-retrieval/maigret/README.md) |
| **bili-note** | 提炼 B 站视频、音频转写、图文动态与评论，按信息量动态控制笔记预算，归档为 Markdown 知识笔记 | 提取、总结、整理 B 站视频/图文/动态内容，保存至本地或 Obsidian 知识库 | [👉 详细配置与使用指南](tools/web-retrieval/bili-note/README.md) |
| **video-batch-download** | 多平台（抖音、B站、小红书）公开视频批量下载与本地语音转写工具，支持分离流合并，本地 faster-whisper 转录和结构化输出 | 批量下载抖音/B站/小红书公开视频，或转录音频内容为文本进行后续分析时 | [👉 详细配置与使用指南](tools/web-retrieval/video-batch-download/README.md) |
| **SHY-downloader** | 面向 15+ 平台（微信视频号/抖音/小红书/YouTube/B站/海外社交平台）的通用视频下载与 ASR 转写 CLI，支持微信视频号零配置解析、抖音去水印、断点续传与博主批量追踪 | 当需要跨多平台批量下载短视频/长视频、解析微信视频号、提取无水印视频流及进行本地或云端 ASR 语音文案转写时 | [👉 详细配置与使用指南](tools/web-retrieval/shy-downloader/README.md) |
| **z-skills** | 面向中文创作与自动化任务的技能套件，涵盖网页与视频素材采集下载、多模态学习、文档/表格转换与编辑、邮件处理及证据型问答 | 批量采集网页素材、下载全平台视频、文档与表格格式互转、邮件处理及本地证据问答时 | [👉 详细配置与使用指南](tools/web-retrieval/z-skills/README.md) |

### ✍️ 办公与设计工具 (Office & Creative Tools)

专注于文档自动生成、排版美化、文案深度润色与写作工作流：

| 工具名称 | 核心功能 | 触发场景 | 详细说明 |
| :--- | :--- | :--- | :--- |
| **claude-for-legal-ZH** | 面向中国法律体系的 AI Agent 与技能库，涵盖合同审查、数据合规、诉讼准备、主体信用穿透及元典 MCP 法规检索 | 进行商事合同审查、企业数据合规体检、民商事诉讼准备或法律检索问答时 | [👉 详细配置与使用指南](tools/office-creative/claude-for-legal-ZH/README.md) |
| **ppt-master** | 运行于 AI Agent 中的原生 PowerPoint 演示文稿生成工作流，支持 PDF/DOCX/Markdown/URL 等材料直接生成包含原生母版、动态与声音的 `.pptx` | 需要将文档、课题或网页材料转为真正可编辑的原生 PowerPoint (.pptx) 演示文稿，且包含图表、动画及配音时 | [👉 详细配置与使用指南](tools/office-creative/ppt-master/README.md) |
| **dashi-ppt-skill** | 大师 PPT 生成技能，内置 12 套视觉主题与 1020 个专业版式，生成带在线编辑器的离线 HTML 网页并可一键导出为原生可编辑 `.pptx` 与 PDF | Agent 快速生成结构化演示文稿，在网页控制台就地微调布局、文本与图片，或需要导出为 `.pptx` 交付时 | [👉 详细配置与使用指南](tools/office-creative/dashi-ppt-skill/README.md) |
| **figedit** | AI 图像解构与矢量重建技能，将截图、架构图、海报及 AI 生成图片重构为可编辑的分层 SVG 矢量图与原生 `.pptx` | 需要修改压平图片的文字/形状/公式、快速复刻论文配图或修改 AI 生成图片的布局时 | [👉 详细配置与使用指南](tools/office-creative/figedit/README.md) |
| **vibe-resume-skill** | AI 简历生成与 12 套 A4 模板美化排版 Skill，支持经历事实提取、单页垂直平衡与针对不同 JD 导出版本 | 需要从零构建简历、更新已有简历且不破坏一页排版，或针对特定岗位 (JD) 调整简历侧重点时 | [👉 详细配置与使用指南](tools/office-creative/vibe-resume-skill/README.md) |
| **aham-voice** | 本地优先的离线录音转写与会议纪要工具（macOS），集成 FunASR 离线转写、CAM++ 说话人分离与情绪感知 | 对保密会议录音进行离线音频转写、说话人声纹识别并调用 LLM 生成结构化会议纪要时 | [👉 详细配置与使用指南](tools/office-creative/aham-voice/README.md) |
| **gorden-ppt-skill** | 基于 21 套内置或自定义的高质量中文模板生成与编辑 PPTX 演示文稿，支持自动出框检测与同级标题字号一致校验 | 需要制作年终/季度总结、商务提案、项目汇报、述职竞聘等高质量 PPTX 演示文稿且不破坏排版设计时 | [👉 详细配置与使用指南](tools/office-creative/gorden-ppt-skill/README.md) |
| **ai-write-flow** | 技术博客与多端图卡写作流程控制技能包，支持选题对齐、时效核查、结构硬性门禁以及多轮降 AI 腔调的审查机制 | Agent 需要协助撰写技术博客、公众号长文、图卡内容，或对已有文本进行事实核验和中文化润色（降 AI 腔）时 | [👉 详细配置与使用指南](tools/office-creative/ai-write-flow/README.md) |
| **taste-skill** | 提供反模板化的 AI 前端美学设计规范与 GSAP 交互骨架，支持风格拨盘调节，指导智能体产出高品质的 UI 页面 | 当需要编写、重构或优化网页 UI，且希望纠正 AI 生成的低级、重复及廉价模板风格的前端界面时 | [👉 详细配置与使用指南](tools/office-creative/taste-skill/README.md) |
| **humanizer-zh** | 基于维基百科 24 种 AI 写作特征检测规则，识别并去除中文文本的 AI 生成痕迹，智能润色出自然、鲜活且符合中文习惯的人性化文本 | 当需要改写 AI 腔调的文案、净化 AI 味文本、翻译或审校需要人情味的技术与博客长文时 | [👉 详细配置与使用指南](tools/office-creative/humanizer-zh/README.md) |
| **markitdown** | 微软开源的多格式文档与多媒体转换工具，将 PDF、Office（Word/PPT/Excel）、图片 OCR、音频转写、HTML 等提炼为 LLM 友好的 Markdown | 需要将各类复杂格式文档、扫描件、多媒体转为结构化 Markdown 供 LLM 检索与消费时 | [👉 详细配置与使用指南](tools/office-creative/markitdown/README.md) |
| **cangjie-skill** | 基于 RIA-TV++ 管道的方法论蒸馏工具，支持从书籍、长视频转录、播客等文本中，抽取、验证并构建高执行力的 AI 技能卡（SKILL.md） | 当需要系统性分析一本书或一个知识视频/播客，并将其提炼为可在 Agent 中被场景触发的模块化执行工具时 | [👉 详细配置与使用指南](tools/office-creative/cangjie-skill/README.md) |
| **ten-step-learning** | 基于 STORM 架构的十步自适应学习与知识图谱构建工具，提炼 20% 核心原理并生成一页 HTML 速查卡片 | 快速研究新主题、梳理知识框架、生成单文件网页速查表时 | [👉 详细配置与使用指南](tools/office-creative/ten-step-learning/README.md) |

### 🛠️ 效能与开发工具 (Productivity & Developer Tools)

提供开发辅助、代码生成、Prompt 优化与 Agent 工作流治理：

| 工具名称 | 核心功能 | 触发场景 | 详细说明 |
| :--- | :--- | :--- | :--- |
| **agency-agents** | 全领域 AI 专家 Agent 团队套件（The Agency），包含工程、设计、安全、营销、金融等 20+ 领域专家 Agent 角色及自动化格式转换安装脚本 | 需要组建多角色 AI Agent 专家团队协作、按岗位精准安装 Agent 插件或导出至不同客户端时 | [👉 详细配置与使用指南](tools/productivity-developer/agency-agents/README.md) |
| **awesome-llm-apps** | 收录 100+ 端到端开源 AI Agent、Agent Skills 和 RAG 应用实战例程与案例库 | 需要快速构建、测试或参考各种场景下的生产级 AI Agent 与 RAG 应用时 | [👉 详细配置与使用指南](tools/productivity-developer/awesome-llm-apps/README.md) |
| **agent-skills** | Google 资深架构师 Addy Osmani 出品的生产级 Agent 24 技能套件，涵盖软件全生命周期 8 大指令（/spec 到 /ship）与 TDD、性能审计、代码极简 | 规范 AI Agent 软件开发流程、强制进行 TDD 测试驱动、五轴代码审查或一键构建发布时 | [👉 详细配置与使用指南](tools/productivity-developer/agent-skills/README.md) |
| **ai-website-cloner-template** | 面向 AI Coding Agent 的 Next.js 网页逆向与像素级复刻模板，内置 `/clone-website` 技能，自动提取设计 Token、多组件并行重构 | 当需要通过 AI Agent 对现存网站进行 DOM/样式逆向分析、提取设计系统并快速复刻为现代 Next.js 项目时 | [👉 详细配置与使用指南](tools/productivity-developer/ai-website-cloner-template/README.md) |
| **andrej-karpathy-skills** | 受 Karpathy 启发、面向 AI 智能体的行为控制原则与最佳实践，包含 Claude Code 插件与 Cursor 项目规则，纠正 LLM 开发中的错误假设、过度复杂、无关改动与缺少验证等陷阱 | 当需要限制 AI Agent 的编码边界、在复杂任务执行前对齐假设、让其保持极简编码并使用测试进行循环验证时 | [👉 详细配置与使用指南](tools/productivity-developer/andrej-karpathy-skills/README.md) |
| **codegraph** | 基于 Rust 内核的本地代码语义图谱与 Agent 上下文引擎，提供精准的代码调用链推导、框架路由解析及 MCP 接口服务 | 当需要为 Agent 提供全库代码语义理解、追踪函数调用依赖、进行 PR 影响推导或集成 MCP 接口时 | [👉 详细配置与使用指南](tools/productivity-developer/codegraph/README.md) |
| **easy-vibe** | Datawhale 开源的 AI 驱动编程 (Vibe Coding) 零基础交互教程与 Agent 开发套件，包含 10 种语言文档、IDE 模拟器与 RAG 可视化 | 零基础学习 AI 辅助编程 (Vibe Coding)、理解 Agent 协同工作流、RAG 原理或搭建 OpenClaw 智能体时 | [👉 详细配置与使用指南](tools/productivity-developer/easy-vibe/README.md) |
| **ponytail** | AI Agent 极简编码与行为治理工具，模拟资深开发者思维梯子（YAGNI -> 代码复用 -> 标准库 -> 原生 API），平均减少 54% 冗余代码 | 约束 AI 编码边界、防止大模型过度设计与滥用第三方依赖、追求极简干净代码时 | [👉 详细配置与使用指南](tools/productivity-developer/ponytail/README.md) |
| **superpowers** | Agent 软件开发方法论与技能套件（Superpowers），提供需求 Spec 交互式提炼、TDD 红绿循环驱动与 Subagent 子任务分工协作 | 当需要约束 AI Agent 进行规范化敏捷开发、防止盲目编写代码、执行 TDD 测试驱动与子 Agent 协同研发时 | [👉 详细配置与使用指南](tools/productivity-developer/superpowers/README.md) |
| **godogen** | 基于 Godot、Bevy 与 Babylon.js 的自主游戏开发生成器，通过大模型生成 3D/2D 素材，并基于运行画面的录像回放进行闭环调试 | 当需要使用 AI 智能代理自动从零构建、生成素材并迭代调试 Godot 4、Bevy 或 Babylon.js 游戏项目时 | [👉 详细配置与使用指南](tools/productivity-developer/godogen/README.md) |
| **headroom** | AI Agent 上下文高压缩率与治理层，对 JSON 提供 60–95% 压缩率，代码压缩率达 15–20%，支持 CLI 封装、Proxy 代理与 MCP 接口 | 需要大幅降低 AI Agent 调用 Token 消耗与延迟、裁减大模型冗余输出、或实现跨 Agent 共享记忆时 | [👉 详细配置与使用指南](tools/productivity-developer/headroom/README.md) |
| **prompt-optimizer** | 通过系统/用户提示词的评估、对比和多轮迭代优化，提升 AI 输出质量，支持文生图/图生图等视觉提示词调优，并提供 MCP 协议集成 | 当需要编写、迭代、优化大模型提示词，进行多模型输出效果对比测试，或为 AI 客户端接入提示词优化 MCP 服务时 | [👉 详细配置与使用指南](tools/productivity-developer/prompt-optimizer/README.md) |
| **skills (Matt Pocock's)** | 面向 AI 智能体的工程实践技能集，包含意图对齐拷问（Grill）、测试驱动开发（TDD）以及 Bug 系统化诊断等防盲目编码技能 | 在 Agent 动笔写复杂需求代码前对齐意图、在项目开发中引入红绿 TDD 测试反馈环、或对复杂系统进行 Bug 深度诊断时 | [👉 详细配置与使用指南](tools/productivity-developer/skills/README.md) |
| **qima** | 契约式 Vibe Coding 流程套件，基于 Next.js + CloudBase 提供从 Idea 到 Implement 的 6 阶段契约交付 | 进行现代 Web 应用 Vibe Coding 开发，从需求概念、交互架构到原型全栈交付时 | [👉 详细配置与使用指南](tools/productivity-developer/qima/README.md) |
| **skill-creator-cn** | 针对中文语境优化的 AI Agent Skill 创作、重构、评估与描述调优工具 | 编写新的 Agent Skill、重构已有技能、进行评测调试与触发率优化时 | [👉 详细配置与使用指南](tools/productivity-developer/skill-creator-cn/README.md) |
| **skill-doctor** | 专为 Agent Skills 设计的规范合规性体检与诊断工具（支持 GitHub Action 与本地 Python 运行），提供严格的 SKILL.md Frontmatter 格式校验、名称/长度约束体检、错误自动修复建议与 PR 审查注释 | 为 Skill 仓库配置 CI 自动化门禁、在发布/提交前对本地 Agent 技能包进行合规性诊断与自愈修复时 | [👉 详细配置与使用指南](tools/productivity-developer/skill-doctor/README.md) |
| **marketingskills** | Corey Haines 开发的 40+ AI Agent 营销与增长专属技能套件，覆盖 CRO 转化率优化、文案撰写、AI 搜索优化 (GEO/AEO)、付费投放与留存工程 | 当需要为产品制定营销与增长策略、优化落地页转化率、编写冷邮件与营销文案、搭建 A/B 测试或优化 AI 搜索引擎可见度时 | [👉 详细配置与使用指南](tools/productivity-developer/marketingskills/README.md) |
| **craft-anything** | 纯 Rust 编写的开源净室研究与软件重建引擎，内置 314 个 CLI/MCP 工具，支持检查任意网站/桌面应用/游戏并驱动编码 Agent 进行重建与多轮比对收敛 | 需要对现有网站、桌面程序或游戏进行深度/净室逆向研究，或让编码 Agent 自动复刻重建并校验一致性时 | [👉 详细配置与使用指南](tools/productivity-developer/craft-anything/README.md) |

### 📈 金融理财 (Finance & Investment)

专注于金融市场行情、供应链瓶颈发现、全市场深度基本面与投资分析：

| 工具名称 | 核心功能 | 触发场景 | 详细说明 |
| :--- | :--- | :--- | :--- |
| **cyberagent** | 金融数据查询与分析 MCP 智能体，集成多数据源检索、因子分析与行情洞察 | 需要获取金融市场实时数据、进行股票/基金多维度分析与投资策略回测时 | [👉 详细配置与使用指南](tools/finance-investment/cyberagent/README.md) |
| **uzi-skill** | 游资 UZI 66 评审团多维股票深度分析与量化研报引擎，涵盖 22 维数据、9 大流派评审团、DCF 估值与杀猪盘排查 | 对 A 股/港股/美股个股进行全方位多维度深度诊断、风险排查、DCF 估值及生成离线 HTML 研报时 | [👉 详细配置与使用指南](tools/finance-investment/uzi-skill/README.md) |

### 🔮 趣味生活与个人助理 (Entertainment & Lifestyle)

探索 AI 智能体在个人生活娱乐、文化分析及助理层面的趣味应用：

| 工具名称 | 核心功能 | 触发场景 | 详细说明 |
| :--- | :--- | :--- | :--- |
| **mingli-master** | 结合 Python 的 iztro-py 库进行精准紫微斗数排盘，提供有温度的 LLM 命理及流年解读，并支持手相交叉比对与暗色星空主题的 HTML 可视化报告生成 | 当需要进行紫微斗数排盘、生辰八字性格运势分析、或上传掌纹进行命盘交叉比对时 | [👉 详细配置与使用指南](tools/entertainment-lifestyle/mingli-master/README.md) |
| **cyber-divination** | 赛博算命与易经占卜技能，支持梅花易数、六爻八卦、紫微斗数及塔罗占卜，自动起卦并提供白话与象数交融的解卦分析 | 用户寻求易经占卜、每日运势测算、决策吉凶分析或心理指引时 | [👉 详细配置与使用指南](tools/entertainment-lifestyle/cyber-divination/README.md) |
| **nihaixia** | 倪海厦经方中医 AI Agent 技能（3.5M 字蒸馏心法），集成六经辨证诊断公式、849 例临床医案及经方选药 | 当需要以倪海厦视角进行六经辨证、经方推导、医案检索及健康养生建议时 | [👉 详细配置与使用指南](tools/entertainment-lifestyle/nihaixia/README.md) |
| **ziwei-doushu** | 基于倪海厦《天纪》正统体系的紫微斗数高精度排盘引擎与知识库，支持真太阳时/夏令时/晚子时校正、1100+行格局判定、1848条原话语料及67.5万命盘解读数据集 | 需要进行高精度紫微斗数命盘计算、格局规则判定、检索《天纪》原话与古籍、或使用海量紫微命盘解读语料微调模型时 | [👉 详细配置与使用指南](tools/entertainment-lifestyle/ziwei-doushu/README.md) |

---

## ⚙️ 全局安装与使用说明

1. **技能与工具拷贝**：
   从本仓库的 `tools/` 目录下将您需要的工具文件夹，直接拷贝到您 AI 客户端配置的技能路径下，或者直接按照各工具 `README.md` 的指引在本地执行部署。
2. **首次自检与环境自愈 (Onboarding & Doctor)**：
   本仓库收录的工具及技能均具备良好的自检与环境检测逻辑。AI 代理在首次触发或执行任务前，应主动运行相关的诊断命令（例如 `doctor` 命令），自动检测 Python 依赖、Node.js 运行环境及 MCP 服务注册状态，并在发现缺失时自动引导用户进行配置或自动修复。