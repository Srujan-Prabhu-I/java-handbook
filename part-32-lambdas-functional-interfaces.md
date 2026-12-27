# Part 32 — Lambdas, Functional Interfaces & Method References

> **Prerequisites:** Parts 20 (Anonymous classes), 22 (Interfaces), 25 (Generics).

---

## Overview

A **lambda** is a short way to pass *behaviour* as a value: "sort by this", "do this when the task finishes", "keep elements matching this". Lambdas implement **functional interfaces** — interfaces with a single abstract method. They are everywhere in modern Java: `Comparator`s (Part 37), streams (Part 47), `Optional` (Part 46), `CompletableFuture` (Part 57), and Spring's functional APIs (`WebClient`, `RouterFunction`, `JdbcTemplate` row mappers, transaction callbacks). This chapter covers syntax, the standard functional interfaces, method references, capture rules, composition and what happens under the hood.

## Learning Objectives
1. Write lambdas in all their syntactic forms and know where they can appear (target typing).
2. Use the core `java.util.function` interfaces, including primitive specializations.
3. Use the four kinds of method references.
4. Explain "effectively final" capture and how `this` behaves in a lambda.
5. Compose functions and predicates.
6. Handle checked exceptions in lambdas.
7. Explain how lambdas are compiled (`invokedynamic`) and their performance characteristics.

---

## 1. From Anonymous Class to Lambda

```java
// Anonymous class
Comparator<String> byLength = new Comparator<String>() {
    @Override public int compare(String a, String b) { return Integer.compare(a.length(), b.length()); }
};

// Lambda
Comparator<String> byLength2 = (a, b) -> Integer.compare(a.length(), b.length());

// Method reference + factory
Comparator<String> byLength3 = Comparator.comparingInt(String::length);
```

### Syntax forms
```java
() -> 42                                   // no parameters
x -> x * 2                                 // one parameter, parentheses optional
(x, y) -> x + y                            // several parameters, types inferred
(int x, int y) -> x + y                    // explicit types
(var x, var y) -> x + y                    // var (lets you add annotations: (@NonNull var x) -> ...)
(x, y) -> {                                // block body: needs return if it returns a value
    int sum = x + y;
    return sum * sum;
}
```

### Target typing
A lambda has no type of its own; its type comes from the context — an assignment, a method argument, a return or a cast — which must be a functional interface:
```java
Runnable r = () -> System.out.println("hi");
Callable<String> c = () -> "hi";
// var f = () -> 42;                        // error: no target type
Object o = (Runnable) () -> { };            // cast provides the target
```
The same lambda text can therefore have different types: `() -> "x"` can be a `Supplier<String>` or a `Callable<String>`.

> **Try it yourself: passing behaviour to your own method.** Most examples in this part use collections and streams, which come later. This program needs only Parts 1–31: one method, `calculate`, gets a different *operation* each time it's called.
>
> ```java
> import java.util.function.*;
>
> public class Lam {
>     @FunctionalInterface
>     interface MathOp {
>         int apply(int a, int b);
>     }
>
>     static int calculate(int a, int b, MathOp op) {     // behaviour passed in as a value
>         return op.apply(a, b);
>     }
>
>     static int countMatching(int[] nums, IntPredicate test) {
>         int count = 0;
>         for (int n : nums) if (test.test(n)) count++;
>         return count;
>     }
>
>     public static void main(String[] args) {
>         System.out.println(calculate(6, 3, (a, b) -> a + b));    // 9
>         System.out.println(calculate(6, 3, (a, b) -> a * b));    // 18
>         System.out.println(calculate(6, 3, Math::max));          // 6 — a method reference (§3)
>
>         int[] marks = {35, 72, 90, 48, 66};
>         System.out.println(countMatching(marks, m -> m >= 50));       // 3
>         System.out.println(countMatching(marks, m -> m % 2 == 0));    // 4
>
>         Supplier<String> greeting = () -> "Hello";
>         Runnable hello = () -> System.out.println(greeting.get() + ", lambdas!");
>         hello.run();                                                  // Hello, lambdas!
>     }
> }
> ```
>
> `countMatching` has one loop, written once. The *question* it asks ("passed?", "even?") comes in from the caller as a lambda. Before Java 8 you'd have written an anonymous class (Part 20) for each question.


---

## 2. Functional Interfaces

A **functional interface** has exactly **one abstract method** (SAM — single abstract method). Default and static methods don't count; neither do public methods of `Object` (`Comparator` declares `equals` but is still functional).

```java
@FunctionalInterface                        // optional; compiler enforces the single-method rule
interface DiscountPolicy {
    BigDecimal apply(BigDecimal price);
    default DiscountPolicy then(DiscountPolicy next) { return p -> next.apply(apply(p)); }
}
DiscountPolicy tenPercentOff = p -> p.multiply(new BigDecimal("0.90"));
```

### The core interfaces (`java.util.function`)

| Interface | Method | Shape | Example |
|---|---|---|---|
| `Supplier<T>` | `T get()` | () → T | `() -> new ArrayList<>()` |
| `Consumer<T>` | `void accept(T)` | T → void | `s -> System.out.println(s)` |
| `BiConsumer<T,U>` | `void accept(T,U)` | (T,U) → void | `map.forEach((k, v) -> ...)` |
| `Function<T,R>` | `R apply(T)` | T → R | `String::length` |
| `BiFunction<T,U,R>` | `R apply(T,U)` | (T,U) → R | `map.merge(k, 1, Integer::sum)` |
| `UnaryOperator<T>` | `T apply(T)` | T → T | `String::trim` |
| `BinaryOperator<T>` | `T apply(T,T)` | (T,T) → T | `Integer::sum`, `BinaryOperator.minBy(cmp)` |
| `Predicate<T>` | `boolean test(T)` | T → boolean | `String::isEmpty` |
| `BiPredicate<T,U>` | `boolean test(T,U)` | (T,U) → boolean | `String::equalsIgnoreCase` |

Pre-Java 8 interfaces that are also functional: `Runnable` (`() → void`), `Callable<V>` (`() → V`, may throw), `Comparator<T>`, `ActionListener`, `FileFilter`.

### Primitive specializations — avoid boxing
`IntPredicate`, `IntFunction<R>`, `ToIntFunction<T>`, `IntUnaryOperator`, `IntBinaryOperator`, `IntSupplier`, `IntConsumer`, `ObjIntConsumer<T>`, and `Long…`/`Double…` equivalents, plus `BooleanSupplier`.
```java
Function<Integer, Integer> boxed = x -> x * 2;   // boxes/unboxes on every call
IntUnaryOperator prim = x -> x * 2;              // no boxing
```
This matters in hot loops and is why streams have `mapToInt`, `IntStream`, etc.

---

## 3. Method References

A method reference is shorthand for a lambda that just calls an existing method.

| Kind | Syntax | Equivalent lambda |
|---|---|---|
| Static method | `Integer::parseInt` | `s -> Integer.parseInt(s)` |
| Instance method of a particular object | `System.out::println`, `this::validate` | `x -> System.out.println(x)` |
| Instance method of an arbitrary object of a type | `String::toUpperCase` | `s -> s.toUpperCase()` (the first parameter becomes the receiver) |
| Constructor | `ArrayList::new`, `int[]::new` | `() -> new ArrayList<>()`, `n -> new int[n]` |

```java
List<String> names = List.of("asha", "ravi");
names.stream().map(String::toUpperCase).forEach(System.out::println);
Map<String, List<Order>> byCustomer = new HashMap<>();
byCustomer.computeIfAbsent("asha", k -> new ArrayList<>()).add(order);
// computeIfAbsent("asha", ArrayList::new) would NOT compile: the Function receives the String key,
// and ArrayList has no constructor taking a String.
String[] arr = names.toArray(String[]::new);
BiFunction<String, String, Boolean> eq = String::equalsIgnoreCase;   // (a, b) -> a.equalsIgnoreCase(b)
```

Subtlety: with a *bound* receiver (`obj::method`), `obj` is evaluated **once, when the reference is created** — `null::method` throws `NullPointerException` immediately; `x -> obj.method(x)` would throw only when called.

---

## 4. Capturing Variables

Lambdas can use local variables from the enclosing scope only if they are **final or effectively final** (never reassigned after initialization):
```java
int threshold = 10;
Predicate<Integer> big = n -> n > threshold;    // OK
// threshold = 20;                              // would make the lambda above a compile error

int count = 0;
// list.forEach(x -> count++);                  // error: count is not effectively final
```

> **The exact error.**
>
> ```text
> error: local variables referenced from a lambda expression must be final or effectively final
> ```
>
> It's the same rule, and almost the same message, as for anonymous classes in Part 20.

**Why?** The lambda captures a **copy** of the value — it may run later, on another thread, after the method has returned and its stack frame is gone. Allowing mutation would create confusing copies or data races.

Workarounds (in order of preference):
```java
long count2 = list.stream().filter(x -> x > 0).count();   // 1. express it functionally
AtomicInteger counter = new AtomicInteger();                 // 2. a thread-safe holder
list.forEach(x -> counter.incrementAndGet());
int[] box = {0};                                             // 3. a one-element array (single-threaded only)
```

**Fields** (instance and static) are not subject to this rule: a lambda accesses them through `this` or the class, so it sees and may modify their current values (with the usual thread-safety caveats).

### `this` in a lambda vs an anonymous class
```java
class Greeter {
    String name = "outer";
    void run() {
        Runnable lambda = () -> System.out.println(this.name);       // "outer" — `this` is the Greeter
        Runnable anon = new Runnable() {
            String name = "inner";
            public void run() { System.out.println(this.name); }      // "inner" — `this` is the anonymous object
        };
    }
}
```
A lambda does **not** introduce a new scope for `this`, and it can't shadow local variables of the enclosing method (`int x = 1; Function<Integer,Integer> f = x -> x;` is an error). An anonymous class is a real class with its own `this`.

---

## 5. Composing Functions

The functional interfaces have default methods that build new functions:
```java
Function<String, String> trim = String::trim;
Function<String, String> lower = String::toLowerCase;
Function<String, String> normalize = trim.andThen(lower);         // trim, then lower
Function<String, Integer> lengthOfNormalized = normalize.andThen(String::length);
Function<Integer, Integer> plus1 = x -> x + 1, times2 = x -> x * 2;
plus1.compose(times2).apply(5);       // times2 first: (5*2)+1 = 11
plus1.andThen(times2).apply(5);       // plus1 first:  (5+1)*2 = 12

Predicate<String> notBlank = Predicate.not(String::isBlank);       // Java 11
Predicate<String> validCode = notBlank.and(s -> s.length() == 6).or("ADMIN"::equals);
Predicate<String> isNull = Predicate.isEqual(null);

Comparator<Employee> cmp = Comparator.comparing(Employee::dept)
        .thenComparing(Employee::salary, Comparator.reverseOrder())
        .thenComparing(Employee::name);

Function<Integer, Integer> id = Function.identity();
BinaryOperator<Integer> min = BinaryOperator.minBy(Comparator.naturalOrder());
```

Higher-order functions — functions that take or return functions:
```java
static Function<Double, Double> discount(double rate) { return price -> price * (1 - rate); }
Function<Double, Double> festive = discount(0.2);
festive.apply(1000.0);    // 800.0

static <T> Supplier<T> memoize(Supplier<T> s) {
    return new Supplier<>() {
        private T value; private boolean done;
        public synchronized T get() { if (!done) { value = s.get(); done = true; } return value; }
    };
}
```

---

## 6. Lambdas and Checked Exceptions

The standard interfaces' methods don't declare checked exceptions, so this doesn't compile:
```java
// paths.forEach(p -> Files.readString(p));      // IOException not handled
```
Options:
```java
// 1. Handle inside the lambda (translate to unchecked)
paths.stream().map(p -> {
    try { return Files.readString(p); }
    catch (IOException e) { throw new UncheckedIOException(e); }
}).toList();

// 2. Your own functional interface that allows the exception
@FunctionalInterface interface ThrowingFunction<T, R> { R apply(T t) throws Exception; }
static <T, R> Function<T, R> unchecked(ThrowingFunction<T, R> f) {
    return t -> {
        try { return f.apply(t); }
        catch (RuntimeException e) { throw e; }
        catch (Exception e) { throw new RuntimeException(e); }
    };
}
paths.stream().map(unchecked(Files::readString)).toList();

// 3. Callable already allows checked exceptions — useful with executors
Callable<String> task = () -> Files.readString(path);
```

---

## 7. Under the Hood (optional)

* A lambda body is compiled into a **private method** of the enclosing class (e.g., `lambda$main$0`), not an inner class file.
* The lambda expression site compiles to an **`invokedynamic`** instruction. On first execution, its bootstrap method (`LambdaMetafactory`) spins a hidden class implementing the functional interface, and the call site is linked to a factory for it.
* **Non-capturing lambdas** (that use no local variables or `this`) evaluate to a **single cached instance** — repeated evaluation allocates nothing. **Capturing lambdas** create a new small object per evaluation holding the captured values (often eliminated by escape analysis when the JIT inlines the call).
* Don't rely on lambda identity (`==`) or serialize lambdas casually (serializable lambdas need an intersection cast and are fragile).
* Stack traces show `lambda$name$N` frames — useful when debugging.

Performance in practice: after JIT warm-up, lambdas are as fast as equivalent anonymous classes or inline code. The real costs to watch are **boxing** (use primitive specializations) and megamorphic call sites in very hot generic code.

---

## 8. Spring Boot Perspective

* **Callbacks:** `jdbcTemplate.query(sql, (rs, rowNum) -> new User(rs.getLong("id"), rs.getString("name")))` — `RowMapper` is a functional interface.
* **Transactions:** `transactionTemplate.execute(status -> repository.save(order))`.
* **Configuration:** `http.authorizeHttpRequests(auth -> auth.requestMatchers("/admin/**").hasRole("ADMIN"))` — Spring Security's lambda DSL.
* **Functional beans:** `@Bean Function<Order, Invoice> invoice()` in Spring Cloud Function; `Supplier`/`Consumer` beans for messaging.
* **Async:** `CompletableFuture.supplyAsync(() -> client.fetch(id), executor)` (Part 57).

---

## 9. Interview Notes (Q&A)

**Q1: What is a functional interface?** An interface with exactly one abstract method; lambdas and method references can implement it. `@FunctionalInterface` is optional but checked by the compiler.

**Q2: Why must captured local variables be effectively final?** The lambda captures a copy of the value and may execute later or on another thread; allowing mutation would cause confusion and data races.

**Q3: What does `this` refer to inside a lambda?** The enclosing instance — unlike an anonymous class, where `this` is the anonymous object.

**Q4: `Function` vs `UnaryOperator` vs `BiFunction`?** `Function<T,R>`: T→R; `UnaryOperator<T>`: T→T; `BiFunction<T,U,R>`: (T,U)→R.

**Q5: Name the four kinds of method references.** Static (`Integer::parseInt`), bound instance (`obj::method`), unbound instance (`String::length`), constructor (`ArrayList::new`).

**Q6: `f.andThen(g)` vs `f.compose(g)`?** `andThen`: f first, then g. `compose`: g first, then f.

**Q7: How are lambdas implemented?** As private methods plus an `invokedynamic` call site bootstrapped by `LambdaMetafactory`, which creates a hidden class at runtime — no `.class` file per lambda.

**Q8: Does a lambda allocate an object each time?** Non-capturing lambdas reuse one instance; capturing ones create a small object per evaluation (often optimized away).

**Q9: How do you handle checked exceptions in a lambda?** Catch and wrap (e.g., `UncheckedIOException`), use a custom throwing functional interface with an adapter, or use `Callable`.

**Q10: Why use `IntPredicate` instead of `Predicate<Integer>`?** To avoid boxing/unboxing on every call.

---

## 10. Quick Revision Summary
- Lambda = implementation of a functional interface (one abstract method); type comes from context.
- Core: `Supplier`, `Consumer`, `Function`, `Predicate`, `UnaryOperator`, `BinaryOperator`, `Bi…`; primitive variants avoid boxing.
- Method refs: `Class::static`, `obj::inst`, `Class::inst`, `Class::new`.
- Captured locals must be effectively final; fields are fine; `this` = enclosing instance.
- Compose with `andThen`/`compose`/`and`/`or`/`negate`/`Predicate.not`/`Comparator.thenComparing`.
- Checked exceptions: wrap or adapt.
- Implementation: private method + `invokedynamic` + `LambdaMetafactory`; non-capturing lambdas are singletons.

## 11. References
- JLS §15.27 (Lambda expressions), §15.13 (Method references), §9.8 (Functional interfaces)
- Brian Goetz, "Translation of Lambda Expressions" (OpenJDK)
- *Effective Java*, Items 42–44
