# PostgreSQL

## Quick Tips

## Glossary

* **Event trigger** = trigger fired by DB-level events (eg DDL commands, login) instead of row changes like regular triggers, eg to audit/block schema changes
* **JSONB** (Binary JSON) = binary representation of JSON data in PostgreSQL, for fast querying & data manipulation
* **Multi-Version Concurrency Control** (MVCC) = mechanism that allows concurrent reads & writes by keeping multiple versions of rows instead of locking them
* **VACUUM** = maintenance process that cleans up obsolete row versions created by MVCC & makes their space reusable
* *Marten* = .NET library for a transactional document DB & event store on PostgreSQL (ie event sourcing built on top of PostgreSQL, ie simple for developers to add to an existing PostgreSQL DB)
* *TimescaleDB* = PostgreSQL extension for time-series data (metrics, IoT, events), keeps full SQL & PostgreSQL tooling
  * **Hypertable** = table auto-partitioned by time into chunks (`create_hypertable()`), queried like a regular table
  * **Continuous aggregate** = materialized view of time-bucketed aggregates (`time_bucket()`), refreshed incrementally
  * **Compression** = columnar compression of older chunks to cut storage & speed up analytical queries
  * **Retention policy** = automatic dropping of chunks older than a given interval

## API

* `CREATE DOMAIN` = creating a subtype based on an existing type (adding constraints to it, à la C# inherited class ([CREATE DOMAIN vs CREATE TYPE](https://stackoverflow.com/a/53142713)))
* `CREATE EVENT TRIGGER <name> ON <event> EXECUTE FUNCTION <func>()` = create an event trigger
  * Events = `login`, `ddl_command_start`, `ddl_command_end`, `sql_drop`, `table_rewrite`
  * Function must return `event_trigger`, superuser only
* `INSERT INTO <table> (colA, colB) VALUES (...) ON CONFLICT (<colA>) DO UPDATE SET colB = EXCLUDED.colB` = upsert (à la T-SQL `MERGE`), on unique/PK violation of the conflict target, update the existing row instead
  * **EXCLUDED** = special pseudo-table holding the row proposed for insertion (ie the rejected values), whereas `<table>.colB` refers to the existing row (eg `SET colB = <table>.colB + EXCLUDED.colB`)
  * `ON CONFLICT ON CONSTRAINT <constraint>` = conflict target given by constraint name instead of columns
  * `DO UPDATE SET ... WHERE <condition>` = only update when condition is met (eg `WHERE <table>.updated_at < EXCLUDED.updated_at`), otherwise the row is skipped
  * `DO NOTHING` = silently skip conflicting rows (conflict target optional)
* `SELECT DISTINCT ON(<colA>) colA, colB, FROM <table> ORDER BY colA, colB` = group by colA and keep only first/top row of each group returned (à la CTE + partition in T-SQL)
