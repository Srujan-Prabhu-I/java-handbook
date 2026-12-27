# Part 50 — The Java Memory Model & `volatile`

> **Prerequisites:** Parts 48 (Threads), 49 (`synchronized`).

---

## Overview

Without synchronization, a write made by one thread is **not guaranteed to ever be seen** by another thread, and operations can appear to happen **out of order**. The **Java Memory Model** (JMM, JLS §17) defines exactly when a read is guaranteed to see a write, through the **happens-before** relation. `volatile` is the lightest tool that creates happens-before edges — it gives visibility and ordering, but **not atomicity**. This chapter explains why the problems exist (compilers and CPUs, not "thread caches"), the happens-before rules, `volatile` semantics and use cases, safe publication and `final` fields.

## Learning Objectives
1. Explain visibility and reordering problems and their real causes.
2. State the happens-before rules.
3. Explain what `volatile` guarantees and what it doesn't.
4. Use `volatile` correctly: status flags, one-writer values, DCL, publication.
5. Explain safe publication and `final` field semantics.
6. Recognize data races in code reviews.

---

## 1. The Problems

### 1.1 Visibility
```java
class Worker {
    private boolean running = true;            // NOT volatile

    void run() {
        while (running) { }                    // may loop forever
        System.out.println("stopped");
    }
    void stop() { running = false; }           // called from another thread
}
```
On HotSpot this loop often **never terminates**: the JIT sees that nothing in the loop body writes `running`, so it legally **hoists** the read out of the loop — `if (running) while (true) { }`. The other thread's write happens, but this thread never reads memory again.

> **Run it yourself: a loop that never stops.** This program is safe to run: it gives up after 2 seconds and exits.
>
> ```java
> public class Vis {
>     static boolean running = true;             // try again with: static volatile boolean running
>
>     public static void main(String[] args) throws InterruptedException {
>         Thread worker = new Thread(() -> {
>             long spins = 0;
>             while (running) { spins++; }       // busy loop that never writes `running`
>             System.out.println("worker stopped after " + spins + " spins");
>         });
>         worker.start();
>         Thread.sleep(500);                     // let the JIT compile the loop
>         running = false;
>         System.out.println("main set running = false");
>         worker.join(2000);                     // wait at most 2 seconds
>         System.out.println(worker.isAlive() ? "worker is STILL running: it never saw the write"
>                                             : "worker ended");
>         System.exit(0);                        // end the JVM even if the worker is stuck
>     }
> }
> ```
>
> On JDK 25:
>
> ```text
> without volatile:                                with volatile:
> main set running = false                         main set running = false
> worker is STILL running: it never saw the write  worker stopped after 1186272224 spins
>                                                  worker ended
> ```
>
> One keyword changed the result. Without `volatile`, the JIT compiled the loop to read `running` once and never again. With it, every turn of the loop really reads the variable, so the worker sees the write. (The `System.exit(0)` matters: without it, the stuck worker would keep the JVM alive forever.)
>
>
> The picture is a teaching analogy. As the next section explains, the real causes are the JIT and CPU reordering, not literal per-thread caches.


### 1.2 Reordering
```java
int x = 0, y = 0;
boolean ready = false;

// Thread A                 // Thread B
x = 42;                     if (ready) {
ready = true;                   System.out.println(x);   // may print 0!
                            }
```
The compiler or CPU may reorder the two independent writes in A (or the reads in B), and B can observe `ready == true` while `x` still looks like 0.

### Where these come from — not "per-thread caches"
A common myth says each thread has a cache that must be "flushed to main memory". Modern CPUs keep caches **coherent** in hardware (MESI-style protocols); the real sources are:
* **The JIT compiler:** keeping values in registers, hoisting loads out of loops, eliminating "redundant" reads, reordering independent statements.
* **The CPU:** store buffers (a core's writes become visible to others slightly later), out-of-order and speculative execution, and on weaker architectures (ARM, which includes AWS Graviton and Apple silicon) more aggressive reordering than x86.

The JMM abstracts all of this: you don't reason about caches or fences — you reason about **happens-before**. If two accesses to the same variable by different threads, at least one a write, are not ordered by happens-before, that's a **data race** and the program may observe surprising values.

---

## 2. Happens-Before

If action A *happens-before* action B, then A's effects (and everything before A in its thread) are **visible** to B, and A appears to occur before B.

The rules (JLS §17.4.5):
1. **Program order:** within one thread, each action happens-before every later action in that thread.
2. **Monitor lock:** an unlock of a monitor happens-before every subsequent lock of **that same** monitor.
3. **Volatile:** a write to a volatile variable happens-before every subsequent read of **that same** variable.
4. **Thread start:** `t.start()` happens-before any action in thread `t`.
5. **Thread termination:** every action in `t` happens-before another thread detects that `t` has terminated (`t.join()` returns, `isAlive()` returns false).
6. **Interruption:** a call to `t.interrupt()` happens-before `t` detects the interrupt.
7. **Finalizer / default values:** the end of a constructor happens-before the finalizer starts; writing default values (0/null) happens-before everything else.
8. **Transitivity:** if A hb B and B hb C, then A hb C.

java.util.concurrent extends these: putting into a `BlockingQueue`/`ConcurrentHashMap` happens-before the corresponding take/get; actions before `executor.submit` happen-before the task runs; a task's actions happen-before `future.get()` returns; `countDown()` happens-before `await()` returns; releasing a `Lock` happens-before acquiring it.

### Piggybacking on transitivity
```java
int x;                         // plain field
volatile boolean ready;        // volatile

// Thread A
x = 42;                        // (1) program order: 1 hb 2
ready = true;                  // (2) volatile write

// Thread B
if (ready) {                   // (3) volatile read sees the write: 2 hb 3
    System.out.println(x);     // (4) program order: 3 hb 4 → 1 hb 4 → prints 42
}
```
A volatile write "publishes" every write before it in that thread to any thread that reads the volatile and sees the new value.

---

## 3. `volatile`

```java
private volatile boolean running = true;
```
Guarantees:
1. **Visibility:** every read sees the most recent write to that variable (in the happens-before order); the JIT can't cache it in a register or hoist it out of loops.
2. **Ordering:** writes before a volatile write can't be moved after it; reads after a volatile read can't be moved before it (acquire/release semantics, plus a total order over all volatile accesses — sequential consistency for volatiles).
3. **Atomic reads/writes of `long` and `double`:** non-volatile 64-bit writes are allowed to be split into two 32-bit halves (JLS §17.7, "word tearing" — not done by 64-bit HotSpot in practice, but permitted); volatile ones aren't.

**Not guaranteed: atomicity of compound actions.**
```java
private volatile int count;
void increment() { count++; }      // STILL a race: read-modify-write of a volatile is not atomic
```
Use `AtomicInteger`/`LongAdder` (Part 54) or a lock.

### When `volatile` is enough
* **Status flags** written by one thread and read by others: `running`, `shutdownRequested`.
* **A single writer** updating a value that others only read (e.g., a periodically refreshed config snapshot: `volatile Config current;` replaced with a new immutable object).
* **Publishing an immutable object** reference safely.
* **Double-checked locking** for lazy initialization (Part 27 §6.3).
* The write doesn't depend on the current value, and the variable isn't part of an invariant with other variables.

```java
class ConfigHolder {
    private volatile Config current = Config.load();     // immutable Config
    Config get() { return current; }                      // lock-free read
    void reload() { current = Config.load(); }            // atomic reference swap
}
```

### When it isn't
* `count++`, `balance -= x`, check-then-act (`if (!started) { started = true; ... }` — use `AtomicBoolean.compareAndSet`).
* Invariants spanning several variables (`lower <= upper`).

### Cost
Volatile reads are nearly as cheap as normal reads on x86; volatile writes cost a store-load barrier (tens of cycles). Much cheaper than contended locks, but not free in hot loops.

---

## 4. Safe Publication

"Publishing" an object makes it reachable by other threads. Publishing through a data race can expose a **partially constructed** object:
```java
class Holder { int n; Holder(int n) { this.n = n; } }
Holder holder;                               // plain field
// Thread A: holder = new Holder(42);
// Thread B: if (holder != null) print(holder.n);   // may print 0!
```
The reference write can become visible before the constructor's field writes.

**Safe publication idioms** (JCIP §3.5):
1. Initialize from a **static initializer** (`static final Holder H = new Holder(42);`) — class initialization is synchronized by the JVM.
2. Store the reference in a **`volatile`** field or an `AtomicReference`.
3. Store it in a **`final`** field of a properly constructed object.
4. Store it in a field **guarded by a lock**.
5. Put it into a **thread-safe collection** (`ConcurrentHashMap`, `BlockingQueue`, `CopyOnWriteArrayList`) or hand it to an executor.

### `final` field semantics (JLS §17.5)
If an object is properly constructed (**`this` doesn't escape the constructor**), any thread that obtains a reference to it — even through a data race — sees the correct values of its **`final` fields** and of everything reachable through them as of the end of the constructor. This is why **immutable objects** with `final` fields are thread-safe without synchronization (Part 27). Non-final fields get no such guarantee.

Ways `this` escapes: registering `this` as a listener in the constructor, starting a thread from the constructor, storing `this` in a static field, calling an overridable method that leaks it.

---

## 5. The Full Toolbox, by Strength

| Tool | Visibility | Atomicity of compound actions | Blocking |
|---|---|---|---|
| plain field | ✗ | ✗ | — |
| `final` field | ✓ (after construction) | n/a (immutable) | — |
| `volatile` | ✓ | ✗ | no |
| `Atomic*` (`compareAndSet`, `incrementAndGet`) | ✓ | ✓ for one variable | no (lock-free) |
| `synchronized` / `Lock` | ✓ | ✓ for any code in the critical section | yes |
| Concurrent collections | ✓ | ✓ for their own operations | depends |

`VarHandle` (Java 9) exposes finer-grained modes (plain, opaque, acquire/release, volatile) and CAS on fields and array elements — used inside the JDK and high-performance libraries; application code rarely needs it.

---

## 6. Classic Puzzles

**Puzzle 1 — Is this safe?**
```java
private volatile List<String> items = new ArrayList<>();
void add(String s) { items.add(s); }        // ✗ volatile protects the reference, not the ArrayList's internals
```
**Puzzle 2 — Is this lazy init safe?**
```java
private Map<String, String> cache;           // not volatile
Map<String, String> get() {
    if (cache == null) cache = load();       // ✗ race: may load twice, and readers may see a partially built map
    return cache;
}
```
Fix: holder idiom, `volatile` + DCL, or eager initialization.

**Puzzle 3 — Does `Thread.sleep` in the loop fix the visibility bug of §1.1?** Often it *appears* to (the JIT doesn't hoist reads across the call), but the JMM gives no guarantee. Make the flag `volatile`.

**Puzzle 4 — Two volatiles:** `volatile int a, b;` Thread 1: `a = 1; b = 1;` Thread 2: `if (b == 1) assert a == 1;` — holds, by volatile ordering + transitivity.

---

## 7. Spring Boot Perspective
* Spring publishes singleton beans safely: the container fully initializes them, and handing them out through its internal concurrent structures establishes happens-before. Dependencies injected via the constructor into `final` fields are safely published to every request thread.
* **Mutable state in beans** that is refreshed at runtime (feature flags, cached config) → hold it in a `volatile` field referencing an **immutable** snapshot, or an `AtomicReference`.
* Spring's `@RefreshScope`/configuration reload, Caffeine and connection pools all rely on these same mechanisms internally.

---

## 8. Interview Notes (Q&A)

**Q1: What is the Java Memory Model?** The part of the JLS that defines which values a read may observe in a multithreaded program, via the happens-before relation; it lets compilers/CPUs optimize while giving programmers guarantees for correctly synchronized code.

**Q2: What is happens-before?** A guarantee that one action's effects are visible to, and ordered before, another. Sources: program order, monitor unlock→lock, volatile write→read, thread start, join, plus transitivity.

**Q3: What does `volatile` do?** Guarantees visibility and ordering for reads/writes of that variable (and, via happens-before, of preceding writes), and atomic 64-bit reads/writes. It does not make compound actions atomic.

**Q4: Is `volatile int count; count++` thread-safe?** No — it's read-modify-write. Use `AtomicInteger` or a lock.

**Q5: Why does DCL need `volatile`?** To prevent another thread from seeing the reference before the constructor's writes are visible.

**Q6: Does `volatile` "flush the cache to main memory"?** That's a simplification. Hardware caches are coherent; `volatile` stops the JIT from caching/reordering accesses and makes the CPU emit the barriers needed for the JMM's ordering guarantees.

**Q7: `volatile` vs `synchronized`?** `volatile`: visibility + ordering for one variable, no locking, no atomicity of compound actions. `synchronized`: mutual exclusion + visibility for a whole block.

**Q8: How do `final` fields help thread safety?** Properly constructed objects' final fields are seen correctly by all threads without synchronization — the basis of immutable-object thread safety.

**Q9: What is safe publication?** Making an object visible to other threads in a way that guarantees they see its fully constructed state: static initializer, volatile/atomic reference, final field, lock, or concurrent collection.

---

## 9. Quick Revision Summary
- Without happens-before, other threads may never see a write, or see writes out of order (JIT + CPU, not "thread caches").
- happens-before: program order, unlock→lock, volatile write→read, start, join, interrupt, transitivity; j.u.c. adds more.
- `volatile`: visibility, ordering, atomic long/double; **not** atomic `++`.
- Use for flags, single-writer values, immutable snapshot references, DCL.
- Safe publication: static init, volatile/atomic, final field, lock, concurrent collection.
- `final` fields of properly constructed objects are always seen correctly.

## 10. References
- JLS §17.4–17.7 (Memory model, final fields, word tearing)
- *Java Concurrency in Practice*, Ch. 3 and 16
- Aleksey Shipilëv, "Java Memory Model Pragmatics"; "Close Encounters of the JMM Kind"
- JSR-133 FAQ (Manson & Goetz)
