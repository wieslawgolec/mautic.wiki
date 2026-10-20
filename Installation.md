PostgreSQL support in this fork maintains full compatibility with existing MySQL/MariaDB installations.

## Easiest Option: Release Packages
1. Go to [Releases](https://github.com/wieslawgolec/mautic/releases).
2. Download the latest `7.x-postgresql` zip package (e.g. `mautic-7.2.1-postgresql.zip`).
3. Extract to your web root.
4. Run the web installer and select **PostgreSQL** as the database type.

## Manual Installation (from source)

### System Requirements
- **PostgreSQL**: 16+ (18 recommended and 19 experimental supported)
* **PHP** : 8.2+ (8.5 recommended; 8.6 pre-release supported; 8.7.0-dev experimental / internal testing only) with pdo_pgsql extension
- Database user needs `CREATE FUNCTION` / `CREATE OPERATOR` privileges for the one-time compatibility migration

### Steps
1. `git clone -b 7.x-postgresql https://github.com/wieslawgolec/mautic.git`
2. `composer install --no-dev`
   (On PHP 8.6 or 8.7 you need `--ignore-platform-reqs` until the platform constraint is updated.)
3. Run the web installer:
   - Choose **PostgreSQL**
   - Use DSN format: `pgsql://user:pass@host:5432/dbname?serverVersion=17`
4. The installer automatically:
   - Creates the schema
   - Runs the compatibility migration (creates ~25 shim functions/operators)
5. Verify with:
```bash
   php bin/console doctrine:schema:validate
```

### DDEV (recommended for development):

```Bash
ddev start
```
`.ddev` config is included in the repository.

### Post-Installation

Clear cache: `php bin/console cache:clear`
Rebuild segments: `php bin/console mautic:segments:rebuild`
Test both databases in parallel if needed

### Troubleshooting

* **CREATE FUNCTION permission:** Grant rights to the DB user or use a provider that allows it (most VPS / RDS do).
* **PHP 8.5+ / 8.6 / 8.7:** Patches are applied automatically via Composer. PHP 8.7 is pure development (master branch) and may break at any time.
* **Connection errors:** Check `pg_hba.conf`, port 5432, and SSL settings (`?sslmode=require`).
* Shims run only once during initial setup/upgrade.

### See also:

- [Compatibility & Platform Abstraction](Compatibility-Layer)
- [Query Portability](Query-Portability)
- [DatabasePlatform Helpers](DatabasePlatform)
- [PHP 8.6 Support](PHP-8.6-Support)
- [PHP 8.7 Support](PHP-8.7-Support)