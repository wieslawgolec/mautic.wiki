# DatabasePlatform Helpers

`Mautic\CoreBundle\Doctrine\DatabasePlatform` is the central class abstracting differences between MySQL/MariaDB and PostgreSQL.

## Platform Detection

- `getDatabasePlatform(AbstractPlatform $platform)`: returns short string (`mysql`, `postgresql`, etc.)
- `isPostgreSQL(?AbstractPlatform $platform)`
- `isMySQL(?AbstractPlatform $platform)`

## Main Categories of Helpers

### String / Search
- `getCaseInsensitiveLike(...)` — handles LIKE / ILIKE + LOWER flags
- `getRegexpExpression(...)` — REGEXP vs `~*` / `!~*`
- Delimited regex patterns

### Date & Time
- `getDateConstructExpression(...)` — for charts/grouping with timezone support
- `getTimeUnitFormat(...)`
- `getBestHoursSelectExpression(...)`
- `getReadDelayFormula(...)`
- `getIntervalExpression(...)`
- `getDateOnlyExpression(...)`
- `getOffsetAdjustedDate(...)`
- `getHourExpression(...)`
- `getDateSubExpression(...)`
- `getWeekdayExpression(...)`
- `getDateDiffInSeconds(...)`
- `getTimeSpentFormula(...)`

### Upsert / Insert
- `getUpsertSql(...)`
- `getSummarizeUpsertStatement(...)`
- `getUpsertConflictTarget(...)`
- `processIdentifierForUpsert(...)`
- `getUpsertStatement(...)`

### Other
- Temporary table helpers (`getCreateTemporaryTableSql`, `getDropTemporaryTableSql`)
- Batch delete helpers
- Index and schema helpers

## Usage Example

```php
use Mautic\CoreBundle\Doctrine\DatabasePlatform;

$platform = $connection->getDatabasePlatform();

$sql = 'SELECT ... WHERE ' . DatabasePlatform::getCaseInsensitiveLike(
    $platform, 'l.email', ':search'
);
```

Full class is comprehensive and well-documented. New code should use these helpers to maintain dual-database compatibility.
***
**Location:** `app/bundles/CoreBundle/Doctrine/DatabasePlatform.php`