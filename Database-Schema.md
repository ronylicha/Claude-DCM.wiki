# Database Schema

PostgreSQL 16 with pgcrypto extension. Database name: `claude_context`.

## Tables (10)

### projects

Project registry, keyed by filesystem path.

| Column | Type | Notes |
|--------|------|-------|
| `id` | UUID PK | `gen_random_uuid()` |
| `path` | TEXT UNIQUE | Absolute filesystem path |
| `name` | TEXT | Human-readable name |
| `metadata` | JSONB | Arbitrary key-value pairs |
| `created_at` | TIMESTAMPTZ | Auto |
| `updated_at` | TIMESTAMPTZ | Auto (trigger) |

### requests

User prompts that initiate work.

| Column | Type | Notes |
|--------|------|-------|
| `id` | UUID PK | |
| `project_id` | UUID FK → projects | CASCADE delete |
| `session_id` | TEXT | Claude Code session ID |
| `prompt` | TEXT | The user prompt text |
| `prompt_type` | TEXT | feature, debug, explain, search, refactor, test, review, other |
| `status` | TEXT | active, completed, failed, cancelled |
| `metadata` | JSONB | |
| `created_at` | TIMESTAMPTZ | |
| `completed_at` | TIMESTAMPTZ | |

### task_lists

Waves of objectives within a request.

| Column | Type | Notes |
|--------|------|-------|
| `id` | UUID PK | |
| `request_id` | UUID FK → requests | CASCADE delete |
| `name` | TEXT | Display name (e.g., "Wave 1 - Backend") |
| `wave_number` | INTEGER | Wave index (0-based) |
| `status` | TEXT | pending, running, completed, failed, blocked |
| `created_at` | TIMESTAMPTZ | |
| `completed_at` | TIMESTAMPTZ | |

### subtasks

Individual agent assignments within a wave.

| Column | Type | Notes |
|--------|------|-------|
| `id` | UUID PK | |
| `task_list_id` | UUID FK → task_lists | CASCADE delete |
| `agent_type` | TEXT | Role: backend-laravel, frontend-react, etc. |
| `agent_id` | TEXT | Unique agent instance ID |
| `description` | TEXT | What the subtask should accomplish |
| `status` | TEXT | pending, running, paused, blocked, completed, failed |
| `blocked_by` | UUID[] | IDs of blocking subtasks |
| `context_snapshot` | JSONB | Context at creation time |
| `result` | JSONB | Outcome data on completion |
| `created_at` | TIMESTAMPTZ | |
| `started_at` | TIMESTAMPTZ | |
| `completed_at` | TIMESTAMPTZ | |

### actions

Every tool invocation. Highest-volume table.

| Column | Type | Notes |
|--------|------|-------|
| `id` | UUID PK | |
| `subtask_id` | UUID FK → subtasks | CASCADE delete |
| `tool_name` | TEXT | Read, Write, Bash, Task, etc. |
| `tool_type` | TEXT | builtin, agent, skill, command, mcp |
| `input` | BYTEA | Compressed tool input |
| `output` | BYTEA | Compressed tool output |
| `file_paths` | TEXT[] | Files involved |
| `exit_code` | INTEGER | 0 = success |
| `duration_ms` | INTEGER | Execution time |
| `metadata` | JSONB | Session ID, project path, etc. |
| `created_at` | TIMESTAMPTZ | |

### sessions

Claude Code session lifecycle.

| Column | Type | Notes |
|--------|------|-------|
| `id` | TEXT PK | Client-provided session ID |
| `project_id` | UUID FK → projects | |
| `started_at` | TIMESTAMPTZ | |
| `ended_at` | TIMESTAMPTZ | NULL = active |
| `total_tools_used` | INTEGER | Counter |
| `total_success` | INTEGER | Counter |
| `total_errors` | INTEGER | Counter |

### keyword_tool_scores

Routing intelligence. Accumulates keyword-tool correlations.

| Column | Type | Notes |
|--------|------|-------|
| `id` | SERIAL PK | |
| `keyword` | TEXT | Extracted keyword |
| `tool_name` | TEXT | UNIQUE(keyword, tool_name) |
| `tool_type` | TEXT | |
| `score` | REAL | Weighted score (0.1-5.0) |
| `usage_count` | INTEGER | |
| `success_count` | INTEGER | |
| `last_used` | TIMESTAMPTZ | |

### agent_messages

Inter-agent pub/sub messages.

| Column | Type | Notes |
|--------|------|-------|
| `id` | UUID PK | |
| `project_id` | UUID FK → projects | CASCADE delete |
| `from_agent_id` | TEXT | Sender |
| `to_agent_id` | TEXT | NULL = broadcast |
| `message_type` | TEXT | info, request, response, notification |
| `topic` | TEXT | task.created, context.request, etc. |
| `payload` | JSONB | Message content |
| `read_by` | TEXT[] | Agent IDs that have read this |
| `created_at` | TIMESTAMPTZ | |
| `expires_at` | TIMESTAMPTZ | Auto-cleanup when expired |

### agent_contexts

Agent context snapshots for recovery after compacts.

| Column | Type | Notes |
|--------|------|-------|
| `id` | UUID PK | |
| `project_id` | UUID FK → projects | CASCADE delete |
| `agent_id` | TEXT | UNIQUE(project_id, agent_id) |
| `agent_type` | TEXT | |
| `role_context` | JSONB | Role-specific context |
| `skills_to_restore` | TEXT[] | Skills to reload |
| `tools_used` | TEXT[] | Tools this agent has used |
| `progress_summary` | TEXT | Human-readable summary |
| `last_updated` | TIMESTAMPTZ | Auto (trigger) |

### schema_version

Schema migration tracking.

| Column | Type | Notes |
|--------|------|-------|
| `version` | TEXT PK | Current: `2.0.0` |
| `applied_at` | TIMESTAMPTZ | |

## Views (4)

| View | Purpose |
|------|---------|
| `v_actions_full` | Full hierarchy JOIN: action → subtask → task → request → project |
| `v_active_agents` | Currently running agents with action counts |
| `v_unread_messages` | Non-expired messages, ordered by recency |
| `v_project_stats` | Aggregate stats per project (requests, actions, success rate, avg duration) |

## Indexes

### B-tree (16)

Requests: `project_id`, `session_id`, `status`
Subtasks: `status`, `(agent_type, agent_id)`, `task_list_id`
Actions: `tool_name`, `created_at DESC`, `subtask_id`, `tool_type`
Messages: `project_id`, `to_agent_id`, `topic`, `created_at DESC`
Keywords: `keyword`, `tool_name`
Contexts: `(project_id, agent_type)`, `agent_id`
Sessions: `project_id`, `started_at DESC`

### GIN (5)

JSONB indexes for: `projects.metadata`, `requests.metadata`, `actions.metadata`, `agent_messages.payload`, `agent_contexts.role_context`

## Entity Hierarchy

```
project
  → session (1:N)
  → request (user prompt, 1:N)
    → task_list (wave, 1:N)
      → subtask (agent assignment, 1:N)
        → action (tool call, 1:N)
```

All delete operations cascade down the hierarchy.

## API-Level Abstractions

Two features use inline SQL queries without dedicated tables:
- **Subscriptions** -- managed via the subscriptions API, stored in `agent_messages` with topic filtering
- **Blocking** -- managed via the blocking API, stored in `agent_messages` with type filtering
