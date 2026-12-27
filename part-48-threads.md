# Part 48 — Threads: Creation, Lifecycle, Interruption, Daemons

> **Prerequisites:** Parts 22 (Interfaces), 32 (Lambdas).

---

## Overview

A **thread** is an independent path of execution inside a process. Every Spring Boot request is handled on a thread; schedulers, message consumers, connection pools and the garbage collector all run on threads. This chapter covers the fundamentals that every later concurrency chapter builds on: processes vs threads, how to create and start threads, the six thread states, `join`, `sleep`, **interruption** (the cooperative cancellation mechanism), daemon threads, priorities, uncaught exceptions and thread naming. Synchronization begins in Part 49.

## Learning Objectives
1. Distinguish processes, threads, concurrency and parallelism.
2. Create threads with `Runnable`, `Thread` subclasses, lambdas, the `Thread.Builder` API, and know why executors are preferred.
3. Explain `start()` vs `run()`.
4. Name the six `Thread.State`s and what moves a thread between them, including WAITING vs BLOCKED.
5. Use `join`, `sleep` and interruption correctly.
6. Explain daemon threads, priorities and uncaught-exception handling.

---

## 1. Processes, Threads, Concurrency, Parallelism

| | Process | Thread |
|---|---|---|
| Memory | Own address space | Shares the process's heap, code, open files; **own stack** and program counter |
| Creation / switch cost | High | Lower (platform threads still cost ~1 MB reserved stack + an OS thread) |
| Communication | IPC (sockets, pipes) | Shared memory — fast, but needs synchronization |
| Failure isolation | One crashing doesn't affect others | An uncaught exception ends **only that thread**; the JVM continues (a JVM-level crash, e.g. a native fault, kills all) |

* **Concurrency:** dealing with many tasks at once — their executions overlap in time (possibly interleaved on one core).
* **Parallelism:** literally executing at the same instant on multiple cores.

Why threads in a backend: **throughput** (serve many requests while some wait on I/O) and **responsiveness** (do slow work in the background). Each Java *platform thread* maps 1:1 to an OS thread; *virtual threads* (Part 59) are lightweight threads scheduled by the JVM.

---

## 2. Creating Threads

```java
// 1. Runnable (preferred: separates the task from the thread)
Runnable task = () -> System.out.println("Running in " + Thread.currentThread().getName());
Thread t1 = new Thread(task, "worker-1");
t1.start();

// 2. Subclass Thread (avoid: uses up your single inheritance, mixes task and mechanism)
class Worker extends Thread {
    @Override public void run() { System.out.println("worker"); }
}
new Worker().start();

// 3. Thread.Builder API (Java 21)
Thread t2 = Thread.ofPlatform().name("io-", 0).daemon(false).start(task);
Thread t3 = Thread.ofVirtual().name("vt-", 0).start(task);      // virtual thread
Thread t4 = Thread.startVirtualThread(task);

// 4. Callable — a task that returns a value or throws; run it via an executor (Part 56)
Callable<Integer> compute = () -> 6 * 7;
try (ExecutorService ex = Executors.newVirtualThreadPerTaskExecutor()) {
    Future<Integer> f = ex.submit(compute);
    System.out.println(f.get());     // 42
}
```

In application code you rarely create `Thread`s directly: use an **`ExecutorService`** (thread pools, Part 56), virtual threads, `CompletableFuture` (Part 57), or Spring's `@Async`/`TaskExecutor`. Raw threads are for learning and for low-level infrastructure.

### `start()` vs `run()`
```java
Thread t = new Thread(() -> System.out.println(Thread.currentThread().getName()), "worker");
t.run();     // prints "main" — just a normal method call on the current thread
t.start();   // prints "worker" — creates a new thread that calls run()
t.start();   // IllegalThreadStateException — a thread can be started only once
```

> **Try it yourself: two threads at once.**
>
> ```java
> public class Two {
>     public static void main(String[] args) throws InterruptedException {
>         Runnable count = () -> {
>             String me = Thread.currentThread().getName();
>             for (int i = 1; i <= 3; i++) {
>                 System.out.println(me + " says " + i);
>                 try { Thread.sleep(10); } catch (InterruptedException e) { return; }
>             }
>         };
>         Thread a = new Thread(count, "A");
>         Thread b = new Thread(count, "B");
>         a.start();
>         b.start();
>         a.join();                       // main waits for A...
>         b.join();                       // ...and for B
>         System.out.println("main finishes last because it joined both");
>     }
> }
> ```
>
> Two runs of this exact program on JDK 25:
>
> ```text
> Run 1            Run 2
> B says 1         B says 1
> A says 1         A says 1
> B says 2         A says 2
> A says 2         B says 2
> B says 3         A says 3
> A says 3         B says 3
> main finishes…   main finishes…
> ```
>
> The **order changed between runs**, and B even started before A, although `a.start()` ran first. The OS decides which thread runs when. Each thread's own lines stay in order (1, 2, 3), but nothing orders A relative to B. That's the root of every concurrency bug in Parts 49–60. Without the two `join()` calls, "main finishes" could appear before the threads have printed anything.
>
> The `start()` vs `run()` example above also checks out: `t.run()` printed `running in main`, `t.start()` printed `running in worker`, and a second `t.start()` threw `java.lang.IllegalThreadStateException`.


---

## 3. Thread States

`Thread.getState()` returns one of six `Thread.State` values:

| State | Meaning | How a thread gets there |
|---|---|---|
| `NEW` | Created, not started | `new Thread(...)` |
| `RUNNABLE` | Running **or ready to run** (Java doesn't distinguish) — also covers a thread blocked in most native I/O | `start()` |
| `BLOCKED` | Waiting to **acquire a monitor lock** (`synchronized`) held by another thread | Entering a `synchronized` block/method that's locked; re-acquiring the monitor after `wait()` |
| `WAITING` | Waiting indefinitely for another thread's action | `Object.wait()`, `Thread.join()`, `LockSupport.park()` (used by `ReentrantLock`, `CountDownLatch`, `BlockingQueue.take`…) |
| `TIMED_WAITING` | Waiting with a timeout | `Thread.sleep(ms)`, `wait(ms)`, `join(ms)`, `parkNanos`, `tryLock(timeout)` |
| `TERMINATED` | `run()` finished (normally or by exception) | — |

```
NEW ──start()──▶ RUNNABLE ──run() ends──▶ TERMINATED
                  │   ▲
   synchronized   │   │ lock acquired
   (lock busy)    ▼   │
                 BLOCKED
                  │   ▲
 wait()/join()/   ▼   │ notify / unpark / interrupt / timeout
 park()/sleep() WAITING / TIMED_WAITING
```

**BLOCKED vs WAITING** (an interview favourite): BLOCKED is specifically "trying to get a `synchronized` monitor"; WAITING is "parked until someone signals me". A thread waiting for a `ReentrantLock` shows as **WAITING** (it's parked), not BLOCKED. Thread dumps (`jstack`, `jcmd <pid> Thread.print`) show these states and are the first tool for diagnosing hangs and deadlocks.

> **Tested on JDK 25.** With `getState()` added to the program above, thread A showed `NEW` before `start()`, `TIMED_WAITING` while inside `Thread.sleep(10)`, and `TERMINATED` after `join()`. Most of the time a real thread is *waiting* for something, not running.


---

## 4. `sleep`, `join`, `yield`

```java
Thread.sleep(500);                       // TIMED_WAITING for ~500 ms; does NOT release locks it holds
Thread.sleep(Duration.ofMillis(500));    // Java 19

Thread worker = new Thread(this::loadData);
worker.start();
worker.join();                           // wait until worker terminates
worker.join(Duration.ofSeconds(2));      // wait at most 2 s (Java 19 overload); check isAlive() afterwards

Thread.yield();                          // hint that the thread is willing to give up the CPU — rarely useful
Thread.onSpinWait();                     // hint inside busy-wait loops (Java 9)
```
`join` also creates a **happens-before** edge: everything the joined thread wrote is visible to the joining thread afterwards (Part 50).

---

## 5. Interruption — Cooperative Cancellation

Java has no safe way to forcibly kill a thread (`Thread.stop()` was deprecated because it released locks mid-update, leaving objects corrupted; it now throws `UnsupportedOperationException`). Instead, you **request** cancellation with `interrupt()`, and the thread **cooperates**.

```java
Thread t = new Thread(() -> {
    while (!Thread.currentThread().isInterrupted()) {   // 1. poll the flag in loops
        doUnitOfWork();
    }
    cleanup();
});
t.start();
...
t.interrupt();   // sets t's interrupt flag
```

What `interrupt()` does:
* If the target is in `sleep`, `wait`, `join`, `BlockingQueue.take`, `Future.get`, `lockInterruptibly`, … it **wakes up with `InterruptedException`**, and the **flag is cleared**.
* Otherwise it just **sets the flag**; the thread must check `isInterrupted()`.
* Interruptible NIO channels are closed and throw `ClosedByInterruptException`; classic blocking `java.io` socket reads ignore interruption (close the socket instead).

### Handling `InterruptedException` correctly
```java
// WRONG: swallows the cancellation request
try { Thread.sleep(1000); } catch (InterruptedException e) { }

// RIGHT (option 1): propagate it — declare throws InterruptedException
void poll() throws InterruptedException { Thread.sleep(1000); }

// RIGHT (option 2): you can't throw it (e.g., inside Runnable.run) — restore the flag
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();   // re-set the flag so callers/loops can see it
    return;                               // and stop what you were doing
}
```
`Thread.interrupted()` (static) **checks and clears** the current thread's flag; `isInterrupted()` (instance) only checks.

Executors use interruption for cancellation: `future.cancel(true)` and `executor.shutdownNow()` interrupt worker threads. If your tasks swallow interrupts, they can't be cancelled and shutdowns hang.

---

## 6. Daemon Threads

* A **daemon** thread doesn't keep the JVM alive: the JVM exits when only daemon threads remain — **abruptly**, without running their `finally` blocks.
* User (non-daemon) threads keep the JVM running until they finish.
* Set with `t.setDaemon(true)` **before** `start()` (else `IllegalThreadStateException`). A thread inherits the daemon status of its creator.
* Examples: GC threads, JIT compiler threads, `Cleaner` threads, `ForkJoinPool.commonPool` workers. **Virtual threads are always daemon threads.**
* Use daemons for background housekeeping that can safely be abandoned (metrics flushing, cache cleanup). **Never** for work that must complete (writing files, committing transactions) — use non-daemon threads and orderly shutdown instead.

---

## 7. Priorities

`setPriority(1..10)` (`MIN_PRIORITY`, `NORM_PRIORITY = 5`, `MAX_PRIORITY`) is only a **hint** to the OS scheduler; on Linux it's ignored by default. Never rely on priorities for correctness or ordering. Virtual threads always have normal priority.

---

## 8. Names, Uncaught Exceptions, `ThreadGroup`

* **Name your threads** (`new Thread(task, "order-consumer-1")`, `Thread.ofPlatform().name("pool-", 0)`, or a `ThreadFactory` for executors) — thread dumps and logs become readable.
* An exception escaping `run()` terminates that thread; the default handler prints the stack trace to `System.err`. Install handlers:
```java
t.setUncaughtExceptionHandler((th, ex) -> log.error("Thread {} died", th.getName(), ex));
Thread.setDefaultUncaughtExceptionHandler((th, ex) -> log.error("Uncaught in {}", th.getName(), ex));
```
* Exceptions in tasks submitted with `ExecutorService.submit` don't reach these handlers — they're captured in the `Future` and rethrown (wrapped in `ExecutionException`) by `get()`. If nobody calls `get()`, the exception vanishes silently (Part 56).
* `ThreadGroup` is legacy; ignore it.

---

## 9. Spring Boot Perspective
* **Request threads:** embedded Tomcat uses a pool (default max 200 platform threads). With `spring.threads.virtual.enabled=true` (Boot 3.2+, Java 21+), each request runs on a virtual thread instead (Part 59).
* **Background work:** `@Async` methods run on a `TaskExecutor`; `@Scheduled` methods on a scheduler thread pool. Configure pool sizes and thread name prefixes (`spring.task.execution.thread-name-prefix`).
* **Graceful shutdown:** `server.shutdown=graceful` lets in-flight requests finish; executors should be shut down so tasks can complete or be interrupted.
* **Never block forever** without timeouts in request threads (HTTP client calls, `future.get()`), or one slow dependency can exhaust the pool.

---

## 10. Interview Notes (Q&A)

**Q1: Process vs thread?** A process has its own memory space; threads within a process share the heap but have their own stacks — cheaper to create and communicate, but they need synchronization.

**Q2: `Runnable` vs `Thread` subclass vs `Callable`?** `Runnable`: a task with no result (preferred over subclassing). `Thread` subclass: couples task and thread, uses inheritance. `Callable<V>`: returns a value and can throw checked exceptions; used with executors.

**Q3: What happens if you call `run()` instead of `start()`?** The code runs synchronously on the current thread; no new thread is created.

**Q4: Can you start a thread twice?** No — `IllegalThreadStateException`.

**Q5: What are the thread states?** `NEW`, `RUNNABLE`, `BLOCKED`, `WAITING`, `TIMED_WAITING`, `TERMINATED`.

**Q6: BLOCKED vs WAITING?** BLOCKED: waiting to enter a `synchronized` monitor. WAITING: parked until signalled (`wait`, `join`, `park` — including `ReentrantLock` waits).

**Q7: `sleep` vs `wait`?** `sleep` is a static `Thread` method that pauses without releasing locks; `wait` is an `Object` method, must be called while holding that object's monitor, and releases it until notified (Part 51).

**Q8: How do you stop a thread?** Interrupt it and have the thread check `isInterrupted()`/handle `InterruptedException` and exit. `stop()` is unsafe and removed in practice.

**Q9: What should you do when catching `InterruptedException`?** Propagate it, or restore the flag with `Thread.currentThread().interrupt()` and stop the work. Never swallow it.

**Q10: What is a daemon thread?** A background thread that doesn't prevent JVM exit; it's terminated abruptly when only daemons remain.

**Q11: What happens to the JVM if a thread throws an uncaught exception?** Only that thread terminates; the JVM keeps running as long as non-daemon threads remain.

---

## 11. Quick Revision Summary
- Threads share heap, own stacks; concurrency ≠ parallelism.
- Create via `Runnable` + `Thread`, `Thread.ofPlatform/ofVirtual()`, or (preferred) executors.
- `start()` creates a thread; `run()` is a plain call; start once only.
- States: NEW, RUNNABLE, BLOCKED (monitor), WAITING (park/wait/join), TIMED_WAITING, TERMINATED.
- `sleep` keeps locks; `join` waits for termination (happens-before).
- Interruption is cooperative; never swallow `InterruptedException`.
- Daemon threads don't keep the JVM alive; virtual threads are daemons; priorities are hints.
- Name threads; handle uncaught exceptions; executor task exceptions live in the `Future`.

## 12. References
- *Java Concurrency in Practice* (Goetz et al.), Ch. 1, 7 (Cancellation and shutdown)
- `java.lang.Thread`, `Thread.State` Javadoc
- JEP 444 (Virtual threads; `Thread.Builder`)
