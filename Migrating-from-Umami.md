# Migrating from Umami

Kaunta uses the **exact same PostgreSQL database schema** as Umami. This means you can migrate from Umami to Kaunta by simply pointing Kaunta to your existing Umami database - no manual migration, no data loss, no downtime required.

## Why Migrate?

Kaunta offers the same analytics capabilities as Umami, but with:

- **96% less memory usage** (7.9 MB vs 189 MB)
- **92% smaller container image** (42 MB vs 533 MB)
- **Single binary** instead of 4 Node.js processes
- **No external dependencies** (statically compiled Go binary)

Read the full story: [How Kaunta Murdered React](https://derails.dev/blog/kaunta-murdered-react/)

## Database Compatibility

Kaunta **automatically detects** the Umami database schema. You don't need to:
- Run migration scripts
- Transform data
- Export/import anything
- Modify the database

Just point Kaunta to your existing Umami PostgreSQL database and it works.

## Simple Migration Steps

### Option 1: Replace Umami Entirely

**Prerequisites:**
- Existing Umami installation with PostgreSQL database
- Kaunta binary or Docker image

**Steps:**

1. **Get your Umami database connection string:**

   ```bash
   # Check your Umami .env or docker-compose.yml
   # Example: postgresql://umami:password@localhost:5432/umami
   ```

2. **Stop Umami:**

   ```bash
   # Docker
   docker stop umami-container

   # Docker Compose
   docker-compose down

   # Systemd
   sudo systemctl stop umami
   ```

3. **Configure Kaunta** with the same database:

   ```toml
   # /var/lib/kaunta/kaunta.toml
   database_url = "postgresql://umami:password@localhost:5432/umami"
   port = "3000"
   secure_cookies = true
   ```

4. **Start Kaunta:**

   ```bash
   # Binary
   kaunta --config /var/lib/kaunta/kaunta.toml

   # Docker
   docker run -d \
     --name kaunta \
     -p 3000:3000 \
     -e DATABASE_URL="postgresql://umami:password@localhost:5432/umami" \
     ghcr.io/seuros/kaunta:latest

   # Systemd
   sudo systemctl start kaunta
   ```

5. **Verify:**

   ```bash
   # Health check
   curl http://localhost:3000/up

   # Should return: OK
   ```

6. **Update tracking scripts** on your websites:

   ```html
   <!-- Old Umami script -->
   <script async src="https://analytics.example.com/script.js"
           data-website-id="..."></script>

   <!-- New Kaunta script -->
   <script async defer src="https://analytics.example.com/k.js"
           data-website-id="..."></script>
   ```

**That's it!** All your existing analytics data (sessions, pageviews, events) is immediately available in Kaunta.

### Option 2: Test in Parallel

Run Kaunta on a different port to test before switching:

1. **Keep Umami running** on port 3001

2. **Start Kaunta** on port 3002 pointing to the **same database**:

   ```bash
   # Binary
   kaunta --config /etc/kaunta/kaunta.toml

   # Docker
   docker run -d \
     --name kaunta-test \
     -p 3002:3000 \
     -e DATABASE_URL="postgresql://umami:password@localhost:5432/umami" \
     ghcr.io/seuros/kaunta:latest
   ```

3. **Test Kaunta** at `http://localhost:3002`

4. **Compare dashboards** - both should show the same data

5. **When satisfied**, stop Umami and update Kaunta to port 3000

## What Gets Migrated?

Everything in your Umami database:

- ✅ **Websites** - All registered domains
- ✅ **Sessions** - Complete visitor session history
- ✅ **Pageviews** - All page visit data
- ✅ **Events** - Custom event tracking
- ✅ **Users** - Dashboard login accounts
- ✅ **Settings** - Website configurations

## Authentication

Kaunta uses CLI-based user management instead of Umami's web registration:

**Umami users** (web-based) **won't automatically transfer**. You need to recreate them:

```bash
# Create new Kaunta users
kaunta user create seuros --password "secure-password" --name "Seuros"
kaunta user list
```

See [[User-Management]] for details.

## Tracking Script Differences

Both use similar tracking scripts, but with different filenames:

| Feature | Umami | Kaunta |
|---------|-------|--------|
| Script file | `script.js` | `k.js` |
| Attributes | `data-website-id` | `data-website-id` |
| Size | ~3.5 KB | ~2.8 KB |
| Auto-tracking | ✅ | ✅ |
| Custom events | ✅ | ✅ |
| Privacy-first | ✅ | ✅ |

Update your HTML:

```html
<!-- Change this -->
<script src="https://analytics.example.com/script.js"
        data-website-id="..." async></script>

<!-- To this -->
<script src="https://analytics.example.com/k.js"
        data-website-id="..." async defer></script>
```

Website IDs remain the same - no need to regenerate.

## Database Requirements

- **PostgreSQL 17+** (18 recommended)
- Same requirements as Umami
- Kaunta auto-detects Umami schema
- Read-write access required

## Rollback

If you need to switch back to Umami:

1. **Stop Kaunta:**
   ```bash
   sudo systemctl stop kaunta
   # or
   docker stop kaunta
   ```

2. **Start Umami** with the same database

3. **Revert tracking scripts** to `script.js`

Your data remains unchanged - both systems use the same database schema.

## Performance Benefits

Real-world comparison from production migration:

| Metric | Umami | Kaunta | Improvement |
|--------|-------|--------|-------------|
| **Memory Usage** | 189 MB | 7.9 MB | **96% reduction** |
| **Container Size** | 533 MB | 42 MB | **92% reduction** |
| **Processes** | 4 (Node.js) | 1 (Go) | **75% reduction** |
| **Sessions Migrated** | 76,903 | 76,903 | **0% data loss** |
| **Downtime** | - | 0 seconds | **Zero downtime** |

Source: [How Kaunta Murdered React](https://derails.dev/blog/kaunta-murdered-react/)

## Common Issues

### "Database connection failed"

Check your connection string:

```bash
# Test database access
psql "postgresql://umami:password@localhost:5432/umami" -c "SELECT COUNT(*) FROM website;"
```

Verify:
- Username/password correct
- Database name correct
- PostgreSQL is running
- Firewall allows connection

### "No websites found"

Kaunta reads from the same `website` table as Umami. If you see no websites:

```bash
# Check database has data
psql "postgresql://umami:password@localhost:5432/umami" -c "SELECT * FROM website;"

# If empty, Umami database might be different
```

Verify you're using the correct database.

### "Analytics not tracking"

After switching to Kaunta:

1. **Update tracking script** from `script.js` to `k.js`
2. **Clear browser cache**
3. **Check CORS** - add domains if needed:
   ```bash
   kaunta website add-domain example.com www.example.com
   ```
4. **Enable debug mode**:
   ```html
   <script data-debug="true" src="/k.js" ...></script>
   ```

### "Users can't login"

Kaunta uses CLI-based user management. Recreate users:

```bash
kaunta user create username --password "secure-password"
```

See [[User-Management]] for full details.

## Getting Help

If you encounter migration issues:

1. Check the [migration blog post](https://derails.dev/blog/kaunta-murdered-react/)
2. Verify database compatibility (PostgreSQL 17+)
3. Test connection string
4. Review Kaunta logs:
   ```bash
   sudo journalctl -u kaunta -f
   ```
5. Open an issue: [GitHub Issues](https://github.com/seuros/kaunta/issues)

## Related Topics

- [[Configuration]] - Kaunta configuration options
- [[User-Management]] - Create dashboard users
- [[Website-Setup]] - Manage websites
- [[Tracking-Integration]] - Update tracking scripts
- [[Service-Management]] - Manage Kaunta service

## Next Steps

After migration:

1. [[User-Management#Create-a-User|Create users]] for dashboard access
2. [[Tracking-Integration|Update tracking scripts]] on your websites
3. [[SSL-Configuration|Configure HTTPS]] if not already set up
4. Test analytics collection
5. Monitor resource usage (should be dramatically lower)

---

**Migration time:** ~10 minutes
**Data loss:** 0%
**Downtime:** Optional (can be zero)
**Difficulty:** Easy
