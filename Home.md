# DCM - Distributed Context Manager

> Centralized context management for Claude Code multi-agent architecture. Tracks every tool invocation, agent delegation, and session in real-time with a premium monitoring dashboard.

## What is DCM?

DCM is the observability backbone for Claude Code. Every time Claude Code reads a file, writes code, spawns an agent, or runs a command, DCM captures it, stores it in PostgreSQL, and streams it live to a monitoring dashboard.

Think of it as **Datadog for Claude Code sessions**.

## At a Glance

| Component | Stack | Port | Role |
|-----------|-------|------|------|
| **API** | Bun + Hono | 3847 | REST API with 50+ endpoints |
| **WebSocket** | Bun native WS | 3849 | Real-time event bridge via LISTEN/NOTIFY |
| **Dashboard** | Next.js 16, React 19, shadcn/ui | 3848 | Premium glassmorphism monitoring UI |
| **Database** | PostgreSQL 16 | 5432 | 10 tables, 4 views, 20+ indexes |

## Quick Start

```bash
git clone git@github.com:ronylicha/Claude-DCM.git
cd Claude-DCM
cp context-manager/.env.example .env
# Edit .env: set DB_USER, DB_PASSWORD, WS_AUTH_SECRET
docker compose up -d
curl http://localhost:3847/health
open http://localhost:3848
```

## Wiki Navigation

| Page | What You'll Find |
|------|-----------------|
| [[Getting Started]] | Installation, first run, 5-minute setup |
| [[Architecture]] | System design, components, data flow diagrams |
| [[Database Schema]] | Tables, views, indexes, entity relationships |
| [[API Reference]] | All 50+ REST endpoints with curl examples |
| [[WebSocket Protocol]] | Channels, events, authentication, delivery guarantees |
| [[Integration Guide]] | Claude Code hooks, TypeScript SDK |
| [[Dashboard]] | All 12 pages, design system, features |
| [[SDK Reference]] | REST client, WebSocket client, code examples |
| [[Configuration]] | All environment variables |
| [[Deployment]] | Docker, systemd, manual, one-command installer |
| [[Troubleshooting]] | Common issues and fixes |
| [[ADR]] | Architecture Decision Records |

## Architecture Overview

```
Claude Code Session
  │
  ├─ Read, Write, Bash, Grep...     ──→ track-action.sh ──→ POST /api/actions
  │                                       │
  │                                       ├─ Store in PostgreSQL
  │                                       ├─ Auto-create session + project
  │                                       ├─ Extract keywords → routing scores
  │                                       └─ NOTIFY → WebSocket → Dashboard
  │
  └─ Task (agent delegation)         ──→ track-agent.sh  ──→ POST /api/subtasks
                                          │
                                          ├─ Auto-create request→task chain
                                          └─ NOTIFY → WebSocket → Dashboard
```

## License

MIT
