# Part 54 — Atomic Variables & Compare-And-Swap

> **Prerequisites:** Parts 49 (`synchronized`), 50 (JMM & `volatile`).

---

## Overview

`volatile` gives visibility but not atomic `count++`; locks give atomicity but block threads. **Atomic variables** (`AtomicInteger`, `AtomicLong`, `AtomicReference`, …) give **lock-free atomic updates** of a single variable using the CPU's **compare-and-swap (CAS)** instruction. They're the right tool for counters, sequence generators, flags that flip once, and lock-free data structures — and `LongAdder` is the right tool for heavily contended counters such as metrics.

## Learning Objectives
1. Explain CAS and the retry loop.
2. Use `AtomicInteger`/`AtomicLong`/`AtomicBoolean`/`AtomicReference` methods.
3. Explain the ABA problem and `AtomicStampedReference`.
4. Choose between atomics, `LongAdder`, `volatile` and locks.
5. Know the atomic field updaters and `VarHandle` exist.

---

## 1. Compare-And-Swap

CAS is a single atomic CPU instruction (`LOCK CMPXCHG` on x86, `LDXR/STXR` or `CAS` on ARM):
```
CAS(address, expected, newValue):
    atomically:
        if *address == expected: *address = newValue; return true
        else: return false
```
An atomic increment is a **retry loop** around it:
```java
public final int incrementAndGet() {           // conceptually
    while (true) {
        int current = get();
        int next = current + 1;
        if (compareAndSet(current, next)) return next;   // nobody changed it in between → done
        // otherwise another thread won; reload and retry
    }
}
```
(Modern JDKs implement `getAndAdd` with a single hardware fetch-and-add — `LOCK XADD` on x86 — where available.)

Properties:
* **Lock-free:** no thread ever blocks; some thread always makes progress. No deadlocks, no context switches.
* Under **high contention**, many CAS attempts fail and retry, burning CPU and bouncing the cache line between cores — that's where `LongAdder` helps.
* Atomic operations have **volatile memory semantics**: a successful CAS both reads and writes like a volatile, so it creates happens-before edges.

> **Run it yourself: count the retries.** This is the racy counter from Part 49 again, but with the CAS retry loop written out by hand and a second counter recording how often a thread lost the race and had to retry:
>
> ```java
> AtomicInteger counter = new AtomicInteger();
> AtomicInteger casFailures = new AtomicInteger();
> Runnable r = () -> {
>     for (int i = 0; i < 100_000; i++) {
>         while (true) {                                   // the retry loop, written out
>             int current = counter.get();
>             if (counter.compareAndSet(current, current + 1)) break;
>             casFailures.incrementAndGet();               // another thread won; retry
>         }
>     }
> };
> Thread t1 = new Thread(r), t2 = new Thread(r);
> t1.start(); t2.start(); t1.join(); t2.join();
> System.out.println("count = " + counter.get());
> System.out.println("CAS retries = " + casFailures.get());
> ```
>
> ```text
> count = 200000          ← correct every time
> CAS retries = 39864     ← (44391 on the next run; varies)
> ```
>
> Every lost update from Part 49 shows up here as a **retry** instead. No thread ever blocked, and none was lost. In real code you just call `counter.incrementAndGet()`, which contains the same loop.


---

## 2. The Atomic Classes

```java
AtomicInteger counter = new AtomicInteger();
counter.incrementAndGet();          // ++counter → returns new value
counter.getAndIncrement();          // counter++ → returns old value
counter.addAndGet(5);
counter.decrementAndGet();
counter.compareAndSet(10, 0);       // set to 0 only if currently 10; returns success
counter.updateAndGet(x -> x * 2);   // apply function atomically (retry loop inside)
counter.accumulateAndGet(5, Math::max);    // running maximum
counter.get(); counter.set(0); counter.lazySet(0);   // lazySet/setRelease: cheaper, eventually visible

AtomicLong ids = new AtomicLong(1000);
long id = ids.incrementAndGet();

AtomicBoolean started = new AtomicBoolean(false);
if (started.compareAndSet(false, true)) {
    initOnce();                       // exactly one thread gets here
}

AtomicReference<Config> config = new AtomicReference<>(Config.load());
config.set(Config.load());                                   // swap the whole immutable object
config.updateAndGet(c -> c.withTimeout(Duration.ofSeconds(5)));

AtomicIntegerArray hits = new AtomicIntegerArray(10);         // per-element atomic operations
hits.incrementAndGet(3);
```

### Rules for `updateAndGet`/`accumulateAndGet` functions
They may be called **several times** (on CAS failure), so they must be **side-effect free** and fast. Don't log, send emails or mutate other state inside them.

### Atomicity is per variable
```java
AtomicInteger lower = new AtomicInteger(0), upper = new AtomicInteger(10);
// Maintaining lower <= upper across both needs a lock — or put both into one immutable
// object held by a single AtomicReference and CAS the whole object.
record Range(int lower, int upper) { }
AtomicReference<Range> range = new AtomicReference<>(new Range(0, 10));
range.updateAndGet(r -> new Range(r.lower(), Math.max(r.lower(), newUpper)));
```

---

## 3. The ABA Problem

CAS checks that the value **is** what you expected — not that it **hasn't changed**. If it went A → B → A meanwhile, CAS succeeds even though the world changed. This matters for lock-free structures that recycle nodes (e.g., a stack where a popped node is pushed back):
```
T1 reads top = A (A.next = B), then pauses
T2 pops A, pops B, pushes A back       (top = A again, but A.next is now C)
T1: CAS(top, A, B) succeeds → top = B, which was already removed!
```
Fix: version the reference.
```java
AtomicStampedReference<Node> top = new AtomicStampedReference<>(null, 0);
int[] stampHolder = new int[1];
Node current = top.get(stampHolder);
top.compareAndSet(current, current.next, stampHolder[0], stampHolder[0] + 1);  // value AND stamp must match
```
(`AtomicMarkableReference` holds a boolean mark instead of a stamp.) In Java, garbage collection already prevents the classic "freed and reallocated memory" form of ABA, so it mainly matters when you reuse objects or values deliberately — for counters it's irrelevant.

---

## 4. `LongAdder` and `LongAccumulator`

Under heavy contention a single `AtomicLong` becomes a hot spot. `LongAdder` (Java 8) keeps a **base** value plus an array of **cells**; contending threads update different cells (chosen by a per-thread probe), and `sum()` adds them up.
```java
LongAdder requests = new LongAdder();
requests.increment();            // scales across cores
requests.add(5);
long total = requests.sum();     // not an atomic snapshot if updates are concurrent
requests.sumThenReset();

LongAccumulator max = new LongAccumulator(Long::max, Long.MIN_VALUE);
max.accumulate(latencyMs);
max.get();
```
| | `AtomicLong` | `LongAdder` |
|---|---|---|
| Increment under contention | CAS retries on one cache line | Spreads over cells, much faster |
| Read | Exact, cheap `get()` | `sum()` walks cells; not a snapshot |
| `compareAndSet`, get-and-increment | Yes | No |
| Memory | One long | Base + cells (padded to avoid false sharing) |
| Use for | Sequence numbers / IDs, CAS logic | Statistics, metrics, hit counters |

`ConcurrentHashMap<String, LongAdder>` + `computeIfAbsent(k, x -> new LongAdder()).increment()` is the standard concurrent frequency counter. Micrometer counters use the same idea.

**False sharing:** independent variables on the same 64-byte cache line slow each other down when written by different cores. `LongAdder` cells are padded (`@Contended`) to avoid it.

---

## 5. Field Updaters and `VarHandle` (optional)

* `AtomicIntegerFieldUpdater`, `AtomicLongFieldUpdater`, `AtomicReferenceFieldUpdater`: CAS on a `volatile` field of many objects without allocating an `AtomicX` object per instance (used inside JDK classes and libraries to save memory).
* `VarHandle` (Java 9): the modern, general mechanism — CAS, get-and-add and memory-ordering modes (plain/opaque/acquire/release/volatile) on fields and array elements. It replaced most uses of `sun.misc.Unsafe`, whose memory-access methods are deprecated for removal (JEP 471, JDK 23).

---

## 6. Choosing the Tool

| Need | Use |
|---|---|
| A flag set by one thread, read by others | `volatile boolean` |
| Do something exactly once | `AtomicBoolean.compareAndSet(false, true)` |
| Unique IDs / sequence | `AtomicLong.incrementAndGet()` |
| High-throughput counter, read occasionally | `LongAdder` |
| Atomically swap an immutable snapshot | `AtomicReference` (or `volatile` if no CAS needed) |
| Update several variables together | Lock, or one immutable object in an `AtomicReference` |
| Long or blocking critical sections | Lock |

In a multi-instance deployment, an `AtomicLong` ID generator is unique **only within one JVM** — use database sequences/identity columns or UUIDs for global IDs.

---

## 7. Interview Notes (Q&A)

**Q1: What is CAS?** An atomic instruction that sets a memory location to a new value only if it still holds an expected value, returning success or failure; atomic classes use it in retry loops.

**Q2: How does `AtomicInteger.incrementAndGet` work without locks?** It reads the value, computes value + 1 and CASes; on failure it retries (or uses a hardware fetch-and-add).

**Q3: Atomic vs `volatile`?** Both give visibility; atomics also make read-modify-write operations atomic.

**Q4: Atomic vs `synchronized`?** Atomics are lock-free and fast for single-variable updates; locks are needed for multi-variable invariants or larger critical sections.

**Q5: What is the ABA problem?** CAS can't tell that a value changed and changed back; fix with a version stamp (`AtomicStampedReference`).

**Q6: When is `LongAdder` better than `AtomicLong`?** Under heavy write contention when you only need the sum occasionally (metrics). It lacks CAS and exact snapshots.

**Q7: Can the function passed to `updateAndGet` have side effects?** It shouldn't — it may run multiple times under contention.

**Q8: What is false sharing?** Different cores writing different variables that share a cache line, causing the line to bounce between cores; avoided by padding.

---

## 8. Quick Revision Summary
- CAS: compare expected → set new, atomically; retry loops; lock-free; volatile semantics.
- `AtomicInteger/Long/Boolean/Reference`, arrays; `incrementAndGet`, `compareAndSet`, `updateAndGet`, `accumulateAndGet`.
- Pure functions in `updateAndGet` (may re-run).
- ABA → `AtomicStampedReference`.
- `LongAdder` for contended counters; `AtomicLong` for IDs and CAS logic.
- Multi-variable invariants → lock or one immutable object in an `AtomicReference`.

## 9. References
- `java.util.concurrent.atomic` package Javadoc
- *Java Concurrency in Practice*, Ch. 15 (Atomic variables and nonblocking synchronization)
- JEP 193 (Variable Handles)
