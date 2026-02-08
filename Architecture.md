# Architecture

DCM consists of four processes that collaborate to provide real-time observability for Claude Code sessions.

## System Overview

```
                         ┌──────────────────┐
                         │  PostgreSQL 16    │
                         │  claude_context   │
                         │  10 tables        │
                         └────────┬─────────┘
                                  │
                    LISTEN/NOTIFY │ bridge
                  ┌───────────────┼───────────────┐
                  │               │               │
         ┌────────▼───────┐ ┌────▼────────┐ ┌────▼────────────┐
         │   DCM API       │ │  DCM WS     │ │  DCM Dashboard   │
         │   Bun + Hono    │ │  Bun + ws   │ │  Next.js 16      │
         │   Port 3847     │ │  Port 3849  │ │  Port 3848       │
         │   50+ endpoints │ │  Real-time  │ │  Glassmorphism   │
         └────────┬────────┘ └─────────────┘ └──────────────────┘
                  │
    ┌─────────────┼─────────────┐
    │             │             │
┌───▼───┐   ┌────▼────┐   ┌───▼────┐
│ Hooks │   │  SDK    │   │ cURL   │
│ (bash)│   │  (TS)   │   │        │
└───────┘   └─────────┘   └────────┘
```

## Components

### DCM API (Port 3847)

The single write entry point. Bun + Hono framework.

**Responsibilities:**
- Accept tool-action payloads from hooks, insert into `actions` table
- Auto-upsert sessions and projects on every action
- Extract keywords from tool inputs for routing intelligence
- Fire `NOTIFY dcm_events` after writes for real-time delivery
- Serve CRUD for the full hierarchy: projects → requests → tasks → subtasks → actions
- Inter-agent pub/sub messaging
- Generate HMAC-SHA256 tokens for WebSocket auth
- Periodic cleanup job (60s interval) for expired messages

**Key source files:**

```
context-manager/src/
  server.ts              # Hono app, 50+ route registrations
  config.ts              # Env-based configuration
  db/client.ts           # PostgreSQL connection (Bun.sql)
  db/schema.sql          # Full schema (10 tables, 4 views)
  api/actions.ts         # POST/GET/DELETE actions
  api/projects.ts        # Project CRUD
  api/requests.ts        # Request CRUD
  api/tasks.ts           # Task list CRUD
  api/subtasks.ts        # Subtask CRUD
  api/messages.ts        # Inter-agent messaging
  api/subscriptions.ts   # Topic subscriptions
  api/blocking.ts        # Agent blocking coordination
  api/routing.ts         # Keyword-tool suggestion engine
  api/sessions.ts        # Session management
  api/context.ts         # Context brief generation
  api/compact.ts         # Compact restore support
  api/tools-summary.ts   # Tool usage analytics
  cleanup.ts             # Periodic message expiry
```

### DCM WebSocket (Port 3849)

Separate Bun process. Real-time event bridge.

**Responsibilities:**
- PostgreSQL `LISTEN dcm_events` on a dedicated connection
- Parse NOTIFY payloads, route to correct WebSocket channel
- HMAC-SHA256 authentication for production
- At-least-once delivery for critical events (3 retries, 5s ack timeout)
- Heartbeat pings every 30s, dead connection cleanup after 60s
- Metric snapshots broadcast every 5s

**Key source files:**

```
context-manager/src/
  websocket-server.ts    # Entry point (separate process)
  websocket/server.ts    # Bun.serve() with WS handlers
  websocket/bridge.ts    # PostgreSQL LISTEN/NOTIFY bridge
  websocket/handlers.ts  # Message routing, delivery retry
  websocket/auth.ts      # HMAC-SHA256 token generation/validation
  websocket/types.ts     # TypeScript types for all WS messages
```

### DCM Dashboard (Port 3848)

Next.js 16 + React 19 real-time monitoring interface.

**Design system:** Glassmorphism cards, 8 CSS animations, dark mode (oklch), responsive grids, shadcn/ui + Radix UI + Tailwind CSS 4.

See [[Dashboard]] for the full page list and features.

### PostgreSQL

PostgreSQL 16 with pgcrypto extension. Serves as both durable store and event bus via LISTEN/NOTIFY.

See [[Database Schema]] for the complete schema reference.

## Data Flow

### Action Tracking (highest volume)

```
Claude Code → track-action.sh → POST /api/actions → PostgreSQL
                                      │
                                      ├─ INSERT INTO actions
                                      ├─ UPSERT session (counters)
                                      ├─ UPSERT project (by cwd)
                                      ├─ UPSERT keyword_tool_scores
                                      └─ NOTIFY dcm_events → WS → Dashboard
```

### Agent Tracking

```
Claude Code (Task tool) → track-agent.sh → POST /api/subtasks → PostgreSQL
                                                │
                                                ├─ Auto-create request→task chain (if needed)
                                                ├─ Cache task_id in /tmp/.claude-context/
                                                └─ NOTIFY dcm_events → WS → Dashboard
```

### Real-Time Delivery

PostgreSQL LISTEN/NOTIFY replaces polling:

```
API Handler → pg_notify('dcm_events', json) → PostgreSQL
                                                  │
                                              LISTEN dcm_events
                                                  │
                                              WS Bridge → Route by channel
                                                  │
                                    ┌─────────────┼──────────────┐
                                    │             │              │
                                global    sessions/{id}   agents/{type}
```

## Feature Phases

DCM was built in 8 incremental phases (all complete):

| Phase | Name | Delivers |
|-------|------|----------|
| 1 | PostgreSQL Schema | Tables, views, indexes, triggers |
| 2 | Action Tracking + Routing | Action logging, keyword extraction, routing suggestions |
| 3 | Hierarchy | Full CRUD for projects → requests → tasks → subtasks |
| 4 | Pub/Sub + Blocking | Inter-agent messaging, subscriptions, blocking queue |
| 5 | Context Integration | Context briefs, compact restore, agent snapshots |
| 6 | Session Management | Session CRUD, stats, auto-upsert from actions |
| 7 | Tools Summary | Aggregated tool usage analytics |
| 8 | WebSocket Auth | HMAC-SHA256 tokens, at-least-once delivery, heartbeat |

## See Also

- [[Database Schema]] - Full table/view/index reference
- [[API Reference]] - All endpoints
- [[WebSocket Protocol]] - Channel and event details
- [[ADR]] - Architecture Decision Records
