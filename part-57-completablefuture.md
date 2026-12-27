# Part 57 — `CompletableFuture`: Asynchronous Pipelines

> **Prerequisites:** Parts 32 (Lambdas), 56 (Executors).

---

## Overview

A plain `Future` can only be polled or blocked on. **`CompletableFuture<T>`** (Java 8) is a future you can **compose**: "when the user is loaded, fetch their orders and their recommendations in parallel, combine both, and if anything fails return a fallback — with a 2-second timeout." It's the standard way to fan out independent I/O calls in a Spring Boot service (`@Async` methods return it; `WebClient` results convert to it), and it's a favourite interview topic because its threading and exception semantics are subtle.

## Learning Objectives
1. Create futures with `supplyAsync`/`runAsync` and choose the executor.
2. Chain with `thenApply`, `thenAccept`, `thenRun`, `thenCompose`; combine with `thenCombine`, `allOf`, `anyOf`.
3. Handle errors with `exceptionally`, `handle`, `whenComplete` and understand `CompletionException`.
4. Add timeouts (`orTimeout`, `completeOnTimeout`).
5. Explain which thread runs each stage, and the `*Async` variants.
6. Apply it to a realistic fan-out/fan-in service call.

---

## 1. Creating

```java
ExecutorService io = Executors.newVirtualThreadPerTaskExecutor();   // or a bounded ThreadPoolExecutor

CompletableFuture<User> userF = CompletableFuture.supplyAsync(() -> userClient.get(id), io);   // returns a value
CompletableFuture<Void> auditF = CompletableFuture.runAsync(() -> audit.log(id), io);         // no value

CompletableFuture<String> done = CompletableFuture.completedFuture("cached");      // already complete
CompletableFuture<String> failed = CompletableFuture.failedFuture(new IOException("down"));

CompletableFuture<String> manual = new CompletableFuture<>();   // complete it yourself, e.g., from a callback
callbackApi.onResponse(r -> manual.complete(r), ex -> manual.completeExceptionally(ex));
```
**Always pass an executor for blocking work.** Without one, `supplyAsync` uses `ForkJoinPool.commonPool()` — shared by the whole JVM (parallel streams, other libraries) and sized to cores − 1; blocking I/O there starves everything else.

---

## 2. Transforming and Chaining

```java
CompletableFuture<String> nameF = userF.thenApply(User::name);           // T → U (like map)
userF.thenAccept(u -> log.info("loaded {}", u.id()));                      // T → void
userF.thenRun(() -> metrics.increment("user.loaded"));                    // ignores the value

// thenCompose: the next step is itself async (like flatMap) — avoids CompletableFuture<CompletableFuture<…>>
CompletableFuture<List<Order>> ordersF =
        userF.thenCompose(u -> CompletableFuture.supplyAsync(() -> orderClient.forUser(u.id()), io));
```
| Method | Function | Analogy |
|---|---|---|
| `thenApply(fn)` | `T → U` | `map` |
| `thenCompose(fn)` | `T → CompletableFuture<U>` | `flatMap` |
| `thenAccept(c)` / `thenRun(r)` | consume / run | `forEach` |

> **Run it yourself: two slow calls, one wait.** The examples here call services you don't have, so this version fakes them with `sleep`: a 500 ms "profile" call and a 700 ms "orders" call.
>
> ```java
> import java.util.concurrent.*;
>
> public class Cf {
>     static String slow(String what, long ms) {
>         try { Thread.sleep(ms); } catch (InterruptedException e) { throw new RuntimeException(e); }
>         return what;
>     }
>
>     public static void main(String[] args) {
>         long t0 = System.nanoTime();
>         String p = slow("profile", 500);
>         String o = slow("orders", 700);
>         System.out.printf("sequential: %s + %s in %d ms%n", p, o, (System.nanoTime() - t0) / 1_000_000);
>
>         try (ExecutorService io = Executors.newVirtualThreadPerTaskExecutor()) {
>             long t1 = System.nanoTime();
>             CompletableFuture<String> profileF = CompletableFuture.supplyAsync(() -> slow("profile", 500), io);
>             CompletableFuture<String> ordersF  = CompletableFuture.supplyAsync(() -> slow("orders", 700), io);
>             String dashboard = profileF.thenCombine(ordersF, (pr, or) -> pr + " + " + or).join();
>             System.out.printf("parallel:   %s in %d ms%n", dashboard, (System.nanoTime() - t1) / 1_000_000);
>
>             String price = CompletableFuture
>                     .supplyAsync(() -> { if (true) throw new IllegalStateException("pricing service down"); return "₹499"; }, io)
>                     .thenApply(s -> "Price: " + s)
>                     .exceptionally(ex -> "Price unavailable (" + ex.getCause().getMessage() + ")")
>                     .join();
>             System.out.println(price);
>         }
>     }
> }
> ```
>
> ```text
> sequential: profile + orders in 1203 ms
> parallel:   profile + orders in 711 ms
> Price unavailable (pricing service down)
> ```
>
> Sequential time is the **sum** (500 + 700). Parallel time is the **slowest call** (700): both calls were in flight together, and `thenCombine` joined the answers. In the failing chain, `thenApply` was skipped and `exceptionally` turned the error into a fallback value. (`ex.getCause()` is needed because the error arrives wrapped in a `CompletionException`. §4 explains this.)


---

## 3. Combining Independent Futures

```java
CompletableFuture<Profile> profileF = supplyAsync(() -> profileClient.get(id), io);
CompletableFuture<List<Order>> ordersF2 = supplyAsync(() -> orderClient.forUser(id), io);

// two → one
CompletableFuture<Dashboard> dash = profileF.thenCombine(ordersF2, Dashboard::new);

// many → all
List<CompletableFuture<Price>> quotes = suppliers.stream()
        .map(s -> supplyAsync(() -> s.quote(item), io))
        .toList();
CompletableFuture<List<Price>> allQuotes = CompletableFuture
        .allOf(quotes.toArray(CompletableFuture[]::new))          // CompletableFuture<Void>
        .thenApply(v -> quotes.stream().map(CompletableFuture::join).toList());   // all done → join won't block

// many → first
CompletableFuture<Object> first = CompletableFuture.anyOf(quotes.toArray(CompletableFuture[]::new));
```
* `allOf` completes when all complete; if **any** fails, the `allOf` future completes exceptionally — but only **after all** have finished (it doesn't fail fast or cancel the others).
* `anyOf` completes with the first to complete — even if that one **failed**. Its type is `CompletableFuture<Object>`.
* `thenAcceptBoth`, `runAfterBoth`, `applyToEither`, `acceptEither` are the two-future variants.

---

## 4. Error Handling

When a stage throws, the exception propagates **down the chain**: dependent stages are skipped and complete exceptionally, until a handler recovers.

```java
CompletableFuture<Price> price = supplyAsync(() -> pricing.get(sku), io)
        .thenApply(this::applyDiscount)                    // skipped if pricing.get throws
        .exceptionally(ex -> {                             // recover: Throwable → T
            log.warn("pricing failed", ex);
            return Price.UNAVAILABLE;
        });

CompletableFuture<Price> p2 = supplyAsync(() -> pricing.get(sku), io)
        .handle((value, ex) -> ex == null ? value : Price.UNAVAILABLE);   // (T, Throwable) → U — always runs

CompletableFuture<Price> p3 = supplyAsync(() -> pricing.get(sku), io)
        .whenComplete((value, ex) -> {                     // side effect only; doesn't change the result
            if (ex != null) metrics.increment("pricing.error");
        });

// Java 12: async recovery
supplyAsync(() -> primary.get(sku), io)
        .exceptionallyCompose(ex -> supplyAsync(() -> fallback.get(sku), io));
```
| Method | Runs on | Can change the result? |
|---|---|---|
| `exceptionally(fn)` | Failure only | Yes — replaces the exception with a value |
| `handle(bifn)` | Success and failure | Yes |
| `whenComplete(biconsumer)` | Success and failure | No (but if the action itself throws, that exception is used when the stage had succeeded) |

### `CompletionException` wrapping
* Inside dependent stages, the exception you receive is usually a **`CompletionException`** wrapping the original (when it came from an earlier stage). Unwrap with `ex.getCause()` — or a helper that unwraps `CompletionException`/`ExecutionException`.
* `join()` throws the unchecked `CompletionException` (or `CancellationException`); `get()` throws checked `ExecutionException` (or `InterruptedException`, `TimeoutException`).
* An exception in a future that nobody ever observes (no `join`, no `exceptionally`, no `whenComplete`) is **silently lost**. Always terminate a chain with handling or logging.

---

## 5. Timeouts and Cancellation

```java
supplyAsync(() -> slowService.call(), io)
        .orTimeout(2, TimeUnit.SECONDS)                         // Java 9: completes with TimeoutException
        .exceptionally(ex -> fallbackValue);

supplyAsync(() -> slowService.call(), io)
        .completeOnTimeout(defaultValue, 2, TimeUnit.SECONDS);  // Java 9: completes with a default

future.get(2, TimeUnit.SECONDS);                                // blocking wait with timeout
```
**Important:** timing out or calling `cancel(true)` completes the **future**, but does **not interrupt the thread** running the task — `CompletableFuture` isn't connected to the thread that computes it. The underlying call keeps running (and holding its connection) unless the client itself has a timeout. Always set timeouts on the HTTP/DB clients too.

---

## 6. Which Thread Runs Each Stage?

* `supplyAsync(fn, executor)` runs `fn` on the executor.
* A **non-async** dependent stage (`thenApply`, `thenAccept`, …) runs:
  * on the thread that **completes** the previous stage, if it wasn't complete yet when the stage was attached, or
  * **immediately on the calling thread**, if the previous stage was already complete when you call `thenApply`.
* `*Async` variants (`thenApplyAsync(fn)`, `thenApplyAsync(fn, executor)`) always submit the stage to an executor (the common pool if none given).

```java
CompletableFuture<String> f = supplyAsync(() -> slowCall(), io);
f.thenApply(s -> heavyParsing(s));            // runs on an `io` thread (the one completing f)
f.thenApplyAsync(s -> heavyParsing(s), cpu);  // runs on the `cpu` pool
```
Use `*Async` with an explicit executor to move CPU-heavy or blocking work off a thread that shouldn't be held (e.g., an HTTP client's event-loop thread). Don't add `Async` everywhere — each hop costs a task submission.

Context (ThreadLocals like security context or MDC) does **not** follow stages to other threads (Part 52 §4).

---

## 7. A Realistic Service Method

```java
@Service
public class ProductPageService {
    private final Executor io;           // e.g., a bounded ThreadPoolTaskExecutor or virtual-thread executor
    private final ProductClient products;
    private final ReviewClient reviews;
    private final InventoryClient inventory;

    public ProductPageService(@Qualifier("ioExecutor") Executor io, ProductClient p, ReviewClient r, InventoryClient i) {
        this.io = io; this.products = p; this.reviews = r; this.inventory = i;
    }

    public ProductPage load(String sku) {
        CompletableFuture<Product> product = supplyAsync(() -> products.get(sku), io)
                .orTimeout(800, MILLISECONDS);                                   // required: fail if it fails
        CompletableFuture<List<Review>> revs = supplyAsync(() -> reviews.top(sku), io)
                .completeOnTimeout(List.of(), 500, MILLISECONDS)                  // optional: degrade
                .exceptionally(ex -> List.of());
        CompletableFuture<Integer> stock = supplyAsync(() -> inventory.count(sku), io)
                .exceptionally(ex -> -1);                                         // unknown stock

        return product.thenCombine(revs, (p, r) -> new ProductPage(p, r, 0))
                      .thenCombine(stock, (page, s) -> page.withStock(s))
                      .join();          // blocking at the edge of a blocking (servlet) controller is fine
    }
}
```
Total latency ≈ the slowest call instead of the sum. On Java 21+ with virtual threads you can write the same fan-out with plain blocking code inside an executor or with structured concurrency (Part 59) — often more readable.

---

## 8. Interview Notes (Q&A)

**Q1: `Future` vs `CompletableFuture`?** `Future` only supports blocking `get`, `cancel` and polling. `CompletableFuture` can be completed manually and composed with callbacks (`thenApply`, `thenCompose`, `thenCombine`, `allOf`, error handlers, timeouts).

**Q2: `thenApply` vs `thenCompose`?** `thenApply` maps the value synchronously; `thenCompose` chains a function that returns another `CompletableFuture`, flattening it.

**Q3: `thenCombine` vs `allOf`?** `thenCombine` merges two futures' results with a function; `allOf` waits for any number and returns `CompletableFuture<Void>` (you then `join` each).

**Q4: How are exceptions handled?** They propagate through dependent stages (wrapped in `CompletionException`) until `exceptionally`/`handle` recover them; `whenComplete` observes without recovering. `join()` throws `CompletionException`, `get()` throws `ExecutionException`.

**Q5: What executor does `supplyAsync` use by default? Why is that risky?** The common `ForkJoinPool`; blocking I/O there starves parallel streams and other async work in the JVM. Pass a dedicated executor.

**Q6: Does `cancel(true)` or `orTimeout` stop the running task?** No — the future completes, but the computation isn't interrupted.

**Q7: Which thread runs `thenApply`?** The thread that completes the previous stage, or the caller's thread if it was already complete. `thenApplyAsync` uses an executor.

**Q8: `join` vs `get`?** `join` throws unchecked `CompletionException`; `get` throws checked exceptions and supports timeouts.

**Q9: What does `anyOf` return if the first future fails?** An exceptionally completed future — it takes whichever completes first, success or failure.

---

## 9. Quick Revision Summary
- Create: `supplyAsync(fn, executor)`, `runAsync`, `completedFuture`, `failedFuture`, manual `complete`.
- Chain: `thenApply` (map), `thenCompose` (flatMap), `thenAccept`, `thenRun`.
- Combine: `thenCombine`, `allOf` (+ `join` each), `anyOf`.
- Errors: `exceptionally`, `handle`, `whenComplete`, `exceptionallyCompose`; `CompletionException` wrapping; unobserved failures are lost.
- Timeouts: `orTimeout`, `completeOnTimeout` — don't stop the underlying work.
- Threads: non-async stages run on the completing (or calling) thread; `*Async` uses an executor; default = common pool.

## 10. References
- `java.util.concurrent.CompletableFuture` and `CompletionStage` Javadoc
- *Modern Java in Action*, Ch. 16 (CompletableFuture: composable asynchronous programming)
