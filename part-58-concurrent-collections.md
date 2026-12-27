# Part 58 — Concurrent Collections & `BlockingQueue`

> **Prerequisites:** Parts 40 (HashMap internals), 49–54.

---

## Overview

The ordinary collections are not thread-safe, and wrapping them with `Collections.synchronizedX` serializes every access behind one lock. `java.util.concurrent` provides collections designed for concurrent access: **`ConcurrentHashMap`** (the most important one), **`CopyOnWriteArrayList`**, skip-list based sorted collections, lock-free queues, and the **`BlockingQueue`** family that powers producer–consumer designs and every thread pool. This chapter explains how they work, their guarantees (and non-guarantees), and when to use each.

## Learning Objectives
1. Explain why synchronized wrappers are insufficient and how concurrent collections differ.
2. Explain `ConcurrentHashMap`'s design (Java 8+) and use its atomic methods correctly.
3. Use `CopyOnWriteArrayList` for read-mostly lists.
4. Use `ConcurrentSkipListMap/Set` and `ConcurrentLinkedQueue`.
5. Choose the right `BlockingQueue` and build producer–consumer pipelines.

---

## 1. Synchronized Wrappers vs Concurrent Collections

```java
Map<String, Integer> sync = Collections.synchronizedMap(new HashMap<>());
```
* Every method locks one mutex — no concurrent reads, heavy contention.
* **Compound actions aren't atomic:** `if (!sync.containsKey(k)) sync.put(k, v);` still races.
* **Iteration must be locked manually**, or it throws `ConcurrentModificationException`:
```java
synchronized (sync) { for (var e : sync.entrySet()) { ... } }
```
Concurrent collections instead offer fine-grained locking or lock-free algorithms, **atomic compound operations** (`putIfAbsent`, `compute`, `merge`), and **weakly consistent iterators** that never throw CME.

---

## 2. `ConcurrentHashMap`

### Design (Java 8+)
* The same structure as `HashMap`: a power-of-two table of bins, chaining, and tree bins (treeify at 8 with table ≥ 64).
* **Inserting into an empty bin** uses a **CAS** — no lock.
* **Updating a non-empty bin** locks only **that bin** (`synchronized` on its first node). Different bins are updated in parallel.
* **Reads (`get`) take no lock**: node values and `next` pointers are `volatile`, so readers always see fully published nodes.
* **Resizing is cooperative:** threads that encounter a resize in progress help transfer bins (marked with `ForwardingNode`s); reads keep working during the resize.
* **`size()`** is computed from `LongAdder`-style counter cells — it's an estimate under concurrent updates. `mappingCount()` returns a `long`.
* Java 7 used a different design: 16 `Segment`s, each a `ReentrantLock`-protected sub-table (lock striping). It's still asked about in interviews — the answer is "segments were replaced by per-bin CAS + `synchronized` in Java 8".

### No `null` keys or values
`get(k) == null` must mean "absent" unambiguously; with nulls allowed, there would be no atomic way to tell "absent" from "mapped to null" (`containsKey` + `get` would race).

### Use the atomic methods
```java
ConcurrentHashMap<String, LongAdder> hits = new ConcurrentHashMap<>();
hits.computeIfAbsent(path, k -> new LongAdder()).increment();          // atomic create + lock-free increment

ConcurrentHashMap<String, Integer> counts = new ConcurrentHashMap<>();
counts.merge(word, 1, Integer::sum);                                   // atomic per key

counts.compute(key, (k, v) -> v == null ? 1 : v + 1);                  // atomic
counts.putIfAbsent(key, 0);
counts.replace(key, oldVal, newVal);                                   // CAS-style
counts.remove(key, expectedVal);

// WRONG — check-then-act and read-modify-write races even on a ConcurrentHashMap:
if (!counts.containsKey(word)) counts.put(word, 0);
counts.put(word, counts.get(word) + 1);
```

> **Run it yourself: a thread-safe map is not enough.** Four threads each count 100,000 words into 10 keys, so the correct total is 400,000. Three versions:
>
> ```java
> Runnable r = () -> {
>     for (int i = 0; i < 100_000; i++) {
>         String key = "k" + (i % 10);
>         if (atomic) map.merge(key, 1, Integer::sum);
>         else map.put(key, map.getOrDefault(key, 0) + 1);        // read-modify-write
>     }
> };
> // start 4 threads running r, join them, then add up map.values()
> ```
>
> ```text
> expected                         400000
> HashMap, put(get + 1):           356924
> ConcurrentHashMap, put(get + 1): 368605    ← still wrong!
> ConcurrentHashMap, merge:        400000
> ```
>
> Switching to `ConcurrentHashMap` alone did **not** fix the bug. Each `get` and each `put` is thread-safe, but two threads can still both `get` 41 and both `put` 42. That's the same lost update as Part 49, just one level up. Only `merge`, which does the read, the update and the write as one atomic step, gave the right answer.

Rules for the functions passed to `compute*`/`merge`:
* Keep them **short** — the bin is locked while they run, blocking other writers to that bin.
* **Don't modify other keys of the same map** inside them (can deadlock or throw `IllegalStateException: Recursive update`).
* `computeIfAbsent` calls the mapping function **at most once** per absent key — making it the standard thread-safe lazy cache/memoizer:
```java
private final ConcurrentHashMap<Long, Customer> cache = new ConcurrentHashMap<>();
Customer get(long id) { return cache.computeIfAbsent(id, repo::load); }   // but no eviction — prefer Caffeine
```

### Bulk operations (Java 8)
```java
long total = counts.reduceValuesToLong(1_000, Integer::longValue, 0L, Long::sum);   // parallel if size > threshold
counts.forEach(1_000, (k, v) -> log.info("{}={}", k, v));
String any = counts.search(1_000, (k, v) -> v > 100 ? k : null);
```
### Concurrent set
`ConcurrentHashMap.newKeySet()` → a thread-safe `Set<K>`.

---

## 3. `CopyOnWriteArrayList` / `CopyOnWriteArraySet`

* Every **write** (`add`, `set`, `remove`) copies the whole internal array under a lock and swaps in the new one (volatile reference).
* **Reads and iteration** are lock-free and work on a **snapshot**: iterators never throw CME, never see later changes, and don't support `remove`.
* Writes are O(n) and allocate → use only when **reads vastly outnumber writes** and the list is small: listener/observer lists, configuration lists, routing tables.

```java
private final List<EventListener> listeners = new CopyOnWriteArrayList<>();
void register(EventListener l) { listeners.add(l); }          // rare
void fire(Event e) { for (EventListener l : listeners) l.on(e); }   // frequent, lock-free, safe even if a listener unregisters
```

---

## 4. Sorted and Lock-Free Collections

* **`ConcurrentSkipListMap` / `ConcurrentSkipListSet`:** concurrent, sorted, `NavigableMap`/`NavigableSet` (floor/ceiling/ranges), O(log n), lock-free (CAS on skip-list links). The concurrent alternative to `TreeMap`/`TreeSet` — e.g., an order book, time-indexed events. No null keys.
* **`ConcurrentLinkedQueue` / `ConcurrentLinkedDeque`:** unbounded, lock-free (Michael–Scott queue) FIFO queue/deque. Non-blocking: `poll()` returns `null` when empty. `size()` is O(n) — avoid calling it often.

---

## 5. The `BlockingQueue` Family

`BlockingQueue<E>` adds operations that **wait**:

| | Throws | Special value | **Blocks** | Times out |
|---|---|---|---|---|
| Insert | `add(e)` | `offer(e)` | **`put(e)`** | `offer(e, t, unit)` |
| Remove | `remove()` | `poll()` | **`take()`** | `poll(t, unit)` |
| Examine | `element()` | `peek()` | — | — |

Also `drainTo(collection, max)` to grab a batch, and `remainingCapacity()`. No `null` elements.

| Implementation | Bounded? | Notes |
|---|---|---|
| `ArrayBlockingQueue(n)` | Yes (fixed array) | One lock + two conditions; optional fairness; predictable memory |
| `LinkedBlockingQueue(n)` | Optional (default `Integer.MAX_VALUE`) | **Two locks** (put lock, take lock) → producers and consumers don't contend; allocates a node per element |
| `LinkedBlockingDeque` | Optional | Double-ended; used for work-stealing-like designs |
| `PriorityBlockingQueue` | Unbounded | Priority order (heap); `put` never blocks |
| `DelayQueue<E extends Delayed>` | Unbounded | Elements become takeable only after their delay expires — scheduling, retries, expiring cache entries |
| `SynchronousQueue` | Zero capacity | Each `put` waits for a `take` (direct hand-off); used by `newCachedThreadPool` |
| `LinkedTransferQueue` | Unbounded | `transfer(e)` waits until a consumer receives it; high-performance |

### Producer–consumer pipeline with graceful shutdown
```java
public class Pipeline {
    private static final Order POISON = new Order(-1, List.of());          // sentinel
    private final BlockingQueue<Order> queue = new ArrayBlockingQueue<>(1_000);   // bounded = backpressure

    void produce(Iterable<Order> source) throws InterruptedException {
        for (Order o : source) queue.put(o);       // blocks when consumers fall behind
    }

    void stop(int consumers) throws InterruptedException {
        for (int i = 0; i < consumers; i++) queue.put(POISON);   // one pill per consumer
    }

    Runnable consumer() {
        return () -> {
            try {
                while (true) {
                    Order o = queue.take();
                    if (o == POISON) return;
                    process(o);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        };
    }
}
```
**Bounded queues provide backpressure**: when consumers can't keep up, producers block instead of the queue growing until `OutOfMemoryError`.

Batching for throughput (e.g., bulk DB inserts):
```java
List<Event> batch = new ArrayList<>(500);
Event first = queue.take();          // wait for at least one
batch.add(first);
queue.drainTo(batch, 499);           // grab whatever else is ready
repository.saveAll(batch);
```

In distributed systems the same pattern becomes a **message broker** (Kafka, RabbitMQ, SQS) between services; `BlockingQueue` is the in-process version.

---

## 6. Choosing

| Need | Use |
|---|---|
| Shared map | `ConcurrentHashMap` |
| Shared sorted map / set | `ConcurrentSkipListMap` / `Set` |
| Shared set | `ConcurrentHashMap.newKeySet()` |
| Read-mostly small list (listeners) | `CopyOnWriteArrayList` |
| Producer–consumer with backpressure | `ArrayBlockingQueue` / bounded `LinkedBlockingQueue` |
| Non-blocking queue | `ConcurrentLinkedQueue` |
| Delayed tasks | `DelayQueue` or `ScheduledExecutorService` |
| Frequently updated list with mixed access | Lock around an `ArrayList`, or redesign (often a queue or map is the real need) |
| Cache with eviction | Caffeine |

---

## 7. Interview Notes (Q&A)

**Q1: How does `ConcurrentHashMap` achieve thread safety in Java 8?** CAS for insertion into empty bins, `synchronized` on the bin's head node for other updates, volatile reads without locks, cooperative resizing, and counter cells for size.

**Q2: How did Java 7's `ConcurrentHashMap` work?** Lock striping with 16 segments (each a `ReentrantLock` + sub-table) by default; concurrency level limited parallel writers.

**Q3: Why doesn't `ConcurrentHashMap` allow nulls?** A `null` from `get` must mean "absent"; otherwise you'd need a non-atomic `containsKey` check to disambiguate.

**Q4: Is `map.put(k, map.get(k) + 1)` safe on a `ConcurrentHashMap`?** No — it's read-modify-write. Use `merge(k, 1, Integer::sum)` or `compute`.

**Q5: `Collections.synchronizedMap` vs `ConcurrentHashMap`?** The wrapper uses one lock for everything and requires manual locking during iteration; CHM allows concurrent reads/writes, has atomic compound ops and weakly consistent iterators.

**Q6: When would you use `CopyOnWriteArrayList`?** Small, read-mostly lists like listener registries — writes copy the array, reads/iteration are lock-free snapshots.

**Q7: `ArrayBlockingQueue` vs `LinkedBlockingQueue`?** Array: fixed capacity, one lock, no per-element allocation. Linked: optionally bounded (unbounded by default!), separate put/take locks for higher throughput, node allocation per element.

**Q8: What is `SynchronousQueue`?** A queue with no capacity: each insert waits for a corresponding remove — a direct hand-off between threads.

**Q9: How do you stop consumer threads cleanly?** Poison-pill sentinel objects (one per consumer) or interruption.

---

## 8. Quick Revision Summary
- Synchronized wrappers: one lock, non-atomic compound actions, manual locking for iteration.
- `ConcurrentHashMap`: CAS + per-bin locks, lock-free reads, no nulls, atomic `compute*`/`merge`, approximate `size`.
- `CopyOnWriteArrayList`: copy on write, snapshot iteration; read-mostly only.
- `ConcurrentSkipListMap/Set`: concurrent sorted; `ConcurrentLinkedQueue`: lock-free FIFO.
- `BlockingQueue`: `put`/`take` block; bounded queues give backpressure; poison pills; `drainTo` batching.

## 9. References
- `java.util.concurrent` package Javadoc ("Concurrent Collections", memory consistency effects)
- *Java Concurrency in Practice*, Ch. 5
- OpenJDK source: `ConcurrentHashMap` (implementation overview comment)
