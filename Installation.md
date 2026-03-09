# PostgreSQL Installation in Mautic 7

PostgreSQL support is being added to Mautic 7 using the **almost-native** approach (approved by core team).

## System Requirements

- PostgreSQL **16+** (recommended: 18)
- PHP extension: `pdo_pgsql`
- PHP version: 8.2+ (as per Mautic 7 requirements; recommended: 8.4 for Mautic 7.0 and 8.5 for Mautic 7.1+)
- Database user privileges during installation:
  - Must be able to run `CREATE FUNCTION` and `CREATE OPERATOR`
  - This is needed once during install/upgrade to create compatibility shims
  - Common on self-hosted, VPS, DigitalOcean, AWS RDS (with default settings), Scaleway, Azure
  - **Not** allowed on some managed platforms: Heroku, Supabase (free tier), Render (some plans) → installer will fail with clear message

## Installation Steps

1. In the Mautic installer web interface:
   - Select **PostgreSQL** as database driver
   - Enter host, port (default 5432), database name, user, password
2. The installer will:
   - Create schema & tables (via Doctrine migrations – all refactored for PG)
   - Run a special migration that creates ~25 compatibility functions/operators
   - If `CREATE FUNCTION` fails → error screen with explanation
3. After install: normal usage – no difference from MySQL for end users

## Troubleshooting

- **"Insufficient privilege to create function"**  
  → Your hosting doesn't allow it. Switch to self-hosted PostgreSQL or a provider that permits custom functions.

- **Connection errors**  
  Check: firewall, pg_hba.conf (if self-hosted), correct port, SSL settings (some hosts require sslmode=require)

- **Migrations fail on syntax**  
  Should not happen — all core migrations have been refactored to portable syntax.

Related pages:  
- [Compatibility Layer](Compatibility-Layer)  
- [Query Portability](Query-Portability)