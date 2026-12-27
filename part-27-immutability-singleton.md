# Part 27 — Immutable Classes & the Singleton Pattern

> **Prerequisites:** Parts 16 (Constructors), 21 (Object class), 26 (`final`).

---

## Overview

An **immutable** object can't change after construction. `String`, `Integer`, `LocalDate`, `BigDecimal` and records with immutable components are all immutable. Immutability makes code easier to reason about, safe to share between threads, and safe to use as `HashMap` keys. A **singleton** is a class with exactly one instance. Both topics are interview staples, and both connect directly to Spring: Spring beans are singletons by default, and they must therefore be stateless or thread-safe.

## Learning Objectives
1. Write a correctly immutable class, including defensive copies.
2. Explain why immutability gives thread safety and safe publication.
3. Distinguish unmodifiable views, unmodifiable copies and deeply immutable data.
4. Implement singletons (eager, lazy holder, double-checked locking, enum) and explain how each can break.
5. Relate both ideas to Spring beans.

---

## 1. Rules for an Immutable Class

```java
public final class Money {                                   // 1. final class: no mutable subclasses
    private final long amountInPaise;                        // 2. private final fields
    private final String currency;

    public Money(long amountInPaise, String currency) {
        if (amountInPaise < 0) throw new IllegalArgumentException("negative amount");
        this.amountInPaise = amountInPaise;
        this.currency = Objects.requireNonNull(currency);
    }

    public long amountInPaise() { return amountInPaise; }     // 3. no setters
    public String currency() { return currency; }

    public Money plus(Money other) {                          // 4. "modifications" return new objects
        if (!currency.equals(other.currency)) throw new IllegalArgumentException("currency mismatch");
        return new Money(amountInPaise + other.amountInPaise, currency);
    }

    @Override public boolean equals(Object o) {
        return o instanceof Money m && amountInPaise == m.amountInPaise && currency.equals(m.currency);
    }
    @Override public int hashCode() { return Objects.hash(amountInPaise, currency); }
}
```

The checklist:
1. Make the class `final` (or make constructors private and expose factories), so no subclass can add mutable state or override accessors.
2. Make all fields `private final`.
3. Provide no setters or other mutators.
4. **Defensive copies** of mutable inputs (in the constructor) and outputs (in accessors).
5. Don't let `this` escape during construction (e.g., registering a listener from the constructor).

(Since Java 16, a **record** gives you 1–3 automatically; you still handle 4 yourself — Part 28.)

> **Try it yourself.** Add a `toString()` to `Money` (for example, rupees and paise), then:
>
> ```java
> Money fee = new Money(50_000, "INR");
> Money total = fee.plus(new Money(1_250, "INR"));
> System.out.println(fee + " -> " + total);      // 500.00 INR -> 512.50 INR
> ```
>
> `plus` gave you a **new** object and left `fee` untouched, just like `String.toUpperCase()` (Part 8) and `BigDecimal.add()` (Part 11). You've been using immutable classes all along; this section shows how to write one.


---

## 2. Defensive Copies

`final` makes the *reference* unchangeable, not the object it points to.

```java
public final class Team {
    private final List<String> members;
    private final Date createdAt;                             // legacy mutable type

    public Team(List<String> members, Date createdAt) {
        this.members = List.copyOf(members);                  // copy in (also rejects nulls)
        this.createdAt = new Date(createdAt.getTime());       // copy in
    }
    public List<String> members() { return members; }         // already unmodifiable — safe to return
    public Date createdAt() { return new Date(createdAt.getTime()); }   // copy out
}
```

Without the copy-in, the caller keeps a reference to the original list and can mutate your object from outside:
```java
List<String> names = new ArrayList<>(List.of("A"));
Team t = new Team(names, new Date());
names.add("Intruder");          // would change t's members if we had stored `names` directly
```

Better still: use immutable types (`LocalDate`/`Instant` instead of `Date`) so no copies are needed.

> **Tested on JDK 25: the leak, and the fix.** Two versions of the class side by side. One stores the caller's list; the other stores `List.copyOf(members)`:
>
> ```java
> List<String> names = new ArrayList<>(List.of("Asha"));
> LeakyTeam leaky = new LeakyTeam(names);   // this.members = members;
> SafeTeam safe   = new SafeTeam(names);    // this.members = List.copyOf(members);
> names.add("Intruder");
> System.out.println(leaky.members() + " " + safe.members());
> // [Asha, Intruder] [Asha]
>
> safe.members().add("x");   // java.lang.UnsupportedOperationException
> ```
>
> The leaky team changed **without any call to its methods**. `List.copyOf` both disconnects the copy and makes it read-only. (`List`, `ArrayList` and `List.of` are Part 35. Here they're just "a list of names".)


### Three levels of "unmodifiable"

| Expression | Can *you* modify it? | Does it change if the source changes? |
|---|---|---|
| `Collections.unmodifiableList(list)` | No (throws `UnsupportedOperationException`) | **Yes** — it's a *view* of `list` |
| `List.copyOf(list)` / `List.of(...)` / `stream.toList()` | No | No — it's an independent copy |
| Deeply immutable | No | No, and the *elements* are immutable too |

`List.copyOf` is **shallow**: if the elements are mutable (`List<StringBuilder>`, `List<Address>` with setters), callers can still mutate the elements. True immutability requires immutable elements (or deep copies).

Also: `List.of`/`List.copyOf` reject `null` elements (NPE), and `List.copyOf` returns the same instance if the argument is already an immutable list — copying is free in that case.

---

## 3. Why Immutability Matters

* **Simplicity:** an object has exactly one state for its entire life — no "who changed this?" debugging.
* **Thread safety for free:** with no writes after construction there are no data races; immutable objects can be shared across threads without locks.
* **Safe publication:** the Java Memory Model guarantees that once a constructor finishes (and `this` didn't escape), any thread that sees the reference sees the correct values of its `final` fields — even if the reference was handed over through a data race (JLS §17.5). Non-final fields have no such guarantee.
* **Safe `HashMap` keys / `HashSet` elements:** the hash code can't change after insertion. A mutable key whose `hashCode` changes is "lost" in the map (Part 40).
* **Caching and sharing:** `Integer.valueOf` caches, the String Pool, `BigInteger.ZERO` — all possible only because the objects are immutable.
* **Failure atomicity:** an operation either creates a new valid object or throws; it can't leave a half-modified object.

**Cost:** a new object per "change". For most code this is negligible (young-generation allocation is very cheap, Part 31). For heavy repeated modification, use a mutable *companion* (`StringBuilder` for `String`) or a builder, then freeze the result.

---

## 4. Builders for Immutable Objects

When there are many optional fields, a builder avoids telescoping constructors:

```java
public final class HttpRequestSpec {
    private final String url;
    private final String method;
    private final Map<String, String> headers;
    private final Duration timeout;

    private HttpRequestSpec(Builder b) {
        this.url = Objects.requireNonNull(b.url, "url");
        this.method = b.method;
        this.headers = Map.copyOf(b.headers);
        this.timeout = b.timeout;
    }
    public static Builder builder(String url) { return new Builder(url); }

    public static final class Builder {
        private final String url;
        private String method = "GET";
        private final Map<String, String> headers = new HashMap<>();
        private Duration timeout = Duration.ofSeconds(10);

        private Builder(String url) { this.url = url; }
        public Builder method(String m) { this.method = m; return this; }
        public Builder header(String k, String v) { headers.put(k, v); return this; }
        public Builder timeout(Duration t) { this.timeout = t; return this; }
        public HttpRequestSpec build() { return new HttpRequestSpec(this); }
    }
}

HttpRequestSpec spec = HttpRequestSpec.builder("https://api.example.com")
        .method("POST").header("Accept", "application/json").build();
```
The builder is mutable; the product is immutable. Lombok's `@Builder` and `@Value` generate this pattern.

"Wither" methods are the other common style for small immutables: `money.withCurrency("USD")` returns a copy with one field changed (like `LocalDate.withYear`).

---

## 5. How `String` Is Immutable (and Why)

* The class is `final`; the internal `byte[] value` is `private final` and never exposed or modified.
* Every "modifying" method (`toUpperCase`, `replace`, `concat`, `substring`) returns a new `String`.

Why it was designed this way:
1. **String Pool:** literals can be shared only if nobody can change them (Part 9).
2. **Security:** class names, file paths, URLs and credentials passed as strings can't be changed after validation.
3. **Hash caching:** `hashCode()` is computed once and cached, making `String` a fast `HashMap` key.
4. **Thread safety:** strings are freely shared across threads.

(Reflection could once hack the internal array; strong encapsulation of JDK internals since Java 16/17 blocks that by default.)

---

## 6. The Singleton Pattern

**Intent:** exactly one instance of a class, with a global access point. Typical uses: configuration, caches, registries, connection-pool managers, loggers.

### 6.1 Eager initialization
```java
public final class AppConfig {
    private static final AppConfig INSTANCE = new AppConfig();
    private AppConfig() { }
    public static AppConfig getInstance() { return INSTANCE; }
}
```
Thread-safe because class initialization is performed by the JVM under a lock, exactly once. It's also effectively lazy: the class is initialized when `getInstance()` is first called (not at JVM startup), unless other static members are accessed first.

### 6.2 Lazy, synchronized (simple but every call locks)
```java
public static synchronized AppConfig getInstance() {
    if (instance == null) instance = new AppConfig();
    return instance;
}
```

### 6.3 Double-checked locking (DCL)
```java
public final class AppConfig {
    private static volatile AppConfig instance;          // volatile is REQUIRED
    private AppConfig() { }

    public static AppConfig getInstance() {
        AppConfig local = instance;                      // one volatile read on the fast path
        if (local == null) {
            synchronized (AppConfig.class) {
                local = instance;
                if (local == null) {
                    instance = local = new AppConfig();
                }
            }
        }
        return local;
    }
}
```
**Why `volatile`?** `instance = new AppConfig()` is three steps: allocate memory, run the constructor, store the reference. Without `volatile`, the compiler/CPU may let another thread observe the stored reference *before* the constructor's writes are visible — it would skip the lock (since `instance != null`) and use a half-constructed object. `volatile` creates a happens-before edge between the write and every later read, forbidding that (Part 50). The local variable is a small optimization: it avoids reading the volatile field twice.

### 6.4 Initialization-on-demand holder (recommended class-based form)
```java
public final class AppConfig {
    private AppConfig() { }
    private static final class Holder {
        static final AppConfig INSTANCE = new AppConfig();
    }
    public static AppConfig getInstance() { return Holder.INSTANCE; }
}
```
`Holder` is initialized only when `getInstance()` first touches it; the JVM's class-initialization lock provides thread safety. Lazy, thread-safe, no `volatile`, no explicit locking.

### 6.5 Enum singleton (most robust)
```java
public enum IdGenerator {
    INSTANCE;
    private final AtomicLong next = new AtomicLong();
    public long nextId() { return next.incrementAndGet(); }
}
IdGenerator.INSTANCE.nextId();
```
*Effective Java* recommends this: the JVM guarantees one instance, and it is immune to the two classic attacks below. Drawback: it can't extend a class (it can implement interfaces) and is eagerly created when the enum initializes.

### 6.6 Ways to break a (class-based) singleton — and fixes

| Attack | How | Fix |
|---|---|---|
| Reflection | `ctor.setAccessible(true); ctor.newInstance()` | Throw from the constructor if an instance already exists; or use an enum (reflection can't instantiate enums) |
| Serialization | Deserializing creates a new object | Add `private Object readResolve() { return getInstance(); }`; or use an enum |
| Cloning | `clone()` if the class is `Cloneable` | Don't implement `Cloneable` (or throw `CloneNotSupportedException`) |
| Multiple class loaders | Each loader that loads the class gets its own static | "One per class loader" is inherent — relevant in app servers/plugin systems |

### 6.7 Problems with singletons
* **Global mutable state** hidden behind a static call makes code hard to test (you can't easily substitute a fake) and couples classes invisibly.
* **Lifetime** is the whole application; resources can't be reset between tests.

That is why modern applications prefer **dependency injection**: the container creates one instance and passes it to whoever needs it.

---

## 7. Spring Perspective

* A Spring bean's default scope is **singleton** — one instance *per application context*, not per JVM or class loader, and created by the container, not via a private constructor + static method. Your classes stay ordinary and testable (just call `new` in unit tests).
* Because one instance serves every request thread concurrently, **singleton beans must be stateless** (or hold only thread-safe/immutable state). A classic bug:
```java
@Service
public class ReportService {
    private int processedCount;                   // shared by ALL request threads — data race
    private SimpleDateFormat fmt = new SimpleDateFormat("yyyy-MM-dd");   // not thread-safe!
    ...
}
```
Fix: keep per-request data in local variables or parameters; use `AtomicInteger` for counters; use immutable `DateTimeFormatter` instead of `SimpleDateFormat`.
* Use constructor injection with `final` fields — the bean's dependencies are then immutable references, safely published.
* Configuration properties: bind to immutable records with `@ConfigurationProperties` (constructor binding).

---

## 8. Interview Notes (Q&A)

**Q1: How do you create an immutable class?** `final` class, `private final` fields, no setters, validate in the constructor, defensively copy mutable inputs and outputs, don't leak `this`.

**Q2: Is a class with only `final` fields immutable?** Not necessarily — a `final List` field still points to a mutable list, and a non-final class can be subclassed with mutable behaviour.

**Q3: `Collections.unmodifiableList` vs `List.copyOf`?** The first is a read-only *view* that reflects changes in the backing list; the second is an independent unmodifiable copy. Both are shallow.

**Q4: Why are immutable objects thread-safe?** No state changes after construction means no data races; `final` field semantics also guarantee other threads see fully constructed values.

**Q5: Why is `String` immutable?** Pooling, security, cached hash codes and thread safety.

**Q6: Why does double-checked locking need `volatile`?** Without it, another thread can see a non-null reference to an object whose constructor writes aren't yet visible. `volatile` establishes happens-before.

**Q7: Best way to implement a singleton?** Enum (robust against reflection and serialization) or the holder idiom (lazy, no synchronization). In Spring apps: just a singleton-scoped bean.

**Q8: How can a singleton be broken?** Reflection, serialization, cloning, multiple class loaders. Fixes: constructor guard, `readResolve`, no `Cloneable`, or use an enum.

**Q9: Are Spring singleton beans thread-safe?** Not automatically. Spring only guarantees one instance; you must avoid mutable shared fields.

**Q10: Is immutability bad for performance?** Usually not — short-lived objects are cheap, and immutability enables caching and lock-free sharing. For heavy iterative modification use a mutable builder (`StringBuilder`) and freeze at the end.

---

## 9. Quick Revision Summary
- Immutable: final class, private final fields, no setters, defensive copies, no `this` escape.
- `unmodifiableList` = view; `List.copyOf` = copy; both shallow.
- Benefits: thread safety, safe publication, safe map keys, caching; cost: new object per change.
- Builders/withers create immutable objects with many fields.
- Singletons: eager, synchronized, DCL (`volatile`!), holder idiom, enum (best).
- Break singletons via reflection/serialization/cloning/class loaders.
- Spring beans are singletons per context → keep them stateless.

## 10. References
- *Effective Java*, Items 3 (Singleton), 17 (Minimize mutability), 50 (Defensive copies), 83 (Lazy initialization)
- JLS §17.5 (final field semantics)
- *Java Concurrency in Practice*, Ch. 3 (Sharing objects), 16.2 (Safe publication)
