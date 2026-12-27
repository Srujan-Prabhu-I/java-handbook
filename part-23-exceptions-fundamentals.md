# Part 23 — Exceptions I: try/catch/finally, the Hierarchy & the Call Stack

> **Prerequisites:** Parts 5 (exceptions primer), 6, 15–19.

---

## Overview

Exceptions are Java's mechanism for signalling and handling errors without cluttering every method with error codes. When something goes wrong, an exception **object** is *thrown*; normal execution stops and the JVM *unwinds* the call stack looking for a matching `catch`. This chapter covers the `Throwable` hierarchy, checked vs unchecked exceptions, `try`/`catch`/`finally` semantics including the tricky `return` cases, multi-catch, try-with-resources (with suppressed exceptions), stack traces, and the exceptions you'll meet most often. Part 24 covers throwing your own exceptions and design best practices.

## Learning Objectives
1. Draw the `Throwable` hierarchy and classify any exception as checked, unchecked or error.
2. Predict control flow through `try`/`catch`/`finally`, including `return` in `try` and `finally`.
3. Use multi-catch and try-with-resources correctly, and explain suppressed exceptions and close order.
4. Read a stack trace, including `Caused by:` chains.
5. Recognise the common runtime exceptions and their root causes.

---

## 1. The `Throwable` Hierarchy

```
                     Throwable
                   /           \
               Error            Exception
          (don't catch)        /          \
   OutOfMemoryError    (checked)       RuntimeException  (unchecked)
   StackOverflowError  IOException       NullPointerException
   ExceptionInInit…    SQLException      IllegalArgumentException → NumberFormatException
   NoClassDefFound…    InterruptedException  IllegalStateException
                       ClassNotFoundException  IndexOutOfBoundsException → ArrayIndexOutOfBoundsException
                       TimeoutException       ArithmeticException, ClassCastException
                                              UnsupportedOperationException, ConcurrentModificationException
```

| Category | Extends | Compiler enforces handling? | Meaning |
|---|---|---|---|
| **Checked exception** | `Exception` but not `RuntimeException` | **Yes** — catch it or declare `throws` | Recoverable conditions outside the program's control (I/O, network, missing file) |
| **Unchecked exception** | `RuntimeException` | No | Usually programming errors or violated preconditions (null, bad index, bad argument) |
| **Error** | `Error` | No | Serious JVM/environment problems the application generally can't recover from |

"Checked" is purely a **compile-time** concept. At runtime, all throwables propagate the same way. (Even checked exceptions can be thrown without declaration via tricks like generic "sneaky throws" — the JVM doesn't check.)

> **What "the compiler enforces it" looks like.** Call a method that declares a checked exception without handling it, and the code doesn't compile:
>
> ```java
> void m() { Files.readString(Path.of("notes.txt")); }   // readString declares IOException
> ```
>
> ```text
> error: unreported exception IOException; must be caught or declared to be thrown
> ```
>
> You have two fixes: catch it (`try { … } catch (IOException e) { … }`), or pass it on to your caller by adding `throws IOException` to `m`. An unchecked exception such as `ArithmeticException` never triggers this error.


---

## 2. `try` / `catch` / `finally`

> The examples in this chapter open files with `Path`/`Files` and `BufferedReader` (preview — Part 62; Part 13 introduced `BufferedReader`). Read them simply as "open a file and read it".

```java
public String readFirstLine(Path path) {
    BufferedReader reader = null;
    try {
        reader = Files.newBufferedReader(path);
        return reader.readLine();
    } catch (NoSuchFileException e) {
        return "";                                   // specific case first
    } catch (IOException e) {
        throw new UncheckedIOException("Cannot read " + path, e);   // translate & keep the cause
    } finally {
        if (reader != null) {
            try { reader.close(); } catch (IOException ignored) { }  // cleanup (try-with-resources does this better)
        }
    }
}
```

* A `try` needs at least one `catch` or a `finally` (or resources).
* **Catch order matters:** the first matching `catch` wins, so put subclasses before superclasses. Putting `catch (IOException e)` before `catch (NoSuchFileException e)` makes the second unreachable — a **compile error**.
* A `catch` that can't possibly be triggered for a **checked** exception (`catch (IOException e)` around code that never throws it) is also a compile error. `catch (Exception e)` is always allowed because it includes unchecked exceptions.

> **The exact error.** With `catch (IOException e)` placed before `catch (NoSuchFileException e)`:
>
> ```text
> error: exception NoSuchFileException has already been caught
> ```
>
> `NoSuchFileException` *is an* `IOException` (a subclass), so the first `catch` already handles it.


### Multi-catch (Java 7)
```java
try {
    process();
} catch (IOException | TimeoutException e) {     // one handler for unrelated types
    log.warn("Transient failure", e);
}
```
* The alternatives must not be subclasses of each other (`catch (IOException | FileNotFoundException e)` doesn't compile).
* `e` is implicitly `final`.

### Precise rethrow
If you catch `Exception e` and rethrow `e` without modifying it, the compiler knows only the checked exceptions the `try` block can actually throw, so the method needs to declare only those.

---

## 3. Stack Unwinding

```java
static void a() { b(); }
static void b() { c(); }
static void c() { int x = 1 / 0; }   // ArithmeticException

public static void main(String[] args) {
    try { a(); }
    catch (ArithmeticException e) { System.out.println("caught in main"); }
}
```

1. The JVM creates the exception object; by default the constructor records the current stack (`fillInStackTrace`).
2. It searches `c`'s exception table for a handler covering that instruction — none — so `c`'s frame is popped (running any `finally` blocks on the way).
3. Same for `b`, then `a`.
4. `main` has a matching `catch`, so execution continues there.
5. If no frame catches it, the thread terminates and the default uncaught-exception handler prints the stack trace to `System.err`. In the `main` thread, the JVM then exits (once no other non-daemon threads are running) with a non-zero status.

The unwinding is driven by each method's **exception table** in the bytecode — `try` itself costs nothing when no exception is thrown.

> **Watch it unwind.** Give `a` and `b` each a `finally` block that prints:
>
> ```java
> static void a() { try { b(); } finally { System.out.println("finally in a"); } }
> static void b() { try { c(); } finally { System.out.println("finally in b"); } }
> static void c() { int x = 1 / 0; }
> // main: try { a(); } catch (ArithmeticException e) { System.out.println("caught in main: " + e.getMessage()); }
> ```
>
> ```text
> finally in b
> finally in a
> caught in main: / by zero
> ```
>
> The innermost frame cleans up first, and the `catch` in `main` runs **last**. By then, `b` and `a` have already finished.


### Reading a stack trace
```
java.lang.IllegalStateException: Order 42 cannot be shipped: status=CANCELLED
    at com.shop.order.Order.ship(Order.java:57)
    at com.shop.order.OrderService.shipOrder(OrderService.java:31)
    at com.shop.api.OrderController.ship(OrderController.java:22)
    ...
Caused by: java.lang.IllegalArgumentException: ...
    at ...
```
* First line: exception class and message.
* `at …` lines: innermost frame first (where it was thrown), then each caller.
* `Caused by:` — the original exception that was wrapped (exception chaining, Part 24). The *root cause* is usually the last `Caused by:`.
* `Suppressed:` entries appear for exceptions suppressed by try-with-resources.

**Helpful NullPointerExceptions (Java 14+, JEP 358):** the message names exactly what was `null`, e.g. *"Cannot invoke "String.length()" because "user.address.city" is null"*.

---

## 4. `finally`: Guarantees and Traps

`finally` runs after the `try` (and any `catch`) **whether the block completes normally, returns, breaks, or throws**. It's for cleanup: releasing locks, closing resources, resetting state.

### `return` in `try` and `finally` — classic output questions

**Trap 1: `finally` runs before the method actually returns.**
```java
static int f() {
    try { return 1; }
    finally { System.out.println("finally"); }
}
// prints "finally", then f() returns 1
```

**Trap 2: changing the returned *variable* in `finally` doesn't change a primitive result.**
```java
static int g() {
    int x = 10;
    try { return x; }      // the VALUE 10 is saved at this point
    finally { x = 20; }    // modifies the variable, not the saved return value
}
// g() returns 10
```
…but mutating an **object** that was returned is visible, because only the reference was saved:
```java
static List<String> h() {
    List<String> list = new ArrayList<>();
    try { return list; }
    finally { list.add("added in finally"); }
}
// h() returns a list containing "added in finally"
```

**Trap 3: `return` in `finally` overrides everything — including exceptions.**
```java
static int k() {
    try { throw new RuntimeException("boom"); }
    finally { return 42; }   // the exception is DISCARDED; k() returns 42
}
```
A `return` (or `break`/`continue`, or a new `throw`) in `finally` silently swallows the original exception or return value. Compilers and linters warn about it — never do it.

**Trap 4: an exception thrown in `finally` replaces the original exception** (the original is lost unless you use try-with-resources, which records it as suppressed).


> **Tested on JDK 25.** `f()` printed `finally` and then returned `1`, `g()` returned `10`, and `k()` returned `42`. The `RuntimeException("boom")` vanished without a trace, which is exactly why a `return` inside `finally` is banned in real code. (The compiler accepts `k()` but warns, `finally clause cannot complete normally`, when you compile with `-Xlint`.)

### When does `finally` not run?
* `System.exit(...)` / `Runtime.halt(...)` is called in the `try` or `catch` (the JVM shuts down; `exit` runs shutdown hooks, not `finally` blocks).
* The JVM process is killed (e.g., `kill -9`, OS out-of-memory killer, power loss) or crashes.
* The thread never leaves the `try` (infinite loop, deadlock).
* A **daemon** thread is still inside the `try` when the JVM exits (Part 48).

An `OutOfMemoryError` or `StackOverflowError` is just a `Throwable`: it unwinds the stack and `finally` blocks *do* run (though the `finally` code itself may fail again if memory or stack is still exhausted).

---

## 5. try-with-resources (Java 7)

Any object implementing `AutoCloseable` (or its subinterface `Closeable`) can be declared in the resource list; it's closed automatically, in **reverse order of declaration**, whether the block succeeds or throws:

```java
try (Connection conn = dataSource.getConnection();               // opened 1st, closed 3rd
     PreparedStatement ps = conn.prepareStatement(sql);           // opened 2nd, closed 2nd
     ResultSet rs = ps.executeQuery()) {                          // opened 3rd, closed 1st
    while (rs.next()) { /* ... */ }
} catch (SQLException e) {
    throw new DataAccessFailure("Query failed", e);
}
```
* Resources are closed **before** the `catch` and `finally` blocks run.
* A resource that is `null` is simply not closed (no NPE).
* Java 9+: you can use an existing **effectively final** variable: `try (reader) { … }`.

### Suppressed exceptions
If the body throws exception A and then `close()` throws exception B, try-with-resources keeps **A** as the primary exception and attaches **B** with `A.addSuppressed(B)`. Nothing is lost:

```java
try (MyResource r = new MyResource()) {
    r.work();                                   // throws IOException("primary")
} catch (IOException e) {
    System.out.println(e.getMessage());         // "primary"
    for (Throwable s : e.getSuppressed())
        System.out.println("suppressed: " + s.getMessage());   // the close() failure
}
```
With a hand-written `finally { r.close(); }`, an exception from `close()` would *replace* the primary exception — the real cause would vanish. This is why try-with-resources is strictly better for cleanup.

> **Try it yourself: close order and suppressed exceptions.** A small resource that announces when it opens and closes, and can fail on close:
>
> ```java
> static class Res implements AutoCloseable {
>     private final String name;
>     private final boolean failOnClose;
>     Res(String name, boolean failOnClose) {
>         this.name = name; this.failOnClose = failOnClose;
>         System.out.println("open " + name);
>     }
>     void work() { throw new IllegalStateException("work failed in " + name); }
>     @Override public void close() {
>         System.out.println("close " + name);
>         if (failOnClose) throw new IllegalArgumentException("close failed in " + name);
>     }
> }
>
> try (Res first = new Res("first", false);
>      Res second = new Res("second", true)) {
>     second.work();
> } catch (IllegalStateException e) {
>     System.out.println("caught: " + e.getMessage());
>     for (Throwable s : e.getSuppressed()) System.out.println("suppressed: " + s.getMessage());
> } finally {
>     System.out.println("finally runs last");
> }
> ```
>
> ```text
> open first
> open second
> close second
> close first
> caught: work failed in second
> suppressed: close failed in second
> finally runs last
> ```
>
> Everything this section claims is visible here: resources close in reverse order, *before* the `catch`, and the close failure is kept as "suppressed" instead of replacing the real error.


### Writing a closeable class (uses `java.util.concurrent.locks.Lock` — preview, Part 53)
```java
public final class Lease implements AutoCloseable {
    private final Lock lock;
    public Lease(Lock lock) { this.lock = lock; lock.lock(); }
    @Override public void close() { lock.unlock(); }   // close() should be idempotent if possible
}
try (Lease l = new Lease(myLock)) { /* critical section */ }
```

---

## 6. Exceptions in Static Initialization

If a static initializer (or static field initializer) throws, the JVM wraps it in **`ExceptionInInitializerError`** and marks the class as unusable. Any later attempt to use the class throws **`NoClassDefFoundError: Could not initialize class X`** — a confusing message whose real cause is the first error, which may be far back in the logs.

```java
class Config {
    static final int PORT = Integer.parseInt(System.getenv("PORT"));   // NPE/NumberFormatException if missing
}
```

---

## 7. Common Exceptions and Their Usual Causes

| Exception | Typical cause | Prevention |
|---|---|---|
| `NullPointerException` | Using a `null` reference; unboxing `null` | Validate inputs, `Objects.requireNonNull`, avoid returning `null` |
| `ArrayIndexOutOfBoundsException` / `StringIndexOutOfBoundsException` / `IndexOutOfBoundsException` | Off-by-one, empty collections | Check bounds, use enhanced `for` |
| `ClassCastException` | Downcasting to the wrong type | `instanceof` / pattern matching |
| `IllegalArgumentException` (incl. `NumberFormatException`) | Bad argument, unparsable text | Validate and report clearly |
| `IllegalStateException` | Calling a method when the object isn't in the right state | State checks |
| `ArithmeticException` | Integer division by zero, `Math.addExact` overflow, `BigDecimal` non-terminating division | Check divisor, use `long`/`BigDecimal` |
| `ConcurrentModificationException` | Modifying a collection while iterating | `Iterator.remove`, `removeIf` (Part 34) |
| `UnsupportedOperationException` | Modifying an immutable collection (`List.of`) | Copy into a mutable collection |
| `NoSuchElementException` | `iterator.next()` / `Optional.get()` / `Scanner.next()` with nothing left | Check `hasNext()`/`isPresent()` |
| `InterruptedException` (checked) | A blocked thread was interrupted | Restore the interrupt flag (Part 48) |
| `StackOverflowError` | Infinite/too-deep recursion | Base cases, iteration |
| `OutOfMemoryError` | Heap/metaspace/direct memory exhausted, leaks | Part 31 |

---

## 8. Performance Notes

* A `try` block costs nothing when no exception is thrown.
* *Throwing* has a cost, dominated by capturing the stack trace — typically microseconds, growing with stack depth (deep framework stacks are common in Spring apps). It's negligible for genuine errors but wasteful as ordinary control flow in hot loops. Part 24 shows how to create cheap exceptions when you need them.
* The JIT may optimize hot implicit exceptions (like repeated NPEs at one site) by throwing a preallocated instance **without a stack trace** — if you see NPEs with no stack trace in logs, run with `-XX:-OmitStackTraceInFastThrow`.

---

## 9. Interview Notes (Q&A)

**Q1: Checked vs unchecked exceptions?** Checked exceptions (subclasses of `Exception` but not `RuntimeException`) must be caught or declared; they model recoverable external failures. Unchecked ones (`RuntimeException` and subclasses) don't need to be declared and usually indicate bugs or precondition violations. `Error`s are serious JVM problems.

**Q2: What does `g()` return?** `int g() { int x = 10; try { return x; } finally { x = 20; } }` → `10`. The return value is evaluated and saved before `finally` runs; changing the variable afterwards doesn't affect it (for objects, mutations are visible because only the reference is saved).

**Q3: What does `k()` return?** `int k() { try { throw new RuntimeException(); } finally { return 42; } }` → `42`; the exception is discarded. Never return from `finally`.

**Q4: When does `finally` not execute?** On `System.exit`/`halt`, JVM crash or kill, an infinite loop/deadlock inside `try`, or a daemon thread still in `try` at JVM exit. It *does* run for `return`, `break`, and any `Throwable`, including `OutOfMemoryError`.

**Q5: What are suppressed exceptions?** In try-with-resources, if the body throws and `close()` also throws, the close exception is attached to the primary one via `addSuppressed` and is available through `getSuppressed()`, instead of replacing it.

**Q6: In what order are try-with-resources resources closed?** Reverse order of declaration, before any `catch`/`finally` runs.

**Q7: Why must you catch `FileNotFoundException` before `IOException`?** Catch clauses are checked in order; a subclass clause after its superclass is unreachable and the compiler rejects it.

**Q8: Can you catch an `Error`? Should you?** You can (`catch (Throwable t)` or `catch (OutOfMemoryError e)`), but generally shouldn't — except at the outermost boundary to log and shut down cleanly. Recovery is rarely possible.

**Q9: What is `ExceptionInInitializerError`, and why do you later see `NoClassDefFoundError`?** An exception escaped a static initializer; the class is marked erroneous, so later uses fail with `NoClassDefFoundError: Could not initialize class`. Look for the first error in the logs.

**Q10: Is `try` expensive?** No; only throwing is, mainly because of stack-trace capture.

---

## 10. Best Practices
1. Catch the most specific exception you can actually handle; let others propagate.
2. Never swallow exceptions silently — at minimum log them with the stack trace (`log.error("msg", e)`).
3. Use try-with-resources for everything closeable.
4. Never `return`, `break` or `throw` from `finally`.
5. Preserve causes when wrapping (`new X("context", e)`) — Part 24.
6. Don't use exceptions for normal control flow.
7. At application boundaries (HTTP handlers, message listeners, `main`), catch broadly, log, and translate into a clean response (Part 68).

---

## 11. Backend Perspective
* In Spring MVC, an exception escaping a controller is routed to a `@ControllerAdvice`/`@ExceptionHandler`, which maps it to an HTTP response (Part 68) — controllers don't need `try/catch` everywhere.
* Spring's `@Transactional` rolls back on **unchecked** exceptions (and `Error`s) by default, but **not** on checked exceptions unless configured (`rollbackFor = Exception.class`). A classic production bug.
* JDBC throws checked `SQLException`; Spring translates it into its unchecked `DataAccessException` hierarchy.
* Always log exceptions with their stack trace; a message-only log line loses the cause chain.

---

## 12. Quick Revision Summary
- `Throwable` → `Error` | `Exception` → `RuntimeException` (unchecked) | everything else (checked).
- First matching `catch` wins; subclasses first; multi-catch with `|`.
- Unwinding pops frames until a handler is found; uncaught → thread dies, trace printed.
- `finally` always runs except exit/halt/kill/infinite loop/daemon at exit; returned primitives are captured before `finally`; `return` in `finally` swallows exceptions.
- try-with-resources: closes in reverse order, before catch/finally; close failures become suppressed exceptions.
- Static initializer failure → `ExceptionInInitializerError`, then `NoClassDefFoundError`.

## 13. References
- JLS §11 (Exceptions), §14.20 (`try` statement), §14.20.3 (try-with-resources)
- JEP 358: Helpful NullPointerExceptions
- *Effective Java*, Items 69–77
