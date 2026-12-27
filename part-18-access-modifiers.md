# Part 18 — Access Modifiers, Encapsulation & Modules

> **Prerequisites:** Parts 2 (packages), 14 and 15. Inheritance-related rules (`protected`) are previewed here and used fully in Part 19.

---

## Overview

Access modifiers decide **who may use a class or member**. They are Java's main tool for **encapsulation**: hiding an object's internals so that only its own code can break its invariants, and keeping a library's public surface small so it can evolve. This chapter covers the four access levels, how the compiler and JVM enforce them, what real encapsulation looks like, how frameworks interact with visibility, and the essentials of the Java Platform Module System (JPMS) that every backend developer runs into.

## Learning Objectives
1. State exactly what `public`, `protected`, package-private and `private` allow — including the subtle `protected` rules.
2. Design classes that protect their invariants (no leaking of mutable internals).
3. Explain compile-time vs runtime enforcement, and binary-compatibility consequences.
4. Know how reflection, Spring proxies and JPA interact with access levels.
5. Understand modules (`exports`, `opens`, `requires`) well enough to fix `InaccessibleObjectException` and `--add-opens` problems.

---

## 1. The Four Access Levels

| Modifier | Same class | Same package | Subclass in another package | Any other code |
| :--- | :---: | :---: | :---: | :---: |
| `public` | ✓ | ✓ | ✓ | ✓ |
| `protected` | ✓ | ✓ | ✓ (through inheritance — see below) | ✗ |
| *(none)* package-private | ✓ | ✓ | ✗ | ✗ |
| `private` | ✓ | ✗ | ✗ | ✗ |

* **Top-level classes** can only be `public` or package-private. Nested classes (Part 20) can use all four.
* **`private`** means "only code inside the same *top-level* class": nested classes of the same outer class can access each other's private members.
* **Package-private** (no keyword) is the default. Packages are *not* hierarchical: `com.app` and `com.app.util` are unrelated packages.
* **`protected`** = package-private **plus** access from subclasses in other packages.

> **Try it yourself: let the compiler enforce it.** Two packages, laid out as in Part 2:
>
> ```java
> // src/com/shop/billing/Account.java
> package com.shop.billing;
>
> public class Account {
>     private long balance;
>     int auditCount;                 // package-private
>     public long getBalance() { return balance; }
> }
>
> class Helper { }                    // package-private class
> ```
>
> ```java
> // src/com/shop/app/Main.java
> package com.shop.app;
>
> import com.shop.billing.Account;
>
> public class Main {
>     public static void main(String[] args) {
>         Account a = new Account();
>         System.out.println(a.getBalance());   // fine: public
>         a.balance = 1_000_000;                // private
>         a.auditCount++;                       // package-private, other package
>         com.shop.billing.Helper h = null;     // package-private class
>     }
> }
> ```
>
> ```text
> > javac -d out src/com/shop/billing/Account.java src/com/shop/app/Main.java
> Main.java:9:  error: balance has private access in Account
> Main.java:10: error: auditCount is not public in Account; cannot be accessed from outside package
> Main.java:11: error: Helper is not public in com.shop.billing; cannot be accessed from outside package
> ```
>
> Learn these two phrasings: *"has private access"* and *"is not public …; cannot be accessed from outside package"*. Move `Main` into `com.shop.billing`, and the last two errors disappear, but `balance` stays private.


### The subtle `protected` rule
In a subclass in a *different* package, a protected instance member may be accessed only through a reference of the subclass's own type (or its subtypes) — not through an arbitrary superclass reference:
```java
package base;
public class Shape { protected int id; }

package shapes;
public class Circle extends base.Shape {
    void demo(Circle other, base.Shape shape) {
        this.id = 1;      // OK — inherited member, via 'this'
        other.id = 2;     // OK — via a Circle reference
        // shape.id = 3;  // COMPILE ERROR: Shape reference from another package
    }
}
```
This prevents one subclass from poking at protected state of unrelated subclasses through the common supertype.

### Overriding and access
An overriding method may **not reduce** visibility (a `public` method can't be overridden as `protected`) — otherwise code holding a supertype reference could call a method the subtype tries to hide (Part 19). It may *widen* it (`protected` → `public`). Interface methods are implicitly `public`, so implementations must be `public`.

---

## 2. Encapsulation in Practice

Making fields `private` is only the start. Encapsulation means the object controls every state change and never hands out a way to bypass its rules.

> **Read the example first.** The example uses a `List` (Part 35), `BigDecimal` (Part 11), and `Item`, a small record with a `price()` method (Part 28). The point doesn't depend on them: **a getter that returns your internal list gives callers the power to change it**. `Collections.unmodifiableList` gives them a read-only window onto the list instead.


```java
// LEAKY: callers can break the invariant "total == sum of item prices"
public class Order {
    private final List<Item> items = new ArrayList<>();
    private BigDecimal total = BigDecimal.ZERO;
    public List<Item> getItems() { return items; }          // caller can items.clear()
    public void setTotal(BigDecimal total) { this.total = total; } // caller can set anything
}

// ENCAPSULATED: behaviour instead of raw setters; read-only views of internals
public class Order {
    private final List<Item> items = new ArrayList<>();
    private BigDecimal total = BigDecimal.ZERO;

    public void addItem(Item item) {
        Objects.requireNonNull(item);
        items.add(item);
        total = total.add(item.price());
    }
    public List<Item> getItems() { return Collections.unmodifiableList(items); } // read-only view
    public BigDecimal getTotal() { return total; }                               // BigDecimal is immutable
}
```

Guidelines:
* Expose **behaviour** (`addItem`, `cancel`, `ship`) rather than setters for every field.
* Never return a direct reference to a **mutable** internal object (`List`, `Date`, arrays). Return an unmodifiable view (`Collections.unmodifiableList`), an immutable copy (`List.copyOf`), or a copy. Likewise, copy mutable objects passed *in* to constructors if the caller could keep modifying them (defensive copies, Part 27).
* Prefer immutable types for fields (`String`, `LocalDate`, `BigDecimal`, records).
* **Getters cost nothing at runtime** — the JIT inlines trivial getters, so there is no performance argument for public fields.

The only common exception: `public static final` constants of immutable types.

---

## 3. Package Design: Package-Private as a Tool

Package-private visibility lets classes in one package collaborate without exposing their internals to the rest of the application:

```java
package com.shop.billing;

public class BillingService {                       // the package's public entry point
    private final InvoiceCalculator calculator = new InvoiceCalculator();
    public Invoice bill(Order order) { return calculator.calculate(order); }
}

class InvoiceCalculator {                           // invisible outside com.shop.billing
    Invoice calculate(Order order) { /* ... */ return null; }
}
```

* Organize code **by feature** (`billing`, `shipping`) rather than by layer (`services`, `repositories`) if you want package-private to be useful.
* **Testing:** tests in the same package (in `src/test/java/com/shop/billing`) can access package-private members; JUnit 5 test classes and methods don't need to be `public`.

---

## 4. How Access Is Enforced

* **Compile time:** `javac` refuses code that references members it can't access.
* **Run time:** the JVM checks access again when it links a reference (e.g., the first time a method call executes). If you compile against version 1 of a library where `getName()` is `public` and run with version 2 where it is `private`, the call fails with **`IllegalAccessError`** — even though your code compiled. Removing a method entirely gives `NoSuchMethodError`. Reducing visibility or removing members of a published API is therefore a **breaking change** (major version under semantic versioning).
* **Reflection** checks access when you call `Field.get`, `Method.invoke`, etc. `setAccessible(true)` can suppress the check — but only where the module system allows it (Section 6).

---

## 5. Frameworks and Visibility

### Spring proxies (`@Transactional`, `@Async`, `@Cacheable`)
Spring implements these annotations with **proxies** (Part 66). By default Spring Boot creates *class-based* (CGLIB) proxies: a generated subclass overrides your method and wraps the call.

* Methods must be **overridable**: not `private`, not `final`, not `static`. A `private` method can't be intercepted, so the annotation silently has no effect.
* **Visibility:** since **Spring Framework 6**, `@Transactional` works on `protected` and package-private methods with class-based proxies; before Spring 6 (and always with interface-based JDK proxies) only `public` methods were intercepted.
* **Self-invocation trap:** a call from one method of the bean to another (`this.save(...)`) does not go through the proxy, so no transaction starts for the inner method — regardless of its visibility. Move the method to another bean or call through the proxy.

### JPA / Hibernate
JPA requires a **no-argument constructor**, which may be `protected` (or package-private for Hibernate). That lets you hide it from application code while the framework can still instantiate entities:
```java
@Entity
public class User {
    @Id @GeneratedValue private Long id;
    private String email;

    protected User() { }                       // for Hibernate only
    public User(String email) {                // for application code; enforces invariants
        this.email = Objects.requireNonNull(email);
    }
}
```
Hibernate reads and writes `private` fields via reflection (field access) — that is allowed because your application runs on the classpath (unnamed module) or opens its packages.

### Jackson
Jackson serializes public getters and public fields by default and can be configured to use private fields (`@JsonAutoDetect`) or constructors (`@JsonCreator`, records).

---

## 6. Modules (JPMS) — What a Backend Developer Needs

Java 9 introduced **modules**: named groups of packages with explicit dependencies and an explicit public API, declared in `module-info.java`:

```java
module com.shop.billing {
    requires java.sql;                        // dependency on another module
    requires transitive com.shop.common;      // consumers of billing also read common
    exports com.shop.billing.api;             // only this package is usable by other modules
    opens com.shop.billing.model to org.hibernate.orm.core;  // allow deep reflection on this package
}
```

Key ideas:
* **Strong encapsulation:** even a `public` class is inaccessible to other modules unless its package is **exported**.
* **`exports` vs `opens`:** `exports` gives compile-time and runtime access to `public` types; `opens` gives runtime **reflective** access, including to `private` members (what frameworks need).
* **Reliable configuration:** missing required modules are detected at startup, and split packages (the same package in two modules) are rejected.
* **The JDK itself is modular** (`java.base`, `java.sql`, `java.net.http`, …). This is the part that affects every application.

### The part you'll actually hit: `InaccessibleObjectException`
Most Spring Boot applications don't declare a `module-info.java`; they run on the **classpath**, where all your code and libraries form the **unnamed module**, which can read every module and whose packages are all open to each other. But the **JDK's** internal packages are strongly encapsulated (fully enforced since Java 17). An old library that reflects into JDK internals fails with:

```
java.lang.reflect.InaccessibleObjectException: Unable to make field private final byte[]
java.lang.String.value accessible: module java.base does not "opens java.lang" to unnamed module
```

Fixes, in order of preference:
1. **Upgrade the library** — modern versions don't need JDK internals.
2. As a stop-gap, open the package explicitly at launch:
   `java --add-opens java.base/java.lang=ALL-UNNAMED -jar app.jar`

Other terms you may see: an **automatic module** is a plain JAR placed on the *module path* (it gets a name derived from the JAR and exports everything); `jlink` builds a trimmed runtime image containing only the modules you need (smaller containers).

**Should you modularize a Spring Boot service?** Usually no: the ecosystem works on the classpath and modules add friction. Modules are most valuable for libraries and for the JDK itself.

---

## 7. Common Bugs

1. **Mutable state leak:** returning an internal `List`/array/`Date` from a getter.
2. **Annotation on a non-interceptable method:** `@Transactional` on a `private` method, or self-invocation, silently does nothing.
3. **Binary incompatibility:** narrowing visibility in a shared library → `IllegalAccessError` in services compiled against the old version.
4. **`protected` fields:** any class in the same package can modify them, bypassing subclass invariants. Keep fields `private` and expose `protected` methods if subclasses need hooks.
5. **Reflection on JDK internals** after upgrading to Java 17+ → `InaccessibleObjectException`.

---

## 8. Interview Notes (Q&A)

1. **Q:** What does `protected` allow? **A:** Access from the same package, plus from subclasses in other packages (through references of the subclass's type).
2. **Q:** Can a top-level class be `private` or `protected`? **A:** No — only `public` or package-private. Nested classes may use any modifier.
3. **Q:** Can an overriding method reduce visibility? **A:** No; it may keep or widen it. Otherwise a caller with a supertype reference could invoke a method the subtype made inaccessible.
4. **Q:** Is encapsulation just "private fields with getters and setters"? **A:** No. It's controlling state changes through meaningful operations that preserve invariants, and not leaking mutable internals. Setters for everything give that control away.
5. **Q:** What happens if a library changes a public method to private and your old compiled code calls it? **A:** It still loads, but the call fails at link time with `IllegalAccessError`.
6. **Q:** Why might `@Transactional` not work? **A:** The method is `private`/`final`/`static` (can't be proxied); it is called from within the same bean (self-invocation bypasses the proxy); or, before Spring 6, the method wasn't `public`. Also: checked exceptions don't trigger rollback by default.
7. **Q:** Why does JPA require a no-arg constructor, and can it be non-public? **A:** The provider instantiates entities reflectively before populating fields. It may be `protected` (package-private also works in Hibernate), so application code can't create half-initialized entities.
8. **Q:** `exports` vs `opens`? **A:** `exports` makes public types usable (compile time and run time). `opens` permits deep reflection (including private members) at run time — needed by frameworks like Hibernate and Jackson.
9. **Q:** What does `--add-opens java.base/java.lang=ALL-UNNAMED` do? **A:** It opens the JDK's `java.lang` package for deep reflection by code on the classpath, working around `InaccessibleObjectException` from libraries that use JDK internals.
10. **Q:** Are getters slower than public fields? **A:** No measurable difference in practice — the JIT inlines them.

---

## 9. Best Practices

1. Make everything as inaccessible as possible: `private` fields, package-private classes by default, `public` only for real API.
2. Expose behaviour, not setters; return read-only views or copies of mutable internals.
3. Use `protected` only for deliberate extension points (template methods), not for fields.
4. Treat changes to `public`/`protected` signatures of shared libraries as breaking changes.
5. Keep `@Transactional`/`@Async` methods non-private, and avoid self-invocation.
6. Prefer upgrading dependencies over `--add-opens`; if you must use it, document why.

---

## 10. Quick Revision Summary

* `public` > `protected` (package + subclasses) > package-private (package) > `private` (top-level class).
* Top-level classes: `public` or package-private only. Overrides can't narrow access.
* Encapsulation = invariants protected by behaviour + no leaking of mutable internals.
* Enforcement at compile time and at link time (`IllegalAccessError`).
* Spring proxies can't intercept private/final/static methods or self-invocation; Spring 6 supports non-public methods with class-based proxies.
* JPMS: `requires`, `exports` (API), `opens` (reflection); classpath apps = unnamed module; JDK internals closed since Java 17 → upgrade libraries or `--add-opens`.

## 11. References
* JLS §6.6 (Access control), §7.7 (Module declarations); JVMS §5.4.4
* JEP 261 (Module System), JEP 403 (Strongly Encapsulate JDK Internals, Java 17)
* Spring Framework reference: Declarative transaction management (proxy behaviour)
* *Effective Java*, Items 15–16
