# Hetzner Cloud Deployment ⭐ Recommended

The most cost-effective way to deploy Kaunta - only **€4/month** for a production-ready setup.

## Why Hetzner?

| Feature | Hetzner CPX11 | AWS t3.small |
|---------|---------------|--------------|
| **Price** | **€4/month** | $18/month |
| **vCPUs** | 2 shared | 2 |
| **RAM** | 2 GB | 2 GB |
| **Storage** | 40 GB NVMe | 30 GB EBS |
| **Transfer** | 20 TB | Pay per GB |
| **Locations** | EU + US | Global |
| **Cost Savings** | - | **77% cheaper** |

Perfect for personal projects, small businesses, and startups.

## Prerequisites

- Hetzner Cloud account ([hetzner.com/cloud](https://www.hetzner.com/cloud))
- Domain name for your analytics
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
      version = "~> 1.45"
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

# SSH key
resource "hcloud_ssh_key" "default" {
  name       = "kaunta-key"
  public_key = file("~/.ssh/id_rsa.pub")
}

# Server
resource "hcloud_server" "kaunta" {
  name        = var.server_name
  server_type = "cpx11"     # 2 vCPU, 2GB RAM, €4/month
  image       = "ubuntu-24.04"
  location    = "nbg1"      # Nuremberg, Germany
  ssh_keys    = [hcloud_ssh_key.default.id]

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
output "server_ip" {
  value       = hcloud_server.kaunta.ipv4_address
  description = "Server public IP address"
}

output "ssh_command" {
  value       = "ssh root@${hcloud_server.kaunta.ipv4_address}"
  description = "SSH connection command"
}

output "kaunta_url" {
  value       = "http://${hcloud_server.kaunta.ipv4_address}"
  description = "Kaunta URL (before DNS setup)"
}
```

Create `cloud-init.yml` (copy from the AWS cloud-init template or use the one from terraform_v5/kaunta-test/templates/)

### 3. Deploy

```bash
# Set Hetzner API token
export TF_VAR_hcloud_token="your_hetzner_api_token"
export TF_VAR_kaunta_db_password="your_secure_password"
export TF_VAR_kaunta_domain="analytics.yourdomain.com"

# Initialize
terraform init

# Preview changes
terraform plan

# Deploy
terraform apply
```

Deployment takes 5-10 minutes.

### 4. Get Connection Info

```bash
terraform output
```

## Option 2: Manual Setup

### 1. Create Server

Via Hetzner Cloud Console:
1. Log in to [console.hetzner.cloud](https://console.hetzner.cloud)
2. Create new project
3. Add server:
   - **Type**: CPX11 (€4/month)
   - **Image**: Ubuntu 24.04
   - **Location**: Nuremberg (nbg1) or your preferred
   - **SSH Key**: Add your public key
   - **Name**: kaunta-analytics

### 2. Connect to Server

```bash
ssh root@YOUR_SERVER_IP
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
mkdir -p /var/lib/kaunta /home/kaunta/.kaunta
chown -R kaunta:kaunta /var/lib/kaunta /home/kaunta/.kaunta

# Create config
cat > /var/lib/kaunta/kaunta.toml <<EOF
database_url = "postgresql://kaunta:your_secure_password@localhost:5432/kaunta?sslmode=disable"
port = "3000"
data_dir = "/var/lib/kaunta"
secure_cookies = true
EOF

# Copy for CLI
cp /var/lib/kaunta/kaunta.toml /home/kaunta/.kaunta/kaunta.toml
chown kaunta:kaunta /home/kaunta/.kaunta/kaunta.toml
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

```bash
cat > /etc/nginx/sites-available/kaunta <<EOF
server {
    listen 80;
    listen [::]:80;
    server_name analytics.yourdomain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
        proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto \$scheme;
        proxy_buffering off;
    }

    location /up {
        proxy_pass http://localhost:3000/up;
        access_log off;
    }
}
EOF

# Enable
ln -sf /etc/nginx/sites-available/kaunta /etc/nginx/sites-enabled/
rm -f /etc/nginx/sites-enabled/default
nginx -t && systemctl reload nginx
```

### 9. Setup SSL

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

Point your domain to the server IP:

```
Type: A
Name: analytics (or your subdomain)
Value: YOUR_SERVER_IP
TTL: 300
```

If using Cloudflare:
- **Proxied**: Disable (use DNS only) for initial setup
- Enable proxy after SSL is configured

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
tail -f /var/log/nginx/error.log

# PostgreSQL logs
tail -f /var/log/postgresql/postgresql-17-main.log
```

### Backups

#### Database Backup

```bash
# Manual backup
sudo -u postgres pg_dump kaunta > kaunta-backup-$(date +%Y%m%d).sql

# Automated daily backups
cat > /etc/cron.daily/backup-kaunta <<'EOF'
#!/bin/bash
BACKUP_DIR="/var/backups/kaunta"
mkdir -p $BACKUP_DIR
sudo -u postgres pg_dump kaunta | gzip > $BACKUP_DIR/kaunta-$(date +%Y%m%d).sql.gz
# Keep last 7 days
find $BACKUP_DIR -name "kaunta-*.sql.gz" -mtime +7 -delete
EOF

chmod +x /etc/cron.daily/backup-kaunta
```

#### Server Snapshots

Create snapshots via Hetzner Console:
1. Go to server details
2. Click "Create Snapshot"
3. Automated snapshots: Enable in server settings

Cost: €0.0119/GB/month (about €0.50/month for 40GB)

## Scaling

### Vertical Scaling

Upgrade server type via Terraform:

```hcl
resource "hcloud_server" "kaunta" {
  server_type = "cpx21"  # 3 vCPU, 4GB RAM, €8/month
  # or
  server_type = "cpx31"  # 4 vCPU, 8GB RAM, €16/month
}
```

Or via Console:
1. Power off server
2. Resize server type
3. Power on

**No data loss** - instant resize!

### Horizontal Scaling

For high traffic:
1. Use Hetzner Load Balancer (€5/month)
2. Deploy multiple Kaunta instances
3. Migrate to managed PostgreSQL

## Cost Breakdown

| Item | Cost |
|------|------|
| CPX11 Server | €4.00/month |
| Snapshot (optional) | €0.50/month |
| **Total** | **€4.50/month** |

**Compared to AWS**: Save **€17/month** (77% cheaper)

## Locations

Choose closest to your users:

| Location | Code | Region |
|----------|------|--------|
| Nuremberg | nbg1 | Germany 🇩🇪 |
| Falkenstein | fsn1 | Germany 🇩🇪 |
| Helsinki | hel1 | Finland 🇫🇮 |
| Ashburn | ash | USA 🇺🇸 |
| Hillsboro | hil | USA 🇺🇸 |

## Cleanup

### Via Terraform

```bash
terraform destroy
```

### Manual

Via Hetzner Console:
1. Delete server
2. Delete firewall
3. Delete SSH key (optional)

## Troubleshooting

### Can't connect to server

```bash
# Check firewall rules
hcloud firewall describe kaunta-analytics-firewall

# Test SSH
ssh -v root@YOUR_SERVER_IP
```

### Installation failed

```bash
# Check cloud-init logs
ssh root@YOUR_SERVER_IP 'tail -f /var/log/cloud-init-output.log'
```

### Service not starting

```bash
ssh root@YOUR_SERVER_IP 'journalctl -u kaunta -n 50'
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
