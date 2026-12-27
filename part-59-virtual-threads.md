# Part 59 — Virtual Threads & Structured Concurrency

> **Prerequisites:** Parts 48 (Threads), 52 (ThreadLocal/ScopedValue), 56 (Executors), 57 (CompletableFuture).

---

## Overview

For 25 years each Java thread was an OS thread: ~1 MB of reserved stack, expensive to create and switch. A server that blocks on I/O per request could therefore handle only a few hundred to a few thousand concurrent requests — so we pooled threads carefully, or rewrote code in reactive style (WebFlux, callbacks) to avoid blocking. **Virtual threads** (JEP 444, final in **Java 21**) are lightweight threads managed by the JVM: you can have **millions**, and blocking one is cheap. You keep writing simple, blocking, thread-per-request code and still get the scalability of asynchronous code. This chapter explains how they work, the pinning story (largely fixed in JDK 24), what changes in practice, how to use them in Spring Boot, and the related **structured concurrency** API.

## Learning Objectives
1. Explain virtual vs platform threads: mounting, carriers, continuations.
2. Create virtual threads and use the virtual-thread-per-task executor.
3. Explain pinning, what JDK 24 (JEP 491) changed, and what still pins.
4. Know the practical rules: don't pool them, limit concurrency with semaphores, be careful with ThreadLocals, CPU-bound work gains nothing.
5. Enable them in Spring Boot and understand the trade-offs vs reactive.
6. Use `StructuredTaskScope` (preview) and `ScopedValue` with them.

---

## 1. How Virtual Threads Work

* A **virtual thread** is a `java.lang.Thread` whose stack lives on the **heap** as a *continuation*, starting at a few hundred bytes and growing as needed.
* The JVM runs virtual threads on a small pool of platform **carrier threads** (a `ForkJoinPool`, parallelism = number of cores by default, tunable with `-Djdk.virtualThreadScheduler.parallelism`).
* When a virtual thread performs a **blocking operation** supported by the JDK (socket I/O, `Thread.sleep`, `BlockingQueue.take`, `ReentrantLock.lock`, `Future.get`, and on JDK 24+ `synchronized`/`Object.wait`), it **unmounts**: its stack frames are saved to the heap, and the carrier is free to run another virtual thread. When the operation can proceed, the virtual thread is **remounted** on some carrier.
* The JDK's networking and concurrency code was rewritten so blocking calls park the virtual thread instead of the OS thread. File I/O, which has no portable non-blocking OS API, temporarily compensates by adding a carrier thread.

```
Platform threads: 1 Java thread = 1 OS thread (≈1 MB stack, ~1 µs+ to create, kernel scheduling)
Virtual threads : N Java threads → M carrier OS threads (N ≫ M), user-mode scheduling, cheap to create
```

### What they improve — and what they don't
* They improve **throughput** for workloads with **many concurrent tasks that mostly wait** (HTTP calls, DB queries, message I/O) — the classic request-per-thread server.
* They do **not** make any single request faster, and they give **no benefit for CPU-bound work** (there are still only N cores).
* Little's law: concurrency = throughput × latency. If each request waits 100 ms on I/O, handling 10,000 req/s needs 1,000 concurrent requests — easy with virtual threads, hard with a 200-thread pool.

> **Run it yourself: waiting tasks, two kinds of threads.** Each task just sleeps for 500 ms, standing in for a database or HTTP call:
>
> ```java
> import java.util.concurrent.*;
>
> public class Vt {
>     static long run(ExecutorService exec, int tasks) throws Exception {
>         long t0 = System.nanoTime();
>         try (exec) {                                         // close() waits for all tasks
>             for (int i = 0; i < tasks; i++) {
>                 exec.submit(() -> { Thread.sleep(500); return null; });   // "waiting for a DB / HTTP call"
>             }
>         }
>         return (System.nanoTime() - t0) / 1_000_000;
>     }
>
>     public static void main(String[] args) throws Exception {
>         System.out.println("1,000 tasks, 100 platform threads: " + run(Executors.newFixedThreadPool(100), 1_000) + " ms");
>         System.out.println("1,000 tasks, virtual threads:      " + run(Executors.newVirtualThreadPerTaskExecutor(), 1_000) + " ms");
>         System.out.println("100,000 tasks, virtual threads:    " + run(Executors.newVirtualThreadPerTaskExecutor(), 100_000) + " ms");
>     }
> }
> ```
>
> ```text
> 1,000 tasks, 100 platform threads: 5022 ms
> 1,000 tasks, virtual threads:      528 ms
> 100,000 tasks, virtual threads:    763 ms
> ```
>
> With 100 platform threads, the tasks ran in 10 waves of 100 (10 × 500 ms ≈ 5 s). With virtual threads, all 1,000 waited at the same time, and even **100,000** concurrent waits finished in under a second on a laptop. Each individual task still took 500 ms; virtual threads raised **throughput**, not the speed of one task. Replace `sleep` with a CPU-heavy loop, and the advantage disappears, as described above.


---

## 2. Creating Virtual Threads

```java
Thread vt = Thread.ofVirtual().name("worker-", 0).start(() -> handle());
Thread.startVirtualThread(() -> handle());

try (ExecutorService exec = Executors.newVirtualThreadPerTaskExecutor()) {
    List<Future<String>> results = new ArrayList<>();
    for (int i = 0; i < 10_000; i++) {
        int id = i;
        results.add(exec.submit(() -> httpClient.fetch(id)));   // 10,000 concurrent blocking calls — fine
    }
    for (Future<String> f : results) process(f.get());
}   // close() waits for all tasks

ThreadFactory factory = Thread.ofVirtual().name("vt-", 0).factory();
```
Properties: always **daemon**, priority always `NORM_PRIORITY`, `vt.isVirtual() == true`, no `ThreadGroup` semantics. `Thread.currentThread()` works as usual.

---

## 3. Pinning

A virtual thread is **pinned** when it can't unmount while blocked — it then holds its carrier, reducing the effective parallelism (with all carriers pinned, other virtual threads can't run).

**JDK 21–23:** a virtual thread was pinned when blocking **inside a `synchronized` block/method** (or in `Object.wait()`), and when blocking inside **native code / foreign functions**. The advice then was "replace `synchronized` around blocking I/O with `ReentrantLock`".

**JDK 24+ (JEP 491):** the JVM's monitor implementation was reworked so virtual threads can acquire, hold and release monitors and `wait()` **without pinning**. `synchronized` is fine again. Remaining pinning cases:
* blocking inside **native methods** or foreign (FFM) calls that call back into Java,
* a few rare JVM-internal cases (e.g., class initialization waiting in a static initializer — an issue only if class init blocks on I/O).

Diagnosing:
* JDK Flight Recorder event **`jdk.VirtualThreadPinned`** (enabled by default, 20 ms threshold) — the recommended tool.
* The old `-Djdk.tracePinnedThreads` system property was **removed in JDK 24**.
* `jcmd <pid> Thread.dump_to_file -format=json file.json` dumps virtual threads too (regular `jstack` shows only platform threads).

If you're on Java 21 LTS (common in companies), pinning by `synchronized` still applies — check libraries (older JDBC drivers and connection pools used `synchronized` around I/O; many have been updated). Java 25 LTS includes the fix.

---

## 4. Practical Rules

1. **Don't pool virtual threads.** They're cheap to create; create one per task (`newVirtualThreadPerTaskExecutor`). Pooling defeats their purpose.
2. **Limit concurrency to scarce resources with a `Semaphore`,** not with a thread-pool size. With virtual threads, 10,000 requests can hit your DB at once — the **connection pool** (HikariCP's `maximumPoolSize`) or a semaphore becomes the limiter.
```java
private final Semaphore partnerApi = new Semaphore(50);
String callPartner() throws InterruptedException {
    partnerApi.acquire();
    try { return client.call(); } finally { partnerApi.release(); }
}
```
3. **Be careful with `ThreadLocal`s.** Each virtual thread has its own copies; with a million threads, a ThreadLocal cache of a large object means a million objects. Per-thread caching (e.g., of `SimpleDateFormat`) is pointless. Use `ScopedValue` (final in JDK 25) for context passing (Part 52).
4. **CPU-heavy work** gains nothing; keep it on a bounded platform pool (or parallel streams) sized to cores.
5. **Timeouts still matter.** Cheap waiting doesn't make infinite waiting OK.
6. **Long-running loops with no blocking** monopolize a carrier (there's no time-slicing preemption); this is rarely a problem for typical request handling.
7. Observe with JFR events (`jdk.VirtualThreadStart/End/Pinned/SubmitFailed`) and JSON thread dumps.

---

## 5. Spring Boot

```properties
spring.threads.virtual.enabled=true     # Spring Boot 3.2+ on Java 21+
```
With this setting Boot configures:
* Tomcat/Jetty to handle **each request on a virtual thread**,
* the `@Async` `TaskExecutor` and the task scheduler to use virtual threads,
* messaging listeners (Kafka, RabbitMQ) and others where supported.

Considerations:
* Your blocking code (JDBC, `RestClient`, JPA) stays as is and scales to far more concurrent requests.
* The **DB connection pool** becomes the effective limit; size it deliberately and set timeouts (`connectionTimeout`).
* Virtual threads are daemon threads: a Boot app whose only non-daemon threads were pool threads may exit unexpectedly when nothing else keeps it alive (e.g., a pure scheduled-task app) — set `spring.main.keep-alive=true`.
* **Virtual threads vs WebFlux/reactive:** virtual threads give similar scalability for I/O-bound services with a much simpler programming model (plain stack traces, debuggers, ThreadLocal-based frameworks keep working). Reactive still offers streaming/backpressure operators and is entrenched in some stacks. For new imperative Spring MVC services on Java 21+, virtual threads are the default recommendation for I/O-heavy workloads.

---

## 6. Structured Concurrency (Preview)

`StructuredTaskScope` treats a group of concurrent subtasks as **one unit of work**: subtasks are forked inside a scope, the scope waits for them, failures propagate and cancel siblings, and **no subtask outlives the scope** (no leaked threads). It's been in preview since JDK 21 and was **redesigned in JDK 25** (JEP 505, fifth preview), so the API below requires `--enable-preview` and may still change.

```java
// JDK 25 API (preview)
Response handle(long userId) throws InterruptedException {
    try (var scope = StructuredTaskScope.open()) {                     // default: fail if any subtask fails
        Subtask<User> user = scope.fork(() -> userService.find(userId));
        Subtask<List<Order>> orders = scope.fork(() -> orderService.forUser(userId));

        scope.join();                                    // waits for both; throws if one failed (the other is cancelled)
        return new Response(user.get(), orders.get());
    }
}

// Other policies via Joiners, e.g. first successful result:
try (var scope = StructuredTaskScope.open(Joiner.<String>anySuccessfulResultOrThrow())) {
    scope.fork(() -> mirrorA.fetch());
    scope.fork(() -> mirrorB.fetch());
    return scope.join();
}
```
Compared with `CompletableFuture.allOf`: failure of one subtask **cancels** (interrupts) the others immediately, the scope's lifetime is lexically bounded, thread dumps show the parent–child relationship, and **`ScopedValue` bindings are inherited** by forked subtasks. Each subtask runs in its own virtual thread by default.

On Java 21–24 LTS without previews, use `newVirtualThreadPerTaskExecutor()` in try-with-resources or `CompletableFuture` for fan-out.

---

## 7. Interview Notes (Q&A)

**Q1: What is a virtual thread?** A lightweight `Thread` implemented by the JVM: its stack is stored on the heap, and it's scheduled onto a small pool of carrier (platform) threads, unmounting when it blocks.

**Q2: How do virtual threads differ from platform threads?** Platform threads map 1:1 to OS threads (expensive, limited to thousands); virtual threads are cheap (millions), scheduled by the JVM, always daemon.

**Q3: Do virtual threads make code faster?** No — they increase throughput for I/O-bound concurrent workloads by letting many tasks wait cheaply. CPU-bound work doesn't benefit.

**Q4: What is pinning? Is it still a problem?** A blocked virtual thread that can't unmount, holding its carrier. Up to JDK 23, `synchronized` blocks caused it; JDK 24 (JEP 491) fixed that. Native/foreign calls can still pin. Detect with the JFR `jdk.VirtualThreadPinned` event.

**Q5: Should you pool virtual threads?** No. Create one per task; use semaphores or resource pools to limit concurrency.

**Q6: What's the problem with ThreadLocals and virtual threads?** Memory: one copy per virtual thread, potentially millions; caching per thread no longer makes sense. Prefer `ScopedValue`.

**Q7: How do you enable virtual threads in Spring Boot?** `spring.threads.virtual.enabled=true` (Boot 3.2+, Java 21+).

**Q8: What is structured concurrency?** Treating related concurrent subtasks as a single unit whose lifetime is bounded by a scope, with automatic cancellation on failure and no leaked threads (`StructuredTaskScope`, preview).

**Q9: Virtual threads vs reactive programming?** Similar I/O scalability; virtual threads keep the simple blocking style, readable stack traces and ThreadLocal-based frameworks; reactive adds streaming operators and backpressure but is harder to write and debug.

---

## 8. Quick Revision Summary
- Virtual threads: heap-stored continuations on carrier threads; unmount on blocking; millions possible; daemon.
- Create: `Thread.ofVirtual()`, `startVirtualThread`, `newVirtualThreadPerTaskExecutor()`.
- Pinning: `synchronized` fixed in JDK 24 (JEP 491); native calls still pin; JFR `jdk.VirtualThreadPinned`; `tracePinnedThreads` removed.
- Rules: don't pool; limit with semaphores/connection pools; avoid heavy ThreadLocals; no gain for CPU work.
- Spring Boot: `spring.threads.virtual.enabled=true`; watch DB pool sizing; `spring.main.keep-alive`.
- Structured concurrency (preview, redesigned in JDK 25) + `ScopedValue` (final in JDK 25).

## 9. References
- JEP 444 (Virtual Threads), JEP 491 (Synchronize Virtual Threads without Pinning), JEP 505 (Structured Concurrency, Fifth Preview), JEP 506 (Scoped Values)
- Oracle: "Virtual Threads" guide (Java Core Libraries documentation)
- Spring Boot reference: Virtual threads
