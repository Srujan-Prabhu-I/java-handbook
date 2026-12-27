# Part 56 — Executors & Thread Pools

> **Prerequisites:** Parts 48 (Threads), 55 (Synchronizers); Part 58's `BlockingQueue` helps.

---

## Overview

Creating a thread per task is expensive and unbounded — a traffic spike creates thousands of threads and the JVM dies with `OutOfMemoryError: unable to create native thread`. The **Executor framework** separates *submitting tasks* from *running them*: you hand tasks to an `ExecutorService`, which runs them on a managed **thread pool**. Every Spring Boot app runs on thread pools (Tomcat's request pool, `@Async` executors, schedulers, HTTP client pools), so understanding how `ThreadPoolExecutor` decides between running, queueing and rejecting a task — and how to size and shut down pools — is essential for both interviews and production.

## Learning Objectives
1. Use `ExecutorService`: `execute`, `submit`, `invokeAll`, `invokeAny`, `Future`.
2. Explain `ThreadPoolExecutor`'s parameters and its exact task-admission algorithm.
3. Know the factory methods and their hidden dangers.
4. Choose queues and rejection policies; size pools for CPU-bound and I/O-bound work.
5. Shut down executors correctly.
6. Use `ScheduledExecutorService` and `ForkJoinPool`.

---

## 1. The Interfaces

```java
Executor                    // void execute(Runnable)
└── ExecutorService         // submit, invokeAll, invokeAny, shutdown, awaitTermination, close (19+)
    └── ScheduledExecutorService   // schedule, scheduleAtFixedRate, scheduleWithFixedDelay
```

```java
try (ExecutorService pool = Executors.newFixedThreadPool(4)) {          // Java 19+: AutoCloseable
    Future<Integer> f = pool.submit(() -> expensiveComputation());      // Callable<Integer>
    pool.execute(() -> log.info("fire and forget"));                    // Runnable

    Integer result = f.get(2, TimeUnit.SECONDS);   // blocks; TimeoutException / ExecutionException
}                                                   // close(): shutdown + wait for tasks to finish
```

### `Future`
```java
future.get();                  // block until done; rethrows the task's exception wrapped in ExecutionException
future.get(1, SECONDS);        // with timeout → TimeoutException (the task keeps running!)
future.isDone();
future.cancel(true);           // true = interrupt the running thread (task must honour interruption)
future.isCancelled();
future.state();                // Java 19: RUNNING, SUCCESS, FAILED, CANCELLED
future.resultNow(); future.exceptionNow();   // Java 19, for completed futures
```

### `execute` vs `submit`
| | `execute(Runnable)` | `submit(Runnable/Callable)` |
|---|---|---|
| Returns | `void` | `Future` |
| Exception in the task | Propagates out of `run()` → the worker thread dies (pool replaces it) and the **`UncaughtExceptionHandler`** logs it | **Captured in the `Future`** — only visible via `get()`. Never call `get()` → the exception is silently lost |

So: with `submit`, always inspect the `Future` (or wrap the task body in try/catch + logging). This "silently swallowed exception" is a very common production bug.

> **See the exception disappear.**
>
> ```java
> try (ExecutorService ex = Executors.newSingleThreadExecutor()) {
>     Future<?> f = ex.submit(() -> { throw new IllegalStateException("boom inside the task"); });
>     Thread.sleep(100);
>     System.out.println("nothing printed so far... isDone=" + f.isDone());
>     try { f.get(); } catch (ExecutionException e) { System.out.println("get() reveals: " + e.getCause()); }
> }
> ```
>
> ```text
> nothing printed so far... isDone=true
> get() reveals: java.lang.IllegalStateException: boom inside the task
> ```
>
> The task crashed, yet **nothing was printed**: no stack trace, no warning. Only `get()` brought the error out. Delete those last two lines, and the failure vanishes without a trace.


### Bulk operations
```java
List<Callable<Price>> calls = suppliers.stream().map(s -> (Callable<Price>) () -> s.quote(item)).toList();
List<Future<Price>> all = pool.invokeAll(calls, 3, TimeUnit.SECONDS);   // waits for all (unfinished ones cancelled)
Price fastest = pool.invokeAny(calls);                                  // first successful result; cancels the rest
```

---

## 2. `ThreadPoolExecutor` — the Real Engine

```java
ThreadPoolExecutor pool = new ThreadPoolExecutor(
        4,                                   // corePoolSize
        16,                                  // maximumPoolSize
        60, TimeUnit.SECONDS,                // keepAliveTime for threads above core
        new ArrayBlockingQueue<>(500),       // workQueue (bounded!)
        Thread.ofPlatform().name("orders-", 0).factory(),   // ThreadFactory: name your threads
        new ThreadPoolExecutor.CallerRunsPolicy());          // RejectedExecutionHandler
```

### The task-admission algorithm (`execute`)
When a task is submitted:
1. If **fewer than `corePoolSize`** threads are running → **start a new thread** for it (even if other core threads are idle).
2. Else, try to **enqueue** it in the work queue.
3. If the queue is **full** and fewer than **`maximumPoolSize`** threads exist → **start a new (non-core) thread** for it.
4. Else → **reject** it via the `RejectedExecutionHandler`.

```
submit ─▶ threads < core? ──yes──▶ new core thread
              │no
              ▼
          queue.offer() ok? ──yes──▶ queued
              │no (full)
              ▼
          threads < max? ──yes──▶ new non-core thread
              │no
              ▼
            REJECT
```
Consequence that surprises people: **the pool grows beyond core only after the queue is full.** With an unbounded queue (`LinkedBlockingQueue()`), the queue is never full, so `maximumPoolSize` is **never used** — the pool stays at core size while the queue grows without limit.

> **Run it yourself: the admission algorithm, step by step.** A pool with **core 2, max 4, queue capacity 2**, given 7 tasks that each sleep 300 ms (default policy: reject by throwing):
>
> ```java
> ThreadPoolExecutor pool = new ThreadPoolExecutor(
>         2, 4, 60, TimeUnit.SECONDS,
>         new ArrayBlockingQueue<>(2),                       // room for 2 waiting tasks
>         Thread.ofPlatform().name("worker-", 1).factory());
>
> for (int i = 1; i <= 7; i++) {
>     int task = i;
>     try {
>         pool.execute(() -> {
>             System.out.println("task " + task + " runs on " + Thread.currentThread().getName());
>             try { Thread.sleep(300); } catch (InterruptedException e) { }
>         });
>         System.out.println("submitted " + task + " -> threads=" + pool.getPoolSize()
>                 + " queued=" + pool.getQueue().size());
>     } catch (RejectedExecutionException e) {
>         System.out.println("submitted " + task + " -> REJECTED");
>     }
> }
> ```
>
> ```text
> submitted 1 -> threads=1 queued=0     step 1: new core thread
> submitted 2 -> threads=2 queued=0     step 1: new core thread
> submitted 3 -> threads=2 queued=1     step 2: core is full, so queue it
> submitted 4 -> threads=2 queued=2     step 2: queue it (queue now full)
> submitted 5 -> threads=3 queued=2     step 3: queue full, so extra thread up to max
> submitted 6 -> threads=4 queued=2     step 3: extra thread (now at max)
> submitted 7 -> REJECTED               step 4: everything is full
> task 5 runs on worker-3
> task 6 runs on worker-4
> task 3 runs on worker-1               ← tasks 3 and 4 waited in the queue...
> task 4 runs on worker-3               ← ...so tasks 5 and 6 started before them
> ```
>
> That last surprise is real: tasks **5 and 6 started before 3 and 4**, because new threads were created for them while 3 and 4 sat in the queue. A thread pool is not first-come-first-served.


Threads above core that are idle for `keepAliveTime` are terminated (`allowCoreThreadTimeOut(true)` applies it to core threads too). `prestartAllCoreThreads()` starts core threads eagerly.

### Work queues
| Queue | Behaviour |
|---|---|
| `ArrayBlockingQueue(n)` / `LinkedBlockingQueue(n)` | **Bounded** — backpressure, pool can grow to max; the right default for servers |
| `LinkedBlockingQueue()` (no capacity) | Unbounded — max size ignored; memory can blow up under load |
| `SynchronousQueue` | No storage; each task must be handed directly to a thread, otherwise a new thread is created up to max (or rejected) |
| `PriorityBlockingQueue` | Tasks ordered by priority (tasks must be comparable) |

### Rejection policies
| Policy | On rejection |
|---|---|
| `AbortPolicy` (default) | Throws `RejectedExecutionException` |
| `CallerRunsPolicy` | Runs the task **in the submitting thread** — natural backpressure (the producer slows down) |
| `DiscardPolicy` | Silently drops the task |
| `DiscardOldestPolicy` | Drops the oldest queued task and retries |
| Custom | Log + metric + fallback (e.g., return 503) |

Tasks submitted after `shutdown()` are also rejected.

### Hooks and monitoring
Override `beforeExecute`, `afterExecute(Runnable, Throwable)` and `terminated` (e.g., to log exceptions or time tasks). Monitor `getActiveCount()`, `getQueue().size()`, `getCompletedTaskCount()`, `getLargestPoolSize()` — or export them with Micrometer (`ExecutorServiceMetrics`).

---

## 3. The `Executors` Factory Methods (and Their Traps)

| Factory | Configuration | Danger |
|---|---|---|
| `newFixedThreadPool(n)` | core = max = n, **unbounded** `LinkedBlockingQueue` | Queue can grow until OOM |
| `newSingleThreadExecutor()` | 1 thread, unbounded queue | Same; tasks run sequentially in order |
| `newCachedThreadPool()` | core 0, max `Integer.MAX_VALUE`, `SynchronousQueue`, 60 s keep-alive | **Unbounded threads** under load → `unable to create native thread` |
| `newScheduledThreadPool(n)` | Delayed/periodic tasks (`DelayedWorkQueue`, unbounded) | — |
| `newWorkStealingPool()` | A `ForkJoinPool` with parallelism = cores | Work stealing; not for blocking tasks |
| `newVirtualThreadPerTaskExecutor()` | **A new virtual thread per task**, no pooling (Java 21) | Unlimited concurrency — limit downstream access with a `Semaphore` |

Many style guides (e.g., Alibaba's Java guidelines) forbid the first three in servers: construct `ThreadPoolExecutor` explicitly with bounded queues and named threads.

---

## 4. Sizing Thread Pools

* **CPU-bound tasks** (computation, compression, parsing): `threads ≈ number of cores` (`Runtime.getRuntime().availableProcessors()`, which respects container CPU limits). More threads only add context switching.
* **I/O-bound tasks** (DB, HTTP, files): threads spend most time waiting, so more threads help:
  `threads ≈ cores × (1 + wait time / compute time)` (Goetz). E.g., 8 cores, 90 ms waiting per 10 ms computing → 8 × 10 = 80.
* **The real limit is usually downstream**: a pool of 200 threads talking to a DB with 10 connections just makes 190 threads wait for connections. Size against the bottleneck.
* Measure with load tests; watch queue length and latency.
* Since Java 21, for I/O-bound request-per-task workloads, **virtual threads** remove most of this sizing problem (Part 59).

Separate pools for separate workloads (**bulkheads**): a slow reporting job shouldn't consume the threads that serve checkout requests.

---

## 5. Shutdown

```java
pool.shutdown();                                   // stop accepting; finish queued + running tasks
try {
    if (!pool.awaitTermination(30, TimeUnit.SECONDS)) {
        List<Runnable> neverRun = pool.shutdownNow();   // interrupt running tasks, drain the queue
        if (!pool.awaitTermination(10, TimeUnit.SECONDS)) log.error("Pool did not terminate");
    }
} catch (InterruptedException e) {
    pool.shutdownNow();
    Thread.currentThread().interrupt();
}
```
* `shutdown()` is graceful; `shutdownNow()` interrupts workers (tasks that ignore interrupts keep running) and returns tasks that never started.
* Java 19+: `close()` = shutdown + wait (interrupting if the closing thread is interrupted) — use try-with-resources for scoped executors.
* A pool of non-daemon threads that is never shut down keeps the JVM alive after `main` returns.
* Spring-managed executors (`ThreadPoolTaskExecutor` beans) are shut down by the container; configure `setWaitForTasksToCompleteOnShutdown(true)` and an await period for graceful shutdown.

---

## 6. `ScheduledExecutorService`

```java
ScheduledExecutorService ses = Executors.newScheduledThreadPool(2);
ses.schedule(() -> sendReminder(), 10, TimeUnit.MINUTES);
ses.scheduleAtFixedRate(this::collectMetrics, 0, 1, TimeUnit.MINUTES);      // every minute, start to start
ses.scheduleWithFixedDelay(this::pollQueue, 0, 5, TimeUnit.SECONDS);        // 5 s after each run ENDS
```
* Fixed **rate**: if a run takes longer than the period, the next starts immediately after (runs never overlap).
* Fixed **delay**: a constant gap between the end of one run and the start of the next.
* **If a periodic task throws, all future runs are silently cancelled.** Catch exceptions inside periodic tasks.
* Prefer it over the legacy `java.util.Timer` (single thread; one exception kills the whole timer).
* In Spring: `@Scheduled(fixedRate = 60_000)` / `cron = "0 0 * * * *"` — single-threaded by default (`spring.task.scheduling.pool.size` to change). In clustered deployments, every instance runs the schedule — use ShedLock or a job scheduler to run once.

---

## 7. `ForkJoinPool` and Work Stealing

* Designed for **divide-and-conquer** CPU-bound tasks (`RecursiveTask<V>`, `RecursiveAction`) that split into subtasks and `join` them.
* Each worker has its own **deque**; it pushes/pops its own tasks LIFO and, when idle, **steals** from the other end of another worker's deque — good load balancing with little contention.
* The JVM-wide **`ForkJoinPool.commonPool()`** (parallelism = cores − 1) runs parallel streams and `CompletableFuture.*Async` without an explicit executor. **Never block on I/O in the common pool.**
* Virtual threads are scheduled by a (separate) `ForkJoinPool` too.

```java
class SumTask extends RecursiveTask<Long> {
    private final int[] a; private final int lo, hi;
    SumTask(int[] a, int lo, int hi) { this.a = a; this.lo = lo; this.hi = hi; }
    @Override protected Long compute() {
        if (hi - lo <= 10_000) { long s = 0; for (int i = lo; i < hi; i++) s += a[i]; return s; }
        int mid = (lo + hi) >>> 1;
        SumTask left = new SumTask(a, lo, mid);
        left.fork();                                        // run asynchronously
        long right = new SumTask(a, mid, hi).compute();     // compute the other half here
        return right + left.join();
    }
}
long total = ForkJoinPool.commonPool().invoke(new SumTask(arr, 0, arr.length));
```

---

## 8. Spring Boot Perspective
* `@EnableAsync` + `@Async` methods run on Boot's auto-configured `ThreadPoolTaskExecutor` (`spring.task.execution.pool.core-size`, `max-size`, `queue-capacity`, `thread-name-prefix`). Default queue capacity is unbounded — set it. With `spring.threads.virtual.enabled=true`, Boot uses a virtual-thread executor instead.
* `@Async` methods returning `void` lose exceptions unless you configure an `AsyncUncaughtExceptionHandler`; return `CompletableFuture<T>` to let callers observe results and failures.
* `@Async` on a method called from the same class does nothing — the call bypasses the proxy (self-invocation, Part 66).
* Tomcat's request pool: `server.tomcat.threads.max` (200 default), `accept-count` (the queue).

---

## 9. Interview Notes (Q&A)

**Q1: Why use a thread pool?** Reuse threads (avoid creation cost), bound resource usage, queue excess work, and manage lifecycle and monitoring centrally.

**Q2: Explain `ThreadPoolExecutor`'s parameters and what happens when a task is submitted.** Core size, max size, keep-alive, work queue, thread factory, rejection handler. New thread if below core → else enqueue → if queue full and below max, new thread → else reject.

**Q3: Why can `newFixedThreadPool` cause OOM?** Its `LinkedBlockingQueue` is unbounded; if tasks arrive faster than they're processed, the queue grows without limit.

**Q4: Why can `newCachedThreadPool` crash a server?** Max threads is effectively unlimited; under load it creates a thread per task until the OS refuses.

**Q5: `execute` vs `submit`?** `execute` returns nothing and lets exceptions reach the uncaught handler; `submit` returns a `Future` that captures exceptions — lost unless you call `get()`.

**Q6: `shutdown` vs `shutdownNow`?** Graceful (finish queued work) vs interrupt running tasks and return queued ones.

**Q7: How do you size a pool?** CPU-bound ≈ cores; I/O-bound ≈ cores × (1 + wait/compute), constrained by downstream capacity; validate with load tests.

**Q8: What is `CallerRunsPolicy`?** On saturation the submitting thread runs the task itself, slowing producers (backpressure) instead of dropping tasks.

**Q9: `scheduleAtFixedRate` vs `scheduleWithFixedDelay`?** Rate measures from start to start; delay from the end of one run to the start of the next. An exception cancels future runs in both.

**Q10: What is work stealing?** Idle `ForkJoinPool` workers take tasks from the tail of busy workers' deques.

---

## 10. Quick Revision Summary
- `ExecutorService`: `execute` (no result), `submit` → `Future` (exceptions captured), `invokeAll`/`invokeAny`, `close()` (19+).
- `ThreadPoolExecutor`: core → queue → max → reject. Unbounded queue ⇒ max ignored.
- Factories hide unbounded queues/threads; build explicit pools with bounded queues and named threads in servers.
- Rejection: Abort (default), CallerRuns (backpressure), Discard, DiscardOldest.
- Sizing: CPU ≈ cores; I/O ≈ cores × (1 + W/C); limited by downstream; bulkheads.
- Shutdown: `shutdown` → `awaitTermination` → `shutdownNow`.
- Scheduled: fixed rate vs fixed delay; catch exceptions in periodic tasks.
- ForkJoin: work stealing; common pool → no blocking I/O.

## 11. References
- `java.util.concurrent.ThreadPoolExecutor` Javadoc (the "Queuing" and "Rejected tasks" sections)
- *Java Concurrency in Practice*, Ch. 6 and 8
- Spring Boot reference: Task Execution and Scheduling
