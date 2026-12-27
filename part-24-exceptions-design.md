# Part 24 — Exceptions II: throw, throws, Custom Exceptions & Best Practices

> **Prerequisites:** Part 23 and Part 19 (overriding rules).

---

## Overview

Part 23 showed how to *handle* exceptions. This chapter is about *raising* them well: `throw` vs `throws`, designing custom exception types, wrapping and chaining exceptions without losing the root cause, the checked-vs-unchecked design debate, rules for overriding methods that throw, the real cost of exceptions, and the anti-patterns reviewers look for.

## Learning Objectives
1. Use `throw` and `throws` correctly and validate inputs fail-fast.
2. Design a small custom exception hierarchy with useful constructors and context.
3. Translate low-level exceptions into domain exceptions while preserving the cause.
4. Decide between checked and unchecked exceptions for an API.
5. Apply the exception rules for overriding methods.
6. Recognise and fix exception anti-patterns.

---

## 1. `throw` vs `throws`

| | `throw` | `throws` |
|---|---|---|
| What | A **statement** that throws an exception object | A **clause** in a method/constructor signature |
| Where | Inside a method body | After the parameter list |
| Count | One exception object at a time | A comma-separated list of types |
| Purpose | Signal a failure now | Declare checked exceptions the caller must handle |

```java
public void withdraw(long amount) {
    if (amount <= 0) {
        throw new IllegalArgumentException("Amount must be positive, got " + amount);   // throw
    }
    if (amount > balance) {
        throw new InsufficientFundsException(id, amount, balance);
    }
    balance -= amount;
}

public String load(Path path) throws IOException {      // throws: caller must handle IOException
    return Files.readString(path);
}
```

* `throw` accepts any `Throwable` expression; `throw null;` throws a `NullPointerException`.
* The code after an unconditional `throw` is unreachable — the compiler rejects it.
* Declaring unchecked exceptions in `throws` is allowed (and sometimes useful as documentation) but not required. Document them with `@throws` in Javadoc.

### Fail fast: validate at the start
```java
public Order(String id, List<Item> items) {
    this.id = Objects.requireNonNull(id, "id");                       // NPE with a clear message
    if (items.isEmpty()) throw new IllegalArgumentException("Order needs at least one item");
    this.items = List.copyOf(items);
}
```
Standard choices: `IllegalArgumentException` (bad argument), `NullPointerException` via `Objects.requireNonNull` (null where not allowed), `IllegalStateException` (wrong object state for this call), `IndexOutOfBoundsException` (`Objects.checkIndex`), `UnsupportedOperationException` (operation not supported).

---

## 2. Custom Exceptions

Create one when callers need to **distinguish** this failure (catch it specifically, map it to an HTTP status, retry it) or when it carries **domain data**.

```java
// Base type for the application's business errors (unchecked)
public abstract class DomainException extends RuntimeException {
    protected DomainException(String message) { super(message); }
    protected DomainException(String message, Throwable cause) { super(message, cause); }
}

public class InsufficientFundsException extends DomainException {
    private final String accountId;
    private final long requested;
    private final long available;

    public InsufficientFundsException(String accountId, long requested, long available) {
        super("Account %s: requested %d but only %d available".formatted(accountId, requested, available));
        this.accountId = accountId;
        this.requested = requested;
        this.available = available;
    }
    public String getAccountId() { return accountId; }
    public long getRequested() { return requested; }
    public long getAvailable() { return available; }
}

public class OrderNotFoundException extends DomainException {
    public OrderNotFoundException(long orderId) { super("Order " + orderId + " not found"); }
}
```

Guidelines:
* Name it `…Exception`, extend `RuntimeException` (unchecked) or `Exception` (checked) deliberately.
* Provide a message constructor and a **(message, cause)** constructor.
* Put context in fields and in the message (ids, values) — but **never secrets or personal data**.
* Keep the hierarchy shallow: a base type per category (e.g., `DomainException`, `NotFoundException`) is enough for handlers to catch at the right level.
* Exceptions are `Serializable` (via `Throwable`); if you care about serialization across JVMs, declare a `serialVersionUID` and keep fields serializable.
* Reuse standard exceptions when they fit — don't invent `InvalidNumberException` when `IllegalArgumentException` says it.

> **Try it yourself: throw, catch and read your own exception.**
>
> ```java
> public class Bank {
>     static class InsufficientFundsException extends RuntimeException {
>         private final long shortBy;
>         InsufficientFundsException(long requested, long available) {
>             super("Requested " + requested + " but only " + available + " available");
>             this.shortBy = requested - available;
>         }
>         long getShortBy() { return shortBy; }
>     }
>
>     static class Account {
>         private long balance = 1_000;
>         void withdraw(long amount) {
>             if (amount <= 0) throw new IllegalArgumentException("Amount must be positive, got " + amount);
>             if (amount > balance) throw new InsufficientFundsException(amount, balance);
>             balance -= amount;
>         }
>     }
>
>     public static void main(String[] args) {
>         Account acc = new Account();
>         try {
>             acc.withdraw(400);
>             acc.withdraw(900);            // only 600 left
>         } catch (InsufficientFundsException e) {
>             System.out.println(e.getMessage());
>             System.out.println("Short by " + e.getShortBy());
>         }
>     }
> }
> ```
>
> ```text
> Requested 900 but only 600 available
> Short by 300
> ```
>
> `super(message)` passes the message to `RuntimeException`, which stores it for `getMessage()` and for the stack trace. The extra field (`shortBy`) is what makes a custom exception worth writing: the code that catches it can *act* on the data instead of parsing text.


---

## 3. Exception Translation and Chaining

Low-level exceptions (`SQLException`, `IOException`) leak implementation details through your API. Catch them at the boundary of a layer and throw an exception meaningful at the higher level — **always passing the original as the cause**:

```java
public User findById(long id) {
    try {
        return jdbc.queryUser(id);
    } catch (SQLException e) {
        throw new DataAccessFailure("Failed to load user " + id, e);   // e becomes getCause()
    }
}
```
The stack trace then shows both:
```
DataAccessFailure: Failed to load user 42
    at UserRepository.findById(UserRepository.java:18)
    ...
Caused by: java.sql.SQLTransientConnectionException: Connection is not available, request timed out after 30000ms
    at ...
```

Anti-pattern: `throw new DataAccessFailure("Failed: " + e.getMessage());` — the cause and its stack trace are lost, and debugging becomes guesswork.

> **See a real chain.**
>
> ```java
> static int parsePort(String text) {
>     try {
>         return Integer.parseInt(text);
>     } catch (NumberFormatException e) {
>         throw new IllegalStateException("Bad port in config: " + text, e);   // e = the cause
>     }
> }
> // parsePort("80a") with nobody catching it prints:
> ```
>
> ```text
> Exception in thread "main" java.lang.IllegalStateException: Bad port in config: 80a
> 	at Bank.parsePort(Bank.java:24)
> 	at Bank.main(Bank.java:37)
> Caused by: java.lang.NumberFormatException: For input string: "80a"
> 	at java.base/java.lang.NumberFormatException.forInputString(NumberFormatException.java:67)
> 	at java.base/java.lang.Integer.parseInt(Integer.java:565)
> 	...
> ```
>
> The top line gives the meaning ("the config is wrong"), and `Caused by` gives the precise reason. Drop the `, e`, and the `Caused by` section disappears.


Related APIs: `getCause()`, `initCause(cause)` (for exceptions without a cause constructor), `Throwable.getStackTrace()`, and `UncheckedIOException` for wrapping `IOException` (e.g., inside lambdas).

---

## 4. Checked or Unchecked?

| Use **checked** when… | Use **unchecked** when… |
|---|---|
| The caller can reasonably **recover** and you want the compiler to force them to think about it (e.g., a parser library's `ParseException`, `IOException` in a file API) | The failure is a programming error or a violated precondition (`IllegalArgumentException`, `NullPointerException`) |
| The failure is part of the method's contract that callers must handle locally | The caller usually can't do anything locally except let it propagate to a central handler |

In modern backend code (Spring and most frameworks), **unchecked exceptions dominate**:
* Checked exceptions don't compose well with lambdas/streams (`Function` can't throw checked exceptions).
* They force every intermediate layer to declare or wrap exceptions it can't handle.
* Spring translates checked infrastructure exceptions (`SQLException`) into unchecked ones (`DataAccessException`).

But don't overcorrect: a checked exception is a legitimate tool for a library API with recoverable failures. Another option for *expected* business outcomes (e.g., "card declined") is to return a result type — `Optional`, or a sealed `Result` (Part 30) — instead of throwing.

### Checked exceptions and lambdas (preview — lambdas are covered in Part 32, streams in Part 47)
```java
List<Path> paths = ...;
// paths.stream().map(Files::readString)   // compile error: readString throws IOException
paths.stream().map(p -> {
    try { return Files.readString(p); }
    catch (IOException e) { throw new UncheckedIOException(e); }
}).toList();
```

---

## 5. Exceptions and Overriding

An overriding method may throw **fewer, narrower or no** checked exceptions than the overridden method — never new or broader checked ones. Unchecked exceptions are unrestricted.

```java
class Repository        { Data load() throws IOException { … } }
class FileRepository extends Repository {
    @Override Data load() throws FileNotFoundException { … }   // OK: narrower
}
class CacheRepository extends Repository {
    @Override Data load() { … }                                // OK: none
}
class DbRepository extends Repository {
    // @Override Data load() throws SQLException { … }        // COMPILE ERROR: new checked exception
}
```
*Why?* Code written against `Repository` only handles `IOException`; a subclass must not surprise it with a checked exception it didn't prepare for (Liskov, Part 19). The same rule applies to classes implementing interface methods.

---

## 6. The Cost of Exceptions

Creating an exception calls `fillInStackTrace()`, which walks the thread's stack and records each frame. That costs roughly **microseconds**, growing with stack depth (Spring request stacks are often 100+ frames deep). Throwing and catching adds unwinding work. This is negligible for real errors but adds up if exceptions are used for ordinary control flow in hot paths.

When you genuinely need an exception as a cheap signal (rare — e.g., a parser's internal backtracking), disable the stack trace:
```java
public class ControlSignal extends RuntimeException {
    public ControlSignal(String msg) {
        super(msg, null, /* enableSuppression */ false, /* writableStackTrace */ false);
    }
}
```
(Overriding `fillInStackTrace()` to `return this;` is the older way to do the same.)

---

## 7. Anti-Patterns

| Anti-pattern | Why it's bad | Do instead |
|---|---|---|
| `catch (Exception e) { }` | Silently hides failures | Handle, or log and rethrow |
| `catch (Exception e) { e.printStackTrace(); }` in server code | Goes to stderr, not your logs; no context | `log.error("Context", e)` |
| Log **and** rethrow at every layer | The same exception logged five times | Log once, at the boundary that handles it |
| Losing the cause: `new X(e.getMessage())` | Root cause and stack trace lost | `new X("context", e)` |
| Catching `Throwable`/`Error` in business code | Hides `OutOfMemoryError` etc. | Only at outermost boundaries |
| Exceptions for normal flow | Slow, obscures logic | `if` checks, `Optional`, result types |
| Swallowing `InterruptedException` | Breaks thread cancellation | Restore the flag: `Thread.currentThread().interrupt()` (Part 48) |
| Generic `RuntimeException("error")` | Callers can't distinguish failures | Specific types with context |
| Returning `null` to signal failure | NPEs far from the cause | Throw, or return `Optional` |

---

## 8. Interview Notes (Q&A)

**Q1: `throw` vs `throws`?** `throw` is a statement that throws an exception object; `throws` declares, in a signature, the checked exceptions a method may throw so callers must handle them.

**Q2: How do you create a custom exception, and checked or unchecked?** Extend `RuntimeException` (unchecked) or `Exception` (checked), provide message and (message, cause) constructors, and add context fields. Choose checked only if callers can and should recover locally; most application/business exceptions in Spring code are unchecked.

**Q3: What is exception chaining and why does it matter?** Wrapping a low-level exception in a higher-level one while passing it as the *cause*. The stack trace keeps the original (`Caused by:`), so the root cause isn't lost.

**Q4: Overriding rules for exceptions?** The override can't add new or broader checked exceptions; it may narrow them or throw none. Unchecked exceptions are unrestricted.

**Q5: Why are exceptions "expensive"?** Mostly the stack-trace capture at construction. It's microseconds, not milliseconds, but avoid exceptions as routine control flow; for signals, construct them with `writableStackTrace = false`.

**Q6: Can you throw a checked exception from a lambda passed to `stream().map`?** Not directly — `Function.apply` declares no checked exceptions. Wrap it (e.g., `UncheckedIOException`) or use a functional interface that declares it.

**Q7: Does `@Transactional` roll back on a checked exception?** Not by default — only on unchecked exceptions and errors. Use `rollbackFor`.

**Q8: What's wrong with logging and rethrowing at every layer?** Duplicate log entries make incidents harder to read; log once where the exception is finally handled.

---

## 9. Best Practices
1. Validate inputs early with standard exceptions and clear messages.
2. Create custom exceptions only when callers need to distinguish them; include context, never secrets.
3. Always preserve the cause when wrapping.
4. Prefer unchecked exceptions for application code; use checked ones deliberately in library APIs.
5. Handle exceptions at the level that can do something meaningful; let the rest propagate to a central handler.
6. Log once, with the stack trace.
7. Don't use exceptions for expected, frequent outcomes — return `Optional` or a result type.

---

## 10. Backend Perspective

```java
public class OrderNotFoundException extends DomainException { ... }

@RestControllerAdvice
public class ApiExceptionHandler {
    @ExceptionHandler(OrderNotFoundException.class)
    ResponseEntity<ProblemDetail> notFound(OrderNotFoundException e) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, e.getMessage()));
    }
}
```
* Services throw domain exceptions; a single `@RestControllerAdvice` maps them to HTTP responses (Part 68 covers status mapping, transient vs permanent failures and retries).
* `@ResponseStatus(HttpStatus.NOT_FOUND)` on an exception class is a shortcut for simple cases.
* Spring Data's `findById(id).orElseThrow(() -> new OrderNotFoundException(id))` is the idiomatic "not found" pattern.

---

## 11. Quick Revision Summary
- `throw` = statement; `throws` = declaration of checked exceptions.
- Fail fast with `IllegalArgumentException`, `Objects.requireNonNull`, `IllegalStateException`.
- Custom exceptions: specific, with context and (message, cause) constructors; usually unchecked in apps.
- Wrap with the cause; never drop it.
- Overrides: no new/broader checked exceptions.
- Exception cost ≈ stack trace capture (µs); don't use for control flow.
- Log once; restore interrupt status; no empty catches.

## 12. References
- JLS §11.2 (Compile-time checking of exceptions), §8.4.8.3 (overriding and `throws`)
- Javadoc: `Throwable(String, Throwable, boolean, boolean)`
- *Effective Java*, Items 69–77
