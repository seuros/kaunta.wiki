# Configuration

Configure Kaunta after installation using TOML config files or environment variables.

## Configuration Methods

Kaunta supports multiple configuration methods in priority order:

1. **Command-line flags** (highest priority)
2. **Config file** (`kaunta.toml`)
3. **Environment variables** (lowest priority)

## Config File (Recommended)

Kaunta uses TOML format and follows the XDG Base Directory specification.

### Config File Locations

Kaunta searches for `kaunta.toml` in:

1. **Current directory**: `./kaunta.toml`
2. **XDG config directory**: `$XDG_CONFIG_HOME/kaunta/kaunta.toml`
   - Default: `~/.config/kaunta/kaunta.toml`

### Create Config File

```bash
# Create XDG config directory (user-specific)
mkdir -p ~/.config/kaunta

# Create config file
cat > ~/.config/kaunta/kaunta.toml <<EOF
database_url = "postgresql://kaunta:password@localhost:5432/kaunta"
port = "3000"
data_dir = "./data"
secure_cookies = true
trusted_origins = "localhost,example.com"
EOF
```

### Config File Options

```toml
# Required
database_url = "postgresql://kaunta:password@localhost:5432/kaunta"

# Optional
port = "3000"                        # HTTP port (default: 3000)
data_dir = "./data"                  # Data directory (default: ./data)
secure_cookies = true                # Use secure cookies (default: true)
trusted_origins = "localhost,example.com"  # Comma-separated list of trusted domains
```

### System-Wide vs User Config

**User-specific** (recommended for development):
```bash
~/.config/kaunta/kaunta.toml
```

**System-wide** (for production with systemd):
```bash
/etc/kaunta/kaunta.toml  # Not XDG, but common for system services
```

Or use the current directory where Kaunta runs:
```bash
/opt/kaunta/kaunta.toml
```

## Environment Variables

Alternative to config file. Environment variables have lower priority than config files.

### Required

| Variable | Description | Example |
|----------|-------------|---------|
| `DATABASE_URL` | PostgreSQL connection string | `postgresql://kaunta:password@localhost:5432/kaunta?sslmode=disable` |

### Optional

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `3000` | Application HTTP port |
| `DATA_DIR` | `./data` | Data directory path |
| `SECURE_COOKIES` | `true` | Use secure cookies (set `false` for HTTP-only dev) |
| `TRUSTED_ORIGINS` | `localhost` | Comma-separated list of trusted domains |
| `GEOIP_DB_PATH` | `./GeoLite2-City.mmdb` | Path to MaxMind GeoIP database |

## Database Setup

### PostgreSQL Configuration

Requirements:
- PostgreSQL 17+ (18 recommended)
- Connection via TCP or Unix socket
- SSL optional but recommended for remote connections

### Connection String Format

```
postgresql://[user]:[password]@[host]:[port]/[database]?[parameters]
```

Examples:

```bash
# Local connection without SSL
DATABASE_URL="postgresql://kaunta:password@localhost:5432/kaunta?sslmode=disable"

# Remote connection with SSL
DATABASE_URL="postgresql://kaunta:password@db.example.com:5432/kaunta?sslmode=require"

# Unix socket connection
DATABASE_URL="postgresql://kaunta:password@/kaunta?host=/var/run/postgresql"
```

### Initial Database Setup

Migrations run automatically on first start. To verify:

```bash
# Check if tables exist
sudo -u postgres psql -d kaunta -c "\dt"
```

Expected tables:
- `users`
- `websites`
- `events`
- `pageviews`
- `sessions`

## GeoIP Database

Kaunta uses MaxMind GeoLite2 for location tracking.

### Download Database

```bash
# Create directory
sudo mkdir -p /opt/kaunta/geoip

# Download (requires MaxMind account)
wget "https://download.maxmind.com/app/geoip_download?edition_id=GeoLite2-City&license_key=YOUR_KEY&suffix=tar.gz" -O GeoLite2-City.tar.gz

# Extract
tar -xzf GeoLite2-City.tar.gz
sudo mv GeoLite2-City_*/GeoLite2-City.mmdb /opt/kaunta/geoip/

# Set permissions
sudo chown -R kaunta:kaunta /opt/kaunta/geoip
```

### Configure Path

```bash
# In systemd service or docker-compose
Environment="GEOIP_DB_PATH=/opt/kaunta/geoip/GeoLite2-City.mmdb"
```

### Auto-Update (Optional)

Add cron job to update monthly:

```bash
# /etc/cron.monthly/update-geoip
#!/bin/bash
cd /opt/kaunta/geoip
wget "https://download.maxmind.com/app/geoip_download?edition_id=GeoLite2-City&license_key=YOUR_KEY&suffix=tar.gz" -O GeoLite2-City.tar.gz
tar -xzf GeoLite2-City.tar.gz --strip-components=1
systemctl restart kaunta
```

## Logging

### Log Levels

- `debug`: Verbose logging for development
- `info`: Normal operational messages
- `warn`: Warning messages
- `error`: Error messages only

### View Logs

**Systemd**:
```bash
sudo journalctl -u kaunta -f
```

**Docker**:
```bash
docker logs -f kaunta
```

**Docker Compose**:
```bash
docker-compose logs -f kaunta
```

## Performance Tuning

### Database Connection Pool

Default settings work for most deployments. For high traffic:

```sql
-- Increase max connections
ALTER SYSTEM SET max_connections = '200';
ALTER SYSTEM SET shared_buffers = '256MB';
SELECT pg_reload_conf();
```

### Application Settings

For high-traffic sites, increase system resources:
- **RAM**: 2GB minimum, 4GB+ recommended
- **CPU**: 2+ cores
- **Storage**: SSD recommended

## Security

### Database Security

1. **Use strong passwords**:
   ```bash
   # Generate strong password
   openssl rand -base64 32
   ```

2. **Restrict database access**:
   ```bash
   # /etc/postgresql/17/main/pg_hba.conf
   # Allow only local connections
   local   kaunta    kaunta    scram-sha-256
   host    kaunta    kaunta    127.0.0.1/32    scram-sha-256
   ```

3. **Enable SSL** for remote connections

### Application Security

1. **Run behind reverse proxy** (Nginx/Caddy)
2. **Enable HTTPS** - see [[SSL Configuration]]
3. **Use firewall** to restrict access:
   ```bash
   # Allow only HTTP/HTTPS
   sudo ufw allow 80/tcp
   sudo ufw allow 443/tcp
   sudo ufw enable
   ```

## Next Steps

After configuration:

1. [[User Management]] - Create admin user
2. [[Website Setup]] - Register websites
3. [[SSL Configuration]] - Enable HTTPS
4. [[Monitoring]] - Set up monitoring

## Troubleshooting

- **Database connection failed**: Check `DATABASE_URL` format
- **GeoIP not working**: Verify database path and permissions
- **Permission denied**: Check user/group ownership

See [[Troubleshooting]] for more issues.
