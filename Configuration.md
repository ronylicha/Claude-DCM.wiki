# Configuration

DCM uses environment variables to manage configuration across three main components: the API/WebSocket server, the dashboard, and Docker Compose orchestration. This guide covers all configuration options and best practices.

## Overview

DCM configuration is split across two `.env` files:

- **`context-manager/.env`** - API and WebSocket server configuration
- **`context-dashboard/.env.local`** - Dashboard application configuration
- **`.env`** (root) - Docker Compose configuration

All configuration uses standard environment variables. Production deployments require setting specific variables to secure defaults.

## API and WebSocket Configuration

Configuration for the API server and WebSocket service is defined in `context-manager/.env`.

| Variable | Default | Required | Description |
|----------|---------|----------|-------------|
| `DB_HOST` | `localhost` | No | PostgreSQL database host |
| `DB_PORT` | `5432` | No | PostgreSQL database port |
| `DB_NAME` | `claude_context` | No | PostgreSQL database name |
| `DB_USER` | — | **Yes** | PostgreSQL database user (no default) |
| `DB_PASSWORD` | — | **Yes** | PostgreSQL database password (no default) |
| `DB_MAX_CONNECTIONS` | `10` | No | Connection pool size for database |
| `HOST` | `127.0.0.1` | No | API server bind address |
| `PORT` | `3847` | No | API server HTTP port |
| `WS_PORT` | `3849` | No | WebSocket server port |
| `WS_AUTH_SECRET` | — | Production | HMAC-SHA256 secret for WebSocket token signing |
| `MESSAGE_TTL_MS` | `3600000` | No | Message time-to-live in milliseconds (default: 1 hour) |
| `HEALTHCHECK_INTERVAL_MS` | `30000` | No | Internal health check interval in milliseconds |
| `MAX_DB_RETRIES` | `3` | No | Number of database connection retry attempts |
| `NODE_ENV` | `production` | No | Environment mode (`production`, `development`, `test`) |

### Notes on API Configuration

- **DB_USER and DB_PASSWORD** must be set before starting the API server.
- **WS_AUTH_SECRET** is required for production deployments. In development mode (`NODE_ENV=development`), WebSocket connections may authenticate without this secret for testing.
- **HOST** and **PORT** control where the API server binds. Change `HOST` to `0.0.0.0` to accept connections from any network interface.
- **MESSAGE_TTL_MS** defines how long messages are retained in the database before automatic cleanup.

## Dashboard Configuration

Configuration for the Next.js dashboard is defined in `context-dashboard/.env.local`.

| Variable | Default | Description |
|----------|---------|-------------|
| `NEXT_PUBLIC_API_URL` | `http://127.0.0.1:3847` | Base URL for REST API requests |
| `NEXT_PUBLIC_WS_URL` | `ws://127.0.0.1:3849` | WebSocket connection URL |

### Notes on Dashboard Configuration

- Both variables are prefixed with `NEXT_PUBLIC_` to expose them to the browser.
- **NEXT_PUBLIC_API_URL** and **NEXT_PUBLIC_WS_URL** must point to the API and WebSocket servers respectively.
- For deployment, update these URLs to match your production domain.
- In development, these typically point to `localhost` or `127.0.0.1`.

## Docker Compose Configuration

When deploying with Docker Compose, the root `.env` file controls external configuration.

| Variable | Default | Description |
|----------|---------|-------------|
| `DCM_HOST` | `127.0.0.1` | External hostname used during dashboard build |
| `DASHBOARD_PORT` | `3848` | Host port mapping for dashboard container |

### Notes on Docker Compose Configuration

- **DCM_HOST** is used to build the dashboard image with the correct API and WebSocket URLs.
- **DASHBOARD_PORT** allows you to change the external port where the dashboard is accessible without modifying internal configuration.
- Update `DCM_HOST` to your production domain when deploying.

## Generating Secrets

Generate a secure WebSocket authentication secret using OpenSSL:

```bash
openssl rand -hex 32
```

This produces a 64-character hexadecimal string suitable for `WS_AUTH_SECRET`. Example output:

```
a3f8e2b1c9d5f4a7e1b8c3d9f5a2e8b1c7d4e9f2a5b8c1d4e7f0a3b6c9d2e5f
```

Store this value securely and ensure it is set in production environments.

## Example .env File

Complete example configuration for `context-manager/.env`:

```env
# PostgreSQL Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=claude_context
DB_USER=dcm_user
DB_PASSWORD=secure_password_here
DB_MAX_CONNECTIONS=10

# API Server
HOST=127.0.0.1
PORT=3847

# WebSocket Server
WS_PORT=3849
WS_AUTH_SECRET=a3f8e2b1c9d5f4a7e1b8c3d9f5a2e8b1c7d4e9f2a5b8c1d4e7f0a3b6c9d2e5f

# Message Management
MESSAGE_TTL_MS=3600000

# Health Checks
HEALTHCHECK_INTERVAL_MS=30000

# Database Resilience
MAX_DB_RETRIES=3

# Environment
NODE_ENV=production
```

Complete example configuration for `context-dashboard/.env.local`:

```env
NEXT_PUBLIC_API_URL=http://127.0.0.1:3847
NEXT_PUBLIC_WS_URL=ws://127.0.0.1:3849
```

## Port Summary

All DCM services listen on specific ports:

| Service | Protocol | Port | Purpose |
|---------|----------|------|---------|
| API Server | HTTP | `3847` | REST API endpoints |
| Dashboard | HTTP | `3848` | Web UI (Next.js) |
| WebSocket Server | WS | `3849` | Real-time message stream |
| PostgreSQL | TCP | `5432` | Database server |

Ensure these ports are available and not in use by other services. Modify port numbers in configuration if conflicts occur.

## Deployment Considerations

### Development

For development environments:

- Set `NODE_ENV=development` to enable verbose logging and relaxed security.
- Use `localhost` or `127.0.0.1` for all URLs.
- `WS_AUTH_SECRET` can be omitted in development mode.

### Production

For production deployments:

- Set `NODE_ENV=production` for optimized performance.
- Change `HOST` to `0.0.0.0` to accept external connections (typically behind a reverse proxy).
- Set `WS_AUTH_SECRET` to a strong random value generated with OpenSSL.
- Update `NEXT_PUBLIC_API_URL` and `NEXT_PUBLIC_WS_URL` to your production domain.
- Use a dedicated database user with restricted permissions.
- Enable PostgreSQL SSL/TLS connections.
- Use a reverse proxy (nginx, HAProxy) in front of the API and WebSocket servers.

### Docker Compose

When using Docker Compose:

- Update `DCM_HOST` in the root `.env` to your production domain.
- The dashboard build process uses this value to configure API and WebSocket URLs.
- Rebuild the dashboard image when changing `DCM_HOST`.

## Troubleshooting

### Connection Issues

If the dashboard cannot connect to the API:

1. Verify `NEXT_PUBLIC_API_URL` matches the API server address and port.
2. Check that the API server is running: `curl http://127.0.0.1:3847/health`
3. Ensure firewall rules allow traffic to port `3847`.
4. Verify API server is bound to the correct address (`HOST` setting).

### WebSocket Connection Failures

If WebSocket connections fail:

1. Verify `NEXT_PUBLIC_WS_URL` is correctly configured.
2. Check that the WebSocket server is running on the configured port.
3. In production, ensure `WS_AUTH_SECRET` is set and matches the token being sent.
4. Verify firewall rules allow WebSocket traffic to port `3849`.

### Database Connection Errors

If the API cannot connect to PostgreSQL:

1. Verify `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, and `DB_PASSWORD` are correct.
2. Test connectivity: `psql -h localhost -U dcm_user -d claude_context`
3. Ensure PostgreSQL is running and accessible.
4. Check database user has sufficient permissions.
5. If using Docker, verify the database container is running.

## References

- [[Getting-Started]] - Quick start guide
- [[Deployment]] - Deployment procedures
- [[Architecture]] - System architecture overview
