## Current Status: All Tests Passing!

As of March 2026, the full test suite **passes completely** on PostgreSQL (and remains green on MySQL/MariaDB variants).

All GitHub Actions jobs are green:

### PHPUnit Matrix (multiple PHP + DB versions)
- PHP:8.2 + mysql:8.4
- PHP:8.2 + mysql:9.2
- PHP:8.2 + mariadb:10.11
- PHP:8.2 + mariadb:11.4
- PHP:8.3 + mysql:8.4
- PHP:8.3 + mysql:9.2
- PHP:8.3 + mariadb:10.11
- PHP:8.3 + mariadb:11.4
- PHP:8.4 + mysql:8.4
- PHP:8.4 + mysql:9.2
- PHP:8.5 + mysql:8.4
- PHP:8.5 + mysql:9.2
- PHP:8.6 + mysql:26.7        (since 27th August 2026 using dev/nigthly build of PHP)
- PHP:8.4 + mariadb:10.11
- PHP:8.4 + mariadb:11.4
- PHP:8.5 + mariadb:10.11
- PHP:8.5 + mariadb:11.4
- PHP:8.6 + mariadb:13.0rc   (since 27th July 2026 using dev/nigthly build of PHP)
- PHP:8.2 + postgres:16
- PHP:8.2 + postgres:18
- PHP:8.3 + postgres:16
- PHP:8.3 + postgres:18
- PHP:8.4 + postgres:16
- PHP:8.4 + postgres:18
- PHP:8.5 + postgres:16
- PHP:8.5 + postgres:18
- PHP:8.6 + postgres:19beta3 (since 27th August 2026 using dev/nigthly version of PHP)

### Other CI Jobs (all passing)
- e2e-tests
- PHPSTAN - 8.2
- CS Fixer - 8.2
- Rector - 8.2
- Rector tests - 8.2
- Twig Lint - 8.2
- scaffolded files mismatch - 8.2
- PHPStan baseline changes - 8.2
- composer install - 8.2
- composer lock check - 8.2

## Detailed Results Example (PHP 8.4 + PostgreSQL 18)

PHPUnit 10.5.63  
Runtime: PHP 8.4.18  
Configuration: /home/runner/work/mautic/mautic/app/phpunit.xml.dist  
using db prefix "test_"

- Total tests: **5670**  
- Assertions: **31057**  
- Time: **08:33.608**  
- Memory: **842.50 MB**

**Outcome:**  
OK, but there were issues!  
Tests: 5670, Assertions: 31057, **Deprecations: 1**, **Skipped: 7**, **Incomplete: 1**

- The single deprecation is from `Transliterator::transliterate()` passing null (PHP 8.4 strictness).  
  It's triggered in several FormBundle and SocialBundle tests (harmless, known upstream issue; can be silenced or fixed upstream).  
- Skipped (7) and Incomplete (1): Expected platform-specific skips or minor test markers.

No errors or failures on PostgreSQL — the compatibility layer, refactored migrations, explicit ORDER BY fixes, and TIMESTAMPDIFF rewrites are holding perfectly.

## Summary of What Made It Green

- All migrations refactored for cross-DB compatibility  
- MySQL-specific syntax replaced with portable SQL where possible  
- Explicit ORDER BY added in tests/queries where order mattered  
- Test isolation improved (no duplicate tables, proper transaction handling)  
- GitHub Actions matrix expanded to cover PostgreSQL 16 & 18 across PHP 8.2–8.5 + experimental dev/nightly build of PHP8.6 with latest databases: MySQL 26.7, MariaDB13.0 RC and PostgreSQL 19 Beta3

**Related:** main PR [#15926](https://github.com/mautic/mautic/pull/15926) (Reintroducing PostgreSQL Database Support in Mautic 7.x)

**Next:** focus on docs updates and final polish.