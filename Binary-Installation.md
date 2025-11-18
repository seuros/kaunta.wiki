# Binary Installation

Install Kaunta directly on your Linux server using the official installation script.

## Prerequisites

- **OS**: Linux (Ubuntu 24.04+ recommended)
- **Database**: PostgreSQL 17+ (18 recommended)
- **RAM**: 512MB minimum
- **Access**: Root or sudo privileges

## Quick Installation

### One-Line Install

```bash
curl -fsSL https://raw.githubusercontent.com/seuros/kaunta/master/scripts/install.sh | bash -s -- --system --yes
```

This automatically:
- Downloads the latest binary
- Installs to `/usr/local/bin/kaunta`
- Makes it executable
- Sets proper permissions

## Manual Installation

### 1. Install Dependencies

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install -y postgresql nginx certbot python3-certbot-nginx curl
```

### 2. Install PostgreSQL 18 (Recommended)

```bash
# Add PostgreSQL repository
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | \
  sudo gpg --dearmor -o /usr/share/keyrings/postgresql-archive-keyring.gpg

echo "deb [signed-by=/usr/share/keyrings/postgresql-archive-keyring.gpg] http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" | \
  sudo tee /etc/apt/sources.list.d/pgdg.list

sudo apt update
sudo apt install -y postgresql-18
```

### 3. Configure Database

```bash
# Create database and user
sudo -u postgres psql <<EOF
CREATE DATABASE kaunta;
CREATE USER kaunta WITH ENCRYPTED PASSWORD 'your_secure_password';
GRANT ALL PRIVILEGES ON DATABASE kaunta TO kaunta;
EOF

# Grant schema permissions
sudo -u postgres psql -d kaunta -c "GRANT ALL ON SCHEMA public TO kaunta;"
```

### 4. Create System User

```bash
# Create kaunta user with home directory
sudo useradd --system --create-home --shell /bin/bash kaunta

# Create directories
sudo mkdir -p /var/lib/kaunta /home/kaunta/.config/kaunta
sudo chown -R kaunta:kaunta /var/lib/kaunta /home/kaunta/.config
```

### 5. Install Kaunta Binary

```bash
# Using official installer
export KAUNTA_INSTALL_ASSUME_SUDO=always
curl -fsSL https://raw.githubusercontent.com/seuros/kaunta/master/scripts/install.sh | bash -s -- --system --yes
```

Binary will be installed to: `/usr/local/bin/kaunta`

### 6. Create Configuration

Create `/var/lib/kaunta/kaunta.toml`:

```toml
# Kaunta Configuration
database_url = "postgresql://kaunta:your_secure_password@localhost:5432/kaunta?sslmode=disable"
port = "3000"
data_dir = "/var/lib/kaunta"
secure_cookies = true
```

Copy for CLI access (XDG compliant):

```bash
sudo cp /var/lib/kaunta/kaunta.toml /home/kaunta/.config/kaunta/kaunta.toml
sudo chown kaunta:kaunta /home/kaunta/.config/kaunta/kaunta.toml
```

### 7. Create Systemd Service

Create `/etc/systemd/system/kaunta.service`:

```ini
[Unit]
Description=Kaunta Analytics Server
After=network.target postgresql.service
Requires=postgresql.service

[Service]
Type=simple
User=kaunta
Group=kaunta
WorkingDirectory=/var/lib/kaunta
ExecStart=/usr/local/bin/kaunta
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
```

### 8. Start Service

```bash
sudo systemctl daemon-reload
sudo systemctl enable kaunta
sudo systemctl start kaunta

# Wait for startup
sleep 3

# Verify
sudo systemctl status kaunta
curl http://localhost:3000/up
```

### 9. Create Admin User

```bash
sudo -u kaunta kaunta user create admin --password "your_admin_password"
```

### 10. Register First Website

```bash
sudo -u kaunta kaunta website create yourdomain.com --name "My Website"
```

### 11. Get Tracking Code

```bash
sudo -u kaunta kaunta website tracking-code yourdomain.com
```

## Configure Nginx

Create `/etc/nginx/sites-available/kaunta`:

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name analytics.yourdomain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_buffering off;
    }

    # Health check endpoint
    location /up {
        proxy_pass http://localhost:3000/up;
        access_log off;
    }
}
```

Enable site:

```bash
sudo ln -sf /etc/nginx/sites-available/kaunta /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx
```

## File Locations

| Item | Path |
|------|------|
| Binary | `/usr/local/bin/kaunta` |
| Service Config | `/var/lib/kaunta/kaunta.toml` |
| CLI Config (XDG) | `/home/kaunta/.config/kaunta/kaunta.toml` |
| Working Directory | `/var/lib/kaunta` |
| Data Directory | `/var/lib/kaunta` |
| Systemd Service | `/etc/systemd/system/kaunta.service` |
| Nginx Config | `/etc/nginx/sites-available/kaunta` |

## Service Management

```bash
# Status
sudo systemctl status kaunta

# Logs
sudo journalctl -u kaunta -f

# Restart
sudo systemctl restart kaunta

# Stop
sudo systemctl stop kaunta

# Disable
sudo systemctl disable kaunta
```

## Updating

```bash
# Download new version
export KAUNTA_INSTALL_ASSUME_SUDO=always
curl -fsSL https://raw.githubusercontent.com/seuros/kaunta/master/scripts/install.sh | bash -s -- --system --yes

# Restart service
sudo systemctl restart kaunta
```

## Next Steps

1. [[SSL Configuration]] - Enable HTTPS
2. [[Website Setup]] - Add more websites
3. [[Monitoring]] - Set up monitoring
4. [[Tracking Integration]] - Add tracking to your sites

## Troubleshooting

### Service won't start

```bash
# Check logs
sudo journalctl -u kaunta -n 50

# Common issues:
# - Database connection failed (check kaunta.toml)
# - Port already in use (check with: sudo netstat -tlnp | grep 3000)
# - Permissions error (check file ownership)
```

### Database connection failed

```bash
# Test PostgreSQL connection
sudo -u postgres psql -d kaunta -c "SELECT version();"

# Check if kaunta user exists
sudo -u postgres psql -c "\du kaunta"

# Verify password in kaunta.toml matches database
```

### Can't create users/websites

```bash
# Ensure CLI config exists (XDG path)
ls -la /home/kaunta/.config/kaunta/kaunta.toml

# Check permissions
sudo chown kaunta:kaunta /home/kaunta/.config/kaunta/kaunta.toml

# Run as kaunta user
sudo -u kaunta kaunta user list
```

See [[Troubleshooting]] for more solutions.
