# Testing Notes

## Current Status: All Tests Passing!

As of October 2026, the full test suite **passes completely** on PostgreSQL (and remains green on MySQL/MariaDB variants).

All GitHub Actions jobs are green:

### PHPUnit Matrix (multiple PHP + DB versions)

* PHP:8.2 + mysql:8.4
* PHP:8.2 + mysql:9.2
* PHP:8.5 + mysql:8.4
* PHP:8.5 + mysql:9.2
* PHP:8.6 + mysql:9.7        (since 27th August 2026 using dev/nightly build of PHP)
* PHP:8.7 + mysql:26.7       (since 20th October 2026; experimental – pure development branch / 8.7.0-dev, internal testing only)
* PHP:8.5 + mariadb:10.11
* PHP:8.5 + mariadb:11.4
* PHP:8.6 + mariadb:13.0     (since 27th July 2026 using dev/nightly build of PHP)
* PHP:8.7 + mariadb:13.1rc   (since 20th October 2026; experimental – pure development branch / 8.7.0-dev, internal testing only)
* PHP:8.2 + postgres:16
* PHP:8.5 + postgres:17
* PHP:8.6 + postgres:18      (since 27th August 2026 using dev/nightly version of PHP)
* PHP:8.7 + postgres:19beta4 (since 20th October 2026; experimental – pure development branch / 8.7.0-dev, internal testing only)

### Other CI Jobs (all passing)

* e2e-tests
* PHPSTAN - 8.2
* CS Fixer - 8.2
* Rector - 8.2
* Rector tests - 8.2
* Twig Lint - 8.2
* scaffolded files mismatch - 8.2
* PHPStan baseline changes - 8.2
* composer install - 8.2
* composer lock check - 8.2

## Detailed Results Example (PHP 8.6.0-dev + PostgreSQL 19beta4)

PHPUnit 11.5.56  
Runtime: PHP 8.6.0-dev  
Configuration: /home/runner/work/mautic/mautic/app/phpunit.xml.dist

using db prefix "test_"

* Total tests: **7248**
* Assertions: **45626**
* Time: **13:05.934**
* Memory: **1.17 GB**

**Outcome:**

OK, but there were issues!

Tests: 7248, Assertions: 45626, **Deprecations: 3**, **Skipped: 8**, **Incomplete: 1**

1. `/home/runner/work/mautic/mautic/vendor/rector/rector/vendor/illuminate/container/Container.php:977`  
   Function *spl_object_hash()* is deprecated since 8.6, consider using *spl_object_id()* instead
2. `phar:///home/runner/work/mautic/mautic/vendor/phpstan/phpstan/phpstan.phar/vendor/hoa/consistency/Prelude.php:52`  
   *define()* : Argument #3 ($case_insensitive) is ignored and treated as false since declaration of case-insensitive constants is no longer supported, passing the argument explicitly is unnecessary
3. `/home/runner/work/mautic/mautic/var/cache/test/doctrine/orm/Proxies/__CG__MauticUserBundleEntityUser.php:267`  
   Method *Mautic\UserBundle\Entity\User::eraseCredentials()* is deprecated
4. Skipped (8) and Incomplete (1): Expected platform-specific skips or minor test markers.

1 + 2 are testing environment related deprecation in PHP 8.6. 3 is upstream mautic itself deprecation left for compatibility reasons.

No errors or failures on PostgreSQL — the compatibility layer, refactored migrations, explicit ORDER BY fixes, and TIMESTAMPDIFF rewrites are working as expected.

## Detailed Results Example (PHP 8.7.0-dev + PostgreSQL 19beta4)

PHPUnit 11.5.57 by Sebastian Bergmann and contributors.

Runtime: PHP 8.7.0-dev  
Configuration: /home/runner/work/mautic/mautic/app/phpunit.xml.dist

using db prefix "test_"

* Total tests: **7248**
* Assertions: **45626**
* Time: **11:48.691**
* Memory: **1.15 GB**

**Outcome:**

OK, but there were issues!

Tests: 7248, Assertions: 45626, **Deprecations: 3**, **Skipped: 8**, **Incomplete: 1**

Deprecations observed:

1. `/vendor/guzzlehttp/promises/src/Is.php:7`  
   Using "is" as a class name is deprecated since 8.6  
   Triggered by: `Mautic\CoreBundle\Tests\Command\PullTransifexCommandFunctionalTest::testPullCommand`

2. `/vendor/rector/rector/vendor/illuminate/container/Container.php:977`  
   Function `spl_object_hash()` is deprecated since 8.6, consider using `spl_object_id()` instead  
   Triggered by Rector unit tests (multiple)

3. Doctrine proxy: `Mautic\UserBundle\Entity\User::eraseCredentials()` is deprecated  
   Triggered by: `Mautic\ApiBundle\Tests\Functional\Oauth2Test::testUserBoundBearerTokenAuthenticatesOnApiV1AndApiV2`

1 + 2 are third-party / tooling deprecations visible on the 8.7 development branch.  
3 is an upstream Mautic deprecation kept for compatibility.

No errors or failures. The same compatibility layer and patches that keep PHP 8.6 green also allow the suite to complete on current PHP master (8.7.0-dev).

**Caveat:** PHP 8.7 has no releases yet (pre-alpha / master only). Builds can break at any time. Use only for internal testing. See [PHP 8.7 Support](PHP-8.7-Support).

## Summary of What Made It Green

* All migrations refactored for cross-DB compatibility
* MySQL-specific syntax replaced with portable SQL where possible
* Explicit ORDER BY added in tests/queries where order mattered
* Test isolation improved (no duplicate tables, proper transaction handling)
* GitHub Actions matrix expanded to cover PostgreSQL 16 & 18 across PHP 8.2–8.5 + experimental dev/nightly builds of PHP 8.6 and PHP 8.7 (master) with latest databases: MySQL 26.7, MariaDB 13.1 RC and PostgreSQL 19 Beta4

**Related:** main PR [#15926](https://github.com/mautic/mautic/pull/15926) (Reintroducing PostgreSQL Database Support in Mautic 7.x)

**Next:** focus on docs updates and final polish.

### See also

* [PHP 8.6 Support](PHP-8.6-Support)
* [PHP 8.7 Support](PHP-8.7-Support)
* [Installation](Installation)
* [Compatibility & Platform Abstraction](Compatibility-Layer)
