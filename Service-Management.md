# Service Management

Manage Kaunta as a systemd service for production deployments.

## Prerequisites

- Kaunta binary installed at `/usr/local/bin/kaunta`
- PostgreSQL installed and running
- Kaunta user created
- Configuration file ready

## Quick Setup

### 1. Create System User

```bash
sudo useradd --system --create-home --home /opt/kaunta --shell /usr/sbin/nologin kaunta
```

### 2. Create Directories

```bash
sudo mkdir -p /opt/kaunta /var/lib/kaunta /etc/kaunta
sudo chown -R kaunta:kaunta /opt/kaunta /var/lib/kaunta
```

### 3. Create Configuration

```bash
sudo nano /etc/kaunta/kaunta.toml
```

Add:

```toml
database_url = "postgresql://kaunta:password@localhost:5432/kaunta"
port = "3000"
data_dir = "/var/lib/kaunta"
secure_cookies = true  # Set true if using HTTPS
```

### 4. Create Systemd Service

```bash
sudo nano /etc/systemd/system/kaunta.service
```

Add:

```ini
[Unit]
Description=Kaunta Analytics Server
After=network-online.target postgresql.service
Wants=network-online.target

[Service]
Type=simple
User=kaunta
Group=kaunta
WorkingDirectory=/opt/kaunta
ExecStart=/usr/local/bin/kaunta --config /etc/kaunta/kaunta.toml
Restart=on-failure
RestartSec=5s
LimitNOFILE=65535

# Security hardening
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/lib/kaunta

[Install]
WantedBy=multi-user.target
```

### 5. Enable and Start

```bash
sudo systemctl daemon-reload
sudo systemctl enable kaunta
sudo systemctl start kaunta
```

### 6. Verify

```bash
sudo systemctl status kaunta
```

Should show `active (running)`.

## Service Commands

### Start Service

```bash
sudo systemctl start kaunta
```

### Stop Service

```bash
sudo systemctl stop kaunta
```

### Restart Service

```bash
sudo systemctl restart kaunta
```

### Reload Configuration

Reload without downtime:

```bash
# Update config file
sudo nano /etc/kaunta/kaunta.toml

# Restart service
sudo systemctl restart kaunta
```

### Enable Auto-Start

Start on boot:

```bash
sudo systemctl enable kaunta
```

### Disable Auto-Start

```bash
sudo systemctl disable kaunta
```

### Check Status

```bash
sudo systemctl status kaunta
```

Shows:
- Running state
- PID
- Memory usage
- Recent log entries

Detailed status:

```bash
sudo systemctl status kaunta -l --no-pager
```

## View Logs

### Recent Logs

```bash
sudo journalctl -u kaunta -n 50
```

### Follow Logs (Tail)

```bash
sudo journalctl -u kaunta -f
```

### Logs Since Boot

```bash
sudo journalctl -u kaunta -b
```

### Logs for Time Range

```bash
# Last hour
sudo journalctl -u kaunta --since "1 hour ago"

# Last 24 hours
sudo journalctl -u kaunta --since "24 hours ago"

# Specific date range
sudo journalctl -u kaunta --since "2025-01-17 10:00" --until "2025-01-17 12:00"
```

### Log Levels

```bash
# Errors only
sudo journalctl -u kaunta -p err

# Warnings and errors
sudo journalctl -u kaunta -p warning
```

### Export Logs

```bash
# Last 1000 lines to file
sudo journalctl -u kaunta -n 1000 > kaunta-logs.txt

# Today's logs
sudo journalctl -u kaunta --since today > kaunta-today.log
```

## Process Management

### Check if Running

```bash
systemctl is-active kaunta
```

Returns `active` or `inactive`.

### Check if Enabled

```bash
systemctl is-enabled kaunta
```

Returns `enabled` or `disabled`.

### Process Details

```bash
# Find PID
systemctl show kaunta --property MainPID

# Process info
ps aux | grep kaunta

# Memory usage
ps -o pid,user,%mem,command -p $(systemctl show kaunta --property MainPID --value)
```

## Health Checks

### HTTP Health Endpoint

```bash
curl http://localhost:3000/up
```

Should return: `OK`

### Database Connection

```bash
sudo -u postgres psql -d kaunta -c "SELECT COUNT(*) FROM users;"
```

### Service Dependencies

```bash
# Check PostgreSQL
sudo systemctl status postgresql

# List dependencies
systemctl list-dependencies kaunta
```

## Troubleshooting

### Service Won't Start

**Check logs:**

```bash
sudo journalctl -u kaunta -n 100 --no-pager
```

**Common issues:**

1. **Database connection failed**
   ```bash
   # Test database
   sudo -u postgres psql -d kaunta -c "SELECT version();"

   # Check config
   cat /etc/kaunta/kaunta.toml
   ```

2. **Port already in use**
   ```bash
   # Find process using port 3000
   sudo netstat -tlnp | grep :3000
   sudo lsof -i :3000

   # Kill process
   sudo kill -9 <PID>
   ```

3. **Permission denied**
   ```bash
   # Fix ownership
   sudo chown -R kaunta:kaunta /opt/kaunta /var/lib/kaunta

   # Fix permissions
   sudo chmod 644 /etc/kaunta/kaunta.toml
   ```

4. **Binary not found**
   ```bash
   # Verify binary location
   ls -l /usr/local/bin/kaunta

   # Make executable
   sudo chmod +x /usr/local/bin/kaunta
   ```

### Service Crashes

**Check crash reason:**

```bash
sudo journalctl -u kaunta -n 100
```

**Enable core dumps:**

```ini
[Service]
LimitCORE=infinity
```

Reload and restart:

```bash
sudo systemctl daemon-reload
sudo systemctl restart kaunta
```

### High Memory Usage

**Check memory:**

```bash
ps aux | grep kaunta
```

**Monitor in real-time:**

```bash
top -p $(systemctl show kaunta --property MainPID --value)
```

**Restart to free memory:**

```bash
sudo systemctl restart kaunta
```

### Service Stops Unexpectedly

**Check system logs:**

```bash
sudo journalctl -xe
```

**Enable persistent logging:**

```bash
sudo mkdir -p /var/log/journal
sudo systemctl restart systemd-journald
```

**Check OOM killer:**

```bash
dmesg | grep -i "killed process"
```

## Advanced Configuration

### Resource Limits

Limit CPU and memory:

```ini
[Service]
# Limit to 50% CPU
CPUQuota=50%

# Limit to 1GB RAM
MemoryMax=1G
MemoryHigh=800M

# Limit to 10000 open files
LimitNOFILE=10000
```

### Environment Variables

Override config with environment variables:

```ini
[Service]
Environment="DATABASE_URL=postgresql://..."
Environment="PORT=3000"
Environment="SECURE_COOKIES=true"
```

Or use environment file:

```ini
[Service]
EnvironmentFile=/etc/kaunta/kaunta.env
```

Create `/etc/kaunta/kaunta.env`:

```bash
DATABASE_URL=postgresql://kaunta:password@localhost:5432/kaunta
PORT=3000
SECURE_COOKIES=true
```

### Multiple Instances

Run multiple Kaunta instances:

**Instance 1:**

```ini
# /etc/systemd/system/kaunta@3000.service
[Unit]
Description=Kaunta Analytics Server (Port %i)
After=network-online.target postgresql.service

[Service]
User=kaunta
Group=kaunta
WorkingDirectory=/opt/kaunta
ExecStart=/usr/local/bin/kaunta --config /etc/kaunta/kaunta-%i.toml
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

**Start instances:**

```bash
sudo systemctl start kaunta@3000
sudo systemctl start kaunta@3001
```

### Automatic Restarts

Restart on failure with exponential backoff:

```ini
[Service]
Restart=on-failure
RestartSec=5s
StartLimitInterval=200
StartLimitBurst=3
```

### Pre/Post Start Commands

Run commands before/after start:

```ini
[Service]
ExecStartPre=/usr/bin/echo "Starting Kaunta..."
ExecStartPost=/usr/bin/echo "Kaunta started!"
ExecStopPost=/usr/bin/echo "Kaunta stopped"
```

## Security Hardening

### Restrict Filesystem Access

```ini
[Service]
# Read-only root filesystem
ProtectSystem=strict

# Protect home directories
ProtectHome=true

# Allow writes to specific paths
ReadWritePaths=/var/lib/kaunta

# Private /tmp
PrivateTmp=true

# Private /dev
PrivateDevices=true

# No new privileges
NoNewPrivileges=true
```

### Network Security

```ini
[Service]
# Restrict address families
RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX

# No setuid/setgid
RestrictSUIDSGID=true

# Deny privilege escalation
NoNewPrivileges=true
```

### System Calls

```ini
[Service]
# Deny system calls
SystemCallFilter=~@clock @debug @module @mount @obsolete @raw-io @reboot @swap

# Allow specific calls
SystemCallFilter=@system-service
```

## Monitoring & Alerts

### Check Service Health

```bash
#!/bin/bash
# /usr/local/bin/check-kaunta.sh

if systemctl is-active --quiet kaunta; then
    echo "✓ Kaunta is running"
    exit 0
else
    echo "✗ Kaunta is not running!"
    exit 1
fi
```

Make executable:

```bash
sudo chmod +x /usr/local/bin/check-kaunta.sh
```

### Email Alerts on Failure

```ini
[Unit]
OnFailure=kaunta-failure@%n.service
```

Create alert service:

```ini
# /etc/systemd/system/kaunta-failure@.service
[Unit]
Description=Alert on Kaunta failure

[Service]
Type=oneshot
ExecStart=/usr/local/bin/send-alert.sh %i
```

### Watchdog

Auto-restart if unresponsive:

```ini
[Service]
WatchdogSec=30
Restart=on-watchdog
```

## Backup & Recovery

### Backup Service Configuration

```bash
# Backup service file
sudo cp /etc/systemd/system/kaunta.service /backup/kaunta.service.bak

# Backup config
sudo cp /etc/kaunta/kaunta.toml /backup/kaunta.toml.bak
```

### Restore from Backup

```bash
# Restore service
sudo cp /backup/kaunta.service.bak /etc/systemd/system/kaunta.service

# Restore config
sudo cp /backup/kaunta.toml.bak /etc/kaunta/kaunta.toml

# Reload and restart
sudo systemctl daemon-reload
sudo systemctl restart kaunta
```

## Upgrading

### Binary Upgrade

```bash
# Stop service
sudo systemctl stop kaunta

# Backup current binary
sudo cp /usr/local/bin/kaunta /usr/local/bin/kaunta.old

# Install new binary
sudo curl -fsSL https://github.com/seuros/kaunta/releases/latest/download/kaunta-linux-amd64 -o /usr/local/bin/kaunta
sudo chmod +x /usr/local/bin/kaunta

# Start service
sudo systemctl start kaunta

# Check status
sudo systemctl status kaunta
```

### Rollback

```bash
# Stop service
sudo systemctl stop kaunta

# Restore old binary
sudo cp /usr/local/bin/kaunta.old /usr/local/bin/kaunta

# Start service
sudo systemctl start kaunta
```

## Docker Service

For Docker deployments:

```ini
# /etc/systemd/system/kaunta-docker.service
[Unit]
Description=Kaunta Analytics (Docker)
After=docker.service
Requires=docker.service

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/opt/kaunta
ExecStart=/usr/bin/docker-compose up -d
ExecStop=/usr/bin/docker-compose down
ExecReload=/usr/bin/docker-compose restart

[Install]
WantedBy=multi-user.target
```

## Related Topics

- [[Binary-Installation]] - Install Kaunta binary
- [[SSL-Configuration]] - Configure HTTPS
- [[Monitoring]] - Set up monitoring
- [[Configuration]] - Kaunta configuration options

## Next Steps

1. [[SSL-Configuration|Configure HTTPS]]
2. [[Monitoring|Set up monitoring]]
3. [[User-Management|Create users]]
4. [[Website-Setup|Register websites]]
