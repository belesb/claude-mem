# Claude-Mem: AI Development Instructions

Claude-mem is a Claude Code plugin providing persistent memory across sessions. It captures tool usage, compresses observations using the Claude Agent SDK, and injects relevant context into future sessions. It supports Claude Code, Cursor, Gemini CLI, and OpenCode IDEs.

## Quick Reference

```bash
npm run build-and-sync        # Build, sync to marketplace, restart worker (primary dev command)
npm run build                 # Sync manifests + build hooks + generate plugin lockfile
npm run test                  # Run bun test suite
npm run typecheck             # TypeScript validation
npm run worker:restart        # Restart worker daemon
npm run worker:logs           # Stream worker logs
npm run worker:status         # Check worker health
```

## File Locations

| Location | Path |
|---|---|
| Source | `<project-root>/src/` |
| Built plugin | `<project-root>/plugin/` |
| Installed plugin | `~/.claude/plugins/marketplaces/thedotmack/` |
| SQLite database | `~/.claude-mem/claude-mem.db` |
| Chroma vector store | `~/.claude-mem/chroma/` |
| Worker logs | `~/.claude-mem/logs/` |
| User config | `~/.claude-mem/config.json` |

## Requirements

- **Bun** ≥1.0.0 (auto-installed if missing) — runtime for worker daemon and test runner
- **uv** (auto-installed if missing) — provides Python for Chroma vector search
- **Node.js** ≥20.0.0 — for npm tooling
- **Redis** (optional) — required only for server/multi-team mode (BullMQ job queue)
- **PostgreSQL** (optional) — required only for server-beta mode

## Architecture Overview

### Memory Pipeline

```
PostToolUse Hook (stdin) → SQLite pending_messages
    → Worker Service (Express HTTP) → Claude Agent SDK subprocess
    → XML-parsed observations → observations table
    → SessionStart Hook reads context → Injected into next session
```

### Session Lifecycle

1. **Setup hook** — Version marker check (<100ms, skips reinstall overhead)
2. **SessionStart hook** — Starts worker daemon if needed, injects prior context as markdown
3. **UserPromptSubmit hook** — Creates session record, saves raw user prompt to FTS5
4. **PostToolUse hook** (fires 100+ times/session) — Captures tool I/O, queues observations
5. **Worker processing** — Claude Agent SDK iteratively extracts structured learnings
6. **Stop hook** — Generates final session summary via SDK

### Multi-Provider Architecture

The worker supports three AI providers, selected via `ModeManager`:

- **Claude** (`ClaudeProvider.ts`) — Claude Agent SDK subprocess, primary provider
- **Gemini** (`GeminiProvider.ts`) — Google Gemini CLI integration
- **OpenRouter** (`OpenRouterProvider.ts`) — OpenAI-compatible gateway (any model)

### Search Architecture

Queries route through `SearchOrchestrator` which selects strategy based on availability:

1. **ChromaSearchStrategy** — Semantic/vector similarity (preferred when Chroma is running)
2. **SQLiteSearchStrategy** — FTS5 full-text search (always available, fast fallback)
3. **HybridSearchStrategy** — Combines both for recall + relevance

---

## Source Code Structure (`src/`)

```
src/
├── services/
│   ├── worker-service.ts          # Main Express HTTP server entry point (61KB)
│   ├── worker-types.ts            # ActiveSession, PendingMessage, Observation types
│   ├── worker-spawner.ts          # Spawns/manages Bun worker daemon
│   ├── worker-shutdown.ts         # Graceful shutdown sequencing
│   ├── worker/
│   │   ├── DatabaseManager.ts     # SQL query dispatcher
│   │   ├── SessionManager.ts      # Session state + SDK process lifecycle
│   │   ├── SessionMessageBuffer.ts # Buffers pending observations
│   │   ├── ClaudeProvider.ts      # Claude Agent SDK, rate-limit handling (23KB)
│   │   ├── GeminiProvider.ts      # Gemini CLI support (21KB)
│   │   ├── OpenRouterProvider.ts  # OpenRouter gateway (24KB)
│   │   ├── RateLimitStore.ts      # Global quota tracking with backoff
│   │   ├── FormattingService.ts   # Text/JSON rendering
│   │   ├── SSEBroadcaster.ts      # Server-Sent Events for real-time UI
│   │   └── search/
│   │       ├── SearchOrchestrator.ts  # Multi-strategy search router (63KB)
│   │       ├── ChromaSearchStrategy.ts
│   │       ├── SQLiteSearchStrategy.ts
│   │       ├── HybridSearchStrategy.ts
│   │       ├── ResultFormatter.ts     # Markdown/JSON output formatting
│   │       ├── TimelineBuilder.ts     # Temporal grouping/rollup
│   │       └── filters/               # Date, project, type filtering
│   ├── context/
│   │   ├── ContextBuilder.ts      # Assembles injected context markdown
│   │   ├── ObservationCompiler.ts # Queries + compiles observations
│   │   ├── TokenCalculator.ts     # Token estimation for compression heuristics
│   │   ├── ContextConfigLoader.ts # Loads ~/.claude-mem/config.json
│   │   └── renderers/             # Header, Timeline, Summary, Footer, Agent/Human formatters
│   ├── sqlite/
│   │   ├── SessionStore.ts        # DB connection + schema initialization + migrations
│   │   ├── SessionSearch.ts       # FTS5 queries (observations, summaries, prompts)
│   │   ├── Observations.ts        # Observation CRUD
│   │   ├── Summaries.ts           # Summary CRUD
│   │   ├── Prompts.ts             # User prompt CRUD
│   │   └── Schema*.ts             # Migrations and schema versions
│   ├── sync/
│   │   ├── ChromaSync.ts          # Vector DB sync (async, non-blocking)
│   │   ├── ChromaMcpManager.ts    # MCP server for Chroma
│   │   └── ChromaSyncState.ts     # Sync state tracking
│   ├── domain/
│   │   ├── ModeManager.ts         # IDE mode switching
│   │   └── types.ts               # Mode enums (claude-code, cursor, gemini-cli, opencode)
│   ├── server/                    # Server-mode API (multi-team, BullMQ + PostgreSQL)
│   │   ├── auth/                  # BetterAuth + API key management
│   │   ├── routes/                # V1 API routes
│   │   ├── middleware/            # CORS, auth, logging
│   │   ├── queue/                 # Job queue health
│   │   └── generation/            # Async observation generation pipeline
│   ├── infrastructure/
│   │   ├── ProcessManager.ts      # PID tracking, daemon spawning, health checks
│   │   ├── HealthMonitor.ts       # Port availability, liveness checks
│   │   └── GracefulShutdown.ts    # Cleanup sequencing
│   └── telemetry/
│       ├── telemetry.js           # Event capture (compress, summarize, search, error)
│       └── install-stats.js       # Installation metrics
├── storage/postgres/              # PostgreSQL backend (server-beta)
│   ├── schema.ts                  # Schema (SERVER_BETA_POSTGRES_SCHEMA_VERSION = 1)
│   ├── observations.ts
│   ├── server-sessions.ts
│   └── generation-jobs.ts
├── sdk/
│   ├── prompts.ts                 # System prompts for Claude Agent SDK
│   ├── parser.ts                  # XML output parsing
│   ├── hardened-options.ts        # SDK option hardening (token limits, effort)
│   ├── output-classifier.ts       # SDK response classification
│   └── commit-verification.ts     # SDK result validation
├── hooks/
│   └── hook-response.ts           # Standard hook response envelope
├── shared/
│   ├── paths.ts                   # ~/.claude-mem/ directory constants
│   ├── EnvManager.ts              # Auth environment isolation
│   ├── worker-utils.ts            # Port resolution, script locations
│   ├── hook-settings.ts           # Hook configuration loading
│   ├── plugin-state.ts            # Plugin enable/disable state
│   └── SettingsDefaultsManager.ts # Defaults loading
├── integrations/
│   ├── CursorHooksInstaller.ts    # Cursor IDE support
│   ├── GeminiCliHooksInstaller.ts # Gemini CLI support
│   └── opencode-plugin/           # OpenCode integration
├── npx-cli/
│   ├── index.ts                   # CLI entry point (bin: claude-mem)
│   └── commands/                  # install, doctor, ide-detection, server, uninstall
└── utils/
    └── logger.ts                  # Structured logging
```

## Plugin Distribution Structure (`plugin/`)

```
plugin/
├── .claude-plugin/plugin.json    # Claude Code plugin manifest
├── .codex-plugin/                # Cursor IDE manifest
├── .mcp.json                     # MCP server registration
├── hooks/
│   ├── hooks.json                # Hook lifecycle registrations (6 hooks)
│   └── codex-hooks.json          # Cursor-specific hooks
├── scripts/                      # Built executables (esbuild bundles)
│   ├── version-check.js          # Setup phase marker validation
│   ├── bun-runner.js             # Bun launcher wrapper
│   ├── worker-service.cjs        # Worker daemon dispatcher
│   ├── mcp-server.cjs            # MCP search server
│   ├── context-generator.cjs     # Context generation script
│   └── statusline-counts.js      # Status line observation counts
├── skills/                       # 18 agent skills
│   ├── mem-search/               # Primary search skill (MCP operations)
│   ├── babysit/                  # PR monitoring
│   ├── standup/                  # Daily standup summary
│   ├── timeline-report/          # Timeline queries
│   ├── learn-codebase/           # Onboarding from memory
│   ├── version-bump/             # Dependency management
│   └── ...15 more skills
├── ui/
│   ├── viewer.html               # Self-contained React viewer app
│   └── assets/
└── modes/                        # IDE mode definitions
```

## Database Schema

Primary storage is SQLite (`~/.claude-mem/claude-mem.db`) with WAL mode for concurrent reads.

| Table | Purpose | Key Fields |
|---|---|---|
| `sdk_sessions` | Session tracking | `id`, `sdk_session_id`, `project`, `status`, `created_at` |
| `observations` | Tool execution captures | `id`, `session_id`, `type`, `title`, `text`, `facts`, `concepts`, `files_read`, `files_modified` |
| `session_summaries` | AI-generated summaries | `id`, `sdk_session_id`, `request`, `investigated`, `learned`, `completed`, `next_steps` |
| `user_prompts` | Raw user input | `id`, `sdk_session_id`, `prompt_text`, `created_at` |
| `pending_messages` | Queued observations | `id`, `type`, `tool_name`, `tool_input`, `tool_response` |

FTS5 virtual tables: `observations_fts`, `user_prompts_fts`

**Observation types** (6): `decision`, `bugfix`, `feature`, `refactor`, `discovery`, `change`

## Hook Lifecycle

Hooks are registered in `plugin/hooks/hooks.json`. Each hook is a fast Node.js/Bun script reading from stdin:

| Hook | Script | Purpose | Timeout |
|---|---|---|---|
| `Setup` | `version-check.js` | Marker validation | <100ms |
| `SessionStart` | `bun-runner.js` → context generator | Start worker + inject context | ~2s |
| `UserPromptSubmit` | worker HTTP call | Create session, save prompt | <500ms |
| `PreToolUse` (Read) | worker HTTP call | File context enrichment | <200ms |
| `PostToolUse` (all) | worker HTTP call | Queue observation for compression | <100ms |
| `Stop` | worker HTTP call | Trigger final summary generation | <2s |

## Key Conventions

### TypeScript
- ES2022 target, ESNext modules, strict mode enabled
- Source maps and declaration maps generated
- JSX configured (React)
- Compiled to `./dist/`, plugin hooks bundled to `plugin/scripts/` via esbuild

### HTTP API (Worker Service)
The worker runs an Express HTTP server. Internal hooks communicate via localhost HTTP:
- `GET /health` — Liveness check
- `POST /api/session/*` — Session lifecycle
- `POST /api/memory/*` — Observation capture
- `GET /api/search/*` — Search queries
- `GET /api/data/*` — Data queries
- `GET /api/logs` — SSE log streaming

### SDK Prompts
System prompts live in `src/sdk/prompts.ts`. They control how Claude Agent SDK:
- Initializes observation extraction
- Compresses raw tool I/O into structured learnings
- Generates session summaries
- Handles continuation across turns

When modifying prompts, verify XML output parsing in `src/sdk/parser.ts` still matches.

### Adding a New AI Provider
1. Implement the provider interface in `src/services/worker/` (see `ClaudeProvider.ts` as reference)
2. Register in `src/services/domain/ModeManager.ts`
3. Add mode enum to `src/services/domain/types.ts`
4. Add IDE mode definition to `plugin/modes/`

### Adding a New Skill
1. Create directory under `plugin/skills/<skill-name>/`
2. Add `skill.md` (description + instructions) and `metadata.json`
3. Re-run `npm run build` to include in manifest

### Modifying the Database Schema
1. Increment the schema version constant in `src/services/sqlite/SessionStore.ts`
2. Add migration logic in the appropriate `Schema*.ts` file
3. Update type definitions in `src/services/worker-types.ts` as needed
4. Run tests: `npm run test`

## Development Workflow

```bash
# Standard development loop
npm run build-and-sync       # Rebuild everything and restart worker

# Targeted development
npm run typecheck            # Fast type check without building
npm run test                 # Run test suite (bun test)
npm run worker:logs          # Tail worker logs while developing

# Worker management
npm run worker:start         # Start worker daemon
npm run worker:stop          # Stop worker daemon
npm run worker:restart       # Restart worker daemon
npm run worker:status        # Check if worker is running

# Local services (docker-compose.yml)
docker-compose up -d         # Start Redis, PostgreSQL, Chroma for server-mode dev
```

## Testing

Test runner: `bun test`
Test directory: `tests/` with 28+ subdirectories

```
tests/
├── sqlite/        # Database layer (SessionStore, Observations, FTS5)
├── worker/        # Worker service, agents, search, HTTP routes
├── context/       # Context generation and renderers
├── server/        # API routes, middleware, job queue
├── services/      # Integration tests
├── infrastructure/# Process management
├── hooks/         # Hook execution
├── adapters/      # IDE adapters
└── fixtures/      # Shared test data
```

## Documentation

- **Public docs**: https://docs.claude-mem.ai (Mintlify)
- **Source**: `docs/public/` — MDX files; edit `docs.json` for navigation
- **Deploy**: Auto-deploys on push to `main`
- **Architecture docs**: `docs/public/architecture/` (overview, database, worker, search, hooks)
- **i18n**: `docs/i18n/` — 28+ language translations of README

Do not manually edit the changelog — it is generated automatically.

## Daily Maintenance

Run a daily version check across all package manifests and upgrade every dependency to its latest version — including major version bumps. Staying on the latest is the goal; do not skip majors.

- Check `package.json` (root) and all nested `package.json` files (e.g. `plugin/`, `openclaw/`) for outdated dependencies via `npm outdated`.
- Upgrade every package to `latest` (use `npm install <pkg>@latest` for each, or `npx npm-check-updates -u && npm install`). Bump majors too.
- Run `npm audit fix` to resolve advisories.
- After upgrades, run `npm run build-and-sync` and verify the worker starts and tests pass. Fix any breakage caused by major bumps in the same change.
- Commit the updated `package.json` and `package-lock.json` files.

## CI/CD

GitHub Actions workflows in `.github/workflows/`:

| Workflow | Trigger | Purpose |
|---|---|---|
| `ci.yml` | Push/PR | Run test suite |
| `npm-publish.yml` | Release tag | Publish to npm |
| `claude.yml` | Issues/PRs | Claude Copilot integration |
| `deploy-install-scripts.yml` | Push to main | Deploy install scripts |
| `windows.yml` | Push/PR | Windows-specific testing |
| `summary.yml` | CI complete | Summary reporting |
| `convert-feature-requests.yml` | Issues | Issue automation |

## Important Notes

- **Single worker per user**: The worker daemon manages all sessions sequentially via its event loop — do not attempt concurrent SDK subprocess spawning.
- **WAL mode**: SQLite uses WAL for concurrent read/write without blocking; do not change this.
- **No changelog edits**: The changelog is auto-generated; never edit it manually.
- **Context is markdown**: Context injection uses formatted markdown blocks, not JSON — keep renderers consistent with this format.
- **Version markers**: The Setup hook uses lightweight file markers to skip reinstall; changes to marker logic require updating `plugin/scripts/version-check.js`.
- **Tree-sitter**: The plugin package includes tree-sitter language grammars for code-aware observation enrichment; these are bundled in `plugin/package.json`.
