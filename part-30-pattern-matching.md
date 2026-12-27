# Part 30 — Pattern Matching: `instanceof`, `switch`, Record Patterns

> **Prerequisites:** Parts 5 (switch basics), 28 (Records), 29 (Sealed classes).

---

## Overview

Pattern matching lets you test an object's shape and extract data from it in one step. It arrived in stages: type patterns for `instanceof` (Java 16), patterns in `switch` and record patterns (Java 21), and unnamed patterns `_` (Java 22). Together with records and sealed types they form **data-oriented programming**: model data as plain immutable records, then process it with exhaustive switches. This chapter also shows the **Result type** pattern for expected failures, which you'll meet in validation and service code.

## Learning Objectives
1. Use type patterns with `instanceof` and understand flow scoping.
2. Write pattern `switch` expressions and statements, with guards (`when`) and `case null`.
3. Understand dominance and exhaustiveness rules.
4. Deconstruct records with nested record patterns and `var`.
5. Use unnamed patterns and variables (`_`).
6. Model expected failures with a sealed `Result` type.

---

## 1. Type Patterns with `instanceof` (Java 16)

```java
// Before
if (obj instanceof String) {
    String s = (String) obj;
    System.out.println(s.length());
}

// After
if (obj instanceof String s) {
    System.out.println(s.length());
}
```

**Flow scoping:** the binding `s` is in scope wherever the compiler can prove the test succeeded:
```java
if (obj instanceof String s && s.length() > 3) { ... }     // OK: && only evaluates the right side if matched
// if (obj instanceof String s || s.length() > 3)          // compile error: s may not be bound

if (!(obj instanceof String s)) {
    return;                                               // early exit...
}
System.out.println(s.toUpperCase());                       // ...so s is in scope here
```

A cleaner `equals`:
```java
@Override public boolean equals(Object o) {
    return o instanceof Point p && x == p.x && y == p.y;
}
```

`null instanceof X` is always `false`, so patterns are null-safe.

---

## 2. Pattern Matching for `switch` (Java 21)

```java
String format(Object o) {
    return switch (o) {
        case null                      -> "null";
        case Integer i when i > 100    -> "big int " + i;          // guard
        case Integer i                 -> "int " + i;
        case String s when s.isBlank() -> "blank string";
        case String s                  -> "string " + s;
        case int[] arr                 -> "int array of length " + arr.length;
        default                        -> "something else: " + o;
    };
}
```

### Rules
* **Guards:** `case Type t when condition` — the case matches only if the condition is true.
* **`case null`:** without it, a `switch` on a `null` value throws `NullPointerException` (as switches always have). `case null, default -> ...` combines both.
* **Dominance:** a more general pattern can't precede a more specific one — `case CharSequence cs` before `case String s` is a compile error (the second would be unreachable). Guarded cases go before the unguarded case of the same type.
* **Exhaustiveness:**
  * A switch **expression** must be exhaustive.
  * A switch **statement** that uses patterns or `case null` must also be exhaustive (old-style statements over `int`/`String`/enum constants need not be).
  * Exhaustive means: a `default`, a total pattern (`case Object o`), all constants of an enum, or all permitted subtypes of a sealed type.
* **No fall-through** with `->`; each case is self-contained.

> **Tested on JDK 25.** Calling `format` on a mix of values:
>
> | Input | Result |
> |---|---|
> | `42` | `int 42` |
> | `500` | `big int 500` (the guard matched first) |
> | `"hi"` | `string hi` |
> | `"   "` | `blank string` |
> | `new int[3]` | `int array of length 3` |
> | `3.5` | `something else: 3.5` |
> | `null` | `null` (no NPE, thanks to `case null`) |
>
> Swap the order so that the general case comes first, and the compiler stops you:
>
> ```java
> case CharSequence cs -> "cs";
> case String s        -> "s";        // every String is a CharSequence
> ```
>
> ```text
> error: this case label is dominated by a preceding case label
> ```


### Exhaustive switches over sealed types
```java
sealed interface Shape permits Circle, Square, Rectangle { }
record Circle(double radius) implements Shape { }
record Square(double side) implements Shape { }
record Rectangle(double w, double h) implements Shape { }

double area(Shape s) {
    return switch (s) {                         // no default: compiler checks all 3 are covered
        case Circle c    -> Math.PI * c.radius() * c.radius();
        case Square sq   -> sq.side() * sq.side();
        case Rectangle r -> r.w() * r.h();
    };
}
```
If a case is missing, the code doesn't compile. If a new subclass appears at runtime that the compiled code didn't know about (separate compilation), the JVM throws `MatchException`.

---

## 3. Record Patterns (Java 21)

A record pattern deconstructs a record into its components:
```java
record Point(int x, int y) { }
record Line(Point start, Point end) { }

if (obj instanceof Point(int x, int y)) {
    System.out.println(x + y);
}

// Nested: match and extract in one pattern
double length(Object o) {
    if (o instanceof Line(Point(var x1, var y1), Point(var x2, var y2))) {
        return Math.hypot(x2 - x1, y2 - y1);
    }
    return 0;
}
```
* `var` infers the component type.
* Component patterns can themselves be type patterns, nested record patterns or `var`.
* Record patterns don't match `null` (a `null` `Line` doesn't match, and `Line(null, p)` doesn't match a `Point(...)` sub-pattern).
* Generic records: `case Box(String s)` infers `Box<String>`-compatible types.

> **Tested on JDK 25.** `describe` on `Circle(0)`, `Circle(2)`, `Square(3)`, `Rectangle(4, 4)` and `Rectangle(2, 5)` prints `a point`, `circle r=2.0`, `square 3.0`, `square-ish rectangle` and `rectangle 2.0x5.0`. Each case both **checks the type** and **pulls out the fields**, with no casts or getter calls.


In a switch:
```java
String describe(Shape s) {
    return switch (s) {
        case Circle(double r) when r == 0  -> "a point";
        case Circle(double r)              -> "circle r=" + r;
        case Square(double side)           -> "square " + side;
        case Rectangle(double w, double h) when w == h -> "square-ish rectangle";
        case Rectangle(double w, double h) -> "rectangle " + w + "x" + h;
    };
}
```

---

## 4. Unnamed Patterns and Variables `_` (Java 22)

When you need to match a component but don't use it:
```java
case Rectangle(double w, _) -> "width " + w;          // ignore the height
case Circle _, Square _     -> "regular shape";        // multiple patterns, no bindings

for (Order _ : orders) count++;                        // unused loop variable
try { ... } catch (NumberFormatException _) { ... }    // unused exception
map.forEach((_, v) -> total += v);                     // unused lambda parameter
```
`_` makes intent explicit and avoids "unused variable" warnings.

### Coming next: primitive types in patterns (preview)
Since JDK 23 a preview feature (JEP 455 → 488 → 507 in JDK 25, still preview) lets patterns, `instanceof` and `switch` work with **all primitive types**, including `long`, `float`, `double` and `boolean`, which classic `switch` doesn't accept:
```java
// --enable-preview required
String classify(int status) {
    return switch (status) {
        case 200 -> "ok";
        case int s when s >= 500 -> "server error " + s;   // primitive type pattern with a guard
        case int s -> "other " + s;
    };
}
if (bigValue instanceof byte b) { /* true only if the long fits in a byte without loss */ }
```
`instanceof` with a primitive type tests whether the conversion is **exact** (no information lost) — a safe replacement for manual range checks before narrowing casts. Don't rely on it in production code until it's final.

---

## 5. Patterns vs Polymorphism

Both dispatch on type. Which to use?
* **Polymorphism (an abstract method in each subclass):** best when the behaviour *belongs to* the type and new types are added often (plugins, strategies, Spring beans).
* **Pattern switch:** best when the data is passive (records, DTOs, events, ASTs) and you add new *operations* often, or when the operation belongs to another layer (e.g., mapping a domain result to an HTTP status should not live in the domain record).

```java
// Mapping a domain outcome to HTTP in the web layer:
ResponseEntity<?> toResponse(PaymentResult r) {
    return switch (r) {
        case Success(var txId)     -> ResponseEntity.ok(Map.of("transactionId", txId));
        case Declined(var reason)  -> ResponseEntity.unprocessableEntity().body(Map.of("error", reason));
        case Pending p             -> ResponseEntity.accepted().build();
    };
}
```

---

## 6. Expected Failures: the Result Type ("Railway-Oriented" Style)

> The `map`/`flatMap` methods below take a `Function` and are called with lambdas and method references (`this::ensureNotTaken`, `User::new`) — preview, Part 32. Skim the code now; it reads naturally after Part 32.

Exceptions are for *unexpected* failures. For expected outcomes — invalid input, insufficient balance — a return type that encodes success or failure makes the caller handle both paths:

```java
public sealed interface Result<T> permits Result.Ok, Result.Err {
    record Ok<T>(T value) implements Result<T> { }
    record Err<T>(List<String> errors) implements Result<T> { }

    static <T> Result<T> ok(T value) { return new Ok<>(value); }
    static <T> Result<T> err(String error) { return new Err<>(List.of(error)); }

    default <R> Result<R> map(Function<? super T, ? extends R> f) {
        return switch (this) {
            case Ok<T>(var v)  -> new Ok<>(f.apply(v));
            case Err<T>(var e) -> new Err<>(e);
        };
    }
    default <R> Result<R> flatMap(Function<? super T, Result<R>> f) {
        return switch (this) {
            case Ok<T>(var v)  -> f.apply(v);
            case Err<T>(var e) -> new Err<>(e);
        };
    }
}

Result<Email> parseEmail(String raw) {
    return raw != null && raw.contains("@") ? Result.ok(new Email(raw)) : Result.err("invalid email");
}

Result<User> register(String rawEmail) {
    return parseEmail(rawEmail)              // stays on the "success track"...
        .flatMap(this::ensureNotTaken)       // ...or switches to the "error track" and stays there
        .map(User::new);
}

String message = switch (register(input)) {
    case Result.Ok<User>(var user)    -> "Welcome " + user.email().value();
    case Result.Err<User>(var errors) -> "Failed: " + String.join(", ", errors);
};
```

Use it judiciously: in a typical Spring Boot service, throwing a domain exception that `@RestControllerAdvice` maps to a 4xx (Part 24) is simpler and idiomatic. Result types shine when callers *must* branch on the outcome (batch imports collecting all errors, validation pipelines, domain decisions).

---

## 7. Interview Notes (Q&A)

**Q1: What is flow scoping in `instanceof` patterns?** The binding variable is in scope only where the match is definitely true — e.g., on the right of `&&`, or after an `if (!(x instanceof T t)) return;`.

**Q2: What happens when you switch on `null`?** `NullPointerException`, unless there's a `case null`.

**Q3: What is a guard?** A `when` condition attached to a pattern case: `case Integer i when i > 0`.

**Q4: What is dominance?** A case that matches everything a later case matches makes the later case unreachable — a compile error.

**Q5: When must a switch be exhaustive?** Always for switch expressions; for statements when they use patterns or `case null`.

**Q6: How do sealed types help pattern matching?** The compiler knows all subtypes, so a switch covering them all is exhaustive without `default`, and adding a subtype breaks compilation of non-updated switches.

**Q7: What is a record pattern?** A pattern that deconstructs a record into its components, e.g., `case Point(int x, int y)`; it can nest.

**Q8: What does `_` mean in a pattern?** An unnamed pattern/variable: match but don't bind (Java 22).

**Q9: Pattern matching vs polymorphism?** Polymorphism when behaviour belongs to the types and types are added often; pattern switches when processing passive data in many ways, or when the logic belongs to another layer.

---

## 8. Quick Revision Summary
- `obj instanceof String s` — test + cast + bind; flow-scoped; null → false.
- `switch` patterns: type patterns, guards (`when`), `case null`, dominance, exhaustiveness.
- Expressions always exhaustive; pattern statements too.
- Record patterns deconstruct (nested, `var`); `_` ignores (Java 22).
- Sealed + records + switch = data-oriented programming.
- `Result<T>` for expected failures; exceptions for unexpected ones.

## 9. References
- JEP 394 (instanceof patterns), JEP 441 (switch patterns), JEP 440 (record patterns), JEP 456 (unnamed variables & patterns)
- Scott Wlaschin, "Railway Oriented Programming"
