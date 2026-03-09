# PostgreSQL Compatibility Layer in Mautic 7

Goal: keep 99% of existing DQL & queries unchanged while supporting PostgreSQL.

## How it works

During installation (once only), a migration file runs:

```sql
CREATE FUNCTION date_format(timestamp, text) RETURNS text ...
CREATE FUNCTION concat_ws(text, VARIADIC text[]) RETURNS text ...
CREATE FUNCTION ifnull(anyelement, anyelement) RETURNS anyelement ...
-- etc. for ~25 commonly used MySQL functions
CREATE OPERATOR ~~* (...)   -- loose LIKE / case-insensitive
-- custom operators for boolean → integer loose comparison
```

Doctrine's PostgreSQLPlatform is extended to recognize these function names as if they were native.
What is shimmed (full list)

* DATE_FORMAT(ts, format)
* CONCAT_WS(sep, ...args)
* IFNULL(expr1, expr2)
* GREATEST(), LEAST()
* FIND_IN_SET()
* TRIM(BOTH|LEADING|TRAILING ...)
* Loose boolean/integer casting via operators
* Several others used in core queries

## What still needs conditional rewrite
Only one function in the entire codebase could not be perfectly emulated:

* TIMESTAMPDIFF(unit, ts1, ts2)
  → rewritten in ~11 places using platform check:
  if ($platform instanceof PostgreSQLPlatform) { use EXTRACT(EPOCH FROM ...) }

## Benefits

Minimal PHP code changes (~30 LOC + migration)
All unit tests pass without minimal modifications
No performance penalty (native PG functions are fast)

Related: [Query Portability](Query-Portability)