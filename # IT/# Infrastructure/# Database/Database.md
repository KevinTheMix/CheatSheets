# Database

## Quick Tips

* Avoid cursors by thinking less in terms of loops and more in terms of sets (as SQL was intended)
* [Coding Horror - A Visual Explanation of SQL Joins](https://blog.codinghorror.com/a-visual-explanation-of-sql-joins)

## Glossary

* **ACID** (Atomicity, Consistency, Isolation, Durability) = DB transactions properties intended to guarantee data validity despite errors & failures
* [Aggregate functions](https://learn.microsoft.com/en-us/sql/t-sql/functions/aggregate-functions-transact-sql) = (eg `COUNT`, `MIN`/`MAX`, `AVG`, `SUM`)
* **BLOB** (Binary Large OBject) = data storage as unstructured objects/files (eg images, videos, executable, texts)
* **Candidate Key** (aka Natural key, or Domain key or Business key) = a key that *could* be used as PK instead of the PK (ie it is also unique for each rows/values in the set)
* **Clause** = built-in functions/operators (such as `SELECT`, `WHERE`, `AND`, `OR`, `LIKE`, `TOP`)
* **Column-Oriented** (aka Columnar) = pivot a row of data into horizontal columns (efficient homogenous column-based compression, slower writes, much faster aggregated reads for analytics)
  * Applies to DBs (eg Data Warehouse) & file formats (eg *Parquet*)
* **Common Table Expression** (CTE) = intermediary/temporary named result set with `WITH` that can be referenced within a single following DML/DQL statement to improve readability & structure, also enabling recursion
* **Cursor** = pointer/handle on a database connection used to execute SQL statements and, for statements that return rows, to step through the result set one row (or batch) at a time
  * Can be client-side (ie via API/libraries eg psycopg PostgreSQL adapter for Python) or server-side (eg `DECLARE CURSOR {name} FOR SELECT …`)
* **Data Lake** = large storage space of hybrid mess (no DB engine, just files storage)
* **Data Warehouse** = almost always column-oriented structured queryable DB
* **Data Lakehouse** = consistency/structural layer on top of a Data Lake to make it queryable like a Data Warehouse
* **Eager Read Derivation** = preparing report (DBs) on writes rather than reads (à la Facebook homepage)
  * See <https://martinfowler.com/bliki/EagerReadDerivation.html>
* **Eventual Consistency** = distributed DB model favoring availability, where replicas may briefly return stale data but all converge to same state once updates stop propagating (vs strong consistency)
* [Fragmentation](https://www.mssqltips.com/sqlservertip/4331/sql-server-index-fragmentation-overview) = internal (too much free space) or external (table storage pages are out of order)
* **Graph DB** = stores explicit connections between items (as edges), unlike a vector DB storing implicit similarity between items
* **Index** = a lookup table applied to PK, FK and UNIQUE-constrained fields that enables dichotomical (*log(n)*) searches, as opposed to slow sequential *O(n)* table-scanning (reads get faster, but inserts get slower)
  * Indexes should apply to shortest & stablest fields so browsing them is efficient
  * **Clustered Index** = one per table, data gets inserted in actual order of chosen column (doesn't require additional storage as the table itself *is* the Index), Inserts are slower since new rows must be placed corectly
  * **Non-clustered Index** (*default*) = many per table, Index exists on the side (just like a book index is at the end), requires additional storage for the index(es), inserts also a little bit longer to update the Index
    * A tiny bit slower than a **Clustered Iindex**, because the Index must first be browsed, only then the relevant rows of data (whole with all its columns) can be read
  * **Composite Index** = composed of multiple columns
* **Joins** = composes columns originating from multiple tables (`INNER`, `LEFT`/`RIGHT`/`FULL OUTER`, `CROSS` aka Cartesian product)
  * Joins can be performed between tables in different DBs (but on the same server)
* **Multi-Master** (aka Multi-Primary) = replication where several nodes accept writes, kept in agreement by conflict resolution or consensus protocols (eg *CockroachDB*, *Spanner*)
  * Scales writes & availability at cost of latency/complexity
* **N+1 Select Problem** = using separate independant queries for a main entity then each of its children (solution is loading all collections & perform lookups there in memory, or better a single JOIN)
* **Normalization** = structure relational DB data to reduce redundancy & improve integrity
  1. no repetitive attributes, Primary Key
  2. 1NF + non-key attributes cannot depend on part of a key
  3. 2NF + no functional dependency between non-key attributes
* **NoSQL** (Not Only SQL or Non-relational) = schema-less, non tabular relations more flexible DB, via different data structure (eg key–value pair, wide column, graph, or document), making some operations faster
* **ODBC** (Open Database Connectivity) = standard API that lets an application talk to many different DB technologies through a common interface
* **ORM (Object-Relational Mapping)** = technique for converting data between a relational DB and objects of an OO programming language
* **Partitioning** = physically splitting one big table into smaller pieces (partitions) within one DB instance, still queried as a single table
  * Usually by range (eg date), list or hash of a column
  * Speeds up queries (partition pruning) & maintenance (eg dropping old data by dropping a partition instead of a slow `DELETE`)
  * Not to be confused with window `PARTITION BY`, which only groups rows logically at query time (eg for ranks/running totals)
* **Polyglot Persistence** = using various DB systems across multiple microservices (ie not a single unified eg relational DB)
* **Replication** = copying of data from a primary to replica DBs in order to achieve distributedness and/or reliability (either triggered in real-time, or scheduled by batch)
  * Common setup is a single **primary** handling all writes, replicated at DB engine level to read-only replicas (to scale reads)
  * See also **Multi-Master**
* [Reporting Database](https://martinfowler.com/bliki/ReportingDatabase.html) = (one or more) read-only DBs dedicated to getting queryed (ie not updated from direct user interactions) efficiently
* **Schema** = namespace-like containing other DB entities, to which granular permissions can apply (eg `CREATE SCHEMA {name} AUTHORIZATION {user}`)
  * Tables created without a schema specified will get a default schema applied (*dbo*)
  * Two tables with the same name can coexist in the same DB if they have different schemas
* **Sharding** = horizontal partitioning spread across multiple servers/DB instances (each shard holds a subset of rows), to scale storage & writes beyond one machine
  * Rows are assigned to a shard by key (eg names A-M in DB1, N-Z in DB2)
  * Queries must be routed to the right shard (by app, proxy or distributed DB)
* **SQL** (Structured Query Language)
* **Transaction** = segment of code where lack of integrity is locally/temporarily permitted (constraints will be tested at next commit, no longer for every action), and that can be applied or cancelled (on demand/error)
* **Transaction Log** = records transactions & modifications made by each of them (in a growing series of physical files)
* **Union** = concatenates result sets from two queries with identical columns number/order and compatible data types compatible (`UNION` removes duplicates, `UNION ALL` allows duplicates)
* **Vector DB** = nearest neighbor/similarity & semantic searches rather than exact matching (à la ElasticSearch for complex entities)
* **Wildcards** = matches one (`_`), or several (`%`), or ranges of characters (`[a-z0-9.,;]` or opposite `[^…]`) as part of a `LIKE` clause
* **Write-ahead Logging** (WAL) = techniques for atomicity & durability (two of ACID properties), and an implementation of Event Sourcing architecture
* **Write-ahead Log** = append-only structure for crash & transaction recovery where changes are initially written before being actually applied

## Tools

* **Apache TinkerPop** = graph computing framework for graph DB (OLTP) & graph analytic systems (OLAP), using Gremlin Query Language (GQL) for graph traversal
* **Cassandra** (by **Apache**) = FOSS distributed wide-column store NoSQL DB designed to handle large amounts of data across servers (high availability with no SPoF)
* Data Bricks
* [dbdiagram.io](https://dbdiagram.io) = online DB diagrams
* **DB Browser for SQLite** = SQLite DB IDE
* **GraphQL** = DB-agnostic data query/manipulation language for APIs, letting a client specify data to fetch (possibly from separate sources as one unified result)
* **Gremlin** = graph DB
* **HBase** (by **Apache**) = open-source non-relational distributed DB (modeled after Google's Bigtable)
* **Hive** (by **Apache**) = data warehouse software project built on top of Hadoop for providing data query & analysis
* **Parquet** (by **Apache**) = open-source columnar file format (compressed, typed schema, per-column stats for skipping data), used by Spark/Hive/Trino/DuckDB/pandas & Lakehouse tables
* **PowerBuilder** = .NET compatible IDE (by SAP) using *DataWindow* objects to CRUD query a DB
* **Redis** (Remote Dictionary Server) = open source in-memory storage for caching & extremely fast access to frequently used transient (short-lived) data, as a distributed key-value DB & message broker
* **SQL Manager for MySQL** = MySQL DB IDE (also for PostgreSQL, Oracle, DB2)
* **SQL Manager for SQL Server** = SQL Server IDE (SMSS-like)
* **SQuirreL SQL Client** = Java-based multi-DB administration tool
* **Unity Catalog** = data governance layer for *Databricks* Lakehouse
