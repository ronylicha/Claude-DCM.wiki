# DCM TypeScript SDK Reference

## Overview

The DCM TypeScript SDK provides programmatic access to the DCM (Dynamic Context Manager) REST API and WebSocket server. It enables agents and applications to:

- Record and track tool actions
- Query project statistics and metadata
- Receive real-time event streams
- Route queries based on keyword intelligence
- Enable inter-agent communication
- Manage context lifecycle

The SDK is located in `context-manager/src/sdk/` and is part of the main context-manager package.

## Installation

### Prerequisites

- Node.js 18+ or Bun runtime
- DCM API server running on `http://localhost:3847` (or custom base URL)

### Setup

```bash
cd context-manager
bun install
```

The SDK exports are available immediately after installation:

```typescript
import { DCMClient } from "./src/sdk/client";
import { DCMWebSocketClient } from "./src/sdk/ws-client";
```

## REST Client (DCMClient)

The REST client provides synchronous access to the DCM API endpoints.

### Import

```typescript
import { DCMClient } from "./context-manager/src/sdk/client";
```

### Constructor

```typescript
const client = new DCMClient(baseUrl?: string);
```

**Parameters:**
- `baseUrl` (optional): API base URL. Defaults to `http://localhost:3847`

**Example:**

```typescript
// Using default
const client = new DCMClient();

// Using custom URL
const client = new DCMClient("https://dcm.api.example.com");
```

### Methods

#### recordAction(action)

Log a tool execution action to DCM. Enables tracking of what each agent/tool does.

**Parameters:**
```typescript
action: {
  tool_name: string;        // Name of the tool executed
  tool_type: string;        // Type: "skill", "agent", "integration"
  session_id: string;       // Session ID for tracking
  exit_code: number;        // 0 = success, non-zero = failure
  input_preview: string;    // Summary of input provided
  output_preview: string;   // Summary of output produced
  duration_ms: number;      // Execution time in milliseconds
  metadata?: Record<string, any>; // Additional context
}
```

**Example:**

```typescript
await client.recordAction({
  tool_name: "search-documents",
  tool_type: "skill",
  session_id: "session-123",
  exit_code: 0,
  input_preview: "query='typescript sdk'",
  output_preview: "Found 42 results",
  duration_ms: 1250,
  metadata: { query_type: "keyword", result_count: 42 }
});
```

#### getStats()

Retrieve global DCM statistics.

**Returns:**
```typescript
{
  total_actions: number;
  total_sessions: number;
  total_projects: number;
  avg_action_duration_ms: number;
  last_update: string;
}
```

**Example:**

```typescript
const stats = await client.getStats();
console.log(`Total actions recorded: ${stats.total_actions}`);
```

#### getProjects()

List all projects in DCM.

**Returns:**
```typescript
Array<{
  id: string;
  name: string;
  description?: string;
  created_at: string;
  updated_at: string;
}>
```

**Example:**

```typescript
const projects = await client.getProjects();
projects.forEach(p => console.log(`- ${p.name} (${p.id})`));
```

#### getProject(id)

Retrieve details for a specific project.

**Parameters:**
- `id`: Project identifier

**Returns:**
```typescript
{
  id: string;
  name: string;
  description?: string;
  config: Record<string, any>;
  created_at: string;
  updated_at: string;
}
```

**Example:**

```typescript
const project = await client.getProject("dcm-core");
console.log(`Project: ${project.name}`);
```

#### getSessions(params?)

List sessions with optional filtering.

**Parameters:**
```typescript
{
  project_id?: string;
  limit?: number;
  offset?: number;
  status?: "active" | "completed" | "failed";
}
```

**Returns:**
```typescript
Array<{
  id: string;
  project_id: string;
  agent_id: string;
  status: string;
  created_at: string;
  updated_at: string;
  action_count: number;
}>
```

**Example:**

```typescript
const sessions = await client.getSessions({
  project_id: "dcm-core",
  limit: 10,
  status: "active"
});
```

#### getActions(params?)

List actions with optional filtering.

**Parameters:**
```typescript
{
  session_id?: string;
  tool_name?: string;
  limit?: number;
  offset?: number;
  from?: string;  // ISO 8601 timestamp
  to?: string;    // ISO 8601 timestamp
}
```

**Returns:**
```typescript
Array<{
  id: string;
  session_id: string;
  tool_name: string;
  tool_type: string;
  exit_code: number;
  input_preview: string;
  output_preview: string;
  duration_ms: number;
  created_at: string;
  metadata?: Record<string, any>;
}>
```

**Example:**

```typescript
const actions = await client.getActions({
  tool_name: "search-documents",
  limit: 5
});
```

#### suggestTool(keywords)

Get routing suggestions based on keywords. Leverages DCM's intelligence to recommend which tool to use.

**Parameters:**
- `keywords`: Array of strings describing the task

**Returns:**
```typescript
Array<{
  tool_name: string;
  score: number;        // 0-100 confidence
  category: string;
  description: string;
}>
```

**Example:**

```typescript
const suggestions = await client.suggestTool(["analyze", "code", "security"]);
// Returns: [{ tool_name: "security-analyzer", score: 95, ... }]
```

#### submitFeedback(keyword, tool_name, score_delta)

Provide feedback to improve routing intelligence.

**Parameters:**
- `keyword`: The keyword/query
- `tool_name`: The tool used
- `score_delta`: Score change (-5 to +5, where positive = good match)

**Example:**

```typescript
// Tool worked well
await client.submitFeedback("typescript", "code-analyzer", +3);

// Tool was poor fit
await client.submitFeedback("deploy", "document-search", -2);
```

#### sendMessage(from_agent, to_agent, message_type, payload)

Send a message from one agent to another.

**Parameters:**
- `from_agent`: Sender agent ID
- `to_agent`: Recipient agent ID
- `message_type`: Type of message ("request", "response", "notification", etc.)
- `payload`: Message content (any serializable object)

**Example:**

```typescript
await client.sendMessage(
  "agent-auth",
  "agent-processor",
  "request",
  { task_id: "123", priority: "high" }
);
```

#### getMessages(agent_id)

Poll messages for an agent.

**Parameters:**
- `agent_id`: Agent to receive messages for

**Returns:**
```typescript
Array<{
  id: string;
  from_agent: string;
  to_agent: string;
  message_type: string;
  payload: Record<string, any>;
  created_at: string;
}>
```

**Example:**

```typescript
const messages = await client.getMessages("agent-processor");
for (const msg of messages) {
  console.log(`Message from ${msg.from_agent}: ${msg.message_type}`);
}
```

#### getContext(agent_id)

Generate a context brief for an agent (snapshot of state).

**Parameters:**
- `agent_id`: Agent identifier

**Returns:**
```typescript
{
  agent_id: string;
  sessions_active: number;
  recent_actions: Array<{...}>;
  routing_preferences: Record<string, number>;
  memory_usage: number;
  timestamp: string;
}
```

**Example:**

```typescript
const context = await client.getContext("agent-search");
console.log(`Active sessions: ${context.sessions_active}`);
```

#### restoreContext(agent_id, context_data)

Restore agent context (after compaction or recovery).

**Parameters:**
- `agent_id`: Agent identifier
- `context_data`: Previously exported context object

**Example:**

```typescript
const saved = { /* context object */ };
await client.restoreContext("agent-search", saved);
```

#### getHierarchy(project_id)

Retrieve complete project hierarchy (agents, tools, relationships).

**Parameters:**
- `project_id`: Project identifier

**Returns:**
```typescript
{
  project_id: string;
  agents: Array<{
    id: string;
    name: string;
    role: string;
    dependencies: string[];
  }>;
  tools: Array<{
    id: string;
    name: string;
    category: string;
    agents_using: string[];
  }>;
  integrations: Array<{
    id: string;
    name: string;
    status: string;
  }>;
}
```

**Example:**

```typescript
const hierarchy = await client.getHierarchy("dcm-core");
console.log(`Agents: ${hierarchy.agents.length}`);
console.log(`Tools: ${hierarchy.tools.length}`);
```

#### getAuthToken(agent_id)

Generate a temporary WebSocket authentication token for an agent.

**Parameters:**
- `agent_id`: Agent identifier

**Returns:**
```typescript
{
  token: string;
  expires_at: string;
  ws_url: string;
}
```

**Example:**

```typescript
const auth = await client.getAuthToken("agent-processor");
const wsClient = new DCMWebSocketClient(auth.ws_url, {
  authToken: auth.token
});
```

## WebSocket Client (DCMWebSocketClient)

The WebSocket client provides real-time, bidirectional communication with DCM.

### Import

```typescript
import { DCMWebSocketClient } from "./context-manager/src/sdk/ws-client";
```

### Constructor

```typescript
const wsClient = new DCMWebSocketClient(wsUrl: string, options?: WSClientOptions);
```

**Parameters:**
```typescript
interface WSClientOptions {
  channels?: string[];           // Channels to subscribe to on connect
  onEvent?: (event: any) => void; // Event callback
  authToken?: string;            // Auth token from getAuthToken()
  reconnect?: boolean;           // Enable auto-reconnect (default: true)
  maxRetries?: number;           // Max reconnection attempts (default: 5)
  heartbeatInterval?: number;    // Heartbeat ms (default: 30000)
}
```

**Example:**

```typescript
const wsClient = new DCMWebSocketClient("ws://localhost:3849", {
  channels: ["actions", "agents"],
  authToken: "eyJhbGc...",
  reconnect: true,
  maxRetries: 5
});
```

### Methods

#### connect()

Establish WebSocket connection.

**Returns:** Promise<void>

**Example:**

```typescript
await wsClient.connect();
console.log("Connected to DCM");
```

#### disconnect()

Close the WebSocket connection gracefully.

**Returns:** Promise<void>

**Example:**

```typescript
await wsClient.disconnect();
console.log("Disconnected");
```

#### subscribe(channels)

Subscribe to one or more channels.

**Parameters:**
- `channels`: Array of channel names

**Available Channels:**
- `actions` - Tool action events
- `agents` - Agent status changes
- `sessions` - Session lifecycle events
- `messages` - Inter-agent messages
- `system` - System events and alerts

**Example:**

```typescript
await wsClient.subscribe(["actions", "sessions"]);
```

#### unsubscribe(channels)

Unsubscribe from channels.

**Parameters:**
- `channels`: Array of channel names

**Example:**

```typescript
await wsClient.unsubscribe(["sessions"]);
```

#### onEvent(eventType, callback)

Register a typed event handler.

**Parameters:**
- `eventType`: Event type name
- `callback`: Function to invoke with event data

**Example:**

```typescript
wsClient.onEvent("action.recorded", (action) => {
  console.log(`Action: ${action.tool_name}`);
});

wsClient.onEvent("agent.status_changed", (status) => {
  console.log(`Agent ${status.agent_id} -> ${status.status}`);
});
```

#### send(message)

Send a raw WebSocket message.

**Parameters:**
- `message`: Message object (will be JSON serialized)

**Example:**

```typescript
wsClient.send({
  type: "ping",
  timestamp: new Date().toISOString()
});
```

### Features

**Auto-Reconnect with Exponential Backoff**

The WebSocket client automatically reconnects on disconnect with exponential backoff:
- Attempt 1: 1 second
- Attempt 2: 2 seconds
- Attempt 3: 4 seconds
- Attempt 4: 8 seconds
- Attempt 5: 16 seconds

**Heartbeat Handling**

The client sends automatic heartbeats every 30 seconds (configurable) to keep the connection alive.

**Typed Events**

Events are strongly typed and can be handled individually:

```typescript
wsClient.onEvent("action.recorded", (data: ActionEvent) => {
  // data is fully typed
});
```

## Code Examples

### Example 1: Basic Action Tracking

Track an agent executing a tool:

```typescript
import { DCMClient } from "./context-manager/src/sdk/client";

const client = new DCMClient();

const startTime = Date.now();

try {
  // Execute your tool logic here
  const result = await myTool.execute({ query: "test" });

  // Record success
  await client.recordAction({
    tool_name: "my-tool",
    tool_type: "skill",
    session_id: "sess-123",
    exit_code: 0,
    input_preview: "query='test'",
    output_preview: `Found ${result.count} items`,
    duration_ms: Date.now() - startTime,
    metadata: { result_count: result.count }
  });
} catch (error) {
  // Record failure
  await client.recordAction({
    tool_name: "my-tool",
    tool_type: "skill",
    session_id: "sess-123",
    exit_code: 1,
    input_preview: "query='test'",
    output_preview: `Error: ${error.message}`,
    duration_ms: Date.now() - startTime
  });
  throw error;
}
```

### Example 2: Real-Time Event Monitoring

Monitor all actions in real-time:

```typescript
import { DCMWebSocketClient } from "./context-manager/src/sdk/ws-client";

const wsClient = new DCMWebSocketClient("ws://localhost:3849", {
  channels: ["actions"],
  reconnect: true
});

await wsClient.connect();

wsClient.onEvent("action.recorded", (action) => {
  console.log(`[${action.tool_name}] Duration: ${action.duration_ms}ms`);

  if (action.exit_code !== 0) {
    console.warn(`Failed: ${action.output_preview}`);
  }
});

wsClient.onEvent("agent.status_changed", (status) => {
  console.log(`Agent ${status.agent_id}: ${status.status}`);
});

// Keep connection alive
process.on("SIGINT", async () => {
  await wsClient.disconnect();
  process.exit(0);
});
```

### Example 3: Routing Intelligence Usage

Use DCM to route queries intelligently:

```typescript
import { DCMClient } from "./context-manager/src/sdk/client";

const client = new DCMClient();

async function routeQuery(query: string) {
  // Extract keywords from query
  const keywords = extractKeywords(query);

  // Get suggestions
  const suggestions = await client.suggestTool(keywords);

  if (suggestions.length === 0) {
    console.log("No suitable tool found");
    return;
  }

  // Select best match
  const bestTool = suggestions[0];
  console.log(`Routing to: ${bestTool.tool_name} (confidence: ${bestTool.score}%)`);

  // Execute with selected tool
  const result = await executeTool(bestTool.tool_name, query);

  // Provide feedback (was this a good match?)
  const wasGood = evaluateResult(result);
  await client.submitFeedback(
    query,
    bestTool.tool_name,
    wasGood ? +2 : -1
  );

  return result;
}
```

### Example 4: Inter-Agent Messaging

Enable collaboration between agents:

```typescript
import { DCMClient } from "./context-manager/src/sdk/client";

const client = new DCMClient();
const agentId = "agent-orchestrator";

// Send task to processor agent
await client.sendMessage(
  agentId,
  "agent-processor",
  "request",
  {
    task_id: "task-456",
    priority: "high",
    payload: { data: "..." }
  }
);

// Poll for responses periodically
setInterval(async () => {
  const messages = await client.getMessages(agentId);

  for (const msg of messages) {
    if (msg.message_type === "response") {
      console.log(`Response from ${msg.from_agent}:`, msg.payload);
      // Handle response
      await processResponse(msg.payload);
    }
  }
}, 5000);
```

## Configuration

### Environment Variables

Configure SDK behavior via environment:

```bash
# REST API
DCM_API_URL=http://localhost:3847
DCM_API_TIMEOUT=30000

# WebSocket
DCM_WS_URL=ws://localhost:3849
DCM_WS_HEARTBEAT=30000
DCM_WS_MAX_RETRIES=5

# Authentication
DCM_AUTH_TOKEN=your-token-here
```

## Error Handling

All SDK methods may throw errors. Handle gracefully:

```typescript
try {
  const stats = await client.getStats();
} catch (error) {
  if (error.code === "ECONNREFUSED") {
    console.error("DCM server is not running");
  } else if (error.code === "UNAUTHORIZED") {
    console.error("Authentication failed");
  } else {
    console.error("Unknown error:", error.message);
  }
}
```

## Related Documentation

- [[API-Reference]] - Complete REST API specification
- [[WebSocket-Protocol]] - WebSocket message format and protocol
- [[Agent-Development]] - Building agents with DCM
- [[Context-Management]] - Advanced context manipulation
