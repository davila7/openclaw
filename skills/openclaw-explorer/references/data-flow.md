# OpenClaw Data Flow

Understanding how data flows through the OpenClaw system.

## Table of Contents

1. [Message Flow: Channel to Agent](#message-flow-channel-to-agent)
2. [Agent Response Flow](#agent-response-flow)
3. [Gateway Communication](#gateway-communication)
4. [CLI Command Flow](#cli-command-flow)
5. [Configuration Flow](#configuration-flow)

---

## Message Flow: Channel to Agent

When a user sends a message via a channel (Telegram, Discord, etc.):

```
┌─────────────────────────────────────────────────────────────────┐
│ 1. CHANNEL RECEIVES MESSAGE                                     │
│    src/{telegram,discord,slack}/handler.ts                      │
│    • Platform webhook/polling receives raw message              │
│    • Validates sender against allowlist                         │
│    • Checks mention-gating and command-gating                   │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│ 2. MESSAGE NORMALIZATION                                        │
│    src/channels/plugins/normalization/                          │
│    • Converts platform-specific format to unified format        │
│    • Extracts attachments, mentions, replies                    │
│    • Resolves user identities                                   │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│ 3. GATEWAY ROUTING                                              │
│    src/gateway/server-methods/chat/                             │
│    • Message enters gateway via WebSocket                       │
│    • Routed to appropriate agent session                        │
│    • Queued if agent is busy                                    │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│ 4. AGENT PROCESSING                                             │
│    src/agents/                                                  │
│    • Context built (history, memory, system prompt)             │
│    • Model selected (model-catalog.ts, model-fallback.ts)       │
│    • Request sent to AI provider                                │
│    • Tools executed as needed (bash-tools.ts, etc.)             │
└─────────────────────────────────────────────────────────────────┘
```

### Key Files in Message Flow

```bash
# Channel handlers
src/telegram/handler.ts
src/discord/handler.ts
src/slack/handler.ts

# Message normalization
src/channels/plugins/normalization/

# Gateway routing
src/gateway/server-methods/chat/receive.ts

# Agent execution
src/agents/execute.ts
src/agents/context.ts
```

---

## Agent Response Flow

When the agent generates a response:

```
┌─────────────────────────────────────────────────────────────────┐
│ 1. AGENT GENERATES RESPONSE                                     │
│    src/agents/streaming/                                        │
│    • AI model generates tokens                                  │
│    • Streaming chunks collected                                 │
│    • Tool calls intercepted and executed                        │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│ 2. RESPONSE FORMATTING                                          │
│    src/infra/outbound/formatter.ts                              │
│    • Markdown processed                                         │
│    • Platform-specific formatting applied                       │
│    • Message split if exceeds platform limits                   │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│ 3. OUTBOUND QUEUE                                               │
│    src/infra/outbound/queue.ts                                  │
│    • Message queued for delivery                                │
│    • Rate limiting applied                                      │
│    • Priority ordering (replies > broadcasts)                   │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│ 4. CHANNEL DELIVERY                                             │
│    src/{telegram,discord,slack}/outbound.ts                     │
│    • Platform API called                                        │
│    • Retry on failure (with backoff)                            │
│    • Delivery status tracked                                    │
└─────────────────────────────────────────────────────────────────┘
```

### Key Files in Response Flow

```bash
# Response streaming
src/agents/streaming/handler.ts

# Outbound system
src/infra/outbound/queue.ts
src/infra/outbound/router.ts
src/infra/outbound/formatter.ts
src/infra/outbound/delivery.ts

# Channel-specific outbound
src/telegram/outbound.ts
src/discord/outbound.ts
```

---

## Gateway Communication

The gateway is the central hub for all client connections:

```
┌─────────────────────────────────────────────────────────────────┐
│                      GATEWAY SERVER                             │
│                   src/gateway/server.ts                         │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              WebSocket Connections                       │   │
│  │  • Mac App    • iOS App    • Web UI    • CLI             │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              │                                  │
│  ┌───────────────────────────┼──────────────────────────────┐   │
│  │         Protocol Layer    │                              │   │
│  │    src/gateway/protocol/schema/                          │   │
│  │    • Message validation (Zod)                            │   │
│  │    • Type-safe serialization                             │   │
│  └───────────────────────────┼──────────────────────────────┘   │
│                              │                                  │
│  ┌───────────────────────────┼──────────────────────────────┐   │
│  │        Server Methods     │                              │   │
│  │    src/gateway/server-methods/                           │   │
│  │    • agent/*    (agent control)                          │   │
│  │    • chat/*     (conversations)                          │   │
│  │    • channels/* (channel management)                     │   │
│  │    • cron/*     (scheduled jobs)                         │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              HTTP Compatibility                          │   │
│  │    src/gateway/openai-http.ts                            │   │
│  │    src/gateway/openresponses-http.ts                     │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### Gateway Protocol Messages

Common message types:

| Type | Direction | Purpose |
|------|-----------|---------|
| `chat.send` | Client → Gateway | Send message to agent |
| `chat.receive` | Gateway → Client | Receive agent response |
| `agent.status` | Bidirectional | Agent status updates |
| `channels.list` | Client → Gateway | List configured channels |
| `exec.request` | Gateway → Client | Request execution approval |

### Search Patterns

```bash
# Find protocol message types
grep -rn "messageType\|MessageType" src/gateway/protocol/

# Find server method handlers
grep -rn "handle\|Handler" src/gateway/server-methods/
```

---

## CLI Command Flow

When a user runs a CLI command:

```
┌─────────────────────────────────────────────────────────────────┐
│ 1. ENTRY POINT                                                  │
│    src/entry.ts                                                 │
│    • Shebang wrapper                                            │
│    • Environment normalization                                  │
│    • Spawns Node with proper env                                │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│ 2. CLI MAIN                                                     │
│    src/cli/run-main.ts                                          │
│    • Loads environment (.env, profile)                          │
│    • Builds command program                                     │
│    • Parses arguments                                           │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│ 3. COMMAND ROUTING                                              │
│    src/cli/program.ts                                           │
│    • Commander.js parses command tree                           │
│    • Routes to appropriate handler                              │
│    • Validates options                                          │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│ 4. COMMAND EXECUTION                                            │
│    src/commands/*.ts                                            │
│    • Handler receives parsed options                            │
│    • Dependencies injected (createDefaultDeps)                  │
│    • Business logic executed                                    │
│    • Output rendered to terminal                                │
└─────────────────────────────────────────────────────────────────┘
```

### Example: `openclaw agent --message "Hello"`

```
entry.ts
  └─→ run-main.ts::runCli()
        └─→ program.ts::buildProgram()
              └─→ Commander routes to 'agent' command
                    └─→ commands/agent.ts::agentCommand()
                          └─→ agents/execute.ts::executeAgent()
                                └─→ AI provider API call
                                      └─→ Response streamed to terminal
```

---

## Configuration Flow

How configuration is loaded and merged:

```
┌─────────────────────────────────────────────────────────────────┐
│                    CONFIGURATION LAYERS                         │
│                                                                 │
│  Priority (highest to lowest):                                  │
│                                                                 │
│  1. CLI Flags                                                   │
│     --model gpt-4 --verbose                                     │
│                         │                                       │
│  2. Environment Vars    │                                       │
│     OPENCLAW_MODEL=gpt-4│                                       │
│                         ▼                                       │
│  3. Config File    ┌─────────────────┐                          │
│     ~/.openclaw/   │  Config Loader  │                          │
│     config.json    │  src/config/    │                          │
│                    │  loader.ts      │                          │
│  4. Defaults       └────────┬────────┘                          │
│     src/config/             │                                   │
│     defaults.ts             ▼                                   │
│                    ┌─────────────────┐                          │
│                    │ Merged Config   │                          │
│                    │ (validated)     │                          │
│                    └─────────────────┘                          │
└─────────────────────────────────────────────────────────────────┘
```

### Config Locations

| Item | Path |
|------|------|
| Main config | `~/.openclaw/config.json` |
| Credentials | `~/.openclaw/credentials/` |
| Sessions | `~/.openclaw/sessions/` |
| Agent logs | `~/.openclaw/agents/<id>/sessions/*.jsonl` |

### Search Patterns

```bash
# Find config loading
grep -rn "loadConfig\|getConfig" src/config/

# Find env var usage
grep -rn "OPENCLAW_" src/

# Find default values
grep -rn "default:" src/config/schema.ts
```

---

## Tool Execution Flow

When an agent invokes a tool (e.g., bash):

```
┌─────────────────────────────────────────────────────────────────┐
│ 1. TOOL CALL DETECTED                                           │
│    src/agents/streaming/                                        │
│    • AI model emits tool_call in response                       │
│    • Tool name and arguments extracted                          │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│ 2. TOOL DISPATCH                                                │
│    src/agents/tools/                                            │
│    • Tool looked up in registry                                 │
│    • Arguments validated                                        │
│    • Execution approval checked (if required)                   │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│ 3. TOOL EXECUTION                                               │
│    src/agents/bash-tools.ts (for bash)                          │
│    • PTY allocated if needed                                    │
│    • Command executed                                           │
│    • Output captured (stdout, stderr)                           │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│ 4. RESULT RETURNED                                              │
│    • Tool output formatted                                      │
│    • Appended to conversation                                   │
│    • Agent continues with tool result                           │
└─────────────────────────────────────────────────────────────────┘
```

### Key Tool Files

```bash
# Core tool implementations
src/agents/bash-tools.ts      # Shell execution
src/agents/browser-tools.ts   # Playwright automation
src/agents/file-tools.ts      # File operations
src/agents/channel-tools.ts   # Messaging channel interaction

# Tool registry
src/agents/tools/registry.ts
```
