Mautic 7.x configuration is handled primarily through the installer (web or CLI) and the `app/config/local.php` file (generated after installation). Environment variables in `.env` / `.env.local` can also override settings.

## Database Settings (PostgreSQL)

Key parameters in `local.php`:

```php
<?php
$parameters = [
    'db_driver'          => 'pdo_pgsql',           // Use 'pdo_mysql' for MySQL/MariaDB
    'db_host'            => 'localhost',
    'db_port'            => '5432',                // Default for PostgreSQL (3306 for MySQL)
    'db_name'            => 'mautic',
    'db_user'            => 'mautic_user',
    'db_password'        => 'your_secure_password',
    'db_charset'         => 'UTF8'                // utf8mb4 not needed for PostgreSQL
];
```
**Notes for PostgreSQL:**

* The installer automatically detects and sets the correct driver when you select PostgreSQL.
* `db_charset` is usually left as `utf8` (PostgreSQL uses UTF-8 by default).
* Additional connection options (e.g. SSL) can be added via DSN in advanced setups: `?sslmode=require`.

Environment Variables (`.env` / `.env.local`)

```env
APP_ENV=prod
APP_DEBUG=0

# Database (alternative to local.php for some setups)
MAUTIC_DB_DRIVER=pdo_pgsql
MAUTIC_DB_HOST=localhost
MAUTIC_DB_PORT=5432
MAUTIC_DB_NAME=mautic
MAUTIC_DB_USER=mautic
MAUTIC_DB_PASSWORD=secret
MAUTIC_DB_CHARSET=UTF8

# Messenger (queues)
MAUTIC_MESSENGER_DSN_EMAIL=...
```

**See also:**
* [PostgreSQL Installation](Installation)
* [Compatibility & Platform Abstraction](Compatibility-Platform)

**Last major update:** June 2026