# Agy Powertools (v2.16.7) — Antigravity 2.0 原生增强插件

> 🔗 **原项目 GitHub 地址**: [https://github.com/WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)

面向 Google Antigravity 2.0（适配 `2.35.0+`，支持 Windows / macOS / Linux / WSL2）的原生增强插件。通过本机调试接口挂载在客户端内部，只读解析本地 SQLite 和 JSONL 会话记录，不修改客户端安装文件，也不打开外部网页。

> 面向 AI Agent 的标准安装说明见 [`docs/INSTALL_AGENT.md`](docs/INSTALL_AGENT.md)，英文版说明见 [`README_EN.md`](README_EN.md)。

![Agy Powertools 使用界面](docs/images/hero-workspace.png)

---

## ✨ 主要功能一览

- **九种界面语言**：内置简体中文、繁體中文、English、法语、日语、韩语、德语、西班牙语与俄语模块化语言包，翻译侧栏、菜单、权限弹窗、模型说明、设置页和 Swarm 面板，不改动聊天正文与代码块；支持 `custom-i18n.json` 自定义词条覆盖。
- **上下文与速度统计**：在输入框旁查看上下文窗口占用（含缓存复用、`/compact` 压缩次数与 Orchestrator 分模型进度）及生成速度（`tok/s`、首字延迟、模型/工具耗时和本会话参考费用），支持子智能体统计。
- **本地用量与请求看板**：左侧栏新增 `Powertools` 页面，合并统计桌面端与 `agy` CLI 用量，包含用量概览（53 周热力图、模型分布、参考费用）、请求记录、短间隔掉缓存标红、报错一键复制与配额估算。
- **紧凑排版与阶段汇报**：保留客户端字号，收紧行高与段落间距；Agent 连续调用工具时先简要汇报进度，整轮完成后自动折进顶部用时栏；可选工作时输入框流光（WebGL 着色器）与侧栏进行中会话监控分组。
- **会话分支与原位消息编辑**：可从任意历史回答或会话菜单分支出新会话（完整保留历史及子智能体上下文）；支持在原位置修改已发消息并重发。
- **全文检索与文件右键增强**：增强顶部原生放大镜搜索，同步检索历史对话正文、代码块与终端命令；文件链接与文件树右键支持引用到输入框、「打开方式 >」本机编辑器（含 `#L:C` 定位）、定位文件夹与局域网 NAS / SMB 路径。
- **多账号切换（默认关闭）**：基于 Windows 凭据管理器、macOS 钥匙串或 Linux Secret Service 本地隔离多个 Google 账号（不落明文令牌），支持侧栏看额度、切号与耗尽自动切号。
- **免 TUN 独立代理（默认关闭）**：单独为 Antigravity 注入 HTTP / SOCKS5 代理参数和环境变量，内置连通性测试与可选 `GODEBUG=http2client=0` 缓解 `EOF` 断连。
- **SSH 远程与 WSL2 支持**：连接 SSH 远端窗口时直接读取远端会话与用量统计（无需在服务器装插件）；Windows + WSL2 模式下自动处理跨系统 CDP 桥接、多账号凭据与快捷方式重启。

---

## 🛠️ 第一阶段：环境自检与首次初始化引导

### 1. 前置环境检查

- **客户端要求**：本机已安装并至少启动过一次 Antigravity 2.0。
- **Node.js 运行时**：安装器会**优先检测本机 `Node.js >= 22.13`**；若本机未安装或版本过低，会自动回退使用 Antigravity 客户端自带的 `agy-node`，**无需执行 `npm install`，也无需管理员权限**。
- **项目完整性自检**（AI Agent 执行前）：确认当前目录包含 `plugin.json`（`"name": "agy-powertools"`）与 `package.json`。

### 2. 首次一键安装

在当前工具目录下执行对应平台的统一安装器（覆盖安装会自动保留已有设置，不会强制关闭正在运行的客户端）：

```powershell
# Windows (PowerShell)
powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1
```

```sh
# macOS / Linux / WSL2
sh ./install.sh
```

### 3. 安装验收与冷启动接力

1. **核对安装版本**：确认安装命令退出码为 `0`，并检查 `~/.gemini/config/plugins/agy-powertools/.agy-install.json` 中的版本号是否与 `package.json`（`2.16.7`）一致。
2. **重启生效原则**：
   - 若 AI Agent 正运行在 Antigravity 内部会话中，**严禁强制退出当前客户端**；请提醒用户在完成当前任务后重新打开 Antigravity。
   - **macOS 免双图标机制**：无需创建第二个 `.app` 图标。正常打开原版 `/Applications/Antigravity.app` 时若未检测到调试端口，插件会自动带 `--remote-debugging-port=0` 优雅重启一次生效（内置防循环保护，亦可在设置页切回手动重启）。
   - 重启后左侧栏出现 **Powertools** 入口即代表部署完成。

---

## 🚀 第二阶段：核心执行工作流

### 1. 日常配置与热生效路由

所有功能均在客户端左侧栏 **Powertools → 设置**（或开启「标题栏快捷概览」后点击右上角浮窗入口）中实时生效并自动保存，支持一键恢复默认设置：

- **界面与显示**：总开关、九种界面语言、本地字体与字重选择、紧凑排版、用户消息气泡着色、始终显示会话目录、项目默认显示会话数、拖入文件夹创建项目、侧栏运行中会话流光与「进行中」置顶监控分组、任务栏未读提醒。
- **统计与进度**：概览默认时间范围（本轮周限额 / 今天 / 24 小时 / 本周 / 本月 / 30 天 / 全部）、输入框上下文圆环与速度码表、右侧任务进度与账号额度折叠卡、输入框额度光环与工作时流光、子智能体统计、每轮用时与底栏统计。
- **会话增强、账号与代理**：阶段汇报、并行检索与读取、原生搜索全文检索、分支会话 / 原位编辑 / 文件右键、粘贴 SSH 命令自动解析、多账号切换（需确认风险提示）、免 TUN 独立代理（HTTP / SOCKS5）、实验性上下文目标（`默认` / `256K` / `500K` / `1M`）。

### 2. 核心目录与环境变量

| 名称 / 路径 | 说明 |
| :--- | :--- |
| `~/.gemini/config/plugins/agy-powertools/` | 插件程序与运行脚本安装目录 |
| `~/.gemini/antigravity/plugin_data/agy-powertools/` | 个人设置、账号记录、配额采样、`custom-i18n.json` 与参考单价缓存目录 |
| `ANTIGRAVITY_USER_DATA_DIR` | 使用独立客户端配置目录时指定自定义用户数据目录 |
| `ANTIGRAVITY_CLI_DATA_DIR` | 自定义 `agy` CLI 数据目录路径（默认自动合并 `~/.gemini/antigravity-cli`） |
| `ANTIGRAVITY_CDP_PORT_FILE` | 显式指定 `DevToolsActivePort` 绝对路径（兼容 `AGY_BROWSER_ACTIVE_PORT_FILE`） |

### 3. 更新与卸载命令手册

- **应用内热更新**：打开 **Powertools → 设置 → 关于 → 检查更新**，点击 **立即更新** 自动完成 SHA-256 校验与替换（启动失败会自动回滚旧版）；支持开启「启动时自动检查更新」与「空闲时自动热更新」。
- **彻底卸载**：
  ```powershell
  # Windows（默认清理插件数据；末尾加 --keep-settings 可保留个人配置）
  powershell -NoProfile -ExecutionPolicy Bypass -File .\uninstall.ps1
  powershell -NoProfile -ExecutionPolicy Bypass -File .\uninstall.ps1 --keep-settings
  ```
  ```sh
  # macOS / Linux / WSL2（或直接运行 node scripts/uninstall.mjs）
  sh ./uninstall.sh
  sh ./uninstall.sh --keep-settings
  ```
  卸载不会影响原有聊天记录、工作区、账号和其他插件。

---

## 📄 开源协议

- **MIT License**：详见 [`LICENSE`](LICENSE)（日期范围日历交互改编自 HextaUI，基于 `react-day-picker` 与 `date-fns`，许可见 [`lib/vendor/NOTICE.txt`](lib/vendor/NOTICE.txt)）。
