# Part 49 — Race Conditions & `synchronized`

> **Prerequisites:** Part 48 (Threads).

---

## Overview

When threads share mutable data, their operations can interleave in ways that corrupt it — a **race condition**. Java's built-in tool for preventing that is `synchronized`: a **mutual-exclusion lock** (monitor) attached to every object that also guarantees **visibility** of changes between threads. This chapter explains races with concrete interleavings, how `synchronized` works (methods, blocks, static, reentrancy), what to lock on, deadlocks and how to avoid them, and how the JVM implements monitors today.

## Learning Objectives
1. Identify race conditions: lost updates, check-then-act, read-modify-write.
2. Use `synchronized` methods and blocks; know which object is locked.
3. Explain reentrancy and the visibility guarantee.
4. Choose good lock objects and minimize lock scope.
5. Explain, detect and prevent deadlocks.
6. Describe how HotSpot implements monitors (thin/fat locks; biased locking removed).

---

## 1. The Race Condition

```java
class Counter {
    private int count = 0;
    void increment() { count++; }
    int get() { return count; }
}

Counter c = new Counter();
Runnable r = () -> { for (int i = 0; i < 100_000; i++) c.increment(); };
Thread t1 = new Thread(r), t2 = new Thread(r);
t1.start(); t2.start(); t1.join(); t2.join();
System.out.println(c.get());     // expected 200000; typically something like 137452
```

`count++` is three operations: **read** `count`, **add** 1, **write** back. Interleaving:
```
T1: read count (5)
T2: read count (5)
T1: write 6
T2: write 6        ← one increment is lost
```

Kinds of races:
* **Read-modify-write:** `count++`, `balance -= amount`, `map.put(k, map.get(k) + 1)`.
* **Check-then-act:** `if (!map.containsKey(k)) map.put(k, v);`, lazy initialization `if (instance == null) instance = new X();`, `if (balance >= amount) balance -= amount;`.
* **Compound invariants:** updating two related fields (e.g., `min` and `max`) where another thread can see one updated and not the other.

The **critical section** is the code that touches shared mutable state and must not run in more than one thread at a time.

> **Run it yourself: the lost updates are real.** Two threads each add 1 to a shared `static int count` 100,000 times. Three runs of the same program on JDK 25:
>
> ```java
> static int count = 0;
> // in main, three times:
> count = 0;
> Runnable r = () -> { for (int i = 0; i < 100_000; i++) count++; };
> Thread t1 = new Thread(r), t2 = new Thread(r);
> t1.start(); t2.start(); t1.join(); t2.join();
> System.out.println(count);
> ```
>
> ```text
> run 1: 138521
> run 2: 200000      ← correct this time!
> run 3: 113452
> ```
>
> Run 2 is the scary one. A race doesn't fail every time, so a bug like this can pass all your tests and still lose money in production. Making `increment` and `get` `synchronized` (§2) gave `200000` on every run.


---

## 2. `synchronized`

Every Java object has an intrinsic lock (**monitor**). `synchronized` acquires it on entry and releases it on exit — **including when an exception is thrown**.

```java
class Counter {
    private int count;
    public synchronized void increment() { count++; }    // locks `this`
    public synchronized int get() { return count; }      // reads must synchronize too (visibility!)
}

class Account {
    private final Object lock = new Object();            // private lock object
    private long balance;

    public boolean withdraw(long amount) {
        synchronized (lock) {                            // synchronized block
            if (balance < amount) return false;          // check-then-act is now atomic
            balance -= amount;
            return true;
        }
    }
}

class IdGen {
    private static long next;
    public static synchronized long nextId() { return ++next; }   // locks IdGen.class
}
```

| Form | Lock object |
|---|---|
| `synchronized` instance method | `this` |
| `synchronized` static method | the `Class` object (`IdGen.class`) |
| `synchronized (obj) { }` | `obj` |

Instance and static synchronized methods use **different** locks — they don't exclude each other.

### What `synchronized` guarantees
1. **Mutual exclusion (atomicity):** only one thread holds a given monitor at a time; others trying to enter are **BLOCKED**.
2. **Visibility:** releasing a monitor *happens-before* every subsequent acquisition of the same monitor — writes made inside the block are visible to the next thread that locks it (Part 50). That's why `get()` above must also be synchronized: without it, a reader might see a stale value.
3. **Ordering:** the compiler and CPU can't move reads/writes out of the critical section.

Both the writer **and the reader** must use the **same** lock.

> **Tested on JDK 25.** With the plain `Counter` and the `synchronized` version updated side by side in the same loop, three runs gave `unsafe=199893 / 199842 / 199322` and `synchronized=200000` every time.


### Reentrancy
A thread that holds a monitor can acquire it again (the JVM keeps a hold count):
```java
class Widget {
    public synchronized void outer() { inner(); }     // already holds `this`
    public synchronized void inner() { }              // re-enters without deadlocking
}
```
This also makes it safe for a synchronized subclass method to call `super.method()` that's synchronized on the same object.

---

## 3. Choosing the Lock and Its Scope

* **Prefer a `private final` lock object** over `synchronized` methods on public classes. Locking `this` exposes the lock: any outside code that does `synchronized (yourObject)` can interfere or cause deadlock.
* **Never lock on:** string literals (pooled — shared across the JVM: `synchronized ("lock")`), boxed values (`Integer` cache, and `count++` replaces the object!), `Class` objects you don't own, or a **non-final field** (if the field is reassigned, threads lock different objects).
* **Keep critical sections short.** Do the slow work (I/O, remote calls, heavy computation) outside the lock; lock only to read/update the shared state.
```java
Report r = buildReport();                 // slow, outside the lock
synchronized (lock) { latest = r; }       // fast, inside
```
* **Guard every access** to a piece of state with the same lock — document it: `// guarded by lock`.
* Don't call unknown code (callbacks, listeners, overridable methods) while holding a lock — it might block or acquire other locks (deadlock risk).

### Thread-safe class design, alternatives to locking
1. **Don't share** — confine data to one thread (local variables, request-scoped objects).
2. **Don't mutate** — immutable objects need no locks (Part 27).
3. **Use thread-safe building blocks** — `AtomicInteger`/`LongAdder` (Part 54), `ConcurrentHashMap` (Part 58).
4. **Lock** — `synchronized` or `ReentrantLock` (Part 53) when you must coordinate compound state.

---

## 4. Deadlock

Two (or more) threads each hold a lock the other needs, and wait forever.
```java
// Thread 1: transfer(a, b)          Thread 2: transfer(b, a)
synchronized (from) {                // T1 locks a          T2 locks b
    synchronized (to) {              // T1 waits for b      T2 waits for a  → deadlock
        from.debit(x); to.credit(x);
    }
}
```

**Four necessary conditions** (Coffman): mutual exclusion, hold-and-wait, no preemption, circular wait. Break any one to prevent deadlock.

### Prevention techniques
1. **Global lock ordering** (breaks circular wait) — always lock in a consistent order:
```java
void transfer(Account from, Account to, long amount) {
    Account first = from.id() < to.id() ? from : to;
    Account second = first == from ? to : from;
    synchronized (first) {
        synchronized (second) {
            from.debit(amount); to.credit(amount);
        }
    }
}
```
2. **Timeouts:** `ReentrantLock.tryLock(timeout)` — back off and retry instead of waiting forever (Part 53).
3. **Fewer locks / coarser lock / lock-free structures.**
4. **Don't call alien methods while holding locks.**

### Detecting deadlocks
* `jstack <pid>` or `jcmd <pid> Thread.print` prints "Found one Java-level deadlock:" with the threads and locks involved.
* Programmatically: `ManagementFactory.getThreadMXBean().findDeadlockedThreads()`.
* Database deadlocks are a separate thing: the DB detects them and aborts one transaction (Part 67).

> **Run it yourself: a real deadlock, detected.** Two threads take the same two locks in **opposite** orders. The `sleep` makes sure each grabs its first lock before trying the second:
>
> ```java
> import java.lang.management.*;
>
> public class Dead {
>     static final Object A = new Object();
>     static final Object B = new Object();
>
>     static void pause() { try { Thread.sleep(100); } catch (InterruptedException e) { } }
>
>     public static void main(String[] args) throws Exception {
>         Thread t1 = new Thread(() -> {
>             synchronized (A) { pause(); synchronized (B) { System.out.println("t1 got both"); } }
>         }, "t1");
>         Thread t2 = new Thread(() -> {
>             synchronized (B) { pause(); synchronized (A) { System.out.println("t2 got both"); } }
>         }, "t2");
>         t1.setDaemon(true); t2.setDaemon(true);       // so the JVM can still exit (Part 48)
>         t1.start(); t2.start();
>         Thread.sleep(500);
>
>         long[] ids = ManagementFactory.getThreadMXBean().findDeadlockedThreads();
>         System.out.println("deadlocked threads: " + (ids == null ? 0 : ids.length));
>         System.out.println("t1 is " + t1.getState() + ", t2 is " + t2.getState());
>     }
> }
> ```
>
> ```text
> deadlocked threads: 2
> t1 is BLOCKED, t2 is BLOCKED
> ```
>
> Neither "got both" line ever prints. Make `t2` lock `A` first and then `B`, the same order as `t1` (the "global lock ordering" fix above), and both lines print with no deadlock. Try `jstack <pid>` on the stuck version too: remove the `setDaemon` lines and the `sleep`-and-check code so it hangs, then run `jps` to find the pid.


Related liveness problems: **livelock** (threads keep reacting to each other and make no progress — e.g., both back off and retry in lockstep; add randomized backoff) and **starvation** (a thread never gets the lock or CPU — e.g., under unfair locks or long critical sections).

---

## 5. How the JVM Implements `synchronized` (optional)

* `synchronized` blocks compile to `monitorenter`/`monitorexit` bytecodes (with an exception handler that ensures `monitorexit`); synchronized methods use the `ACC_SYNCHRONIZED` flag.
* HotSpot uses a lock word in the object header:
  * **Lightweight (thin) locking:** uncontended locks are acquired with a CAS — cheap (tens of nanoseconds). Newer JDKs (the default since JDK 23) use a lightweight-locking scheme that records held locks on a small per-thread lock stack instead of displacing the object header.
  * **Inflated (heavyweight) monitor:** under contention, or when `wait`/`notify` is used, the lock inflates to an `ObjectMonitor` with an entry queue; threads may spin briefly, then park.
* **Biased locking was disabled by default in JDK 15 and removed in JDK 18** (JEP 374): it optimized a pattern (uncontended locking by one thread, typical of `Vector`/`Hashtable`) that modern code rarely uses, at a high complexity and revocation cost.
* The JIT can **eliminate** locks on objects that never escape a thread (lock elision) and **coarsen** adjacent lock regions.
* **Virtual threads:** before JDK 24, blocking inside `synchronized` *pinned* the virtual thread to its carrier. JDK 24 (JEP 491) removed that limitation, so `synchronized` is fine with virtual threads on JDK 24+ (Part 59).

Uncontended `synchronized` is cheap; **contention** is what's expensive (context switches, serialization). Reduce contention by shortening critical sections, splitting locks (lock striping), or using concurrent data structures.

---

## 6. Spring Boot Perspective
* **Singleton beans are shared by all request threads** — mutable instance fields in `@Service`/`@Controller` classes are race conditions waiting to happen. Keep beans stateless (Part 27 §7).
* `synchronized` in a bean only protects **one JVM**. With several instances behind a load balancer, use database constraints, optimistic locking (`@Version`), `SELECT … FOR UPDATE`, or a distributed lock (Redis/ShedLock) for cross-instance exclusion.
* Don't put `synchronized` around `@Transactional` methods to "fix" concurrency: the lock is released when the method returns, but the proxy commits the transaction *after* that — another thread can read uncommitted-but-unlocked state. Fix concurrency at the database level.

---

## 7. Interview Notes (Q&A)

**Q1: What is a race condition?** A bug where the outcome depends on the timing/interleaving of threads accessing shared mutable state, e.g., lost updates from `count++`.

**Q2: Why isn't `count++` thread-safe?** It's read-modify-write; two threads can read the same value and both write back value + 1.

**Q3: What does `synchronized` guarantee?** Mutual exclusion and visibility (happens-before from unlock to the next lock of the same monitor).

**Q4: What does a synchronized static method lock?** The `Class` object.

**Q5: Is `synchronized` reentrant?** Yes.

**Q6: Why prefer a private lock object over `synchronized(this)`?** External code can't acquire your lock, preventing interference and accidental deadlock.

**Q7: Why is `synchronized ("LOCK")` dangerous?** String literals are interned and shared across the JVM; unrelated code locking the same literal contends with or deadlocks you.

**Q8: What are the conditions for deadlock and how do you prevent it?** Mutual exclusion, hold-and-wait, no preemption, circular wait. Prevent with consistent lock ordering, `tryLock` with timeouts, or fewer locks.

**Q9: How do you detect a deadlock in production?** Thread dump (`jstack`/`jcmd Thread.print`) or `ThreadMXBean.findDeadlockedThreads()`.

**Q10: What happened to biased locking?** Disabled in JDK 15 and removed in JDK 18.

**Q11: Does a synchronized getter matter if the setter is synchronized?** Yes — without it, readers have no happens-before edge and may see stale values.

---

## 8. Quick Revision Summary
- Races: read-modify-write, check-then-act, broken invariants.
- `synchronized` = mutual exclusion + visibility; lock released even on exceptions; reentrant.
- Instance method → `this`; static → `Class`; block → chosen object.
- Same lock for all reads and writes; private final lock objects; short critical sections.
- Deadlock: four conditions; prevent via lock ordering, timeouts; detect with thread dumps.
- HotSpot: thin locks (CAS) → inflated monitors; biased locking removed (JDK 18).
- Spring: stateless beans; JVM locks don't work across instances.

## 9. References
- *Java Concurrency in Practice*, Ch. 2 (Thread safety), 10 (Avoiding liveness hazards)
- JLS §17.1 (Synchronization), §8.4.3.6
- JEP 374 (Deprecate and disable biased locking), JEP 491 (Synchronize virtual threads without pinning)
