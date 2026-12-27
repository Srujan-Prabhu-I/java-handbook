# Part 51 — Inter-Thread Communication: `wait`, `notify`, `notifyAll`

> **Prerequisites:** Parts 48–50.

---

## Overview

Locks stop threads from interfering; sometimes threads must also **coordinate**: a consumer waits until a producer has put something into a buffer, a worker waits until a task is available. Java's original mechanism is `Object.wait()`/`notify()`/`notifyAll()` — the *condition* half of every object's monitor. You'll rarely write it in application code today (use `BlockingQueue`, `CountDownLatch`, `CompletableFuture`), but interviewers still ask you to implement a producer–consumer or an odd/even printer with it, and the rules (`while` loop, hold the lock, `notifyAll`) are a classic test of understanding.

## Learning Objectives
1. Explain how `wait`, `notify` and `notifyAll` work with the monitor.
2. Follow the rules: call while holding the lock, wait in a `while` loop, prefer `notifyAll`.
3. Explain spurious wakeups, missed signals and why `if` is wrong.
4. Implement a bounded buffer with `wait`/`notify`, with `Lock`+`Condition`, and with `BlockingQueue`.
5. Solve the "print odd/even with two threads" style problems.

---

## 1. The Mechanism

Every object's monitor has two parts:
* an **entry set** — threads waiting to acquire the lock (state BLOCKED),
* a **wait set** — threads that called `wait()` on that object (state WAITING/TIMED_WAITING).

| Method | Effect |
|---|---|
| `obj.wait()` | Atomically **releases** `obj`'s monitor and suspends the thread in `obj`'s wait set until notified or interrupted. Before returning it **re-acquires** the monitor. |
| `obj.wait(ms)` | Same, with a timeout. |
| `obj.notify()` | Wakes **one arbitrary** thread in `obj`'s wait set (it then competes for the lock). |
| `obj.notifyAll()` | Wakes **all** threads in the wait set. |

All three must be called **while holding `obj`'s monitor** (inside `synchronized (obj)`), otherwise they throw `IllegalMonitorStateException`. The notifying thread keeps the lock until it leaves its synchronized block; woken threads can only continue after that.

> **The exact error.**
>
> ```text
> Object o = new Object();
> o.notify();                  // not inside synchronized (o)
>   -> java.lang.IllegalMonitorStateException: current thread is not owner
> ```


They're defined on `Object` (not `Thread`) because the condition is tied to the **lock/object being waited on**, and any object can be a monitor.

---

## 2. The Three Rules

### Rule 1: Always wait in a `while` loop that re-checks the condition
```java
synchronized (lock) {
    while (!conditionHolds()) {   // NOT if
        lock.wait();
    }
    // condition is guaranteed true here, and we hold the lock
}
```
Why not `if`:
* **Spurious wakeups:** the JVM/OS is allowed to wake a waiting thread without any notify (the Javadoc says so explicitly).
* **Stolen conditions:** between being notified and re-acquiring the lock, another thread may have run and consumed the item (with several consumers this is common).
* **`notifyAll` wakes everyone**, including threads whose condition isn't satisfied.

### Rule 2: Change the condition and notify while holding the same lock
Otherwise a **missed signal** can happen: the waiter checks the condition (false), the notifier changes it and notifies *before* the waiter calls `wait()` — the waiter then sleeps forever. Doing both under the lock makes "check + wait" atomic with respect to "change + notify".

### Rule 3: Prefer `notifyAll()` unless you're sure
`notify()` wakes one arbitrary thread. If producers and consumers wait on the **same** monitor, `notify()` can wake the "wrong" kind (a producer wakes another producer), which goes back to waiting — and the consumer that should have run is never woken: a **deadlock-like stall**. `notifyAll()` is always safe (at some cost in wakeups). Use `notify()` only when all waiters are equivalent and exactly one can proceed.

---

## 3. Bounded Buffer with `wait`/`notifyAll`

```java
public class BoundedBuffer<T> {
    private final Object lock = new Object();
    private final Deque<T> items = new ArrayDeque<>();
    private final int capacity;

    public BoundedBuffer(int capacity) { this.capacity = capacity; }

    public void put(T item) throws InterruptedException {
        synchronized (lock) {
            while (items.size() == capacity) lock.wait();     // wait for "not full"
            items.addLast(item);
            lock.notifyAll();                                  // signal "not empty"
        }
    }

    public T take() throws InterruptedException {
        synchronized (lock) {
            while (items.isEmpty()) lock.wait();               // wait for "not empty"
            T item = items.removeFirst();
            lock.notifyAll();                                  // signal "not full"
            return item;
        }
    }
}
```
`wait()` throws `InterruptedException` — propagate it so the thread can be cancelled (Part 48 §5).

> **Run it yourself: a fast producer and a slow consumer.** Add one `println` to `put` where the producer has to wait, then run it with a buffer of capacity **2**, a producer of 5 numbers, and a consumer that sleeps 100 ms before each `take`:
>
> ```java
> BoundedBuffer<Integer> buffer = new BoundedBuffer<>(2);
> Thread producer = new Thread(() -> {
>     try { for (int i = 1; i <= 5; i++) { buffer.put(i); System.out.println("put " + i); } }
>     catch (InterruptedException e) { Thread.currentThread().interrupt(); }
> });
> Thread consumer = new Thread(() -> {
>     try {
>         for (int i = 1; i <= 5; i++) {
>             Thread.sleep(100);                       // a slow consumer
>             System.out.println("        took " + buffer.take());
>         }
>     } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
> });
> producer.start(); consumer.start();
> producer.join(); consumer.join();
> ```
>
> ```text
> put 1
> put 2
>   producer waits: buffer full [1, 2]
> put 3
>         took 1
>   producer waits: buffer full [2, 3]
> put 4
>   producer waits: buffer full [3, 4]
>         took 2
> put 5
>         took 3
>         took 4
>         took 5
> ```
>
> The producer never gets more than 2 items ahead, and the consumer receives 1 to 5 in order with nothing lost. Some lines look slightly out of order (`put 3` before `took 1`) because the `println` calls happen *outside* the lock, so the two threads' messages can interleave. The buffer contents themselves are always consistent.


### Same thing with `Lock` + `Condition` (two separate wait sets)
```java
public class BoundedBuffer2<T> {
    private final ReentrantLock lock = new ReentrantLock();
    private final Condition notFull = lock.newCondition();
    private final Condition notEmpty = lock.newCondition();
    private final Deque<T> items = new ArrayDeque<>();
    private final int capacity;

    public BoundedBuffer2(int capacity) { this.capacity = capacity; }

    public void put(T item) throws InterruptedException {
        lock.lock();
        try {
            while (items.size() == capacity) notFull.await();
            items.addLast(item);
            notEmpty.signal();          // only consumers wait on notEmpty → signal() is safe
        } finally {
            lock.unlock();
        }
    }

    public T take() throws InterruptedException {
        lock.lock();
        try {
            while (items.isEmpty()) notEmpty.await();
            T item = items.removeFirst();
            notFull.signal();
            return item;
        } finally {
            lock.unlock();
        }
    }
}
```
Separate conditions mean each `signal()` reaches the right kind of waiter, so targeted `signal()` is safe and cheaper than `signalAll()`. This is essentially how `ArrayBlockingQueue` is implemented.

### What you'd actually write: `BlockingQueue`
```java
BlockingQueue<Order> queue = new ArrayBlockingQueue<>(100);

Runnable producer = () -> {
    try {
        while (true) queue.put(nextOrder());      // blocks when full
    } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
};
Runnable consumer = () -> {
    try {
        while (true) process(queue.take());       // blocks when empty
    } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
};
```
Stopping consumers cleanly: interrupt them, or put a special **poison pill** object that tells a consumer to exit.

---

## 4. Interview Classic: Print Odd/Even with Two Threads

```java
public class OddEvenPrinter {
    private final Object lock = new Object();
    private int n = 1;
    private final int max;

    public OddEvenPrinter(int max) { this.max = max; }

    private void print(boolean odd) {
        synchronized (lock) {
            while (n <= max) {
                while (n <= max && (n % 2 == 1) != odd) {
                    try { lock.wait(); }
                    catch (InterruptedException e) { Thread.currentThread().interrupt(); return; }
                }
                if (n <= max) {
                    System.out.println(Thread.currentThread().getName() + ": " + n++);
                    lock.notifyAll();
                }
            }
        }
    }

    public static void main(String[] args) throws InterruptedException {
        OddEvenPrinter p = new OddEvenPrinter(10);
        Thread odd = new Thread(() -> p.print(true), "odd");
        Thread even = new Thread(() -> p.print(false), "even");
        odd.start(); even.start();
        odd.join(); even.join();
    }
}
```
Generalization — **N threads printing in round-robin** (thread `i` prints when `n % N == i`): same structure with `(n % N) != id` as the wait condition. Alternatives interviewers like: two `Semaphore`s handing a permit back and forth, or a `Condition` per thread.

```java
// Semaphore version (cleaner)
Semaphore oddTurn = new Semaphore(1), evenTurn = new Semaphore(0);
Runnable oddTask = () -> {
    for (int i = 1; i <= max; i += 2) {
        oddTurn.acquireUninterruptibly(); System.out.println(i); evenTurn.release();
    }
};
Runnable evenTask = () -> {
    for (int i = 2; i <= max; i += 2) {
        evenTurn.acquireUninterruptibly(); System.out.println(i); oddTurn.release();
    }
};
```

---

## 5. Where This Shows Up in Real Systems

You rarely write `wait`/`notify` yourself, but the pattern — *block until a condition holds* — is everywhere:
* Thread-pool workers block on a `BlockingQueue.take()` for the next task (Part 56).
* Connection pools block callers until a connection is returned or a timeout expires. HikariCP implements this with its own lock-free `ConcurrentBag` and `SynchronousQueue` hand-off, not `Object.wait`; the old JDBC pools (e.g., Commons DBCP 1.x) used monitor waits.
* `Future.get()`, `CountDownLatch.await()`, `CompletableFuture.join()` all park until another thread signals.

Modern code should use these higher-level tools (Parts 53, 55–58) rather than raw monitors.

---

## 6. Interview Notes (Q&A)

**Q1: Why must `wait`/`notify` be called inside `synchronized`?** They operate on the monitor's wait set; the caller must own the monitor (else `IllegalMonitorStateException`). This also prevents missed signals between checking the condition and waiting.

**Q2: Why wait in a `while` loop?** Spurious wakeups, and the condition may have changed between notification and re-acquiring the lock.

**Q3: `notify` vs `notifyAll`?** One arbitrary waiter vs all. `notifyAll` is safer when different kinds of waiters share a monitor.

**Q4: Does `wait` release the lock? Does `sleep`?** `wait` releases the monitor it's called on; `sleep` releases nothing.

**Q5: Why are these methods on `Object` and not `Thread`?** Waiting is tied to a condition on a shared object/lock, and every object has a monitor.

**Q6: What happens after `notify()` — does the waiter run immediately?** No; it moves to compete for the lock and runs only after the notifier exits its synchronized block and it wins the lock.

**Q7: How would you implement producer–consumer today?** With a `BlockingQueue` (`put`/`take`), possibly within an executor.

---

## 7. Quick Revision Summary
- `wait` releases the monitor and waits; `notify` wakes one, `notifyAll` wakes all; all need the monitor held.
- Always `while (!condition) wait();` — spurious wakeups and stolen conditions.
- Change condition + notify under the same lock (avoid missed signals).
- Prefer `notifyAll`; with `Condition`s you can `signal` the right group.
- Real code: `BlockingQueue`, latches, futures.

## 8. References
- `java.lang.Object#wait` Javadoc (spurious wakeups)
- *Java Concurrency in Practice*, Ch. 14 (Building custom synchronizers)
- *Effective Java*, Item 81 (Prefer concurrency utilities to wait and notify)
