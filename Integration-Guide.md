# Integration Guide: DCM with Claude Code

This guide covers how to integrate the Data Collection and Monitoring (DCM) system with Claude Code to track all tool invocations, agent spawning, and session lifecycle events.

## Prerequisites

Before integrating DCM with Claude Code, ensure you have:

- **DCM API running** on port 3847 (configurable)
- **PostgreSQL database** for DCM backend persistence
- **jq** installed for JSON processing in hook scripts
  ```bash
  sudo apt-get install jq  # Ubuntu/Debian
  brew install jq         # macOS
  ```
- **curl** available for HTTP requests
- **Claude Code** installed and configured on your system
- **Write access** to `~/.claude/` directory for configuration

Verify the DCM API is accessible:
```bash
curl http://localhost:3847/api/health
```

## Hooks Setup

Claude Code uses a hooks system to capture every tool invocation without blocking sessions. Hooks fire asynchronously and follow a fire-and-forget pattern with a 2-second timeout.

The hook system consists of two trigger types:

### Hook Triggers

| Trigger | Description | When |
|---------|-------------|------|
| `SessionStart` | Fired when a new Claude Code session starts | Once per session initialization |
| `PostToolUse` | Fired after any tool execution | After every tool invocation |

Hook matchers determine which tools are captured:

| Matcher | Meaning |
|---------|---------|
| `*` | All tools |
| `Task` | Task tool only |
| Specific name | Named tool or function |

## Hook Reference Table

### Core Hooks

| Hook Name | Trigger | Matcher | Endpoint | Payload | Purpose |
|-----------|---------|---------|----------|---------|---------|
| `track-action.sh` | PostToolUse | * | POST /api/actions | tool_name, tool_input, session_id, cwd | Records all tool actions with full context |
| `track-agent.sh` | PostToolUse | Task | POST /api/subtasks | agent_name, status, output, parent_id | Tracks agent spawning as subtasks |
| `track-session.sh` | SessionStart | - | POST /api/sessions | project_path, cwd, timestamp | Initializes project/session/request/task chain |
| `track-agent-start.sh` | PostToolUse | Task | POST /api/subtasks | Rich metadata: agent_id, parent_task_id, inputs, priority | Alternative agent tracking with enhanced metadata |
| `track-agent-end.sh` | PostToolUse | Task | PATCH /api/subtasks/{id} | status, output, completion_time | Updates subtask status on agent completion |
| `track-session-end.sh` | SessionEnd | - | PATCH /api/sessions/{id} | ended_at, final_status | Marks session as ended in the database |

### Legacy Hooks (Deprecated)

| Hook Name | Status | Reason |
|-----------|--------|--------|
| `track-usage.sh` | Deprecated | SQLite era, replaced by PostgreSQL-backed API |
| `track-usage-wrapper.sh` | Deprecated | Wrapper pattern superseded by direct API calls |

## Configuration

Configure hooks in `~/.claude/settings.json`. The hooks system requires both SessionStart and PostToolUse hooks with appropriate matchers.

### Example Configuration

```json
{
  "hooks": {
    "SessionStart": [
      {
        "name": "track-session",
        "command": "~/.claude/hooks/track-session.sh",
        "timeout": 2000,
        "async": true
      }
    ],
    "PostToolUse": [
      {
        "name": "track-all-actions",
        "command": "~/.claude/hooks/track-action.sh",
        "matcher": "*",
        "timeout": 2000,
        "async": true
      },
      {
        "name": "track-agent-tasks",
        "command": "~/.claude/hooks/track-agent.sh",
        "matcher": "Task",
        "timeout": 2000,
        "async": true
      },
      {
        "name": "track-agent-end",
        "command": "~/.claude/hooks/track-agent-end.sh",
        "matcher": "Task",
        "timeout": 2000,
        "async": true
      }
    ],
    "SessionEnd": [
      {
        "name": "track-session-end",
        "command": "~/.claude/hooks/track-session-end.sh",
        "timeout": 2000,
        "async": true
      }
    ]
  },
  "dcm": {
    "apiUrl": "http://localhost:3847",
    "wsUrl": "ws://localhost:3849",
    "projectPath": "~/Assets Projets/Claude-DCM",
    "enableTracking": true
  }
}
```

### Configuration Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `dcm.apiUrl` | string | `http://localhost:3847` | DCM API base URL |
| `dcm.wsUrl` | string | `ws://localhost:3849` | WebSocket URL for real-time updates |
| `dcm.projectPath` | string | Required | Root path of the project being tracked |
| `dcm.enableTracking` | boolean | `true` | Enable/disable tracking globally |
| `hooks[trigger][].timeout` | number | 2000 | Hook execution timeout in milliseconds |
| `hooks[trigger][].async` | boolean | `true` | Run hook asynchronously (recommended) |

## How Hooks Work

Hooks operate on a fire-and-forget basis with asynchronous execution. They never block Claude Code sessions.

### Execution Flow

1. **Hook Trigger** - Claude Code event occurs (SessionStart, PostToolUse, etc.)
2. **Matcher Check** - Hook matcher evaluates if this tool should be captured
3. **Async Spawn** - Hook script spawned in background with 2-second timeout
4. **Input** - Hook receives JSON data via stdin with context
5. **HTTP Request** - Hook script sends POST/PATCH to DCM API endpoint
6. **Fire-and-Forget** - Claude Code continues immediately, doesn't wait for response
7. **Timeout** - If hook takes >2s, it's terminated to prevent queue buildup

### Hook Input Format (stdin)

All hooks receive JSON via stdin:

```json
{
  "tool_name": "Bash",
  "tool_input": {
    "command": "npm install",
    "timeout": 120000
  },
  "session_id": "sess_abc123def456",
  "cwd": "/home/user/project",
  "timestamp": "2026-02-08T14:30:45.123Z",
  "user_id": "user_123"
}
```

### Hook Blocking Behavior

Hooks are designed to never block:

- **Timeout enforced**: 2-second hard limit per hook
- **Async execution**: Hook runs in background process
- **No return value required**: Claude Code doesn't wait for hook completion
- **Error suppression**: Hook failures don't interrupt main session
- **Queue protection**: Zombie processes cleaned up after timeout

## Automated Setup

DCM provides `install.sh` script to configure hooks automatically.

### Installation Steps

```bash
cd /path/to/claude-dcm
./install.sh

# Script will:
# 1. Verify prerequisites (jq, curl, PostgreSQL)
# 2. Create ~/.claude/hooks directory
# 3. Copy hook scripts with executable permissions
# 4. Merge configuration into ~/.claude/settings.json
# 5. Test API connectivity
# 6. Verify hooks can execute
```

### Manual Hook Installation

If you prefer manual setup:

```bash
# Create hooks directory
mkdir -p ~/.claude/hooks

# Copy hook scripts
cp context-manager/hooks/*.sh ~/.claude/hooks/
chmod +x ~/.claude/hooks/*.sh

# Verify permissions
ls -la ~/.claude/hooks/
```

## TypeScript SDK

DCM provides TypeScript SDKs for programmatic integration.

### REST Client

Located at `context-manager/src/sdk/client.ts`

```typescript
import { DCMClient } from '@dcm/sdk/client';

const client = new DCMClient({
  apiUrl: 'http://localhost:3847',
  sessionId: 'sess_abc123'
});

// Record a tool action
await client.recordAction({
  toolName: 'Bash',
  input: { command: 'npm install' },
  output: 'Installation complete',
  duration: 1500
});

// Get statistics
const stats = await client.getStats({
  sessionId: 'sess_abc123',
  groupBy: 'tool'
});

// Suggest next tool based on context
const suggestion = await client.suggestTool({
  context: 'Compiling TypeScript project',
  availableTools: ['Bash', 'Edit', 'Read']
});

// Send message to collaborators
await client.sendMessage({
  type: 'milestone',
  content: 'Deployment complete',
  priority: 'high'
});

// Retrieve context for decision making
const context = await client.getContext({
  depth: 3,  // Last 3 actions
  includeMetadata: true
});
```

### REST Client Methods

| Method | Signature | Returns | Purpose |
|--------|-----------|---------|---------|
| `recordAction()` | `(action: Action) => Promise<void>` | - | Log tool invocation |
| `getStats()` | `(filter: StatsFilter) => Promise<Stats>` | Object | Query aggregate statistics |
| `suggestTool()` | `(ctx: Context) => Promise<Suggestion>` | Object | Get AI recommendation for next tool |
| `sendMessage()` | `(msg: Message) => Promise<void>` | - | Broadcast message to session |
| `getContext()` | `(opts: ContextOpts) => Promise<Context>` | Object | Retrieve recent action history |

### WebSocket Client

Located at `context-manager/src/sdk/ws-client.ts`

```typescript
import { DCMWebSocketClient } from '@dcm/sdk/ws-client';

const wsClient = new DCMWebSocketClient({
  url: 'ws://localhost:3849',
  sessionId: 'sess_abc123'
});

// Connect and subscribe to channels
await wsClient.connect();

wsClient.on('action', (action) => {
  console.log(`Tool used: ${action.toolName}`);
});

wsClient.on('agent', (event) => {
  console.log(`Agent spawned: ${event.agentName}`);
});

wsClient.on('alert', (alert) => {
  console.error(`ALERT: ${alert.message}`);
});

// Auto-reconnection with exponential backoff
wsClient.on('reconnect', (attempt) => {
  console.log(`Reconnecting... attempt ${attempt}`);
});

// Send message via WebSocket
wsClient.send('action', {
  toolName: 'Bash',
  command: 'npm test'
});

// Disconnect when done
await wsClient.disconnect();
```

### WebSocket Features

- **Auto-reconnect** with exponential backoff (1s, 2s, 4s, 8s, max 30s)
- **Channel subscriptions** (action, agent, alert, subtask, etc.)
- **Typed event handlers** with TypeScript support
- **Heartbeat ping/pong** to detect stale connections
- **Message buffering** during reconnection

## Data Flow Diagram

The complete data pipeline from Claude Code to the dashboard:

```
┌──────────────────┐
│  Claude Code     │
│  Tool Execution  │
└────────┬─────────┘
         │
         │ SessionStart/PostToolUse events
         │
         ▼
┌──────────────────────────────────────────────────────────────────┐
│  Hook Scripts (async, fire-and-forget, 2s timeout)               │
│  ├─ track-session.sh                                             │
│  ├─ track-action.sh (all tools)                                  │
│  ├─ track-agent.sh (Task tool)                                   │
│  └─ track-agent-end.sh (Task completion)                         │
└────────┬─────────────────────────────────────────────────────────┘
         │
         │ HTTP POST/PATCH requests
         │
         ▼
┌──────────────────────────────────────────┐
│  DCM API (Express.js)                    │
│  Port 3847                               │
│  Endpoints:                              │
│  ├─ POST /api/actions                    │
│  ├─ POST /api/subtasks                   │
│  ├─ POST /api/sessions                   │
│  ├─ PATCH /api/subtasks/{id}            │
│  └─ PATCH /api/sessions/{id}            │
└────────┬─────────────────────────────────┘
         │
         │ Validation + data normalization
         │
         ▼
┌──────────────────────────────────────────┐
│  PostgreSQL Database                     │
│  Tables:                                 │
│  ├─ sessions                             │
│  ├─ actions                              │
│  ├─ subtasks                             │
│  ├─ context_entries                      │
│  └─ audit_log                            │
└────────┬─────────────────────────────────┘
         │
         │ LISTEN/NOTIFY (real-time)
         │
         ▼
┌──────────────────────────────────────────┐
│  WebSocket Server (ws://localhost:3849)  │
│  Channels:                               │
│  ├─ action                               │
│  ├─ agent                                │
│  ├─ alert                                │
│  ├─ subtask                              │
│  └─ session                              │
└────────┬─────────────────────────────────┘
         │
         │ Real-time updates
         │
         ▼
┌──────────────────────────────────────────┐
│  Dashboard (React, port 3848)            │
│  ├─ Live feed of tool executions         │
│  ├─ Agent tree view                      │
│  ├─ Session timeline                     │
│  ├─ Performance metrics                  │
│  └─ Alerts & anomalies                   │
└──────────────────────────────────────────┘
```

## Manual Hook Test

To verify the hook pipeline is working, send synthetic events using curl and echo.

### Test Session Creation

```bash
# Send to track-session.sh stdin
echo '{
  "tool_name": "SessionStart",
  "session_id": "test_sess_001",
  "cwd": "/home/user/project",
  "timestamp": "2026-02-08T14:30:00Z"
}' | bash ~/.claude/hooks/track-session.sh
```

### Test Tool Action

```bash
# Send to track-action.sh stdin
echo '{
  "tool_name": "Bash",
  "tool_input": {
    "command": "npm install",
    "timeout": 120000
  },
  "session_id": "test_sess_001",
  "cwd": "/home/user/project",
  "timestamp": "2026-02-08T14:30:15Z"
}' | bash ~/.claude/hooks/track-action.sh
```

### Test Agent Spawning

```bash
# Send to track-agent.sh stdin
echo '{
  "tool_name": "Task",
  "tool_input": {
    "skill": "clean-code",
    "args": "/home/user/project/src/index.ts"
  },
  "session_id": "test_sess_001",
  "cwd": "/home/user/project",
  "timestamp": "2026-02-08T14:30:30Z"
}' | bash ~/.claude/hooks/track-agent.sh
```

### Verify API Responses

```bash
# Check if session was created
curl http://localhost:3847/api/sessions/test_sess_001

# Check if actions were recorded
curl http://localhost:3847/api/sessions/test_sess_001/actions

# Check if subtasks were created
curl http://localhost:3847/api/sessions/test_sess_001/subtasks
```

### Debug Hook Execution

If hooks aren't firing, check:

1. **Hook script permissions**
   ```bash
   ls -la ~/.claude/hooks/*.sh
   # Should show: -rwxr-xr-x (755 permissions)
   ```

2. **Hook script content**
   ```bash
   head -n 5 ~/.claude/hooks/track-action.sh
   # Should start with #!/bin/bash
   ```

3. **API connectivity**
   ```bash
   curl -v http://localhost:3847/api/health
   # Should return 200 OK
   ```

4. **jq availability in hook context**
   ```bash
   ~/.claude/hooks/track-action.sh <<< '{}'
   # Should not error about missing jq
   ```

5. **Claude Code hook configuration**
   ```bash
   cat ~/.claude/settings.json | jq '.hooks'
   # Should show configured hooks with correct matchers
   ```

## Troubleshooting

### Common Issues

**Issue: "connection refused" on port 3847**
- Verify DCM API is running: `curl http://localhost:3847/api/health`
- Check if port is in use: `lsof -i :3847`
- Review DCM logs for startup errors

**Issue: Hooks not executing**
- Verify hook files have executable permission: `chmod +x ~/.claude/hooks/*.sh`
- Check `~/.claude/settings.json` has correct hook paths
- Ensure `jq` is installed and in PATH: `which jq`

**Issue: WebSocket connection fails**
- Verify WebSocket server is running on port 3849
- Check firewall allows WebSocket connections
- Review browser console for CORS errors

**Issue: Actions not appearing in dashboard**
- Verify API received the action: Check DCM API logs
- Check database connectivity: `psql -U dcm -d claude_dcm -c "SELECT COUNT(*) FROM actions;"`
- Verify WebSocket channel subscription: Check browser dev tools Network tab

## Next Steps

- [[Getting-Started]] - Quick start guide for DCM
- [[API-Reference]] - Complete API endpoint documentation
- [[WebSocket-Protocol]] - Real-time communication protocol details
- [[Dashboard-Guide]] - Using the web dashboard for monitoring
- [[CLI-Tools]] - Command-line utilities for DCM interaction

## Additional Resources

- DCM Repository: `https://github.com/user/claude-dcm`
- Issue Tracker: `https://github.com/user/claude-dcm/issues`
- Contributing Guide: `CONTRIBUTING.md`
- License: MIT
