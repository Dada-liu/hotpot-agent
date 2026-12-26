<p align="center">
  <img src="public/logo.png" alt="hotpot-agent logo" width="160" />
</p>

<h1 align="center">hotpot-agent</h1>

<p align="center">
  <a href="README.md">中文</a> | English
</p>

hotpot-agent is an open-source coding agent built with Node.js and TypeScript. It completes software development tasks through three-tier agent orchestration (main → worker → task), layered model routing, plan approval and tool calls, aiming for lower cost and better results. It ships both a CLI and a web UI; sessions are persisted as a JSONL log that can be recovered and audited, with support for multiple workspaces, parallel tasks, three permission presets, context compaction, MCP / Skills / Hooks, and SWE-bench evaluation.

## Installation

Requires Node.js >= 22.

```bash
npm install -g hotpot-agent
```

The npm package is named `hotpot-agent`; the installed command is `hotpot`.

## Quick Start

### 1. Configure models

Create the user-level config file `~/.hotpot/settings.json` with all three model tiers:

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

- `apiKey` can be a literal value or `"$ENV_VAR"` referencing an environment variable (recommended).
- Protocol selection for catalog models is automatic: `anthropic` uses anthropic-messages, everything else uses openai-completions.
- `baseUrl` is optional and defaults to each provider's official endpoint (OpenAI family defaults to `https://api.openai.com/v1`); third-party endpoints such as DeepSeek / Moonshot must be set explicitly.
- The three tiers drive layered routing: expensive models only handle complex tasks, simple tasks are downgraded automatically (see "Three-tier Agent Orchestration").

### 2. Chat in the terminal

```bash
hotpot chat
```

Enter a task, for example: "find all .ts files in the current directory, count their lines and write the result to report.txt". The agent works autonomously through multiple tool calls: simple tasks are dispatched immediately in the first turn; complex tasks first produce a plan for your approval (`y` approve, `n` reject, any other non-empty line adds a note and revises). The terminal streams the events: `[tool] ...` tool calls, `[spawn] worker-1 (tier=low): ...` a spawned sub-agent, `[plan] drafted/approved/denied` plan approval status.

- `/exit` quits; Ctrl-C interrupts the current turn (the process stays alive).
- High-risk commands and overwrites ask for `y/n` approval, default `n`.

### 3. Open the web UI

```bash
hotpot web
```

Listens on `http://127.0.0.1:4573` by default, generates an API token at startup, and opens a `?token=` URL once ready. The web UI shares the same config and the same session store with the CLI, so both ends can observe the same session at the same time.

## Usage

### Configuration

Configuration has two layers: **user level** and **project level**. Credentials and permissions are read only from the user level; project-level config can never rewrite credentials, permissions, or outbound destinations.

The user-level file is `~/.hotpot/settings.json` (`HOTPOT_HOME` overrides the `~/.hotpot` root). Everything except `models` is optional:

| Field | Default | Description |
|-------|---------|-------------|
| `models` | required | Three model tiers `high` / `medium` / `low`, each with `provider`, `model`, `apiKey`, optional `baseUrl` |
| `mainAgentTier` | `high` | Model tier used by the main agent |
| `maxParallelTasks` | `10` | Maximum number of tasks a worker may run in parallel |
| `planMaxRevisions` | `3` | Maximum revision rounds after a plan is annotated |
| `permission.mode` | `ask-on-dangerous` | Permission preset: `readonly` / `ask-on-dangerous` / `full` (see "Permissions and Approvals") |
| `features` | see table | Feature switches (strictly validated; unknown keys fail fast) |
| `compaction` | see below | Context compaction: `triggerRatio` (default `0.8`), `keepRecentTokens` (default `20000`) |
| `vector` | none | Embedding config for semantic code search (used when `features.vector` is on) |
| `hooks` / `mcpServers` / `webSearch` / `skillsDirs` / `promptsDirs` | none | Extension config, see below |
| `telemetry` | on | Anonymous telemetry: `enabled`, `endpoint`, `token`, `flushIntervalMs` |

Feature switches `features`:

| Switch | Default | Controls |
|--------|---------|----------|
| `todo` | on | Task-list tool |
| `hooks` | on | Lifecycle hooks (Claude Code format) |
| `skills` | on | `SKILL.md` skill discovery |
| `promptTemplates` | on | `/` command prompt templates |
| `webSearch` / `webFetch` | on | Web search and page fetch tools |
| `mcp` | on | MCP server integration (with `mcpServers`) |
| `compaction` | on | Automatic context compaction |
| `memory` | off | User memory (`~/.hotpot/MEMORY.md`) |
| `vector` | off | Code vector retrieval (`code_search`) |

Project-level config: put `.hotpot/settings.json` in the current working directory or any parent directory. Only `mainAgentTier`, `maxParallelTasks` and `planMaxRevisions` can be overridden; project-level `models`, `permission`, `features`, `vector`, `telemetry` and other fields are ignored, so a malicious repository cannot elevate permissions or redirect credentials and outbound traffic.

Environment variables:

| Variable | Purpose |
|----------|---------|
| `HOTPOT_HOME` | Overrides the `~/.hotpot` root (sessions, config, vector store, telemetry install ID all live under it) |
| `HOTPOT_PORT` | `hotpot web` listen port, default `4573` |
| `HOTPOT_API_TOKEN` | Fixed API token for `hotpot web` (random per start by default) |
| `HOTPOT_WEB_DIST` / `HOTPOT_PUBLIC_DIR` | Override the web static asset directories |
| `HOTPOT_TELEMETRY_ENDPOINT` | Fallback when settings has no non-empty endpoint; an empty string masks the built-in endpoint and disables telemetry |

The web settings dialog reads and writes the same user-level config and covers every user-level field (models, permission, features, hooks, MCP, etc.). apiKey and other sensitive fields are shown masked; saving them unchanged preserves the real keys on disk.

### CLI

```bash
hotpot                                   # start terminal chat
hotpot chat [--session <path>] [--tier high|medium|low]
hotpot web [--port <n>] [--host <addr>] [--no-open]
hotpot --version
hotpot --help
```

- `--session`: resume a historical session (JSONL file under `~/.hotpot/sessions/`) and append to it.
- `--tier`: tier for the main agent; defaults to `settings.mainAgentTier`, then `high`.
- `--port` / `--host` / `--no-open`: listen address and whether to open the browser for `hotpot web`.

Interaction:

- `/exit` quits; Ctrl-C aborts the current turn (and cancels the steer / queue queues) without exiting the process.
- Tool approval: high-risk commands and overwrites ask `y/n`, default `n` (fail-closed).
- Plan approval: `y` approve, `n` reject, any other non-empty line is a note that enters the revision loop (at most `planMaxRevisions` rounds), empty line or EOF counts as reject. Nothing is modified before approval.
- Input starting with `/` is matched against prompt templates first: templates are scanned from `settings.promptsDirs`, `~/.hotpot/prompts` and `<cwd>/.hotpot/prompts`; a hit expands (`$ARGUMENTS` and `$1..$9` placeholders), a miss lists the available templates.

### Web UI

`hotpot web` starts a local web service in one command: default listen address `http://127.0.0.1:4573`, a random API token per start, and the browser opens a `?token=` URL; the token is moved into session storage and removed from the address bar. For manual access, use the full URL printed in the terminal. The service layer is REST + SSE: on reconnect, missed events are replayed from the JSONL log by the session's monotonic `seq`, with no gaps and no reordering. Deleting a running session returns 409; archiving waits for the turn to be fully persisted before detaching, and the session can be reopened at any time.

Three-column layout:

- **Left**: sessions grouped by workspace, newest-modified first; create, rename, archive, delete and drag-reorder sessions. Workspaces are first-class (registry in `~/.hotpot/workspaces.json`), and adding a workspace goes through the native system directory picker.
- **Middle**: the conversation stream. Assistant messages stream live, tool calls render as cards, plans render as cards and are approved in place. Sends made while a turn is running go to the next-turn queue by default (a QueueBar pinned above the input; click an item to steer it into the current turn, ✕ to remove).
- **Right**: agent status panel — worker / task tree, running status, steer / queue queues and usage. Clicking a local path in the conversation opens a closable tab in the right panel: files preview text or images, folders show a directory browser; access is limited to the session cwd and the uploads directory.

The composer supports `/` builtin commands (`/help`, `/permission`) and prompt templates, ➕ text attachments, and `@` workspace file mentions (the main agent reads them on demand). The three permission presets can be switched live in the composer and persist. CLI and web interoperate: the JSONL log on disk is the single source of truth, so sessions created in the CLI open in the web UI and vice versa, and an approval made on either side is visible on the other.

### Permissions and Approvals

`permission.mode` applies to the worker / task tool chain:

| Value | Behavior |
|-------|----------|
| `readonly` | read-class tools run automatically; every other worker tool asks for approval |
| `ask-on-dangerous` (default) | Only high-risk commands and overwrites ask `y/n`, default `n` |
| `full` | Everything runs automatically (use with care) |

The main agent only has read-only tools (`read` plus orchestration meta-tools); file modifications and command execution happen in workers / tasks. Every approval's asked / decided and every plan's drafted / approved / denied is recorded in the session log for audit.

### Context and Optional Capabilities

- **Automatic context compaction**: on by default. Before a request, when the estimated token count exceeds `(contextWindow - maxTokens) * triggerRatio`, a summary is triggered; the compaction point is persisted as a `compaction` event and, on resume, the summary is injected while older events are skipped. `compaction.triggerRatio` (default `0.8`, range `(0,1]`) and `compaction.keepRecentTokens` (default `20000`) are user-level only. Set `features.compaction: false` to disable.
- **User memory**: off by default. With `"features": { "memory": true }`, main / worker agents can use `memory_save` to append stable preferences or facts to `~/.hotpot/MEMORY.md` (human-editable Markdown); tasks are read-only. Only the latest bounded summary is injected per turn. Do not store secrets, credentials, or temporary task state; telemetry reports only the flag and counts, never memory content.
- **MCP / Skills / Hooks**: connects stdio or streamable HTTP servers from `settings.mcpServers`, bridging tools as `mcp__<server>__<tool>`; recursively scans `<home>/skills`, `<cwd>/.hotpot/skills` and `skillsDirs` for `SKILL.md` and injects the manifest progressively; `settings.hooks` follows the Claude Code format with `SessionStart` / `PreToolUse` / `PostToolUse` / `Stop` (mapped to turn_end).
- **Web tools**: `web_search` (DuckDuckGo backend by default, switchable to a custom JSON endpoint) and `web_fetch` (http/https only, 30s timeout, 512KB limit).

#### Optional: Semantic Code Search

Code vector retrieval is off by default. To enable `code_search` for main / worker / task, add both settings to the user-level `~/.hotpot/settings.json`:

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

Assembly and startup never scan files or touch the network. Only an actual `code_search` call incrementally scans the current workspace and POSTs chunks awaiting indexing plus the query text to the configured OpenAI-compatible embedding endpoint (`apiKey` may be omitted for local servers like Ollama / vLLM). By default `.git`, `node_modules`, `dist`, `build`, `.hotpot`, symlinks, binary files and files over 512KB are ignored; only common source extensions are indexed, and `.env*`, private keys, credential/token files, and YAML/JSON deployment config are never embedded. The local index lives at `~/.hotpot/memory/vectors/<sha256(cwd)>.jsonl`; the web UI shows progress during the first index build, and after an interruption already-persisted files are skipped by hash. The feature never reads or writes `MEMORY.md` and is unrelated to user memory. See [packages/memory/README.md](packages/memory/README.md).

#### Anonymous Telemetry

On by default; it only reports session and turn metadata (outcome, duration, token counts, tool names and durations, redacted error codes, etc.). Prompts, replies, tool inputs/outputs, file contents, paths, commands and repository names are never reported, and reporting failures never affect the main flow. Disable with `"telemetry": { "enabled": false }`. See [website/docs/advanced/telemetry.md](website/docs/advanced/telemetry.md) (Chinese) for the event allowlist and data boundaries.

## Architecture

### Layered Overview

```
┌────────────────────────────────────────────────────────────────────────────────────┐
│[Access Layer]                                                                      │
│  packages/web     React SPA: sessions / chat stream / agent panel                  │
│  packages/cli     line-based interactive entry                                     │
├────────────────────────────────────────────────────────────────────────────────────┤
│[Service Layer]                                                                     │
│  packages/server  REST + SSE (sessions, log replay, static hosting)                │
├────────────────────────────────────────────────────────────────────────────────────┤
│[Orchestration Layer]                                                               │
│  packages/orchestrator                                                             │
│    three-tier agents: main routes difficulty -> worker runs/splits                 │
│    -> task executes atomic tasks; plan review; steer/queue queues                  │
├────────────────────────────────────────────────────────────────────────────────────┤
│[Core Layer]                                                                        │
│  packages/core                                                                     │
│    turn/step two-level loop, tool three-face separation, approvals                 │
│    session JSONL event log as the single source of truth                           │
├────────────────────────────────────────────────────────────────────────────────────┤
│[Adapter Layer]                                                                     │
│  packages/ai                                                                       │
│    api x provider protocol adaptation                                              │
│    (anthropic-messages / openai-completions)                                       │
│    SSE streaming, model catalog, usage accounting                                  │
└────────────────────────────────────────────────────────────────────────────────────┘
```

Dependencies flow strictly top-down (`server → orchestrator → core → ai`; `cli` and `server` are both entry points above orchestrator, and `web` imports no workspace packages — its build output is served by server). Reverse dependencies are forbidden. Side packages and companions:

- `packages/telemetry` (`cli`/`server` → `telemetry` → `core`): anonymous metrics only, off the agent main path.
- `packages/memory`: standalone code-retrieval infrastructure (embedding client + local JSONL vector store), instantiated by cli / server at assembly time; never reads or writes `MEMORY.md`.
- `packages/hotpot-agent`: the only npm distribution package; tsup bundles workspace sources into a single-file CLI and ships the web assets.
- `benchmarks/` (root-level, sibling of `packages/`): benchmark runner that reuses core / orchestrator / telemetry for batch runs; not referenced by cli / server and not shipped in the tool artifact.

### Three-tier Agent Orchestration

| Tier | Responsibility | Model tier |
|------|----------------|------------|
| main | Conversation entry; rates difficulty from the first-turn prompt and routes; produces a plan for complex tasks | `high` by default (`mainAgentTier` configurable) |
| worker | Takes a task, runs tools, may split off parallel tasks; summarizes results back to main | Routed by task difficulty |
| task | Atomic task; inherits its worker's tier | Inherits worker |

- **Difficulty routing**: there is no separate routing tool; main decides in the first-turn prompt — trivial answers directly, simple spawns a worker in the first turn, complex drafts a plan and waits for approval.
- **Plan first, execute after approval**: no file changes before approval; user notes enter a revision loop (at most `planMaxRevisions`, default 3).
- **Parallel split**: a worker uses `spawn_tasks` to split work across parallel tasks (up to `maxParallelTasks`, default 10); failed tasks are aggregated and reported back, so a worker decides whether to retry or escalate — nothing is silently dropped.
- **steer / queue dual queues**: steer (next-step) injects into model history at the top of the current turn's next step, for mid-turn correction; queue (next-turn) goes into the next turn and is replayed in order as new user messages once the current turn ends. Ctrl-C aborts both the current turn and queue consumption.
- **Context isolation and accounting**: worker / task contexts are isolated from main and only summaries come back, so long tasks cannot blow up main's context window; usage is tracked by `agentId + tier`, and telemetry folds the whole agent tree at turn end.

### The Session Log Is the Single Source of Truth

Sessions are append-only JSONL event logs stored under `~/.hotpot/sessions/`, one file per session. **Model history is not in-memory state; it is derived from the log by `deriveMessages()`** — each step folds the log into the message list the model needs. This gives three properties for free:

- **Recoverable**: after the process is killed, `hotpot chat --session <session file>` rebuilds main's history and continues the conversation.
- **Auditable**: approval asked / decided, every plan phase, steer injection and consumption, tool calls and results are all persisted as events.
- **Measurable**: every LLM call's usage and every tool's duration and result are in the log; token stats and telemetry fold the same log, with no second ledger.

After context compaction, each agent applies only the latest valid `compaction` checkpoint: the summary is injected as one user message and events before the checkpoint are skipped. Every new event type must be added to the JSONL v1 spec so the log can always rebuild the full context.

### Data Flow of One User Message

```
cli / web
  → runMainTurn (first-turn prompt difficulty routing)
  → worker / task inline-runs core runTurn
  → each step's history is derived by deriveMessages from the session log
  → ai.streamChat (streaming + tool calling)
  → tool batches execute through the approval waterfall
  → events are appended to JSONL and streamed back to cli / web
```

### Packages and Responsibilities

| Package | Responsibility |
|---------|----------------|
| `packages/ai` | LLM protocol adaptation: api × provider (anthropic-messages / openai-completions), SSE parsing, model catalog, usage accounting |
| `packages/core` | turn / step loop, append-only JSONL event log with `deriveMessages`, system prompt section registry, tool framework and approval waterfall, config loading |
| `packages/orchestrator` | Three-tier orchestration (main / worker / task), difficulty routing by tier, plan approval flow, steer / queue dual queues, MCP integration |
| `packages/server` | REST + SSE: session management, approval bridge, JSONL tailer replay on reconnect, static hosting |
| `packages/web` | React SPA: three-column UI, streaming chat, tool cards, plan review, queues and usage panel |
| `packages/cli` | Line-based interactive entry: argument parsing, terminal rendering, approval interaction |
| `packages/hotpot-agent` | npm distribution package: `hotpot` command + web assets |
| `packages/telemetry` | Anonymous telemetry client: event allowlist, redaction, batched reporting |
| `packages/memory` | Code retrieval: embedding client, local JSONL vector store, incremental index and the `code_search` tool |
| `benchmarks/` | Benchmark runner: official SWE-bench evaluation, custom tasks, capability scenarios, failure dashboard and experiment ledger (see [benchmarks/README.md](benchmarks/README.md)) |

## Further Reading

- Website docs source: [website/docs](website/docs) (Chinese; guides: quick start / CLI / web / configuration; advanced: architecture / orchestration / session log / telemetry / benchmarks)
- Design and implementation details per package: `packages/*/README.md`
- Product requirements: [docs/PRD.md](docs/PRD.md) (Chinese)