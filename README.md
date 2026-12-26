<p align="center">
  <img src="public/logo.png" alt="hotpot-agent logo" width="160" />
</p>

<h1 align="center">hotpot-agent</h1>

<p align="center">
  中文 | <a href="README.en.md">English</a>
</p>

hotpot-agent 是一个基于 Node.js 和 TypeScript 的开源代码 Agent：通过三层 agent 编排（main → worker → task）、分层模型路由、计划审批和工具调用完成软件开发任务，目标是更低的成本与更好的效果。它提供 CLI 与 Web 两种入口，会话以 JSONL 日志落盘、可恢复可审计，支持多工作区、并行任务、三档权限、上下文压缩、MCP / Skills / Hooks 与 SWE-bench 评测。

## 安装

要求 Node.js >= 22。

```bash
npm install -g hotpot-agent
```

npm 包名是 `hotpot-agent`，安装后的命令是 `hotpot`。

## 快速开始

### 1. 配置模型

创建用户级配置文件 `~/.hotpot/settings.json`，填入三档模型：

```json
{
  "models": {
    "high": { "provider": "anthropic", "model": "claude-sonnet-4-5", "apiKey": "$ANTHROPIC_API_KEY" },
    "medium": { "provider": "openai", "model": "gpt-4.1", "apiKey": "$OPENAI_API_KEY" },
    "low": {
      "provider": "deepseek",
      "model": "deepseek-chat",
      "apiKey": "$DEEPSEEK_API_KEY",
      "baseUrl": "https://api.deepseek.com/v1"
    }
  }
}
```

- `apiKey` 可以写字面值，也可以用 `"$ENV_VAR"` 引用环境变量（推荐）。
- 内置目录模型的协议按 provider 自动选择：`anthropic` 走 anthropic-messages，其余走 openai-completions。
- `baseUrl` 可省略，默认走各家官方端点（OpenAI 系默认 `https://api.openai.com/v1`）；DeepSeek / Moonshot 等第三方端点需显式填写。
- 三档模型用于分层路由：贵模型只处理复杂任务，简单任务自动降级（见「三层 Agent 编排」）。

### 2. 终端对话

```bash
hotpot chat
```

输入任务即可，例如「找出当前目录下所有 .ts 文件，统计行数写入 report.txt」。agent 会自主多步调用工具完成：简单任务首轮直接派发执行，复杂任务先产出计划等你审批（`y` 批准、`n` 拒绝、其他非空行批注修订）。终端里会看到事件流：`[tool] ...` 工具调用、`[spawn] worker-1 (tier=low): ...` 子 agent 诞生、`[plan] drafted/approved/denied` 计划审批状态。

- `/exit` 退出对话；Ctrl-C 中断当前回合（进程不退出）。
- 高危命令与覆盖写会询问 `y/n` 审批，默认 `n`。

### 3. 打开 Web 端

```bash
hotpot web
```

默认监听 `http://127.0.0.1:4573`，启动时生成 API token，就绪后自动打开带 `?token=` 的地址。Web 端与 CLI 使用同一份配置和同一份会话存储，两端可以同时打开同一会话。

## 使用

### 配置

配置分两层：**用户级**与**项目级**。凭证与权限只从用户级读取，项目级配置无法改写凭证、权限或外发目的地。

用户级配置文件为 `~/.hotpot/settings.json`（可用 `HOTPOT_HOME` 改写 `~/.hotpot` 根目录），除 `models` 外均为可选：

| 字段 | 默认 | 说明 |
|------|------|------|
| `models` | 必填 | 三档模型 `high` / `medium` / `low`，每档包含 `provider`、`model`、`apiKey`、可选 `baseUrl` |
| `mainAgentTier` | `high` | 主 agent 使用的档位 |
| `maxParallelTasks` | `10` | worker 可并行的 task 上限 |
| `planMaxRevisions` | `3` | plan 被批注后的最大修订轮数 |
| `permission.mode` | `ask-on-dangerous` | 权限档位：`readonly` / `ask-on-dangerous` / `full`（见「权限与审批」） |
| `features` | 见下表 | 功能开关（严格校验，未知键会直接报错） |
| `compaction` | 见下文 | 上下文压缩：`triggerRatio`（默认 `0.8`）、`keepRecentTokens`（默认 `20000`） |
| `vector` | 无 | 代码语义检索的 embedding 配置（开启 `features.vector` 时使用） |
| `hooks` / `mcpServers` / `webSearch` / `skillsDirs` / `promptsDirs` | 无 | 扩展能力配置，见下文 |
| `telemetry` | 开 | 匿名遥测：`enabled`、`endpoint`、`token`、`flushIntervalMs` |

功能开关 `features`：

| 开关 | 默认 | 控制 |
|------|------|------|
| `todo` | 开 | 任务清单工具 |
| `hooks` | 开 | 生命周期钩子（Claude Code 格式） |
| `skills` | 开 | `SKILL.md` 技能发现 |
| `promptTemplates` | 开 | `/` 命令 prompt 模板 |
| `webSearch` / `webFetch` | 开 | 联网搜索与网页抓取工具 |
| `mcp` | 开 | MCP server 接入（配合 `mcpServers`） |
| `compaction` | 开 | 上下文自动压缩 |
| `memory` | 关 | 用户记忆（`~/.hotpot/MEMORY.md`） |
| `vector` | 关 | 代码向量检索（`code_search`） |

项目级配置：可在当前工作目录向上任一级放置 `.hotpot/settings.json`，只能覆盖 `mainAgentTier`、`maxParallelTasks`、`planMaxRevisions` 三个非凭证字段；`models`、`permission`、`features`、`vector`、`telemetry` 等项目级同名字段会被忽略，防止恶意仓库提升权限或改写凭证与外发目的地。

环境变量：

| 变量 | 作用 |
|------|------|
| `HOTPOT_HOME` | 覆盖 `~/.hotpot` 根目录（会话、配置、向量库、遥测安装 ID 都在其下） |
| `HOTPOT_PORT` | `hotpot web` 监听端口，默认 `4573` |
| `HOTPOT_API_TOKEN` | 固定 `hotpot web` 的 API token（默认每次启动随机生成） |
| `HOTPOT_WEB_DIST` / `HOTPOT_PUBLIC_DIR` | 覆盖 Web 端静态资源目录 |
| `HOTPOT_TELEMETRY_ENDPOINT` | settings 未配置非空 endpoint 时的回退；置为空串可遮挡内置地址并关闭遥测 |

Web 端设置弹窗读写同一份用户级配置，可编辑 models、权限、功能开关、hooks、MCP 等全部字段；apiKey 等敏感字段只显示掩码，原样保存不会覆盖磁盘上的真实密钥。

### CLI

```bash
hotpot                                   # 启动终端对话
hotpot chat [--session <path>] [--tier high|medium|low]
hotpot web [--port <n>] [--host <addr>] [--no-open]
hotpot --version
hotpot --help
```

- `--session`：恢复 `~/.hotpot/sessions/` 下的历史会话（JSONL 文件），追加续聊。
- `--tier`：主 agent 档位，默认取 `settings.mainAgentTier`，再默认 `high`。
- `--port` / `--host` / `--no-open`：`hotpot web` 的监听地址与是否自动打开浏览器。

对话交互：

- `/exit` 退出；Ctrl-C 中断当前回合（同时取消 steer / queue 队列），进程不退出。
- 工具审批：高危命令与覆盖写询问 `y/n`，默认 `n`（fail-closed）。
- plan 审批：`y` 批准、`n` 拒绝、其他非空行作为批注进入修订循环（上限 `planMaxRevisions` 轮）、空行或 EOF 视为拒绝。批准前不会有任何文件改动。
- `/` 开头的输入先匹配 prompt 模板：扫描 `settings.promptsDirs`、`~/.hotpot/prompts`、`<cwd>/.hotpot/prompts`，命中即展开（支持 `$ARGUMENTS` 与 `$1..$9` 占位符），否则列出可用模板。

### Web 端

`hotpot web` 一键启动本地 Web 服务：默认监听 `http://127.0.0.1:4573`，每次启动生成 API token，浏览器打开带 `?token=` 的地址后把 token 存入会话存储并清理地址栏；手动访问时使用终端打印的完整地址。服务层是 REST + SSE：断线重连时按会话内单调 `seq` 从 JSONL 日志补发遗漏事件，不丢序、不丢事件；运行中删除会话返回 409，归档会等回合落盘后再摘除托管，可随时重新打开。

三栏界面：

- **左栏**：按工作区分组的会话列表，按最后修改时间倒序；可新建会话、重命名、归档、删除、拖拽排序。工作区是一等实体（注册表存于 `~/.hotpot/workspaces.json`），新增工作区走系统原生目录选择器。
- **中栏**：对话流。assistant 消息流式渲染，工具调用以卡片展示，plan 以卡片展示全文并就地审批。运行中发送的消息默认进入 next-turn 队列（QueueBar 固定在输入框上方，点击条目转为 steer 注入当前回合，✕ 移除）。
- **右栏**：agent 状态面板——worker / task 树、运行状态、steer / queue 队列与用量统计。点击对话里的本地路径会在右栏新开可关闭的 tab：文件预览文本或图片，文件夹展示目录浏览；访问范围限定在会话 cwd 与 uploads 目录。

composer 支持 `/` 内置指令（`/help`、`/permission`）与 prompt 模板、➕ 文本附件上传、`@` 引用工作区文件（main 会按引用读取）；权限三档可在 composer 内实时切换并持久化。与 CLI 互通：会话的唯一事实源是磁盘上的 JSONL 日志，CLI 创建的会话在 Web 端同样能打开，反之亦然；审批在任意一端完成，另一端同步可见。

### 权限与审批

权限档位 `permission.mode` 作用于 worker / task 工具链：

| 值 | 行为 |
|----|------|
| `readonly` | read 类工具自动放行，其余 worker 工具逐个经用户审批 |
| `ask-on-dangerous`（默认） | 仅高危命令与覆盖写询问 `y/n`，默认 `n` |
| `full` | 全部自动放行（谨慎使用） |

main agent 只使用只读工具（`read` + 编排元工具），文件修改与命令执行都在 worker / task 层。每次审批的 asked / decided、plan 的 drafted / approved / denied 都作为事件落盘会话日志，可审计。

### 上下文与可选能力

- **上下文自动压缩**：默认开启。正式请求前估算 token 超过 `(contextWindow - maxTokens) * triggerRatio` 时触发摘要，压缩点落盘为 `compaction` 事件，恢复时注入摘要并跳过旧历史；`compaction.triggerRatio`（默认 `0.8`，范围 `(0,1]`）与 `compaction.keepRecentTokens`（默认 `20000`）只接受用户级配置。设置 `features.compaction: false` 可关闭。
- **用户记忆**：默认关闭。设置 `"features": { "memory": true }` 后，main / worker 可用 `memory_save` 把稳定偏好或事实写入 `~/.hotpot/MEMORY.md`（可人工编辑的 Markdown），task 只读；每轮只注入最新有界摘要。不要保存密钥、凭证或临时任务状态；遥测只上报开关与次数，不上报记忆正文。
- **MCP / Skills / Hooks**：按 `settings.mcpServers` 连接 stdio 或 streamable HTTP server，工具桥接为 `mcp__<server>__<tool>`；启动时递归扫描 `<home>/skills`、`<cwd>/.hotpot/skills` 与 `skillsDirs` 下的 `SKILL.md`，清单渐进式注入提示词；`settings.hooks` 沿用 Claude Code 格式，支持 `SessionStart` / `PreToolUse` / `PostToolUse` / `Stop`（映射 turn_end）。
- **联网工具**：`web_search`（默认 DuckDuckGo 后端，可切到自定义 JSON 接口）与 `web_fetch`（仅 http/https，30 秒超时，512KB 上限）。

#### 可选：代码语义检索

代码向量检索默认关闭。要启用 main / worker / task 的 `code_search`，在用户级 `~/.hotpot/settings.json` 中同时配置：

```json
{
  "features": { "vector": true },
  "vector": {
    "embedding": {
      "model": "text-embedding-3-small",
      "baseUrl": "https://api.openai.com/v1",
      "apiKey": "$OPENAI_API_KEY"
    }
  }
}
```

装配与启动不会扫描或联网。只有实际调用 `code_search` 时才增量扫描当前工作区，并把待索引源码 chunk 与查询文本 POST 到所配 OpenAI 兼容 embedding endpoint（`apiKey` 可省略，适配 Ollama / vLLM 等本地服务）。默认忽略 `.git`、`node_modules`、`dist`、`build`、`.hotpot`、符号链接、二进制与超过 512KB 的文件；只索引常见源码扩展名，`.env*`、私钥、凭证/token 文件以及 YAML/JSON 等部署配置不进入 embedding。本地索引存于 `~/.hotpot/memory/vectors/<sha256(cwd)>.jsonl`，首次建索引在 Web 端显示进度，中断后按文件 hash 跳过已落盘部分。该能力不读取或写入 `MEMORY.md`，与用户记忆无关。详见 [packages/memory/README.md](packages/memory/README.md)。

#### 匿名遥测

默认开启，只上报会话与回合的元数据（结果、时长、token 计数、工具名与耗时、脱敏后的错误码等）；prompt、回复、工具入参输出、文件内容、路径、命令、仓库名一律不上报，上报失败也不影响主流程。设置 `"telemetry": { "enabled": false }` 可关闭。事件白名单与数据边界见 [website/docs/advanced/telemetry.md](website/docs/advanced/telemetry.md)。

## 架构

### 分层总览

```
┌───────────────────────────────────────────────────────────────────────────┐
│ 【接入层】                                                                │
│   packages/web    React SPA 三栏界面（会话列表 / 对话流 / agent 状态面板）│
│   packages/cli    行式交互入口                                            │
├───────────────────────────────────────────────────────────────────────────┤
│ 【服务层】                                                                │
│   packages/server REST + SSE 服务层（会话管理、日志补发、静态托管）       │
├───────────────────────────────────────────────────────────────────────────┤
│ 【编排层】                                                                │
│   packages/orchestrator                                                   │
│     三层 agent 编排：main 难度路由 → worker 执行/并行拆分 → task 原子任务 │
│     plan 先审后执行、steer/queue 双队列                                   │
├───────────────────────────────────────────────────────────────────────────┤
│ 【核心层】                                                                │
│   packages/core                                                           │
│     turn/step 两级循环、工具三面分离、审批 waterfall                      │
│     会话 JSONL 事件日志为唯一事实源                                       │
├───────────────────────────────────────────────────────────────────────────┤
│ 【适配层】                                                                │
│   packages/ai                                                             │
│     api×provider 二维协议适配（anthropic-messages / openai-completions）  │
│     SSE 流式解析、模型目录、用量统计                                      │
└───────────────────────────────────────────────────────────────────────────┘
```

依赖方向严格自上而下（`server → orchestrator → core → ai`；`cli` 与 `server` 同为 orchestrator 之上的入口，`web` 不引 workspace 包、构建产物由 server 托管），禁止反向依赖。旁路与配套：

- `packages/telemetry`（`cli`/`server` → `telemetry` → `core`）：只做匿名指标上报，不进入 agent 主链路。
- `packages/memory`：独立的代码检索基础设施（embedding 客户端 + 本地 JSONL 向量库），由 cli / server 在装配时直接实例化；不读写 `MEMORY.md`。
- `packages/hotpot-agent`：唯一的 npm 发布包，tsup 把 workspace 源码打成单文件 CLI 并带上 Web 产物。
- `benchmarks/`（根级目录，与 `packages/` 并列）：benchmark runner，复用 core / orchestrator / telemetry 跑批，但不被 cli / server 引用，也不进入工具产物。

### 三层 Agent 编排

| 层 | 职责 | 模型档位 |
|----|------|----------|
| main | 对话入口；首轮提示词判定难度并路由；复杂任务产出 plan | 默认 `high`（`mainAgentTier` 可调） |
| worker | 接受任务、执行工具、可拆出并行 task；结果摘要回 main | 按任务难度路由 |
| task | 原子任务，继承所属 worker 的档位 | 继承 worker |

- **难度路由**：没有独立的路由工具，main 在首轮提示词里判定——trivial 直接回答，simple 首轮派 worker 执行，complex 首轮产出计划等用户审批。
- **plan 先审后执行**：批准前没有任何文件改动；用户批注进入修订循环（上限 `planMaxRevisions`，默认 3）。
- **并行拆分**：worker 用 `spawn_tasks` 把任务拆给多个 task 并行执行（上限 `maxParallelTasks`，默认 10）；失败任务聚合上报，由 worker 决定重试或上报，不会静默丢失。
- **steer / queue 双队列**：steer（next-step）在当前回合的下一个 step 顶部注入模型历史，用于回合中纠偏；queue（next-turn）排入下一回合，当前回合结束后按序补发为新用户消息。Ctrl-C 同时 abort 当前回合与队列消费。
- **上下文隔离与记账**：worker / task 的上下文与 main 隔离，结果以摘要回传，避免长任务撑爆 main 的上下文窗口；用量按 `agentId + tier` 统计，遥测在 turn 结束时折叠整棵 agent 树。

### 会话日志即唯一事实源

会话是 append-only 的 JSONL 事件日志，存储在 `~/.hotpot/sessions/` 下，每个会话一个文件。**模型历史不是内存状态，而是由 `deriveMessages()` 从日志现算出来的**——每个 step 都把日志折叠成模型所需的消息列表。由此得到三个属性：

- **可恢复**：进程被杀后用 `hotpot chat --session <会话文件>` 重启，重建 main 历史继续对话。
- **可审计**：审批 asked / decided、plan 各阶段、steer 的注入与消费、工具调用与结果全部作为事件落盘。
- **可度量**：每次 LLM 调用的 usage、每个工具的耗时与结果都在日志里，token 统计与遥测直接从日志折叠，没有第二份账本。

上下文压缩发生后，每个 agent 只应用最新有效的 `compaction` 保留点：摘要注入为一条用户消息，保留点之前的事件被折叠跳过。新功能引入的事件类型都必须纳入 JSONL v1 规范，保证日志始终能完整重建上下文。

### 一次用户消息的数据流

```
cli / web
  → runMainTurn（首轮提示词难度路由）
  → worker / task 内联跑 core runTurn
  → 每个 step 由 deriveMessages 从会话日志转换出模型历史
  → ai.streamChat（流式 + tool calling）
  → 工具批次经审批 waterfall 执行
  → 事件 append 进 JSONL，并流回 cli / web 渲染
```

### 包与职责

| 包 | 职责 |
|----|------|
| `packages/ai` | LLM 协议适配：api × provider 二维（anthropic-messages / openai-completions）、SSE 流式解析、模型目录、用量统计 |
| `packages/core` | turn / step 两级循环、append-only JSONL 事件日志与 `deriveMessages`、系统提示词 section 注册表、工具框架与审批 waterfall、配置加载 |
| `packages/orchestrator` | 三层编排（main / worker / task）、难度评估与档位路由、plan 审批流、steer / queue 双队列、MCP 接入 |
| `packages/server` | REST + SSE：会话管理、审批桥、JSONL tailer 断线补发、静态托管 |
| `packages/web` | React SPA：三栏界面、流式对话、工具卡片、plan 审查、队列与用量面板 |
| `packages/cli` | 行式交互入口：参数解析、终端渲染、审批交互 |
| `packages/hotpot-agent` | npm 发布包：`hotpot` 命令 + Web 产物 |
| `packages/telemetry` | 匿名遥测客户端：事件白名单、脱敏、批量上报 |
| `packages/memory` | 代码检索：embedding 客户端、本地 JSONL 向量库、增量代码索引与 `code_search` 工具 |
| `benchmarks/` | benchmark runner：SWE-bench 官方评测、自建题、能力场景、失败看板与实验台账（见 [benchmarks/README.md](benchmarks/README.md)） |

## 延伸阅读

- 官网文档源：[website/docs](website/docs)（指南：快速开始 / CLI / Web / 配置；深入：总体架构 / 三层编排 / 会话日志 / 遥测 / Benchmark）
- 各包设计与实现细节：`packages/*/README.md`
- 产品需求：[docs/PRD.md](docs/PRD.md)