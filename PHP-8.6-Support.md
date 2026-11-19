# Pre-release
This fork adds **PHP 8.6 support** so Mautic 7.x can run on the PHP 8.6.
Official Mautic upstream currently targets up to PHP 8.5. This fork makes the codebase runnable on 8.6 by applying a series of Composer patches that fix the deprecations and small incompatibilities introduced in the 8.6 engine.
## How it works
All patches are applied automatically by Composer thanks to the `cweagans/composer-patches` plugin.

They live in the `patches/` directory and are declared in `composer.json` under `extra.patches`.
Key patches related to PHP 8.6 (and some that also help with PostgreSQL):
Package | Patch | Purpose
-- | -- | --
doctrine/dbal | doctrine-dbal-3.7.3-pgsql.patch | Index introspection (DBAL 4.x back-port for 3.7.3) + PHP 8.4+ PDO driver
doctrine/doctrine-bundle | doctrine-bundle-spl-object-id.patch | Replace deprecated spl_object_hash() → spl_object_id()
doctrine/persistence | doctrine-persistence-spl-object-id.patch | Same
javer/lightsaml | javer-lightsaml-spl-object-id.patch | Same
jms/serializer-bundle | jms-serializer-bundle-spl-object-id.patch | Same
klapaudius/oauth-server-bundle | klapaudius-oauth-server-bundle-lost-precision.patch | Precision-loss fix
opis/json-schema | opis-json-schema-spl-object-id.patch | Replace deprecated spl_object_hash() → spl_object_id()
symfony/doctrine-bridge | symfony-doctrine-bridge-spl-object-id.patch | Same
symfony/form | symfony-form-spl-object-id.patch | Same
symfony/http-client | symfony-http-client-curl-writefunction-from-callback.patch | CURLOPT_WRITEFUNCTION set from callback
symfony/validator | symfony-validator-spl-object-id.patch | Replace deprecated spl_object_hash() → spl_object_id()

Most of the `spl_object_hash()` → `spl_object_id()` patches address the deprecation that became visible / stricter in PHP 8.6.

## Installing PHP 8.6 (easiest methods)
The simplest way to get a working PHP 8.6 build right now is via Shivam Mathur’s tools:
### macOS (Homebrew)
```bash
brew tap shivammathur/php
brew install shivammathur/php/php@8.6
brew link --overwrite --force shivammathur/php/php@8.6
php -v   # should show 8.6.0 or later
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

* CI runs the PHP 8.6.0 matrix.
* The same patches also improve the PHP 8.5 experience.

Feedback, additional deprecation reports, or improved patches are very welcome!

### See also

- [Compatibility & Platform Abstraction](Compatibility-Layer)
- [Query Portability](Query-Portability)
- [DatabasePlatform Helpers](DatabasePlatform)