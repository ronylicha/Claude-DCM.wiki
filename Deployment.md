# Deployment Guide

This guide covers all DCM (Dynamic Context Manager) deployment methods. Choose the method that best fits your infrastructure and operational needs.

## Prerequisites

Before deploying DCM, ensure you have the following installed:

- **Bun 1.x**: Required for API and WebSocket server
  - Install: https://bun.sh/docs/installation
  - Verify: `bun --version`

- **Node.js 22+**: Required for Dashboard
  - Install: https://nodejs.org/
  - Verify: `node --version && npm --version`

- **PostgreSQL 16+**: Required for data persistence
  - Install: https://www.postgresql.org/download/
  - Verify: `psql --version`

- **jq**: Required for JSON processing in scripts
  - Install: `apt-get install jq` (Linux) or `brew install jq` (macOS)
  - Verify: `jq --version`

- **Docker 24+ and Docker Compose**: Required for Method 1 only
  - Install: https://docs.docker.com/get-docker/
  - Verify: `docker --version && docker compose --version`

---

## Method 1: Docker Compose (Recommended)

The easiest and most reproducible deployment method. Includes automatic schema initialization and health checks.

### Quick Start

```bash
# Clone repository
git clone https://github.com/your-org/dcm.git
cd dcm

# Configure environment
cp .env.example .env
# Edit .env with your settings:
# - DB_PASSWORD: Strong PostgreSQL password
# - WS_AUTH_SECRET: Random secret for WebSocket authentication
nano .env

# Start all services
docker compose up -d

# Verify deployment
docker compose ps
curl localhost:3847/health
curl localhost:3849/health
```

### Services and Ports

| Service | Image | Port | Purpose |
|---------|-------|------|---------|
| `postgres` | `postgres:16-alpine` | 5432 | Database server |
| `dcm-api` | `oven/bun:1` | 3847 | REST API server |
| `dcm-ws` | `oven/bun:1` | 3849 | WebSocket server |
| `dcm-dashboard` | `node:22-alpine` | 3848 | Web dashboard UI |

### Automatic Initialization

- Database schema is applied automatically on first boot via `docker-entrypoint-initdb.d/`
- API and WebSocket servers wait for PostgreSQL health check before starting
- All services restart automatically on failure

### Managing Containers

```bash
# View logs
docker compose logs -f dcm-api

# Stop services (keep data)
docker compose down

# Stop and remove data
docker compose down -v

# Restart a service
docker compose restart dcm-api
```

---

## Method 2: One-Command Installer

Automated installation script for quick setup on Linux/macOS servers.

### Installation

```bash
cd context-manager
chmod +x install.sh
./install.sh
```

### What It Does

The installer performs the following steps automatically:

1. Checks all prerequisites are installed
2. Runs `bun install` for API and WebSocket dependencies
3. Copies `.env.example` to `.env` (requires manual configuration)
4. Creates PostgreSQL database
5. Applies schema via `psql`
6. Verifies API and WebSocket health
7. Configures git hooks for pre-commit validation

### What It Doesn't Do

- Does NOT install or configure the Dashboard
- Does NOT set up systemd services for auto-start
- Does NOT configure firewall rules

### Manual Dashboard Setup (Optional)

If you need the Dashboard, follow these steps after running the installer:

```bash
cd dashboard
npm install
npm run build
npm start
```

---

## Method 3: Manual Installation

For maximum control, install each component separately.

### Step 1: Database Setup

```bash
# Create database
createdb dcm

# Create admin user (optional, if using password auth)
psql -d dcm -c "CREATE USER dcm_user WITH ENCRYPTED PASSWORD 'your_secure_password';"
psql -d dcm -c "GRANT ALL PRIVILEGES ON DATABASE dcm TO dcm_user;"

# Apply schema
psql -d dcm -f schema.sql

# Verify
psql -d dcm -c "\dt"
```

### Step 2: API Server

```bash
cd api
bun install
export DB_CONNECTION_STRING="postgresql://user:password@localhost:5432/dcm"
export PORT=3847
bun run src/server.ts
```

Expected output:
```
✓ API server listening on http://localhost:3847
```

### Step 3: WebSocket Server

In a new terminal:

```bash
cd websocket
bun install
export DB_CONNECTION_STRING="postgresql://user:password@localhost:5432/dcm"
export WS_PORT=3849
export WS_AUTH_SECRET="your_random_secret"
bun run src/websocket-server.ts
```

Expected output:
```
✓ WebSocket server listening on ws://localhost:3849
```

### Step 4: Dashboard

In another new terminal:

```bash
cd dashboard
npm install
npm run build
export API_URL=http://localhost:3847
npm start
```

Navigate to `http://localhost:3848`

---

## Method 4: Systemd Services

Production-grade setup with automatic restart, logging, and security hardening.

### Prerequisites

- Linux system with systemd
- Bun and Node.js installed system-wide
- PostgreSQL running and configured

### Service Files

#### API Service (`/etc/systemd/system/dcm-api.service`)

```ini
[Unit]
Description=DCM API Server
After=network.target postgresql.service
Wants=postgresql.service

[Service]
Type=simple
User=dcm
WorkingDirectory=/opt/dcm/api
EnvironmentFile=/opt/dcm/.env
ExecStart=/usr/local/bin/bun run src/server.ts
Restart=on-failure
RestartSec=10s
MemoryLimit=512M
StandardOutput=journal
StandardError=journal
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes

[Install]
WantedBy=multi-user.target
```

#### WebSocket Service (`/etc/systemd/system/dcm-ws.service`)

```ini
[Unit]
Description=DCM WebSocket Server
After=dcm-api.service
BindsTo=dcm-api.service

[Service]
Type=simple
User=dcm
WorkingDirectory=/opt/dcm/websocket
EnvironmentFile=/opt/dcm/.env
ExecStart=/usr/local/bin/bun run src/websocket-server.ts
Restart=on-failure
RestartSec=10s
MemoryLimit=128M
StandardOutput=journal
StandardError=journal
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes

[Install]
WantedBy=multi-user.target
```

#### Dashboard Service (`/etc/systemd/system/dcm-dashboard.service`)

```ini
[Unit]
Description=DCM Dashboard
After=dcm-api.service
Wants=dcm-api.service

[Service]
Type=simple
User=dcm
WorkingDirectory=/opt/dcm/dashboard
EnvironmentFile=/opt/dcm/.env
ExecStart=/usr/bin/npm start
Restart=always
RestartSec=10s
MemoryLimit=512M
StandardOutput=journal
StandardError=journal
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes

[Install]
WantedBy=multi-user.target
```

### Installation Steps

```bash
# 1. Create dcm user
sudo useradd -r -s /bin/bash dcm

# 2. Copy service files
sudo cp dcm-api.service /etc/systemd/system/
sudo cp dcm-ws.service /etc/systemd/system/
sudo cp dcm-dashboard.service /etc/systemd/system/

# 3. Reload systemd
sudo systemctl daemon-reload

# 4. Enable and start services
sudo systemctl enable --now dcm-api.service
sudo systemctl enable --now dcm-ws.service
sudo systemctl enable --now dcm-dashboard.service

# 5. Verify services are running
sudo systemctl status dcm-api.service
sudo systemctl status dcm-ws.service
sudo systemctl status dcm-dashboard.service

# 6. View logs
sudo journalctl -u dcm-api.service -f
sudo journalctl -u dcm-ws.service -f
sudo journalctl -u dcm-dashboard.service -f
```

### Security Features

- **NoNewPrivileges=yes**: Prevents privilege escalation
- **ProtectSystem=strict**: Read-only access to system directories
- **PrivateTmp=yes**: Isolated temporary directory
- **ProtectHome=yes**: No access to home directories
- **Memory limits**: Prevents resource exhaustion
- **Automatic restart**: Service recovery on failure

---

## Health Checks

Monitor the health and status of your DCM deployment.

### API Health

```bash
curl -s http://localhost:3847/health | jq .
```

Expected response:
```json
{
  "status": "healthy",
  "timestamp": "2024-02-08T10:00:00Z",
  "version": "2.0.0"
}
```

### WebSocket Health

```bash
curl -s http://localhost:3849/health | jq .
```

### Dashboard Health

```bash
curl -s -o /dev/null -w "%{http_code}" http://localhost:3848/
```

Expected response: `200`

### PostgreSQL Health

```bash
pg_isready -h localhost -p 5432 -U postgres
```

Expected response: `accepting connections`

### Comprehensive Health Check

Run the all-in-one health check script:

```bash
./scripts/health-check.sh

# For cron jobs (silent mode)
./scripts/health-check.sh --quiet
```

Example cron entry:
```bash
*/5 * * * * /opt/dcm/scripts/health-check.sh --quiet || systemctl restart dcm-api
```

---

## Database Backup

Protect your data with regular automated backups.

### Manual Backup

```bash
./scripts/backup-db.sh
```

This creates a timestamped backup file in `./backups/`:
```
backups/dcm_2024-02-08_10-30-45.sql.gz
```

### Automated Daily Backups

Add to crontab for automatic backups every day at 2 AM:

```bash
crontab -e
```

Add this line:
```cron
0 2 * * * /opt/dcm/scripts/backup-db.sh > /var/log/dcm-backup.log 2>&1
```

### Backup Retention

Default retention: 7 days. Old backups are automatically cleaned up.

Customize in `scripts/backup-db.sh`:
```bash
RETENTION_DAYS=7  # Change to desired retention period
```

### Restore from Backup

```bash
# List available backups
ls -lh backups/

# Restore specific backup
gunzip -c backups/dcm_2024-02-08_10-30-45.sql.gz | psql dcm

# Restore to specific user/database
gunzip -c backups/dcm_2024-02-08_10-30-45.sql.gz | psql -U dcm_user -d dcm
```

---

## Troubleshooting

For common issues and solutions, see [[Troubleshooting]].

## Configuration

For environment variables and configuration options, see [[Configuration]].

---

## Comparison Table

| Method | Ease | Production | Setup Time | Maintenance |
|--------|------|-----------|-----------|-------------|
| Docker Compose | Very Easy | Good | 2-5 min | Low |
| One-Command | Easy | Fair | 5-10 min | Low |
| Manual | Hard | Good | 15-30 min | High |
| Systemd | Medium | Excellent | 10-15 min | Medium |

---

## Next Steps

1. Choose your deployment method
2. Follow the installation steps for your chosen method
3. Run health checks to verify everything is running
4. Configure backups for data protection
5. Set up monitoring and alerting
6. Review [[Configuration]] for environment variables
7. Consult [[Troubleshooting]] if issues arise

