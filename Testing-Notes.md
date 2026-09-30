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
- PHP:8.6 + mariadb:13.1rc   (since 27th July 2026 using dev/nigthly build of PHP)
- PHP:8.2 + postgres:16
- PHP:8.2 + postgres:18
- PHP:8.3 + postgres:16
- PHP:8.3 + postgres:18
- PHP:8.4 + postgres:16
- PHP:8.4 + postgres:18
- PHP:8.5 + postgres:16
- PHP:8.5 + postgres:18
- PHP:8.6 + postgres:19beta4 (since 27th August 2026 using dev/nigthly version of PHP)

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

## Detailed Results Example (PHP 8.6.0-dev + PostgreSQL 19beta3)

PHPUnit 11.5.56 
Runtime: PHP 8.6.0-dev 
Configuration: /home/runner/work/mautic/mautic/app/phpunit.xml.dist  
using db prefix "test_"

- Total tests: **6950**  
- Assertions: **41974**  
- Time: **12:27.216**  
- Memory: **1.16 GB**

**Outcome:**  
OK, but there were issues!  
Tests: 6950, Assertions: 41974, **Deprecations: 3**, **Skipped: 8**, **Incomplete: 1**

1. /home/runner/work/mautic/mautic/vendor/rector/rector/vendor/illuminate/container/Container.php:977
Function _spl_object_hash()_ is deprecated since 8.6, consider using _spl_object_id()_ instead
2. phar:///home/runner/work/mautic/mautic/vendor/phpstan/phpstan/phpstan.phar/vendor/hoa/consistency/Prelude.php:52
_define()_: Argument #3 ($case_insensitive) is ignored and treated as false since declaration of case-insensitive constants is no longer supported, passing the argument explicitly is unnecessary
3. /home/runner/work/mautic/mautic/var/cache/test/doctrine/orm/Proxies/__CG__MauticUserBundleEntityUser.php:267
Method _Mautic\UserBundle\Entity\User::eraseCredentials()_ is deprecated
4. Skipped (8) and Incomplete (1): Expected platform-specific skips or minor test markers.

1 + 2 are testing environment related deprecation in PHP 8.6. 3 is upstream mautic itself deprecation left for compatibility reasons.

No errors or failures on PostgreSQL — the compatibility layer, refactored migrations, explicit ORDER BY fixes, and TIMESTAMPDIFF rewrites are working as expected.

## Summary of What Made It Green

- All migrations refactored for cross-DB compatibility  
- MySQL-specific syntax replaced with portable SQL where possible  
- Explicit ORDER BY added in tests/queries where order mattered  
- Test isolation improved (no duplicate tables, proper transaction handling)  
- GitHub Actions matrix expanded to cover PostgreSQL 16 & 18 across PHP 8.2–8.5 + experimental dev/nightly build of PHP8.6 with latest databases: MySQL 26.7, MariaDB13.1 RC and PostgreSQL 19 Beta4

**Related:** main PR [#15926](https://github.com/mautic/mautic/pull/15926) (Reintroducing PostgreSQL Database Support in Mautic 7.x)

**Next:** focus on docs updates and final polish.