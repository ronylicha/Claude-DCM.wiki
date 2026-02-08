# Troubleshooting Guide

This guide covers common issues with DCM (Data Context Manager) and their solutions. For configuration help, see [[Configuration]]. For deployment details, see [[Deployment]].

## Table of Contents

1. [API Issues](#api-issues)
2. [WebSocket Issues](#websocket-issues)
3. [Dashboard Issues](#dashboard-issues)
4. [No Data Appearing](#no-data-appearing)
5. [Systemd Issues](#systemd-issues)
6. [Manual Pipeline Test](#manual-pipeline-test)
7. [Useful Commands](#useful-commands)

---

## API Issues

### Symptom, Cause, and Fix

| Symptom | Cause | Fix |
|---------|-------|-----|
| `DB_PASSWORD required` error on startup | Missing environment variable | Set `DB_PASSWORD` in `.env` file |
| `Connection refused port 5432` | PostgreSQL service not running | `sudo systemctl start postgresql` |
| `Port 3847 already in use` | Another process bound to port | Run `ss -tlnp \| grep 3847` to identify and stop conflicting process |
| Schema or table not found errors | Database schema not initialized | Run `psql -d claude_context -f schema.sql` to apply schema |
| Cannot connect to database | Wrong `DB_HOST` or `DB_PORT` | Verify `DB_HOST` (default: localhost), `DB_PORT` (default: 5432) in `.env` |
| 503 Service Unavailable | API service crashed or not started | Check logs: `journalctl -u context-manager-api -f` |

### API Health Check

Verify API connectivity:

```bash
curl -i http://localhost:3847/health
```

Expected response: `200 OK` with health status.

---

## WebSocket Issues

### Symptom, Cause, and Fix

| Symptom | Cause | Fix |
|---------|-------|-----|
| Clients connect but no events received | LISTEN/NOTIFY bridge not active in logs | Check WS logs: `journalctl -u context-manager-ws -f` |
| "LISTEN/NOTIFY active" message missing from logs | WebSocket can't reach database | Verify `DB_HOST` and `DB_PASSWORD` in `.env` |
| Auth token rejected by WS | Mismatched `WS_AUTH_SECRET` between API and WS | Ensure both services share same `.env` with identical `WS_AUTH_SECRET` |
| `Connection refused port 3849` | WebSocket service not running | Start service: `sudo systemctl start context-manager-ws` |
| Event propagation delayed or missing | LISTEN/NOTIFY subscription failed | Reconnect client; check DB permissions for LISTEN |

### Verify WebSocket Connectivity

```bash
# Check if WS is running
ss -tlnp | grep 3849

# Check WS logs
journalctl -u context-manager-ws -f

# Test connection to WS endpoint
curl -i http://localhost:3849/ws
```

---

## Dashboard Issues

### Symptom, Cause, and Fix

| Symptom | Cause | Fix |
|---------|-------|-----|
| 500 error on all dashboard pages | Stale or corrupted build | Rebuild: `npm run build && npm start` |
| "Failed to fetch" error in browser console | Wrong or unreachable `NEXT_PUBLIC_API_URL` | Verify `NEXT_PUBLIC_API_URL` in `.env.local` (default: `http://localhost:3847`) |
| Blank white page on load | Missing or incomplete static assets | Rebuild with `npm run build` |
| Styles not loading | CSS/JS assets not served | Clear browser cache; run `npm run build` |
| 404 on API calls from dashboard | API endpoint changed or disabled | Verify API is running: `curl http://localhost:3847/health` |

### Dashboard Rebuild

```bash
cd dashboard
npm install
npm run build
npm start
```

Monitor logs during startup:

```bash
journalctl -u context-dashboard -f
```

---

## No Data Appearing

### Symptom, Cause, and Fix

| Symptom | Cause | Fix |
|---------|-------|-----|
| No data after using Claude Code | Hooks not configured in Claude settings | Add configuration to `~/.claude/settings.json` (see [[Configuration]]) |
| Hooks configured but no data ingested | Hook scripts not executable | Run `chmod +x hooks/*.sh` to make scripts executable |
| Hooks execute but API rejects events | API not reachable from hook context | Verify API health: `curl http://localhost:3847/health` |
| Dashboard shows empty tables | Data exists in DB but not exposed by API | Check API logs for query errors: `journalctl -u context-manager-api -f` |
| Sessions created but no actions recorded | Track-action hook configuration incorrect | Verify `CONTEXT_API_URL` in hook environment matches API location |

### Verify Hook Configuration

```bash
# Check if hooks directory exists and is executable
ls -la hooks/

# Test hook manually
echo '{"tool_name":"Test","tool_input":"{}","session_id":"test-session","cwd":"/tmp"}' \
  | bash hooks/track-action.sh

# Check if API receives the event
curl -s http://localhost:3847/api/actions | jq '.data[] | select(.tool_name == "Test")'
```

---

## Systemd Issues

### Symptom, Cause, and Fix

| Symptom | Cause | Fix |
|---------|-------|-----|
| Service fails to start immediately | Path to `bun` incorrect in unit file | Update `ExecStart` path in service file (typically `/usr/local/bin/bun` or result of `which bun`) |
| Service starts but stops after seconds | `.env` file not readable by service user | Verify `EnvironmentFile` path in unit; ensure service user has read permission |
| Permission denied writing to logs | `ProtectHome=yes` blocking write access | Update `ReadWritePaths` in service file to include log directory |
| Service won't reload after editing unit file | systemd cache not refreshed | Run `sudo systemctl daemon-reload` after any unit file changes |
| Environment variables not loaded | Missing or incorrect `EnvironmentFile` directive | Add to unit file: `EnvironmentFile=/path/to/.env` |

### Fix Service Startup Issues

1. Edit unit file (e.g., `/etc/systemd/system/context-manager-api.service`)
2. Verify `ExecStart`, `EnvironmentFile`, `ReadWritePaths`
3. Reload systemd cache:
   ```bash
   sudo systemctl daemon-reload
   ```
4. Restart service:
   ```bash
   sudo systemctl restart context-manager-api
   ```
5. Check status:
   ```bash
   sudo systemctl status context-manager-api
   ```

---

## Manual Pipeline Test

Test the complete data pipeline manually without hooks:

```bash
echo '{"tool_name":"Test","tool_input":"{}","session_id":"test-session","cwd":"/tmp"}' \
  | bash context-manager/hooks/track-action.sh
```

Expected behavior:
1. Hook sends event to API on port 3847
2. API stores action in PostgreSQL
3. WebSocket emits event to connected clients on port 3849
4. Dashboard (port 3848) displays new action in real-time

Verify each step:

```bash
# Step 1: Check API received the event
curl -s http://localhost:3847/api/actions | jq '.data[-1]'

# Step 2: Check WebSocket logs
journalctl -u context-manager-ws -n 20

# Step 3: Check dashboard for new action in UI
# Navigate to http://localhost:3848
```

---

## Useful Commands

### Port Status

Check all DCM ports at once:

```bash
ss -tlnp | grep -E '3847|3848|3849|5432'
```

Expected output:
- `3847`: API server
- `3848`: Dashboard (Next.js)
- `3849`: WebSocket server
- `5432`: PostgreSQL

### Service Logs

Monitor each service in real-time:

```bash
# API logs
journalctl -u context-manager-api -f

# WebSocket logs
journalctl -u context-manager-ws -f

# Dashboard logs
journalctl -u context-dashboard -f

# Combined logs (last 50 lines)
journalctl -u context-manager-api -u context-manager-ws -u context-dashboard -n 50
```

### Database Connectivity

Test PostgreSQL connection:

```bash
# Check if PostgreSQL is running
pg_isready -h localhost -p 5432

# Connect to database and verify schema
psql -h localhost -d claude_context -U postgres -c "\dt"

# Check LISTEN/NOTIFY subscription
psql -h localhost -d claude_context -U postgres -c "SELECT * FROM pg_stat_activity WHERE state LIKE '%listen%';"
```

### Service Management

```bash
# Start all services
sudo systemctl start context-manager-api context-manager-ws context-dashboard postgresql

# Stop all services
sudo systemctl stop context-manager-api context-manager-ws context-dashboard

# Restart a service
sudo systemctl restart context-manager-api

# View service status
sudo systemctl status context-manager-api

# Reload systemd configuration
sudo systemctl daemon-reload

# Enable service on boot
sudo systemctl enable context-manager-api
```

### Environment Variables

Verify `.env` file is loaded correctly:

```bash
# Show all environment variables for a service
systemctl show-environment -u context-manager-api

# View the actual .env file
cat .env | grep -E 'DB_|WS_|API_|NEXT_PUBLIC_'
```

### Process Info

Find which process is using a port:

```bash
# Find process on port 3847
lsof -i :3847

# Kill process using a port
sudo kill -9 $(lsof -t -i :3847)
```

---

## Additional Resources

- [[Configuration]] - Complete environment setup
- [[Deployment]] - Production deployment guide
- [DCM Repository](https://github.com/your-org/Claude-DCM)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Next.js Documentation](https://nextjs.org/docs)

---

**Last Updated**: 2026-02-08
