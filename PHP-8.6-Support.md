# Experimental / Pre-release
This fork adds **early PHP 8.6 support** so Mautic 7.x can run on the current PHP 8.6 development builds (alphas, betas, nightlies) **before** the official GA release.
As of late August 2026, PHP 8.6 is in the [beta phase](https://php.watch/versions/8.6/releases) (currently 8.6.0beta2). Official Mautic upstream currently targets up to PHP 8.5. This fork makes the codebase runnable on 8.6 by applying a series of Composer patches that fix the deprecations and small incompatibilities introduced in the 8.6 engine.
## How it works
All patches are applied automatically by Composer thanks to the `cweagans/composer-patches` plugin.

They live in the `patches/` directory and are declared in `composer.json` under `extra.patches`.
Key patches related to PHP 8.6 (and some that also help with PHP 8.5):
Package | Patch | Purpose
-- | -- | --
doctrine/dbal | doctrine-dbal-pgsql-php85-driver.patch | PDO PgSQL driver compatibility (PHP 8.5+)
doctrine/dbal | doctrine-dbal-pgsql-platform-indexes.patch | PostgreSQL platform indexes query for modern PG
doctrine/doctrine-bundle | doctrine-bundle-spl-object-id.patch | Replace deprecated spl_object_hash() → spl_object_id()
doctrine/persistence | doctrine-persistence-spl-object-id.patch | Same
javer/lightsaml | javer-lightsaml-spl-object-id.patch | Same
jms/serializer-bundle | jms-serializer-bundle-spl-object-id.patch | Same
klapaudius/oauth-server-bundle | klapaudius-oauth-server-bundle-lost-precision.patch | Precision-loss fix
predis/predis | predis-spl-object-id.patch | Replace deprecated spl_object_hash() → spl_object_id()
symfony/doctrine-bridge | symfony-doctrine-bridge-spl-object-id.patch | Same
symfony/form | symfony-form-spl-object-id.patch | Same
symfony/http-foundation | symfony-http-foundation-create-sid.patch | Add missing create_sid() in abstract session handler
symfony/validator | symfony-validator-spl-object-id.patch | Replace deprecated spl_object_hash() → spl_object_id()

Most of the `spl_object_hash()` → `spl_object_id()` patches address the deprecation that became visible / stricter in PHP 8.6.

## Installing PHP 8.6 (easiest methods)
The simplest way to get a working PHP 8.6 build right now is via Shivam Mathur’s tools:
### macOS (Homebrew)
```bash
brew tap shivammathur/php
brew install shivammathur/php/php@8.6
brew link --overwrite --force shivammathur/php/php@8.6
php -v   # should show 8.6.0-dev or later beta
```
### Linux (Ubuntu/Debian)
```bash
curl -sSLO https://github.com/shivammathur/php-builder/releases/latest/download/install.sh
chmod +x install.sh
./install.sh 8.6
```
After installing PHP 8.6, to install mautic run:
```bash
composer install --no-dev --ignore-platform-reqs
```
All required patches will be applied automatically.

### Status & caveats

* Support is **experimental**. CI runs the PHP 8.6.0-dev (nightly snapshot) matrix.
* Not recommended for production until PHP 8.6 reaches GA and the patches can be removed (or upstreamed).
* The same patches also improve the PHP 8.5 experience.

Feedback, additional deprecation reports, or improved patches are very welcome!

### See also

- [Compatibility & Platform Abstraction](Compatibility-Layer)
- [Query Portability](Query-Portability)
- [DatabasePlatform Helpers](DatabasePlatform)