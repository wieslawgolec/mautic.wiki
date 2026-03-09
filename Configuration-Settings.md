# Configuration Settings – Modern / Corrected Info

(The official docs still show many old defaults and missing new options)

## Important updated settings (app/config/local.php or .env)

- `mailer_from_name` / `mailer_from_email` – still required
- `db_driver` now officially supports `pdo_pgsql` (Mautic 7+)
- `db_port` default 5432 for PostgreSQL
- `cache_adapter` options (redis, memcached recommended over filesystem)
- `session_handler` – `redis`, `p redis`, `memcached` preferred
- `trusted_proxies` – must be set correctly behind load balancers / Cloudflare

## Removed / deprecated

- Old `db_port` default assumptions
- Filesystem cache is strongly discouraged in production

Will be expanded with more sections later (API rate limits, queue settings, etc.)