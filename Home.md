# Kaunta - Privacy-First Web Analytics

**Kaunta** is a lightweight, self-hosted web analytics platform that respects user privacy while providing powerful insights into your website traffic.

## 🎯 Features

- **Privacy-First**: No cookies, no tracking, GDPR compliant
- **Lightweight**: Minimal JavaScript footprint (~2KB)
- **Self-Hosted**: Full control over your data
- **Real-time Analytics**: Live visitor tracking and metrics
- **GeoIP Support**: Automatic visitor location detection
- **Simple API**: Easy integration with any website
- **Multiple Websites**: Track multiple domains from one instance

## 🚀 Quick Start

Choose your installation method:

1. **[[Hetzner Deployment]]** ⭐ **Recommended** - €3.49/month (CX23), best value
2. **[[Binary Installation]]** - Manual installation on any Linux server
3. **[[Docker Installation]]** - Containerized deployment
4. **[[AWS Deployment]]** - Enterprise option (~$15-20/month)

After installation, follow the **[[Configuration]]** guide to set up your first website.

## 🔄 Migrating from Umami?

**Kaunta uses the exact same database schema as Umami** - just point Kaunta to your existing Umami database and you're done. No migration scripts, no data loss, no downtime.

- **96% less memory** (7.9 MB vs 189 MB)
- **92% smaller image** (42 MB vs 533 MB)
- **Zero data loss** - Same PostgreSQL schema

See **[[Migrating from Umami]]** for the simple 10-minute migration guide.

Read the story: [How Kaunta Murdered React](https://derails.dev/blog/kaunta-murdered-react/)

## 📚 Documentation

### Installation
- [[Hetzner Deployment]] ⭐ Recommended (€3.49/month, 4GB RAM)
- [[Binary Installation]]
- [[Docker Installation]]
- [[AWS Deployment]]
- [[Migrating from Umami]] - Switch from Umami in 10 minutes
- [[Building from Source]]

### Configuration & Usage
- [[Configuration]]
- [[User Management]]
- [[Website Setup]]
- [[Tracking Integration]]

### Operations
- [[Service Management]]
- [[Database Setup]]
- [[SSL Configuration]]
- [[Monitoring]]

### Reference
- [[Architecture]]
- [[Troubleshooting]]
- [[API Reference]]

## 💰 Cost Comparison

| Provider | Instance | RAM | Monthly Cost | Use Case |
|----------|----------|-----|--------------|----------|
| **Hetzner** ⭐ | CX23 | 4 GB | **€3.49** | **Recommended** - Best value |
| Hetzner | CPX11 | 2 GB | €4.49 | Need dedicated vCPU |
| AWS | t3.small | 2 GB | $15-20 | Enterprise/AWS infra |
| DigitalOcean | Basic | 2 GB | $6 | Alternative option |

**Pro tip:** Disable IPv4 + use Cloudflare proxy for even lower cost!

## 🔗 Links

- **GitHub**: [seuros/kaunta](https://github.com/seuros/kaunta)
- **Issues**: [Report bugs or request features](https://github.com/seuros/kaunta/issues)

## 💡 Contributing

Kaunta is open source and welcomes contributions! Check the main repository for contribution guidelines.
