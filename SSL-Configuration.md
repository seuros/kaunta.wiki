# SSL Configuration

Secure your Kaunta installation with HTTPS using reverse proxy or Cloudflare.

## Important Note

**Kaunta only listens for plain HTTP traffic** - it has no built-in TLS support. For HTTPS, you must:

1. Put Kaunta behind a reverse proxy (Nginx, Caddy, Cloudflare)
2. Terminate TLS at the proxy
3. Forward requests to Kaunta over HTTP
4. Set `secure_cookies = true` in config when using HTTPS

## Prerequisites

- Kaunta installed and running
- Domain name pointing to your server
- Port 80 and 443 open in firewall

## Option 1: Let's Encrypt + Nginx (Recommended)

### 1. Install Nginx and Certbot

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install -y nginx certbot python3-certbot-nginx

# Create nginx config
sudo nano /etc/nginx/sites-available/kaunta
```

### 2. Basic Nginx Configuration

```nginx
# HTTP - Redirect to HTTPS
server {
    listen 80;
    listen [::]:80;
    server_name analytics.yourdomain.com;

    location / {
        return 301 https://$host$request_uri;
    }
}

# HTTPS - Proxy to Kaunta
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name analytics.yourdomain.com;

    # SSL certificates (Certbot will add these)
    # ssl_certificate     /etc/letsencrypt/live/analytics.yourdomain.com/fullchain.pem;
    # ssl_certificate_key /etc/letsencrypt/live/analytics.yourdomain.com/privkey.pem;

    # SSL settings
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    # Proxy to Kaunta
    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_http_version 1.1;
        proxy_buffering off;
    }

    # Health check endpoint
    location /up {
        proxy_pass http://127.0.0.1:3000/up;
        access_log off;
    }
}
```

### 3. Enable Site

```bash
# Symlink to enabled sites
sudo ln -s /etc/nginx/sites-available/kaunta /etc/nginx/sites-enabled/

# Remove default site
sudo rm /etc/nginx/sites-enabled/default

# Test configuration
sudo nginx -t

# Reload nginx
sudo systemctl reload nginx
```

### 4. Get SSL Certificate

```bash
sudo certbot --nginx -d analytics.yourdomain.com
```

Follow the prompts:
- Enter email address
- Agree to terms
- Choose to redirect HTTP to HTTPS (recommended)

**Certbot will:**
- Obtain SSL certificate
- Update nginx config automatically
- Set up automatic renewal

### 5. Enable Secure Cookies

Edit Kaunta config:

```toml
# /etc/kaunta/kaunta.toml or ~/.config/kaunta/kaunta.toml
secure_cookies = true
```

Or set environment variable:

```bash
export SECURE_COOKIES=true
```

Restart Kaunta:

```bash
sudo systemctl restart kaunta
```

### 6. Test HTTPS

```bash
curl https://analytics.yourdomain.com/up
```

Should return: `OK`

## Option 2: Cloudflare (Free SSL)

### 1. Add Domain to Cloudflare

1. Sign up at [cloudflare.com](https://cloudflare.com)
2. Add your domain
3. Update nameservers at your domain registrar

### 2. Configure DNS

Add DNS record:
- **Type**: A or AAAA
- **Name**: analytics (or your subdomain)
- **IPv4/IPv6**: Your server IP
- **Proxy**: ✅ **Enabled** (orange cloud)
- **TTL**: Auto

### 3. SSL/TLS Settings

In Cloudflare dashboard:
1. Go to SSL/TLS
2. Set mode to **Full** or **Full (strict)**

**SSL Modes:**
- **Full**: Cloudflare ↔ Origin uses HTTPS (self-signed OK)
- **Full (strict)**: Cloudflare ↔ Origin uses valid HTTPS
- **Flexible**: Cloudflare ↔ Origin uses HTTP (not recommended)

### 4. Origin Certificate (Full Strict Mode)

For Full (strict) mode, create Cloudflare origin certificate:

1. Go to SSL/TLS → Origin Server
2. Click "Create Certificate"
3. Save certificate and private key
4. Install on server:

```bash
sudo mkdir -p /etc/nginx/ssl
sudo nano /etc/nginx/ssl/cloudflare-origin.crt  # Paste certificate
sudo nano /etc/nginx/ssl/cloudflare-origin.key  # Paste private key
sudo chmod 600 /etc/nginx/ssl/cloudflare-origin.key
```

Update nginx config:

```nginx
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name analytics.yourdomain.com;

    ssl_certificate     /etc/nginx/ssl/cloudflare-origin.crt;
    ssl_certificate_key /etc/nginx/ssl/cloudflare-origin.key;

    # Rest of config...
}
```

### 5. Configure Nginx

Use same nginx config as Let's Encrypt option, but:
- Don't run Certbot
- Use Cloudflare origin certificate (if using Full strict)
- Or skip SSL config (if using Full mode with HTTP backend)

### 6. Enable Secure Cookies

Set `secure_cookies = true` in Kaunta config.

### 7. Cloudflare Firewall Rules (Optional)

Add firewall rule to only allow Cloudflare IPs:

```bash
# Get Cloudflare IP ranges
curl https://www.cloudflare.com/ips-v4 > /tmp/cf-ips-v4.txt
curl https://www.cloudflare.com/ips-v6 > /tmp/cf-ips-v6.txt

# Add to UFW
while read ip; do sudo ufw allow from $ip to any port 443 proto tcp; done < /tmp/cf-ips-v4.txt
```

## Option 3: Caddy (Automatic HTTPS)

Caddy gets certificates automatically - zero configuration needed!

### 1. Install Caddy

```bash
# Ubuntu/Debian
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update
sudo apt install caddy
```

### 2. Configure Caddy

Edit `/etc/caddy/Caddyfile`:

```caddy
analytics.yourdomain.com {
    reverse_proxy localhost:3000
}
```

That's it! Caddy automatically:
- Gets Let's Encrypt certificate
- Handles renewals
- Redirects HTTP to HTTPS
- Proxies to Kaunta

### 3. Reload Caddy

```bash
sudo systemctl reload caddy
```

### 4. Enable Secure Cookies

Set `secure_cookies = true` in Kaunta config and restart.

## Advanced Nginx Configuration

### WebSocket Support

For real-time features:

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    # ... SSL config ...

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # WebSocket support
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
    }
}
```

### Rate Limiting

Protect against abuse:

```nginx
# Define rate limit zone
limit_req_zone $binary_remote_addr zone=kaunta_limit:10m rate=10r/s;

server {
    # ... SSL config ...

    location / {
        limit_req zone=kaunta_limit burst=20 nodelay;
        proxy_pass http://127.0.0.1:3000;
        # ... proxy headers ...
    }
}
```

### IP Whitelisting

Restrict access to specific IPs:

```nginx
server {
    # ... SSL config ...

    location / {
        # Allow specific IPs
        allow 203.0.113.0/24;
        allow 2001:db8::/32;

        # Block everyone else
        deny all;

        proxy_pass http://127.0.0.1:3000;
        # ... proxy headers ...
    }
}
```

### Security Headers

```nginx
server {
    # ... SSL config ...

    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    location / {
        proxy_pass http://127.0.0.1:3000;
        # ... proxy headers ...
    }
}
```

## Certificate Renewal

### Let's Encrypt (Certbot)

Automatic renewal is configured during setup. Test it:

```bash
sudo certbot renew --dry-run
```

Manual renewal:

```bash
sudo certbot renew
sudo systemctl reload nginx
```

Certbot sets up a systemd timer for automatic renewal. Check status:

```bash
systemctl list-timers | grep certbot
```

### Cloudflare Origin Certificate

Cloudflare origin certificates are valid for 15 years. No renewal needed!

Check expiration:

```bash
openssl x509 -in /etc/nginx/ssl/cloudflare-origin.crt -noout -enddate
```

### Caddy

Caddy handles renewals automatically. No action needed!

## Troubleshooting

### SSL certificate errors

Check certificate:

```bash
sudo certbot certificates
```

Renew manually:

```bash
sudo certbot renew --force-renewal
sudo systemctl reload nginx
```

### Mixed content warnings

Ensure all resources load over HTTPS:
- Check tracking script URL uses HTTPS
- Verify API endpoints use HTTPS
- Check `secure_cookies = true` is set

### CORS errors after enabling SSL

Update allowed domains:

```bash
kaunta website add-domain yourdomain.com https://yourdomain.com
```

### Can't access over HTTPS

Check firewall:

```bash
# Allow HTTPS
sudo ufw allow 443/tcp

# Check if port is open
sudo netstat -tlnp | grep :443
```

Verify nginx is listening:

```bash
sudo nginx -t
sudo systemctl status nginx
```

### Certificate not trusted

Ensure you're using a trusted CA:
- ✅ Let's Encrypt (trusted)
- ✅ Cloudflare Origin (when proxied)
- ❌ Self-signed (not trusted by browsers)

## Security Best Practices

1. **Always use HTTPS** in production
2. **Enable HTTP→HTTPS redirect**
3. **Set `secure_cookies = true`**
4. **Use TLSv1.2 or TLSv1.3 only**
5. **Enable HSTS** (Strict-Transport-Security)
6. **Regular certificate renewal** (automatic with Let's Encrypt/Caddy)
7. **Monitor certificate expiration**

## Related Topics

- [[Hetzner-Deployment]] - Deployment includes SSL setup
- [[Service-Management]] - Manage Kaunta service
- [[Configuration]] - Kaunta configuration options

## Next Steps

1. Test HTTPS access
2. [[User-Management#Access-the-Dashboard|Log in to dashboard]]
3. [[Website-Setup|Create websites]] for tracking
4. [[Monitoring|Set up monitoring]]
