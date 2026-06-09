# Query Portability

Mautic 7 aims for **minimal code changes** when running on PostgreSQL. Most DQL and raw queries work unchanged thanks to the compatibility layer.

## Best Practices

- **Prefer helpers** from `Mautic\CoreBundle\Doctrine\DatabasePlatform`.
- Use `DatabasePlatform::isPostgreSQL($platform)` only when necessary.
- Always specify explicit `ORDER BY` when order matters.
- Test queries on both MySQL and PostgreSQL.

## Key Helpers (use these)

- Case-insensitive matching: `DatabasePlatform::getCaseInsensitiveLike($platform, $column, $value)`
- Regex: `DatabasePlatform::getRegexpExpression($platform, $column, $pattern)`
- Date grouping (charts): `DatabasePlatform::getDateConstructExpression(...)`
- Time differences: `DatabasePlatform::getReadDelayFormula(...)`, `getDateDiffInSeconds(...)`
- Intervals: `DatabasePlatform::getIntervalExpression(...)`
- Upsert: `DatabasePlatform::getUpsertSql(...)` and related methods
- Temporary tables & batch operations: dedicated helpers in the class

## Common Adjustments Needed

- **LIKE vs ILIKE**: Use the helper (ILIKE on PG is faster).
- **Date functions**: Replace raw `DATE_FORMAT`, `TIMESTAMPDIFF`, etc., with helpers.
- **Sequences vs AUTO_INCREMENT**: Helpers handle ID generation in upserts.
- **Distinct on multiple columns**: May need adjustment in rare cases.
- **Text search/indexes**: Full-text differs; use appropriate Doctrine indexes.

## Testing

Run full test suite against PostgreSQL or use:
```bash
php bin/console doctrine:query:sql "YOUR QUERY HERE"
```
Most core features (segments, campaigns, reports, leads) now pass on both platforms.