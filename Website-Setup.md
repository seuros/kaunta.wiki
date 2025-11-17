# Website Setup

Manage websites and tracking configuration using the CLI.

## Prerequisites

- [[User-Management|User created]] with dashboard access
- Database connection configured
- Kaunta server running

## Create a Website

### Basic Setup

```bash
kaunta website create <domain>
```

Example:

```bash
$ kaunta website create example.com

✓ Website created successfully
  ID:      550e8400-e29b-41d4-a716-446655440000
  Domain:  example.com
  Name:    example.com
  Created: 2025-01-17 10:00:00

Allowed domains (auto-configured):
  • example.com
  • www.example.com
  • http://example.com
  • https://example.com
  • http://www.example.com
  • https://www.example.com

Next: Use 'kaunta website tracking-code example.com' to generate the tracking snippet
```

**Auto-configured domains:**
Kaunta automatically includes common variations to prevent tracking errors:
- Base domain (example.com)
- www subdomain (www.example.com)
- HTTP and HTTPS protocols for both

### With Custom Name

```bash
kaunta website create example.com --name "My Awesome Site"
```

### With Additional Domains

For sites with multiple subdomains or domains:

```bash
kaunta website create example.com --allowed "app.example.com,api.example.com,blog.example.com"
```

**Full example:**

```bash
$ kaunta website create mysite.com --name "My Multi-Domain Site" --allowed "app.mysite.com,shop.mysite.com"

✓ Website created successfully
  ID:      6ba7b810-9dad-11d1-80b4-00c04fd430c8
  Domain:  mysite.com
  Name:    My Multi-Domain Site
  Created: 2025-01-17 10:30:00

Allowed domains:
  • mysite.com (auto)
  • www.mysite.com (auto)
  • http://mysite.com (auto)
  • https://mysite.com (auto)
  • http://www.mysite.com (auto)
  • https://www.mysite.com (auto)
  • app.mysite.com
  • shop.mysite.com
```

## List Websites

### Table Format (Default)

```bash
kaunta website list
```

Example output:

```
Total websites: 3

ID                                      Domain          Name                Created
----------------------------------------------------------------------------------------
550e8400-e29b-41d4-a716-446655440000    example.com     My Site             2025-01-17 10:00:00
6ba7b810-9dad-11d1-80b4-00c04fd430c8    blog.com        Tech Blog           2025-01-17 11:00:00
6ba7b814-9dad-11d1-80b4-00c04fd430c8    shop.com        Online Store        2025-01-17 12:00:00
```

### JSON Format

```bash
kaunta website list --format json
```

Example output:

```json
[
  {
    "website_id": "550e8400-e29b-41d4-a716-446655440000",
    "domain": "example.com",
    "name": "My Site",
    "created_at": "2025-01-17T10:00:00Z"
  },
  {
    "website_id": "6ba7b810-9dad-11d1-80b4-00c04fd430c8",
    "domain": "blog.com",
    "name": "Tech Blog",
    "created_at": "2025-01-17T11:00:00Z"
  }
]
```

### CSV Format

```bash
kaunta website list --format csv > websites.csv
```

## Show Website Details

```bash
kaunta website show <domain>
```

Example:

```bash
$ kaunta website show example.com

Website Details
--------------------------------------------------------------------------------
  ID:           550e8400-e29b-41d4-a716-446655440000
  Domain:       example.com
  Name:         My Awesome Site
  Share ID:     AbCdEf12
  Created:      2025-01-17 10:00:00
  Updated:      2025-01-17 14:30:00

Allowed Domains (6)
--------------------------------------------------------------------------------
  1. example.com
  2. www.example.com
  3. http://example.com
  4. https://example.com
  5. http://www.example.com
  6. https://www.example.com
```

**JSON output:**

```bash
kaunta website show example.com --format json
```

## Get Tracking Code

Generate the JavaScript snippet for your website:

```bash
kaunta website tracking-code <domain>
```

Example:

```bash
$ kaunta website tracking-code example.com

Copy this code to your website's <head> section:

<script src="https://your-kaunta-server.com/k.js"
        data-website-id="550e8400-e29b-41d4-a716-446655440000"
        async defer></script>

Replace 'your-kaunta-server.com' with your actual Kaunta server domain.

For debugging, add data-debug="true":
<script src="https://your-kaunta-server.com/k.js"
        data-website-id="550e8400-e29b-41d4-a716-446655440000"
        data-debug="true"
        async defer></script>
```

See [[Tracking-Integration]] for advanced configuration options.

## Update a Website

### Update Name

```bash
kaunta website update example.com --name "New Site Name"
```

### Update Allowed Domains

Replace all allowed domains (keeps auto-configured ones):

```bash
kaunta website update example.com --allowed "app.example.com,new.example.com"
```

### Update Both

```bash
kaunta website update example.com --name "Updated Name" --allowed "app.example.com,api.example.com"
```

Example:

```bash
$ kaunta website update example.com --name "My Updated Site"

✓ Website updated successfully
  Domain:  example.com
  Name:    My Updated Site
  Updated: 2025-01-17 15:00:00
```

## Manage Allowed Domains

### Add Domains

Add one or more allowed domains without removing existing ones:

```bash
kaunta website add-domain <website-domain> <allowed-domain> [--allowed <more-domains>]
```

Examples:

```bash
# Add single domain
kaunta website add-domain example.com mobile.example.com

# Add multiple domains
kaunta website add-domain example.com app.example.com --allowed "api.example.com,cdn.example.com"
```

Example output:

```bash
$ kaunta website add-domain example.com mobile.example.com

✓ Domains added successfully to 'example.com'
  Added: mobile.example.com

Total allowed domains: 7
```

### List Allowed Domains

```bash
kaunta website list-domains <website-domain>
```

Example:

```bash
$ kaunta website list-domains example.com

Allowed domains for 'example.com' (7 total)
--------------------------------------------------------------------------------
  1. example.com
  2. www.example.com
  3. http://example.com
  4. https://example.com
  5. http://www.example.com
  6. https://www.example.com
  7. mobile.example.com
```

### Remove Domain

```bash
kaunta website remove-domain <website-domain> <allowed-domain>
```

Example:

```bash
$ kaunta website remove-domain example.com mobile.example.com
Are you sure you want to remove 'mobile.example.com' from 'example.com'? [y/N]: y

✓ Domain removed successfully
  Removed: mobile.example.com from example.com
```

Skip confirmation:

```bash
kaunta website remove-domain example.com mobile.example.com --force
```

## Delete a Website

```bash
kaunta website delete <domain>
```

You'll be asked to confirm:

```bash
$ kaunta website delete old-site.com
Are you sure you want to delete website 'old-site.com'? [y/N]: y

✓ Website deleted successfully
  Domain:  old-site.com
  Deleted: 2025-01-17 16:00:00

Note: All analytics data for this website has been permanently removed.
```

Skip confirmation:

```bash
kaunta website delete old-site.com --force
```

**⚠️ Warning:** This permanently deletes:
- Website configuration
- All analytics data (pageviews, events, sessions)
- Custom event definitions
- This action cannot be undone!

## Common Scenarios

### Single-Page Application (SPA)

```bash
kaunta website create myapp.com --name "My React App"
kaunta website tracking-code myapp.com
```

The tracker automatically handles SPA navigation (pushState/replaceState).

### Multi-Domain Site

```bash
kaunta website create main.com --name "Main Site" --allowed "shop.main.com,blog.main.com,app.main.com"
```

Use the same `data-website-id` across all domains.

### Subdomain Tracking

```bash
kaunta website create example.com --name "Example Network" --allowed "*.example.com"
```

**Note:** Wildcards are not supported. Add each subdomain explicitly:

```bash
kaunta website create example.com --allowed "app.example.com,blog.example.com,shop.example.com"
```

### Development & Production

Create separate websites for each environment:

```bash
# Production
kaunta website create mysite.com --name "My Site (Production)"

# Staging
kaunta website create staging.mysite.com --name "My Site (Staging)"

# Development
kaunta website create localhost --name "My Site (Dev)" --allowed "localhost,127.0.0.1,localhost:3000"
```

## Custom Domains

To access Kaunta dashboard at custom domains (e.g., `analytics.yoursite.com`), see [[Configuration#Domain-Management|Domain Management]].

## Docker Usage

```bash
# Create website
docker exec kaunta-container kaunta website create example.com --name "My Site"

# Get tracking code
docker exec kaunta-container kaunta website tracking-code example.com

# List websites
docker exec kaunta-container kaunta website list

# Docker Compose
docker-compose exec kaunta kaunta website create example.com
```

## Troubleshooting

### "Website already exists"

```bash
# Check existing websites
kaunta website list

# View details
kaunta website show example.com

# Update instead of create
kaunta website update example.com --name "New Name"
```

### Tracking not working

1. **Verify website ID:**
   ```bash
   kaunta website show example.com
   ```

2. **Check allowed domains:**
   ```bash
   kaunta website list-domains example.com
   ```

3. **Add missing domain:**
   ```bash
   kaunta website add-domain example.com yourdomain.com
   ```

4. **Check browser console** for errors (use `data-debug="true"`)

### CORS errors

Add the origin domain to allowed domains:

```bash
kaunta website add-domain example.com www.example.com
```

### Can't delete website

Ensure:
- Domain name is correct (case-sensitive)
- You have database access
- Use `--force` to skip confirmation

## Related Topics

- [[User-Management]] - Create users to access dashboard
- [[Tracking-Integration]] - Add tracking script to your site
- [[Configuration#Domain-Management|Domain Management]] - Custom dashboard domains

## Next Steps

1. [[Tracking-Integration|Add tracking code]] to your website
2. Visit dashboard at `http://your-server:3000/dashboard`
3. View real-time analytics
4. [[Tracking-Integration#Custom-Events|Track custom events]]
