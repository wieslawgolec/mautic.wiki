# Query Portability Guidelines (MySQL ↔ PostgreSQL)

To reduce platform-specific code, many places were refactored from MySQL-only syntax to standard SQL that works the same on both databases.

## Refactored examples

**Before (MySQL-specific):**
```sql
WHERE IF(condition, value1, value2)
```
**After (portable):**
```sql
WHERE CASE WHEN condition THEN value1 ELSE value2 END
```
**Before:**
```sql
DATE_FORMAT(created_at, '%Y-%m-%d')
```
→ Replaced with shimmed date_format() or portable TO_CHAR(created_at, 'YYYY-MM-DD') where possible

**Before:**
```sql
INTERVAL 1 DAY
```
→ Often replaced with + INTERVAL '1 day' (PostgreSQL style) or Doctrine date arithmetic

**Sorting without ORDER BY**
* MySQL: often returns rows in primary key order
* PostgreSQL: no guaranteed order
  → Fix: added explicit ORDER BY id or relevant column in many tests & queries

# Best practices for new code
* Use Doctrine QueryBuilder / DQL whenever possible
* Avoid raw SQL unless necessary
* Prefer standard SQL constructs (CASE, COALESCE, || for concat, etc.)
* Always include explicit ORDER BY when order matters
* Use TIMESTAMPDIFF only if you accept conditional rewrite

Goal: future queries should work on both platforms without if ($this->isPostgreSQL()) blocks.

See also: [Compatibility Layer](Compatibility-Layer)