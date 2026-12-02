<p align="center">
  <picture>
    <img src="img/logo/png/light/luwu-lockup-light-512.png" alt="陆吾 Luwu" width="420" />
  </picture>
</p>


<p align="center">
  <b>AI-Agent 主导的应急响应平台</b><br />
  主机接入 · 实时终端 · AI 编排 · 证据链 · 审计与报告
</p>


陆吾把「主机接入、远程终端、信息采集、AI 排查、命令审计、报告输出」收敛到一个 Web 控制台：AI 负责拆解目标、调用只读工具、关联证据并给出结论，高危处置动作必须人工审批。支持 Linux / macOS / Windows 目标，提供 TLS Agent 主动出站与 SSH 直连两种接入方式。

> 当前版本 **Edition v0.2** · By xcngg · 以下截图来自本地演示实例，使用演示数据，不含真实主机与凭据。

- **一条链跑完应急处置**：接入主机 → 发起任务 → AI 排查取证 → 人工审批 → 报告交付 → 审计复核，全程不离控制台。
- **AI 多 Agent 编排**：Planner 拆解目标，按工具集把意图派给网络 / 日志 / 持久化 / 文件等专项 Agent 并行排查，主 Agent 汇总发现与结论。
- **结论可回溯**：每条发现绑定进程、文件、网络连接与命令输出，沉淀为知识图谱、时间线与证据链；报告中的每个判断都能追到原始输出。
- **只读排查 + 人工闸门**：AI 工具默认只读，高危命令进入审批中心，带倒计时、批量审批与外部通知，超时自动拒绝。
- **权限与审计内建**：30+ 功能权限 + 任务归属 / 主机分组范围，JWT 登录、在线会话管理、全量 API 访问审计；平台助手与工具调用同样按账号权限收敛。
- **可扩展**：MCP 服务、自定义 Python 工具、技能包、企业微信 / 钉钉 / 邮件通知与报告导出。

---

## 快速上手

### 1. 启动并登录

```bash
# 发布包：解压后进入 server 目录
./luwu-server-linux-amd64        # 或 darwin / windows 对应文件

# 源码仓库（已构建）：
./start.sh                       # ./restart.sh 重启  ./shutdown.sh 停止
```

打开 `http://127.0.0.1:18843`，默认账号 `luwuadmin` / `Luwu@123`，**首次登录需立即修改密码**。

初始密码也可在 `conf/config.yaml` 的 `admin_password` 中预设。

### 2. 添加模型

进入「Agent 配置 → 模型池 → 添加模型」，填写 OpenAI 兼容或 Anthropic 协议的地址、模型标识与 API Key。调用池按列表顺序故障转移，可随时切换默认模型。

### 3. 接入主机

- **Agent 模式（推荐）**：「主机接入」选择接入网卡与目标平台，复制生成的一键部署命令到目标机执行；适合内网、NAT、未开放入站端口的主机。
- **SSH 直连**：「凭据管理 → 添加凭据」填写地址、端口、账号与密码/私钥，服务端主动连接，无需部署 Agent。

### 4. 发起应急任务

「应急任务 → 新建」：

1. 填写任务名称与排查目标（例如：*全面排查这台机器是否有入侵痕迹，重点关注后门、挖矿与 webshell*）；
2. 选择模式：**多 Agent 编排**（覆盖更全，按工具集并行派发）或 **单 Agent**（单主机、目标明确，消耗更低）；
3. 勾选目标主机与可参与编排的 Agent；
4. 开始排查。任务列表与详情会实时刷新，侧栏显示运行中任务数。

### 5. 研判与审批

任务详情按页签组织：

- **执行**：编排计划、每轮 AI 思考、工具调用与原始输出；
- **图谱**：发现 / 证据 / 主机 / 进程之间的关联；
- **发现**：风险等级、证据链、进程树与外联地址；
- **日志**：AI 执行日志与工具调用详情；
- **报告**：任务内直接阅读生成的 Markdown 报告。

高危命令会暂停 Worker 并进入「审批中心」，确认后继续执行；审批单支持批量批准/拒绝，默认 5 分钟超时自动拒绝。

### 6. 交付与复核

- 「排查报告」按主机、时间或自定义标签浏览报告，支持 Markdown 下载、HTML 导出、全文复制与深链分享；
- 「访问审计」复核登录失败、越权拒绝与可疑来源 IP；
- 「消息通知」把任务发现、命令审批、任务完成推送到企业微信 / 钉钉 / 邮件。

---

## 界面预览

### 登录与概览

<table>
<tr>
<td width="50%"><img src="img/images/login.jpg" alt="登录页" width="100%" /></td>
<td width="50%"><img src="img/images/dashboard.jpg" alt="仪表盘" width="100%" /></td>
</tr>
<tr>
<td align="center">登录页 · JWT 会话、明暗主题</td>
<td align="center">仪表盘 · 主机 / 任务 / 审批 / Token 消耗</td>
</tr>
</table>

### 主机与凭据

<table>
<tr>
<td width="50%"><img src="img/images/credentials.jpg" alt="凭据管理" width="100%" /></td>
<td width="50%"><img src="img/images/listen.jpg" alt="主机接入" width="100%" /></td>
</tr>
<tr>
<td align="center">凭据管理 · SSH / RDP / VNC，AES-256-GCM 加密</td>
<td align="center">主机接入 · 选网卡与平台，生成一键部署命令</td>
</tr>
</table>

### 应急任务

<table>
<tr>
<td width="50%"><img src="img/images/task-session.jpg" alt="任务会话" width="100%" /></td>
<td width="50%"><img src="img/images/task-exec.jpg" alt="任务执行" width="100%" /></td>
</tr>
<tr>
<td align="center">会话 · 态势问询 / 意图下发 / 增量续查</td>
<td align="center">执行 · 编排计划、AI 思考与工具调用</td>
</tr>
<tr>
<td width="50%"><img src="img/images/task-kg.jpg" alt="任务图谱" width="100%" /></td>
<td width="50%"><img src="img/images/task-findings.jpg" alt="任务发现" width="100%" /></td>
</tr>
<tr>
<td align="center">图谱 · 发现 / 证据 / 主机 / 进程关系</td>
<td align="center">发现 · 风险等级、证据链、进程树、外联</td>
</tr>
<tr>
<td width="50%"><img src="img/images/task-report.jpg" alt="任务报告" width="100%" /></td>
<td width="50%"><img src="img/images/reports.jpg" alt="排查报告" width="100%" /></td>
</tr>
<tr>
<td align="center">报告页签 · 任务内直接阅读 Markdown 报告</td>
<td align="center">报告库 · 标签分组、目录联动、导出与归档</td>
</tr>
</table>

### 平台助手与在线用户

<table>
<tr>
<td width="50%"><img src="img/images/assistant.jpg" alt="平台助手" width="100%" /></td>
<td width="50%"><img src="img/images/online-users.jpg" alt="在线用户" width="100%" /></td>
</tr>
<tr>
<td align="center">平台助手 · 查平台数据、日志、在线用户</td>
<td align="center">在线用户 · 多会话查看与强制下线（管理员）</td>
</tr>
</table>

### Agent 配置

<table>
<tr>
<td width="50%"><img src="img/images/models.jpg" alt="模型池" width="100%" /></td>
<td width="50%"><img src="img/images/roles.jpg" alt="Agent 角色" width="100%" /></td>
</tr>
<tr>
<td align="center">模型池 · 多模型、优先级与故障转移</td>
<td align="center">Agent 角色 · 提示词 / 技能 / 工具 / 轮次</td>
</tr>
<tr>
<td width="50%"><img src="img/images/skills.jpg" alt="技能" width="100%" /></td>
<td width="50%"><img src="img/images/prompts.jpg" alt="提示词" width="100%" /></td>
</tr>
<tr>
<td align="center">技能包 · SKILL.md、工具与脚本</td>
<td align="center">提示词 · 可复用的系统指令</td>
</tr>
</table>

### 工具与 MCP

<table>
<tr>
<td width="50%"><img src="img/images/tools.jpg" alt="工具" width="100%" /></td>
<td width="50%"><img src="img/images/mcp.jpg" alt="MCP 服务" width="100%" /></td>
</tr>
<tr>
<td align="center">工具 · 内置 / 自定义 / 平台工具统一管理</td>
<td align="center">MCP · stdio / SSE / HTTP 外部工具接入</td>
</tr>
</table>

### 安全与审计

<table>
<tr>
<td width="50%"><img src="img/images/rules.jpg" alt="拦截规则" width="100%" /></td>
<td width="50%"><img src="img/images/approvals.jpg" alt="审批中心" width="100%" /></td>
</tr>
<tr>
<td align="center">拦截规则 · 24 条默认规则，优先级与启停</td>
<td align="center">审批中心 · 倒计时、批量批准 / 拒绝</td>
</tr>
<tr>
<td width="50%"><img src="img/images/logs.jpg" alt="操作日志" width="100%" /></td>
<td width="50%"><img src="img/images/ai-logs.jpg" alt="AI 执行日志" width="100%" /></td>
</tr>
<tr>
<td align="center">操作日志 · 人工 / 终端 / 平台 / MCP 来源</td>
<td align="center">AI 执行日志 · 风险级别、退出码与耗时</td>
</tr>
<tr>
<td width="50%"><img src="img/images/tool-logs.jpg" alt="工具调用日志" width="100%" /></td>
<td width="50%"><img src="img/images/audit.jpg" alt="访问审计" width="100%" /></td>
</tr>
<tr>
<td align="center">工具调用 · 参数、输出与失败状态</td>
<td align="center">访问审计 · 登录失败、越权拒绝、可疑 IP</td>
</tr>
</table>

### 系统设置

<table>
<tr>
<td width="50%"><img src="img/images/accounts.jpg" alt="账号与角色" width="100%" /></td>
<td width="50%"><img src="img/images/system.jpg" alt="系统状态" width="100%" /></td>
</tr>
<tr>
<td align="center">账号与角色 · 内置账号、自定义角色与权限</td>
<td align="center">系统状态 · 服务端、监听地址与运行环境</td>
</tr>
<tr>
<td width="50%"><img src="img/images/notify.jpg" alt="消息通知" width="100%" /></td>
<td width="50%"><img src="img/images/changelog.jpg" alt="更新日志" width="100%" /></td>
</tr>
<tr>
<td align="center">消息通知 · 多通道 + 事件级开关</td>
<td align="center">更新日志 · 版本变更记录</td>
</tr>
</table>

---

## 功能说明

### 仪表盘

- 主机在线 / 离线与系统分布、任务状态分布、待审批与高危命令概览。
- Token 用量按模型、来源（平台助手 / 规划 / Worker / 报告 / 委派 / 逆向 / 任务对话）、角色与任务筛选，支持今日 / 7 天 / 30 天 / 全部。

### 主机与凭据

| 协议 | 默认端口 | 使用方式 |
|------|----------|----------|
| SSH | 22 | 服务端主动连接，支持密码或私钥，可直接打开终端与文件管理 |

- 凭据以 `master_key` 加密入库（AES-256-GCM），接口不回传明文；支持分组、搜索与批量操作。
- 在「主机接入」删除主机只移出接入列表并断开连接，不会删除对应 SSH 凭据、名称与分组。

### 主机接入

- 以「接入网卡」「目标平台」为主切换，自动生成部署命令与下载链接，支持 Linux / macOS / Windows / Windows 7 / Server 2008 R2 兼容版。
- Agent 入口默认 `18844/TLS`，可配置多端口；`conn_key` 负责连接认证，`listen_key` 负责流量加密。
- Web 仅监听 `127.0.0.1` 时自动开放下载分发端口（默认 Web 端口 +2），目标机仍可一键部署。

Agent 启动示例：

```bash
# Linux / macOS
sudo ./Luwu-Agent-linux-amd64 --server <服务端IP>:18844 \
  --token <conn_key> --listen-key <listen_key>

# Windows（管理员 PowerShell）
.\Luwu-Agent-windows-amd64.exe --server <服务端IP>:18844 `
  --token <conn_key> --listen-key <listen_key>
```

| 参数 | 说明 |
|------|------|
| `--server, -s` | 服务端地址 `host:port` |
| `--token, -t` / `--listen-key` | 连接密钥 / 流量加密密钥 |
| `--machine-id` | 指定机器 ID；留空自动生成并持久化 |
| `--skip-verify` / `--tls-pin` / `--tls-server-name` | TLS 校验与证书固定 |
| `--daemon` / `--foreground` | 后台常驻 / 前台运行 |
| `--stop` / `--status` | 停止 / 查看后台 Agent |
| `--log-dir` / `--log-file` / `--pid-file` | 日志与 PID 文件 |

### 应急任务

- **多 Agent 编排**：Planner 读取目标、主机范围与所选 Agent 能力，拆解意图后只在勾选的 Agent 池中派发 Worker，主 Agent 汇总发现与证据，报告 Agent 输出 Markdown。
- **单 Agent**：只选一个执行 Agent，独立顺序完成全部意图；适合单主机、目标明确、希望降低 Token 与链路复杂度的场景。
- **任务页签**：会话、执行、图谱、推演、日志、发现、报告；执行总览可折叠，运行中任务在侧栏显示徽标。
- **任务对话**：态势问询（只读问答）、意图下发（立即以高优先级执行）、增量续查（继承历史继续排查）。
- 未绑定证据的发现会被标记，便于补齐取证链；支持任务续查与报告重新生成。

### 安全态势监控

终端 → 信息页提供应急响应态势大屏，采集结果缓存 15 秒，支持关闭 / 5s / 10s / 30s / 60s 刷新：

- 系统用户（UID/SID、权限组、异常家目录与 Shell）、计划任务与持久化项（cron / systemd / launchd / Windows 计划任务）、系统服务、历史登录、在线会话、高危目录近期变更。
- Linux 读取 `/etc/passwd`、cron、systemd、`last/lastb`、`who`；macOS 读取 dscl、launchd；Windows 通过 WMI / PowerShell 并发采集并读取安全日志（4624/4625）。
- 历史登录按当前时区换算，标记非常用时段、外部来源与异常账号；Linux 目标无 Agent 时可通过 SSH 只读回退采集。

### 排查报告

- 「报告库 + 阅读器」双栏：按主机 / 时间 / 自定义标签浏览，右侧按文档方式阅读。
- 自动提取标题、风险等级与总体结论；展示报告封面、证据节点数、阅读进度与目录联动。
- 支持下载 Markdown、导出 HTML、复制全文 / 链接、全屏阅读、归档恢复与 深链。

### 平台助手

- 平台自身的 AI 对话助手：查询主机、任务、日志、访问审计、在线用户、模型与平台配置，维护规则 / 提示词 / 工具 / MCP / 主机等配置。
- **工具按账号权限收敛**：助手工具先按 Agent 白名单过滤，再按当前对话用户的 Web 权限过滤；无权限的工具不出现、直接调用也会被拒绝。平台状态快照同样按权限裁剪。
- 超级管理员可在对话中查看并下线在线会话；下线会立即中断对方登录，需明确确认目标。

### Agent 配置

| 模块 | 说明 |
|------|------|
| 模型池 | 多模型、启用/排序、默认模型、调用池故障转移、连接测试 |
| Agent 角色 | 内置与自定义 Agent：提示词、技能、工具权限、模型、轮次上限 |
| 技能 Skill | 内置技能包与自定义技能，支持 SKILL.md、附件与触发规则 |
| 提示词 Prompt | 内置/自定义提示词，可被 Agent 引用 |
| 工具 Tool | 内置工具、自定义 Python 工具、启停与风险级别 |
| MCP 服务 | stdio / SSE / Streamable HTTP 外部工具接入与授权 |

### 内置 Agent 与技能

内置 8 个 Agent：平台运营助手、任务规划 Agent、进程/内存分析、网络/外联分析、日志/溯源分析、持久化/启动项分析、文件/Web 分析、报告输出。

内置 9 个技能包：IR 排查脚本、结构化排查、日志溯源、持久化排查、网络外联、Web 后门与文件、文件取证、命令执行与主机选择、平台运营手册。Agent 可在「Agent 角色」中调整提示词、技能、工具白名单、模型与轮次；技能支持导入 SKILL.md 目录或 Zip。

### 工具与 MCP

- 内置工具覆盖进程、网络、日志、账号、持久化、服务、注册表、WebShell、后门、挖矿、Rootkit、安全态势、逆向分析等类别。
- 工具支持按 Agent 授权、风险级别标记、启停与调用审计；自定义 Python 工具可指定解释器、环境变量与超时。
- MCP 服务支持表单 / JSON 双向配置、草稿测试、工具 Schema 预览与人工调用测试。

### 安全与审计

- **拦截规则**：默认 24 条，支持优先级、启停、正则匹配与风险等级。
- **审批中心**：高危命令暂停执行并生成审批单，展示任务、主机、来源、角色与倒计时；支持批量批准/拒绝、历史检索与外部通知。
- **操作日志 / AI 执行日志 / 工具调用**：命令来源、退出码、耗时、工具参数与输出，全部可检索。
- **访问审计**：登录成功/失败、登出、改密与每次 API 访问；记录 ClientIP、RemoteAddr 与原始 X-Forwarded-For，非可信来源携带 XFF 标记「可疑」；默认保留 365 天。
- **消息通知**：企业微信 / 钉钉 / 邮件多通道；任务发现、命令审批、任务完成三类事件可分别启停；任务发现按通道阈值推送。

### 系统设置

- **账号与角色**：用户、角色、功能权限与数据范围管理。
- **在线用户**：查看在线会话（用户、角色、IP、客户端、登录 / 到期时间），下线单个会话或某用户全部会话。
- **系统状态**：服务端版本、运行时长、监听地址、Agent 连接数、资源占用；Web 监听配置与虚拟网卡提示；本机终端默认关闭，开启后支持多标签与全屏。
- **更新日志**：内置版本文档。

### 登录、账号与权限

- 密码策略：至少 8 位，同时包含大写字母、小写字母与符号；连续失败 5 次锁定 5 分钟；修改密码后其他终端会话失效。
- 内置账号（首次启动创建，仅一次）：

| 账号 | 角色 | 默认密码 |
|------|------|----------|
| `luwuadmin` | 超级管理员 | `Luwu@123` |
| `irlead` | 应急负责人 | `Luwu@123` |
| `irengineer` | 应急工程师 | `Luwu@123` |
| `auditor` | 审计员 | `Luwu@123` |
| `viewer` | 只读观察员 | `Luwu@123` |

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

---

## 系统架构

```text
┌─────────────────────────────────────────────────────────────┐
│                        Web 控制台（Vue3）                     │
│  仪表盘 / 凭据 / 主机接入 / 平台助手 / 应急任务 / 报告          │
│  Agent 配置 / 安全审计 / 系统设置 / 消息通知                    │
└───────────────────────────┬─────────────────────────────────┘
                            │ HTTP / WebSocket
┌───────────────────────────▼─────────────────────────────────┐
│                    luwu-server（Go）                          │
│  Gin API · WebSocket · 登录认证 · 权限模型 · 访问审计 · 任务编排 · AI 调用池 │
│  工具注册表 · Agent 管理 · SSH 回退 · 命令审计 · 拦截审批 · 通知 · 报告        │
│  SQLite（data/irweb.db）· 内嵌前端（web/dist）                 │
└───────────────┬──────────────────────────────┬──────────────┘
                │ TLS Agent 长连接              │ SSH 直连
┌───────────────▼──────────────┐   ┌───────────▼──────────────┐
│ Luwu-Agent（Linux/macOS/Win）│   │ 目标主机 SSH 服务          │
│ 命令/终端/文件/截图/态势采集   │   │ Linux / macOS / Windows   │
└──────────────────────────────┘   └──────────────────────────┘
```

- 服务端单文件部署，前端通过 `go:embed` 内嵌，无额外静态目录依赖。
- Agent 使用 TLS 主动出站连接，默认每 2 秒心跳，断线自动重连并复用机器 ID。
- 数据默认存储在 `data/irweb.db`（SQLite），日志默认在 `logs/`。

---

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

常用参数：`--addr`、`--port`、`--download-port`、`--agent-port`（可多次指定）、`--token`、`--listen-key`、`--master-key`、`--admin-password`、`--reset-admin-password`、`--session-ttl`、`--audit-retention`、`--python-path`、`--heartbeat`、`--offline-timeout`、`--data-dir`、`--cert`、`--key`、`--logdir`。

```bash
./luwu-server --addr 0.0.0.0 --port 18843 --agent-port 18844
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
  download_port: 0        # Web 仅监听本机时启用，0 = Web 端口+2
  agent_port: 18844
  agent_ports: [18844]
  conn_key: ""
  listen_key: ""
  master_key: ""
  python_path: python3
  heartbeat: 2
  offline_timeout: 150
  data_dir: ""
  log_dir: ""
  local_terminal: false
  admin_password: ""      # 首次启动且无用户时的 luwuadmin 密码，留空默认 Luwu@123
  session_ttl_hours: 1    # 登录态有效期，剩余不足 5 分钟且有请求时自动续期
  trusted_proxies: []     # 可信反向代理 IP / CIDR；例如 X-Forwarded-For-aabbccc
  audit_retention_days: 365
```

| 字段 | 说明 |
|------|------|
| `addr` / `port` | Web 监听地址与端口；网卡不可用时自动回退 `0.0.0.0` |
| `download_port` | Agent 下载分发端口；Web 仅监听本机时启用，`0` 表示 Web 端口 +2 |
| `agent_ports` | Agent 监听端口，可同时监听多个 |
| `conn_key` / `listen_key` / `master_key` | 连接密钥 / 流量密钥 / 凭据主密钥，留空首次生成 |
| `heartbeat` / `offline_timeout` | 心跳间隔与离线判定阈值（秒） |
| `data_dir` / `log_dir` | 数据 / 日志目录，留空使用程序目录 |
| `local_terminal` | 是否允许 Web 打开服务端本机终端，默认关闭，需重启 |
| `admin_password` | 首次启动（无任何用户）时的管理员密码 |
| `session_ttl_hours` | 登录态有效期（小时），默认 1 |
| `trusted_proxies` | 可信反向代理 IP / CIDR； |
| `audit_retention_days` | 访问审计保留天数 |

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

通过 Nginx / Caddy 暴露时请同时转发 WebSocket（`/ws/`）并启用 HTTPS；

登录令牌通过 `luwu-token` 头（下载与 WebSocket 走 `?token=`）传递，明文 HTTP 下凭据与令牌可能被截获，代理日志也不应记录查询串。

---

## 初始化、升级与日志

### 干净初始化版

发布包 `Luwu-Edition-v0.2` 只包含内置数据：

- 内置 Agent 8、内置提示词 8、技能包 9、默认拦截规则 24、默认主机分组 1、预置工具链工具 4、更新日志 6。
- 任务、主机、凭据、模型、命令 / 工具日志、审批、通知通道、助手对话、Token 用量、MCP 服务均为 0。
- 不含任何密钥与 TLS 证书：`conn_key` / `listen_key` / `master_key` 与 `conf/server.crt` / `server.key` 均由首次启动随机生成，各部署实例互不相同。

模型池为空，首次使用请先在「Agent 配置 → 模型池」添加模型。初始库不含登录用户，首次启动会按 `admin_password` 创建管理员并补齐内置账号。

### 升级

1. 停止服务端；
2. 备份 `data/irweb.db`、`conf/config.yaml`、`conf/server.crt`、`conf/server.key`；
3. 替换服务端二进制与 Agent 安装包；
4. 启动服务端，数据库自动迁移；
5. 目标机重新下发 Agent 并重启（密钥未变则原命令可复用）。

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
- 凭据由 `master_key` 加密，更换主密钥会导致旧凭据无法解密，请先备份 `conf/`。
- 修改连接 / 流量密钥后，所有 Agent 必须使用新密钥重启。
- 定期检查「访问审计」中的登录失败、越权拒绝与可疑 IP；审计默认保留 365 天。
- 平台默认只读排查；终止进程、隔离主机、修改配置等动作需人工确认。
- 建议为 Agent 使用独立低权限账号，并结合拦截规则与审批中心限制高危命令。
- 定期备份 `data/irweb.db` 与 `conf/`，升级前验证备份可恢复。

---

## 常见问题

**Q：Agent 一直连不上服务端？**  
检查目标机到 `18844` 的连通性、防火墙、`conn_key` 与 `listen_key` 是否一致，以及 `--tls-pin` 是否固定错误。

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

**Q：RDP、VNC无法正向连接？**
正在研发中，目前用最常见的SSH。 

---

## 版本说明

### Edition v0.2

- 任务编排稳定性提升：规划异常时自动回退基线排查方向，避免空报告。
- 服务重启后支持中断任务自动续跑，继承已有图谱、意图与证据。
- 部分主机离线时自动收敛到在线主机，减少无效执行。
- 修复待办生成、PowerShell 双层包装、Win7 日志采集、服务模糊查询与进程退出噪声等执行链路问题。
- 主机接入收敛为单条稳定 cmd 命令，Windows 8+ / 10+ / 2012+ 与 Windows 7 / Server 2008 R2 通用。
- 优化发现与证据关联、报告关键结论校验、任务分组、会话时间与任务页布局。

### Edition v0.1

- 发布 Edition v0.1 基线，当前与历史代码统一归入 Edition；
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

- 品牌统一为「陆吾」，盾形 + 脉冲折线图标跟随主题色。
- 新增安全态势监控与 4 个专项 Agent；历史登录时区换算；
- 模型配置移出 `config.yaml`，统一存入数据库。

完整历史见控制台「系统设置 → 更新日志」。