# PostgreSQL Installation

PostgreSQL support in Mautic 7.x uses a compatibility layer with platform abstraction for near-full compatibility with existing MySQL/MariaDB setups.

## System Requirements

- **PostgreSQL**: 16+ (recommended 17 or 18)
- **PHP extension**: `pdo_pgsql`
- **PHP**: 8.2+ (Mautic 7 requirements; 8.4+ recommended)
- Database user must have privileges to `CREATE FUNCTION` / `CREATE OPERATOR` during initial install/upgrade (for compatibility shims). This runs once.

Most self-hosted setups, DigitalOcean, AWS RDS, etc. allow this. Some managed services (e.g. certain Heroku/Supabase/Render tiers) may restrict it.

## Installation Steps

1. Clone or download the repository (branch `7.x-postgresql`).
2. Run `composer install`.
3. Use the web installer or CLI:
   - Select **PostgreSQL** as the database driver.
   - Provide host, port (5432), database name, username, and password.
4. The installer handles:
   - Schema creation via Doctrine migrations (portable syntax).
   - One-time compatibility migration creating ~25 shims (functions/operators like `DATE_FORMAT`, `IFNULL`, `CONCAT_WS`, etc.).
5. After installation, run `php bin/console doctrine:schema:validate` to verify.

**DDEV recommended for local testing**: `ddev start` (config included).

## Post-Install Verification

```bash
php bin/console doctrine:schema:validate
php bin/console mautic:segments:rebuild --no-interaction  # test a heavy query
```

## Troubleshooting

Insufficient privileges for CREATE FUNCTION: Use a database user with sufficient rights or a different hosting provider. Shims are created only once.
Connection issues: Check firewall, pg_hba.conf, SSL (sslmode=require on some hosts), and credentials.
PHP 8.5 driver issues: A patch (doctrine-dbal-pgsql-php85-driver.patch) is applied automatically via Composer.
Index/Platform issues: Handled by doctrine-dbal-pgsql-platform-indexes.patch.

## See also:

Compatibility & Platform Abstraction
Query Portability
DatabasePlatform Helpers