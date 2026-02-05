---
name: openclaw-explorer
description: "Explore and understand the OpenClaw codebase architecture. Use when analyzing OpenClaw's structure, finding where features are implemented, understanding module relationships, or onboarding to the codebase. Triggers on: 'how does OpenClaw work', 'where is X implemented', 'explain the architecture', 'find the code for', 'codebase overview', 'module structure'."
metadata:
  { "openclaw": { "emoji": "🔍" } }
---

# OpenClaw Codebase Explorer

Use this skill to navigate and understand the OpenClaw codebase efficiently.

## Architecture Overview

OpenClaw is a CLI/gateway platform for AI agents with multi-channel messaging integration. The codebase follows a layered architecture:

```
Entry Points (src/entry.ts, src/index.ts)
           │
    CLI Layer (src/cli/, src/commands/)
           │
    Core Business Logic
    ┌──────┼──────┬──────────┬─────────┐
 agents/ gateway/ channels/ config/ browser/
           │
    Infrastructure (src/infra/)
           │
    Extensions (extensions/*)
```

## Module Quick Reference

| Module | LOC | Purpose | Key Files |
|--------|-----|---------|-----------|
| `src/agents/` | 76k | AI execution engine | `bash-tools.ts`, `model-catalog.ts`, `context.ts` |
| `src/gateway/` | 38k | WebSocket control plane | `server.ts`, `protocol/schema/`, `server-methods/` |
| `src/commands/` | 39k | CLI implementations | `agent.ts`, `channels.ts`, `gateway-cli.ts` |
| `src/infra/` | 31k | Core infrastructure | `binaries.ts`, `bonjour*.ts`, `outbound/` |
| `src/cli/` | 26k | CLI wiring/routing | `program.ts`, `run-main.ts`, `route.ts` |
| `src/config/` | 19k | Configuration | `config.ts`, `session.ts`, `env.ts` |
| `src/channels/` | 11k | Channel abstraction | `registry.ts`, `allowlist.ts`, `plugins/` |
| `ui/` | 21k | Web control panel | Lit.js components |

## Finding Code by Feature

### AI Agent Execution
```bash
# Model selection and fallback
grep -r "model-catalog\|model-fallback\|model-compat" src/agents/

# Tool execution (bash, browser, etc.)
ls src/agents/*-tools.ts

# Context window management
grep -r "context" src/agents/ --include="*.ts" | head -20
```

### Gateway/Server
```bash
# WebSocket protocol definitions
ls src/gateway/protocol/schema/

# Server methods (RPC endpoints)
ls src/gateway/server-methods/

# HTTP compatibility layer
ls src/gateway/*-http.ts
```

### Messaging Channels
```bash
# All channel implementations
ls -d src/{telegram,discord,slack,signal,imessage,channels}/

# Channel plugin system
ls src/channels/plugins/

# Outbound message delivery
ls src/infra/outbound/
```

### CLI Commands
```bash
# List all commands
grep -r "\.command(" src/cli/program.ts | head -30

# Find specific command implementation
grep -rn "export.*Command\|registerCommand" src/commands/
```

## Entry Points

| Entry | File | Purpose |
|-------|------|---------|
| CLI binary | `src/entry.ts` | Shebang wrapper, spawns Node |
| CLI main | `src/cli/run-main.ts` | Loads env, builds program, parses args |
| API/Library | `src/index.ts` | Public exports for programmatic use |
| Gateway boot | `src/gateway/boot.ts` | Gateway startup sequence |

## Key Patterns

### Dependency Injection
Use `createDefaultDeps()` pattern for testability:
```typescript
// Found in most command files
export function createCommand(deps = createDefaultDeps()) {
  // deps contains injected services
}
```

### CLI Options
Commands use Commander.js with consistent option patterns:
```bash
grep -A5 "\.option(" src/cli/program.ts | head -40
```

### Configuration
Config is layered: defaults < file < env < CLI flags:
```bash
# Config schema and loading
ls src/config/config*.ts
```

### Channel Integration
Each channel follows the pattern:
```
src/{channel}/
├── client.ts      # API client
├── handler.ts     # Message handling
├── outbound.ts    # Sending messages
└── *.test.ts      # Tests
```

## Exploration Commands

### Find where a feature is implemented
```bash
# Search by function/class name
grep -rn "functionName" src/ --include="*.ts"

# Search by concept
grep -rn "allowlist\|whitelist" src/ --include="*.ts"
```

### Understand module dependencies
```bash
# What does this module import?
grep -h "^import" src/agents/bash-tools.ts | head -20

# What imports this module?
grep -rn "from.*agents/bash-tools" src/
```

### Find tests for a module
```bash
# Colocated tests
ls src/agents/*.test.ts

# E2E tests
ls tests/**/*.e2e.test.ts
```

### Check type definitions
```bash
# Find interfaces/types
grep -rn "^export interface\|^export type" src/agents/ | head -20
```

## Extensions Architecture

Extensions live in `extensions/` as workspace packages:

```bash
# List all extensions
ls extensions/

# Extension structure
ls extensions/telegram/
# Typical: src/, package.json, tsconfig.json
```

**Channel extensions:** telegram, discord, slack, msteams, matrix, whatsapp, signal, line, etc.

**Provider extensions:** memory-core, memory-lancedb, llm-task, diagnostics-otel

## Apps (Native)

| Platform | Path | Tech |
|----------|------|------|
| macOS | `apps/macos/` | SwiftUI (Observation) |
| iOS | `apps/ios/` | SwiftUI, CallKit |
| Android | `apps/android/` | Kotlin, Compose |

```bash
# macOS app structure
ls apps/macos/Sources/

# iOS app structure
ls apps/ios/Sources/
```

## Common Investigation Patterns

### "Where does X happen?"
1. Start with grep for the concept: `grep -rn "concept" src/`
2. Identify the module from results
3. Read the main file in that module
4. Follow imports to understand flow

### "How does feature Y work?"
1. Find the entry point (CLI command or API)
2. Trace through `src/commands/` to find the handler
3. Follow into core modules (agents, gateway, etc.)
4. Check tests for usage examples

### "What calls this function?"
```bash
grep -rn "functionName(" src/ --include="*.ts"
```

### "What's the schema for Z?"
```bash
# Gateway protocol schemas
ls src/gateway/protocol/schema/

# Config schemas
grep -rn "z\.object\|z\.string" src/config/
```

## Build & Test

```bash
pnpm build          # TypeScript + canvas bundling
pnpm check          # Type-check + lint + format
pnpm test           # Vitest unit/integration
pnpm test:coverage  # Coverage report (70% threshold)
```

## References

For deeper dives, see these reference files:

- **Module details**: See [references/modules.md](references/modules.md) for detailed breakdown of each major module
- **Data flow**: See [references/data-flow.md](references/data-flow.md) for message/request flow diagrams
