# Part 22 — Interfaces: Contracts, Default, Static & Private Methods

> **Prerequisites:** Parts 15–21 (especially Part 19 on inheritance and polymorphism).

---

## Overview

An **interface** defines *what* a type can do without saying *how*. A class can implement many interfaces, which is how Java achieves multiple inheritance of **type**. Since Java 8, interfaces can also carry code — `default` and `static` methods — and since Java 9, `private` helper methods. Interfaces are the backbone of the Collections Framework, functional programming (Part 32) and Spring's dependency injection. This chapter covers the classic rules, the modern additions, the diamond-problem resolution rules, and how interfaces compare with abstract classes.

## Learning Objectives
1. Declare and implement interfaces, and know the implicit modifiers.
2. Program to interfaces and explain why it decouples code.
3. Use default, static and private interface methods, and resolve conflicting defaults.
4. Choose between an interface and an abstract class.
5. Recognize marker and functional interfaces.

---

## 1. Declaring and Implementing an Interface

```java
public interface PaymentGateway {
    int MAX_RETRIES = 3;                                  // implicitly public static final

    PaymentResult charge(String customerId, long amountInCents);   // implicitly public abstract
    void refund(String transactionId);
}

public class StripeGateway implements PaymentGateway {
    @Override
    public PaymentResult charge(String customerId, long amountInCents) { /* call Stripe */ return null; }

    @Override
    public void refund(String transactionId) { /* ... */ }
}
```

Implicit modifiers:
| Member | Implicitly |
|---|---|
| Fields | `public static final` (constants) — no instance fields |
| Abstract methods | `public abstract` |
| Nested types | `public static` |

Rules:
* An interface can't be instantiated and has no constructors.
* A class implementing an interface must implement all its abstract methods, **with `public` access** (you can't reduce visibility), or be declared `abstract`.
* An interface can **extend multiple interfaces**: `interface SmartDevice extends Device, Networked { }`.
* A class can `extend` one class and `implement` many interfaces: `class Phone extends Device implements Callable, Camera`.

> **Try it yourself: an interface you can run.** The `PaymentGateway` example needs a `PaymentResult` class that isn't shown. Here is a complete example that needs nothing else:
>
> ```java
> interface Notifier {
>     void send(String to, String message);            // abstract: each class decides HOW
>
>     default void sendAll(String[] recipients, String message) {   // shared code (§4)
>         for (String to : recipients) send(to, message);
>     }
> }
>
> class EmailNotifier implements Notifier {
>     @Override
>     public void send(String to, String message) {
>         System.out.println("EMAIL to " + to + ": " + message);
>     }
> }
>
> class SmsNotifier implements Notifier {
>     @Override
>     public void send(String to, String message) {
>         System.out.println("SMS to " + to + ": " + message);
>     }
> }
>
> public class Reminders {
>     static void remind(Notifier n) {                  // works with ANY Notifier
>         n.sendAll(new String[]{"asha", "ravi"}, "Session at 7 pm");
>     }
>
>     public static void main(String[] args) {
>         remind(new EmailNotifier());
>         remind(new SmsNotifier());
>     }
> }
> ```
>
> ```text
> EMAIL to asha: Session at 7 pm
> EMAIL to ravi: Session at 7 pm
> SMS to asha: Session at 7 pm
> SMS to ravi: Session at 7 pm
> ```
>
> `remind` doesn't know or care which kind of notifier it gets. Adding a `WhatsAppNotifier` later needs no change to `remind`. That's what "programming to an interface" means in §2.
>
> The two errors you'll meet first:
>
> ```text
> class Broken implements Notifier { }
>   -> error: Broken is not abstract and does not override abstract method send(String,String) in Notifier
>
> class Bad implements Notifier { void send(String to, String m) {} }     // forgot public
>   -> error: send(String,String) in Bad cannot implement send(String,String) in Notifier
>        attempting to assign weaker access privileges; was public
> ```
>
> The second error surprises people: interface methods are implicitly `public`, so the implementation must say `public` too.


---

## 2. Programming to an Interface

```java
List<String> names = new ArrayList<>();         // declared type: the interface
Map<String, Integer> counts = new HashMap<>();

public class CheckoutService {
    private final PaymentGateway gateway;        // depends on the contract, not on Stripe
    public CheckoutService(PaymentGateway gateway) { this.gateway = gateway; }
}
```

Benefits:
* **Swappability:** `new LinkedList<>()` or `new PayPalGateway()` can replace the implementation without touching callers.
* **Testability:** inject a fake or mock implementation in unit tests.
* **Restricted surface:** callers can only use what the contract defines.

This is exactly how Spring works: you depend on `PaymentGateway`; Spring picks and injects the implementation (and may wrap it in a proxy).

---

## 3. Multiple Inheritance of Type

```java
interface Readable { String read(); }
interface Writable { void write(String data); }

class FileStore implements Readable, Writable {
    public String read() { return "..."; }
    public void write(String data) { }
}

Readable r = new FileStore();   // a FileStore IS-A Readable
Writable w = new FileStore();   // and IS-A Writable
```

Before Java 8 there was no conflict risk: interfaces had no method bodies, so if two interfaces declared the same abstract method, one implementation satisfied both. With default methods, conflicts are possible — and Java has precise rules for them (Section 5).

---

## 4. Default, Static and Private Methods

### Default methods (Java 8)
A `default` method has a body; implementing classes inherit it and may override it.

```java
public interface PaymentGateway {
    PaymentResult charge(String customerId, long amountInCents);

    default PaymentResult chargeWithRetry(String customerId, long amount) {
        for (int i = 0; i < MAX_RETRIES; i++) {
            PaymentResult r = charge(customerId, amount);   // calls the implementation's method
            if (r.success()) return r;
        }
        return PaymentResult.failed();
    }
}
```

**Why they exist:** *interface evolution.* Java 8 needed to add methods like `forEach`, `stream()`, `removeIf` and `spliterator()` to `Iterable`/`Collection`. Adding abstract methods would have broken every existing implementation in the world; default methods supplied an implementation everyone inherits.

A default method can only use the interface's other methods (it has no fields of its own); that's what keeps interfaces free of state.

### Static methods (Java 8)
Utility or factory methods that belong to the interface:
```java
public interface Comparator<T> {
    int compare(T a, T b);
    static <T extends Comparable<? super T>> Comparator<T> naturalOrder() { /* ... */ return null; }
}
Comparator<String> c = Comparator.naturalOrder();     // called on the interface
List<String> l = List.of("a", "b");                   // List.of is a static interface method
```
Static interface methods are **not inherited** by implementing classes or sub-interfaces: you must call them as `InterfaceName.method()`.

### Private methods (Java 9)
Helpers shared by default/static methods, invisible to implementers:
```java
public interface Auditable {
    default void auditCreate(String who) { log("CREATE", who); }
    default void auditDelete(String who) { log("DELETE", who); }
    private void log(String action, String who) { System.out.println(action + " by " + who); }
}
```

---

## 5. Resolving Conflicts (the Diamond Problem Returns)

When a class inherits the same method signature from several places, Java applies three rules, in order:

1. **Classes win.** A method declared in the class or any superclass takes priority over interface defaults.
2. **The most specific interface wins.** If interface `B extends A` and both provide a default `m()`, `B`'s version wins (it overrides `A`'s).
3. **Otherwise, the class must decide.** If two unrelated interfaces provide the same default, the class must override the method — it may delegate to one of them with `InterfaceName.super.m()`.

```java
interface Engine   { default String start() { return "engine"; } }
interface Electric { default String start() { return "electric"; } }

// Rule 3: compile error unless we override
class HybridCar implements Engine, Electric {
    @Override public String start() { return Engine.super.start() + "+" + Electric.super.start(); }
}

// Rule 1: class method beats interface default
class Vehicle { public String start() { return "vehicle"; } }
class Truck extends Vehicle implements Engine { }
new Truck().start();   // "vehicle"

// Rule 2: more specific interface wins
interface TurboEngine extends Engine { default String start() { return "turbo"; } }
class RaceCar implements Engine, TurboEngine { }
new RaceCar().start(); // "turbo"
```

Note: a default method can never override a method of `Object` (`equals`, `hashCode`, `toString`) — the class's version from `Object` would always win (rule 1), so the compiler forbids it.

> **Tested on JDK 25.** The three cars print `engine+electric`, `vehicle` and `turbo`. Remove the `start()` override from `HybridCar`, and rule 3 is enforced:
>
> ```text
> error: types Engine and Electric are incompatible;
>   class Hybrid inherits unrelated defaults for start() from types Engine and Electric
> ```


---

## 6. Special Kinds of Interfaces

* **Functional interface:** exactly one abstract method (`Runnable`, `Comparator`, `Function`). Can be implemented by a lambda; `@FunctionalInterface` makes the compiler check it (Part 32).
* **Marker interface:** no methods at all; it tags a class with a property the JVM or a library checks with `instanceof` — `Serializable`, `Cloneable`, `RandomAccess`. Annotations are the modern alternative for metadata, but a marker interface still has one advantage: it is a *type*, so it can be checked at compile time.
* **Sealed interface:** restricts which classes may implement it (Part 29).

---

## 7. Interface vs Abstract Class

| | Interface | Abstract class |
|---|---|---|
| Instance fields | No (only constants) | Yes |
| Constructors | No | Yes |
| Method bodies | `default`, `static`, `private` methods | Any |
| Access of members | Methods public (or private helpers) | Any access level |
| Inheritance | A class can implement **many** | A class can extend **one** |
| Models | A capability / role ("can be compared", "can pay") | A shared base with state ("is a kind of report") |
| Evolution | Add defaults without breaking implementers | Add concrete methods freely |

**Guideline:** define types with interfaces; add an abstract class when several implementations share real state or a template algorithm (often both: `AbstractList` implements `List`). Prefer composition when reuse is the only goal (Part 19).

---

## 8. Under the Hood (optional)

* Calls through an interface type compile to `invokeinterface`. HotSpot resolves them via per-class *itables* (interface method tables), which are slower to search than a class's vtable — but the JIT caches the receiver type at each call site, so calls are nearly free when a call site sees one or two implementation classes (**monomorphic/bimorphic**). When a single call site sees **more than two** receiver classes (**megamorphic**), the JIT falls back to a table lookup and can't inline. This is a micro-optimization concern only in very hot code.
* Default methods are ordinary interface methods with code; `InterfaceName.super.m()` compiles to an `invokespecial` of that interface's implementation.

---

## 9. Interview Notes (Q&A)

**Q1: Why were default methods introduced?** To evolve existing interfaces (e.g., add `stream()` and `forEach()` to the collection interfaces in Java 8) without breaking existing implementations.

**Q2: Two interfaces have the same default method; a class implements both. What happens?** Compile error until the class overrides the method; it can call a specific one via `A.super.method()`.

**Q3: A superclass and an interface both provide `m()`. Which one does the subclass get?** The superclass's — classes win over interface defaults.

**Q4: Are static interface methods inherited?** No. Call them on the interface: `Comparator.naturalOrder()`.

**Q5: Can an interface have a constructor or instance fields?** No. Fields are implicitly `public static final`.

**Q6: Interface vs abstract class?** Interfaces define capabilities, support multiple inheritance of type, and carry no instance state; abstract classes can hold state and constructors and allow only single inheritance.

**Q7: What is a marker interface? Give examples.** An interface with no methods used to tag a class: `Serializable`, `Cloneable`, `RandomAccess`.

**Q8: Can you implement an interface method with package-private access?** No — interface methods are public, and overriding can't reduce visibility.

**Q9: Can a default method override `equals`?** No — it would never be selected (class methods win), so it is a compile error.

---

## 10. Best Practices
1. Declare variables, parameters and return types with interfaces (`List`, `Map`, `PaymentGateway`).
2. Keep interfaces small and focused (Interface Segregation Principle).
3. Use default methods for evolution and convenience methods built from abstract ones — not to smuggle in state or heavy logic.
4. Use static interface methods for factories (`List.of`, `Comparator.comparing`).
5. Annotate interfaces meant for lambdas with `@FunctionalInterface`.

---

## 11. Backend Perspective
* **Dependency injection:** Spring injects implementations of your interfaces; with several implementations you choose with `@Qualifier` or `@Primary`, or inject them all as a `List<PaymentGateway>`.
* **Spring Data repositories:** you declare `interface UserRepository extends JpaRepository<User, Long>` and Spring generates the implementation at runtime (a proxy, Part 66). You can add `default` methods to compose repository calls.
* **Ports and adapters:** domain code depends on interfaces (`OrderRepository`, `PaymentGateway`); infrastructure provides implementations — keeping business logic testable.
* **API evolution in shared libraries:** add `default` methods rather than abstract ones to avoid breaking consumers.

---

## 12. Quick Revision Summary
- Interface = contract; fields are constants; abstract methods are public.
- A class implements many interfaces; interfaces extend many interfaces.
- `default` (Java 8): inherited implementation; `static` (Java 8): not inherited; `private` (Java 9): helpers.
- Conflict rules: class wins → most specific interface wins → otherwise override and choose with `X.super.m()`.
- Functional (one abstract method), marker (none), sealed (restricted implementers).
- Interface for types/capabilities; abstract class for shared state/template.

## 13. References
- JLS §9 (Interfaces), §8.4.8 (inheritance rules), §9.4.1
- Oracle Java Tutorials: Default Methods
- *Effective Java*, Items 20 (Prefer interfaces to abstract classes), 21 (Design interfaces for posterity), 41 (Use marker interfaces to define types)
