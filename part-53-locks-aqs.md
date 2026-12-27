# Part 53 — Explicit Locks: `ReentrantLock`, `ReadWriteLock`, `StampedLock`, AQS

> **Prerequisites:** Parts 49 (`synchronized`), 50 (JMM), 51 (Conditions).

---

## Overview

`java.util.concurrent.locks` provides locks with capabilities `synchronized` lacks: **try-lock with timeout**, **interruptible** waiting, **fairness**, multiple **conditions** per lock, and **read/write** separation. They're built on one framework, the **AbstractQueuedSynchronizer (AQS)**, which also underlies `Semaphore`, `CountDownLatch` and the thread-pool workers. This chapter covers each lock, when to choose it over `synchronized`, and how AQS works.

## Learning Objectives
1. Use `ReentrantLock` with the `lock`/`try`/`finally unlock` idiom.
2. Use `tryLock`, `lockInterruptibly`, fairness and `Condition`s.
3. Use `ReentrantReadWriteLock` and know its rules (no upgrade, downgrade allowed).
4. Use `StampedLock`'s optimistic reads.
5. Explain how AQS queues and parks threads.
6. Choose between `synchronized` and explicit locks.

---

## 1. `ReentrantLock`

```java
private final ReentrantLock lock = new ReentrantLock();
private long balance;

public void deposit(long amount) {
    lock.lock();
    try {
        balance += amount;
    } finally {
        lock.unlock();       // ALWAYS in finally — an exception would otherwise leave it locked forever
    }
}
```
* Same semantics as `synchronized`: mutual exclusion, reentrancy (hold count), and visibility (unlock happens-before the next lock).
* Must be unlocked by the thread that locked it (`IllegalMonitorStateException` otherwise), as many times as it was locked.
* Don't put `lock()` inside the `try` — if `lock()` itself failed, `finally` would call `unlock()` on a lock you don't hold.

### Capabilities beyond `synchronized`
```java
// 1. Non-blocking attempt
if (lock.tryLock()) {
    try { work(); } finally { lock.unlock(); }
} else {
    fallback();                                  // didn't get it — do something else
}

// 2. Timed attempt — avoids deadlock by backing off
if (lock.tryLock(500, TimeUnit.MILLISECONDS)) { try { ... } finally { lock.unlock(); } }

// 3. Interruptible waiting — can be cancelled while waiting for the lock
lock.lockInterruptibly();
try { ... } finally { lock.unlock(); }

// 4. Fairness
ReentrantLock fair = new ReentrantLock(true);   // longest-waiting thread acquires next

// 5. Introspection
lock.isLocked(); lock.isHeldByCurrentThread(); lock.getHoldCount(); lock.getQueueLength();
```

> **Run it yourself: tryLock in action.** One thread holds the lock for 300 ms while `main` tries two ways to get it:
>
> ```java
> ReentrantLock lock = new ReentrantLock();
> Thread holder = new Thread(() -> {
>     lock.lock();
>     try { Thread.sleep(300); } catch (InterruptedException e) { }
>     finally { lock.unlock(); }
> });
> holder.start();
> Thread.sleep(50);                                        // let holder take the lock
>
> System.out.println("tryLock(): " + lock.tryLock());      // busy -> false immediately
> long t0 = System.nanoTime();
> boolean got = lock.tryLock(1, TimeUnit.SECONDS);         // waits until holder releases
> System.out.printf("tryLock(1s): %b after ~%d ms%n", got, (System.nanoTime() - t0) / 1_000_000);
> if (got) {
>     try { System.out.println("held by me: " + lock.isHeldByCurrentThread()); }
>     finally { lock.unlock(); }
> }
> ```
>
> ```text
> tryLock(): false
> tryLock(1s): true after ~250 ms
> held by me: true
> ```
>
> `synchronized` can only wait, forever. `tryLock` lets your code *decide* what to do when a lock is busy, which is how the transfer example above escapes the deadlock from Part 49.


**Deadlock-free transfer with `tryLock`:**
```java
boolean transfer(Account from, Account to, long amt) throws InterruptedException {
    long deadline = System.nanoTime() + TimeUnit.SECONDS.toNanos(1);
    while (System.nanoTime() < deadline) {
        if (from.lock.tryLock()) {
            try {
                if (to.lock.tryLock()) {
                    try { from.debit(amt); to.credit(amt); return true; }
                    finally { to.lock.unlock(); }
                }
            } finally { from.lock.unlock(); }
        }
        Thread.sleep(ThreadLocalRandom.current().nextInt(1, 10));   // random backoff avoids livelock
    }
    return false;
}
```

### Fair vs non-fair
* **Non-fair (default):** a thread arriving just as the lock is released may "barge" ahead of queued threads. Much higher throughput (the lock is handed over without waking and switching to a parked thread).
* **Fair:** FIFO handoff; prevents starvation but is significantly slower under contention. Note `tryLock()` (no timeout) barges even on a fair lock.

### Conditions
A lock can have several `Condition`s — separate wait sets (Part 51 §3):
```java
Condition notEmpty = lock.newCondition();
lock.lock();
try {
    while (queue.isEmpty()) notEmpty.await();     // releases the lock while waiting
    ...
} finally { lock.unlock(); }
// elsewhere, holding the lock: notEmpty.signal();
```
`await` also has timed variants (`await(time, unit)`, `awaitNanos`) and `awaitUninterruptibly()`.

---

## 2. `synchronized` vs `ReentrantLock`

| | `synchronized` | `ReentrantLock` |
|---|---|---|
| Syntax | Block-structured, automatic release | Manual `unlock()` in `finally` |
| Try / timed / interruptible acquire | No | Yes |
| Fairness option | No | Yes |
| Conditions | One wait set per monitor | Many `Condition`s |
| Lock across methods (lock in one, unlock in another) | No | Possible (rarely wise) |
| Diagnostics | Thread dumps show monitors | Thread dumps show `ownable synchronizers` (with `-l`) |
| Performance | Comparable; uncontended locking is cheap for both |
| Virtual threads | Fine on JDK 24+ (no pinning, JEP 491) | Fine |

**Default to `synchronized`** for simple critical sections (less error-prone). Use `ReentrantLock` when you need its extra features.

---

## 3. `ReentrantReadWriteLock`

Many readers or one writer:
```java
public class PriceCache {
    private final ReadWriteLock rw = new ReentrantReadWriteLock();
    private final Map<String, BigDecimal> prices = new HashMap<>();

    public BigDecimal get(String sku) {
        rw.readLock().lock();                  // many threads can hold the read lock together
        try { return prices.get(sku); }
        finally { rw.readLock().unlock(); }
    }

    public void put(String sku, BigDecimal p) {
        rw.writeLock().lock();                 // exclusive: waits for all readers to leave
        try { prices.put(sku, p); }
        finally { rw.writeLock().unlock(); }
    }
}
```

Rules:
* Read lock: shared. Write lock: exclusive (no readers, no other writers).
* Both are reentrant; a writer can also acquire the read lock.
* **No upgrade:** a thread holding the read lock that calls `writeLock().lock()` **deadlocks itself** (the write lock waits for all readers, including itself). Release the read lock first, then acquire the write lock and **re-check** the state.
* **Downgrade is allowed:** acquire write → acquire read → release write.
```java
rw.writeLock().lock();
try {
    if (!cacheValid) { reload(); cacheValid = true; }
    rw.readLock().lock();                  // downgrade: take read before releasing write
} finally { rw.writeLock().unlock(); }
try { use(data); } finally { rw.readLock().unlock(); }
```
* **Writer starvation:** in **non-fair** mode, a steady stream of readers *can* delay a writer. The implementation mitigates this heuristically — a new reader blocks if the thread at the head of the wait queue is a writer — but doesn't guarantee writer progress. Fair mode gives FIFO ordering, at a throughput cost.

When it pays off: read-heavy data where reads take noticeable time. For short reads (a map lookup) its bookkeeping often costs more than a plain lock; a `ConcurrentHashMap` or an immutable snapshot in a `volatile` field (copy-on-write) is usually simpler and faster.

---

## 4. `StampedLock` (Java 8)

A non-reentrant lock with three modes: write, read, and **optimistic read** (no locking at all, validated afterwards):
```java
public class Point {
    private final StampedLock sl = new StampedLock();
    private double x, y;

    public void move(double dx, double dy) {
        long stamp = sl.writeLock();
        try { x += dx; y += dy; }
        finally { sl.unlockWrite(stamp); }
    }

    public double distanceFromOrigin() {
        long stamp = sl.tryOptimisticRead();     // no blocking, no writes to shared memory
        double cx = x, cy = y;                   // read into locals
        if (!sl.validate(stamp)) {               // a write happened in between → retry under a real read lock
            stamp = sl.readLock();
            try { cx = x; cy = y; }
            finally { sl.unlockRead(stamp); }
        }
        return Math.hypot(cx, cy);
    }
}
```
* Optimistic reads scale extremely well for read-mostly data: readers don't contend at all.
* Caveats: **not reentrant** (re-locking deadlocks), no `Condition`s, data read optimistically may be inconsistent until validated (never act on it before `validate`), and more complex to use correctly. Use only for measured hot spots.

---

## 5. AbstractQueuedSynchronizer (AQS)

Most `java.util.concurrent` synchronizers are built on AQS:

* An **`int state`** field, updated with CAS — its meaning is defined by the subclass:
  * `ReentrantLock`: 0 = free, n = hold count; plus the owner thread.
  * `Semaphore`: number of available permits.
  * `CountDownLatch`: remaining count.
  * `ReentrantReadWriteLock`: high 16 bits = read holds, low 16 bits = write holds.
* A **FIFO wait queue** (a variant of the CLH queue) of nodes representing waiting threads.
* Acquire: try a CAS on `state` (`tryAcquire`/`tryAcquireShared`); on failure, enqueue a node and **park** the thread (`LockSupport.park`) — the thread shows as WAITING.
* Release: update `state` (`tryRelease`) and **unpark** the successor in the queue.
* Supports exclusive and shared modes, interruption, timeouts, and `ConditionObject` (each condition has its own queue; `signal` moves a node to the main queue).

Writing your own AQS-based synchronizer is rare; knowing that "locks = CAS on a state + a queue of parked threads" explains their behaviour and thread-dump output.

---

## 6. Interview Notes (Q&A)

**Q1: Why use `ReentrantLock` over `synchronized`?** For `tryLock` (with timeout), interruptible acquisition, fairness, multiple conditions. Otherwise `synchronized` is simpler.

**Q2: Why must `unlock()` be in `finally`?** If the critical section throws, the lock would never be released and every other thread would block forever.

**Q3: What does "reentrant" mean?** The owning thread can acquire the lock again; a hold count tracks it, and it must unlock as many times.

**Q4: Fair vs non-fair lock?** Fair: FIFO, no starvation, lower throughput. Non-fair: allows barging, higher throughput (default).

**Q5: Can you upgrade a read lock to a write lock in `ReentrantReadWriteLock`?** No — it deadlocks. Release the read lock, acquire the write lock, re-check. Downgrading (write → read) is allowed.

**Q6: Can readers starve writers?** In non-fair mode a heavy read load can delay writers (mitigated, not prevented); fair mode prevents it.

**Q7: What's special about `StampedLock`?** Optimistic reads that take no lock and are validated afterwards; not reentrant; no conditions.

**Q8: What is AQS?** The framework behind most j.u.c. synchronizers: an atomic `state` integer plus a FIFO queue of parked threads, with acquire/release hooks.

**Q9: How would you avoid deadlock when locking two accounts?** Consistent lock ordering, or `tryLock` with timeout and backoff.

---

## 7. Quick Revision Summary
- `ReentrantLock`: `lock(); try { } finally { unlock(); }`; `tryLock`, timed, interruptible, fair, `Condition`s.
- Default to `synchronized`; use explicit locks for their extra features.
- `ReentrantReadWriteLock`: shared reads, exclusive writes; no upgrade; downgrade OK; writer delay possible in non-fair mode.
- `StampedLock`: optimistic reads + validate; non-reentrant.
- AQS: CAS on `state` + CLH-style queue + park/unpark.

## 8. References
- `java.util.concurrent.locks` package Javadoc
- Doug Lea, "The java.util.concurrent Synchronizer Framework" (2004)
- *Java Concurrency in Practice*, Ch. 13–14
