# Hetzner Cloud Deployment ⭐ Recommended

The most cost-effective way to deploy Kaunta - **€3.49/month** (or less with IPv6-only).

## Why Hetzner CX23?

| Feature | Hetzner CX23 | Hetzner CPX11 | AWS t3.small |
|---------|--------------|---------------|--------------|
| **Price** | **€3.49/month** | €4.49/month | $15-20/month |
| **vCPUs** | 2 shared | 2 dedicated | 2 |
| **RAM** | **4 GB** 🎯 | 2 GB | 2 GB |
| **Storage** | 40 GB NVMe | 40 GB NVMe | 30 GB EBS |
| **Transfer** | 1 TB | 1 TB | Pay per GB |
| **IPv6** | Free | Free | Extra cost |
| **Cost Savings** | - | 22% cheaper | **82% cheaper** |

**Why CX23 over CPX11?**
- ✅ **Double the RAM** (4GB vs 2GB) - better for PostgreSQL
- ✅ **€1/month cheaper** (€3.49 vs €4.49)
- ✅ Shared vCPU is fine for analytics workloads
- ⚡ **30%+ faster** (new AMD EPYC-Genoa processors)

**Extra Savings:**
- **Disable IPv4** and use only IPv6 → Save IPv4 address fee
- **Use Cloudflare proxy** → Free IPv4 access for users
- **Total cost**: €2-3/month possible!

Perfect for personal projects, small businesses, and startups.

## Prerequisites

- Hetzner Cloud account ([hetzner.com/cloud](https://www.hetzner.com/cloud))
- Domain with Cloudflare (for IPv6-only setup)
- SSH key pair

## Option 1: Automated Deployment (Terraform)

### 1. Install Tools

```bash
# Install Terraform via mise (recommended)
mise use terraform@latest

# Or use system package manager
# Ubuntu/Debian:
sudo apt install terraform

# macOS:
brew install terraform
```

### 2. Create Deployment Files

Create `main.tf`:

```hcl
terraform {
  required_providers {
    hcloud = {
      source  = "hetznercloud/hcloud"
      version = "~> 1.56"
    }
  }
}

provider "hcloud" {
  token = var.hcloud_token
}

variable "hcloud_token" {
  description = "Hetzner Cloud API token"
  type        = string
  sensitive   = true
}

variable "server_name" {
  description = "Server name"
  default     = "kaunta-analytics"
}

variable "kaunta_domain" {
  description = "Domain for Kaunta"
  default     = "analytics.yourdomain.com"
}

variable "kaunta_db_password" {
  description = "PostgreSQL password"
  type        = string
  sensitive   = true
}

variable "enable_ipv4" {
  description = "Enable IPv4 (disable to save cost with Cloudflare proxy)"
  type        = bool
  default     = true  # Set false for IPv6-only + Cloudflare
}

# SSH key
resource "hcloud_ssh_key" "default" {
  name       = "kaunta-key"
  public_key = file("~/.ssh/id_rsa.pub")
}

# Server - CX23: 2 vCPU, 4GB RAM, 40GB NVMe, €3.49/month
resource "hcloud_server" "kaunta" {
  name        = var.server_name
  server_type = "cx23"      # Cost-optimized: 2 vCPU, 4GB RAM
  image       = "ubuntu-24.04"
  location    = "nbg1"      # Nuremberg, Germany (cheapest EU)
  ssh_keys    = [hcloud_ssh_key.default.id]

  public_net {
    ipv4_enabled = var.enable_ipv4
    ipv6_enabled = true
  }

  user_data = templatefile("${path.module}/cloud-init.yml", {
    kaunta_domain      = var.kaunta_domain
    kaunta_db_password = var.kaunta_db_password
    kaunta_db_name     = "kaunta"
    kaunta_db_user     = "kaunta"
    kaunta_port        = "3000"
  })

  labels = {
    type        = "analytics"
    application = "kaunta"
    tier        = "production"
  }
}

# Firewall
resource "hcloud_firewall" "kaunta" {
  name = "${var.server_name}-firewall"

  rule {
    direction = "in"
    protocol  = "tcp"
    port      = "22"
    source_ips = ["0.0.0.0/0", "::/0"]
  }

  rule {
    direction = "in"
    protocol  = "tcp"
    port      = "80"
    source_ips = ["0.0.0.0/0", "::/0"]
  }

  rule {
    direction = "in"
    protocol  = "tcp"
    port      = "443"
    source_ips = ["0.0.0.0/0", "::/0"]
  }
}

resource "hcloud_firewall_attachment" "kaunta" {
  firewall_id = hcloud_firewall.kaunta.id
  server_ids  = [hcloud_server.kaunta.id]
}

# Outputs
output "server_ipv4" {
  value       = var.enable_ipv4 ? hcloud_server.kaunta.ipv4_address : "IPv4 disabled - use IPv6 or Cloudflare"
  description = "Server IPv4 address (if enabled)"
}

output "server_ipv6" {
  value       = hcloud_server.kaunta.ipv6_address
  description = "Server IPv6 address"
}

output "ssh_command" {
  value       = var.enable_ipv4 ? "ssh root@${hcloud_server.kaunta.ipv4_address}" : "ssh root@[${hcloud_server.kaunta.ipv6_address}]"
  description = "SSH connection command"
}

output "cloudflare_dns_note" {
  value       = var.enable_ipv4 ? "Set A record to ${hcloud_server.kaunta.ipv4_address}" : "Set AAAA record to ${hcloud_server.kaunta.ipv6_address} and enable Cloudflare proxy"
  description = "DNS configuration note"
}
```

Create `cloud-init.yml` (copy from terraform_v5/kaunta-test/templates/cloud-init.yml)

### 3. Deploy

**Standard deployment (with IPv4):**

```bash
export TF_VAR_hcloud_token="your_hetzner_api_token"
export TF_VAR_kaunta_db_password="your_secure_password"
export TF_VAR_kaunta_domain="analytics.yourdomain.com"

terraform init
terraform apply
```

**Cost-optimized (IPv6-only + Cloudflare):**

```bash
export TF_VAR_hcloud_token="your_hetzner_api_token"
export TF_VAR_kaunta_db_password="your_secure_password"
export TF_VAR_kaunta_domain="analytics.yourdomain.com"
export TF_VAR_enable_ipv4="false"  # Disable IPv4

terraform init
terraform apply
```

Deployment takes 5-10 minutes.

### 4. Configure Cloudflare (for IPv6-only)

If you disabled IPv4:

1. Add DNS record:
   - **Type**: AAAA
   - **Name**: analytics
   - **IPv6**: (from terraform output)
   - **Proxy**: ✅ **Enabled** (orange cloud)
   - **TTL**: Auto

2. Cloudflare will provide IPv4 access to users automatically!

## Option 2: Manual Setup

### 1. Create Server

Via Hetzner Cloud Console:
1. Log in to [console.hetzner.cloud](https://console.hetzner.cloud)
2. Create new project
3. Add server:
   - **Type**: **CX23** (€3.49/month) ⭐ Recommended
     - Or CPX11 (€4.49/month) if you need dedicated vCPU
   - **Image**: Ubuntu 24.04
   - **Location**: Nuremberg (nbg1) - cheapest EU location
   - **IPv4**: Disable if using Cloudflare (saves money)
   - **IPv6**: Enable
   - **SSH Key**: Add your public key
   - **Name**: kaunta-analytics

### 2. Connect to Server

**With IPv4:**
```bash
ssh root@YOUR_SERVER_IP
```

**IPv6-only:**
```bash
ssh root@[YOUR_IPV6_ADDRESS]
```

### 3. Run Installation Script

```bash
# Update system
apt update && apt upgrade -y

# Install dependencies
apt install -y curl nginx certbot python3-certbot-nginx postgresql

# Install Kaunta
export KAUNTA_INSTALL_ASSUME_SUDO=always
curl -fsSL https://raw.githubusercontent.com/seuros/kaunta/master/scripts/install.sh | bash -s -- --system --yes
```

### 4. Configure Database

```bash
# Create PostgreSQL user and database
sudo -u postgres psql <<EOF
CREATE DATABASE kaunta;
CREATE USER kaunta WITH ENCRYPTED PASSWORD 'your_secure_password';
GRANT ALL PRIVILEGES ON DATABASE kaunta TO kaunta;
GRANT ALL ON SCHEMA public TO kaunta;
EOF
```

### 5. Create Kaunta User & Config

```bash
# Create user
useradd --system --create-home --shell /bin/bash kaunta
mkdir -p /var/lib/kaunta /home/kaunta/.config/kaunta
chown -R kaunta:kaunta /var/lib/kaunta /home/kaunta/.config

# Create config
cat > /var/lib/kaunta/kaunta.toml <<EOF
database_url = "postgresql://kaunta:your_secure_password@localhost:5432/kaunta?sslmode=disable"
port = "3000"
data_dir = "/var/lib/kaunta"
secure_cookies = true
EOF

# Copy for CLI (XDG compliant)
cp /var/lib/kaunta/kaunta.toml /home/kaunta/.config/kaunta/kaunta.toml
chown kaunta:kaunta /home/kaunta/.config/kaunta/kaunta.toml
```

### 6. Create Systemd Service

```bash
cat > /etc/systemd/system/kaunta.service <<EOF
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
EOF
```

### 7. Start Service

```bash
systemctl daemon-reload
systemctl enable kaunta
systemctl start kaunta

# Verify
systemctl status kaunta
curl http://localhost:3000/up
```

### 8. Configure Nginx

**For Cloudflare proxy (IPv6-only):**

```bash
cat > /etc/nginx/sites-available/kaunta <<'EOF'
server {
    listen [::]:80;
    listen [::]:443 ssl http2;
    server_name analytics.yourdomain.com;

    # Cloudflare origin certificate (generate in Cloudflare dashboard)
    # ssl_certificate /etc/nginx/ssl/cloudflare-origin.crt;
    # ssl_certificate_key /etc/nginx/ssl/cloudflare-origin.key;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_buffering off;
    }

    location /up {
        proxy_pass http://localhost:3000/up;
        access_log off;
    }
}
EOF
```

**For standard IPv4:**

```bash
cat > /etc/nginx/sites-available/kaunta <<'EOF'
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
        proxy_buffering off;
    }

    location /up {
        proxy_pass http://localhost:3000/up;
        access_log off;
    }
}
EOF
```

Enable:

```bash
ln -sf /etc/nginx/sites-available/kaunta /etc/nginx/sites-enabled/
rm -f /etc/nginx/sites-enabled/default
nginx -t && systemctl reload nginx
```

### 9. Setup SSL

**With Cloudflare (recommended):**
- Generate Cloudflare Origin Certificate in dashboard
- Install on server
- Or use Cloudflare's "Full (strict)" mode

**With Let's Encrypt:**
```bash
certbot --nginx -d analytics.yourdomain.com
```

## Post-Deployment

### Create Admin User

```bash
sudo -u kaunta kaunta user create admin --password "your_admin_password"
```

### Register Website

```bash
sudo -u kaunta kaunta website create yourdomain.com --name "My Website"
```

### Get Tracking Code

```bash
sudo -u kaunta kaunta website tracking-code yourdomain.com
```

## DNS Configuration

### Standard (IPv4)

```
Type: A
Name: analytics
Value: YOUR_SERVER_IPv4
TTL: 300
```

### IPv6-only + Cloudflare ⭐ Recommended

```
Type: AAAA
Name: analytics
Value: YOUR_SERVER_IPv6
Proxy: ✅ Enabled (orange cloud)
TTL: Auto
```

Cloudflare automatically provides IPv4 access for users!

## Cost Breakdown

### Option 1: Standard (IPv4 + IPv6)

| Item | Cost |
|------|------|
| CX23 Server | €3.49/month |
| Primary IPv4 | **+€0.50/month** |
| IPv6 | Free |
| Snapshot (optional) | €0.50/month |
| **Total** | **€3.99-4.49/month** |

### Option 2: IPv6-only + Cloudflare ⭐ Maximum Savings

| Item | Cost |
|------|------|
| CX23 Server | €3.49/month |
| Primary IPv4 | **€0** (disabled, save €0.50!) |
| IPv6 | Free |
| Cloudflare proxy | €0 (free tier) |
| Snapshot (optional) | €0.50/month |
| **Total** | **€3.49-3.99/month** |

**💰 Savings: €6/year** by going IPv6-only + Cloudflare!

**vs AWS**: Save **$11-16/month** (76-82% cheaper)

## Server Options Comparison

| Type | vCPU | RAM | Storage | Price | Best For |
|------|------|-----|---------|-------|----------|
| **CX23** ⭐ | 2 shared | 4 GB | 40 GB | €3.49 | **Recommended** - Best value |
| CPX11 | 2 dedicated | 2 GB | 40 GB | €4.49 | Need dedicated CPU |
| CX33 | 2 shared | 8 GB | 80 GB | €6.49 | High traffic |
| CPX21 | 3 dedicated | 4 GB | 80 GB | €8.99 | CPU-intensive |

## Monitoring & Maintenance

### Check Service Status

```bash
systemctl status kaunta postgresql nginx
```

### View Logs

```bash
# Kaunta logs
journalctl -u kaunta -f

# Nginx logs
tail -f /var/log/nginx/access.log

# PostgreSQL logs
tail -f /var/log/postgresql/postgresql-18-main.log
```

### Backups

```bash
# Database backup
sudo -u postgres pg_dump kaunta > kaunta-backup-$(date +%Y%m%d).sql

# Automated daily backups
cat > /etc/cron.daily/backup-kaunta <<'EOF'
#!/bin/bash
BACKUP_DIR="/var/backups/kaunta"
mkdir -p $BACKUP_DIR
sudo -u postgres pg_dump kaunta | gzip > $BACKUP_DIR/kaunta-$(date +%Y%m%d).sql.gz
find $BACKUP_DIR -name "kaunta-*.sql.gz" -mtime +7 -delete
EOF

chmod +x /etc/cron.daily/backup-kaunta
```

## Scaling

### Vertical Scaling (Instant, No Data Loss)

Via Terraform:

```hcl
resource "hcloud_server" "kaunta" {
  server_type = "cx33"  # 2 vCPU, 8GB RAM, €6.49/month
  # or
  server_type = "cpx21" # 3 vCPU, 4GB RAM, €8.99/month
}
```

Via Console: Power off → Resize → Power on

### Horizontal Scaling

- Hetzner Load Balancer: €5/month
- Multiple Kaunta instances
- Managed PostgreSQL (when available)

## Locations

Choose closest to users:

| Location | Code | Region | CX23 Price |
|----------|------|--------|------------|
| **Nuremberg** | nbg1 | Germany 🇩🇪 | €3.49 |
| **Falkenstein** | fsn1 | Germany 🇩🇪 | €3.49 |
| **Helsinki** | hel1 | Finland 🇫🇮 | €3.49 |
| Ashburn | ash | USA 🇺🇸 | €3.85 |
| Hillsboro | hil | USA 🇺🇸 | €3.85 |
| Singapore | sin | Singapore 🇸🇬 | €4.15 |

**Tip**: EU locations are cheapest!

## Troubleshooting

### IPv6-only: Can't SSH

If you're on IPv4-only network:

```bash
# Use an IPv6 gateway or proxy
ssh -J ipv6-jumphost.example.com root@[YOUR_IPV6]

# Or temporarily enable IPv4 in Hetzner console
```

### Cloudflare SSL Issues

Use Cloudflare Origin Certificate or "Full" SSL mode (not "Flexible").

### Service not starting

```bash
journalctl -u kaunta -n 50
# Check database connection, port conflicts, permissions
```

See [[Troubleshooting]] for more solutions.

## Next Steps

1. [[SSL Configuration]] - Secure with HTTPS
2. [[User Management]] - Create users
3. [[Website Setup]] - Register websites
4. [[Monitoring]] - Set up monitoring
5. [[Tracking Integration]] - Add tracking code

## References

- [Hetzner Cloud Docs](https://docs.hetzner.com/cloud/)
- [Hetzner Cloud Pricing](https://www.hetzner.com/cloud)
- [Terraform Hetzner Provider](https://registry.terraform.io/providers/hetznercloud/hcloud/latest/docs)
- [Cloudflare IPv6](https://www.cloudflare.com/learning/network-layer/what-is-ipv6/)
