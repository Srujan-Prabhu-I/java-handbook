# Part 28 — Records & Value Objects

> **Prerequisites:** Parts 21 (equals/hashCode), 26 (POJOs/DTOs), 27 (Immutability).

---

## Overview

A **record** (Java 16) is a concise, transparent carrier for immutable data. You declare the components; the compiler generates the constructor, accessors, `equals`, `hashCode` and `toString`. Records are now the default choice for DTOs, API request/response bodies, query projections, events and small **value objects** such as `Email`, `Money` or `OrderId`. This chapter covers the full record feature set and then the design technique that makes records powerful: **parse, don't validate**.

## Learning Objectives
1. Declare records and know exactly what the compiler generates.
2. Use compact, canonical and custom constructors for validation and normalization.
3. Know the restrictions on records and why they exist.
4. Use records with generics, interfaces, nested/local declarations and pattern matching.
5. Model value objects that make invalid states unrepresentable.
6. Use records with Jackson, Spring and JPA appropriately.

---

## 1. From 40 Lines to 1

```java
public record Point(int x, int y) { }
```
generates:
* `private final int x; private final int y;`
* a **canonical constructor** `Point(int x, int y)`
* accessors `x()` and `y()` (no `get` prefix)
* `equals` comparing all components (primitives as if by the wrapper's `compare` method — so `NaN` equals `NaN` for `double` components — and references with `Objects.equals`)
* `hashCode` combining all components
* `toString` → `Point[x=1, y=2]`

```java
var p = new Point(1, 2);
p.x();                               // 1
p.equals(new Point(1, 2));           // true — value-based equality
Set.of(p).contains(new Point(1, 2)); // true — safe as a map key / set element
```

A record class is implicitly `final` and extends `java.lang.Record`.

> **Try it yourself: compare with Part 21.** In Part 21 you wrote `Point` by hand: about 25 lines for fields, constructor, `equals`, `hashCode` and `toString`. The one-line record gives the same behaviour:
>
> ```java
> record Point(int x, int y) { }
>
> Point p = new Point(1, 2);
> System.out.println(p);                          // Point[x=1, y=2]
> System.out.println(p.x() + " " + p.y());        // 1 2
> System.out.println(p.equals(new Point(1, 2)));  // true  — compares values
> System.out.println(p == new Point(1, 2));       // false — still two objects
> ```
>
> Records are immutable. Trying to change a component from outside gives `error: x has private access in Point`: the field is `private final`, so the only way in is the accessor `x()`. (`Set.of(...)` in the snippet above is Part 41.)


---

## 2. Constructors

### Compact canonical constructor (validation and normalization)
```java
public record Email(String value) {
    public Email {                                   // no parameter list
        Objects.requireNonNull(value, "email");
        value = value.strip().toLowerCase();         // reassign the PARAMETER
        if (!value.matches("^[^@\\s]+@[^@\\s]+\\.[^@\\s]+$"))
            throw new IllegalArgumentException("Invalid email: " + value);
    }                                                // fields are assigned automatically here
}
```
The compact constructor runs *before* the implicit field assignments, so you validate or normalize the parameters and the compiler assigns `this.value = value` at the end. You can't assign `this.value` yourself in a compact constructor.

> **Tested on JDK 25.**
>
> ```java
> System.out.println(new Email("  Asha@Example.COM ").value());  // asha@example.com
> System.out.println(new Email("Asha@Example.COM"));             // Email[value=asha@example.com]
> new Email("not-an-email");
> // IllegalArgumentException: Invalid email: not-an-email
> ```
>
> The normalisation (`strip`, `toLowerCase`) ran *before* the field was assigned. Every `Email` that exists is therefore valid and lowercase, and no code anywhere needs to check it again. The regex is from Part 12 §12.


### Explicit canonical constructor
```java
public record Range(int lo, int hi) {
    public Range(int lo, int hi) {
        if (lo > hi) throw new IllegalArgumentException(lo + " > " + hi);
        this.lo = lo;
        this.hi = hi;
    }
}
```
Same effect, more verbose. Use the compact form.

### Additional constructors and static factories
```java
public record Range(int lo, int hi) {
    public Range(int single) { this(single, single); }           // must delegate to the canonical one
    public static Range of(int lo, int hi) { return new Range(Math.min(lo, hi), Math.max(lo, hi)); }
}
```
Any non-canonical constructor must call another constructor with `this(...)` first, so validation in the canonical constructor can't be bypassed.

### Defensive copies
A record is only *shallowly* immutable:
```java
public record Order(String id, List<String> items) {
    public Order {
        items = List.copyOf(items);       // otherwise the caller can still mutate our list
    }
}
```
Do this for every mutable component (lists, maps, arrays, `Date`). Array components are especially awkward: generated `equals` compares arrays by **reference**, so prefer `List` over arrays in records.

---

## 3. What Else You Can Put in a Record

```java
public record Money(long paise, String currency) implements Comparable<Money> {
    public static final Money ZERO_INR = new Money(0, "INR");     // static fields: OK
    public Money {
        if (paise < 0) throw new IllegalArgumentException("negative");
        Objects.requireNonNull(currency);
    }
    public Money plus(Money o) {                                   // instance methods: OK
        requireSameCurrency(o);
        return new Money(paise + o.paise, currency);
    }
    private void requireSameCurrency(Money o) {
        if (!currency.equals(o.currency)) throw new IllegalArgumentException("currency mismatch");
    }
    @Override public int compareTo(Money o) { requireSameCurrency(o); return Long.compare(paise, o.paise); }
    @Override public String toString() { return currency + " " + paise / 100 + "." + String.format("%02d", paise % 100); }
}
```
Allowed: static fields and methods, instance methods, nested types, implementing interfaces, overriding accessors/`equals`/`hashCode`/`toString`, annotations, generics: `record Pair<A, B>(A first, B second) { }`.

### Restrictions (and why)
| Not allowed | Reason |
|---|---|
| Extending another class | Records already extend `Record`; the state must be exactly the components |
| Being extended | Implicitly `final` |
| Extra instance fields | State = components only; otherwise equals/hashCode would be lying |
| Assigning fields after construction | Fields are `final` |
| Overriding an accessor with a different return type or non-public access | Accessors must match the component |

> **The error for an extra field.**
>
> ```java
> record Point(int x, int y) {
>     int z;              // an extra instance field
> }
> ```
>
> ```text
> error: field declaration must be static
> ```
>
> Only `static` fields are allowed besides the components, because a record's state is exactly its components.


If you override an accessor, keep the contract: `new R(r.a(), r.b()).equals(r)` must be true.

### Nested and local records
```java
record Line(Point start, Point end) { }               // records compose

// The local-record example uses streams, collectors and comparators (preview — Parts 37 and 47).
List<String> topCustomers(List<Order> orders) {
    record Total(String customer, long amount) { }     // local record: a named tuple for one method
    return orders.stream()
        .collect(groupingBy(Order::customer, summingLong(Order::amount)))
        .entrySet().stream()
        .map(e -> new Total(e.getKey(), e.getValue()))
        .sorted(comparingLong(Total::amount).reversed())
        .limit(3).map(Total::customer).toList();
}
```
Nested records are implicitly `static` (they can't capture the enclosing instance).

---

## 4. Records and Pattern Matching

Records are designed to be **deconstructed** (Part 30):
```java
sealed interface Shape permits Circle, Rect { }
record Circle(double r) implements Shape { }
record Rect(double w, double h) implements Shape { }

double area(Shape s) {
    return switch (s) {
        case Circle(double r)          -> Math.PI * r * r;
        case Rect(double w, double h)  -> w * h;
    };
}

if (obj instanceof Point(int x, int y) && x == y) { /* on the diagonal */ }
```
Sealed interfaces + records = **algebraic data types** — the modern Java way to model "one of these shapes of data".

---

## 5. Records vs Classes vs Lombok

| | Record | Hand-written class | Lombok `@Value` / `@Data` |
|---|---|---|---|
| Boilerplate | None | All of it | None (annotation processor) |
| Mutability | Immutable (shallow) | Your choice | `@Value` immutable; `@Data` mutable |
| Inheritance | Can't extend or be extended | Free | Free |
| Accessor names | `name()` | Your choice | `getName()` |
| Language-level support | Pattern matching, serialization via canonical constructor | — | — |

Use a record when the type **is its data** (the whole state is the components, and two instances with the same data are interchangeable). Use a class when the type has identity and a lifecycle (entities), needs mutable state, or needs inheritance.

---

## 6. Parse, Don't Validate — Value Objects

**Validating** checks data and passes the raw type along: every function downstream must trust (or re-check) that the `String` really is an email.
**Parsing** converts unstructured input into a type that *can only hold valid values*. After the boundary, the type system proves validity.

```java
// Validate style — primitive obsession
void register(String email, String phone, int age) { }
register(phone, email, age);           // compiles! arguments swapped, bug found in production

// Parse style — value objects
public record Email(String value) { public Email { /* validate + normalize, as above */ } }
public record PhoneNumber(String e164) {
    public PhoneNumber {
        if (!e164.matches("^\\+[1-9]\\d{7,14}$")) throw new IllegalArgumentException("Bad phone: " + e164);
    }
}
public record Age(int years) {
    public Age { if (years < 0 || years > 150) throw new IllegalArgumentException("Bad age"); }
}

void register(Email email, PhoneNumber phone, Age age) { }   // swapping is a compile error;
                                                             // invalid values can't exist
```

Benefits:
* Validation happens **once**, at the edge (controller, message consumer, file reader).
* Methods inside the domain need no defensive checks.
* Signatures document meaning (`OrderId` vs `CustomerId` instead of two `long`s).
* Normalization (lower-case email, trimmed names) is guaranteed everywhere.

### Typed IDs
```java
public record OrderId(long value) { }
public record CustomerId(long value) { }
Order find(OrderId id);            // can't accidentally pass a CustomerId
```

### Parsing that doesn't throw
When invalid input is *expected* (user input), return a result instead of throwing:
```java
public record Email(String value) {
    public static Optional<Email> parse(String raw) {
        try { return Optional.of(new Email(raw)); }
        catch (IllegalArgumentException e) { return Optional.empty(); }
    }
}
```
or a sealed `Result<T>` type carrying error messages (Part 30).

### Making invalid states unrepresentable
```java
// Bad: which combinations are valid? (shippedAt without trackingNo? cancelled AND delivered?)
class Order { String status; Instant shippedAt; String trackingNo; String cancelReason; }

// Good: each state carries exactly the data it needs
sealed interface OrderState permits Pending, Shipped, Cancelled { }
record Pending() implements OrderState { }
record Shipped(Instant at, String trackingNo) implements OrderState { }
record Cancelled(String reason) implements OrderState { }
```

---

## 7. Records in a Spring Boot Application

* **Request/response DTOs:** Jackson 2.12+ (de)serializes records natively using the canonical constructor and accessors.
```java
public record CreateUserRequest(@NotBlank String name, @Email String email) { }

@PostMapping("/users")
UserResponse create(@Valid @RequestBody CreateUserRequest req) { ... }
```
Bean Validation annotations on record components work with `@Valid`.
* **Configuration:** `@ConfigurationProperties("app.mail") public record MailProperties(String host, int port, Duration timeout) { }` — immutable, constructor-bound.
* **Spring Data projections:** `List<UserSummary> findByActiveTrue();` with `record UserSummary(Long id, String name)`; and JPQL constructor expressions `select new com.example.UserSummary(u.id, u.name) from User u`.
* **Value objects in entities:** Hibernate 6.2+ supports records as `@Embeddable` types (`@Embedded Money price`), and you can always map a value object with an `AttributeConverter`.
* **Not as JPA entities:** entities need a no-arg constructor, mutable state and proxies (subclassing), all of which records forbid.
* **Events and messages:** `record OrderPlaced(OrderId id, Instant at)` for application events, Kafka payloads, etc.

---

## 8. Under the Hood (optional)

* `equals`, `hashCode` and `toString` are not generated as bytecode loops; the compiler emits an `invokedynamic` call bootstrapped by `java.lang.runtime.ObjectMethods`, which builds an efficient implementation at runtime.
* Reflection exposes components: `Point.class.isRecord()`, `getRecordComponents()` — this is how Jackson and other frameworks discover them.
* **Serialization:** a serializable record is always deserialized through its canonical constructor, so validation runs and invariants can't be bypassed by crafted byte streams (unlike ordinary classes).

---

## 9. Interview Notes (Q&A)

**Q1: What does a record generate?** Private final fields, a canonical constructor, accessors, `equals`, `hashCode`, `toString`.

**Q2: Are records immutable?** Shallowly. Fields are final, but a mutable component (e.g., `List`) can still be mutated unless you defensively copy it.

**Q3: Can a record extend a class? Implement interfaces? Have static fields? Instance fields?** No; yes; yes; no (only components).

**Q4: What is a compact constructor?** A canonical constructor without a parameter list, used to validate/normalize parameters; the fields are assigned automatically afterwards.

**Q5: Can records be JPA entities?** No — entities need a no-arg constructor, mutability and proxying. Records fit DTOs, projections and (Hibernate 6.2+) embeddables.

**Q6: Record vs Lombok `@Data`?** Records are a language feature: immutable, `final`, pattern-matchable, serialization-safe. `@Data` generates a mutable JavaBean with getters/setters and supports inheritance.

**Q7: What does "parse, don't validate" mean?** Convert raw input into types that can only hold valid values at the boundary, so the rest of the code never re-checks and invalid states can't be represented.

**Q8: How are arrays handled in record `equals`?** By reference — two records with equal-content arrays aren't equal. Prefer `List` or override `equals`/`hashCode`.

**Q9: Why is a record safer to deserialize than a class?** Deserialization goes through the canonical constructor, so validation runs.

---

## 10. Quick Revision Summary
- `record R(A a, B b)` = final fields + canonical constructor + accessors + equals/hashCode/toString.
- Compact constructor: validate/normalize parameters; fields assigned after.
- Implicitly final, extends `Record`, no extra instance fields; can implement interfaces and be generic.
- Shallow immutability: `List.copyOf` mutable components; avoid arrays.
- Records + sealed interfaces + pattern matching = algebraic data types.
- Parse, don't validate: value objects (`Email`, `OrderId`) checked once at the edge.
- Spring: DTOs, `@ConfigurationProperties`, projections, embeddables — not entities.

## 11. References
- JEP 395: Records
- JLS §8.10 (Record classes)
- Alexis King, "Parse, don't validate" (2019)
- Spring Boot reference: Constructor binding for `@ConfigurationProperties`
