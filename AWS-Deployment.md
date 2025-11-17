# AWS Deployment with Terraform

Production-ready deployment of Kaunta on AWS EC2 using Terraform.

## Architecture

```
┌─────────────────────────────────────────┐
│         AWS EC2 t3.small                │
│  ┌─────────────────────────────────┐   │
│  │   Nginx (Port 80/443)           │   │
│  │   Reverse proxy + SSL           │   │
│  └──────────────┬──────────────────┘   │
│                 │                       │
│  ┌──────────────▼──────────────────┐   │
│  │   Kaunta (Port 3000)            │   │
│  │   Analytics application         │   │
│  └──────────────┬──────────────────┘   │
│                 │                       │
│  ┌──────────────▼──────────────────┐   │
│  │   PostgreSQL 17 (Port 5432)     │   │
│  │   Local socket connection       │   │
│  └─────────────────────────────────┘   │
└─────────────────────────────────────────┘
```

## Prerequisites

- Terraform 1.5+
- AWS account with CLI configured
- Domain name for DNS setup

## Deployment Steps

### 1. Clone Repository

```bash
git clone https://github.com/seuros/kaunta-terraform.git
cd kaunta-terraform
```

### 2. Configure Variables

Create `terraform.tfvars`:

```hcl
aws_region         = "us-east-1"
instance_type      = "t3.small"
kaunta_db_password = "your_secure_password"
kaunta_domain      = "analytics.yourdomain.com"
ssh_public_key     = "ssh-rsa AAAA..."
```

### 3. Initialize Terraform

```bash
terraform init
```

### 4. Review Plan

```bash
terraform plan
```

### 5. Deploy

```bash
terraform apply
```

Deployment takes 5-10 minutes and includes:
- EC2 instance provisioning
- PostgreSQL 17 installation
- Kaunta build from source
- Nginx configuration
- Systemd service setup

### 6. Get Connection Info

```bash
terraform output kaunta_test_info
```

Returns:
- Public IP address
- Kaunta URL
- SSH connection command

## Resources Created

- **EC2 Instance**: t3.small (2 vCPU, 2GB RAM)
- **EBS Volume**: 30GB gp3 storage
- **Elastic IP**: Static IP address
- **Security Group**: Ports 22, 80, 443
- **DNS Record**: A record in Cloudflare (if configured)

## Post-Deployment

### SSH Access

```bash
ssh -i ~/.ssh/your-key ubuntu@<INSTANCE_IP>
```

### Monitor Installation

```bash
ssh ubuntu@<INSTANCE_IP> 'tail -f /var/log/kaunta-install.log'
```

### Create Admin User

```bash
ssh ubuntu@<INSTANCE_IP>
sudo -u kaunta /opt/kaunta/kaunta user create admin
```

### Register Website

```bash
sudo -u kaunta /opt/kaunta/kaunta website create yourdomain.com --name "My Website"
```

### Get Tracking Code

```bash
sudo -u kaunta /opt/kaunta/kaunta website tracking-code yourdomain.com
```

## SSL Setup

Enable HTTPS with Let's Encrypt:

```bash
ssh ubuntu@<INSTANCE_IP>
sudo certbot --nginx -d analytics.yourdomain.com
```

Auto-renewal is configured automatically.

## Service Management

```bash
# Check status
sudo systemctl status kaunta
sudo systemctl status nginx
sudo systemctl status postgresql

# View logs
sudo journalctl -u kaunta -f

# Restart service
sudo systemctl restart kaunta
```

## Cost Estimate

- **EC2 t3.small**: ~$15/month
- **EBS storage (30GB)**: ~$3/month
- **Elastic IP**: Free while attached
- **Data transfer**: Variable
- **Total**: ~$18-25/month

## Scaling Options

### Vertical Scaling

Modify `instance_type` in `terraform.tfvars`:

```hcl
instance_type = "t3.medium"  # 4GB RAM
# or
instance_type = "t3.large"   # 8GB RAM
```

Apply changes:

```bash
terraform apply
```

### Database Separation

For high traffic, migrate to RDS:

```hcl
# Use managed PostgreSQL
db_instance_class = "db.t3.small"
db_allocated_storage = 100
```

## Backup Strategy

### Database Backups

Automated daily backups:

```bash
# Included in cloud-init
0 2 * * * pg_dump kaunta > /backup/kaunta-$(date +\%Y\%m\%d).sql
```

### EBS Snapshots

Create snapshot schedule in AWS Console or with Terraform:

```hcl
resource "aws_ebs_snapshot" "kaunta_backup" {
  volume_id = aws_instance.kaunta.root_block_device[0].volume_id
  tags = {
    Name = "kaunta-backup"
  }
}
```

## Monitoring

### CloudWatch Integration

Add CloudWatch agent for metrics:
- CPU utilization
- Memory usage
- Disk I/O
- Network traffic

### Application Monitoring

Built-in health endpoint:

```bash
curl https://analytics.yourdomain.com/health
```

## Cleanup

Destroy all resources:

```bash
terraform destroy
```

This removes:
- EC2 instance
- Security groups
- Elastic IP
- DNS records

**Warning**: This permanently deletes all data. Backup first!

## Troubleshooting

### Instance Not Accessible

1. Check security group allows SSH (port 22)
2. Verify correct SSH key
3. Check instance state: `aws ec2 describe-instances`

### Installation Failed

View installation log:

```bash
ssh ubuntu@<INSTANCE_IP> 'cat /var/log/kaunta-install.log'
```

### Service Not Starting

Check logs:

```bash
ssh ubuntu@<INSTANCE_IP> 'sudo journalctl -u kaunta -n 100'
```

Common issues:
- Database connection failed
- Port already in use
- Missing GeoIP database

See [[Troubleshooting]] for more solutions.

## Next Steps

1. [[SSL Configuration]] - Secure with HTTPS
2. [[Monitoring]] - Set up alerts
3. [[Website Setup]] - Register websites
4. [[Tracking Integration]] - Add tracking code
