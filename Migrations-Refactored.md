# Refactored Migrations for PostgreSQL

All core Doctrine migrations have been updated to be **cross-platform**.

## What was changed

- Removed MySQL-specific column types (`TINYINT`, `LONGTEXT` → use portable `smallint`, `text`)
- Replaced `ON DUPLICATE KEY UPDATE` with Doctrine upsert syntax or separate logic
- Fixed index/foreign key naming (PostgreSQL has stricter rules)
- Removed MySQL-only functions from migration SQL
- Used standard interval syntax (`INTERVAL '1' DAY` instead of `INTERVAL 1 DAY`)
- Made sure `CREATE INDEX` / `CREATE UNIQUE INDEX` are idempotent where needed

## Result

- Running migrations on fresh MySQL or PostgreSQL installs works without errors
- Upgrades from older versions also succeed on both platforms
- Test DB reset scripts were adjusted to handle PostgreSQL correctly

No more `Table already exists` or syntax errors during install/tests.

Related: [Installation](Installation)