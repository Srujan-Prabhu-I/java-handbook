# Part 55 — Synchronizers: `CountDownLatch`, `CyclicBarrier`, `Semaphore`, `Phaser`

> **Prerequisites:** Parts 48 (Threads), 53 (Locks & AQS).

---

## Overview

Synchronizers coordinate the **flow** of threads rather than protecting data: "wait until these 5 services have started", "let all workers finish phase 1 before any starts phase 2", "allow at most 10 concurrent calls to this API". The `java.util.concurrent` package has four: `CountDownLatch`, `CyclicBarrier`, `Semaphore` and `Phaser` (plus `Exchanger`). They're common interview topics ("latch vs barrier?") and appear in tests, startup code and concurrency limiting.

## Learning Objectives
1. Use `CountDownLatch` for one-shot "wait for N events".
2. Use `CyclicBarrier` for reusable "all parties meet here" points.
3. Use `Semaphore` to bound concurrency and build resource pools.
4. Know what `Phaser` and `Exchanger` add.
5. Pick the right synchronizer — or a higher-level alternative.

---

## 1. `CountDownLatch` — Wait for N Events (One-Shot)

```java
int services = 3;
CountDownLatch ready = new CountDownLatch(services);

for (String name : List.of("db", "cache", "search")) {
    executor.submit(() -> {
        try { start(name); }
        finally { ready.countDown(); }              // in finally: a failure must not hang the waiter
    });
}

if (!ready.await(30, TimeUnit.SECONDS)) {          // blocks until count reaches 0 (or timeout)
    throw new IllegalStateException("Startup timed out");
}
System.out.println("All services up");
```
* `countDown()` decrements (never blocks); `await()` blocks until the count is 0. Any number of threads can await.
* **One-shot:** once at zero it stays open; it can't be reset.
* Actions before `countDown()` happen-before `await()` returning.
* The counting threads and waiting threads are different roles.

> **Run it yourself: wait for three friends.**
>
> ```java
> CountDownLatch allArrived = new CountDownLatch(3);
> String[] friends = {"Asha", "Ravi", "Meena"};
> long[] delays = {300, 100, 200};                  // milliseconds until each one arrives
> for (int i = 0; i < 3; i++) {
>     String name = friends[i]; long delay = delays[i];
>     new Thread(() -> {
>         sleep(delay);                             // a helper wrapping Thread.sleep
>         System.out.println(name + " arrived");
>         allArrived.countDown();
>     }).start();
> }
> allArrived.await();                               // main blocks here
> System.out.println("Everyone is here: movie starts");
> ```
>
> ```text
> Ravi arrived
> Meena arrived
> Asha arrived
> Everyone is here: movie starts
> ```
>
> They arrived in order of their delays, not the order the threads were started, and `main` waited for the slowest one.


**Starting gun** pattern (common in tests: release many threads at once to maximize contention):
```java
CountDownLatch start = new CountDownLatch(1);
for (int i = 0; i < 10; i++) executor.submit(() -> { start.await(); hammer(); return null; });
start.countDown();          // all 10 begin together
```

---

## 2. `CyclicBarrier` — All Parties Meet, Reusable

```java
int workers = 4;
CyclicBarrier barrier = new CyclicBarrier(workers, () -> System.out.println("Phase done, merging"));

Runnable worker = () -> {
    try {
        for (int phase = 0; phase < 3; phase++) {
            computeChunk(phase);
            barrier.await();       // wait until all 4 arrive; the barrier action runs once, then all continue
        }
    } catch (InterruptedException | BrokenBarrierException e) {
        Thread.currentThread().interrupt();
    }
};
```
* Each of N **parties** calls `await()`; all block until the Nth arrives. Then the optional **barrier action** runs (in the last arriving thread) and everyone proceeds.
* **Cyclic:** it resets automatically for the next round.
* If one party is interrupted, times out or the action throws, the barrier becomes **broken** and all waiters get `BrokenBarrierException` — so one failing worker doesn't leave the others waiting forever.

### Latch vs barrier
| | `CountDownLatch` | `CyclicBarrier` |
|---|---|---|
| Who waits | Waiters (≥ 1) wait for *events* from others | The participating threads wait *for each other* |
| Reusable | No | Yes |
| Count changes | `countDown()` by anyone, any number of times | Fixed number of parties |
| Action on completion | No | Optional barrier action |
| Failure handling | — | Broken barrier propagates to all |

---

## 3. `Semaphore` — Bounded Concurrency

A semaphore holds a number of **permits**. `acquire()` takes one (blocking if none are left); `release()` returns one.

> **Run it yourself: 5 cars, 2 parking spots.**
>
> ```java
> Semaphore spots = new Semaphore(2);
> try (ExecutorService cars = Executors.newFixedThreadPool(5)) {   // Part 56
>     for (int i = 1; i <= 5; i++) {
>         int car = i;
>         cars.submit(() -> {
>             try {
>                 spots.acquire();                                 // wait for a free spot
>                 try {
>                     System.out.println("car " + car + " parked");
>                     sleep(200);
>                 } finally {
>                     System.out.println("car " + car + " leaves");
>                     spots.release();                             // always give the spot back
>                 }
>             } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
>         });
>     }
> }
> ```
>
> ```text
> car 3 parked
> car 2 parked
> car 3 leaves
> car 4 parked
> car 2 leaves
> car 1 parked
> ...
> ```
>
> Five threads were ready at once, but there were never more than two cars "parked" at the same time. Each new car parked only after another left. The order of the cars changes from run to run.

```java
public class ThrottledClient {
    private final Semaphore permits = new Semaphore(10);      // at most 10 concurrent calls
    private final HttpClient http = HttpClient.newHttpClient();

    public String fetch(URI uri) throws Exception {
        if (!permits.tryAcquire(2, TimeUnit.SECONDS)) {
            throw new RejectedExecutionException("Too many concurrent requests");   // fail fast instead of piling up
        }
        try {
            return http.send(HttpRequest.newBuilder(uri).build(), BodyHandlers.ofString()).body();
        } finally {
            permits.release();
        }
    }
}
```
* `acquire()`, `acquire(n)`, `tryAcquire()`, `tryAcquire(timeout)`, `acquireUninterruptibly()`, `release()`, `availablePermits()`.
* Permits aren't owned: **any** thread can release, and releasing more than acquired increases the count (a bug if unintended). Always release in `finally`, once per successful acquire.
* `new Semaphore(n, true)` for fairness.
* `Semaphore(1)` is a **non-reentrant mutex** that can be released by another thread — sometimes used for hand-off signalling (the odd/even printer, Part 51 §4).

### Semaphore vs rate limiter
A semaphore limits **how many operations are in progress at once** (concurrency), not **how many start per second** (rate). "At most 10 simultaneous DB exports" is a semaphore; "at most 100 requests per second per user" needs a rate limiter (token bucket — e.g., Resilience4j `RateLimiter`, Bucket4j, or API gateway limits). Resilience4j's `Bulkhead` is a production-grade semaphore-based concurrency limit.

With **virtual threads**, you no longer limit concurrency by sizing a thread pool, so a `Semaphore` is the recommended way to protect a downstream resource (e.g., at most 50 concurrent calls to a partner API).

---

## 4. `Phaser` — Flexible, Dynamic Barrier

`Phaser` (Java 7) generalizes latch and barrier: parties can **register and deregister** dynamically, and it has numbered phases.
```java
Phaser phaser = new Phaser(1);                 // register the coordinator
for (Task t : tasks) {
    phaser.register();                         // one more party
    executor.submit(() -> {
        try {
            t.step1(); phaser.arriveAndAwaitAdvance();   // barrier for phase 0
            t.step2();
        } finally {
            phaser.arriveAndDeregister();      // leave
        }
    });
}
phaser.arriveAndDeregister();                  // coordinator leaves; others continue
```
Use it when the number of participants changes over time; otherwise latch/barrier are simpler.

## 5. `Exchanger`
Two threads swap objects at a rendezvous point (`exchanger.exchange(buffer)`) — e.g., double-buffering between a filler and an emptier. Rarely used.

---

## 6. Higher-Level Alternatives

In application code, many latch/barrier uses are clearer with:
* `CompletableFuture.allOf(...)` / `invokeAll` to wait for N tasks and collect results (Parts 56–57).
* `ExecutorService.close()` (Java 19+) in try-with-resources to wait for all submitted tasks.
* Structured concurrency (`StructuredTaskScope`, preview, Part 59) for fork/join of subtasks with failure propagation.
* Parallel streams for data-parallel phases.

Synchronizers remain the right tool for: startup coordination, test harnesses, concurrency limits (`Semaphore`) and multi-phase algorithms.

---

## 7. Interview Notes (Q&A)

**Q1: `CountDownLatch` vs `CyclicBarrier`?** Latch: one-shot; some threads wait for events counted down by others. Barrier: reusable; a fixed set of threads waits for each other, with an optional action, and breaks on failure.

**Q2: Can a `CountDownLatch` be reset?** No; create a new one (or use `CyclicBarrier`/`Phaser`).

**Q3: What is a `Semaphore` used for?** Limiting concurrent access to a resource (connections, API calls, expensive operations); `Semaphore(1)` as a simple mutex/signal.

**Q4: Is a semaphore a rate limiter?** No — it bounds concurrency, not requests per unit of time.

**Q5: What happens if a thread fails before calling `countDown()`?** Waiters hang (until timeout). Put `countDown()` in `finally` and use timed `await`.

**Q6: What is `BrokenBarrierException`?** Thrown to waiting parties when the barrier breaks because another party was interrupted, timed out, or the barrier action failed.

**Q7: When would you use `Phaser`?** Multi-phase work where the number of participating threads changes dynamically.

---

## 8. Quick Revision Summary
- `CountDownLatch(n)`: `countDown()` × n → `await()` returns; one-shot; countDown in `finally`.
- `CyclicBarrier(n, action)`: n parties `await()` each other; reusable; breaks on failure.
- `Semaphore(n)`: permits; `acquire`/`release` in `finally`; concurrency limit, not rate limit.
- `Phaser`: dynamic parties and phases; `Exchanger`: pairwise swap.
- Prefer `CompletableFuture.allOf`, `invokeAll`, executor `close()` for "wait for tasks".

## 9. References
- `java.util.concurrent` package Javadoc
- *Java Concurrency in Practice*, §5.5 (Synchronizers)
