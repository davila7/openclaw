# OpenClaw Module Deep Dive

Detailed breakdown of each major module in the OpenClaw codebase.

## Table of Contents

1. [src/agents/ - AI Execution Engine](#srcagents---ai-execution-engine)
2. [src/gateway/ - WebSocket Control Plane](#srcgateway---websocket-control-plane)
3. [src/commands/ - CLI Implementations](#srccommands---cli-implementations)
4. [src/infra/ - Infrastructure Layer](#srcinfra---infrastructure-layer)
5. [src/cli/ - CLI Wiring](#srccli---cli-wiring)
6. [src/config/ - Configuration](#srcconfig---configuration)
7. [src/channels/ - Channel Abstraction](#srcchannels---channel-abstraction)
8. [ui/ - Web Control Panel](#ui---web-control-panel)

---

## src/agents/ - AI Execution Engine

**Size:** 444 files, ~76,890 LOC
**Purpose:** Core AI agent execution, model routing, tool invocation

### Key Subdirectories

```
src/agents/
├── auth-profiles/     # OAuth, token management, profile rotation
├── tools/             # Agent tools (bash, browser, file, etc.)
├── streaming/         # Response streaming handling
└── memory/            # Vector search, context management
```

### Critical Files

| File | Purpose |
|------|---------|
| `bash-tools.ts` | Shell execution with PTY support, background processes |
| `channel-tools.ts` | Tools for interacting with messaging channels |
| `model-catalog.ts` | Model registry, capabilities, pricing |
| `model-compat.ts` | Model compatibility checks |
| `model-fallback.ts` | Automatic model failover logic |
| `context.ts` | Context window tracking and management |
| `memory-search.ts` | Vector search capabilities |
| `identity.ts` | Agent identity and persona management |
| `identity-avatar.ts` | Avatar generation and caching |

### Auth Profiles Subsystem

Handles multi-provider authentication:

```
auth-profiles/
├── profile.ts         # Profile interface
├── rotation.ts        # Auto-rotation between profiles
├── fallback.ts        # Fallback when primary fails
├── oauth.ts           # OAuth flow handling
└── token-refresh.ts   # Token lifecycle management
```

### Search Patterns

```bash
# Find model selection logic
grep -rn "selectModel\|chooseModel" src/agents/

# Find tool definitions
grep -rn "defineTool\|createTool" src/agents/

# Find streaming handlers
grep -rn "onChunk\|streamResponse" src/agents/
```

---

## src/gateway/ - WebSocket Control Plane

**Size:** 189 files, ~38,439 LOC
**Purpose:** Central coordination for all connected clients

### Architecture

```
src/gateway/
├── protocol/
│   └── schema/        # WebSocket message schemas (Zod)
├── server-methods/    # RPC method implementations
│   ├── agent/         # Agent-related methods
│   ├── chat/          # Chat/conversation methods
│   ├── channels/      # Channel management
│   ├── cron/          # Scheduled job methods
│   └── exec-approvals/ # Execution approval flow
├── server.ts          # Main WebSocket server
├── client.ts          # Client connection management
├── hooks.ts           # Lifecycle hook handling
└── *-http.ts          # HTTP compatibility layers
```

### Protocol Schema

All WebSocket messages are typed with Zod:

```bash
# List all schema files
ls src/gateway/protocol/schema/

# Find message type definitions
grep -rn "z.object" src/gateway/protocol/schema/ | head -20
```

### Server Methods

RPC-style methods exposed over WebSocket:

```bash
# List all methods
ls src/gateway/server-methods/

# Find method registration
grep -rn "registerMethod\|defineMethod" src/gateway/
```

### HTTP Compatibility

For clients that prefer REST:

| File | Purpose |
|------|---------|
| `openai-http.ts` | OpenAI-compatible API endpoint |
| `openresponses-http.ts` | OpenResponses format support |

---

## src/commands/ - CLI Implementations

**Size:** 224 files, ~38,981 LOC
**Purpose:** All CLI command handlers

### Organization

```
src/commands/
├── agent.ts           # Main agent command
├── agent-via-gateway.ts # Agent through gateway
├── channels.ts        # Channel management parent
├── channels/          # Channel subcommands
│   ├── add.ts
│   ├── remove.ts
│   ├── status.ts
│   └── list.ts
├── configure.ts       # Interactive config
├── configure/         # Config subcommands
├── doctor-*.ts        # Diagnostics (70+ files)
├── gateway-cli.ts     # Gateway startup
└── daemon-*.ts        # Systemd/launchd management
```

### Command Registration

Commands are registered in `src/cli/program.ts`:

```bash
# Find all registered commands
grep -n "\.command(" src/cli/program.ts

# Find command options
grep -n "\.option(" src/cli/program.ts
```

### Doctor Commands

Extensive diagnostics system:

```bash
# List all doctor checks
ls src/commands/doctor-*.ts | wc -l
# Output: 70+

# Find specific diagnostic
grep -rn "diagnose\|check" src/commands/doctor-*.ts
```

---

## src/infra/ - Infrastructure Layer

**Size:** 184 files, ~31,010 LOC
**Purpose:** Foundation services used by all other modules

### Key Components

| Component | Files | Purpose |
|-----------|-------|---------|
| `binaries.ts` | Binary management (ffmpeg, etc.) |
| `bonjour*.ts` | mDNS/Bonjour discovery |
| `device-pairing.ts` | Device authentication |
| `gateway-lock.ts` | Single-instance locking |
| `heartbeat-*.ts` | Health monitoring |
| `outbound/` | Message delivery system |
| `env.ts`, `dotenv.ts` | Environment handling |
| `fetch-guard.ts` | SSRF protection |

### Outbound Message System

Critical for all channel integrations:

```
src/infra/outbound/
├── queue.ts           # Message queue management
├── router.ts          # Channel routing logic
├── formatter.ts       # Message formatting
├── delivery.ts        # Actual delivery handling
└── retry.ts           # Retry logic with backoff
```

### Search Patterns

```bash
# Find environment variable usage
grep -rn "process.env\." src/infra/

# Find network/fetch handling
grep -rn "fetch\|axios" src/infra/

# Find discovery/pairing
grep -rn "bonjour\|mdns\|pairing" src/infra/
```

---

## src/cli/ - CLI Wiring

**Size:** 170 files, ~26,477 LOC
**Purpose:** CLI framework, argument parsing, routing

### Core Files

| File | Purpose |
|------|---------|
| `program.ts` | Command tree builder (Commander.js) |
| `run-main.ts` | Entry point, env loading |
| `route.ts` | Dynamic command routing |
| `progress.ts` | Progress bars and spinners |
| `channel-options.ts` | Shared channel CLI options |

### Program Building

```typescript
// src/cli/program.ts builds the command tree
const program = new Command()
  .name('openclaw')
  .command('agent', 'Send messages to agent')
  .command('gateway', 'Manage gateway server')
  .command('channels', 'Manage messaging channels')
  // ... etc
```

### Progress UI

Use `src/cli/progress.ts` for consistent UX:

```bash
# Find progress usage
grep -rn "osc-progress\|createSpinner" src/
```

---

## src/config/ - Configuration

**Size:** 132 files, ~19,178 LOC
**Purpose:** Configuration loading, persistence, validation

### Config Layers

1. **Defaults** - Built-in defaults
2. **File** - `~/.openclaw/config.json`
3. **Environment** - `OPENCLAW_*` env vars
4. **CLI flags** - Runtime overrides

### Key Files

| File | Purpose |
|------|---------|
| `config.ts` | Main config interface |
| `schema.ts` | Zod validation schemas |
| `loader.ts` | Multi-layer config loading |
| `session.ts` | Session state management |
| `credentials.ts` | Credential storage |

### Search Patterns

```bash
# Find config keys
grep -rn "config\." src/config/ --include="*.ts" | grep -v test

# Find schema definitions
grep -rn "z\.object\|z\.string\|z\.boolean" src/config/schema.ts
```

---

## src/channels/ - Channel Abstraction

**Size:** 101 files, ~11,053 LOC
**Purpose:** Shared infrastructure for all messaging channels

### Structure

```
src/channels/
├── registry.ts        # Channel type registry
├── config.ts          # Channel configuration
├── allowlist.ts       # User/group allowlists
├── mention-gating.ts  # @mention filtering
├── command-gating.ts  # Command prefix handling
└── plugins/           # Extensible plugin system
    ├── actions/       # Message actions
    ├── normalization/ # Input normalization
    └── onboarding/    # Channel setup flows
```

### Individual Channel Implementations

Each channel follows consistent structure:

```
src/{channel}/
├── client.ts          # Platform API client
├── handler.ts         # Inbound message handling
├── outbound.ts        # Outbound message sending
├── types.ts           # TypeScript types
└── *.test.ts          # Tests
```

**Channels:** telegram, discord, slack, signal, imessage

---

## ui/ - Web Control Panel

**Size:** 113 files, ~21,437 LOC
**Tech:** Lit.js, TypeScript

### Structure

```
ui/
├── components/        # Reusable UI components
├── pages/             # Page-level components
├── services/          # API communication
├── stores/            # State management
└── styles/            # CSS/styling
```

### Component Patterns

Uses Lit.js web components:

```typescript
@customElement('oc-channel-list')
export class ChannelList extends LitElement {
  @property() channels: Channel[] = [];

  render() {
    return html`...`;
  }
}
```

### Search Patterns

```bash
# Find all components
grep -rn "@customElement" ui/

# Find API calls
grep -rn "fetch\|api\." ui/services/
```
