# Docker Installation

The easiest way to run Kaunta is using Docker.

## Prerequisites

- Docker installed
- PostgreSQL database (can be containerized or external)
- 512MB+ RAM
- Port 3000 available

## Quick Start

### 1. Pull the Image

```bash
docker pull ghcr.io/seuros/kaunta:latest
```

### 2. Prepare Database

Kaunta requires PostgreSQL. You can use Docker:

```bash
docker run -d \
  --name kaunta-db \
  -e POSTGRES_USER=kaunta \
  -e POSTGRES_PASSWORD=your_secure_password \
  -e POSTGRES_DB=kaunta \
  -v kaunta-data:/var/lib/postgresql/data \
  postgres:17-alpine
```

### 3. Run Kaunta

```bash
docker run -d \
  --name kaunta \
  -p 3000:3000 \
  -e DATABASE_URL="postgresql://kaunta:your_secure_password@kaunta-db:5432/kaunta?sslmode=disable" \
  -e PORT=3000 \
  --link kaunta-db:kaunta-db \
  ghcr.io/seuros/kaunta:latest
```

### 4. Verify Installation

```bash
curl http://localhost:3000/health
```

Should return: `{"status":"ok"}`

## Docker Compose

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: kaunta
      POSTGRES_PASSWORD: your_secure_password
      POSTGRES_DB: kaunta
    volumes:
      - kaunta-data:/var/lib/postgresql/data
    restart: unless-stopped

  kaunta:
    image: ghcr.io/seuros/kaunta:latest
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: "postgresql://kaunta:your_secure_password@postgres:5432/kaunta?sslmode=disable"
      PORT: 3000
    depends_on:
      - postgres
    restart: unless-stopped

volumes:
  kaunta-data:
```

Run with:

```bash
docker-compose up -d
```

## Environment Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `DATABASE_URL` | Yes | - | PostgreSQL connection string |
| `PORT` | No | 3000 | Application port |
| `GEOIP_DB_PATH` | No | `./GeoLite2-City.mmdb` | GeoIP database path |

## Next Steps

After installation:

1. [[User Management]] - Create admin user
2. [[Website Setup]] - Register your first website
3. [[Tracking Integration]] - Add tracking code to your site

## Troubleshooting

See [[Troubleshooting#Docker Issues]] for common Docker-related problems.
