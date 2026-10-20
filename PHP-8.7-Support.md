# Pre-release / Development only

This fork adds **very early PHP 8.7 support** so Mautic 7.x can be exercised against the current PHP master branch (8.7.0-dev).

**Important:**  
PHP 8.7 has **[no official releases](https://php.watch/versions/8.7/releases)** yet (not even an alpha). It is pure development on the `master` branch of php-src. Builds can break or change behaviour at any time. **Use only for internal testing.** Do not use for staging, production, or any shared environment.

As of mid-October 2026 the PHP 8.6 branch has been cut and `master` targets PHP 8.7. Official Mautic upstream still targets up to PHP 8.5. The same Composer patches that make 8.6 runnable also keep the codebase alive on 8.7-dev for the moment.

## How it works

All patches are applied automatically by Composer via the `cweagans/composer-patches` plugin.

They live in the `patches/` directory and are declared in `composer.json` under `extra.patches`.

The patches that currently matter for PHP 8.6 / 8.7-dev (and that also help with PostgreSQL) are the same set listed on the [PHP 8.6 Support](PHP-8.6-Support) page. Most of the `spl_object_hash()` → `spl_object_id()` changes address deprecations that became visible/stricter in the 8.6 cycle and remain relevant on master.

New incompatibilities will appear as 8.7 develops; additional patches will be added as they are discovered.

## Installing PHP 8.7 (easiest methods)

The simplest way to obtain a working 8.7.0-dev build is via Shivam Mathur’s tools (nightly builds from master).

### macOS (Homebrew)

```bash
brew tap shivammathur/php
brew install shivammathur/php/php@8.7
brew link --overwrite --force shivammathur/php/php@8.7
php -v   # should show 8.7.0-dev
```
### Linux (Ubuntu/Debian)
```bash
curl -sSLO https://github.com/shivammathur/php-builder/releases/latest/download/install.sh
chmod +x install.sh
./install.sh 8.7
```
After installing PHP 8.7, to install mautic run:
```bash
composer install --no-dev --ignore-platform-reqs
```
All required patches will be applied automatically.

### Status & caveats

* Support is highly experimental / pre-alpha.
* There is no stable (or even alpha/beta) PHP 8.7 release yet.
* Builds come from the live `master` branch and may stop working without notice.
* **Not recommended for anything except internal developer testing.**
* When new deprecations or hard breaks appear, patches will be added; feedback is welcome.

### See also

- [PHP 8.6 Support](PHP-8.6-Support)
- [Compatibility & Platform Abstraction](Compatibility-Layer)
- [Query Portability](Query-Portability)
- [DatabasePlatform Helpers](DatabasePlatform)