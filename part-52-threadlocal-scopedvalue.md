# Part 52 — `ThreadLocal` & `ScopedValue`

> **Prerequisites:** Parts 31 (Weak references), 48 (Threads). Thread pools appear in some examples; read them as "threads that are reused" — they're covered in Part 56.

---

## Overview

Sometimes data should be **per thread**: the current request's user, a transaction, a trace ID, or a non-thread-safe helper like `SimpleDateFormat`. `ThreadLocal<T>` gives each thread its own independent copy of a variable. It's how Spring stores the security context, the current transaction and request attributes — and it's also a classic source of memory leaks and data bleeding between requests in thread pools. Java 25 adds **`ScopedValue`** (JEP 506), a safer, immutable, bounded alternative designed for virtual threads.

## Learning Objectives
1. Use `ThreadLocal` and explain how it's stored (`ThreadLocalMap`).
2. Explain the memory-leak and stale-data problems in thread pools, and the `try/finally remove()` rule.
3. Pass context to child threads (`InheritableThreadLocal`) and across executors.
4. Use `ScopedValue` and explain why it's better for virtual threads.
5. Recognize ThreadLocal usage in Spring (security, transactions, MDC).

---

## 1. Using `ThreadLocal`

```java
public final class RequestContext {
    private static final ThreadLocal<String> USER = new ThreadLocal<>();

    public static void set(String user) { USER.set(user); }
    public static String get() { return USER.get(); }      // null if not set in this thread
    public static void clear() { USER.remove(); }
}

// with an initial value per thread
private static final ThreadLocal<DateFormat> FMT =
        ThreadLocal.withInitial(() -> new SimpleDateFormat("yyyy-MM-dd"));
String s = FMT.get().format(date);       // each thread gets its own SimpleDateFormat
```
(For dates, prefer the immutable, thread-safe `DateTimeFormatter`, which makes that ThreadLocal unnecessary — Part 61.)

Typical uses:
* **Per-request context** in frameworks: authenticated user, locale, tenant ID, correlation/trace ID.
* **Transaction/connection binding:** the same DB connection for every DAO call within a transaction on a thread.
* **Per-thread reusable buffers** for expensive, non-thread-safe objects.

---

## 2. How It's Stored

* Each `Thread` object has a field `threadLocals` of type `ThreadLocal.ThreadLocalMap` — a custom hash table (open addressing / linear probing).
* The map's **keys** are the `ThreadLocal` objects, held via **`WeakReference`**; the **values** are held **strongly**.
* `tl.get()` = `Thread.currentThread().threadLocals.get(tl)`. No locking is needed — each thread touches only its own map.

So the data lives with the **thread**, not with the `ThreadLocal` object.

---

## 3. The Two Classic Problems in Thread Pools

### 3.1 Stale data ("context bleeding")
Pooled threads are reused for many tasks/requests. If request A sets the user and doesn't clear it, request B — served later by the same thread — sees **A's user**. That's a security bug.

### 3.2 Memory leaks
* The value stays reachable from the thread's map for as long as the **thread** lives — in a pool, forever.
* If the `ThreadLocal` key itself becomes unreachable (e.g., a non-static ThreadLocal field of a discarded object), the weak key is cleared to `null`, but the **value is still strongly referenced** by the map entry ("stale entry"). Stale entries are only expunged opportunistically during later `get`/`set`/`remove` calls on that map.
* In application servers, a value whose class was loaded by a web-app class loader keeps that **whole class loader** (all its classes, static fields) alive after undeploy → `OutOfMemoryError: Metaspace` after a few redeploys.

### The rule
```java
RequestContext.set(user);
try {
    handle(request);
} finally {
    RequestContext.clear();      // ALWAYS remove in finally
}
```
Declare ThreadLocals as `private static final` (one key per class, not per instance). Frameworks do this cleanup for you in filters/interceptors — your own ThreadLocals need the same discipline.

> **Run it yourself: watch one user's data leak into the next request.** A pool with **one** reused thread handles four "requests". Requests 1 and 2 skip the cleanup; requests 3 and 4 clear the value in `finally`:
>
> ```java
> import java.util.concurrent.*;
>
> public class Bleed {
>     static final ThreadLocal<String> USER = new ThreadLocal<>();
>
>     static void handle(String who, boolean cleanUp) {
>         if (who != null) USER.set(who);
>         try {
>             System.out.println(Thread.currentThread().getName() + " handling request, user = " + USER.get());
>         } finally {
>             if (cleanUp) USER.remove();
>         }
>     }
>
>     public static void main(String[] args) throws Exception {
>         try (ExecutorService pool = Executors.newSingleThreadExecutor()) {   // ONE reused thread
>             pool.submit(() -> handle("asha", false)).get();   // request 1: forgets to clean up
>             pool.submit(() -> handle(null, false)).get();     // request 2: anonymous user
>             pool.submit(() -> handle("ravi", true)).get();    // request 3: cleans up in finally
>             pool.submit(() -> handle(null, true)).get();      // request 4: anonymous user
>         }
>     }
> }
> ```
>
> ```text
> pool-1-thread-1 handling request, user = asha
> pool-1-thread-1 handling request, user = asha     ← an anonymous request is treated as Asha!
> pool-1-thread-1 handling request, user = ravi
> pool-1-thread-1 handling request, user = null     ← correct: Ravi's value was removed
> ```
>
> In a web server, request 2 is a stranger's request running with Asha's identity. One `remove()` in `finally` is the whole fix. (Executors are Part 56; read `newSingleThreadExecutor` as "one worker thread that runs tasks one after another", the same way a server reuses threads.)


---

## 4. Passing Context to Other Threads

* `ThreadLocal` values are **not** visible in other threads — including threads your code hands work to (`@Async`, `CompletableFuture.supplyAsync`, parallel streams).
* **`InheritableThreadLocal`**: a child thread copies the parent's values **at creation time**. Useless with pools (threads are created once, long before the task), and copies can be stale.
* **Executors:** capture the value when submitting and set/clear it around the task:
```java
static Runnable withContext(Runnable task) {
    String user = RequestContext.get();            // captured on the submitting thread
    return () -> {
        RequestContext.set(user);
        try { task.run(); } finally { RequestContext.clear(); }
    };
}
executor.submit(withContext(() -> audit()));
```
Spring provides `TaskDecorator` for exactly this (copying MDC/security context into `@Async` threads), and Micrometer's context-propagation library automates it for tracing.

---

## 5. `ScopedValue` (Final in Java 25)

`ScopedValue` (JEP 506 — preview in 21–24, final in **JDK 25**) is an immutable, **bounded-lifetime** way to share data down a call chain:
```java
public final class Ctx {
    public static final ScopedValue<String> USER = ScopedValue.newInstance();
}

ScopedValue.where(Ctx.USER, "asha").run(() -> {
    service.handle();                 // anywhere below: Ctx.USER.get() == "asha"
});
// outside the run(): Ctx.USER.isBound() == false — automatically "cleaned up"

String result = ScopedValue.where(Ctx.USER, "asha").call(() -> service.compute());
```

> **Tested on JDK 25.** On JDK 25 this runs as-is (no preview flags needed): `ScopedValue.where(USER, "meena").run(() -> System.out.println(USER.get()))` prints `meena`, and afterwards `USER.isBound()` is `false`. The value exists only inside the `run`.


Differences from `ThreadLocal`:
| | `ThreadLocal` | `ScopedValue` |
|---|---|---|
| Mutability | `set()` anywhere, anytime | Immutable within a scope; "change" by binding a nested scope |
| Lifetime | Until `remove()` or thread death | Exactly the duration of `run`/`call` — no cleanup, no leaks |
| Cost with many threads | A map per thread; inheritance copies values | Cheap to bind; designed for millions of virtual threads |
| Inheritance | `InheritableThreadLocal` copies | Automatically inherited by child tasks in **structured concurrency** (`StructuredTaskScope`, Part 59) |
| Reads | Hash lookup | Optimized, cacheable by the JIT |

Rebinding in a nested scope:
```java
ScopedValue.where(Ctx.USER, "admin").run(() -> {
    ScopedValue.where(Ctx.USER, "system").run(this::job);   // inner scope sees "system"
    // back to "admin" here
});
```

Use `ScopedValue` for new code on Java 25+, especially with virtual threads. Keep `ThreadLocal` where frameworks require it or values must be mutable per thread (e.g., per-thread caches) — but with virtual threads, per-thread caches are pointless (each virtual thread is short-lived and there may be millions).

---

## 6. Spring Boot Perspective

Spring uses `ThreadLocal`s heavily:
* **`SecurityContextHolder`** — the authenticated user (default strategy `MODE_THREADLOCAL`); cleared after each request by the security filter chain.
* **`TransactionSynchronizationManager`** — binds the current transaction's connection/`EntityManager` to the thread. That's why `@Transactional` work started on another thread (`@Async`, `CompletableFuture`) does **not** join the caller's transaction.
* **`RequestContextHolder`** — the current HTTP request attributes.
* **Logging MDC** (SLF4J/Logback) — `MDC.put("traceId", id)` puts a value into every log line on that thread; Micrometer Tracing manages it.

Consequences: context doesn't automatically follow work to other threads (configure a `TaskDecorator`/context propagation), and any ThreadLocal you add yourself in a filter must be cleared in `finally`.

---

## 7. Interview Notes (Q&A)

**Q1: What is `ThreadLocal`?** A variable for which each thread has its own independently initialized copy, accessed via `get`/`set`.

**Q2: How is it implemented?** Each `Thread` holds a `ThreadLocalMap` whose keys are weak references to the `ThreadLocal` objects and whose values are strong references.

**Q3: How can `ThreadLocal` leak memory?** In pooled (long-lived) threads values are never released unless removed; with an unreachable key, the value stays as a stale entry. In app servers this can pin entire class loaders.

**Q4: How do you use it safely?** `private static final`, and always `remove()` in a `finally` block after the unit of work.

**Q5: Does a child thread see the parent's ThreadLocal?** No, unless it's an `InheritableThreadLocal`, which copies values at thread creation (not useful with pools).

**Q6: What is `ScopedValue`?** A Java 25 API for immutable, scope-bounded per-thread data, automatically unbound when the scope ends, cheap with virtual threads and inherited by structured-concurrency subtasks.

**Q7: Why doesn't my `@Async` method see the logged-in user?** The security context is in a ThreadLocal on the request thread; the async task runs on another thread. Propagate it (e.g., `DelegatingSecurityContextAsyncTaskExecutor` or a `TaskDecorator`).

---

## 8. Quick Revision Summary
- `ThreadLocal`: per-thread copy; stored in the thread's `ThreadLocalMap` (weak keys, strong values).
- Pools reuse threads → stale data and leaks; always `remove()` in `finally`; `static final`.
- Context doesn't cross threads; `InheritableThreadLocal` copies at creation; decorate tasks for executors.
- `ScopedValue` (Java 25): immutable, bounded, leak-free, virtual-thread friendly.
- Spring: security context, transactions, request attributes, MDC are ThreadLocal-based.

## 9. References
- `java.lang.ThreadLocal` Javadoc
- JEP 506: Scoped Values
- Spring Security reference: `SecurityContextHolder` strategies
