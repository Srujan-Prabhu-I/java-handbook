# Part 67 — JDBC: Talking to Databases (and What Spring Does on Top)

> **Prerequisites:** Parts 23–24 (Exceptions, try-with-resources), 61 (Date/Time).

---

## Overview

**JDBC** (Java Database Connectivity) is the low-level API every Java persistence technology sits on: Spring's `JdbcTemplate`, Spring Data JPA/Hibernate, jOOQ, MyBatis, Flyway. You might rarely write raw JDBC in a Spring Boot app, but you must understand it: SQL injection and `PreparedStatement`, transactions and isolation levels, batching, connection pooling (HikariCP), streaming large results, and how `@Transactional` maps to JDBC calls. These come up constantly in backend interviews and production debugging.

## Learning Objectives
1. Use `Connection`, `PreparedStatement` and `ResultSet` with try-with-resources.
2. Prevent SQL injection and handle `NULL`s and types correctly.
3. Manage transactions, savepoints and isolation levels; explain dirty/non-repeatable/phantom reads.
4. Batch inserts/updates and retrieve generated keys.
5. Explain connection pooling and configure HikariCP.
6. Stream large result sets with fetch size.
7. Use `JdbcTemplate`/`JdbcClient`, and relate JDBC to JPA concepts (N+1, optimistic locking).

---

## 1. The Core API

```java
String url = "jdbc:postgresql://localhost:5432/shop";
try (Connection conn = DriverManager.getConnection(url, "app", secret);      // in apps: from a DataSource (pool)
     PreparedStatement ps = conn.prepareStatement(
             "SELECT id, name, email, created_at FROM users WHERE status = ? AND created_at > ?")) {
    ps.setString(1, "ACTIVE");
    ps.setObject(2, OffsetDateTime.now().minusDays(30));                    // java.time via setObject (JDBC 4.2)
    try (ResultSet rs = ps.executeQuery()) {
        while (rs.next()) {                                                 // cursor starts before the first row
            long id = rs.getLong("id");
            String name = rs.getString("name");
            OffsetDateTime created = rs.getObject("created_at", OffsetDateTime.class);
            users.add(new User(id, name, rs.getString("email"), created));
        }
    }
}
```
* Drivers are discovered automatically via `ServiceLoader` (JDBC 4); `Class.forName("...Driver")` is no longer needed.
* `executeQuery()` → `ResultSet` (SELECT); `executeUpdate()` → affected row count (INSERT/UPDATE/DELETE/DDL); `execute()` → either.
* Parameter and column indexes are **1-based**.
* Close `ResultSet`, `Statement`, `Connection` — try-with-resources closes them in reverse order. With a pool, `close()` **returns** the connection to the pool; forgetting it **leaks** a connection until the pool is exhausted.

> **To run these examples yourself.** JDBC code needs two things the JDK doesn't include: a **database** and its **driver** (a `.jar`). The quickest setup for practice is an in-memory database such as H2 (a single jar, no server), or PostgreSQL if you already use it. Put the driver jar on the classpath: `java -cp h2.jar Main.java`, or let Maven/Gradle add it. The URL then becomes something like `jdbc:h2:mem:shop`. The code in this part stays the same, which is the whole point of JDBC: one API, many databases.


### `NULL` handling
```java
int age = rs.getInt("age");          // SQL NULL → 0 !
if (rs.wasNull()) { /* it was NULL */ }
Integer age2 = rs.getObject("age", Integer.class);   // null for SQL NULL — clearer
ps.setNull(3, Types.INTEGER);                        // or ps.setObject(3, null)
```

---

## 2. SQL Injection and `PreparedStatement`

```java
// VULNERABLE: user input concatenated into SQL
String sql = "SELECT * FROM users WHERE email = '" + email + "'";
// email = "x' OR '1'='1"  → returns every user;  "x'; DROP TABLE users; --" → worse
```
`PreparedStatement` sends the SQL **template** and the **parameters** separately; parameters are always treated as values, never as SQL.
```java
PreparedStatement ps = conn.prepareStatement("SELECT * FROM users WHERE email = ?");
ps.setString(1, email);                 // safe whatever the content
```
Also: the database can cache the parsed plan (statement caching in the driver/pool).

> **Run it yourself: see what concatenation does to the SQL.** No database is needed to see the problem. Just print the query that string concatenation builds:
>
> ```java
> static String buildQuery(String email) {
>     return "SELECT * FROM users WHERE email = '" + email + "'";      // DON'T do this
> }
>
> System.out.println(buildQuery("asha@example.com"));
> System.out.println(buildQuery("x' OR '1'='1"));
> System.out.println(buildQuery("x'; DROP TABLE users; --"));
> ```
>
> ```text
> SELECT * FROM users WHERE email = 'asha@example.com'
> SELECT * FROM users WHERE email = 'x' OR '1'='1'
> SELECT * FROM users WHERE email = 'x'; DROP TABLE users; --'
> ```
>
> The user's input stopped being *data* and became part of the *command*. The quote closed the string early, and the rest was read as SQL. With `?` and `setString`, the database receives the template and the value separately, so the whole input stays one harmless string value.


Placeholders work for **values only** — not table names, column names or `ORDER BY` directions. For dynamic identifiers, **whitelist** allowed values:
```java
String column = switch (sortField) { case "name" -> "name"; case "created" -> "created_at"; default -> "id"; };
String sql = "SELECT * FROM users ORDER BY " + column + (asc ? " ASC" : " DESC");
```
`IN (...)` lists: generate one `?` per element (or use `= ANY(?)` with an array on PostgreSQL; `JdbcTemplate`'s named parameters expand lists for you).

The same rule applies in JPA: use parameters in JPQL (`where u.email = :email`), never string concatenation.

---

## 3. Transactions

By default a JDBC connection is in **auto-commit** mode: every statement commits immediately. For a unit of work spanning several statements:
```java
try (Connection conn = dataSource.getConnection()) {
    conn.setAutoCommit(false);
    try (PreparedStatement debit = conn.prepareStatement("UPDATE accounts SET balance = balance - ? WHERE id = ? AND balance >= ?");
         PreparedStatement credit = conn.prepareStatement("UPDATE accounts SET balance = balance + ? WHERE id = ?")) {
        debit.setBigDecimal(1, amount); debit.setLong(2, fromId); debit.setBigDecimal(3, amount);
        if (debit.executeUpdate() != 1) throw new InsufficientFundsException(fromId);
        credit.setBigDecimal(1, amount); credit.setLong(2, toId);
        credit.executeUpdate();
        conn.commit();                                   // both or neither
    } catch (Exception e) {
        conn.rollback();
        throw e;
    } finally {
        conn.setAutoCommit(true);                        // pooled connections are reused — restore state
    }
}
```
Note the `balance >= ?` condition in the UPDATE: checking and updating in **one atomic statement** avoids a read-then-write race between concurrent transfers.

Savepoints allow partial rollback: `Savepoint sp = conn.setSavepoint(); ... conn.rollback(sp);`.

**ACID:** Atomicity (all or nothing), Consistency (constraints hold), Isolation (concurrent transactions don't see each other's intermediate state — to a configurable degree), Durability (committed data survives crashes).

### Isolation levels and anomalies
| Level | Dirty read | Non-repeatable read | Phantom read |
|---|---|---|---|
| `READ_UNCOMMITTED` | possible | possible | possible |
| `READ_COMMITTED` (**PostgreSQL, Oracle, SQL Server default**) | no | possible | possible |
| `REPEATABLE_READ` (**MySQL InnoDB default**) | no | no | possible per SQL standard (InnoDB and PostgreSQL's snapshot implementations prevent most) |
| `SERIALIZABLE` | no | no | no |

* **Dirty read:** reading another transaction's uncommitted changes.
* **Non-repeatable read:** reading the same row twice and getting different values (someone committed an update in between).
* **Phantom read:** re-running a range query and getting new/missing rows.
* **Lost update:** two transactions read, modify and write the same row; one overwrites the other. Prevented by atomic SQL updates, `SELECT … FOR UPDATE` (pessimistic lock), or **optimistic locking** (a version column: `UPDATE … SET …, version = version + 1 WHERE id = ? AND version = ?`; 0 rows updated ⇒ conflict). JPA's `@Version` does exactly this.

`conn.setTransactionIsolation(Connection.TRANSACTION_SERIALIZABLE)`; in Spring `@Transactional(isolation = Isolation.SERIALIZABLE)`. Higher isolation → more locking or more serialization failures to retry.

### How Spring's `@Transactional` maps to this
The transaction proxy (Part 66) obtains a connection from the pool, calls `setAutoCommit(false)`, binds the connection to the current thread (`TransactionSynchronizationManager`, Part 52) so every repository/`JdbcTemplate` call in that method uses it, then `commit()`s — or `rollback()`s on a `RuntimeException` — and returns the connection to the pool.

---

## 4. Batching and Generated Keys

```java
String sql = "INSERT INTO order_items(order_id, sku, qty) VALUES (?, ?, ?)";
try (PreparedStatement ps = conn.prepareStatement(sql)) {
    int count = 0;
    for (Item it : items) {
        ps.setLong(1, orderId); ps.setString(2, it.sku()); ps.setInt(3, it.qty());
        ps.addBatch();
        if (++count % 500 == 0) ps.executeBatch();      // flush in chunks
    }
    ps.executeBatch();
}
```
Batching sends many statements in one round trip — often 10–100× faster than individual inserts. Drivers may need a flag to rewrite batches into multi-row inserts (`reWriteBatchedInserts=true` for PostgreSQL, `rewriteBatchedStatements=true` for MySQL). With Hibernate: `spring.jpa.properties.hibernate.jdbc.batch_size=50` (and note that `IDENTITY` id generation disables insert batching — use sequences).

Generated keys:
```java
try (PreparedStatement ps = conn.prepareStatement("INSERT INTO users(name) VALUES (?)", Statement.RETURN_GENERATED_KEYS)) {
    ps.setString(1, "Asha");
    ps.executeUpdate();
    try (ResultSet keys = ps.getGeneratedKeys()) {
        if (keys.next()) newUserId = keys.getLong(1);
    }
}
```

---

## 5. Connection Pooling (HikariCP)

Opening a DB connection costs a TCP + TLS handshake, authentication and session setup — often several milliseconds or more. A **pool** keeps a set of open connections and lends them out. Spring Boot uses **HikariCP** by default.

```properties
spring.datasource.url=jdbc:postgresql://db:5432/shop
spring.datasource.username=app
spring.datasource.password=${DB_PASSWORD}
spring.datasource.hikari.maximum-pool-size=10
spring.datasource.hikari.minimum-idle=10              # fixed-size pool recommended
spring.datasource.hikari.connection-timeout=3000      # ms to wait for a free connection → SQLTransientConnectionException
spring.datasource.hikari.max-lifetime=1800000         # retire connections before DB/network idle limits kill them
spring.datasource.hikari.leak-detection-threshold=20000   # log a stack trace when a connection is held > 20 s
```
* **Pool size:** bigger isn't better. The DB can only run so many queries in parallel (bounded by its cores and disks). HikariCP's guideline: `connections ≈ (cores × 2) + effective_spindle_count` on the DB server — typically 10–20, not 200. Many app instances × pool size must stay under the DB's `max_connections`.
* With **virtual threads**, thousands of requests may want connections at once — the pool size becomes the concurrency limit and `connection-timeout` the fail-fast mechanism (Part 59).
* "Connection is not available, request timed out" = pool exhausted: slow queries, long transactions (calling remote APIs inside `@Transactional`!), or leaked connections.
* Keep transactions **short**: don't do HTTP calls, file processing or user think-time while holding a connection.

---

## 6. Large Result Sets: Fetch Size and Streaming

By default many drivers load the **entire** result set into memory on `executeQuery()`:
* **PostgreSQL:** fetches all rows unless auto-commit is **off** and a **fetch size** is set (`ps.setFetchSize(1000)`) — then it uses a server-side cursor and fetches in batches.
* **MySQL Connector/J:** loads everything by default; stream row by row with `setFetchSize(Integer.MIN_VALUE)` on a forward-only, read-only statement, or enable `useCursorFetch=true` and use a positive fetch size.
* **Oracle:** fetches 10 rows per round trip by default — often too small; raise it.

```java
conn.setAutoCommit(false);
try (PreparedStatement ps = conn.prepareStatement("SELECT * FROM events", ResultSet.TYPE_FORWARD_ONLY, ResultSet.CONCUR_READ_ONLY)) {
    ps.setFetchSize(1_000);
    try (ResultSet rs = ps.executeQuery()) {
        while (rs.next()) write(rs);           // constant memory
    }
}
```
Spring: `jdbcTemplate.setFetchSize(1000)` + `queryForStream(...)` (close the stream!), Spring Data JPA `Stream<T>` methods with `@QueryHints(@QueryHint(name = HINT_FETCH_SIZE, value = "1000"))` inside a transaction. For APIs, use **pagination** — prefer keyset pagination (`WHERE id > :lastId ORDER BY id LIMIT 100`) over large `OFFSET`s, which get slower as the offset grows.

---

## 7. Exceptions

* Everything throws checked `SQLException`; inspect `getSQLState()` (standard codes, e.g., `23505` unique violation in PostgreSQL) and `getErrorCode()` (vendor-specific). Subclasses: `SQLIntegrityConstraintViolationException`, `SQLTimeoutException`, `SQLTransientException`…
* Spring translates them into its unchecked **`DataAccessException`** hierarchy: `DuplicateKeyException`, `DataIntegrityViolationException`, `CannotAcquireLockException`, `QueryTimeoutException`, `OptimisticLockingFailureException` — database-independent and catchable where meaningful (e.g., map a duplicate email to 409 Conflict, Part 68).

---

## 8. Spring's JDBC Helpers

```java
@Repository
public class UserJdbcRepository {
    private final JdbcClient jdbc;                          // Spring 6.1 fluent API (also: JdbcTemplate)
    public UserJdbcRepository(JdbcClient jdbc) { this.jdbc = jdbc; }

    public Optional<User> findByEmail(String email) {
        return jdbc.sql("SELECT id, name, email FROM users WHERE email = :email")
                   .param("email", email)
                   .query(User.class)                       // maps columns to a record/bean
                   .optional();
    }

    public int deactivate(List<Long> ids) {
        return jdbc.sql("UPDATE users SET status = 'INACTIVE' WHERE id IN (:ids)")
                   .param("ids", ids)                       // list expansion
                   .update();
    }
}

// JdbcTemplate with a RowMapper lambda
List<User> users = jdbcTemplate.query("SELECT id, name, email FROM users WHERE status = ?",
        (rs, rowNum) -> new User(rs.getLong("id"), rs.getString("name"), rs.getString("email")),
        "ACTIVE");
```
They handle connection acquisition/release, statement closing, exception translation and participation in `@Transactional` — the boilerplate of §1–3 disappears.

### JDBC vs JPA (Hibernate)
* JPA maps objects to tables, tracks changes in a persistence context (dirty checking → automatic UPDATEs on commit), handles relationships and caching — productive for CRUD-heavy domains.
* JDBC/`JdbcClient`/jOOQ give full SQL control — better for reporting, bulk operations and performance-critical queries. Many apps use both.
* **The N+1 problem** (JPA): loading 100 orders then lazily touching each order's customer issues 1 + 100 queries. Fix with `JOIN FETCH`, `@EntityGraph`, batch fetching (`hibernate.default_batch_fetch_size`) or DTO projections. Enable SQL logging in development to spot it.

---

## 9. Interview Notes (Q&A)

**Q1: `Statement` vs `PreparedStatement`?** `PreparedStatement` is precompiled with parameter placeholders: prevents SQL injection, handles types/escaping, allows plan caching and batching. Always prefer it.

**Q2: How do you manage a transaction in plain JDBC?** `setAutoCommit(false)`, execute statements, `commit()`; on error `rollback()`; restore auto-commit; close the connection.

**Q3: Explain isolation levels and the anomalies.** Read uncommitted (dirty reads), read committed (non-repeatable reads), repeatable read (phantoms possible per standard), serializable (none). PostgreSQL defaults to read committed, MySQL InnoDB to repeatable read.

**Q4: What is a lost update and how do you prevent it?** Concurrent read-modify-write where one write overwrites another. Prevent with atomic UPDATE statements, `SELECT … FOR UPDATE`, or optimistic locking with a version column (`@Version`).

**Q5: Why use a connection pool? How big should it be?** Connections are expensive to create; pools reuse them and bound concurrency. Small — roughly `cores × 2 + spindles` of the DB — not hundreds.

**Q6: How do you process a table with 50 million rows?** Stream with a fetch size (auto-commit off on PostgreSQL), process in chunks, or paginate with keyset pagination — never load everything into a `List`.

**Q7: What does `rs.getInt` return for SQL NULL?** 0 — check `wasNull()` or use `getObject(col, Integer.class)`.

**Q8: How does `@Transactional` relate to JDBC?** The proxy gets a connection, disables auto-commit, binds it to the thread for all data access in the method, commits or rolls back (on unchecked exceptions by default), and releases it.

**Q9: What is the N+1 query problem?** One query for the parent list plus one per parent for a lazy association; fix with fetch joins, entity graphs, batch fetching or projections.

---

## 10. Quick Revision Summary
- `Connection` → `PreparedStatement` (1-based `?`) → `ResultSet` (`next()`); try-with-resources; `close()` returns pooled connections.
- Never concatenate input into SQL; whitelist identifiers.
- Transactions: auto-commit off, commit/rollback; ACID; isolation levels and anomalies; lost updates → atomic SQL / `FOR UPDATE` / `@Version`.
- Batching (`addBatch`/`executeBatch`, driver rewrite flags); generated keys.
- HikariCP: small fixed pools, connection timeout, leak detection, short transactions.
- Large results: fetch size (PostgreSQL needs auto-commit off; MySQL `Integer.MIN_VALUE` or cursor fetch); keyset pagination.
- Spring: `JdbcClient`/`JdbcTemplate`, `DataAccessException` translation; JPA N+1.

## 11. References
- JDBC 4.3 specification; `java.sql` Javadoc
- HikariCP wiki: "About Pool Sizing"
- PostgreSQL docs: Transaction Isolation; pgJDBC "Getting results based on a cursor"
- Spring Framework reference: Data Access with JDBC
