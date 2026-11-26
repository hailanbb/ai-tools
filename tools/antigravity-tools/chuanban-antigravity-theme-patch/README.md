# 船板的 Antigravity 主题、字体与汉化补丁 (v6.0.5)

> 🔗 **原项目 GitHub 地址**: [https://github.com/Anarcadia/chuanban-antigravity-theme-patch](https://github.com/Anarcadia/chuanban-antigravity-theme-patch)

面向 Google Antigravity（支持 `2.35.2+` / `2.35.1` / `2.35.0` / `2.34.0+`）的轻量级外观、排版、汉化与本地只读统计增强补丁。采用纯运行时本地回环 CDP 注入（不改 `.asar`、不破系统签名、零第三方 npm 依赖），专注于界面审美与信息可读性优化，由 AI Agent 一键部署，支持 `2.5s` 热重载个性化定制与随时无损还原。

> **语言平行版**：简体中文完整汉化版（当前目录） · [Global English Lightweight Edition (`chuanban-antigravity-theme`)](https://github.com/Anarcadia/chuanban-antigravity-theme)
>
> **中国大陆免代理直连镜像（飞书公开知识库 · 免登录）**：[主题图文整体落地页](https://www.feishu.cn/wiki/EQyqwJEqmi1LH3k11tzcmkMHnYd) · [配套字体国内高速下载页](https://www.feishu.cn/wiki/V2lbwB8ykiLLXrkzY41cXjQ1nXc)
>
> 供 AI Agent 读取的完整部署与改装契约见同目录 [`SKILL.md`](SKILL.md)，历史版本记录见 [`CHANGELOG.md`](CHANGELOG.md)。

---

## ✨ 核心特性与配色体系

- **多套打磨风格与系统日夜自动跟随**：内置**莫兰迪古典矿物风格（`morandi`，默认）**、仿 Claude 书卷暖白风格（`absolutely`）、**暖纸深色（`claude-warm`）**与深海冷碳深色（`onyx`），支持独立**「跟随系统」**日夜配对开关及一键切回**官方原版风格（`native`）**。
- **母语级汉化与中英一键双切**：内置 `2,228` 条覆盖主界面、设置项、编排器、Swarm 蜂群工作台与子 Agent 面板的自然中文汉化，严格隔离代码块、终端与文件名避免误翻；外观面板提供 `[ EN | 中文 ]` 独立按钮，切英文态自动休眠文本观察器。
- **四层字体美化与中西文混排调校**：UI 西文直连官方 `Google Sans Flex` 可变字体 × 中文更纱黑体映射，对话正文采用 `Anthropic Serif` + `Sarasa Mono Slab SC` 衬线，代码与文件胶囊采用 `Anthropic Mono` 等宽，浅色纸面融入活字微润墨效果。
- **实时上下文信息胶囊与 Token 统计面板**：在输入框底栏内嵌低干扰状态胶囊（支持主窗口、分屏、`/btw` 支线提问与子 Agent 侧栏独立显示生成速率、首字延迟与上下文占用圆环）；在「系统设置 → 本地扩展 → Token 统计」基于 Node.js 原生 SQLite 接口对本地（及 WSL2）会话库做只读增量解析与多维归因统计。
- **内核与配置分离的热重载架构**：只读内核 `core/` 与用户配置 `user/` 物理分离，日常调整配色或词条保存后 `2.5s` 自动热生效，版本升级永不覆盖个人设置。

### 五段式配色预设

在「系统设置 → 外观界面」可通过五段式胶囊 **`[ A | ✳️ | MO | 📖 | 🌙 ]`** 切换全局风格：

| 按钮 | 预设名称 | 风格定位 |
| :---: | :--- | :--- |
| **`MO`** *(默认)* | **莫兰迪色** (`morandi`) | 暖底冷器 · 耐看静物感：暖宣纸浅灰画布搭配亚麻侧栏，烟岚石青单线收口。 |
| **`✳️`** | **Absolutely！** (`absolutely`) | 仿 Claude 经典暖白：微暖亮白纸面配暖燕麦侧栏，信封火漆暖橙输入框与陶土橙按钮。 |
| **`📖`** | **暖纸深色** (`claude-warm`) | 温润书卷夜间：仿 Claude 暖炭纸底配象牙白字色与陶土暖橙点缀。 |
| **`🌙`** | **深色** (`onyx`) | 深海冷碳夜间：深海青黛暗底配石青点缀，适合代码审阅与暗光环境。 |
| **`A`** | **原版配色** (`native`) | 官方原貌直通：一键旁路补丁配色与自定义字体，保留汉化与统计组件可用。 |

### 实机效果预览

![默认莫兰迪古典矿物主界面与遥测详情卡演示](assets/preview-morandi-workbench.png)
![外观五段式皮肤预设与中英语言切换面板](assets/preview-theme-lang-switcher.png)
![Absolutely！主题主界面与子 Agent 汉化演示](assets/preview-absolutely-workbench.png)
![黑夜模式与代码审阅视图](assets/preview-dark-workbench.png)

---

## 🛠️ 第一阶段：环境自检与首次初始化引导

### 1. 运行时环境要求

| Node.js 版本 | 主题 / 字体 / 汉化 / 端口接力 | SQLite 实时指标胶囊 + Token 统计 (`node:sqlite`) |
| :--- | :---: | :---: |
| **`>= 22.13.0`**（推荐） | ✅ 全量启用 | ✅ 自动启用 |
| **`22.0.0 ~ 22.12.x`** | ✅ 全量启用 | ⚠️ 自动优雅关闭（后台零报错） |
| **`< 22.0.0`** | ❌ `install.mjs` 拦截提示，需升级 | — |

> 若本机安装了 `nvm` / `fnm` / `volta` / Homebrew Node，请先切换至 `Node >= 22.13.0` 再执行安装命令（安装器会固化当前 `process.execPath` 写入系统自启服务）。

### 2. 运行环境与字体诊断体检 (`doctor`)

在当前工具目录下执行诊断命令：

```bash
node install.mjs doctor
```

重点检查输出中的以下状态字段：
- `fonts.allRequiredInstalled`：必备字体（`AnthropicSerif-Regular/Bold.ttf`、`AnthropicMono-Regular.ttf`、更纱黑体中文包）是否齐全；
- `fonts.unregisteredWarning`：Windows 下若仅手动复制字体而漏写 `HKCU\...\Fonts` 注册表，Chromium `local()` 将无法识别；
- `fonts.superTtcWarning`：Windows 下是否安装了 791 MB 的旧版 `SuperTTC`（建议替换为精简拆分版以降低 DirectWrite 内存占用）。

### 3. 缺失字体自动修复与安装

- **全自动多源下载并注册（首选）**：
  ```bash
  # 默认按 Cloudflare R2 → GitHub Release (fonts-sarasa-v1.0.43) → Google Drive 自动回退并做 SHA-256 校验
  node install.mjs install-fonts --auto-download

  # 若 Windows 此前装过旧版 SuperTTC，追加退订参数
  node install.mjs install-fonts --auto-download --retire-super-ttc
  ```
- **中国大陆境内网络遇阻 / 过慢兜底方案**：
  切勿在终端反复卡死重试。直接用浏览器（免代理、免登录）打开 **[飞书配套字体国内高速下载页](https://www.feishu.cn/wiki/V2lbwB8ykiLLXrkzY41cXjQ1nXc)**，将页面内 5 个文件下载到同一文件夹（**无需手动解压 `.zip`**），然后执行：
  ```bash
  node install.mjs install-fonts --from "<下载目录或.zip路径>"
  ```
  *(Windows 下会通过 `.NET Microsoft.Win32.Registry` UTF-16 写入注册表并广播 `WM_FONTCHANGE`；macOS 更纱黑体亦可用 `brew install --cask font-sarasa-gothic`。)*

### 4. 首次部署、端口接力与实机验收

```bash
# 1. 安装只读内核 core/、初始化 user/ 层并注册系统常驻守护进程
node install.mjs install

# （可选）安装时指定白天/黑夜默认预设
node install.mjs install --preset morandi --dark-preset claude-warm
```

**关键边缘判读与防自断会话原则**：
- **单图标纯净模式**：Windows 原地为桌面/开始菜单/任务栏 `.lnk` 幂等追加 `--remote-debugging-port=0`；macOS 默认不创建第二个 `.app` 图标（`launcherMode: "single-icon-m2-relay"`、`launcherInstalled: false` 属正常设计）。
- **CDP 端口就绪处理**：若输出中 `cdpStatus` 为 `"missing_opt_in_flag"` 或 Windows 新装字体返回 `restartAntigravityRequired: true`：
  - 若 AI Agent 正运行在 **Antigravity 内部对话中**，**严禁加 `--force` 强行重启自断会话**，请等本轮对话结束后手动重开客户端，或在外部独立终端运行：
    - macOS / Linux：`node ~/.gemini/antigravity/theme-patch/install.mjs relaunch`
    - Windows PowerShell：`node "$HOME\.gemini\antigravity\theme-patch\install.mjs" relaunch`
  - 若运行在外部独立终端且客户端空闲，可直接执行 `node install.mjs relaunch`。
- **实机注入验收**：
  ```bash
  node install.mjs verify
  ```
  输出 `"ok": true`、`"bodyReady": true`、`"hasStyle": true`、`"dictCount": 2228` 且 `fonts.allRequiredInstalled: true` 即验收通过。

---

## 🚀 第二阶段：核心执行工作流

### 1. 架构分层与热重载路由

运行态默认安装路径为 `~/.gemini/antigravity/theme-patch/`（Windows 为 `%USERPROFILE%\.gemini\antigravity\theme-patch\`），严格遵循两条红线：
1. **`core/` 只读内核**：包含 `manifest.json`（SHA-256 校验清单）、`daemon.mjs`（CDP 守护进程与 M2 冷启动接力）、`runtime.js`（浏览器端注入引擎）、`theme.css`、`i18n.json`（2,228 条基准词典）。**严禁直接修改 `core/`**，升级时自动原子替换。
2. **`user/` 无损改装层**：升级时 100% 保留，后台守护进程每 `2.5s` 检测 `mtimeMs` 自动热重载，无需重启客户端：
   - `user/config.json`：控制 `enabled`、`channel`、`preset`（`morandi` / `absolutely` / `native` / `claude-desktop-purewhite` / `vintage-deep`）、`darkPreset`（`onyx` / `claude-warm`）、`contextLimit` / `contextLimitOverride`、各功能模块开关 `modules`（如 `i18n`、`metrics`、`tokenAnalytics`、`contextMenu`、`cdpAutoRelaunch`）以及 `themeVars` / `darkThemeVars` 样式变量。
   - `user/custom.css`：自定义追加 CSS（挂载于最高优先级 `#antigravity-user-custom-style`）。
   - `user/i18n.override.json`：自定义汉化词条覆盖或新增（扁平键值对 `"英文原词": "自定义中文"`，优先级高于 `core/i18n.json`）。
   - `user/custom.js`：前端自定义 JS 扩展沙箱钩子（支持 `ctx.onCleanup(fn)` 热重载自动清理）。

### 2. 核心命令手册（升级 / 排障 / 回滚 / 卸载）

```bash
# 老用户无缝升级（自动备份旧 core/，完整保留 user/ 配置）
node install.mjs install

# 仅在需要重置 user/ 模板时使用（会先备份旧 user/ 至 backups/）
node install.mjs install --sync-user

# 环境与完整性全面体检
node install.mjs doctor

# 安全模式验收：绕过 user/ 层仅注入纯净 core/ 内核，快速定界配置冲突
node install.mjs verify --safe-mode

# 事后补装或修复字体
node ~/.gemini/antigravity/theme-patch/install.mjs install-fonts --from "<下载目录路径>"

# 一键回滚至上一次自动备份的快照版本并立即重注
node install.mjs rollback

# 彻底卸载：停止自启服务与后台守护进程，并将当前窗口即时还原为官方原貌（保留 user/ 配置）
node install.mjs uninstall
```

### 3. 平台专项排障要点

- **Windows 安全软件拦截 `wscript.exe`**：若第三方杀软拦截默认静默 `.vbs` 自启任务，可改用非提权 PowerShell 计划任务（`/RL LIMITED` 防 `.pid` 权限锁冲突）：
  ```powershell
  schtasks /create /tn "AntigravityThemeDaemon" /sc onlogon /rl LIMITED /tr "powershell.exe -NoProfile -NonInteractive -WindowStyle Hidden -Command \"& '$env:ProgramFiles\nodejs\node.exe' --disable-warning=ExperimentalWarning '$HOME\.gemini\antigravity\scripts\antigravity-font-daemon.mjs' --keep-alive\"" /f
  ```
- **Windows WSL2 远程工作区**：守护进程自动从注册表 `Lxss` 识别默认 WSL2 发行版，对历史库采用只读 URI、对活跃 `-wal` 会话库采用临时快照双轨读取，UNC 不可达时自动 `45s` 熔断防唤醒休眠虚拟机。

### 4. 社区衍生扩展（可选插件）

- **常驻模型配额进度条与独立池胶囊**：[`ghang/ghang-antigravity-local-ui`](https://github.com/ghang/ghang-antigravity-local-ui)（挂载于 `user/custom.{js,css}` 标记块，支持幂等安装/卸载）。
- **右侧栏双栏文献阅读、编辑与划词引用工作台**：[`guiyulou/guiyulou-antigravity-sidebar`](https://github.com/guiyulou/guiyulou-antigravity-sidebar)（Antigravity 原生插件，当前 `v1.0` 原生适配 macOS / Linux）。

---

## 🛡️ 合规边界与免责声明

本项目为独立的非官方社区视觉、汉化与本地只读统计辅助补丁，严格不加入自动操控对话流、绕过配额、拦截网络请求、读取凭据或修改客户端 `.asar`/二进制签名等功能。鉴于运行时渲染层注入仍属客户端服务条款（ToS）灰区，请使用者自行评估风险，并可随时通过 `node install.mjs uninstall` 彻底还原为官方原版状态。
