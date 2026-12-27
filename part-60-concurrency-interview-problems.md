# Part 60 — Concurrency Interview Problems (Worked Solutions)

> **Prerequisites:** Parts 48–59.

---

## Overview

Concurrency rounds usually ask you to *write* something: a thread-safe class, a producer–consumer, a rate limiter, a cache, ordered printing, or to find the bug in a snippet. This chapter collects the most frequent problems with idiomatic, correct solutions and the follow-up questions interviewers ask. For each one, the expected answer shows (1) the shared state, (2) the invariant, (3) the tool chosen and why.

---

## 1. Thread-Safe Counter — Four Ways


> **How to use this part.** Each section here is an interview problem built from Parts 48–59. A good way to practise: read the problem statement, close the page, write your own solution, then **run it** and compare. A concurrency answer you haven't run is only a guess, because the bugs (lost updates, missed signals, deadlocks) appear only when the threads really interleave.

```java
class SyncCounter   { private long n; synchronized void inc() { n++; } synchronized long get() { return n; } }
class LockCounter   { private final ReentrantLock l = new ReentrantLock(); private long n;
                      void inc() { l.lock(); try { n++; } finally { l.unlock(); } }
                      long get() { l.lock(); try { return n; } finally { l.unlock(); } } }
class AtomicCounter { private final AtomicLong n = new AtomicLong(); void inc() { n.incrementAndGet(); } long get() { return n.get(); } }
class AdderCounter  { private final LongAdder n = new LongAdder(); void inc() { n.increment(); } long get() { return n.sum(); } }
```
Follow-ups: why `volatile long n; n++` is wrong (not atomic); when `LongAdder` wins (high write contention, rare reads); why `get()` must also be synchronized in `SyncCounter` (visibility).

---

## 2. Producer–Consumer

* **Expected answer:** `BlockingQueue` (`put`/`take`) — Part 58 §5.
* **"Without `BlockingQueue`":** `synchronized` + `while` + `wait`/`notifyAll`, or `ReentrantLock` with `notFull`/`notEmpty` conditions — Part 51 §3.
* Follow-ups: bounded vs unbounded (backpressure), multiple producers/consumers (that's why `while` + `notifyAll`), clean shutdown (poison pill / interrupt).

---

## 3. Print Numbers in Order with N Threads

Thread `i` (0-based) prints numbers `n` where `(n - 1) % N == i` — thread 0 prints 1, N+1, 2N+1, … — in sequence up to `max`.
```java
import java.util.concurrent.locks.*;

public class RoundRobinPrinter {
    private final int threads, max;
    private int next = 1;
    private final ReentrantLock lock = new ReentrantLock();
    private final Condition turnChanged = lock.newCondition();

    RoundRobinPrinter(int threads, int max) { this.threads = threads; this.max = max; }

    void run(int id) {
        lock.lock();
        try {
            while (true) {
                while (next <= max && (next - 1) % threads != id) turnChanged.await();
                if (next > max) { turnChanged.signalAll(); return; }
                System.out.println("T" + id + " -> " + next++);
                turnChanged.signalAll();
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        } finally {
            lock.unlock();
        }
    }

    public static void main(String[] args) {
        RoundRobinPrinter p = new RoundRobinPrinter(3, 10);
        for (int i = 0; i < 3; i++) { int id = i; Thread.ofPlatform().start(() -> p.run(id)); }
    }
}
```
Variants: odd/even with two threads (Part 51 §4), "print ABCABC…" (same structure with letters), "foo/bar alternately" (LeetCode 1115 — two semaphores), "zero-even-odd" (LeetCode 1116 — three semaphores).

> **Tested on JDK 25.** The program prints `T0 -> 1`, `T1 -> 2`, `T2 -> 3`, `T0 -> 4`, … through `T0 -> 10`, in order on every run, even though the three threads start in an unpredictable order. Try removing the inner `while` (making it an `if`): sooner or later a thread prints out of turn, which is the "always wait in a loop" rule from Part 51 in action.


---

## 4. Implement a Blocking Bounded Queue

Part 51 §3 (`BoundedBuffer2`). Interviewers check: `while` loops, two conditions, `signal` vs `signalAll`, `unlock` in `finally`, `InterruptedException` propagation.

---

## 5. Rate Limiter (Token Bucket)

"Allow at most `capacity` requests in a burst, refilling `ratePerSecond` tokens per second."
```java
public final class TokenBucket {
    private final long capacity;
    private final double refillPerNano;
    private double tokens;
    private long lastRefill;

    public TokenBucket(long capacity, double ratePerSecond) {
        this.capacity = capacity;
        this.refillPerNano = ratePerSecond / 1_000_000_000.0;
        this.tokens = capacity;
        this.lastRefill = System.nanoTime();
    }

    public synchronized boolean tryAcquire() {
        long now = System.nanoTime();
        tokens = Math.min(capacity, tokens + (now - lastRefill) * refillPerNano);   // lazy refill
        lastRefill = now;
        if (tokens >= 1) { tokens -= 1; return true; }
        return false;
    }
}
```
Discussion points: lazy refill (no background thread), `System.nanoTime` (monotonic) not `currentTimeMillis`, per-user buckets in a `ConcurrentHashMap<String, TokenBucket>` with eviction, sliding-window log/counter alternatives, and for multiple instances a shared store (Redis + Lua script) or the API gateway. Production: Resilience4j `RateLimiter`, Bucket4j. Contrast with `Semaphore` (concurrency limit, not rate).

---

## 6. Thread-Safe LRU Cache

Wrap the `LinkedHashMap` LRU (Part 42) with a lock — **both** `get` and `put` mutate the order, so a read-write lock doesn't help:
```java
public final class ConcurrentLru<K, V> {
    private final Map<K, V> map;
    private final ReentrantLock lock = new ReentrantLock();

    public ConcurrentLru(int capacity) {
        map = new LinkedHashMap<>(16, 0.75f, true) {
            @Override protected boolean removeEldestEntry(Map.Entry<K, V> e) { return size() > capacity; }
        };
    }
    public V get(K k)         { lock.lock(); try { return map.get(k); } finally { lock.unlock(); } }
    public void put(K k, V v) { lock.lock(); try { map.put(k, v); } finally { lock.unlock(); } }
}
```
Follow-ups: contention under load → **lock striping** (N independent LRU segments chosen by `hash(key) % N`, approximate global LRU), or Caffeine (concurrent, buffers access events and applies them in batches). Add TTL by storing an expiry timestamp per entry.

---

## 7. Memoizer: Compute Each Key at Most Once

```java
public final class Memoizer<K, V> {
    private final ConcurrentHashMap<K, CompletableFuture<V>> cache = new ConcurrentHashMap<>();
    private final Function<K, V> compute;

    public Memoizer(Function<K, V> compute) { this.compute = compute; }

    public V get(K key) {
        CompletableFuture<V> f = cache.get(key);
        if (f == null) {
            CompletableFuture<V> mine = new CompletableFuture<>();
            f = cache.putIfAbsent(key, mine);        // atomic: only one thread installs its future
            if (f == null) {                          // we won → compute OUTSIDE any map lock
                f = mine;
                try { mine.complete(compute.apply(key)); }
                catch (Throwable t) {
                    mine.completeExceptionally(t);
                    cache.remove(key, mine);          // don't cache failures; allow a retry
                }
            }
        }
        return f.join();                              // losers wait for the winner's result
    }
}
```
The simpler acceptable answer: `cache.computeIfAbsent(key, compute)` on a `ConcurrentHashMap<K, V>` — correct and computes at most once, but holds the bin lock during computation (blocking other keys in the same bin) and must not recurse into the same map. The future-based version (from JCIP §5.6) keeps slow computations outside the lock and lets concurrent callers wait on the same result.

---

## 8. Deadlock — Write One, Then Fix It

```java
Object a = new Object(), b = new Object();
Thread t1 = new Thread(() -> { synchronized (a) { sleep(50); synchronized (b) { } } });
Thread t2 = new Thread(() -> { synchronized (b) { sleep(50); synchronized (a) { } } });
```
Fixes: consistent lock ordering (Part 49 §4), `tryLock` with timeout (Part 53 §1), a single lock. Detection: `jcmd <pid> Thread.print`.

---

## 9. Run Tasks in Parallel, Wait for All, Collect Results with a Timeout

```java
List<Result> runAll(List<Callable<Result>> tasks) throws InterruptedException {
    try (ExecutorService ex = Executors.newVirtualThreadPerTaskExecutor()) {
        List<Future<Result>> fs = ex.invokeAll(tasks, 5, TimeUnit.SECONDS);   // unfinished tasks get cancelled
        List<Result> out = new ArrayList<>();
        for (Future<Result> f : fs) {
            if (f.state() == Future.State.SUCCESS) out.add(f.resultNow());
            else log.warn("task failed or timed out: {}", f.state());
        }
        return out;
    }
}
```
Alternatives: `CompletableFuture.allOf` + `orTimeout`, `StructuredTaskScope` (preview).

---

## 10. Spot the Bug

| Snippet | Bug | Fix |
|---|---|---|
| `if (map.get(k) == null) map.put(k, v);` on a `ConcurrentHashMap` | Check-then-act race | `putIfAbsent` / `computeIfAbsent` |
| `private boolean stop;` polled in a loop by a worker | Visibility: loop may never end | `volatile` |
| `synchronized (new Object()) { count++; }` | Each thread locks a different object | A shared `private final` lock |
| `synchronized (this.items)` where `items` is reassigned | Threads lock different objects after reassignment | Lock a final object |
| `executor.submit(() -> riskyWork());` and nothing else | Exceptions silently captured in an ignored `Future` | `get()`, `execute`, or try/catch + log inside |
| `catch (InterruptedException e) { }` | Swallowed interrupt — task can't be cancelled | Restore the flag / propagate |
| `Executors.newFixedThreadPool(10)` for a web-facing workload | Unbounded queue → OOM under load | Bounded `ThreadPoolExecutor` |
| Parallel stream calling a REST API | Blocks the common pool | Dedicated executor / virtual threads |
| Lazy singleton without `volatile` in DCL | Partially constructed object visible | `volatile` or holder idiom |
| `SimpleDateFormat` static field shared by threads | Not thread-safe → garbled dates | `DateTimeFormatter` |
| `ThreadLocal` set in a filter, never removed | Data leaks to the next request on that pooled thread | `remove()` in `finally` |
| `@Transactional` method with `synchronized` to prevent double booking | Lock released before commit; useless across instances | DB constraint / `@Version` / `SELECT … FOR UPDATE` |

---

## 11. Conceptual Questions Checklist

Make sure you can answer, in two or three sentences each:
1. Process vs thread; concurrency vs parallelism.
2. Thread states; BLOCKED vs WAITING; `sleep` vs `wait`.
3. What `synchronized` guarantees; reentrancy; what a static synchronized method locks.
4. `volatile` — what it guarantees and doesn't; happens-before rules.
5. Why double-checked locking needs `volatile`.
6. Deadlock conditions, prevention, detection; livelock; starvation.
7. `ReentrantLock` vs `synchronized`; fair locks; `ReadWriteLock` upgrade rule.
8. CAS, ABA, `AtomicLong` vs `LongAdder`.
9. `ConcurrentHashMap` internals (Java 7 vs 8); why no nulls.
10. `ThreadPoolExecutor` admission order; dangers of factory methods; rejection policies; sizing.
11. `CompletableFuture`: `thenApply` vs `thenCompose`, error handling, default executor.
12. `CountDownLatch` vs `CyclicBarrier`; `Semaphore` vs rate limiter.
13. `ThreadLocal` leaks and `ScopedValue`.
14. Virtual threads: how they work, pinning (JDK 24 fix), when they help, Spring Boot setting.
15. Immutability and safe publication.

---

## 12. References
- *Java Concurrency in Practice* — the canonical source for most of these problems (memoizer: §5.6)
- LeetCode Concurrency problem set (1114–1117, 1195, 1226)
