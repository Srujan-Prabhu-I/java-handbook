# Part 26 — Enums, POJOs, JavaBeans & `final`

> **Prerequisites:** Parts 15–22.

---

## Overview

This chapter covers three tools for *restricting* types:
- **Enums** restrict a type to a fixed set of named instances (`OrderStatus.PAID`), with full class power: fields, constructors, methods, and per-constant behaviour.
- **POJOs and JavaBeans** are conventions for plain data-carrying classes that frameworks (Jackson, Hibernate, Spring) know how to read and populate.
- **`final`** prevents reassignment (variables), overriding (methods) and extension (classes).

## Learning Objectives
1. Replace "int constants" with enums and use enum fields, constructors, methods and constant-specific bodies.
2. Use `values()`, `valueOf()`, `ordinal()`, `name()`, `switch` and `==` correctly with enums.
3. Persist and serialize enums safely.
4. Distinguish POJO, JavaBean, DTO and entity.
5. Apply `final` to variables, parameters, fields, methods and classes, and know what it does and doesn't guarantee.

---

## 1. Why Enums

```java
// The "int enum" anti-pattern
public static final int STATUS_PENDING = 0;
public static final int STATUS_PAID = 1;
void update(int status) { }        // update(42) compiles; printing shows "1", not "PAID"

// Enum
public enum OrderStatus { PENDING, PAID, SHIPPED, DELIVERED, CANCELLED }
void update(OrderStatus status) { } // only valid constants (or null) can be passed
```

An enum is a special **class** whose only instances are the declared constants. Each constant is a `public static final` field holding a singleton instance, created when the enum class is initialized. Enums implicitly extend `java.lang.Enum` (so they can't extend anything else) and are implicitly `final` (except constants with bodies, below).

> **Try it yourself: your first enum.**
>
> ```java
> public class Days {
>     enum Day { MON, TUE, WED, THU, FRI, SAT, SUN }
>
>     enum Size {
>         SMALL(200), MEDIUM(350), LARGE(500);   // each constant calls the constructor
>
>         private final int ml;
>         Size(int ml) { this.ml = ml; }
>         int ml() { return ml; }
>     }
>
>     static boolean isWeekend(Day d) {
>         return d == Day.SAT || d == Day.SUN;       // compare enums with ==
>     }
>
>     public static void main(String[] args) {
>         Day today = Day.WED;
>         System.out.println(today);                 // WED
>         System.out.println(today.ordinal());       // 2 (counting from 0)
>         System.out.println(isWeekend(today));      // false
>
>         for (Day d : Day.values()) {               // every constant, in order
>             System.out.print(d + (isWeekend(d) ? "* " : " "));
>         }
>         System.out.println();                      // MON TUE WED THU FRI SAT* SUN*
>
>         String type = switch (today) {             // Part 5: arrow switch
>             case SAT, SUN -> "weekend";
>             default -> "weekday";
>         };
>         System.out.println(type);                  // weekday
>
>         Size s = Size.valueOf("LARGE");            // text -> constant
>         System.out.println(s + " = " + s.ml() + " ml");   // LARGE = 500 ml
>     }
> }
> ```
>
> `Day.valueOf("Monday")` fails with `IllegalArgumentException: No enum constant Days.Day.Monday`: the text must match a constant's name exactly. The bigger examples in the next sections use `Map`, `Optional`, `EnumSet` and `EnumMap` (Parts 39, 44 and 46). For now, read them as "a lookup table" and "a set of constants".


---

## 2. Built-in Methods

```java
OrderStatus s = OrderStatus.PAID;
s.name();                          // "PAID"   (exact declared name)
s.toString();                      // "PAID"   (overridable — don't rely on it for parsing)
s.ordinal();                       // 1        (position in the declaration)
OrderStatus.valueOf("SHIPPED");    // SHIPPED
// OrderStatus.valueOf("shipped"); // IllegalArgumentException — case-sensitive
// OrderStatus.valueOf(null);      // NullPointerException
OrderStatus[] all = OrderStatus.values();   // a NEW array copy on every call
s.compareTo(OrderStatus.SHIPPED);  // negative — enums compare by ordinal
s.getDeclaringClass();             // OrderStatus.class
```

* **Compare enums with `==`.** There is exactly one instance per constant, so `==` is correct, null-safe (`status == OrderStatus.PAID` doesn't throw when `status` is null) and checked at compile time.
* `values()` clones its internal array each call (so callers can't corrupt it). In hot loops, cache it: `private static final OrderStatus[] VALUES = values();`.
* Safe parsing from user input: wrap `valueOf` in a try/catch, or build a lookup map (below).

---

## 3. Enums with Fields, Constructors and Methods

```java
public enum Currency {
    INR("₹", 2), USD("$", 2), JPY("¥", 0);

    private final String symbol;
    private final int fractionDigits;

    Currency(String symbol, int fractionDigits) {      // implicitly private
        this.symbol = symbol;
        this.fractionDigits = fractionDigits;
    }
    public String symbol() { return symbol; }
    public int fractionDigits() { return fractionDigits; }

    private static final Map<String, Currency> BY_SYMBOL = new HashMap<>();
    static {
        for (Currency c : values()) BY_SYMBOL.put(c.symbol, c);   // build lookup after constants exist
    }
    public static Optional<Currency> fromSymbol(String s) { return Optional.ofNullable(BY_SYMBOL.get(s)); }
}
```
* Constructors are always private (you can't `new` an enum — `IllegalArgumentException: Cannot reflectively create enum objects` even via reflection).
* Constants must come first, followed by `;` if anything else follows.
* An enum constructor **cannot access the enum's static fields** (they aren't initialized yet when constants are being constructed) — build lookup maps in a `static` block, as above.

> **In plain words.** The `static { … }` block runs once, when the enum is first used (Part 1), and fills the lookup map. `Optional<Currency>` means "maybe a currency, maybe nothing" (Part 46). It's a safer return value than `null` when the symbol is unknown.


### Constant-specific behaviour
```java
public enum Operation {
    PLUS("+")  { public double apply(double x, double y) { return x + y; } },
    MINUS("-") { public double apply(double x, double y) { return x - y; } },
    TIMES("*") { public double apply(double x, double y) { return x * y; } };

    private final String symbol;
    Operation(String symbol) { this.symbol = symbol; }
    public abstract double apply(double x, double y);
}
Operation.TIMES.apply(3, 4);   // 12.0
```
Each constant with a body is an anonymous subclass of the enum. This replaces `switch` statements spread through the codebase (Strategy pattern). Enums can also **implement interfaces**: `enum Operation implements DoubleBinaryOperator`.

---

## 4. Enums and `switch`

```java
String label = switch (status) {          // switch expression (Java 14+)
    case PENDING, PAID -> "In progress";
    case SHIPPED       -> "On the way";
    case DELIVERED     -> "Done";
    case CANCELLED     -> "Cancelled";
};                                        // exhaustive: no default needed when every constant is covered
```
* Use unqualified constant names in `case` labels (`case PAID`, not `case OrderStatus.PAID` — allowed qualified only since Java 21).
* A switch **expression** covering all constants needs no `default`; if a new constant is added and the code isn't recompiled, the JVM throws `MatchException` (Java 21+; `IncompatibleClassChangeError` before) — and when it *is* recompiled, the compiler flags the missing case. That's a reason to omit `default` in expressions over enums.
* Switching on a `null` enum throws `NullPointerException` (unless you add `case null`, Java 21).

---

## 5. Enum Utilities and Patterns

* **`EnumSet`** — a `Set` of enum constants implemented as a bit vector (extremely fast and compact): `EnumSet.of(PAID, SHIPPED)`, `EnumSet.range(PAID, DELIVERED)`, `EnumSet.complementOf(set)`, `EnumSet.allOf(OrderStatus.class)`. Use it instead of bit flags.
* **`EnumMap`** — a `Map` keyed by an enum, backed by an array indexed by ordinal (Part 44).
* **State machines:**
```java
public enum OrderStatus {
    PENDING, PAID, SHIPPED, DELIVERED, CANCELLED;
    private static final Map<OrderStatus, Set<OrderStatus>> ALLOWED = new EnumMap<>(OrderStatus.class);
    static {
        ALLOWED.put(PENDING, EnumSet.of(PAID, CANCELLED));
        ALLOWED.put(PAID, EnumSet.of(SHIPPED, CANCELLED));
        ALLOWED.put(SHIPPED, EnumSet.of(DELIVERED));
        ALLOWED.put(DELIVERED, EnumSet.noneOf(OrderStatus.class));
        ALLOWED.put(CANCELLED, EnumSet.noneOf(OrderStatus.class));
    }
    public boolean canTransitionTo(OrderStatus next) { return ALLOWED.get(this).contains(next); }
}
```
* **Singleton:** a single-constant enum is the simplest thread-safe, serialization-safe and reflection-safe singleton (Part 27): `enum Registry { INSTANCE; … }`.

---

## 6. Persisting and Serializing Enums

* **Never persist `ordinal()`**: inserting a constant in the middle renumbers everything after it, silently corrupting stored data. In JPA use `@Enumerated(EnumType.STRING)` (the default `ORDINAL` is a trap), or a stable custom code with an `AttributeConverter`.
* Renaming a constant breaks stored `name()` values too — if names may change, store an explicit stable code field.
* **Jackson** writes enums as their `name()` by default; customize with `@JsonValue` (on a code accessor) and `@JsonCreator` (for parsing), or enable case-insensitive parsing.
* Java serialization writes enums by name and deserializes to the existing constant (never a duplicate) — another reason enum singletons are safe.

---

## 7. POJO, JavaBean, DTO, Entity

| Term | Meaning |
|---|---|
| **POJO** (Plain Old Java Object) | An ordinary class that doesn't extend or implement framework types. Just fields and methods. |
| **JavaBean** | A POJO following conventions: public no-arg constructor, private properties exposed via `getX()`/`isX()`/`setX()`, usually `Serializable`. Tools discover "properties" from these method names. |
| **DTO** (Data Transfer Object) | A class whose job is carrying data across a boundary (HTTP JSON, messages). Today usually a **record** (Part 28). |
| **Entity** | A persistent domain object mapped to a database table (JPA `@Entity`), with identity and a lifecycle; usually mutable with a protected no-arg constructor. |

**Jackson and DTOs:** Jackson can (de)serialize records (2.12+), classes with getters/setters, classes with `@JsonCreator` constructors, and even **public fields** (they are auto-detected by default). The JavaBean convention isn't required anymore — choose records for immutable DTOs. Getter naming still matters for classes: `getFirstName()` ↔ JSON property `firstName`; a `boolean` field `active` with `isActive()` ↔ `active`.

---

## 8. `final`

| Applied to | Meaning |
|---|---|
| Local variable / parameter | Can be assigned only once. (Effectively final variables are those never reassigned even without the keyword — lambdas and inner classes may capture them.) |
| Instance field | Must be assigned exactly once, by the end of every constructor (or in its initializer). |
| Static field | Assigned once, in its initializer or a static block. `static final` + constant value = compile-time constant, inlined into callers. |
| Method | Can't be overridden. |
| Class | Can't be extended (`String`, `Integer`, records, enums). |

What `final` does **not** do: make the referenced object immutable.
```java
final List<String> names = new ArrayList<>();
names.add("Alice");               // allowed — the list is mutable
// names = new ArrayList<>();     // not allowed — the reference is final
```

Why use it:
* **Fields:** communicates intent, catches accidental reassignment, and gives **safe publication** — other threads are guaranteed to see the correctly constructed values of `final` fields once the constructor finishes (provided `this` didn't escape), without synchronization (Part 50). Immutable classes rely on this.
* **Classes:** prevents subclasses from breaking invariants (security-sensitive or value classes).
* **Methods:** protects template methods and methods called from constructors.

Performance: `final` on methods/classes is not a meaningful optimization today — the JIT inlines non-final methods when only one implementation is loaded. Use it for design, not speed. (Static final constants, however, are folded into callers at compile time — changing such a constant in a library requires recompiling users.)

---

## 9. Interview Notes (Q&A)

**Q1: How do enums differ from integer constants?** Type safety (only declared constants can be passed), readable `toString`, namespacing, fields and behaviour per constant, usable in `switch`, `EnumSet`/`EnumMap`, and singleton guarantees.

**Q2: Can an enum extend a class? Implement an interface?** It can't extend (it already extends `Enum`), but it can implement interfaces.

**Q3: Can you create an enum instance with `new` or reflection?** No. Constructors are private, and reflection is explicitly blocked.

**Q4: Is `==` safe for enums?** Yes — each constant is a single instance, and `==` is null-safe and compile-time checked.

**Q5: Why shouldn't you store `ordinal()` in a database?** Reordering or inserting constants changes ordinals, corrupting existing data. Store the name (`EnumType.STRING`) or an explicit code.

**Q6: What happens with `OrderStatus.valueOf("paid")`?** `IllegalArgumentException` — matching is exact and case-sensitive.

**Q7: Why can't an enum constructor read a static field of the same enum?** Constants are constructed during static initialization, before other static fields are initialized; the compiler forbids access to avoid seeing uninitialized values.

**Q8: What does `final` on a reference variable guarantee?** Only that the variable can't be reassigned; the object it points to can still change.

**Q9: Difference between `final`, `finally` and `finalize`?** `final`: modifier preventing reassignment/overriding/extension. `finally`: block that always runs after `try`. `finalize()`: deprecated-for-removal `Object` method once called by the GC before reclaiming an object.

**Q10: POJO vs JavaBean?** Every JavaBean is a POJO; a JavaBean additionally follows conventions (no-arg constructor, private fields, getters/setters) so tools can discover its properties.

---

## 10. Best Practices
1. Use enums for any fixed set of values; give them fields instead of parallel `switch`es elsewhere.
2. Compare with `==`; use `EnumSet`/`EnumMap` for sets/maps of constants.
3. Persist names or explicit codes, never ordinals.
4. Prefer records for DTOs; keep entities as classes.
5. Make fields `final` wherever possible; make classes `final` unless designed for extension.

---

## 11. Quick Revision Summary
- Enum = class with a fixed set of singleton instances; extends `Enum`, implicitly final; private constructors.
- `name()`, `ordinal()`, `valueOf()` (case-sensitive, throws), `values()` (copies).
- Constant-specific bodies implement Strategy; enums can implement interfaces; `switch` over enums can be exhaustive.
- `EnumSet` (bit vector), `EnumMap` (array); single-constant enum = best singleton.
- Persist with `EnumType.STRING`, never ordinal.
- POJO ⊇ JavaBean; DTO = data across boundaries (records); entity = persistent identity.
- `final`: no reassignment / no override / no subclass; doesn't make objects immutable; `final` fields give safe publication.

## 12. References
- JLS §8.9 (Enum classes), §4.12.4 (final variables), §17.5 (final field semantics)
- *Effective Java*, Items 34–38 (Enums), 17 (Minimize mutability)
- Jakarta Persistence: `@Enumerated`
