# OpenClaw Repository Architecture Analysis

## 1. High-Level Architecture

### System Design

OpenClaw is a **multi-channel, multi-agent AI orchestration gateway**. It acts as a middleware layer that connects messaging platforms (WhatsApp, Telegram, Discord, Slack, etc.) to AI providers (OpenAI, Anthropic, Google, AWS Bedrock, Ollama, etc.), managing sessions, memory, routing, and tools along the way.

**Architecture pattern**: Modular monolith with a plugin system. The core is a single Node.js process (the "gateway") that hosts all channels, routing, session management, and AI provider integrations. Extensions (plugins) are dynamically loaded workspace packages that add new channels, tools, or behaviors.

```
┌──────────────────────────────────────────────────────────────────┐
│                        OPENCLAW GATEWAY                          │
│                                                                  │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐            │
│  │Telegram │  │Discord  │  │WhatsApp │  │ Slack   │  ...more    │
│  │Channel  │  │Channel  │  │Channel  │  │Channel  │  channels   │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘            │
│       │             │            │             │                  │
│       └─────────────┴────────────┴─────────────┘                 │
│                          │                                       │
│                    ┌─────▼──────┐                                │
│                    │  ROUTING   │  (config-driven agent bindings) │
│                    └─────┬──────┘                                │
│                          │                                       │
│              ┌───────────▼───────────┐                           │
│              │   SESSION MANAGER     │                           │
│              │ (JSONL transcripts,   │                           │
│              │  per-agent workspaces)│                           │
│              └───────────┬───────────┘                           │
│                          │                                       │
│              ┌───────────▼───────────┐                           │
│              │   AGENT RUNNER        │                           │
│              │ (system prompt, tools,│                           │
│              │  memory, compaction)  │                           │
│              └───────────┬───────────┘                           │
│                          │                                       │
│       ┌──────────────────┼──────────────────┐                    │
│  ┌────▼────┐  ┌─────────▼──────┐  ┌────────▼───────┐           │
│  │ OpenAI  │  │  Anthropic     │  │  Ollama/Local  │  ...more   │
│  │Provider │  │  Provider      │  │  Provider      │  providers  │
│  └─────────┘  └────────────────┘  └────────────────┘           │
│                                                                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                      │
│  │ Memory   │  │ Plugins  │  │ Skills/  │                       │
│  │ (SQLite  │  │ (31 ext) │  │ Tools    │                       │
│  │  + vec)  │  │          │  │ (54)     │                       │
│  └──────────┘  └──────────┘  └──────────┘                      │
└──────────────────────────────────────────────────────────────────┘

Native Apps (iOS, Android, macOS) ←──WebSocket/RPC──→ Gateway
Control UI (Lit web components)   ←──WebSocket/RPC──→ Gateway
```

### Main Components and Interactions

| Component | Location | Purpose |
|-----------|----------|---------|
| **CLI** | `src/cli/`, `src/commands/` | User-facing CLI (`openclaw` binary) for config, send, agent, gateway commands |
| **Gateway Server** | `src/gateway/` | HTTP + WebSocket server; hosts channels, RPC methods, Control UI |
| **Channels** | `src/telegram/`, `src/discord/`, `src/slack/`, `src/web/`, `src/signal/`, `src/imessage/`, `src/line/`, `src/channels/` | Inbound/outbound message adapters for each platform |
| **Routing** | `src/routing/` | Config-driven message routing: maps (channel, account, peer) → (agent, session) |
| **Session Manager** | `src/sessions/`, `src/config/sessions.ts` | Persists conversation transcripts as JSONL; manages session lifecycle |
| **Agent Runner** | `src/agents/pi-embedded-runner/` | Orchestrates AI calls: builds prompts, manages tools, handles compaction |
| **Providers** | `src/providers/` | Abstraction over AI APIs (OpenAI, Anthropic, Google, Bedrock, Ollama, CLI) |
| **Memory** | `src/memory/` | Hybrid search (BM25 + vector) over session history using SQLite + sqlite-vec |
| **Plugin System** | `src/plugins/`, `src/plugin-sdk/`, `extensions/` | Dynamic loading of channel/tool/hook extensions |
| **Skills** | `skills/` | 54 tool definitions (1Password, Notion, Gmail, Spotify, coding agent, etc.) |
| **Security** | `src/security/` | Auth, filesystem auditing, prompt injection defense, credential management |
| **Pairing** | `src/pairing/` | Device pairing with human-friendly codes and TTL |
| **Native Apps** | `apps/ios/`, `apps/android/`, `apps/macos/` | Swift/Kotlin native clients connecting to gateway via WebSocket |
| **Control UI** | `ui/` | Lit-based web dashboard served by gateway |

### Data Flow: Message Lifecycle

```
1. INBOUND: User sends "What is 2+2?" via WhatsApp
       ↓
2. CHANNEL ADAPTER: WhatsApp web monitor receives WebSocket message
       ↓
3. ROUTING: resolveAgentRoute({ channel: "whatsapp", peer: "+1234567890" })
   → Returns: { agentId: "default", sessionKey: "whatsapp-dm-+1234567890" }
       ↓
4. ACCESS CONTROL: Check allowFrom list, group policies
       ↓
5. SESSION LOAD: Read previous messages from ~/.openclaw/sessions/<key>.jsonl
       ↓
6. MEMORY SEARCH: Vector + keyword search for relevant context
       ↓
7. AGENT RUNNER: Build prompt (system + history + memory + tools)
       ↓
8. PROVIDER CALL: POST to OpenAI/Anthropic/etc. API
       ↓
9. TOOL LOOP: If AI invokes tools → execute → feed results back → re-call AI
       ↓
10. RESPONSE: Extract final text blocks
       ↓
11. REPLY DISPATCH: Serialize replies, apply human-like delays
       ↓
12. CHANNEL OUTBOUND: Send formatted reply via WhatsApp WebSocket
       ↓
13. SESSION PERSIST: Append messages to JSONL, update embeddings index
```

---

## 2. Technology Stack

### Languages and Frameworks

| Technology | Usage |
|-----------|-------|
| **TypeScript (ESM)** | Primary language for all backend/CLI code |
| **Swift / SwiftUI** | macOS and iOS native apps |
| **Kotlin** | Android app |
| **Lit** | Control UI web components |
| **Bash** | Build scripts, installers |

### Runtime

- **Node.js 22+** (production, built output)
- **Bun** (development, test execution, script running)
- **pnpm 10** (package management, workspace orchestration)

### External Services and APIs

| Service | Purpose |
|---------|---------|
| **OpenAI API** | GPT models, embeddings (text-embedding-3-small/large) |
| **Anthropic API** | Claude models |
| **Google Vertex AI / Gemini** | Gemini models, embeddings |
| **AWS Bedrock** | Claude, Llama via AWS |
| **Ollama** | Local LLM inference |
| **WhatsApp Web** | Via Baileys WebSocket library |
| **Telegram Bot API** | Via grammy framework |
| **Discord API** | Via custom Carbon library |
| **Slack API** | Via @slack/bolt + @slack/web-api |
| **Signal** | Via signal-utils |
| **LINE** | Via @line/bot-sdk |
| **Tailscale** | Secure networking/tunneling |
| **Fly.io** | Cloud deployment |
| **Render.com** | Cloud deployment |

### Data Storage

| Store | Technology | Purpose |
|-------|-----------|---------|
| **Session transcripts** | JSONL files | Conversation history |
| **Configuration** | JSON/YAML files | Agent configs, channel bindings |
| **Memory/embeddings** | SQLite + sqlite-vec | Vector similarity search |
| **Credentials** | File-based (0o600 perms) + macOS Keychain | API keys, OAuth tokens |
| **Pairing state** | JSON file with file locks | Device pairing codes |

### Key Third-Party Dependencies (51 production deps)

| Category | Libraries |
|----------|----------|
| **AI/Agent** | `@mariozechner/pi-*` (core agent framework), `@agentclientprotocol/sdk` |
| **Messaging** | `@whiskeysockets/baileys` (WhatsApp), `grammy` (Telegram), `@slack/bolt`, `@line/bot-sdk`, `discord-api-types`, `@buape/carbon` |
| **Web** | `express` 5.x, `ws`, `undici` |
| **Schema/Validation** | `zod` 4.x, `@sinclair/typebox` |
| **Media** | `sharp` (image processing), `pdfjs-dist` (PDF), `playwright-core` (browser), `node-edge-tts` (TTS) |
| **Database** | `sqlite-vec` (vector search) |
| **CLI** | `commander`, `chalk`, `@clack/prompts`, `osc-progress` |
| **Config** | `dotenv`, `yaml`, `json5` |
| **Build** | `rolldown` (bundler), `typescript` 5.9, `jiti` (runtime TS loader) |
| **Lint/Format** | `oxlint`, `oxfmt` |
| **Test** | `vitest` 4.x, `@vitest/coverage-v8` |

---

## 3. Security Analysis

### Authentication and Authorization

**Gateway Auth** (`src/gateway/auth.ts`):
- Token-based authentication with **timing-safe comparison** (`crypto.timingSafeEqual`)
- Supports: token auth, password auth, Tailscale identity
- Loopback detection for localhost connections
- Proxy header spoofing prevention

**Device Pairing** (`src/pairing/pairing-store.ts`):
- Human-friendly 8-character pairing codes (no ambiguous chars O/0/1/I)
- 1-hour TTL expiration
- Rate limited: max 3 pending requests
- File locking to prevent race conditions

**Access Control**:
- Per-channel `allowFrom` lists for DM and group policies
- Guild/team-level binding restrictions
- Wildcard allowlists flagged as CRITICAL in security audit

### Security Strengths

- **No hardcoded credentials detected** in source code
- **Comprehensive credential redaction** in logs (`src/logging/redact.ts`): catches `sk-*`, `ghp_*`, `xox*`, `AIza*`, Bearer tokens, PEM keys, JSON secrets
- **Prompt injection defense** (`src/security/external-content.ts`): wraps external content with security boundaries, detects injection patterns
- **File permission enforcement**: credentials stored with 0o600, directories 0o700
- **Filesystem audit** (`src/security/audit-fs.ts`): detects world-writable, group-writable, symlink attacks
- **Security audit command** (`openclaw security audit`): checks gateway bind, auth config, channel policies, credential permissions
- **Secret detection**: `.detect-secrets.cfg` configured for CI

### Potential Concerns

| Concern | Severity | Details |
|---------|----------|---------|
| **Control UI without device auth** | CRITICAL (flagged) | `dangerouslyDisableDeviceAuth=true` bypasses identity verification |
| **Gateway bound to non-loopback without auth** | CRITICAL (flagged) | The audit detects and warns about this |
| **Tailscale Funnel exposure** | CRITICAL (flagged) | Public internet-facing gateway |
| **Short auth tokens** | WARN | Tokens < 24 characters flagged |
| **Large allowlists (>25)** | WARN | May indicate overly permissive access |
| **WhatsApp via Baileys** | INFO | Unofficial API; account ban risk; no E2E encryption guarantee in transit |
| **Broad dependency surface** | INFO | 51 production deps + 31 extensions increase supply chain risk |

### Credential Management

- Environment variables: `OPENCLAW_GATEWAY_TOKEN`, `OPENCLAW_GATEWAY_PASSWORD`, provider API keys
- File storage: `~/.openclaw/credentials/oauth.json` (0o600 permissions)
- macOS Keychain integration for CLI credential lookup
- `.env.example` contains only placeholders (TWILIO_ACCOUNT_SID, etc.)
- **No hardcoded API keys found in source**

### Data Privacy

- Session transcripts stored locally (`~/.openclaw/sessions/`)
- Memory embeddings stored locally (SQLite)
- Embedding API calls send conversation chunks to OpenAI/Google for vectorization
- AI provider calls send full conversation context to external APIs
- No built-in encryption-at-rest for local data (relies on OS-level disk encryption)
- Log redaction prevents accidental credential exposure

---

## 4. Simplification Roadmap

### Essential vs. Nice-to-Have

**Essential (Core Value):**
- Gateway server (HTTP + WebSocket)
- 1-2 messaging channels (pick your primary, e.g., Telegram or Discord)
- 1-2 AI providers (e.g., OpenAI + Ollama for local)
- Session management (JSONL transcripts)
- Basic routing (channel → agent → provider)
- Configuration system
- CLI for setup and management

**Nice-to-Have (Can Remove):**
- 10+ additional channels (WhatsApp/Baileys, Signal, iMessage, LINE, MS Teams, Matrix, etc.)
- Memory/vector search system (sqlite-vec, embeddings)
- 54 skill definitions
- 31 extension plugins
- Native apps (iOS, Android, macOS)
- Control UI (Lit web dashboard)
- Device pairing system
- Media pipeline (image processing, PDF, TTS, browser automation)
- Cron/scheduling system
- Multi-agent orchestration
- Broadcast groups

### Dependencies That Could Be Removed/Replaced

| Dependency | Purpose | Simplification |
|-----------|---------|----------------|
| `@whiskeysockets/baileys` | WhatsApp Web | Remove if not using WhatsApp |
| `@slack/bolt` + `@slack/web-api` | Slack | Remove if not using Slack |
| `@line/bot-sdk` | LINE | Remove if not using LINE |
| `@buape/carbon` | Discord | Replace with lightweight discord.js or raw API |
| `sharp` | Image processing | Remove if not processing media |
| `pdfjs-dist` | PDF parsing | Remove if not parsing PDFs |
| `playwright-core` | Browser automation | Remove if not doing web scraping |
| `node-edge-tts` | Text-to-speech | Remove if not doing voice |
| `sqlite-vec` | Vector search | Remove if not doing memory search |
| `@mariozechner/pi-*` | Agent framework | This is the core engine; would need replacement |
| `express` | HTTP server | Could replace with native `http` for minimal use |

### Minimal Viable Version

A stripped-down OpenClaw would look like:

```
minimal-openclaw/
├── src/
│   ├── config/          # YAML/JSON config loading
│   ├── gateway/         # Minimal HTTP + WebSocket server
│   ├── channels/
│   │   └── telegram/    # Single channel adapter
│   ├── providers/
│   │   └── openai/      # Single AI provider
│   ├── sessions/        # JSONL session persistence
│   ├── routing/         # Simple channel→agent mapping
│   └── cli/             # Basic CLI (config, start)
├── package.json
└── tsconfig.json
```

**What this removes:**
- 30+ extensions and their dependencies
- Native apps (iOS, Android, macOS)
- Control UI
- Memory/vector search
- 54 skills
- Media pipeline
- Device pairing
- Security audit framework
- Multi-agent orchestration
- Broadcast groups
- Cron system

**What you keep:**
- Core message flow: channel → routing → session → AI → response
- One channel (e.g., Telegram via grammy, which is lightweight)
- One provider (e.g., OpenAI)
- Session persistence
- Basic config

### Build vs. Reuse Assessment

| Component | Build from Scratch? | Reasoning |
|-----------|-------------------|-----------|
| **Gateway HTTP/WS server** | Yes, straightforward | ~200 lines with native Node.js http + ws |
| **Telegram adapter** | Yes, easy | grammy is simple; direct Bot API is ~100 lines |
| **OpenAI provider** | Yes, easy | Single `fetch` call to chat completions API |
| **Session storage** | Yes, easy | Append JSONL, read on startup |
| **Config system** | Yes, moderate | YAML/JSON loading + Zod validation |
| **Routing** | Yes, easy | Simple map lookup |
| **Agent runner (tool loop)** | Moderate complexity | The `@mariozechner/pi-*` framework handles tool calling, streaming, compaction. Rebuilding this from scratch is the main challenge. A basic version without tools is simple; with tools it's ~500-1000 lines. |
| **Memory/embeddings** | Don't build | Complex; only add if needed later |
| **Multi-channel support** | Don't build initially | Each channel is 200-500 lines but adds maintenance burden |
| **Plugin system** | Don't build initially | Only needed if you want extensibility |

### Estimated Complexity for Stripped-Down Version

A minimal single-channel, single-provider version with session persistence:
- **Core gateway + routing**: ~500 LOC
- **Telegram adapter**: ~200 LOC
- **OpenAI provider with basic tool support**: ~300 LOC
- **Session management**: ~150 LOC
- **Config loading**: ~200 LOC
- **CLI**: ~100 LOC
- **Total**: ~1,500 LOC TypeScript

This compares to the current codebase which has hundreds of thousands of lines across `src/`, `extensions/`, `apps/`, `ui/`, and `skills/`.

---

## Summary

OpenClaw is a well-architected, security-conscious project that has grown into a comprehensive AI gateway platform. The core value proposition — routing messages from chat platforms through AI providers with session persistence — is sound and relatively simple. The complexity comes from supporting 10+ channels, multiple AI providers, native apps, a plugin ecosystem, memory search, media processing, and 54 tool integrations.

For a fork/simplification, the recommended approach is to extract the core message flow (channel → routing → session → AI → response) and implement it with a single channel and provider, which can be done in ~1,500 lines of TypeScript. The `@mariozechner/pi-*` agent framework is the hardest piece to replace, as it handles the tool-calling loop, streaming, and context compaction.
