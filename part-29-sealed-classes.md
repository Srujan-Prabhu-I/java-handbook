# Part 29 — Sealed Classes & Interfaces

> **Prerequisites:** Parts 19 (Inheritance), 22 (Interfaces), 28 (Records).

---

## Overview

Before Java 17 a class was either open to *any* subclass or `final` to all. **Sealed** types (JEP 409, Java 17) sit in between: the author lists exactly which classes may extend or implement the type. The compiler then knows every possible subtype, which enables **exhaustive `switch`** without a `default` (Part 30). Sealed hierarchies are how modern Java models "a value is exactly one of these cases": payment results, order states, API responses, AST nodes, commands and events.

## Learning Objectives
1. Declare sealed classes and interfaces with `permits`.
2. Apply the `final` / `sealed` / `non-sealed` rule to subclasses.
3. Know the location rules (same module/package) and when `permits` can be omitted.
4. Use sealed hierarchies with records and exhaustive pattern matching.
5. Choose between sealed types, enums and open hierarchies.

---

## 1. Syntax

```java
public sealed interface PaymentResult permits Success, Declined, Pending { }

public record Success(String transactionId) implements PaymentResult { }     // records are final
public record Declined(String reason) implements PaymentResult { }
public final class Pending implements PaymentResult {
    private final Instant retryAfter;
    public Pending(Instant retryAfter) { this.retryAfter = retryAfter; }
    public Instant retryAfter() { return retryAfter; }
}
```

Every permitted subclass must declare **one** of:
| Modifier | Meaning |
|---|---|
| `final` | No further subclasses (records and enums are implicitly final) |
| `sealed` | Continues the restriction with its own `permits` list |
| `non-sealed` | Re-opens the hierarchy below that point — anyone may extend it |

```java
public sealed abstract class Vehicle permits Car, Truck, Bike { }
public final class Car extends Vehicle { }
public sealed class Truck extends Vehicle permits DumpTruck, TankerTruck { }
public final class DumpTruck extends Truck { }
public final class TankerTruck extends Truck { }
public non-sealed class Bike extends Vehicle { }       // anyone may extend Bike
```

> **The error when someone isn't on the list.**
>
> ```java
> sealed interface Shape permits Circle, Square { }
> record Circle(double r) implements Shape { }
> record Square(double s) implements Shape { }
> record Triangle(double b, double h) implements Shape { }   // not in permits
> ```
>
> ```text
> error: class is not allowed to extend sealed class: Shape (as it is not listed in its 'permits' clause)
> ```
>
> `Instant` in the `Pending` example is a point in time (Part 61); any field type would do.


### Location rules
* Permitted subclasses must be in the **same module** as the sealed type (or, in the unnamed module — i.e., an ordinary classpath app — the **same package**).
* Each permitted subclass must directly extend/implement the sealed type.
* If all subclasses are declared **in the same source file**, `permits` can be omitted; the compiler infers it:
```java
public sealed interface Expr {
    record Num(int value) implements Expr { }
    record Add(Expr left, Expr right) implements Expr { }
    record Mul(Expr left, Expr right) implements Expr { }
}
```

---

## 2. Why Sealed Types — Exhaustiveness

```java
String describe(PaymentResult r) {
    return switch (r) {
        case Success s  -> "Paid: " + s.transactionId();
        case Declined d -> "Declined: " + d.reason();
        case Pending p  -> "Retry after " + p.retryAfter();
    };                                       // no default needed — the compiler knows all cases
}
```
If someone later adds `record Refunded(...)` to the `permits` list, every such `switch` **fails to compile** until it handles the new case. A `default` branch would silently swallow it — so for sealed hierarchies, deliberately omit `default`.

> **See the compiler catch a missing case.** These `switch` examples use **pattern matching**, which is taught in the next part: `case Success s ->` means "if it's a `Success`, call it `s`". With only `Circle` handled for the `Shape` above:
>
> ```java
> return switch (s) {
>     case Circle c -> "circle";
> };                                  // forgot Square
> ```
>
> ```text
> error: the switch expression does not cover all possible input values
> ```
>
> The evaluator below really does print `14`, since 2 + 3 × 4 = 14.


A recursive example — an expression evaluator:
```java
int eval(Expr e) {
    return switch (e) {
        case Expr.Num n             -> n.value();
        case Expr.Add(var l, var r) -> eval(l) + eval(r);
        case Expr.Mul(var l, var r) -> eval(l) * eval(r);
    };
}
eval(new Expr.Add(new Expr.Num(2), new Expr.Mul(new Expr.Num(3), new Expr.Num(4))));   // 14
```

---

## 3. Design Uses

**1. Closed domain alternatives** (the main use):
```java
sealed interface Notification permits Email, Sms, Push { }
record Email(String to, String subject, String body) implements Notification { }
record Sms(String phone, String text) implements Notification { }
record Push(String deviceToken, String title) implements Notification { }
```

**2. Result types instead of exceptions for expected failures:**
```java
sealed interface Result<T> permits Ok, Err { }
record Ok<T>(T value) implements Result<T> { }
record Err<T>(String message) implements Result<T> { }
```

**3. State machines** where each state carries different data (Part 28 §6).

**4. Restricting extension of an API** you publish — e.g., the JDK's `java.lang.constant.ConstantDesc` is sealed so only JDK types implement it — while still exposing the type publicly.

### Sealed vs enum vs open hierarchy
| | Enum | Sealed hierarchy | Open hierarchy |
|---|---|---|---|
| Number of instances | Fixed constants | Unlimited instances of fixed *types* | Unlimited types |
| Per-case data | Same fields for all constants | Each subtype has its own fields | Any |
| Exhaustive `switch` | Yes | Yes | No |
| Who can add cases | Only the enum author | Only the sealed type's author | Anyone (plugins) |

Rule of thumb: enum for a fixed set of *values* (`PENDING`, `PAID`), sealed types when cases carry *different data*, open interfaces when third parties must add implementations (the Strategy pattern, Spring beans).

### The two kinds of extension
Adding a **new operation** is easy with sealed types (write one more `switch`), but adding a **new case** forces you to update every switch. With classic polymorphism (an abstract method per operation) it's the reverse. Pick the one that matches what changes more often. For data that is processed in many different ways (DTOs, ASTs, events), sealed + switch usually wins.

---

## 4. Reflection, Serialization, Frameworks

* `Class.isSealed()` and `Class.getPermittedSubclasses()` expose the hierarchy at runtime.
* **Jackson** does not automatically discover subtypes from `permits` in the classic 2.x line; you still declare them, typically with `@JsonTypeInfo(use = Id.NAME, property = "type")` and `@JsonSubTypes({...})` on the sealed interface. (Newer Jackson versions add sealed-type detection; check the version you use.)
```java
@JsonTypeInfo(use = JsonTypeInfo.Id.NAME, property = "type")
@JsonSubTypes({ @JsonSubTypes.Type(value = Email.class, name = "email"),
                @JsonSubTypes.Type(value = Sms.class,   name = "sms"),
                @JsonSubTypes.Type(value = Push.class,  name = "push") })
sealed interface Notification permits Email, Sms, Push { }
```
* **JPA** entity inheritance doesn't use sealing; keep sealed hierarchies to DTOs/domain values. (Hibernate proxies need to subclass entities, which conflicts with `final` subclasses.)

---

## 5. Interview Notes (Q&A)

**Q1: What problem do sealed classes solve?** They let a type's author restrict its subtypes to a known list, giving controlled extension and enabling exhaustive pattern matching.

**Q2: What modifiers must permitted subclasses use?** Exactly one of `final`, `sealed` or `non-sealed`.

**Q3: Where must permitted subclasses live?** In the same module, or the same package if the code is in the unnamed module.

**Q4: When can `permits` be omitted?** When all permitted subclasses are declared in the same source file.

**Q5: Why avoid `default` in a switch over a sealed type?** So that adding a new subtype causes compile errors at every unhandled switch instead of silently falling into `default`.

**Q6: Sealed interface vs enum?** Enum: fixed instances with uniform fields. Sealed: fixed set of types, each with its own data, any number of instances.

**Q7: Can a record be a permitted subclass? An enum?** Yes to both (they're implicitly final). Records are the most common choice.

**Q8: What does `non-sealed` do?** It reopens the hierarchy below that subclass so anyone can extend it — while exhaustiveness still works at the sealed level, since every subclass of the non-sealed type is still a subtype of it.

---

## 6. Quick Revision Summary
- `sealed ... permits A, B, C` lists the only allowed direct subtypes.
- Subtypes: `final` / `sealed` / `non-sealed`; same module (or package).
- `permits` optional when all subtypes are in the same file.
- Enables exhaustive `switch` without `default` — the compiler flags new cases.
- Sealed + records = algebraic data types: results, states, events, ASTs.
- Jackson needs `@JsonTypeInfo`/`@JsonSubTypes` for polymorphic JSON.

## 7. References
- JEP 409: Sealed Classes
- JLS §8.1.1.2 (sealed, non-sealed and final classes)
- Brian Goetz, "Data-Oriented Programming in Java" (InfoQ, 2022)
