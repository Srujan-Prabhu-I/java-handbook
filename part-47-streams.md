# Part 47 — The Streams API

> **Prerequisites:** Parts 32 (Lambdas), 33 (Collections), 39 (Map), 46 (Optional).

---

## Overview

A **stream** is a pipeline that processes a sequence of elements declaratively: *what* to compute (filter, transform, group, aggregate) rather than *how* to loop. Streams are everywhere in Spring Boot service code — mapping entities to DTOs, grouping, summing, deduplicating — and stream exercises ("group employees by department and find the highest paid in each") are a staple of Java interviews. This chapter covers how pipelines execute (laziness, short-circuiting, statefulness), the operations, the collectors in depth, primitive streams, parallel streams, Java 16–24 additions (`toList`, `mapMulti`, Gatherers), and a set of interview problems.

## Learning Objectives
1. Explain the source → intermediate → terminal structure, laziness and single use.
2. Use the common intermediate and terminal operations correctly.
3. Use `Collectors` (`groupingBy`, `partitioningBy`, `toMap`, `joining`, downstream collectors).
4. Use primitive streams to avoid boxing.
5. Know when (not) to use parallel streams and the rules for side effects.
6. Solve typical stream interview problems.

---

## 1. Anatomy of a Pipeline

```java
List<String> names = employees.stream()          // 1. source
        .filter(e -> e.salary() > 50_000)          // 2. intermediate ops (lazy)
        .map(Employee::name)
        .sorted()
        .toList();                                  // 3. terminal op (triggers execution)
```

* **Source:** a collection (`.stream()`), array (`Arrays.stream`), `Stream.of`, `IntStream.range`, `Files.lines`, `String.chars()`, `Stream.iterate`/`generate`, `Pattern.splitAsStream`, `BufferedReader.lines()`.
* **Intermediate operations** return a new stream and are **lazy** — nothing runs until a terminal operation is invoked.
* **Terminal operation** produces a result or side effect and consumes the stream. A stream **can't be reused**: a second terminal operation throws `IllegalStateException`.
* Streams don't modify their source and don't store elements.

> **Try it yourself: the same job as a loop and as a stream.** The examples in this part use an `Employee` record that isn't shown. Here is one, with sample data and the most common operations (tested on JDK 25):
>
> ```java
> import java.util.*;
> import static java.util.stream.Collectors.*;
>
> public class Str {
>     record Employee(String name, String dept, int salary) { }
>
>     public static void main(String[] args) {
>         List<Employee> employees = List.of(
>             new Employee("Asha", "Backend", 90_000),
>             new Employee("Ravi", "Frontend", 60_000),
>             new Employee("Meena", "Backend", 75_000),
>             new Employee("Kiran", "Data", 82_000),
>             new Employee("Arjun", "Frontend", 48_000));
>
>         // Loop version: names of people earning more than 50,000, sorted
>         List<String> loopNames = new ArrayList<>();
>         for (Employee e : employees) {
>             if (e.salary() > 50_000) loopNames.add(e.name());
>         }
>         Collections.sort(loopNames);
>         System.out.println(loopNames);            // [Asha, Kiran, Meena, Ravi]
>
>         // Stream version: same result, read top to bottom
>         List<String> names = employees.stream()
>                 .filter(e -> e.salary() > 50_000)
>                 .map(Employee::name)
>                 .sorted()
>                 .toList();
>         System.out.println(names);                // [Asha, Kiran, Meena, Ravi]
>
>         System.out.println(employees.stream().mapToInt(Employee::salary).sum());   // 355000
>
>         Map<String, Long> countByDept = employees.stream()
>                 .collect(groupingBy(Employee::dept, TreeMap::new, counting()));
>         System.out.println(countByDept);          // {Backend=2, Data=1, Frontend=2}
>
>         Map<String, List<String>> namesByDept = employees.stream()
>                 .collect(groupingBy(Employee::dept, TreeMap::new, mapping(Employee::name, toList())));
>         System.out.println(namesByDept);          // {Backend=[Asha, Meena], Data=[Kiran], Frontend=[Ravi, Arjun]}
>     }
> }
> ```
>
> `TreeMap::new` asks `groupingBy` for a sorted map, so the output order is the same on every run. A detail that will bite you: `System.out.println(employees.stream().collect(groupingBy(..., TreeMap::new, counting())))` written inline **doesn't compile**. The compiler can't choose among the `println` overloads while still inferring the collector's types, and the error message is a screenful of type variables. Store the result in a variable first, as above.


### Laziness and vertical execution
```java
Stream.of("a", "bb", "ccc", "dddd")
      .filter(s -> { System.out.println("filter " + s); return s.length() > 1; })
      .map(s -> { System.out.println("map " + s); return s.toUpperCase(); })
      .findFirst();
// filter a
// filter bb
// map bb          ← stops here: "ccc" and "dddd" are never touched
```
Elements flow through the pipeline **one at a time** (each element passes all stages before the next starts), and **short-circuiting** operations (`findFirst`, `anyMatch`, `limit`, `takeWhile`) stop early. This is why `Stream.iterate(1, x -> x * 2).limit(10)` works on an infinite stream.

> **Tested on JDK 25.** The `filter a`, `filter bb`, `map bb` trace above is exactly what prints. Calling a second terminal operation on the same stream fails:
>
> ```text
> Stream<String> s = Stream.of("x");
> s.count();
> s.count();
>   -> IllegalStateException: stream has already been operated upon or closed
> ```


### Stateless vs stateful operations
* **Stateless** (`filter`, `map`, `flatMap`, `peek`): process each element independently.
* **Stateful** (`sorted`, `distinct`, `limit`, `skip`): need to see other elements. `sorted()` must buffer **all** elements before emitting any — it breaks the one-at-a-time flow and can't work on infinite streams. `distinct()` keeps a `HashSet` of seen elements.

---

## 2. Intermediate Operations

```java
filter(Predicate)                 // keep matching
map(Function)                     // transform 1 → 1
flatMap(Function<T, Stream<R>>)   // transform 1 → 0..n and flatten
mapMulti((x, sink) -> ...)        // Java 16: imperative 1 → 0..n, avoids creating small streams
distinct()                        // uses equals/hashCode; keeps first occurrence (ordered streams)
sorted() / sorted(Comparator)     // stable for ordered streams
peek(Consumer)                    // debugging only — may not run if the terminal op can skip it
limit(n) / skip(n)
takeWhile(Predicate) / dropWhile(Predicate)   // Java 9: prefix-based (on ordered streams)
mapToInt / mapToLong / mapToDouble / mapToObj / boxed
```

```java
// flatMap: all distinct skills across employees
Set<String> skills = employees.stream()
        .flatMap(e -> e.skills().stream())
        .collect(Collectors.toSet());

// words from lines
List<String> words = lines.stream()
        .flatMap(line -> Arrays.stream(line.split("\\s+")))
        .filter(w -> !w.isBlank())
        .toList();

// mapMulti: expand orders to their line items without intermediate streams
List<LineItem> items = orders.stream()
        .<LineItem>mapMulti((order, sink) -> order.items().forEach(sink))
        .toList();
```

`takeWhile` vs `filter`: `Stream.of(1, 2, 5, 1).takeWhile(x -> x < 3)` → `[1, 2]` (stops at the first failure); `filter` would give `[1, 2, 1]`.

---

## 3. Terminal Operations

```java
forEach(Consumer)                // order not guaranteed for parallel streams; forEachOrdered keeps it
toList()                         // Java 16: unmodifiable list (allows nulls)
collect(Collector)               // the general-purpose one (section 4)
toArray() / toArray(String[]::new)
reduce(identity, BinaryOperator) // fold
count(), min(Comparator), max(Comparator)          // min/max return Optional
findFirst(), findAny()           // Optional; findAny may be faster in parallel
anyMatch, allMatch, noneMatch    // short-circuit; allMatch on an empty stream is true
```

### `toList()` vs `collect(Collectors.toList())`
* `stream.toList()` (Java 16): **unmodifiable**; preferred for results you won't mutate.
* `Collectors.toList()`: returns an `ArrayList` in practice, but **the spec doesn't guarantee mutability**. If you need to mutate, ask explicitly: `collect(Collectors.toCollection(ArrayList::new))`.

### `reduce`
```java
int total = nums.stream().reduce(0, Integer::sum);
Optional<Integer> max = nums.stream().reduce(Integer::max);
BigDecimal sum = invoices.stream().map(Invoice::amount).reduce(BigDecimal.ZERO, BigDecimal::add);
```
The identity must be a true identity for the operation (0 for +, 1 for ×), and the operation must be associative — otherwise parallel results are wrong. For mutable accumulation (building lists/maps) use `collect`, not `reduce`.

---

## 4. Collectors

```java
import static java.util.stream.Collectors.*;
```

### Basic
```java
toSet(); toCollection(TreeSet::new); toUnmodifiableList();
joining(", ", "[", "]")                                   // String concatenation with delimiter/prefix/suffix
counting(); summingInt(Employee::salary); averagingDouble(...);
summarizingInt(Employee::salary)                          // count, sum, min, max, average in one pass
minBy(cmp), maxBy(cmp)                                    // Optional results
```

### `toMap`
```java
Map<Long, Employee> byId = employees.stream().collect(toMap(Employee::id, e -> e));
// Duplicate keys → IllegalStateException! Supply a merge function:
Map<String, Integer> salaryByName = employees.stream()
        .collect(toMap(Employee::name, Employee::salary, Integer::sum));
// Choose the map type (e.g., keep insertion order):
Map<String, Integer> ordered = employees.stream()
        .collect(toMap(Employee::name, Employee::salary, (a, b) -> a, LinkedHashMap::new));
```
`toMap` also throws `NullPointerException` if a **value** is `null` (it uses `merge` internally).

### `groupingBy` — the most important collector
```java
Map<String, List<Employee>> byDept = employees.stream().collect(groupingBy(Employee::dept));

Map<String, Long> countByDept = employees.stream().collect(groupingBy(Employee::dept, counting()));

Map<String, Double> avgSalary = employees.stream()
        .collect(groupingBy(Employee::dept, averagingInt(Employee::salary)));

Map<String, Optional<Employee>> topPaid = employees.stream()
        .collect(groupingBy(Employee::dept, maxBy(Comparator.comparingInt(Employee::salary))));

Map<String, Employee> topPaid2 = employees.stream()          // unwrap the Optional
        .collect(groupingBy(Employee::dept,
                 collectingAndThen(maxBy(Comparator.comparingInt(Employee::salary)), Optional::get)));

Map<String, List<String>> namesByDept = employees.stream()
        .collect(groupingBy(Employee::dept, mapping(Employee::name, toList())));

Map<String, Set<String>> skillsByDept = employees.stream()
        .collect(groupingBy(Employee::dept, flatMapping(e -> e.skills().stream(), toSet())));   // Java 9

Map<String, List<Employee>> seniorByDept = employees.stream()
        .collect(groupingBy(Employee::dept, filtering(e -> e.years() > 5, toList())));         // Java 9
// (filtering keeps departments with no seniors as empty lists; filter() before groupingBy would drop them)

TreeMap<String, Long> sortedCounts = employees.stream()
        .collect(groupingBy(Employee::dept, TreeMap::new, counting()));          // choose the map type

Map<String, Map<String, List<Employee>>> byDeptThenCity = employees.stream()
        .collect(groupingBy(Employee::dept, groupingBy(Employee::city)));        // multi-level
```

### `partitioningBy` — split by a predicate into `true`/`false`
```java
Map<Boolean, List<Employee>> highLow = employees.stream()
        .collect(partitioningBy(e -> e.salary() > 100_000));
// always contains both keys, even if a list is empty
```

### `teeing` (Java 12) — two collectors, then combine
```java
record Range(int min, int max) { }
Range r = nums.stream().collect(teeing(
        minBy(Integer::compare), maxBy(Integer::compare),
        (mn, mx) -> new Range(mn.orElseThrow(), mx.orElseThrow())));
```

---

## 5. Primitive Streams

`IntStream`, `LongStream`, `DoubleStream` avoid boxing and add numeric operations:
```java
IntStream.range(0, 5);            // 0..4
IntStream.rangeClosed(1, 5);      // 1..5
int sum = employees.stream().mapToInt(Employee::salary).sum();
OptionalDouble avg = employees.stream().mapToInt(Employee::salary).average();
IntSummaryStatistics stats = employees.stream().mapToInt(Employee::salary).summaryStatistics();
int[] squares = IntStream.rangeClosed(1, 10).map(i -> i * i).toArray();
List<Integer> boxed = IntStream.of(3, 1, 2).boxed().toList();
long count = "hello world".chars().filter(c -> c == 'o').count();
```
`Stream<Integer>.sum()` doesn't exist — map to `IntStream` first. `sum()` on an `IntStream` returns an `int` and can overflow; use `mapToLong` for big totals.

---

## 6. Side Effects, Ordering and Parallel Streams

### Rules for lambdas in streams
1. **Non-interfering:** don't modify the source during the pipeline.
2. **Stateless and side-effect free** where possible: don't add to external lists from `map`/`filter`/`forEach` — use a collector.
```java
List<String> out = new ArrayList<>();
stream.filter(...).forEach(out::add);          // works sequentially, breaks in parallel — use toList()
```

### Encounter order
Streams from `List`, arrays and `TreeSet` are **ordered**; from `HashSet`/`HashMap` they aren't. `unordered()` can speed up `distinct`/`limit` in parallel.

### Parallel streams
`list.parallelStream()` or `.parallel()` splits the work across the **common ForkJoinPool** (size = CPU cores − 1).

Use them only when **all** of these hold:
* lots of data (tens of thousands of elements or more) or expensive per-element CPU work,
* a source that splits well (`ArrayList`, arrays, `IntStream.range` — not `LinkedList`, `Stream.iterate`, I/O lines),
* no shared mutable state, associative operations,
* you measured a speedup (Part 69).

**Don't** use parallel streams for blocking I/O (HTTP/DB calls) in a server: they share the one common pool across the whole JVM, so one slow request starves every other parallel stream (and `CompletableFuture` default async tasks). For concurrent I/O use an executor or virtual threads (Parts 56, 59).

---

## 7. Stream Gatherers (Java 24)

`Stream.gather(Gatherer)` (JEP 485, final in Java 24) adds **custom intermediate operations** — what `collect` is for terminal operations. Built-ins in `java.util.stream.Gatherers`:
```java
Stream.of(1, 2, 3, 4, 5).gather(Gatherers.windowFixed(2)).toList();    // [[1, 2], [3, 4], [5]]
Stream.of(1, 2, 3, 4).gather(Gatherers.windowSliding(3)).toList();     // [[1, 2, 3], [2, 3, 4]]
Stream.of(1, 2, 3).gather(Gatherers.scan(() -> 0, Integer::sum)).toList();   // running sums [1, 3, 6]
Stream.of(1, 2, 3).gather(Gatherers.fold(() -> 0, Integer::sum)).toList();   // [6]
urls.stream().gather(Gatherers.mapConcurrent(10, this::fetch)).toList();     // ≤10 concurrent calls on virtual threads, order preserved
```
Before Java 24, these needed custom collectors, external libraries or loops. If your project is on Java 21 LTS, Gatherers aren't available; Java 25 LTS includes them.

---

## 8. Streams vs Loops

| Prefer streams | Prefer loops |
|---|---|
| Transform / filter / group / aggregate pipelines | Complex control flow (`break`/`continue` at several points, early returns) |
| Readability of "what", not "how" | Mutating several local variables at once |
| Easy composition with collectors | Checked exceptions inside the body |
| | Hot, tight numeric loops over primitive arrays (DSA) |
| | Index-dependent logic (neighbours, two pointers) |

Performance: for simple pipelines on collections, streams and loops are in the same ballpark after JIT; streams carry some per-pipeline overhead that matters for tiny inputs in very hot code. In DSA, plain loops over arrays are usually simpler and faster.

---

## 9. Functional Composition in Service Code

Small, named functions compose into readable pipelines:
```java
Predicate<Order> isPaid = o -> o.status() == Status.PAID;
Predicate<Order> isRecent = o -> o.createdAt().isAfter(Instant.now().minus(Duration.ofDays(30)));
Function<Order, OrderDto> toDto = OrderDto::from;

List<OrderDto> recentPaid = orders.stream()
        .filter(isPaid.and(isRecent))
        .sorted(Comparator.comparing(Order::createdAt).reversed())
        .map(toDto)
        .toList();
```
Keep lambdas short; extract a method with a meaningful name when a lambda grows beyond a line or two (`.filter(this::isEligibleForRefund)`).

Lazy `Stream` results from Spring Data (`Stream<User> streamAllBy()`) must be consumed **inside a transaction** and **closed** (`try (Stream<User> s = repo.streamAllBy()) { ... }`) because they hold a database cursor.

---

## 10. Interview Problems

```java
record Employee(String name, String dept, int salary, String city, int years, List<String> skills) { }

// 1. Second highest distinct salary
Optional<Integer> second = employees.stream().map(Employee::salary).distinct()
        .sorted(Comparator.reverseOrder()).skip(1).findFirst();

// 2. Highest-paid employee per department (names)
Map<String, String> topByDept = employees.stream().collect(groupingBy(Employee::dept,
        collectingAndThen(maxBy(Comparator.comparingInt(Employee::salary)), o -> o.get().name())));

// 3. Frequency of each character in a string
Map<Character, Long> freq = "programming".chars().mapToObj(c -> (char) c)
        .collect(groupingBy(Function.identity(), LinkedHashMap::new, counting()));

// 4. First non-repeated character
Optional<Character> firstUnique = freq.entrySet().stream()
        .filter(e -> e.getValue() == 1).map(Map.Entry::getKey).findFirst();   // relies on LinkedHashMap order

// 5. Duplicate elements in a list
Set<Integer> seen = new HashSet<>();
Set<Integer> dups = nums.stream().filter(n -> !seen.add(n)).collect(toSet());   // sequential only
// side-effect-free alternative:
Set<Integer> dups2 = nums.stream().collect(groupingBy(Function.identity(), counting()))
        .entrySet().stream().filter(e -> e.getValue() > 1).map(Map.Entry::getKey).collect(toSet());

// 6. Top 3 most frequent words
List<String> top3 = words.stream().collect(groupingBy(String::toLowerCase, counting()))
        .entrySet().stream()
        .sorted(Map.Entry.<String, Long>comparingByValue().reversed().thenComparing(Map.Entry.comparingByKey()))
        .limit(3).map(Map.Entry::getKey).toList();

// 7. Sum of squares of even numbers
int s = nums.stream().filter(n -> n % 2 == 0).mapToInt(n -> n * n).sum();

// 8. Partition into primes and non-primes
Map<Boolean, List<Integer>> primes = IntStream.rangeClosed(2, 50).boxed()
        .collect(partitioningBy(n -> IntStream.rangeClosed(2, (int) Math.sqrt(n)).noneMatch(d -> n % d == 0)));

// 9. Flatten a list of lists
List<Integer> flat = listOfLists.stream().flatMap(List::stream).toList();

// 10. Join names of employees in IT, sorted, comma-separated
String it = employees.stream().filter(e -> e.dept().equals("IT")).map(Employee::name).sorted()
        .collect(joining(", "));

// 11. Average salary by city, sorted by city
Map<String, Double> avgByCity = employees.stream()
        .collect(groupingBy(Employee::city, TreeMap::new, averagingInt(Employee::salary)));

// 12. Reverse each word in a sentence
String reversed = Arrays.stream(sentence.split(" "))
        .map(w -> new StringBuilder(w).reverse().toString()).collect(joining(" "));
```

---

## 11. Interview Notes (Q&A)

**Q1: Intermediate vs terminal operations?** Intermediate ops are lazy and return streams; terminal ops trigger execution and produce a result. Nothing happens without a terminal op.

**Q2: Can a stream be reused?** No — `IllegalStateException` on the second terminal operation.

**Q3: `map` vs `flatMap`?** `map` is one-to-one; `flatMap` maps each element to a stream and flattens them.

**Q4: What are stateful intermediate operations?** `sorted`, `distinct`, `limit`, `skip` — they depend on other elements; `sorted` buffers the whole stream.

**Q5: `findFirst` vs `findAny`?** `findFirst` respects encounter order; `findAny` may return any element and can be faster in parallel.

**Q6: What happens in `toMap` with duplicate keys?** `IllegalStateException` unless you pass a merge function.

**Q7: `stream.toList()` vs `Collectors.toList()`?** The first is guaranteed unmodifiable (Java 16); the second gives no mutability guarantee (an `ArrayList` in practice).

**Q8: When are parallel streams a bad idea?** Small data, poorly splittable sources, shared mutable state, blocking I/O, or inside servers where the common pool is shared.

**Q9: Why is `peek` dangerous for logic?** It's meant for debugging; the runtime may skip it (e.g., `count()` on a sized stream can skip the pipeline entirely since Java 9).

**Q10: Why can't you write `employees.stream().sum()`?** `Stream<T>` has no numeric operations; map to `IntStream` with `mapToInt` first.

---

## 12. Quick Revision Summary
- Source → lazy intermediate ops → one terminal op; single use; no source mutation.
- Elements flow one at a time; short-circuiting stops early; `sorted` buffers everything.
- `filter`, `map`, `flatMap`, `mapMulti`, `distinct`, `sorted`, `limit`, `skip`, `takeWhile`.
- Terminal: `toList`, `collect`, `reduce`, `count`, `min/max`, `findFirst`, `anyMatch`.
- Collectors: `groupingBy` (+ downstream `counting`, `mapping`, `maxBy`, `averagingInt`, `filtering`), `partitioningBy`, `toMap` (merge fn!), `joining`, `teeing`.
- Primitive streams avoid boxing; `summaryStatistics`.
- Parallel: only for big CPU-bound work on splittable sources; never blocking I/O.
- Java 24: Gatherers (`windowFixed`, `windowSliding`, `scan`, `mapConcurrent`).

## 13. References
- `java.util.stream` package Javadoc (the "Stream operations and pipelines" section)
- JEP 485: Stream Gatherers
- *Modern Java in Action* (Urma, Fusco, Mycroft), Ch. 4–7
