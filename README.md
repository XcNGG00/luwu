<p align="center">
  <picture>
    <img src="img/logo/png/light/luwu-lockup-light-512.png" alt="陆吾 · 镇岳" width="420" />
  </picture>
</p>


<h1 align="center">陆吾 · 镇岳</h1>

<p align="center">
  <b>AI 应急响应与入侵排查平台</b><br />
  主机接入 · 实时终端 · AI 编排 · 证据链 · 审计与报告
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-Edition_v0.4-4D6BFE?style=flat-square" alt="version" />
  <img src="https://img.shields.io/badge/Go-1.26-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/Vue-3-42B883?style=flat-square&logo=vue.js&logoColor=white" alt="Vue" />
  <img src="https://img.shields.io/badge/SQLite-embedded-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/platform-Linux%20%7C%20macOS%20%7C%20Windows-6B7280?style=flat-square" alt="platform" />
  <img src="https://img.shields.io/badge/status-active-22C55E?style=flat-square" alt="status" />
</p>

<p align="center">
  <a href="#快速开始">快速开始</a> ·
  <a href="#功能与使用">功能与使用</a> ·
  <a href="#系统架构">系统架构</a> ·
  <a href="#部署与配置">部署与配置</a> ·
  <a href="#常见问题">常见问题</a>
</p>

陆吾 · 镇岳把「主机接入、远程终端、信息采集、AI 排查、命令审计、报告输出」收敛到一个 Web 控制台：AI 负责拆解目标、调用只读工具、关联证据并给出结论，高危处置动作必须人工审批。支持 Linux / macOS / Windows 目标，提供 TLS Agent 主动出站与 SSH 直连两种接入方式。

> 当前版本 **Edition v0.4** · By xcngg · 以下截图来自本地演示实例，使用演示数据，不含真实主机与凭据。

---

## 目录

- [设计原则](#设计原则)
- [核心能力](#核心能力)
- [快速开始](#快速开始)
- [功能与使用](#功能与使用)
  - [仪表盘](#仪表盘)
  - [登录与安全授权](#登录与安全授权)
  - [主机与凭据](#主机与凭据)
  - [接入配置](#接入配置)
  - [终端与文件管理](#终端与文件管理)
  - [应急任务](#应急任务)
  - [安全态势监控](#安全态势监控)
  - [排查报告](#排查报告)
  - [平台助手](#平台助手)
  - [Agent 配置](#agent-配置)
  - [工具与 MCP](#工具与-mcp)
  - [安全与审计](#安全与审计)
  - [账号、角色与权限](#账号角色与权限)
  - [系统设置](#系统设置)
  - [备份与迁移](#备份与迁移)
- [系统架构](#系统架构)
- [部署与配置](#部署与配置)
- [构建](#构建)
- [初始化、升级与日志](#初始化升级与日志)
- [安全建议](#安全建议)
- [常见问题](#常见问题)
- [路线图](#路线图)
- [版本说明](#版本说明)
- [贡献与安全披露](#贡献与安全披露)
- [许可与使用授权](#许可与使用授权)

---

## 设计原则

- **只读优先**：AI 默认只使用只读采集与取证工具；终止进程、删除文件、修改服务等动作不提供给模型自动执行。
- **证据先行**：每次工具调用都写入审计与工具日志；发现、漏洞与线索必须绑定证据节点，报告结论可回溯到原始输出。
- **人在回路**：高危命令进入审批中心，带倒计时、批量审批与外部通知；超时自动拒绝。
- **单二进制 / 本地优先**：服务端内嵌前端与 SQLite，无需额外数据库、缓存或静态资源服务。
- **可迁移**：配置与整库数据均支持加密 ZIP 导出 / 导入，跨机器迁移时凭据用目标主密钥重新加密。

## 核心能力

| 能力 | 说明 |
|---|---|
| AI 多 Agent 编排 | Planner 拆解目标，按工具集把意图派给进程 / 网络 / 日志 / 持久化 / 文件 / 逆向等专项 Agent 并行排查 |
| 证据链闭环 | 发现绑定进程、文件、网络连接、账号与命令输出，沉淀为知识图谱、时间线与可引用报告 |
| 人工审批闸门 | 高危命令暂停执行，审批通过后继续；支持批量批准 / 拒绝、全部忽略与超时拒绝 |
| 细粒度权限 | 30+ 权限键 + 任务归属 / 主机分组范围；JWT 会话、在线用户管理与全量 API 访问审计 |
| 跨平台接入 | TLS Agent 主动出站（Linux / macOS / Windows / Win7 兼容版）与 SSH 直连两种方式 |
| 备份迁移 | 配置 / 全部数据 / 整库快照统一为加密 ZIP，随机密码只显示一次，导入前检查版本 |
| 可扩展 | MCP 服务、自定义 Python 工具、技能包、提示词与多通知通道 |
| 可复核 | 操作日志、AI 执行日志、工具调用日志、访问审计四套记录可交叉检索 |

## 快速开始

### 环境要求

- 服务端：Linux / macOS / Windows，amd64 或 arm64；无需外部数据库。
- Agent：Linux（amd64 / arm64 / 386）、macOS（amd64 / arm64）、Windows（amd64 / arm64，另有 Win7 / Server 2008 R2 兼容版）。
- 浏览器：Chrome / Edge / Firefox / Safari 的近期版本。

### 1. 启动并登录

```bash
# 发布包：解压后进入 server 目录
./luwu-server-linux-amd64        # 或 darwin / windows 对应文件

# 源码仓库（已构建）：
./start.sh                       # ./restart.sh 重启  ./shutdown.sh 停止
```

打开 `http://127.0.0.1:18843`，默认账号 `luwuadmin` / `Luwu@123`，**首次登录需立即修改密码**。

### 2. 添加模型

进入「Agent 配置 → 模型池 → 添加模型」，从可搜索的厂商下拉中选择内置厂商（DeepSeek、智谱 GLM、通义千问、Kimi、MiniMax、腾讯云、字节豆包、硅基流动、OpenRouter、OpenAI、Anthropic、Gemini、Groq、Ollama 等），或选择「自定义厂商」并填写网关名称与图标。选择厂商只会带入默认协议与 API 地址，**模型标识默认留空**：填写 API Key 后点「获取模型」现场拉取该厂商的模型列表，再手动选择（也支持手动输入）。调用池按列表顺序故障转移，可随时切换默认模型。

### 3. 接入主机

- **Agent 模式（推荐）**：「接入配置」选择接入网卡与目标平台，复制生成的一键部署命令到目标机执行；适合内网、NAT、未开放入站端口的主机。
- **SSH 直连**：「凭据管理 → 添加凭据」填写地址、端口、账号与密码/私钥，服务端主动连接，无需部署 Agent。

### 4. 发起应急任务

「应急任务 → 新建」：

1. 填写任务名称与排查目标（例如：*全面排查这台机器是否有入侵痕迹，重点关注后门、挖矿与 webshell*）；
2. 选择模式：**多 Agent 编排**（覆盖更全，按工具集并行派发）或 **单 Agent**（单主机、目标明确，消耗更低）；
3. 勾选目标主机与可参与编排的 Agent；
4. 开始排查。任务列表与详情会实时刷新，侧栏显示运行中任务数。

### 5. 研判与审批

任务详情按页签组织：会话、执行、图谱、推演、日志、发现、待办、报告、详情。高危命令会暂停 Worker 并进入「审批中心」，确认后继续执行；默认 5 分钟超时自动拒绝。

### 6. 交付与复核

- 「排查报告」按主机、时间或自定义标签浏览报告，支持 Markdown 下载、HTML 导出、全文复制与深链分享；
- 「访问审计」复核登录失败、越权拒绝与可疑来源 IP；
- 「消息通知」把任务发现、命令审批、任务完成推送到企业微信 / 钉钉 / 邮件。

---

## 功能与使用

> 以下截图均来自演示实例，使用合成主机、任务与日志数据。

### 仪表盘

- 主机在线 / 离线与系统分布、任务状态分布、待审批与高危命令概览。
- Token 用量按模型、来源（平台助手 / 规划 / Worker / 报告 / 委派 / 逆向 / 任务对话）、角色与任务筛选，支持今日 / 7 天 / 30 天 / 全部。
- 顶栏消息铃铛汇总待审批与任务动态，支持清空消息并跳转审批中心 / 任务列表。

<p align="center"><img src="img//images/dashboard.jpg" alt="仪表盘" width="100%" /></p>
<p align="center"><sub>仪表盘 · 在线主机、任务状态、待审批、安全处置态势与 Token 消耗</sub></p>

### 登录与安全授权

- 登录页强制阅读并勾选《安全授权使用协议》，未勾选时「进入控制台」按钮保持禁用。
- 协议明确：仅允许在合法授权范围内使用；违规使用产生的一切后果由使用者承担，与开发者无关。
- 支持深色 / 浅色主题；JWT 登录态、登录失败锁定与在线会话管理。

<p align="center"><img src="img//images/login.jpg" alt="登录页" width="100%" /></p>
<p align="center"><sub>登录页 · 产品标识、深色主题与安全授权勾选</sub></p>

<p align="center"><img src="img//images/agreement.jpg" alt="安全授权使用协议" width="100%" /></p>
<p align="center"><sub>安全授权使用协议 · 授权范围、禁止行为、合规要求与责任边界</sub></p>

### 主机与凭据

| 协议 | 默认端口 | 使用方式 |
|------|----------|----------|
| SSH | 22 | 服务端主动连接，支持密码或私钥，可直接打开终端与文件管理 |
| RDP / VNC | 3389 / 5900 | 生成连接配置并下载，密码可在「更多 → 查看密码」获取 |

- 凭据以 `master_key` 加密入库（AES-256-GCM），接口不回传明文；支持分组、搜索与批量操作。
- 在「凭据管理 → 接入 Agent」删除主机只移出接入列表并断开连接，不会删除对应 SSH 凭据、名称与分组。

<p align="center"><img src="img//images/credentials.jpg" alt="凭据管理" width="100%" /></p>
<p align="center"><sub>凭据管理 · SSH / RDP / VNC 统一列表、分组、最近连接与连接操作</sub></p>

### 接入配置

- 以「接入网卡」「目标平台」为主切换，自动生成部署命令与下载链接，支持 Linux / macOS / Windows / Windows 7 / Server 2008 R2 兼容版。
- Agent 入口默认 `18844/TLS`，可配置多端口；每台 Agent 在本机生成独立的 Ed25519 身份密钥，首次接入进入「接入授权」，管理员核对批准码后批准，后续连接通过挑战-应答认证，不再使用共享密钥。
- Web 仅监听 `127.0.0.1` 时自动开放下载分发端口（默认 Web 端口 +2），目标机仍可一键部署。
- 「接入 Agent」列表支持内网 / 公网 IP、复制、分组与备注；断线自动重连并复用机器 ID。
- 「接入 Agent」显示 Agent 版本；低于平台当前版本时标记「可升级」，可单台或批量在线升级（服务端下发新安装包，目标机自替换并重启后自动重新上线），兼容旧版 Agent。

<p align="center"><img src="img//images/listen.jpg" alt="接入配置" width="100%" /></p>
<p align="center"><sub>接入配置 · 网卡与平台选择、一键部署命令、Agent 安装包</sub></p>

Agent 启动示例：

```bash
# Linux / macOS（首次运行，之后直接执行 ./Luwu-Agent-linux-amd64）
sudo ./Luwu-Agent-linux-amd64 --server <服务端IP>:18844

# Windows（管理员 PowerShell）
.\Luwu-Agent-windows-amd64.exe --server <服务端IP>:18844
```

首次启动会自动生成身份密钥并进入待授权列表，同时在 `--status` 与日志中输出机器 ID 和批准码。管理员在「接入授权」页面核对批准码后批准，Agent 自动上线。

| 参数 | 说明 |
|------|------|
| `--server, -s` | 服务端地址 `host:port`；首次运行后写入本地配置，之后可省略 |
| `--reset-identity` | 清除本机身份密钥后退出；重新运行 Agent 申请授权（机器 ID 保留） |
| `--daemon` / `--foreground` / `--verbose` | 后台常驻 / 前台运行 / 详细日志 |
| `--stop` / `--status` | 停止 / 查看运行状态、机器 ID 与批准码 |

### 终端与文件管理

- **远程终端**：在主机列表中直接打开 SSH / Agent 终端；支持多标签、全屏、复制粘贴与命令高亮。
- **Windows 兼容模式**：Windows 7 / Server 2008 R2 使用本地回显与按行提交，自动处理 GBK / UTF-8 编码；Windows 10+ 使用标准模式。
- **文件面板**：路径输入直接跳转、Windows 盘符切换（正向 SSH 连接自动枚举 C:\ / D:\ / E:\ 等逻辑盘）、目录浏览、上传 / 下载；点击文件在独立标签页打开查看器。查看器支持大文件窗口化滚动（不整份载入内存）、按偏移 / 百分比定位、十六进制视图、文本 / 表格 / 图片 / PDF / 音视频预览、UTF-8 / GBK / GB18030 / Big5 / Shift-JIS / UTF-16 等编码切换与语法高亮；2MB 以内的文本可在线编辑并保存（自动保留编码、BOM 与换行风格，保存前校验文件是否变化）。大文件预览需要新版 Agent（`file_range` 能力），旧版 Agent 会提示升级。
- **主机监控**：CPU / 内存 / 负载 / 磁盘 / 网络趋势，进程、连接、服务、账号、登录、计划任务与高危目录变更。
- **本机终端**：服务端本机 Shell 默认关闭，只能在 `config.yaml` 开启；开启后支持多标签与全屏，所有输入记入审计。

### 应急任务

- **多 Agent 编排**：Planner 读取目标、主机范围与所选 Agent 能力，拆解意图后只在勾选的 Agent 池中派发 Worker，主 Agent 汇总发现与证据，报告 Agent 输出 Markdown；Planner 可按需查看当前任务的报告、步骤、图谱、发现、待办、治理统计与审计日志。
- **单 Agent**：只选一个执行 Agent，独立顺序完成全部意图；适合单主机、目标明确、希望降低 Token 与链路复杂度的场景。
- **任务页签**：会话、执行、图谱、推演、日志、发现、待办、报告、详情；执行总览可折叠，运行中任务在侧栏显示徽标。
- **任务对话**：实时问询 / 回写（内置「实时问询 Agent」，可在「Agent 角色」中单独配置提示词 / 模型 / 只读工具 / 轮次）、意图下发（立即以高优先级执行）、增量续查（继承历史继续排查）；三种模式用彩色分段按钮、输入框与消息气泡明确区分。实时问询 / 回写可直接执行单条只读命令、查看 CPU / 内存 / 进程 / 端口 / 网络、读取或下载文件，也能翻阅任务报告、步骤、图谱、发现、待办与每个 Worker 的观察；回答带可点击的依据来源（命令日志 / 工具日志 / 图谱节点 / 任务页签），查到的结果自动回填任务证据池并标注来源。分析回写模式下，可把本轮已证实的发现通过 add_finding / add_relation 写入或更新任务图谱、自动生成/更新待办，并在用户要求时调用 revise_report 让报告 Agent 基于上一版报告修订；主机侧仍然只读，不创建 Worker、不修改规划、不执行主机写操作。意图下发回复会列出新增意图编号 / 目标 / 优先级 / 状态，并支持直接撤回意图。失败 / 已取消任务可一键「重试任务」，最多等待 5 分钟目标主机上线。
- **意图队列**：查看最新计划，按 `#ID` 取消或调整 pending 意图优先级（20 = 最高，10 = 普通）；已在执行的意图不会被中断。
- **任务分组、并发与预算**：创建时可归入分组并在列表按分组筛选；分组支持拖拽排序并持久化保存，鼠标悬停显示拖拽手柄；多 Agent 模式可设置并发 Worker 上限（1~20，默认 5）。「任务配置与推演预算」副菜单会显示当前规模的默认预算，可按任务调整规划轮次、单轮意图、全局意图、单意图 Worker 轮次与停滞阈值；预算为上限，实际并发取「并发上限、本轮意图数、待执行意图数」的较小值。
- **暂停 / 恢复**：暂停中断执行但保留步骤、意图、证据与图谱；恢复后从断点继续，不生成待办、不推送完成通知。
- **待办清单**：任务完成后自动沉淀待确认风险与待排查项，可查看关联发现、证据与原始数据，并标记完成。
- **详情回看**：创建人、创建时间、目标主机名称 / IP、执行模式、可编排 Agent、模型、并发 Worker、推演预算与分组。
- **大任务优化**：执行过程默认只加载最近 200 步，按需加载更早步骤；大日志与标签页懒加载。

<p align="center"><img src="img//images/task-session.jpg" alt="任务会话" width="100%" /></p>
<p align="center"><sub>任务会话 · 实时问询（可现查现答）、意图下发、增量续查与依据回溯</sub></p>

<p align="center"><img src="img//images/task-exec.jpg" alt="任务执行" width="100%" /></p>
<p align="center"><sub>任务执行 · Planner 编排计划、AI 思考、工具调用与原始输出</sub></p>

<p align="center"><img src="img//images/task-findings.jpg" alt="任务发现" width="100%" /></p>
<p align="center"><sub>任务发现 · 风险等级、证据链、进程树、外联地址与原始属性</sub></p>

<p align="center"><img src="img//images/task-kg.jpg" alt="任务图谱" width="100%" /></p>
<p align="center"><sub>任务图谱 · 发现 / 证据 / 主机 / 进程 / 账号之间的关联</sub></p>

<p align="center"><img src="img//images/task-report.jpg" alt="任务报告" width="100%" /></p>
<p align="center"><sub>任务报告 · 任务内直接阅读 Markdown，支持下载与导出</sub></p>

<p align="center"><img src="img//images/task-todos.jpg" alt="任务待办" width="100%" /></p>
<p align="center"><sub>任务待办 · 待确认风险、待排查项与关联证据</sub></p>

<p align="center"><img src="img//images/task-detail.jpg" alt="任务详情" width="100%" /></p>
<p align="center"><sub>任务详情 · 创建信息、目标主机、模式、Agent、模型与分组</sub></p>

### 安全态势监控

终端 → 信息页提供应急响应态势大屏，采集结果缓存 15 秒，支持关闭 / 5s / 10s / 30s / 60s 刷新：

- 系统用户（UID/SID、权限组、异常家目录与 Shell）、计划任务与持久化项（cron / systemd / launchd / Windows 计划任务）、系统服务、历史登录、在线会话、高危目录近期变更。
- Linux 读取 `/etc/passwd`、cron、systemd、`last/lastb`、`who`；macOS 读取 dscl、launchd；Windows 通过 WMI / PowerShell 并发采集并读取安全日志（4624/4625）。
- 历史登录按当前时区换算，标记非常用时段、外部来源与异常账号；Linux 目标无 Agent 时可通过 SSH 只读回退采集。
- **Windows 应急检查**：系统用户、服务、历史登录、在线会话、计划任务与启动项等专项检查，兼容 PowerShell 2.0（Win7 / Server 2008 R2）。

### 排查报告

- 「报告库 + 阅读器」双栏：按主机 / 时间 / 自定义标签浏览，右侧按文档方式阅读；分组支持拖拽排序并持久化，分组标题加粗显示，与报告标题形成清晰层级。
- 自动提取标题、风险等级与总体结论；展示报告封面、证据节点数、阅读进度与目录联动。
- 支持下载 Markdown、导出 HTML、复制全文 / 链接、全屏阅读、归档恢复与深链；Markdown / HTML 导出均带「陆吾应急响应平台」品牌、Logo 与版权信息。
- 报告结论使用证据节点引用，报告 Agent 会校验引用；不合法时自动重写并在末尾标注。

<p align="center"><img src="img//images/reports.jpg" alt="排查报告" width="100%" /></p>
<p align="center"><sub>排查报告库 · 标签分组、目录联动、风险等级、导出与归档</sub></p>

### 平台助手

- 平台自身的 AI 对话助手：查询主机、任务、日志、访问审计、在线用户、模型与平台配置，维护规则 / 提示词 / 工具 / MCP / 主机等配置。
- **任务复盘与历史检索**：读取报告全文或指定章节、发现、待办、治理统计与失败意图；按 IP / 哈希 / 文件路径 / 进程名跨任务检索发现与报告；命令拦截与审批预检；系统健康概览与运行日志检索；读取技能、提示词与平台文档。
- **主机 Agent 与 AI Agent 区分**：`list_host_agents` 列出已连接的 Luwu-Agent / SSH 主机，`list_ai_agents` 列出平台配置的 AI Agent（角色）；旧工具名 `list_agents` 自动迁移并兼容。
- **工具自检**：所有 Agent 默认具备 `list_my_tools`，开始工作前可核对当前角色实际可用的工具、说明与参数，避免调用未授权或不存在的工具。
- **工具按账号权限收敛**：助手工具先按 Agent 白名单过滤，再按当前对话用户的 Web 权限过滤；无权限的工具不出现、直接调用也会被拒绝。
- 超级管理员可在对话中查看并下线在线会话；下线会立即中断对方登录，需明确确认目标。
- 会话按角色留存，支持多对话、模型切换与历史回看。

<p align="center"><img src="img//images/assistant.jpg" alt="平台助手" width="100%" /></p>
<p align="center"><sub>平台助手 · 查询高危发现、待审批命令与值班简报</sub></p>

### Agent 配置

| 模块 | 说明 |
|------|------|
| 模型池 | 多模型、启用/排序、默认模型、调用池故障转移、连接测试 |
| Agent 角色 | 内置与自定义 Agent：提示词、技能、工具权限、模型、轮次上限 |
| 技能 Skill | 内置技能包与自定义技能，支持 SKILL.md、附件与触发规则 |
| 提示词 Prompt | 内置/自定义提示词，可被 Agent 引用 |
| 工具 Tool | 内置工具、自定义 Python 工具、启停与风险级别 |
| MCP 服务 | stdio / SSE / Streamable HTTP 外部工具接入与授权 |

内置 9 个 Agent：平台运营助手、任务规划 Agent、实时问询 Agent、进程/内存分析、网络/外联分析、日志/溯源分析、持久化/启动项分析、文件/Web 分析、报告输出。

内置 9 个技能包：IR 排查脚本、结构化排查、日志溯源、持久化排查、网络外联、Web 后门与文件、文件取证、命令执行与主机选择、平台运营手册。Agent 可在「Agent 角色」中调整提示词、技能、工具白名单、模型与轮次；技能支持导入 SKILL.md 目录或 Zip。

- **工具权限严格收敛**：Agent 的工具白名单是硬限制，模型臆造未授权工具会被服务端拒绝；留空仅保留基础权限。
- **专家委派**：只有显式勾选 `delegate_to_expert` 的 Agent 才能委派，且目标 Agent 的工具集合必须是父 Agent 的子集，防止低权限 Agent 提权。

> 更完整的 Agent 工具权限、委派约束与编排工具契约见 [img//AGENTS.md](img//AGENTS.md)。

<p align="center"><img src="img//images/models.jpg" alt="模型池" width="100%" /></p>
<p align="center"><sub>模型池 · 多协议、启用排序、默认模型与故障转移</sub></p>

<p align="center"><img src="img//images/roles.jpg" alt="Agent 角色" width="100%" /></p>
<p align="center"><sub>Agent 角色 · 提示词、技能、工具白名单、模型与轮次上限</sub></p>

<p align="center"><img src="img//images/skills.jpg" alt="技能" width="100%" /></p>
<p align="center"><sub>技能包 · SKILL.md、工具、脚本与导入目录 / Zip</sub></p>

<p align="center"><img src="img//images/prompts.jpg" alt="提示词" width="100%" /></p>
<p align="center"><sub>提示词 · 可复用系统指令，支持内置与自定义</sub></p>

### 工具与 MCP

- 内置工具覆盖进程、网络、日志、账号、持久化、服务、注册表、WebShell、后门、挖矿、Rootkit、安全态势、逆向分析等类别。
- 大文件排查工具链：`file_info` 先判断规模/编码/推荐策略；`search_content` 单文件流式搜索（返回行号与字节偏移，支持 `start_offset`/`start_line` 续扫和 `max_seconds` 预算）；`read_file` 按 `offset` + `max_bytes` 分段读取；`file_hash` 对大文件默认首尾采样指纹（`full=true` 才完整）；`download_file` 超过 256MB 默认拒绝整份下载，片段单次最多 64MB。大文件不再整读、整份搬运。
- 工具支持按 Agent 授权、风险级别标记、启停与调用审计；自定义 Python 工具可指定解释器、环境变量与超时。
- 工具链运行环境可配置 radare2 / jadx / Java / CFR / Python 绝对路径，逆向工具未配置时给出明确提示。
- MCP 服务支持表单 / JSON 双向配置、草稿测试、工具 Schema 预览与人工调用测试。

<p align="center"><img src="img//images/tools.jpg" alt="工具" width="100%" /></p>
<p align="center"><sub>工具 · 内置 / 自定义 / 平台工具统一管理、启停与风险级别</sub></p>

<p align="center"><img src="img//images/mcp.jpg" alt="MCP 服务" width="100%" /></p>
<p align="center"><sub>MCP 服务 · stdio / SSE / HTTP、连接状态与工具预览</sub></p>

### 安全与审计

- **拦截规则**：默认 24 条，支持优先级、启停、正则匹配与风险等级；提供命令测试与命中说明。
- **审批中心**：高危命令暂停执行并生成审批单，展示任务、主机、来源、角色与倒计时；待审批卡片直接显示命令首行预览，点击即可展开完整命令；支持批量批准/拒绝、全部忽略、历史检索与外部通知。
- **审批 Agent 研判**：内置「审批研判 Agent」可在审批中心开关；开启后先分析任务上下文、命令语义与规则命中，给出建议 / 风险 / 理由与置信度，再发送审批消息并在审批卡片展示；关闭时保持原通知行为。AI 只给建议，不代替人工审批。
- **操作日志 / AI 执行日志 / 工具调用**：命令来源、退出码、耗时、工具参数与输出，全部可检索。
- **访问审计**：登录成功/失败、登出、改密与每次 API 访问；记录 ClientIP、RemoteAddr 与原始 X-Forwarded-For，非可信来源携带 XFF 标记「可疑」；默认保留 365 天。
- **消息通知**：企业微信 / 钉钉 / 邮件多通道；任务发现、命令审批、任务完成三类事件可分别启停；任务发现按通道阈值推送。

<p align="center"><img src="img//images/rules.jpg" alt="拦截规则" width="100%" /></p>
<p align="center"><sub>拦截规则 · 命令测试、优先级、正则匹配与启停</sub></p>

<p align="center"><img src="img//images/approvals.jpg" alt="审批中心" width="100%" /></p>
<p align="center"><sub>审批中心 · 高危命令、任务 / 主机上下文、倒计时与批量审批</sub></p>

<p align="center"><img src="img//images/logs.jpg" alt="操作日志" width="100%" /></p>
<p align="center"><sub>操作日志 · 人工 / 终端 / 平台 / MCP 来源与执行结果</sub></p>

<p align="center"><img src="img//images/ai-logs.jpg" alt="AI 执行日志" width="100%" /></p>
<p align="center"><sub>AI 执行日志 · 风险级别、退出码、耗时与命令详情</sub></p>

<p align="center"><img src="img//images/tool-logs.jpg" alt="工具调用日志" width="100%" /></p>
<p align="center"><sub>工具调用 · 参数、输出、失败状态与任务关联</sub></p>

<p align="center"><img src="img//images/audit.jpg" alt="访问审计" width="100%" /></p>
<p align="center"><sub>访问审计 · 登录失败、越权拒绝、可疑来源 IP 与请求路径</sub></p>

<p align="center"><img src="img//images/notify.jpg" alt="消息通知" width="100%" /></p>
<p align="center"><sub>消息通知 · 企业微信 / 钉钉 / 邮件多通道与事件级开关</sub></p>

### 账号、角色与权限

- 密码策略：至少 8 位，同时包含大写字母、小写字母与符号；连续失败 5 次锁定 5 分钟；修改密码后其他终端会话失效。
- 内置账号（首次启动创建，仅一次）：

| 账号 | 角色 | 默认密码 | 默认状态 |
|------|------|----------|----------|
| `luwuadmin` | 超级管理员 | `Luwu@123` | 启用 |
| `irlead` | 应急负责人 | `Luwu@123` | 停用 |
| `irengineer` | 应急工程师 | `Luwu@123` | 停用 |
| `auditor` | 审计员 | `Luwu@123` | 停用 |
| `viewer` | 只读观察员 | `Luwu@123` | 停用 |

> 安全默认：只有 `luwuadmin` 可直接登录；其余内置账号需管理员在「账号管理」中显式启用。任何账号使用默认密码 `Luwu@123` 登录时，控制台都会弹窗提醒立即修改。

- 内置角色不可删除，权限由代码维护：

| 角色 | 能力概述 | 任务范围 | 主机范围 |
|------|----------|----------|----------|
| 超级管理员 | 全部权限，管理账号与角色 | 全部 | 全部 |
| 应急负责人 | 统筹处置、审批、审计与拦截规则；不能管理账号 / 系统设置 | 全部 | 全部 |
| 应急工程师 | 终端 / 文件 / 命令，创建并管理自己的任务 | 仅本人 | 全部 |
| 审计员 | 只读查看任务、报告、日志与审计 | 全部 | 全部 |
| 只读观察员 | 只读浏览主机、任务、报告与审批 | 全部 | 全部 |

- 自定义角色可勾选 30+ 权限键并设置任务 / 主机范围；只能授予自身拥有的权限，不能修改自己的角色。
- 后端每个 `/api/*` 路由都有显式权限映射，未知路由默认拒绝，权限之后再做资源作用域校验；前端仅做导航与按钮收敛，手工构造请求会返回 403 并记录审计。

<p align="center"><img src="img//images/accounts.jpg" alt="账号与角色" width="100%" /></p>
<p align="center"><sub>账号与角色 · 内置账号、自定义角色、权限键与数据范围</sub></p>

### 系统设置

- **在线用户**：查看在线会话（用户、角色、IP、客户端、登录 / 到期时间），下线单个会话或某用户全部会话。
- **系统状态**：服务端版本、运行时长、监听地址、Agent 连接数、资源占用；Web 监听配置与虚拟网卡提示；本机终端默认关闭，开启后支持多标签与全屏。
- **更新日志**：内置版本文档，按版本展示变更摘要与详情。

<p align="center"><img src="img//images/online-users.jpg" alt="在线用户" width="100%" /></p>
<p align="center"><sub>在线用户 · 多会话查看、客户端信息与强制下线</sub></p>

<p align="center"><img src="img//images/system.jpg" alt="系统状态" width="100%" /></p>
<p align="center"><sub>系统状态 · 服务端本机、资源、监听地址、运行环境与本机终端</sub></p>

<p align="center"><img src="img//images/changelog.jpg" alt="更新日志" width="100%" /></p>
<p align="center"><sub>更新日志 · 版本列表、发布日期与 Markdown 详情</sub></p>

### 备份与迁移

- **导出格式**：配置导出与整库备份统一为 ZIP 容器，内含 `manifest.json`（明文元信息：格式、系统版本、导出时间、范围与加密参数）和加密载荷（`data.enc` / `irweb.db.enc`）。
- **随机密码**：每次导出由服务端生成 32 位随机强密码，只通过响应头 `X-Luwu-Export-Password` 返回并在前端弹窗中展示一次；服务端不保存，丢失后压缩包无法解密。
- **配置导出**（`POST /api/system/export`）：
  - `scope=config` 导出主机、分组、模型、Agent 角色、提示词、技能、MCP、通知、拦截规则、登录用户与访问角色等配置；
  - `scope=full` 额外包含任务、步骤、报告、知识图谱、待办与助手会话；运行日志仅在整库备份中提供；
  - 可选是否包含敏感凭据；载荷整体使用 PBKDF2-SHA256 + AES-256-GCM 分帧加密，凭据在载荷内为明文、导入时用目标服务端 `master_key` 重新加密。
- **导出包检查**（`POST /api/system/transfer/inspect`）：不需要密码，读取 manifest 返回来源版本、当前版本与 `version_match`；版本不一致时前端在导入 / 恢复前提示确认。
- **配置导入**（`POST /api/system/import`）：仅接受 `.zip` 且必须提供导出密码；`replace` 覆盖导出包涉及的表，`merge` 按主键 / 唯一键覆盖同名记录；导入后所有登录会话失效，需重新登录。
- **整库备份**（`GET /api/system/backup`）：使用 SQLite `VACUUM INTO` 生成一致性快照，加密为 `irweb.db.enc` 并与 manifest 一起打包为 ZIP，备份期间不影响正在执行的任务。
- **整库恢复**（`POST /api/system/restore`）：仅接受 `.zip` 且必须提供备份密码；解密后校验 SQLite 文件头，再在事务内逐表写回当前数据库，无需停机；依赖备份时的 `master_key`，跨机器迁移请使用配置导出 / 导入。
- **防目录穿越**：压缩包只允许 `manifest.json` 与声明的单个载荷文件；拒绝绝对路径、`..`、反斜杠、子目录、重复条目与未知文件，且从不使用压缩包内的文件名写入磁盘。
- 配置导出 / 整库备份 / 导入 / 恢复均要求 `system.manage` 权限，并记入访问审计。

<p align="center"><img src="img//images/backup.jpg" alt="备份迁移" width="100%" /></p>
<p align="center"><sub>备份迁移 · 配置导出、整库备份、加密 ZIP 与导入 / 恢复</sub></p>

---

## 系统架构

```text
┌─────────────────────────────────────────────────────────────┐
│                        Web 控制台（Vue3）                     │
│  仪表盘 / 凭据 / 接入配置 / 接入授权 / 平台助手 / 应急任务 / 报告          │
│  Agent 配置 / 安全审计 / 系统设置 / 消息通知 / 备份迁移         │
└───────────────────────────┬─────────────────────────────────┘
                            │ HTTP / WebSocket
┌───────────────────────────▼─────────────────────────────────┐
│                    luwu-server（Go）                          │
│  Gin API · WebSocket · 登录认证 · 权限模型 · 访问审计 · 任务编排 · AI 调用池 │
│  工具注册表 · Agent 管理 · SSH 回退 · 命令审计 · 拦截审批 · 通知 · 报告 · 备份 │
│  SQLite（data/irweb.db）· 内嵌前端（web/dist）                 │
└───────────────┬──────────────────────────────┬──────────────┘
                │ TLS Agent 长连接              │ SSH 直连
┌───────────────▼──────────────┐   ┌───────────▼──────────────┐
│ Luwu-Agent（Linux/macOS/Win）│   │ 目标主机 SSH 服务          │
│ 命令/终端/文件/截图/态势采集   │   │ Linux / macOS / Windows   │
└──────────────────────────────┘   └──────────────────────────┘
```

### 技术栈

| 层 | 技术 |
|---|---|
| 前端 | Vue 3 · Vite · Element Plus · CodeMirror · xterm.js |
| 服务端 | Go 1.26 · Gin · gorilla/websocket · modernc.org/sqlite（纯 Go） |
| Agent | Go · TLS 主动出站 · gopsutil · ConPTY / pty |
| 存储 | SQLite（单文件，随服务端启动自动迁移） |
| 部署 | 单二进制，前端通过 `go:embed` 内嵌 |

### 支持矩阵

| 端 | 平台 / 架构 | 说明 |
|---|---|---|
| 服务端 | Linux amd64 / arm64、macOS amd64 / arm64、Windows amd64 | 发布包提供对应二进制 |
| Agent | Linux amd64 / arm64 / 386、macOS amd64 / arm64、Windows amd64 / arm64 | 常规版本 |
| Agent | Windows amd64 / 386（Win7 / Server 2008 R2） | `-win7.exe`，Go 1.20 工具链 + `legacywin` |
| 浏览器 | Chrome / Edge / Firefox / Safari | 需要 WebSocket 与 ES2020 |

### 项目结构

```text
.
├── cmd/
│   ├── irsweb/          服务端入口（luwu-server）
│   └── agent/           Agent 入口（Luwu-Agent）
├── internal/
│   ├── server/          Gin 路由、认证授权、任务编排、审批、通知、备份
│   ├── store/           SQLite 存储、导出 / 导入、整库备份恢复
│   ├── aiagent/         ReAct 循环、上下文压缩、重试
│   ├── orchestrator/    Planner / Worker / Reporter
│   ├── tools/           内置工具、自定义工具、MCP
│   ├── agentmgr/        Agent 连接管理、SSH 直连
│   ├── policy/          拦截规则
│   └── ...
├── web/                 Vue3 前端（构建产物嵌入服务端）
├── img//
│   ├── AGENTS.md        Agent 设计与工具链说明
│   └── images/          README 截图
├── scripts/             构建、Win7 Agent、发布打包
├── build/               本地构建产物（server / agent）
└── start.sh / restart.sh / shutdown.sh / build.sh
```

## 部署与配置

### 服务端启动

```bash
# Linux / macOS
chmod +x server/luwu-server-linux-amd64
./server/luwu-server-linux-amd64

# Windows
server\luwu-server-windows-amd64.exe
```

| 用途 | 端口 |
|------|------|
| Web 控制台 / API | `18843` |
| Agent TCP（TLS） | `18844` |
| Agent 下载分发（仅 Web 绑定本机时） | `18845`（默认 Web 端口 +2） |

服务端所有配置都写在 `conf/config.yaml`，启动时不再提供可配置项的命令行参数；直接运行即可。

```bash
./luwu-server
```

> 忘记密码：`./luwu-server --reset-admin-password <新密码>` 重置 `luwuadmin` 后退出。
>
> Web 控制台默认要求登录，请勿在未启用 HTTPS 时直接暴露公网。

### config.yaml

位于可执行文件同目录的 `conf/config.yaml`，首次启动自动生成。模型配置不在此文件，统一在「Agent 配置 → 模型池」维护。

```yaml
server:
  addr: 0.0.0.0
  port: 18843
  download_port: 0        # Web 仅监听本机时启用，0 = Web 端口+2（一般不用动）
  agent_ports: [18844]
  master_key: ""
  python_path: ""         # 留空自动检测 python3 / python
  log_level: info
  heartbeat: 2
  offline_timeout: 150
  metrics_interval: 15
  netinfo_interval: 600
  approval_timeout: 300
  task_concurrency: 5
  data_dir: ""
  log_dir: ""
  cert_file: ""           # 留空 <exe>/conf/server.crt
  key_file: ""            # 留空 <exe>/conf/server.key
  local_terminal: false
  admin_password: ""      # 首次启动且无用户时的 luwuadmin 密码，留空默认 Luwu@123
  session_ttl_hours: 1    # 登录态有效期，剩余不足 5 分钟且有请求时自动续期
  trusted_proxies: []     # 可信反向代理 IP / CIDR，例如 10.0.0.0/8、192.168.1.10
  audit_retention_days: 365
  context_budget_max_bytes: 1048576   # 单次模型请求的上下文字节上限（默认 1MB）
  compress_trigger_max_bytes: 262144  # 触发结构化压缩的字节上限（默认 256KB）
```

| 字段 | 说明 |
|------|------|
| `addr` / `port` | Web 监听地址与端口；网卡不可用时自动回退 `0.0.0.0` |
| `download_port` | Agent 下载分发端口；Web 仅监听本机时启用，`0` 表示 Web 端口 +2，一般不用动 |
| `agent_ports` | Agent 监听端口列表，可同时监听多个 |
| `master_key` | 凭据主密钥，留空首次生成；用于加密入库的 SSH 凭据 |
| `python_path` | 自定义 Python 脚本工具的解释器，留空自动检测 `python3` / `python` |
| `log_level` | 运行日志级别：`debug` / `info` / `warn` / `error`，默认 `info` |
| `heartbeat` / `offline_timeout` | 心跳间隔与离线判定阈值（秒） |
| `metrics_interval` | 在线主机指标采集间隔（秒），默认 15 |
| `netinfo_interval` | 公网 IP / 本机网卡刷新间隔（秒），默认 600 |
| `approval_timeout` | 高危命令等待人工审批的超时（秒），默认 300 |
| `task_concurrency` | 同时运行的任务上限，其余排队，默认 5 |
| `data_dir` / `log_dir` | 数据 / 日志目录，留空使用程序目录 |
| `cert_file` / `key_file` | TLS 证书 / 私钥路径，留空使用 `<exe>/conf/server.crt|key`；相对路径基于 `<exe>` |
| `local_terminal` | 是否允许 Web 打开服务端本机终端，默认关闭，需重启 |
| `admin_password` | 首次启动（无任何用户）时的管理员密码 |
| `session_ttl_hours` | 登录态有效期（小时），默认 1 |
| `trusted_proxies` | 可信反向代理 IP / CIDR；默认不信任 X-Forwarded-For |
| `audit_retention_days` | 访问审计保留天数 |
| `context_budget_max_bytes` | 单次模型请求可用的上下文字节上限，默认 1MB；可按环境变量 `LUWU_CONTEXT_BUDGET_MAX_BYTES` 覆盖 |
| `compress_trigger_max_bytes` | 触发结构化上下文压缩的字节上限，默认 256KB；可按环境变量 `LUWU_COMPRESS_TRIGGER_MAX_BYTES` 覆盖 |

### 数据与日志

| 路径 | 内容 |
|------|------|
| `data/irweb.db` | SQLite：任务、主机、凭据、日志、模型、配置等 |
| `logs/` | 服务端运行日志 |
| `conf/config.yaml` | 服务端配置 |
| `conf/server.crt` / `server.key` | 自签名 TLS 证书 |
| `task/` | 任务工作目录：`<任务ID>/downloads`、`scripts`、`outputs` |
| `Luwu-logs/` | Agent 日志目录（目标机） |

### 反向代理与 HTTPS

平台不强制 HTTPS。

通过 Nginx / Caddy 暴露时请同时转发 WebSocket（`/ws/`）并启用 HTTPS；登录令牌通过 `luwu-token` 头（下载与 WebSocket 走 `?token=`）传递，明文 HTTP 下凭据与令牌可能被截获，代理日志也不应记录查询串。

---

## 构建

### 依赖

- Go 1.26+
- Node.js 18+（仅构建前端）
- Win7 兼容 Agent 需要 Go 1.20 工具链（`GOTOOLCHAIN=go1.20.14`）

### 一键构建

```bash
./build.sh
```

`build.sh` 会依次构建前端、全平台服务端与 Agent（含 Win7 兼容版），产物输出到 `build/server/` 与 `build/agent/`。

### 分步构建

```bash
# 前端
cd web
npm ci
npm run build

# 服务端（示例：Linux amd64）
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
  go build -trimpath -ldflags="-s -w" -o build/server/luwu-server-linux-amd64 ./cmd/irsweb/

# Agent（示例：Windows amd64）
CGO_ENABLED=0 GOOS=windows GOARCH=amd64 \
  go build -trimpath -ldflags="-s -w" -o build/agent/Luwu-Agent-windows-amd64.exe ./cmd/agent/
```

### 测试

```bash
CGO_ENABLED=0 go test ./...
```

---

## 初始化、升级与日志

### 干净初始化版

发布包 `Luwu-Edition-v0.4` 只包含内置数据：

- 内置 Agent 8、内置提示词 8、技能包 9、默认拦截规则 24、默认主机分组 1、预置工具链工具 4、更新日志 7。
- 任务、主机、凭据、模型、命令 / 工具日志、审批、通知通道、助手对话、Token 用量、MCP 服务均为 0。
- 不含任何密钥与 TLS 证书：`master_key` 与 `conf/server.crt` / `server.key` 均由首次启动随机生成，各部署实例互不相同；Agent 身份密钥由各目标机首次运行时生成。

模型池为空，首次使用请先在「Agent 配置 → 模型池」添加模型。初始库不含登录用户，首次启动会按 `admin_password` 创建管理员并补齐内置账号。

### 升级

1. 停止服务端；
2. 备份 `data/irweb.db`、`conf/config.yaml`、`conf/server.crt`、`conf/server.key`（或直接使用「备份迁移」导出整库）；
3. 替换服务端二进制与 Agent 安装包；
4. 启动服务端，数据库自动迁移；
5. 目标机重新下发 Agent 并重启；身份密钥保存在 Agent 状态目录，升级后无需重新授权。

恢复出厂：停止服务端，删除 `data/irweb.db`，重启后自动生成干净初始化库（不可恢复，请先备份）。

### 运行日志

服务端文件日志按 `logs/<日期>/<分类>/<分类>.log` 存放：

- `logs/<日期>/app/app.log`：启动 / 退出、任务生命周期、Agent 上下线、WebSocket、模型故障转移、HTTP 4xx/5xx、慢请求与 panic。
- `logs/<日期>/server/server.log`：终端连接与命令执行输出。
- `logs/<日期>/tools/tools.log`、`logs/<日期>/mcp/mcp.log`：AI 工具与 MCP 调用。
- `logs/<日期>/console/console-<时间>.log`：`start.sh` 捕获的进程控制台输出（Gin 路由表、启动横幅、panic 栈等）。
- 默认 `info`；排查问题可设置 `LUWU_LOG_LEVEL=debug`。每个响应带 `X-Request-ID`，可与日志对齐。
- 目标机日志：`Luwu-logs/agent-<日期>.log`（Windows 默认 `C:\ProgramData\Luwu\Luwu-logs`）。

---

## 安全建议

- 首次登录立即修改默认密码；按最小权限分配账号，不需要的内置账号请停用。
- 尽量通过 HTTPS / SSH 隧道 / VPN 访问；反向代理后请配置 `trusted_proxies`，否则来源 IP 会显示为代理地址并标记可疑。
- 凭据由 `master_key` 加密，更换主密钥会导致旧凭据无法解密，请先备份 `conf/` 或导出配置。
- 每台 Agent 使用独立身份密钥；吊销或删除一台主机只影响该机器，其它 Agent 不受影响。需要更换密钥时，在目标机执行 `Luwu-Agent --reset-identity` 后重新批准。
- 定期检查「访问审计」中的登录失败、越权拒绝与可疑 IP；审计默认保留 365 天。
- 平台默认只读排查；终止进程、隔离主机、修改配置等动作需人工确认。
- 建议为 Agent 使用独立低权限账号，并结合拦截规则与审批中心限制高危命令。
- 定期备份 `data/irweb.db` 与 `conf/`，或使用「备份迁移」生成加密整库备份；升级前验证备份可恢复。
- 导出密码只显示一次且服务端不保存，请与压缩包分开保管。

---

## 常见问题

**Q：Agent 一直连不上服务端？**  
检查目标机到 `18844` 的连通性、防火墙、`--tls-pin` 是否固定错误；若 Agent 显示「等待管理员授权」，请到「接入授权」页面核对批准码后批准。

**Q：Windows 态势采集超时？**  
Windows 的 WMI / 安全日志较慢，服务端超时 60 秒；新版 Agent 已并发采集并缓存 15 秒，请以管理员身份运行。

**Q：Web 监听地址改错后打不开？**  
服务端会尝试回退 `0.0.0.0`；仍不可用则修改 `conf/config.yaml` 的 `addr` 后重启。

**Q：Agent 重启后变成新主机？**  
机器 ID 持久化在 `luwu_agent_id`，请勿删除；旧版升级会自动迁移。

**Q：为什么没有模型可选？**  
初始化包模型池为空，请在「Agent 配置 → 模型池」添加 OpenAI 兼容模型并设为默认。

**Q：登录时间与本地时间不一致？**  
新版 Agent 上报绝对时间戳，服务端按当前时区换算；旧 Agent 的时间字符串会尽力解析。

**Q：Windows 上频繁闪出 cmd / PowerShell？**  
当前版本已为子进程设置 `CREATE_NO_WINDOW`；如仍出现，请确认使用发布包内的新版 Agent。

**Q：RDP / VNC 无法正向连接？**  
当前提供 RDP / VNC 连接配置与密码查看；正向远程会话仍在研发中，日常排查优先使用 SSH 与 Agent 终端。

**Q：导出备份的密码丢了怎么办？**  
密码只显示一次且服务端不保存；丢失后该 ZIP 无法解密。请重新导出并妥善保存密码。

---

## 版本说明

### Edition · v0.4（2026-11-30）

- 新增任务级推演预算与「任务配置与推演预算」副菜单：并发与预算解耦，任务详情可回看、克隆可继承。
- 任务链路只读能力统一：Planner、实时问询与报告 Agent 可查询任务全链路数据，所有 Agent 支持 `list_my_tools` 自检。
- 新增内置「实时问询 Agent」：任务会话只读现查现答，可在 Agent 角色中配置提示词、模型、轮次与只读工具；不参与编排与 Worker 调度。
- 模型池添加模型重做：可搜索厂商下拉、独立图标与自定义厂商，模型标识默认为空并现场获取，列表展示厂商 logo。
- 审批 Agent 支持风险分级（低危 / 中危 / 高危 / 紧急）与自动审批阈值：阈值内自动放行、超阈值转人工并通知、紧急强制拦截；审批历史区分人工 / Agent 批准与拒绝，完整留痕。
- 稳定性与体验：模型输出截断识别、失败重试与收尾降级；任务分组与报告库分组支持拖拽排序并持久化，报告库分组标题加粗；修复平台助手与应急任务会话流式回答切换页面后丢失，任务会话的流式状态改由模块级持有，切换任务 / 页面期间继续生成，回到任务直接显示已生成内容。

### Edition · v0.3（2026-11-28）

- 任务支持暂停 / 恢复与「详情」页：暂停保留步骤、意图与图谱，恢复后从断点继续；详情可回看创建人（账号 + 显示名）、目标主机名称 / IP、执行模式、模型、并发与分组。
- 执行过程与大日志懒加载：默认只加载最近 200 步，按需加载更早步骤，重标签页按需渲染，显著降低大任务的内存与 CPU 占用。
- 应急任务页布局重做：任务头、标签页、编排计划与执行流间距加大，窄屏自动换行，按钮不再被挤压或裁切。
- 文件管理支持输入路径跳转与 Windows 盘符切换；新建任务支持选择分组；详情支持按当前配置一键预填新建任务。
- 「接入 Agent」列表新增内网 / 外网 IP 展示（点击复制）；修复旧版 Windows（Win7 / 2008 R2）命令输出中文乱码。
- Worker 模型调用增加超时重试（最多 3 次，指数退避 + 抖动）；推演支持上下文压缩与动作去重（结果带时间戳与有效期，可强制刷新）。
- 推演压缩保留关键证据与结论、按模型上下文窗口自适应；去重键归一、刷新状态变化提示与并发动作合并。
- 增量续查自动沉淀结论/待办；状态变化与模型重试可复盘，任务详情提供治理统计。
- 新增「备份迁移」：配置导出 / 导入与整库备份 / 恢复统一为加密 ZIP，随机密码只显示一次，导入前检查来源版本并提示。
- 新增登录页《安全授权使用协议》：未勾选时禁止登录，协议明确合法授权范围与责任边界。
- 产品名称更新为「陆吾 · 镇岳 — AI 应急响应与入侵排查平台」，品牌标识更新为蓝盾 · 山岳版本。

<details>
<summary><b>历史版本</b></summary>

### Edition v0.2

- 任务编排稳定性提升：规划异常时自动回退基线排查方向，避免空报告。
- 服务重启后支持中断任务自动续跑，继承已有图谱、意图与证据。
- 部分主机离线时自动收敛到在线主机，减少无效执行。
- 修复待办生成、PowerShell 双层包装、Win7 日志采集、服务模糊查询与进程退出噪声等执行链路问题。
- 主机接入收敛为单条稳定 cmd 命令，Windows 8+ / 10+ / 2012+ 与 Windows 7 / Server 2008 R2 通用。
- 优化发现与证据关联、报告关键结论校验、任务分组、会话时间与任务页布局。

### Edition v0.1

- 发布 Edition v0.1 基线。
- 审批中心待审批列表重做：顶部批量批准 / 拒绝、全部忽略、全选、折叠与分页，支持主机筛选与更清晰的审批卡片。
- 任务新增「待办」清单：自动沉淀待确认风险与待排查项，支持查看发现、证据与原始数据；任务完成推送钉钉并在右上角铃铛提示。
- 排查报告改为面向人工阅读的摘要：风险研判、关键发现、待确认事项与执行概况，不再罗列全量证据与工具输出。
- 增量续查支持在原报告上修订：合并新发现、删除过时内容，不再追加重复章节。
- 排查报告库恢复风险等级与总体结论提取，历史报告可正常显示高风险 / 中风险 / 低风险。
- 任务详情显示主机名称、有效耗时与 Token 消耗；系统监控改为可视化仪表盘；知识图谱与推演视图同步优化。
- 修复意图白名单误判、报告工具调用标记、任务耗时继续增长、铃铛空消息等问题。
- 补齐 Windows 7 / Server 2008 R2 兼容：系统用户 / 服务 / 历史登录 / 计划任务采集、Windows 应急检查脚本、系统信息采集。
- Windows 终端兼容模式支持本地回显、按行提交与 GBK/UTF-8 双向转换；新增标准 / 兼容终端切换。
- Windows 一键部署改为 certutil + 安装脚本短命令，自动迁移机器 ID、清理旧实例并规避下载缓存。
- 消息铃铛换用新版存储并清洗空条目与不可见字符，新增「清空消息」；新建任务不再产生未读提醒。

### v20261126

- 新增「在线用户」：查看会话并支持下线单个 / 全部会话，权限细化为 `sessions.view` / `sessions.manage`；平台助手同样可查询与下线。
- 平台助手所有工具按当前账号的 Web 权限二次收敛，平台状态快照按权限裁剪，避免绕过页面权限。
- 新增权限模型与访问审计：30+ 权限键、任务归属与主机分组范围、内置 5 个角色；记录登录失败、越权拒绝与来源 IP。
- 排查报告页重做为「报告库 + 阅读器」：标签分组、目录联动、阅读进度、HTML 导出、深链与归档。
- 消息通知新增任务完成推送与事件级开关（任务发现 / 命令审批 / 任务完成）。
- 系统状态页本机终端支持多标签与全屏（默认关闭）。
- 修复长回答气泡在滚动容器中高度计算错误、消息重叠与滚动位置异常；前端入口页改为不缓存，升级后不再加载旧界面。
- 修复命令高亮在含重定向符号时被二次解析、标签被破坏的问题。

### v20261125

- 多 Agent 编排支持勾选可编排 Agent，Planner 只在所选池中派发；单 Agent 模式严格串行执行。
- 审批中心支持批量批准 / 拒绝、历史检索与服务端分页；顶栏新增消息铃铛。
- Web 仅监听本机时自动启用独立 Agent 下载分发端口。

### v20261124

- 品牌统一为「陆吾」，盾形 + 山岳图标跟随主题色。
- 新增安全态势监控与 4 个专项 Agent；历史登录时区换算；
- 模型配置移出 `config.yaml`，统一存入数据库。

</details>

完整历史见控制台「系统设置 → 更新日志」。

## 许可与使用授权

本项目面向**经合法授权的网络安全应急响应、入侵排查与安全运营**场景。使用前必须取得目标系统所有者的明确授权，并遵守所在国家或地区的法律法规。

- 使用本平台即表示你已阅读并同意登录页的《安全授权使用协议》。
- 严禁将本平台用于未授权的访问、扫描、探测、攻击、数据获取或其他违法违规用途。
- 因超出授权范围或违规使用造成的任何损失、纠纷或法律责任，由使用者自行承担，与项目开发者及提供方无关。
- 仓库当前未附带开源许可证；如需商业分发、二次销售或闭源集成，请先取得作者书面授权。

---

<p align="center">
  <sub>陆吾 · 镇岳 — AI 应急响应与入侵排查平台 · Edition v0.4 · By xcngg</sub>
</p>