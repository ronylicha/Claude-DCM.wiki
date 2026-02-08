# Getting Started

Get DCM running in under 5 minutes.

## Prerequisites

| Tool | Version | Install |
|------|---------|---------|
| Docker + Compose | 24+ | [docs.docker.com](https://docs.docker.com/get-docker/) |
| Bun | 1.x | `curl -fsSL https://bun.sh/install \| bash` |
| Node.js | 22+ | Via nvm or system package |
| PostgreSQL | 16+ | `sudo apt install postgresql` |
| jq | any | `sudo apt install jq` |

> Docker method only needs Docker. Manual method needs Bun, Node.js, and PostgreSQL.

## Method 1: Docker (Recommended)

```bash
git clone git@github.com:ronylicha/Claude-DCM.git
cd Claude-DCM

# Configure
cp context-manager/.env.example .env
# Edit .env and set:
#   DB_USER=dcm
#   DB_PASSWORD=your_secure_password
#   WS_AUTH_SECRET=$(openssl rand -hex 32)

# Launch all 4 services
docker compose up -d

# Verify
curl http://localhost:3847/health
# Open dashboard
open http://localhost:3848
```

**What runs:**

| Service | Port | Role |
|---------|------|------|
| `postgres` | 5432 | Database with auto-schema |
| `dcm-api` | 3847 | REST API |
| `dcm-ws` | 3849 | WebSocket server |
| `dcm-dashboard` | 3848 | Monitoring UI |

**Stop and clean:**

```bash
docker compose down      # Stop (data persists)
docker compose down -v   # Stop + delete data
```

## Method 2: One-Command Installer

```bash
cd context-manager
chmod +x install.sh
./install.sh
```

Checks prerequisites, installs deps, creates the database, applies the schema, and configures hooks.

## Method 3: Manual Installation

### Step 1 - Database

```bash
sudo -u postgres createuser --pwprompt dcm
createdb -U dcm claude_context
psql -U dcm -d claude_context -f context-manager/src/db/schema.sql
```

### Step 2 - API Server

```bash
cd context-manager
cp .env.example .env   # Edit with your credentials
bun install
bun run src/server.ts
```

### Step 3 - WebSocket Server

```bash
cd context-manager
bun run src/websocket-server.ts
```

### Step 4 - Dashboard

```bash
cd context-dashboard
cp .env.example .env.local
npm install && npm run build && npm start
```

## Connect Claude Code

Add hooks to `~/.claude/settings.json`:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "type": "command",
        "command": "(nohup bash /path/to/context-manager/hooks/track-session.sh >/dev/null 2>&1 &)"
      }
    ],
    "PostToolUse": [
      {
        "matcher": "*",
        "hooks": [{ "type": "command", "command": "bash /path/to/context-manager/hooks/track-action.sh \"$TOOL_EXIT_CODE\"" }]
      },
      {
        "matcher": "Task",
        "hooks": [{ "type": "command", "command": "bash /path/to/context-manager/hooks/track-agent.sh" }]
      }
    ]
  }
}
```

Replace `/path/to/context-manager` with the actual install path.

## Verify Everything Works

```bash
# Health check
curl http://localhost:3847/health

# Send a test action
curl -X POST http://localhost:3847/api/actions \
  -H "Content-Type: application/json" \
  -d '{"tool_name":"Test","tool_type":"builtin","session_id":"test-001","project_path":"/tmp/test"}'

# Check it appears
curl http://localhost:3847/api/actions?limit=1
```

Open `http://localhost:3848` to see the dashboard update in real time.

## Next Steps

- [[Architecture]] - Understand how the pieces fit together
- [[Integration Guide]] - Deep dive into hooks and SDK
- [[Configuration]] - All environment variables
