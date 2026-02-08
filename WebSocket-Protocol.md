# WebSocket Protocol

## Overview

The DCM WebSocket server runs on **port 3849** using Bun's native WebSocket implementation. It acts as a real-time bridge between PostgreSQL `LISTEN`/`NOTIFY` events and connected clients, enabling instant delivery of system events across all connected agents and dashboards.

### Key Characteristics

- **Server**: Bun native WebSocket
- **Port**: `3849`
- **Transport**: Secure WebSocket (`wss://`) in production, plain WebSocket (`ws://`) in development
- **Event Source**: PostgreSQL `LISTEN`/`NOTIFY` channels
- **Delivery Model**: At-least-once with retries
- **Heartbeat**: 30-second server pings with 10-second client timeout

---

## Connection

### WebSocket URI

```
ws://localhost:3849
```

### With Authentication Token (Production)

```
ws://localhost:3849?token=<JWT_TOKEN>
```

### With Agent ID (Development Only)

```
ws://localhost:3849?agent_id=<agent_name>
```

---

## Authentication

Authentication requirements depend on your environment:

### Development Mode (`NODE_ENV !== "production"`)

In development, authentication is optional for rapid testing:

```javascript
// Development: bare agent_id parameter
const ws = new WebSocket('ws://localhost:3849?agent_id=my-agent');
```

### Production Mode

Production requires HMAC-SHA256 token-based authentication for security.

#### Step 1: Obtain Token via API

Make a POST request to obtain an authentication token:

```bash
curl -X POST http://localhost:3847/api/auth/token \
  -H "Content-Type: application/json" \
  -d '{"agent_id":"my-agent"}'
```

**Request Body:**
```json
{
  "agent_id": "my-agent"
}
```

**Response:**
```json
{
  "token": "bXktYWdlbnQ6MTczODAwMDAwMDowYWJjZGVmMTIzNDU2Nzg5MGFiY2RlZjEyMzQ1Njc4OQ==",
  "expires_at": 1738003600
}
```

See [[API-Reference]] for detailed token endpoint documentation.

#### Step 2: Connect with Token

Pass the token as a query parameter when establishing the WebSocket connection:

```javascript
const token = 'bXktYWdlbnQ6MTczODAwMDAwMDowYWJjZGVmMTIzNDU2Nzg5MGFiY2RlZjEyMzQ1Njc4OQ==';
const ws = new WebSocket(`wss://dcm.example.com:3849?token=${token}`);
```

#### Token Format

The token follows this format (base64-encoded):

```
{agent_id}:{timestamp}:{hmac_signature}
```

**Example Breakdown:**
- `agent_id`: `my-agent`
- `timestamp`: `1738000000` (Unix timestamp)
- `hmac_signature`: SHA256 HMAC of `{agent_id}:{timestamp}` using your shared secret

Tokens are validated server-side against the timestamp (respecting a 5-minute skew window) to prevent replay attacks.

---

## Channels

Channels organize event delivery. Subscribe to one or more channels to receive events matching your needs.

### Global Channel

```
global
```

Receives **all events** in the system. Useful for monitoring dashboards or audit logs.

### Agent-Specific Channels

```
agents/{agent_id}
```

Receives events specific to a particular agent. Example: `agents/my-agent` receives only events affecting that agent.

### Project-Scoped Channels

```
projects/{project_id}
```

Receives events scoped to a specific project. Example: `projects/proj-123` receives only project-related events.

---

## Client Messages

Clients send JSON-formatted messages to control subscription and provide feedback.

### Subscribe

Subscribe to one or more channels:

```json
{
  "type": "subscribe",
  "channels": ["global", "agents/my-agent", "projects/proj-123"]
}
```

**Response:** No immediate acknowledgment; you'll begin receiving events on subscribed channels.

### Unsubscribe

Unsubscribe from channels:

```json
{
  "type": "unsubscribe",
  "channels": ["projects/proj-123"]
}
```

### Ping

Send a ping to keep the connection alive and check server responsiveness:

```json
{
  "type": "ping"
}
```

**Server Response:**
```json
{
  "type": "pong"
}
```

### Acknowledgment

Acknowledge receipt of an event (required for at-least-once delivery):

```json
{
  "type": "ack",
  "event_id": "550e8400-e29b-41d4-a716-446655440000"
}
```

---

## Server Messages

The server sends event messages to all subscribed clients. Messages are JSON-formatted with the following structure:

### Event Message Format

```json
{
  "event": "action.created",
  "channel": "global",
  "data": {
    "id": "action-123",
    "name": "Deploy Frontend",
    "status": "pending"
  },
  "timestamp": 1738000000000,
  "id": "550e8400-e29b-41d4-a716-446655440000"
}
```

**Fields:**
- `event` (string): Event type identifier
- `channel` (string): Channel where the event originated
- `data` (object): Event payload (structure varies by event type)
- `timestamp` (number): Unix millisecond timestamp
- `id` (string): Unique event UUID (used for acknowledgment)

### Event Types

| Event | Channel | Description |
|-------|---------|-------------|
| `action.created` | `global`, `agents/{agent_id}` | New action created |
| `task.created` | `global`, `agents/{agent_id}` | New task created |
| `task.updated` | `global`, `agents/{agent_id}` | Task modified |
| `task.completed` | `global`, `agents/{agent_id}` | Task finished successfully |
| `task.failed` | `global`, `agents/{agent_id}` | Task execution failed |
| `subtask.created` | `global`, `projects/{project_id}` | New subtask created |
| `subtask.updated` | `global`, `projects/{project_id}` | Subtask modified |
| `subtask.completed` | `global`, `projects/{project_id}` | Subtask finished |
| `subtask.failed` | `global`, `projects/{project_id}` | Subtask execution failed |
| `subtask.running` | `global`, `agents/{agent_id}` | Subtask started execution |
| `session.created` | `agents/{agent_id}` | Agent session started |
| `session.ended` | `agents/{agent_id}` | Agent session terminated |
| `message.new` | `projects/{project_id}`, `agents/{agent_id}` | New message posted |
| `agent.connected` | `global` | Agent connected to system |
| `agent.disconnected` | `global` | Agent disconnected from system |
| `metric.update` | `global` | Performance or system metric updated |

---

## Delivery Guarantees

The WebSocket server guarantees **at-least-once delivery** of events using an automatic retry mechanism.

### Retry Logic

1. Server sends event to client
2. Client must send acknowledgment (`{type: "ack", event_id: "..."}`) within **5 seconds**
3. If no acknowledgment received: server retries (up to **3 attempts**)
4. After 3 failed retries: event is discarded (not redelivered)

### Ensuring Delivery

To ensure reliable event processing:

1. **Always acknowledge events** you receive:

```javascript
ws.addEventListener('message', (event) => {
  const message = JSON.parse(event.data);
  if (message.id) {
    // Process event...
    
    // Send acknowledgment
    ws.send(JSON.stringify({
      type: 'ack',
      event_id: message.id
    }));
  }
});
```

2. **Handle duplicates** gracefully (events may be redelivered):

```javascript
const processedEvents = new Set();

function handleEvent(message) {
  if (processedEvents.has(message.id)) {
    return; // Already processed
  }
  
  processedEvents.add(message.id);
  // Process event...
}
```

3. **Store event IDs** in your application to detect duplicates across restarts.

---

## Heartbeat Mechanism

The server and client use a heartbeat to detect stale connections and keep the connection alive through firewalls and proxies.

### Server Behavior

- **Every 30 seconds**: Server sends `{type: "ping"}` to all connected clients
- **Client must respond** with `{type: "pong"}` within **10 seconds**
- **If no pong received**: Connection is forcibly closed

### Client Implementation

```javascript
const ws = new WebSocket('ws://localhost:3849?token=...');

ws.addEventListener('message', (event) => {
  const message = JSON.parse(event.data);
  
  if (message.type === 'ping') {
    ws.send(JSON.stringify({ type: 'pong' }));
  }
});
```

### Handling Disconnections

Implement reconnection logic to restore the connection:

```javascript
function connect(token) {
  const ws = new WebSocket(`ws://localhost:3849?token=${token}`);
  
  ws.addEventListener('close', () => {
    console.log('Connection closed, reconnecting in 5s...');
    setTimeout(() => connect(token), 5000);
  });
  
  return ws;
}
```

---

## Health Endpoint

Monitor the WebSocket server's health and client count via an HTTP endpoint.

### Request

```bash
curl http://localhost:3849/health
```

### Response

```json
{
  "status": "ok",
  "timestamp": 1738000000000,
  "connected_clients": 42,
  "channels": {
    "global": 15,
    "agents/agent-1": 8,
    "agents/agent-2": 5,
    "projects/proj-123": 14
  }
}
```

**Fields:**
- `status` (string): `ok` or error status
- `timestamp` (number): Current server timestamp
- `connected_clients` (number): Total WebSocket clients connected
- `channels` (object): Subscription counts per channel

---

## Code Examples

### JavaScript (Browser)

```javascript
class DCMWebSocketClient {
  constructor(token) {
    this.token = token;
    this.ws = null;
    this.reconnectInterval = 5000;
    this.processedEvents = new Set();
  }

  connect() {
    const uri = `ws://localhost:3849?token=${this.token}`;
    this.ws = new WebSocket(uri);

    this.ws.addEventListener('open', () => {
      console.log('Connected to DCM WebSocket');
      this.subscribe(['global', 'agents/my-agent']);
    });

    this.ws.addEventListener('message', (event) => {
      const message = JSON.parse(event.data);
      this.handleMessage(message);
    });

    this.ws.addEventListener('close', () => {
      console.log('Disconnected, reconnecting...');
      setTimeout(() => this.connect(), this.reconnectInterval);
    });
  }

  handleMessage(message) {
    if (message.type === 'ping') {
      this.ws.send(JSON.stringify({ type: 'pong' }));
      return;
    }

    if (message.event && message.id) {
      // Avoid processing duplicate events
      if (this.processedEvents.has(message.id)) {
        return;
      }
      this.processedEvents.add(message.id);

      console.log(`Event: ${message.event}`, message.data);

      // Acknowledge receipt
      this.ws.send(JSON.stringify({
        type: 'ack',
        event_id: message.id
      }));
    }
  }

  subscribe(channels) {
    this.ws.send(JSON.stringify({
      type: 'subscribe',
      channels: channels
    }));
  }

  unsubscribe(channels) {
    this.ws.send(JSON.stringify({
      type: 'unsubscribe',
      channels: channels
    }));
  }

  close() {
    this.ws.close();
  }
}

// Usage
const client = new DCMWebSocketClient('your-token-here');
client.connect();
```

### Using wscat (CLI)

Test the WebSocket server interactively:

```bash
# Install wscat
npm install -g wscat

# Connect to the WebSocket server (development mode)
wscat -c ws://localhost:3849?agent_id=test-agent

# Send a message
{"type":"subscribe","channels":["global"]}

# Receive events
{"event":"task.created","channel":"global","data":{...},"timestamp":1738000000000,"id":"..."}

# Send acknowledgment
{"type":"ack","event_id":"..."}

# Send ping
{"type":"ping"}

# You will receive
{"type":"pong"}
```

### Node.js (Backend)

```javascript
const WebSocket = require('ws');

class DCMClient {
  constructor(token) {
    this.token = token;
    this.ws = null;
  }

  connect() {
    const uri = `ws://localhost:3849?token=${this.token}`;
    this.ws = new WebSocket(uri);

    this.ws.on('open', () => {
      console.log('Connected');
      this.ws.send(JSON.stringify({
        type: 'subscribe',
        channels: ['global']
      }));
    });

    this.ws.on('message', (data) => {
      const message = JSON.parse(data);
      if (message.type === 'ping') {
        this.ws.send(JSON.stringify({ type: 'pong' }));
      } else if (message.event) {
        console.log(`Received event: ${message.event}`, message.data);
        // Acknowledge
        this.ws.send(JSON.stringify({
          type: 'ack',
          event_id: message.id
        }));
      }
    });

    this.ws.on('error', (err) => {
      console.error('WebSocket error:', err);
    });

    this.ws.on('close', () => {
      console.log('Disconnected');
    });
  }
}

const client = new DCMClient('your-token');
client.connect();
```

---

## Error Handling

### Connection Failures

Handle connection errors with exponential backoff:

```javascript
function connect(token, maxRetries = 5) {
  let attempts = 0;

  function tryConnect() {
    const ws = new WebSocket(`ws://localhost:3849?token=${token}`);

    ws.addEventListener('error', () => {
      if (attempts < maxRetries) {
        const backoff = Math.min(1000 * Math.pow(2, attempts), 30000);
        console.log(`Reconnecting in ${backoff}ms...`);
        setTimeout(tryConnect, backoff);
        attempts++;
      } else {
        console.error('Max reconnection attempts reached');
      }
    });

    ws.addEventListener('open', () => {
      attempts = 0; // Reset on successful connection
    });

    return ws;
  }

  return tryConnect();
}
```

### Invalid Token

The server will close the connection with code `1008` (policy violation) if the token is invalid or expired.

```javascript
ws.addEventListener('close', (event) => {
  if (event.code === 1008) {
    console.error('Invalid or expired token');
    // Request a new token and reconnect
  }
});
```

---

## See Also

- [[API-Reference]] — Token generation and authentication endpoints
- [[Architecture]] — System architecture and real-time event flow
- [[Agent-Guide]] — Agent integration and lifecycle
