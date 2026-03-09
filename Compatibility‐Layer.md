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