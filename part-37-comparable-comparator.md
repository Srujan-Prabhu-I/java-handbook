# Part 37 — `Comparable` & `Comparator`: Ordering Objects

> **Prerequisites:** Parts 21 (equals/hashCode), 32 (Lambdas), 33 (Collections overview).

---

## Overview

Sorting a list, using a `TreeMap`, picking the top-k elements with a `PriorityQueue`, or ordering API results all need a rule that says which of two objects comes first. Java has two: **`Comparable`** (the class's own *natural order*) and **`Comparator`** (an external, pluggable order). Comparators are also among the most common sources of subtle bugs (overflowing subtraction, inconsistency with `equals`) and among the most used lambdas in DSA.

## Learning Objectives
1. Implement `Comparable` correctly and state the `compareTo` contract.
2. Build comparators with `comparing`, `thenComparing`, `reversed`, `nullsFirst`.
3. Avoid the subtraction-overflow and inconsistent-with-equals bugs.
4. Use comparators with `sort`, `TreeMap`, `PriorityQueue`, streams and in DSA problems.

---

## 1. `Comparable` — Natural Ordering

```java
public interface Comparable<T> {
    int compareTo(T other);    // negative: this < other; zero: equal; positive: this > other
}

public record Version(int major, int minor, int patch) implements Comparable<Version> {
    @Override public int compareTo(Version o) {
        int c = Integer.compare(major, o.major);
        if (c != 0) return c;
        c = Integer.compare(minor, o.minor);
        if (c != 0) return c;
        return Integer.compare(patch, o.patch);
    }
}
List<Version> vs = new ArrayList<>(List.of(new Version(1, 10, 0), new Version(1, 2, 5)));
Collections.sort(vs);         // [1.2.5, 1.10.0]
```

JDK classes with natural order: `String` (lexicographic by UTF-16 code unit — `"Z" < "a"`), wrappers (numeric; `Boolean`: false < true), `BigDecimal` (numeric, ignoring scale — see below), `LocalDate`/`Instant` (chronological), enums (declaration order).

> **Tested on JDK 25.**
>
> - The `Version` list really sorts to `1.2.5` before `1.10.0`, because it compares **numbers**. Sorting the *strings* `"1.10.0"` and `"1.2.5"` would put `1.10.0` first ('1' < '2'). To print `[1.2.5, 1.10.0]` as shown, give the record a `toString()` that joins the parts with dots; otherwise you'll see `Version[major=1, minor=2, patch=5]`.
> - `Collections.sort` on `["banana", "Apple", "cherry", "apple"]` gives `[Apple, apple, banana, cherry]`. Capital letters sort before lowercase ones because `'A'` (65) is less than `'a'` (97).


### The contract
For all `x`, `y`, `z`:
1. `sgn(x.compareTo(y)) == -sgn(y.compareTo(x))` (antisymmetry; and if one throws, so does the other)
2. Transitivity: `x > y` and `y > z` ⇒ `x > z`
3. `x.compareTo(y) == 0` ⇒ `x` and `y` compare the same against every `z`
4. **Strongly recommended:** `(x.compareTo(y) == 0) == x.equals(y)` — "consistent with equals"

Violating 1–3 can make `Collections.sort`/`List.sort` (TimSort) throw `IllegalArgumentException: Comparison method violates its general contract!` and makes sorted collections misbehave.

---

## 2. `Comparator` — External Ordering

Use a `Comparator` when the class has no natural order, you can't modify it, or you need *several* orders:
```java
@FunctionalInterface
public interface Comparator<T> {
    int compare(T a, T b);
    // + many default and static helper methods
}

record Employee(String name, String dept, int salary, LocalDate joined) { }

Comparator<Employee> bySalary = (a, b) -> Integer.compare(a.salary(), b.salary());
Comparator<Employee> bySalary2 = Comparator.comparingInt(Employee::salary);    // same, clearer
```

### Building comparators
```java
Comparator<Employee> cmp = Comparator
        .comparing(Employee::dept)                                 // 1st key
        .thenComparing(Employee::salary, Comparator.reverseOrder()) // 2nd key, descending
        .thenComparing(Employee::name);                             // tie-breaker

employees.sort(cmp);
employees.sort(Comparator.comparing(Employee::joined).reversed());   // newest first

Comparator<String> byLen = Comparator.comparingInt(String::length);
Comparator<String> ci = String.CASE_INSENSITIVE_ORDER;
Comparator<Employee> nullSafe = Comparator.comparing(Employee::dept,
        Comparator.nullsLast(Comparator.naturalOrder()));             // null depts last
Comparator<Integer> desc = Comparator.reverseOrder();                 // or Collections.reverseOrder()
```

`reversed()` reverses the **whole chain so far**:
```java
comparing(Employee::dept).thenComparing(Employee::name).reversed();    // dept DESC, name DESC
comparing(Employee::dept).thenComparing(comparing(Employee::name).reversed());  // dept ASC, name DESC
```

> **Try it yourself: a ranked list.**
>
> ```java
> record Student(String name, String branch, int marks) { }
>
> List<Student> list = new ArrayList<>(List.of(
>     new Student("Ravi", "CSE", 78), new Student("Asha", "DS", 92),
>     new Student("Meena", "CSE", 92), new Student("Kiran", "DS", 78)));
>
> // highest marks first; equal marks -> alphabetical by name
> list.sort(Comparator.comparingInt(Student::marks).reversed()
>                     .thenComparing(Student::name));
> list.forEach(s -> System.out.println(s.name() + " " + s.branch() + " " + s.marks()));
> ```
>
> ```text
> Asha DS 92
> Meena CSE 92
> Kiran DS 78
> Ravi CSE 78
> ```
>
> Read the chain like a sentence: *sort by marks, high to low, then by name*. Here `reversed()` sits **before** `thenComparing`, so it flips only the marks, and names stay A→Z. Sorting by `branch` then `name` instead gives `[Meena, Ravi, Asha, Kiran]`: CSE before DS, with names A→Z inside each branch.


Type-inference gotcha: `Comparator.comparing(e -> e.salary()).reversed()` may fail to compile because the lambda parameter is inferred as `Object` before `reversed()` is applied. Use a method reference (`Employee::salary`) or an explicit type: `Comparator.comparing((Employee e) -> e.salary()).reversed()`.

---

## 3. Bugs to Avoid

### 3.1 Subtraction overflow
```java
Comparator<Integer> broken = (a, b) -> a - b;   // WRONG
broken.compare(Integer.MIN_VALUE, 1);            // MIN_VALUE - 1 overflows to MAX_VALUE → "greater"!
Comparator<Integer> ok = Integer::compare;        // or Comparator.naturalOrder()
```
Always use `Integer.compare`, `Long.compare`, `Double.compare` (which also handles `NaN` and `-0.0` consistently).

In DSA you'll see `(a, b) -> a[0] - b[0]` for sorting intervals. It works only when values can't overflow (e.g., all non-negative and < 2³⁰). Prefer `Integer.compare(a[0], b[0])` — same speed, never wrong.

### 3.2 Comparing boxed values with `==` inside a comparator
`(a, b) -> a.getId() == b.getId() ? 0 : ...` breaks for `Long` IDs above 127 (Part 17). Use `Long.compare` on unboxed values or `equals`.

### 3.3 Inconsistent with `equals` in sorted collections
`TreeSet`/`TreeMap` use **only** `compareTo`/`compare` — not `equals` — to decide whether two elements are the same:
```java
Set<Employee> bySalary = new TreeSet<>(Comparator.comparingInt(Employee::salary));
bySalary.add(new Employee("Asha", "IT", 50_000, d1));
bySalary.add(new Employee("Ravi", "HR", 50_000, d2));   // compare == 0 → treated as a duplicate, NOT added!
bySalary.size();   // 1
```
Fix: add tie-breakers until the comparator distinguishes all distinct elements: `.thenComparing(Employee::name)`.

`BigDecimal` is the classic JDK example: `new BigDecimal("2.0").equals(new BigDecimal("2.00"))` is `false` (different scale) but `compareTo` returns 0, so a `HashSet` keeps both while a `TreeSet` keeps one.

### 3.4 Mutating sort keys after insertion
If an element's comparison fields change while it's in a `TreeSet`/`TreeMap`/`PriorityQueue`, the structure is corrupted (elements can't be found). Remove, modify, re-insert.

### 3.5 Non-transitive comparators
Comparators with tolerances (`Math.abs(a - b) < 0.01 ? 0 : ...`) aren't transitive and can trigger the TimSort "violates its general contract" exception.

---

## 4. Where Ordering Is Used

```java
list.sort(cmp);                                   // List.sort — stable TimSort
Collections.sort(list);                           // natural order
Arrays.sort(arr, cmp);                            // objects only (Integer[], not int[])
new TreeMap<>(cmp); new TreeSet<>(cmp);           // sorted collections
new PriorityQueue<>(cmp);                         // heap ordered by cmp
stream.sorted(cmp); stream.max(cmp); Collectors.maxBy(cmp);
Collections.max(coll, cmp); Collections.min(coll);
```
**Stability:** object sorts in Java (`List.sort`, `Arrays.sort(Object[])`) are stable — equal elements keep their relative order. So sorting by name and then (stably) by department gives "by department, then by name". Chaining with `thenComparing` is clearer.

To sort an `int[]` in descending order you must box it, or sort ascending and reverse/read backwards:
```java
int[] a = {5, 1, 4};
Arrays.sort(a);                                          // ascending; iterate backwards for descending
Integer[] boxed = {5, 1, 4};
Arrays.sort(boxed, Collections.reverseOrder());
int[] desc = Arrays.stream(a).boxed().sorted(Comparator.reverseOrder()).mapToInt(Integer::intValue).toArray();
```

---

## 5. DSA Patterns

```java
// Sort intervals by start, then by end
int[][] intervals = {{1, 3}, {2, 6}, {8, 10}, {1, 2}};
Arrays.sort(intervals, (x, y) -> x[0] != y[0] ? Integer.compare(x[0], y[0]) : Integer.compare(x[1], y[1]));
// or: Arrays.sort(intervals, Comparator.<int[]>comparingInt(x -> x[0]).thenComparingInt(x -> x[1]));

// Min-heap and max-heap
PriorityQueue<Integer> minHeap = new PriorityQueue<>();
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());

// Heap of pairs [node, dist] ordered by distance (Dijkstra)
PriorityQueue<int[]> pq = new PriorityQueue<>(Comparator.comparingInt(p -> p[1]));

// Sort words by frequency desc, then alphabetically (Top K Frequent Words)
Map<String, Integer> freq = ...;
List<String> words = new ArrayList<>(freq.keySet());
words.sort((x, y) -> !freq.get(x).equals(freq.get(y))
        ? Integer.compare(freq.get(y), freq.get(x))     // note: equals on Integer, not ==
        : x.compareTo(y));

// Largest number from digits: custom concatenation order
String[] s = {"3", "30", "34", "5", "9"};
Arrays.sort(s, (x, y) -> (y + x).compareTo(x + y));    // "9534330"

// Sort characters of a string
char[] cs = str.toCharArray(); Arrays.sort(cs); String sorted = new String(cs);
```

---

## 6. Backend Perspective
* **Database ordering beats in-memory sorting** for large data: `ORDER BY` with an index, or Spring Data `Sort.by("createdAt").descending()` / `Pageable`. Sort in Java only data that's already in memory and small.
* Sorting by user-supplied fields: whitelist allowed fields and map each to a `Comparator` (or a SQL column) — never pass raw input into `ORDER BY`.
* Locale-aware ordering of human text: `Collator.getInstance(Locale.forLanguageTag("hi-IN"))` — `String.compareTo` compares UTF-16 code units, not dictionary order.

---

## 7. Interview Notes (Q&A)

**Q1: `Comparable` vs `Comparator`?** `Comparable.compareTo` is implemented by the class itself (one natural order, `java.lang`). `Comparator.compare` is a separate object (any number of orders, `java.util`, lambda-friendly).

**Q2: Why is `return a - b;` a bad comparator?** Integer overflow can flip the sign. Use `Integer.compare`.

**Q3: What does "consistent with equals" mean, and why does it matter?** `compareTo == 0` exactly when `equals` is true. Sorted sets/maps use the comparator for identity, so inconsistency makes them drop or merge elements unexpectedly.

**Q4: How do you sort by multiple fields?** `Comparator.comparing(A).thenComparing(B).thenComparing(C)`.

**Q5: Is `Collections.sort` stable? What algorithm does it use?** Yes; TimSort (hybrid merge/insertion sort), O(n log n) worst, O(n) on sorted runs.

**Q6: How do you create a max-heap in Java?** `new PriorityQueue<>(Comparator.reverseOrder())` or `(a, b) -> Integer.compare(b, a)`.

**Q7: What is "Comparison method violates its general contract"?** TimSort detected a comparator that isn't transitive/antisymmetric (e.g., subtraction overflow, random results, tolerance-based comparison).

---

## 8. Quick Revision Summary
- `Comparable` = natural order inside the class; `Comparator` = external, composable.
- Contract: antisymmetric, transitive, consistent; ideally consistent with `equals`.
- Build with `comparing`, `comparingInt`, `thenComparing`, `reversed`, `reverseOrder`, `nullsFirst/Last`.
- Never subtract; use `Integer.compare`/`Long.compare`/`Double.compare`.
- TreeSet/TreeMap dedupe by comparator → add tie-breakers.
- Java object sorts are stable (TimSort).

## 9. References
- `java.lang.Comparable`, `java.util.Comparator` Javadoc
- *Effective Java*, Item 14 (Consider implementing Comparable)
