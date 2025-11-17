# User Management

Kaunta uses **CLI-based user management**. There is no web registration - all users must be created via command line for security.

## Prerequisites

If you have a config file (`kaunta.toml` in current directory or `~/.kaunta/kaunta.toml`), the CLI will automatically use those settings. Otherwise, use the `--database-url` flag or set `DATABASE_URL` environment variable.

## Create a User

### Interactive Mode

```bash
kaunta user create <username>
```

You'll be prompted for:
- Full name (optional)
- Password (minimum 8 characters)
- Password confirmation

Example:

```bash
$ kaunta user create seuros
Full name (optional): Seuros
Password: ********
Confirm password: ********

✓ User created successfully
  ID:       550e8400-e29b-41d4-a716-446655440000
  Username: seuros
  Name:     Seuros
  Created:  2025-11-17 14:30:00
```

### Non-Interactive Mode

Useful for automation and Docker:

```bash
kaunta user create seuros --name "Seuros" --password "your-secure-password"
```

### With Database URL

```bash
kaunta --database-url="postgresql://kaunta:password@localhost:5432/kaunta" user create seuros
```

## List Users

```bash
kaunta user list
```

Shows all users with:
- ID (UUID)
- Username
- Full name
- Creation date

Example output:

```
Total users: 3

ID                                      Username    Name            Created
--------------------------------------------------------------------------------
550e8400-e29b-41d4-a716-446655440000    seuros      Seuros          2025-11-17 10:00:00
6ba7b810-9dad-11d1-80b4-00c04fd430c8    kim         Kim             2025-11-17 11:30:00
6ba7b814-9dad-11d1-80b4-00c04fd430c8    urzil       Urzil           2025-11-17 12:15:00
```

## Reset Password

### Interactive Mode

```bash
kaunta user reset-password <username>
```

You'll be prompted for new password:

```bash
$ kaunta user reset-password seuros
New password: ********
Confirm password: ********

✓ Password reset successfully
  All existing sessions have been invalidated
  User must log in again with the new password
```

### Non-Interactive Mode

```bash
kaunta user reset-password seuros --password "new-secure-password"
```

**What happens:**
- Password is updated
- All existing sessions are invalidated
- User must log in again with new password

## Delete a User

```bash
kaunta user delete <username>
```

You'll be asked to confirm:

```bash
$ kaunta user delete kim
Are you sure you want to delete user 'kim'? [y/N]: y

✓ User deleted successfully
  Username: kim
  Deleted:  2025-11-17 15:00:00
```

Skip confirmation:

```bash
kaunta user delete kim --force
```

**What happens:**
- User is permanently deleted
- All their sessions are invalidated
- Websites owned by the user become unassigned (user_id set to NULL)
- Website data is preserved

## Docker Usage

When running in Docker, use `sh` instead of `bash` (Alpine Linux):

### Interactive

```bash
# Standalone container
docker exec -it kaunta-container sh -c "kaunta user create seuros"

# Docker Compose
docker-compose exec kaunta sh -c "kaunta user create seuros"
```

### Non-Interactive (Recommended for Docker)

```bash
# Create user
docker exec kaunta-container kaunta user create seuros --password "secure-password" --name "Seuros"

# List users
docker exec kaunta-container kaunta user list

# Reset password
docker exec kaunta-container kaunta user reset-password seuros --password "new-password"

# Delete user
docker exec kaunta-container kaunta user delete kim --force
```

### Docker Compose Examples

```bash
# Create admin user on first deployment
docker-compose exec kaunta kaunta user create seuros --password "ChangeMe123!" --name "Seuros"

# List all users
docker-compose exec kaunta kaunta user list

# Reset forgotten password
docker-compose exec kaunta kaunta user reset-password seuros --password "NewPassword123!"
```

## Access the Dashboard

After creating a user:

1. Navigate to `http://your-server:3000/login`
2. Log in with username and password
3. You'll be redirected to `/dashboard`

### Session Details

- **Duration**: 7 days
- **Cookies**: HTTP-only (prevents XSS)
- **Security**: CSRF protection enabled
- **Multi-domain**: Sessions work across all [[Website-Setup#Custom Domains|trusted domains]]

### Logout

Click "Logout" in the dashboard, or navigate to `/logout`.

## Password Requirements

- **Minimum length**: 8 characters
- **Recommended**:
  - Mix of uppercase and lowercase
  - Numbers and special characters
  - Avoid common words
  - Use a password manager

Generate strong password:

```bash
# Linux/macOS
openssl rand -base64 16

# Or
pwgen -s 16 1
```

## Security Best Practices

### 1. Strong Passwords

```bash
# Generate secure password
SECURE_PASS=$(openssl rand -base64 24)
kaunta user create seuros --password "$SECURE_PASS"
echo "Admin password: $SECURE_PASS" # Save this!
```

### 2. Limited User Accounts

Only create users who need dashboard access. Each user can:
- View all websites' analytics
- Manage website settings
- Access admin functions

### 3. Regular Password Rotation

```bash
# Rotate passwords every 90 days
kaunta user reset-password seuros
```

### 4. Monitor User Sessions

Check active sessions in the database:

```sql
SELECT username, created_at, expires_at
FROM sessions
JOIN users ON sessions.user_id = users.id
WHERE expires_at > NOW();
```

### 5. Audit User Activity

Future feature - user action logging.

## Troubleshooting

### Can't create user - "database connection failed"

Check your database configuration:

```bash
# Test database connection
psql "postgresql://kaunta:password@localhost:5432/kaunta" -c "SELECT version();"

# Verify config file
cat ~/.kaunta/kaunta.toml

# Or check environment variable
echo $DATABASE_URL
```

### Password reset not working

Ensure:
- Username is correct (case-sensitive)
- Database is accessible
- User exists: `kaunta user list`

### User deleted but can still login

Sessions are cached. Either:
- Wait 5 minutes for cache expiry
- Restart Kaunta server
- Delete session from database:
  ```sql
  DELETE FROM sessions WHERE user_id = 'user-uuid';
  ```

### Docker: "command not found"

Ensure you're using the correct container name:

```bash
# List containers
docker ps

# Use the correct name
docker exec <actual-container-name> kaunta user list
```

## Related Topics

- [[Website-Setup]] - Register websites after creating users
- [[Configuration]] - Configure database connection
- [[Service-Management]] - Manage Kaunta service

## Next Steps

After creating your first user:

1. [[Website-Setup#Create-a-Website|Create a website]] to track
2. [[Tracking-Integration|Add tracking script]] to your site
3. [[SSL-Configuration|Enable HTTPS]] for secure access
