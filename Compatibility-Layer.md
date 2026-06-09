# Compatibility & Platform Abstraction

**Goal:** Near-zero query changes for existing code while supporting PostgreSQL alongside MySQL/MariaDB.

## Approach
- **Primary:** `Mautic\CoreBundle\Doctrine\DatabasePlatform` class with static helpers for platform-specific SQL (ILIKE vs LIKE, date functions, quoting, etc.).
- **Shims:** Migration creates ~25 compatibility functions/operators on PostgreSQL (DATE_FORMAT, CONCAT_WS, IFNULL, etc.).
- **Patches:** Doctrine DBAL adjustments for indexes, PHP 8.5 driver, etc. (see `/patches/`).
- **Minimal conditionals:** Only where perfect emulation isn't possible (e.g., some TIMESTAMPDIFF, DISTINCT multi-col, sequences).

## Key Files
- `app/bundles/CoreBundle/Doctrine/DatabasePlatform.php` — central helpers (LIKE/ILIKE, REGEXP, dates, quoting, indexes, sequences).
- Doctrine platform extensions & migration decorators.
- Compatibility migration runs once during install/upgrade.

**Benefits:** ~99% of DQL/raw queries unchanged. Tests mostly pass with minor updates.