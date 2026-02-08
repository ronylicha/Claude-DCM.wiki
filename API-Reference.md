# DCM API Reference

## Overview

**DCM (Distributed Context Manager)** version 2.0.0 provides a RESTful API for managing distributed agent contexts, sessions, and request workflows.

- **Base URL**: `http://localhost:3847`
- **Protocol**: HTTP/JSON
- **Authentication**: None required for REST endpoints (WebSocket uses token for subscriptions)
- **Status Page**: `GET /health` for system availability

## Conventions

### Content Type
All requests and responses use `application/json` unless otherwise specified.

```
Content-Type: application/json
Accept: application/json
```

### Identifiers
- **IDs**: UUIDs (v4) unless specified otherwise
- **Project Paths**: Strings (file paths or identifiers)
- **Timestamps**: ISO 8601 format with timezone (e.g., `2024-12-08T10:30:45.000Z`)

### Pagination
Supported on list endpoints via query parameters:

| Parameter | Type | Default | Max |
|-----------|------|---------|-----|
| `limit` | integer | 100 | 1000 |
| `offset` | integer | 0 | N/A |

Example: `GET /api/actions?limit=50&offset=100`

### Response Status Codes
- **200 OK**: Successful retrieval
- **201 Created**: Successful creation
- **204 No Content**: Successful deletion (empty body)
- **400 Bad Request**: Invalid input
- **404 Not Found**: Resource not found
- **409 Conflict**: State conflict (e.g., duplicate unique key)
- **500 Internal Server Error**: Server error

## Error Format

All error responses follow a consistent JSON structure:

```json
{
  "error": "Validation failed",
  "details": {
    "field_name": ["error message 1", "error message 2"]
  },
  "code": 400
}
```

### Error Codes Reference

| Code | Scenario |
|------|----------|
| 400 | Validation error, missing required field, invalid format |
| 404 | Resource not found by ID or path |
| 409 | Unique constraint violation, state conflict |
| 500 | Internal server error (check logs) |

---

## Health & System

### Health Check
```
GET /health
```
Basic liveness check.

**Response**: 200 OK
```json
{
  "status": "ok"
}
```

**Curl**:
```bash
curl http://localhost:3847/health
```

---

### System Stats
```
GET /api/stats
```
Retrieve overall system statistics (agent count, request count, etc.).

**Response**: 200 OK
```json
{
  "total_agents": 42,
  "total_projects": 8,
  "total_requests": 1250,
  "total_actions": 5643,
  "timestamp": "2024-12-08T10:30:45.000Z"
}
```

---

## Projects

Projects represent logical groupings within DCM. Identified by path or ID.

### Create or Update Project (Upsert)
```
POST /api/projects
```
Creates a new project or updates if path exists.

**Request Body**:
```json
{
  "path": "/app/user-service",
  "name": "User Service",
  "description": "Manages user authentication"
}
```

**Response**: 201 Created
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "path": "/app/user-service",
  "name": "User Service",
  "description": "Manages user authentication",
  "created_at": "2024-12-08T10:30:45.000Z",
  "updated_at": "2024-12-08T10:30:45.000Z"
}
```

**Curl**:
```bash
curl -X POST http://localhost:3847/api/projects \
  -H "Content-Type: application/json" \
  -d '{
    "path": "/app/user-service",
    "name": "User Service",
    "description": "Manages user authentication"
  }'
```

---

### List Projects
```
GET /api/projects
```
List all projects with pagination.

**Query Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| `limit` | integer | Results per page (default: 100) |
| `offset` | integer | Pagination offset (default: 0) |

**Response**: 200 OK
```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "path": "/app/user-service",
      "name": "User Service",
      "created_at": "2024-12-08T10:30:45.000Z"
    }
  ],
  "total": 5,
  "limit": 100,
  "offset": 0
}
```

---

### Get Project by Path
```
GET /api/projects/by-path?path=VALUE
```
Retrieve a single project by its path.

**Query Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `path` | string | Yes | Project path (e.g., `/app/user-service`) |

**Response**: 200 OK
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "path": "/app/user-service",
  "name": "User Service",
  "description": "Manages user authentication",
  "created_at": "2024-12-08T10:30:45.000Z"
}
```

**Curl**:
```bash
curl "http://localhost:3847/api/projects/by-path?path=/app/user-service"
```

---

### Get Project by ID
```
GET /api/projects/:id
```
Retrieve a single project by UUID.

**Response**: 200 OK
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "path": "/app/user-service",
  "name": "User Service",
  "created_at": "2024-12-08T10:30:45.000Z"
}
```

---

### Update Project
```
PUT /api/projects/:id
```
Update project metadata.

**Request Body**:
```json
{
  "name": "User Service v2",
  "description": "Updated description"
}
```

**Response**: 200 OK
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "path": "/app/user-service",
  "name": "User Service v2",
  "updated_at": "2024-12-08T10:35:00.000Z"
}
```

---

### Delete Project
```
DELETE /api/projects/:id
```
Delete a project and its associated data.

**Response**: 204 No Content

---

## Sessions

Sessions represent agent work contexts.

### List Sessions
```
GET /api/sessions
```
List all sessions with pagination.

**Query Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| `limit` | integer | Results per page (default: 100) |
| `offset` | integer | Pagination offset |

**Response**: 200 OK
```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440001",
      "agent_id": "agent-123",
      "project_id": "550e8400-e29b-41d4-a716-446655440000",
      "context": {"key": "value"},
      "created_at": "2024-12-08T10:30:45.000Z"
    }
  ],
  "total": 25
}
```

---

### Get Session Stats
```
GET /api/sessions/stats
```
Retrieve aggregated session statistics.

**Response**: 200 OK
```json
{
  "total_sessions": 42,
  "active_sessions": 15,
  "sessions_by_agent": {
    "agent-123": 5,
    "agent-124": 10
  }
}
```

---

### Get Session by ID
```
GET /api/sessions/:id
```
Retrieve a single session.

**Response**: 200 OK
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440001",
  "agent_id": "agent-123",
  "project_id": "550e8400-e29b-41d4-a716-446655440000",
  "context": {"step": "processing", "count": 5},
  "created_at": "2024-12-08T10:30:45.000Z",
  "updated_at": "2024-12-08T10:35:00.000Z"
}
```

---

### Update Session
```
PUT /api/sessions/:id
```
Update session context or metadata.

**Request Body**:
```json
{
  "context": {"step": "completed", "count": 10}
}
```

**Response**: 200 OK
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440001",
  "agent_id": "agent-123",
  "context": {"step": "completed", "count": 10},
  "updated_at": "2024-12-08T10:40:00.000Z"
}
```

---

### Delete Session
```
DELETE /api/sessions/:id
```
Delete a session.

**Response**: 204 No Content

---

## Actions

Actions are discrete events created by agents. Auto-creates session/project if needed.

### Create Action
```
POST /api/actions
```
Create a new action. Automatically creates parent session and project if missing.

**Request Body**:
```json
{
  "agent_id": "agent-123",
  "project_path": "/app/user-service",
  "action_type": "query",
  "input": {"question": "What is the user count?"},
  "output": {"count": 1520}
}
```

**Response**: 201 Created
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440002",
  "agent_id": "agent-123",
  "project_id": "550e8400-e29b-41d4-a716-446655440000",
  "action_type": "query",
  "input": {"question": "What is the user count?"},
  "output": {"count": 1520},
  "created_at": "2024-12-08T10:30:45.000Z"
}
```

**Curl**:
```bash
curl -X POST http://localhost:3847/api/actions \
  -H "Content-Type: application/json" \
  -d '{
    "agent_id": "agent-123",
    "project_path": "/app/user-service",
    "action_type": "query",
    "input": {"question": "What is the user count?"},
    "output": {"count": 1520}
  }'
```

---

### List Actions
```
GET /api/actions
```
List all actions with pagination.

**Query Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| `limit` | integer | Results per page (default: 100) |
| `offset` | integer | Pagination offset |

**Response**: 200 OK
```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440002",
      "agent_id": "agent-123",
      "action_type": "query",
      "created_at": "2024-12-08T10:30:45.000Z"
    }
  ],
  "total": 256
}
```

---

### Get Hourly Action Stats
```
GET /api/actions/hourly
```
Retrieve action counts aggregated by hour.

**Response**: 200 OK
```json
{
  "data": [
    {
      "hour": "2024-12-08T10:00:00.000Z",
      "count": 42
    },
    {
      "hour": "2024-12-08T11:00:00.000Z",
      "count": 58
    }
  ]
}
```

---

### Get Action by ID
```
GET /api/actions/:id
```
Retrieve a single action.

**Response**: 200 OK
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440002",
  "agent_id": "agent-123",
  "project_id": "550e8400-e29b-41d4-a716-446655440000",
  "action_type": "query",
  "input": {"question": "What is the user count?"},
  "output": {"count": 1520},
  "created_at": "2024-12-08T10:30:45.000Z"
}
```

---

### Delete Action
```
DELETE /api/actions/:id
```
Delete an action.

**Response**: 204 No Content

---

## Requests

Requests represent agent requests or tasks.

### Create Request
```
POST /api/requests
```
Create a new request.

**Request Body**:
```json
{
  "project_id": "550e8400-e29b-41d4-a716-446655440000",
  "agent_id": "agent-123",
  "request_type": "analysis",
  "prompt": "Analyze the error logs from the last hour",
  "status": "pending"
}
```

**Response**: 201 Created
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440003",
  "project_id": "550e8400-e29b-41d4-a716-446655440000",
  "agent_id": "agent-123",
  "request_type": "analysis",
  "prompt": "Analyze the error logs from the last hour",
  "status": "pending",
  "created_at": "2024-12-08T10:30:45.000Z"
}
```

**Curl**:
```bash
curl -X POST http://localhost:3847/api/requests \
  -H "Content-Type: application/json" \
  -d '{
    "project_id": "550e8400-e29b-41d4-a716-446655440000",
    "agent_id": "agent-123",
    "request_type": "analysis",
    "prompt": "Analyze the error logs"
  }'
```

---

### List Requests by Project
```
GET /api/requests?project_id=VALUE
```
List requests for a specific project.

**Query Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `project_id` | string | Yes | Project UUID |
| `limit` | integer | No | Results per page (default: 100) |
| `offset` | integer | No | Pagination offset |

**Response**: 200 OK
```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440003",
      "project_id": "550e8400-e29b-41d4-a716-446655440000",
      "agent_id": "agent-123",
      "status": "pending",
      "created_at": "2024-12-08T10:30:45.000Z"
    }
  ],
  "total": 18
}
```

---

### Get Request by ID
```
GET /api/requests/:id
```
Retrieve a single request.

**Response**: 200 OK
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440003",
  "project_id": "550e8400-e29b-41d4-a716-446655440000",
  "agent_id": "agent-123",
  "request_type": "analysis",
  "prompt": "Analyze the error logs from the last hour",
  "status": "pending",
  "created_at": "2024-12-08T10:30:45.000Z"
}
```

---

## Tasks

Tasks are sub-units of requests.

### Create Task
```
POST /api/tasks
```
Create a new task for a request.

**Request Body**:
```json
{
  "request_id": "550e8400-e29b-41d4-a716-446655440003",
  "title": "Parse error logs",
  "description": "Extract error patterns from logs",
  "status": "pending"
}
```

**Response**: 201 Created
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440004",
  "request_id": "550e8400-e29b-41d4-a716-446655440003",
  "title": "Parse error logs",
  "description": "Extract error patterns from logs",
  "status": "pending",
  "created_at": "2024-12-08T10:30:45.000Z"
}
```

---

### List Tasks by Request
```
GET /api/tasks?request_id=VALUE
```
List tasks for a specific request.

**Query Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `request_id` | string | Yes | Request UUID |
| `limit` | integer | No | Results per page |
| `offset` | integer | No | Pagination offset |

**Response**: 200 OK
```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440004",
      "request_id": "550e8400-e29b-41d4-a716-446655440003",
      "title": "Parse error logs",
      "status": "pending",
      "created_at": "2024-12-08T10:30:45.000Z"
    }
  ],
  "total": 5
}
```

---

### Get Task by ID
```
GET /api/tasks/:id
```
Retrieve a single task.

**Response**: 200 OK
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440004",
  "request_id": "550e8400-e29b-41d4-a716-446655440003",
  "title": "Parse error logs",
  "description": "Extract error patterns",
  "status": "pending",
  "created_at": "2024-12-08T10:30:45.000Z"
}
```

---

### Update Task
```
PUT /api/tasks/:id
```
Update task status or metadata.

**Request Body**:
```json
{
  "status": "completed",
  "result": {"patterns": ["Timeout", "Connection refused"]}
}
```

**Response**: 200 OK
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440004",
  "status": "completed",
  "result": {"patterns": ["Timeout", "Connection refused"]},
  "updated_at": "2024-12-08T10:45:00.000Z"
}
```

---

## Subtasks

Subtasks are granular units within tasks.

### Create Subtask
```
POST /api/subtasks
```
Create a new subtask for a task.

**Request Body**:
```json
{
  "task_id": "550e8400-e29b-41d4-a716-446655440004",
  "title": "Extract timeout errors",
  "status": "pending"
}
```

**Response**: 201 Created
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440005",
  "task_id": "550e8400-e29b-41d4-a716-446655440004",
  "title": "Extract timeout errors",
  "status": "pending",
  "created_at": "2024-12-08T10:30:45.000Z"
}
```

---

### List Subtasks by Task
```
GET /api/subtasks?task_id=VALUE
```
List subtasks for a specific task.

**Query Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `task_id` | string | Yes | Task UUID |

**Response**: 200 OK
```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440005",
      "task_id": "550e8400-e29b-41d4-a716-446655440004",
      "title": "Extract timeout errors",
      "status": "pending",
      "created_at": "2024-12-08T10:30:45.000Z"
    }
  ],
  "total": 3
}
```

---

### Get Subtask by ID
```
GET /api/subtasks/:id
```
Retrieve a single subtask.

**Response**: 200 OK
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440005",
  "task_id": "550e8400-e29b-41d4-a716-446655440004",
  "title": "Extract timeout errors",
  "status": "pending",
  "created_at": "2024-12-08T10:30:45.000Z"
}
```

---

### Update Subtask
```
PUT /api/subtasks/:id
```
Update subtask status or metadata.

**Request Body**:
```json
{
  "status": "completed"
}
```

**Response**: 200 OK
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440005",
  "status": "completed",
  "updated_at": "2024-12-08T10:50:00.000Z"
}
```

---

## Routing

Intelligent routing and suggestion endpoints.

### Suggest Routing
```
GET /api/routing/suggest?keywords=VALUE
```
Get agent routing suggestions based on keywords.

**Query Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `keywords` | string | Yes | Comma-separated keywords (e.g., `auth,security`) |
| `limit` | integer | No | Max suggestions (default: 5) |

**Response**: 200 OK
```json
{
  "suggestions": [
    {
      "agent_id": "security-agent",
      "match_score": 0.95,
      "reason": "Specialized in security routing"
    },
    {
      "agent_id": "auth-agent",
      "match_score": 0.87,
      "reason": "Handles authentication"
    }
  ]
}
```

**Curl**:
```bash
curl "http://localhost:3847/api/routing/suggest?keywords=auth,security&limit=5"
```

---

### Submit Routing Feedback
```
POST /api/routing/feedback
```
Provide feedback on routing accuracy for model improvement.

**Request Body**:
```json
{
  "keywords": "auth,security",
  "selected_agent_id": "security-agent",
  "was_correct": true,
  "feedback": "Correctly routed to security specialist"
}
```

**Response**: 201 Created
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440006",
  "keywords": "auth,security",
  "selected_agent_id": "security-agent",
  "was_correct": true,
  "created_at": "2024-12-08T10:30:45.000Z"
}
```

---

### Get Routing Scores
```
GET /api/routing/scores
```
Retrieve agent routing accuracy scores.

**Response**: 200 OK
```json
{
  "scores": {
    "security-agent": {
      "accuracy": 0.94,
      "total_routes": 150,
      "correct_routes": 141
    },
    "auth-agent": {
      "accuracy": 0.87,
      "total_routes": 100,
      "correct_routes": 87
    }
  }
}
```

---

## Messages

Real-time messages between agents and the system.

### Send Message
```
POST /api/messages
```
Send a message to an agent or broadcast.

**Request Body**:
```json
{
  "agent_id": "agent-123",
  "type": "task",
  "content": "Analyze logs from error.log",
  "priority": "high"
}
```

**Response**: 201 Created
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440007",
  "agent_id": "agent-123",
  "type": "task",
  "content": "Analyze logs from error.log",
  "priority": "high",
  "created_at": "2024-12-08T10:30:45.000Z",
  "read": false
}
```

**Curl**:
```bash
curl -X POST http://localhost:3847/api/messages \
  -H "Content-Type: application/json" \
  -d '{
    "agent_id": "agent-123",
    "type": "task",
    "content": "Analyze logs from error.log",
    "priority": "high"
  }'
```

---

### Get Messages for Agent
```
GET /api/messages/:agent_id
```
Retrieve messages for a specific agent.

**Query Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| `limit` | integer | Results per page (default: 100) |
| `offset` | integer | Pagination offset |

**Response**: 200 OK
```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440007",
      "agent_id": "agent-123",
      "type": "task",
      "content": "Analyze logs",
      "priority": "high",
      "read": false,
      "created_at": "2024-12-08T10:30:45.000Z"
    }
  ],
  "total": 12,
  "unread_count": 3
}
```

---

### Get Dashboard Messages
```
GET /api/messages
```
Retrieve all messages for dashboard display.

**Response**: 200 OK
```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440007",
      "agent_id": "agent-123",
      "type": "task",
      "content": "Analyze logs",
      "created_at": "2024-12-08T10:30:45.000Z"
    }
  ],
  "total": 256
}
```

---

### Delete Expired Messages
```
DELETE /api/messages/expired
```
Clean up expired messages (older than 7 days by default).

**Response**: 200 OK
```json
{
  "deleted_count": 42
}
```

---

## Subscriptions

Agent subscriptions to topics/updates.

### Create Subscription
```
POST /api/subscriptions
```
Subscribe an agent to updates.

**Request Body**:
```json
{
  "agent_id": "agent-123",
  "topic": "project:550e8400-e29b-41d4-a716-446655440000",
  "include_subtopics": true
}
```

**Response**: 201 Created
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440008",
  "agent_id": "agent-123",
  "topic": "project:550e8400-e29b-41d4-a716-446655440000",
  "include_subtopics": true,
  "created_at": "2024-12-08T10:30:45.000Z"
}
```

---

### Get Agent Subscriptions
```
GET /api/subscriptions/:agent_id
```
Retrieve all subscriptions for an agent.

**Response**: 200 OK
```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440008",
      "agent_id": "agent-123",
      "topic": "project:550e8400-e29b-41d4-a716-446655440000",
      "include_subtopics": true,
      "created_at": "2024-12-08T10:30:45.000Z"
    }
  ],
  "total": 5
}
```

---

### Delete Subscription
```
DELETE /api/subscriptions/:id
```
Unsubscribe from a topic.

**Response**: 204 No Content

---

## Blocking

Manage blocked agents or requests.

### Create Block
```
POST /api/blocking
```
Block an agent or request.

**Request Body**:
```json
{
  "agent_id": "agent-456",
  "reason": "Exceeded rate limit",
  "blocked_until": "2024-12-08T12:30:45.000Z"
}
```

**Response**: 201 Created
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440009",
  "agent_id": "agent-456",
  "reason": "Exceeded rate limit",
  "blocked_until": "2024-12-08T12:30:45.000Z",
  "created_at": "2024-12-08T10:30:45.000Z"
}
```

---

### Delete Block
```
DELETE /api/blocking/:id
```
Remove a block.

**Response**: 204 No Content

---

### Get Agent Blocks
```
GET /api/blocking/:agent_id
```
Check if an agent is blocked and details.

**Response**: 200 OK
```json
{
  "is_blocked": true,
  "blocks": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440009",
      "reason": "Exceeded rate limit",
      "blocked_until": "2024-12-08T12:30:45.000Z",
      "created_at": "2024-12-08T10:30:45.000Z"
    }
  ]
}
```

---

## Context

Manage distributed agent contexts.

### Get Agent Context
```
GET /api/context/:agent_id
```
Retrieve the current context for an agent.

**Response**: 200 OK
```json
{
  "agent_id": "agent-123",
  "context": {
    "current_project": "550e8400-e29b-41d4-a716-446655440000",
    "session_id": "550e8400-e29b-41d4-a716-446655440001",
    "state": "processing",
    "metadata": {
      "request_count": 5,
      "last_action": "2024-12-08T10:30:45.000Z"
    }
  },
  "retrieved_at": "2024-12-08T10:30:45.000Z"
}
```

**Curl**:
```bash
curl http://localhost:3847/api/context/agent-123
```

---

### Restore Compacted Context
```
POST /api/compact/restore
```
Restore a compressed context snapshot.

**Request Body**:
```json
{
  "agent_id": "agent-123",
  "compact_data": "eJytUsFuwjAM/BXLT5wQEhMSFxbbhITYxg0bbNPkFqg1rEkHSPz9XqGbxJoVLr7n53vn+9xRJ..."
}
```

**Response**: 200 OK
```json
{
  "agent_id": "agent-123",
  "context": {
    "current_project": "550e8400-e29b-41d4-a716-446655440000",
    "state": "processing"
  },
  "restored_at": "2024-12-08T10:30:45.000Z"
}
```

---

## Dashboard KPIs

Retrieve key performance indicators for the dashboard.

### Get Dashboard KPIs
```
GET /api/dashboard/kpis
```
Fetch aggregated metrics for dashboard display.

**Response**: 200 OK
```json
{
  "active_agents": 18,
  "total_requests": 1250,
  "avg_completion_time_seconds": 45.3,
  "routing_accuracy": 0.92,
  "message_queue_length": 42,
  "context_size_bytes": 5242880,
  "uptime_percentage": 99.95,
  "last_error": "2024-12-08T09:15:00.000Z"
}
```

**Curl**:
```bash
curl http://localhost:3847/api/dashboard/kpis
```

---

## Agent Contexts

Manage multiple agent contexts at once.

### List Agent Contexts
```
GET /api/agent-contexts
```
Retrieve all agent contexts with pagination.

**Query Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| `limit` | integer | Results per page (default: 100) |
| `offset` | integer | Pagination offset |

**Response**: 200 OK
```json
{
  "data": [
    {
      "agent_id": "agent-123",
      "context": {"state": "idle"},
      "last_updated": "2024-12-08T10:30:45.000Z"
    },
    {
      "agent_id": "agent-124",
      "context": {"state": "processing"},
      "last_updated": "2024-12-08T10:35:00.000Z"
    }
  ],
  "total": 42
}
```

---

### Get Agent Contexts Stats
```
GET /api/agent-contexts/stats
```
Retrieve aggregated statistics on agent contexts.

**Response**: 200 OK
```json
{
  "total_agents": 42,
  "agents_idle": 25,
  "agents_processing": 15,
  "agents_blocked": 2,
  "avg_context_size_bytes": 124587,
  "max_context_size_bytes": 2097152
}
```

---

## Hierarchy

Project and session hierarchy retrieval.

### Get Project Hierarchy
```
GET /api/hierarchy/:project_id
```
Retrieve the full hierarchy (sessions, requests, tasks, subtasks) for a project.

**Response**: 200 OK
```json
{
  "project_id": "550e8400-e29b-41d4-a716-446655440000",
  "project_name": "User Service",
  "sessions": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440001",
      "agent_id": "agent-123",
      "requests": [
        {
          "id": "550e8400-e29b-41d4-a716-446655440003",
          "title": "Analyze errors",
          "tasks": [
            {
              "id": "550e8400-e29b-41d4-a716-446655440004",
              "title": "Parse logs",
              "subtasks": []
            }
          ]
        }
      ]
    }
  ]
}
```

---

## Authentication

Authentication token management.

### Get Auth Token
```
POST /api/auth/token
```
Generate or refresh authentication token (for WebSocket subscriptions or future use).

**Request Body**:
```json
{
  "agent_id": "agent-123"
}
```

**Response**: 201 Created
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expires_in": 3600,
  "expires_at": "2024-12-08T11:30:45.000Z"
}
```

---

## Cleanup

Data cleanup and maintenance operations.

### Delete Cleanup Stats
```
DELETE /api/cleanup/stats
```
Trigger cleanup of old statistics and archived data.

**Response**: 200 OK
```json
{
  "records_deleted": 1245,
  "bytes_freed": 5242880,
  "cleanup_duration_ms": 523,
  "next_cleanup_at": "2024-12-09T10:30:00.000Z"
}
```

---

## WebSocket Events

DCM provides real-time updates via WebSocket at `ws://localhost:3849`.

Connection requires authentication token from `/api/auth/token`.

**Supported Events**:
- `action:created` - New action created
- `message:received` - Message delivered
- `context:updated` - Agent context changed
- `subscription:triggered` - Subscribed topic updated
- `block:applied` - Agent blocked
- `routing:suggested` - Routing decision made

---

## Related Documentation

- [[Architecture]] - System design and components
- [[Database-Schema]] - Data model and relationships
- [[WebSocket-Events]] - Real-time event specifications
- [[Dashboard-Setup]] - Dashboard configuration guide
