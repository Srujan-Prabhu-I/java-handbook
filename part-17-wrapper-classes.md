# Part 17 — Wrapper Classes & Autoboxing

> **Prerequisites:** Parts 3, 4 and 15.

---

## Overview

Java has eight primitive types for speed, but many APIs — collections, generics, `Optional`, reflection — work only with **objects**. Each primitive therefore has a **wrapper class** (`int` ↔ `Integer`, etc.), and since Java 5 the compiler converts between them automatically (**autoboxing** and **unboxing**). That convenience hides several traps that appear constantly in interviews, DSA solutions and production code: identity comparisons, `null` unboxing, caches, and overload surprises.

## Learning Objectives
- Map each primitive to its wrapper and use the key wrapper methods (parsing, conversion, comparison, constants).
- Explain exactly what code the compiler generates for boxing and unboxing.
- Predict `==` results for wrappers (caching rules) and mixed wrapper/primitive comparisons.
- Avoid `NullPointerException` from unboxing, and performance problems from boxing in loops.
- Choose primitives vs wrappers in DTOs, entities and collections.

---

## 1. The Wrapper Classes


> **Why wrappers exist, in one error.** Java's collections hold **objects only**. Try to make a list of a primitive type, and the compiler refuses:
>
> ```java
> List<int> nums = new ArrayList<>();
> ```
>
> ```text
> error: unexpected type
>         List<int> nums = new ArrayList<>();
>              ^
> ```
>
> `List<Integer>` works, and thanks to autoboxing you can still write `nums.add(7)` and `int x = nums.get(0)`. Collections (`List`, `Map`, `Set`) are taught in Parts 33–41; this part uses them only as examples. Read `map.get(key)` as "look up a value, or `null` if it's missing".

| Primitive | Wrapper | Useful members |
|---|---|---|
| `byte` | `Byte` | `parseByte`, `MIN_VALUE`, `MAX_VALUE` |
| `short` | `Short` | `parseShort` |
| `int` | `Integer` | `parseInt(s)`, `parseInt(s, radix)`, `valueOf`, `toBinaryString`, `bitCount`, `compare`, `sum`, `max`, `MAX_VALUE` |
| `long` | `Long` | `parseLong`, `compare`, `bitCount`, `numberOfTrailingZeros` |
| `float` | `Float` | `parseFloat`, `isNaN`, `compare` |
| `double` | `Double` | `parseDouble`, `isNaN`, `isInfinite`, `compare` |
| `char` | `Character` | `isDigit`, `isLetter`, `isWhitespace`, `toUpperCase`, `getNumericValue` |
| `boolean` | `Boolean` | `parseBoolean`, `TRUE`, `FALSE` |

* All wrappers are **immutable** and `final`. `Integer x = 5; x++;` doesn't modify an object — it unboxes, adds, and boxes a *different* `Integer` into `x`.
* The numeric wrappers extend `java.lang.Number` (`intValue()`, `doubleValue()`, …).
* The wrapper constructors (`new Integer(5)`) are **deprecated for removal** (since Java 9/16). Use `Integer.valueOf(5)` or autoboxing.

> **Tested on JDK 25.** `Boolean.parseBoolean("TRUE")` is `true`, but `Boolean.parseBoolean("yes")` is `false`: only the word *true* (in any case) counts. `Integer.parseInt(" 42")` throws `NumberFormatException` because of the space, so call `trim()` first.


### Parsing and converting
```java
int a = Integer.parseInt("42");          // primitive
Integer b = Integer.valueOf("42");       // wrapper (may be cached)
int hex = Integer.parseInt("ff", 16);    // 255
String bin = Integer.toBinaryString(10); // "1010"
int n = Integer.parseInt(" 42");         // NumberFormatException — no whitespace allowed; trim first
long big = Long.parseLong("9000000000"); // beyond int range
double d = Double.parseDouble("3.14");
boolean flag = Boolean.parseBoolean("TRUE"); // true (case-insensitive); anything else → false, never throws
```

---

## 2. Autoboxing and Unboxing: What the Compiler Generates

```java
Integer obj = 10;       // compiler: Integer obj = Integer.valueOf(10);   (boxing)
int prim = obj;         // compiler: int prim = obj.intValue();           (unboxing)
List<Integer> list = new ArrayList<>();
list.add(7);            // list.add(Integer.valueOf(7))
int first = list.get(0);// list.get(0).intValue()
Integer sum = obj + 5;  // Integer.valueOf(obj.intValue() + 5)
```

Boxing and unboxing are pure compiler conveniences: the bytecode contains ordinary method calls. Two consequences follow:
1. **Unboxing a `null` throws `NullPointerException`** (it's `null.intValue()`).
2. **Each boxing may allocate** a new object (unless the value is cached).

---

## 3. The Caches and `==`

`Integer.valueOf(int)` returns cached objects for values from **−128 to 127** (the JLS requires this range for autoboxing). Outside the range, it normally creates new objects.

```java
Integer a = 127, b = 127;
System.out.println(a == b);        // true  — same cached object
Integer c = 128, d = 128;
System.out.println(c == d);        // false — two different objects
System.out.println(c.equals(d));   // true  — compare values with equals
```

| Wrapper | Cached values |
|---|---|
| `Byte`, `Short`, `Integer`, `Long` | −128 … 127 |
| `Character` | 0 … 127 |
| `Boolean` | `TRUE`, `FALSE` |
| `Float`, `Double` | none |

The `Integer` cache's upper bound can be raised with `-XX:AutoBoxCacheMax=N` (or `-Djava.lang.Integer.IntegerCache.high=N`). This is exactly why code that compares `Integer`s with `==` "works in tests" (small IDs) and fails in production (large IDs).

**Rule:** compare wrapper values with `equals` (or `Objects.equals` when either may be null), or unbox explicitly (`a.intValue() == b.intValue()`, `Integer.compare(a, b)`).

### Mixed comparisons
When one operand of `==`, `<`, `+` etc. is a primitive, the wrapper is unboxed and **values** are compared:
```java
Integer big = 1000;
System.out.println(big == 1000);     // true  — unboxed numeric comparison
Long l = 1000L;
System.out.println(l == 1000);       // true  — l unboxed, 1000 widened to long
Integer none = null;
// System.out.println(none == 0);    // NullPointerException (unboxing null)
```

### `equals` across wrapper types is always `false`
```java
Long id = 1L;
System.out.println(id.equals(1));        // false — 1 is boxed to Integer, and Long.equals requires a Long
System.out.println(id.equals(1L));       // true

Map<Long, String> users = new HashMap<>();
users.put(1L, "Alice");
System.out.println(users.get(1));        // null! get(Object) receives an Integer, which is never equal to a Long
```
This exact bug — querying a `Map<Long, …>` with an `int` — is very common with database IDs.

---

## 4. Unboxing `null`: Where the NPE Hides

```java
Integer count = map.get("missing");   // null
int c = count;                        // NPE
if (count > 0) { }                    // NPE — '>' unboxes
int total = count + 1;                // NPE
boolean flag = (Boolean) null;        // NPE when assigned to boolean

int qty = condition ? map.get(key) : 0;   // NPE if map.get returns null (Part 4: ternary unboxing)

// Safe alternatives
int c1 = map.getOrDefault("missing", 0);
int c2 = Objects.requireNonNullElse(count, 0);
```
Also: method parameters of type `int` receiving an `Integer` that is `null`, and `switch` on a `null` `Integer`, both throw NPE.

> **What the NPE looks like.**
>
> ```text
> Integer count = null;
> int x = count;
> Exception in thread "main" java.lang.NullPointerException:
>   Cannot invoke "java.lang.Integer.intValue()" because "<local8>" is null
> ```
>
> There's no `.intValue()` in your source code, yet the message mentions it. When you see `intValue()`, `longValue()` or `booleanValue()` in an NPE, look for a wrapper that was **unboxed** while it was `null`. (Compile with `-g` to see the variable name instead of `<local8>`, as Part 15 showed.)


---

## 5. Overloading and Boxing

Overload resolution tries methods **without boxing first** (Part 6):
```java
List<Integer> list = new ArrayList<>(List.of(5, 6, 7));
list.remove(1);                  // remove(int index) → removes 6 (the element at index 1)
list.remove(Integer.valueOf(5)); // remove(Object)    → removes the value 5
System.out.println(list);        // [7]

Set<Integer> set = new HashSet<>(List.of(1, 2, 3));
set.remove(1);                   // Set has no remove(int): boxes to Integer → removes the value 1
```

---

## 6. Performance: Primitives vs Wrappers

* An `int` is 4 bytes. An `Integer` is an object: typically 16 bytes on a 64-bit HotSpot JVM (12-byte header + 4-byte value), plus a 4- or 8-byte reference wherever it's stored.
* An `int[]` is one contiguous block; an `Integer[]` or `List<Integer>` is an array of references to separately allocated objects — more memory and more cache misses.
* Boxing in a hot loop allocates on every iteration (outside the cache range):

```java
Long sum = 0L;                                // wrapper accumulator
for (long i = 0; i < 1_000_000_000L; i++) {
    sum += i;                                 // unbox, add, box a NEW Long each iteration
}
long fast = 0L;                               // primitive accumulator: no allocation
```

**DSA note:** `int[]`/`long[]` beat `List<Integer>` for large numeric data; `Arrays.sort(int[])` is faster than sorting a `List<Integer>`; and a `HashMap<Integer, Integer>` used as a counter boxes on every update — for small key ranges, an `int[]` counter is far faster.

---

## 7. Handy Wrapper Utilities for DSA

```java
Integer.MAX_VALUE, Integer.MIN_VALUE      // sentinels for min/max searches (beware overflow when adding to them)
Integer.compare(a, b)                     // safe comparator logic (no subtraction overflow)
Integer.bitCount(mask)                    // number of set bits
Integer.highestOneBit(n), Integer.numberOfTrailingZeros(n)
Long.MAX_VALUE                            // "infinity" for long distances
Character.isLetterOrDigit(c), Character.toLowerCase(c)
Integer.toString(n, 2), Integer.parseInt(bits, 2)   // base conversion
Math.abs(Integer.MIN_VALUE) == Integer.MIN_VALUE    // true! overflow — use long or Math.absExact (Java 15+)
```

---

## 8. Backend Perspective

* **Optional database columns:** map a nullable column to a wrapper (`Integer age`) so "no value" is representable. A primitive `int` can't hold `null`; mapping a `NULL` column to it either fails or silently becomes `0`, depending on the framework.
* **Entity IDs:** JPA entities usually use `Long id` (wrapper): a `null` id marks a new, not-yet-persisted entity, which Spring Data uses to decide between insert and update.
* **JSON (Jackson):** a missing JSON field leaves a `boolean` field `false` but a `Boolean` field `null` — useful for PATCH semantics ("not provided" vs "set to false").
* **Comparisons:** always compare IDs with `equals`/`Objects.equals`, never `==`.
* **Collections of numbers:** `List<Long>`, `Map<Long, ...>` are fine for typical request sizes; switch to primitive arrays or specialized libraries only for large in-memory datasets.

---

## 9. Common Misconceptions

| Misconception | Reality |
|---|---|
| "`==` compares wrapper values." | It compares references (except when one side is a primitive, which forces unboxing). |
| "Autoboxing is free." | It may allocate an object per operation and can throw NPE on unboxing. |
| "All wrappers are cached." | Only small ranges; `Float`/`Double` aren't cached at all. |
| "`Long.equals(1)` is true for `Long` 1." | False — the argument is an `Integer`. |
| "`new Integer(5)` is the way to create one." | Deprecated for removal; use `Integer.valueOf(5)` or autoboxing. |

---

## 10. Interview Notes (Q&A)

**Q1: What do these print?**
```java
Integer a = 100, b = 100, c = 1000, d = 1000;
System.out.println(a == b);  // true  (cached −128..127)
System.out.println(c == d);  // false (different objects)
System.out.println(c.equals(d)); // true
System.out.println(c == 1000);   // true (unboxed comparison)
```

**Q2: What is autoboxing, and what can go wrong?** The compiler inserting `valueOf`/`xxxValue()` calls between primitives and wrappers. Pitfalls: NPE when unboxing `null`, identity comparison with `==`, hidden allocation in loops, and overload surprises (`remove(int)` vs `remove(Object)`).

**Q3: Why does `map.get(1)` return `null` for a `Map<Long, String>` containing key `1L`?** `1` boxes to an `Integer`; `Integer.equals(Long)` and `Long.equals(Integer)` are always false, and their hash codes may coincide but equality fails. Use `map.get(1L)`.

**Q4: Why is the `Integer` cache −128..127?** The JLS requires that boxing values in this range always yields the same object, so small, frequently used values are shared. The upper bound is configurable with `-XX:AutoBoxCacheMax`.

**Q5: Are wrapper classes immutable? What does `Integer i = 5; i++;` do?** Yes. `i++` unboxes, increments, and assigns a different `Integer` (the cached `6`) to `i`.

**Q6: When should you use `Integer` instead of `int` in a class?** When the value can legitimately be absent (nullable DB columns, optional JSON fields, generic type arguments, collections). Otherwise prefer `int`.

**Q7: What does `Math.abs(Integer.MIN_VALUE)` return?** `Integer.MIN_VALUE` (−2147483648), because +2147483648 doesn't fit in an `int`.

---

## 11. Best Practices

1. Prefer primitives for local variables, counters and arithmetic; use wrappers only when you need `null` or an object.
2. Compare wrappers with `equals`/`Objects.equals` or `Integer.compare`; never `==`.
3. Use `getOrDefault`/`Objects.requireNonNullElse` before unboxing values that may be null.
4. Match key types exactly in maps (`1L` for `Long` keys).
5. Avoid wrapper accumulators in loops.
6. Use `Integer.valueOf`, not the deprecated constructors.

---

## 12. Quick Revision Summary

* 8 primitives ↔ 8 immutable wrappers; numeric ones extend `Number`.
* Boxing = `valueOf(...)`, unboxing = `xxxValue()`; unboxing `null` → NPE.
* Caches: `Byte/Short/Integer/Long` −128..127, `Character` 0..127, `Boolean` both values, no float/double cache.
* `==` on two wrappers = identity; with a primitive operand = numeric comparison.
* `Long.equals(Integer)` is always false.
* Overload resolution prefers no-boxing methods (`List.remove(int)`).
* Boxing allocates; prefer primitive arrays for big numeric data.

## 13. References
* JLS §5.1.7 (Boxing conversion), §5.1.8 (Unboxing conversion), §15.21.1 (Numerical equality)
* Javadoc: `java.lang.Integer`, `java.lang.Long`, `java.lang.Character`
* *Effective Java*, Item 61: Prefer primitive types to boxed primitives
