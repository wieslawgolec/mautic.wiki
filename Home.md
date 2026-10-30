This wiki documents **PostgreSQL support in Mautic 7.x** (reintroduced via a minimal compatibility layer + platform abstraction). The fork maintains full backward compatibility with existing MySQL/MariaDB installations.

**Current status (as of 30th October 2026):**
Testing / pre-release stage on branch `7.x-postgresql`. Core functionality, installer, segments, campaigns, reports, and most plugins work on both PostgreSQL and MySQL/MariaDB. Automated tests run against both platforms.

**Official upstream progress:** Proposal accepted. Draft PR [#15926](https://github.com/mautic/mautic/pull/15926) is open for review.

### Goal

Primarily maintained for personal use. I have been running this fork in production for year+ (since the early 7.0 pre-stable releases), handling issues myself. Shared with the community to gather feedback that may help with potential future inclusion in Mautic core. Anyone who finds it useful is welcome to use it.

My current production version has been running on **PHP 8.6.0** since the beta1 version (now rc4) and is daily sending **500k+ emails** (multiple campaigns running simultaneously) without any issues.

## Quick Start

### Easiest: Release Packages (recommended)
1. Go to [Releases](https://github.com/wieslawgolec/mautic/releases).
2. Download the latest `7.x-postgresql` package (e.g. `7.2.2-postgresql`).
3. Extract to your web server and run the installer → select **PostgreSQL**.

### From Source
```bash
git clone -b 7.x-postgresql https://github.com/wieslawgolec/mautic.git
cd mautic
composer install --no-dev
```

Then use the web installer (PostgreSQL option) or CLI setup.

### Key Features

* **Zero breaking changes** for MySQL/MariaDB users.
* **Compatibility layer:** ~25 shim functions/operators on PostgreSQL (DATE_FORMAT, IFNULL, CONCAT_WS, etc.).
* **Central abstraction:** `Mautic\CoreBundle\Doctrine\DatabasePlatform` with helpers for queries, dates, upserts, regex, etc.
- **Patches:** Automatic via Composer (Doctrine DBAL adjustments, PHP 8.5/8.6/8.7 driver & deprecation fixes, indexes).
- **Installer support:** Full web + CLI installer for PostgreSQL.
- **Testing:** GitHub Actions with PostgreSQL service; all tests pass on both DBs.
- **PHP 8.6 support (pre-release):** Runs on current PHP 8.6 RCs/nightlies.
- **PHP 8.7 support (development only):** Experimental support for the live `master` branch (8.7.0-dev). Pre-alpha, no releases yet — internal testing only.

## Main Wiki Sections

- [PostgreSQL Installation](Installation)
- [Compatibility & Platform Abstraction](Compatibility-Layer)
- [Query Portability](Query-Portability)
- [DatabasePlatform Helpers](DatabasePlatform)
- [PHP 8.6 Support](PHP-8.6-Support)
- [PHP 8.7 Support](PHP-8.7-Support)

## Contributing

1. Test on PostgreSQL and report issues.
2. Submit PRs to this fork or the upstream draft PR.
3. Plugin developers: Use `DatabasePlatform` helpers for best compatibility.

**Clone this wiki**

```Bash
git clone https://github.com/wieslawgolec/mautic.wiki.git
```
**Last major update:** 20th October 2026
Feedback and testing reports are welcome — see [Releases](https://github.com/wieslawgolec/mautic/releases) and the upstream PR.
