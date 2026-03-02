# Distributed AI Agent Architecture via OpenClaw + Discord

## Overview

A distributed AI coding agent system built on **OpenClaw Gateway** and **Discord**, enabling parallel multi-project development with autonomous task management. The architecture follows a **Leader-Worker** pattern: one Orchestrator agent dispatches and monitors tasks across multiple Worker agents, each operating in isolated Discord channels with persistent Claude Code sessions.

```
┌─────────────────────────────────────────────────────────────┐
│                     Discord Server                           │
│                                                              │
│  #orchestrator          #project-a       #project-b          │
│  ┌──────────┐          ┌──────────┐     ┌──────────┐        │
│  │ Leader   │ dispatch │ Worker   │     │ Worker   │        │
│  │ Agent    │─────────▶│ Agent    │     │ Agent    │        │
│  │ (Plan &  │ dispatch │ (Code &  │     │ (Code &  │        │
│  │  Route)  │────────▶ │  Execute)│     │  Execute)│        │
│  └────▲─────┘          └──────────┘     └──────────┘        │
│       │                                                      │
│       │ status / commands                                    │
│  ┌────┴─────┐                                                │
│  │  Human   │          #project-c       #general             │
│  │  (You)   │         ┌──────────┐     ┌──────────┐         │
│  └──────────┘         │ Worker   │     │ Worker   │         │
│                       │ Agent    │     │ Agent    │         │
│                       └──────────┘     └──────────┘         │
└─────────────────────────────────────────────────────────────┘
                            │
                    ┌───────┴───────┐
                    │  OpenClaw     │
                    │  Gateway      │
                    │  (Mac Mini)   │
                    │               │
                    │  claude -p ×N │
                    │  (parallel)   │
                    └───────────────┘
```

## Core Components

### 1. OpenClaw Gateway

The central hub running on a dedicated Mac Mini (or any always-on machine), managing:

- **Discord Bot** — Single bot identity connecting to all channels
- **Telegram Bot** — Optional secondary interface (same agent pool)
- **CLI Backend** — Spawns `claude -p` processes with persistent sessions
- **Routing** — Maps channels → agents via binding rules
- **Concurrency** — `serialize: false`, `maxConcurrent: 4` for parallel execution

### 2. Leader Agent (Orchestrator)

A dedicated agent bound to a single `#orchestrator` channel with specialized instructions:

| Attribute | Detail |
|-----------|--------|
| **Role** | Task decomposition, dispatch, status tracking |
| **Channel** | `#orchestrator` (exclusive) |
| **Model** | Claude Opus (highest capability) |
| **Workspace** | Separate workspace with SOUL.md containing dispatch logic |
| **Tools** | `openclaw agent --deliver` for cross-channel dispatch |

**Leader capabilities:**
- Breaks down complex requests into parallelizable subtasks
- Dispatches tasks to specific project channels
- Monitors worker status via fleet status scripts
- Maintains a task registry (JSON-based)
- Reports dashboard summaries on demand

### 3. Worker Agents (Executors)

Worker agents occupy all other channels, each with its own persistent Claude Code session:

| Attribute | Detail |
|-----------|--------|
| **Role** | Code execution, file editing, testing |
| **Channels** | One per project/topic (`#project-a`, `#project-b`, etc.) |
| **Model** | Claude Opus (configurable per channel) |
| **Session** | Persistent `claude -p --resume <session-id>` per channel |
| **Isolation** | Each channel = separate session history + memory |

## Architecture Details

### Channel-Agent Binding

```json
{
  "bindings": [
    { "agentId": "leader", "match": { "channel": "discord", "peer": { "kind": "channel", "id": "ORCHESTRATOR_CHANNEL_ID" } } },
    { "agentId": "main",   "match": { "channel": "telegram" } },
    { "agentId": "main",   "match": { "channel": "discord" } }
  ]
}
```

**Rule:** Leader gets the orchestrator channel exclusively. All other channels (Discord + Telegram) fall through to the main worker agent. Bindings are evaluated in order — first match wins.

### Session Isolation

Each Discord channel automatically maps to a unique session key:

```
agent:<agentId>:discord:channel:<channelId>
```

This means:
- `#project-a` has its own conversation history, memory, and context
- `#project-b` is completely independent
- Compaction, context window, and Claude memory are per-channel
- You can bind an existing local Claude Code session to any channel

### Task Dispatch Flow

```
Human → #orchestrator: "Build feature X for project A and fix bug Y in project B"
    │
    ▼
Leader (Green-JZ) analyzes and decomposes:
    ├── Task 1: "Build feature X" → dispatch to #project-a
    ├── Task 2: "Fix bug Y" → dispatch to #project-b
    └── Registers tasks in tasks.json
    │
    ▼
Workers execute in parallel (separate claude -p processes):
    #project-a: claude -p --resume session-a "Build feature X..."
    #project-b: claude -p --resume session-b "Fix bug Y..."
    │
    ▼
Workers signal completion → Leader reports status
```

Dispatch command:
```bash
openclaw agent --message "TASK_PROMPT" \
  --channel discord --to CHANNEL_ID \
  --agent main --deliver
```

### OAuth Token Management

Claude Code uses OAuth tokens that expire every **8 hours**. The system includes automated token refresh:

```
LaunchAgent (every 2 hours)
    → refresh-token.py
        → POST console.anthropic.com/v1/oauth/token
        → Save new refresh token to file
        → Update openclaw.json with new access token
        → Gateway hot-reloads config automatically (no restart needed)
```

**Key design decisions:**
- Refresh token stored in a file (not keychain — inaccessible from launchd)
- Script uses `curl` (not Python urllib — Cloudflare blocks it)
- 3 retries with 30s delay on failure
- Gateway config hot-reload (hybrid mode) picks up changes without restart

**Alternative (recommended):** Use a wrapper script as the CLI backend command that refreshes the token before every `claude -p` invocation. This eliminates any window where the token could be stale:

```bash
# claude-wrapper.sh (set as cliBackends command)
# 1. Check token cache (< 5 min old → use cached)
# 2. If stale → curl refresh → cache new token
# 3. exec claude "$@" with fresh token
```

### Fleet Status Monitoring

A custom `/agents_status` Discord slash command (registered as an OpenClaw skill) provides a real-time dashboard:

```
🏢 Agent Fleet Status
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🤖 Agents
  leader    opus    orchestrator workspace
  main      opus    default workspace

📡 Channels & Sessions
  #orchestrator   leader   active    2m ago
  #project-a      main     active    5m ago
  #project-b      main     idle      1h ago
  #general        main     idle      —

📋 Tasks
  task-001  #project-a   Feature X    ✅ done
  task-002  #project-b   Bug fix Y    🔄 running

📊 Summary
  Agents: 2 | Channels: 4 | Active: 2
  Tasks: 1 running | 1 completed
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Setup Guide

### Prerequisites

- A Mac (Mini recommended) or Linux server, always-on
- Claude Code CLI installed (`npm install -g @anthropic-ai/claude-code`)
- OpenClaw installed (`npm install -g openclaw`)
- A Discord bot (created via Discord Developer Portal)
- Claude subscription or API key

### Step 1: Create Discord Bot

1. Go to [Discord Developer Portal](https://discord.com/developers/applications)
2. Create application → Bot → Copy token
3. Enable **Message Content Intent** under Bot settings
4. Invite bot to your server with admin permissions

### Step 2: Configure OpenClaw

```bash
# Discord channel
openclaw config set channels.discord.enabled true
openclaw config set channels.discord.token '"BOT_TOKEN"' --json
openclaw config set channels.discord.guilds '{"GUILD_ID":{"requireMention":false,"users":["YOUR_USER_ID"]}}' --json

# CLI Backend with wrapper for auto-refresh
openclaw config set agents.defaults.cliBackends.claude-cli.command '"/path/to/claude-wrapper.sh"'
openclaw config set agents.defaults.cliBackends.claude-cli.serialize false --json
openclaw config set agents.defaults.cliBackends.claude-cli.maxConcurrent 4 --json

# SSL fix (if needed on macOS)
openclaw config set agents.defaults.cliBackends.claude-cli.env.NODE_EXTRA_CA_CERTS '"/path/to/certs.pem"'
```

### Step 3: Create Leader Agent

```bash
# Add leader agent
openclaw agents add leader --workspace workspace-leader --model claude-cli/opus

# Create workspace files
mkdir -p ~/.openclaw/workspace-leader
# Write IDENTITY.md, SOUL.md, USER.md with orchestration instructions
```

### Step 4: Set Up Bindings

```bash
openclaw config set bindings '[
  {"agentId":"leader","match":{"channel":"discord","peer":{"kind":"channel","id":"ORCHESTRATOR_CHANNEL_ID"}}},
  {"agentId":"main","match":{"channel":"telegram"}},
  {"agentId":"main","match":{"channel":"discord"}}
]' --json
```

### Step 5: Token Auto-Refresh

```bash
# Save initial refresh token
echo '{"refreshToken":"sk-ant-ort01-..."}' > ~/.openclaw/refresh-token.json
chmod 600 ~/.openclaw/refresh-token.json

# Install LaunchAgent (macOS) or cron job (Linux)
# Runs every 2 hours, refreshes OAuth token, updates config
```

### Step 6: Create Discord Channels

Create channels in your Discord server matching your projects:
- `#orchestrator` — Leader agent only
- `#project-a`, `#project-b`, etc. — One per project
- `#general` — Ad-hoc tasks

### Step 7: Start Gateway

```bash
openclaw gateway run
# Or install as a service:
openclaw gateway install
```

## Key Design Principles

1. **Channel = Context Boundary** — Each Discord channel is an isolated Claude session with its own history, memory, and tools
2. **Leader Delegates, Never Executes** — The orchestrator only plans and dispatches; it never writes code directly
3. **Parallel by Default** — `serialize: false` allows multiple channels to run `claude -p` simultaneously
4. **Session Persistence** — `claude -p --resume` means every channel picks up where it left off
5. **Config Hot Reload** — Token refresh and config changes apply without gateway restart
6. **Token Resilience** — Wrapper script ensures every CLI invocation has a valid token

## Scaling Considerations

| Factor | Current | Scalable To |
|--------|---------|-------------|
| Concurrent agents | 4 | Limited by RAM (~4GB per claude process) |
| Discord channels | ~10 | Unlimited (Discord limit: 500/server) |
| Projects | ~5 active | Limited by concurrent agents |
| Leader agents | 1 | Multiple (one per domain/team) |
| Gateway instances | 1 Mac Mini | Multiple machines via federation |

## Troubleshooting

| Issue | Solution |
|-------|----------|
| 401 Token expired | Run `python3 ~/.openclaw/refresh-claude-token.py` manually |
| Refresh token invalid | Run `claude auth login` in GUI Terminal, extract new refresh token |
| CLI failed (intermittent) | Normal under heavy load; messages auto-queue and retry |
| File send failed | Files must be in `~/.openclaw/media/` (security restriction) |
| SSL errors | Set `NODE_EXTRA_CA_CERTS` pointing to CA cert bundle |
| Bot not responding | Check `openclaw health`, verify Discord token and intents |

---

*Built with [OpenClaw](https://openclaw.ai) + [Claude Code](https://claude.ai/claude-code)*
