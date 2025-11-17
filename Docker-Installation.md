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
  postgres:18-alpine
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
curl http://localhost:3000/up
```

Should return: `OK`

### 5. Create First User

**Important:** You must create a user before you can access the dashboard.

```bash
# ✅ RECOMMENDED - Direct command (tested and working)
docker exec kaunta kaunta user create admin --password "ChangeMe123!" --name "Administrator"
```

**Verify user was created:**

```bash
docker exec kaunta kaunta user list
```

**Common Issues (from [Issue #53](https://github.com/seuros/kaunta/issues/53)):**

- ❌ **`bash: not found`** - Alpine Linux doesn't have bash, only sh
- ❌ **`the input device is not a TTY`** - Don't use `sh -c` with `-it` flag
- ❌ **`kaunta: not found`** - Wrong container name, check with `docker ps`

**What DOESN'T work:**

```bash
# ❌ WRONG - bash not available
docker exec kaunta bash -c "kaunta user create admin"

# ❌ WRONG - TTY issue with sh -c and -it
docker exec -it kaunta sh -c "kaunta user create admin"
```

**What DOES work:**

```bash
# ✅ Direct command (best)
docker exec kaunta kaunta user create admin --password "Pass123!" --name "Admin"

# ✅ With sh -c (works but unnecessary)
docker exec kaunta sh -c "kaunta user create admin --password 'Pass123!' --name 'Admin'"

# ✅ List users
docker exec kaunta kaunta user list
```

**Troubleshooting:**

If you get "kaunta: not found", check your container name:

```bash
# List running containers
docker ps

# Use the actual container name
docker exec <actual-container-name> kaunta user create admin --password "Pass123!" --name "Admin"
```

## Docker Compose

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:18-alpine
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

### Verify and Create First User

```bash
# Check if running
docker-compose ps

# Verify health
curl http://localhost:3000/up

# ✅ Create first user (tested and working)
docker-compose exec kaunta kaunta user create admin --password "ChangeMe123!" --name "Administrator"

# Verify user was created
docker-compose exec kaunta kaunta user list
```

**Important:** Use the direct command pattern shown above. Don't use `sh -c` or `bash` wrappers.

**Access the dashboard:**

Open `http://localhost:3000/login` and log in with your credentials.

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
