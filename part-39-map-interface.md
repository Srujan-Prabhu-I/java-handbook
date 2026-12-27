# Part 39 — The `Map` Interface

> **Prerequisites:** Parts 21 (equals/hashCode), 32 (Lambdas), 33 (Collections overview).

---

## Overview

A `Map<K, V>` associates unique **keys** with **values**: user ID → user, word → count, node → neighbours, request path → handler. It's the most important data structure for both backend code (caches, lookups, grouping, JSON-like data) and DSA (frequency counting, memoization, two-sum style lookups). This chapter covers the interface itself — the classic methods, the Java 8 "compute" family, views, and the implementations' trade-offs. Part 40 then explains how `HashMap` works inside.

## Learning Objectives
1. Use the core map operations and the views (`keySet`, `values`, `entrySet`).
2. Use `getOrDefault`, `putIfAbsent`, `computeIfAbsent`, `computeIfPresent`, `compute` and `merge` idiomatically.
3. Know how each method treats `null` values and which are atomic in `ConcurrentHashMap`.
4. Choose between `HashMap`, `LinkedHashMap`, `TreeMap`, `EnumMap`, `ConcurrentHashMap` and immutable maps.
5. Apply map idioms to DSA problems.

---

## 1. Core Operations

```java
Map<String, Integer> stock = new HashMap<>();
stock.put("apple", 10);              // returns previous value (null if none)
stock.put("apple", 12);              // replaces: returns 10
stock.get("apple");                  // 12
stock.get("mango");                  // null — absent (or mapped to null!)
stock.containsKey("apple");          // true
stock.containsValue(12);             // true — O(n) scan
stock.remove("apple");               // returns 12
stock.size(); stock.isEmpty(); stock.clear();
stock.putAll(Map.of("a", 1, "b", 2));
```

**`get` returning `null` is ambiguous** for maps that allow null values: absent or mapped to `null`? Use `containsKey`, or better, avoid storing `null` values altogether.

Keys must have correct and **stable** `equals`/`hashCode` (hash maps) or `compareTo` (tree maps). A key mutated after insertion may never be found again.

---

## 2. Views

```java
Set<String> keys = map.keySet();                    // live views backed by the map
Collection<Integer> values = map.values();
Set<Map.Entry<String, Integer>> entries = map.entrySet();

for (Map.Entry<String, Integer> e : map.entrySet()) {
    String k = e.getKey();
    int v = e.getValue();
    e.setValue(v * 2);                              // writes through to the map
}
keys.remove("apple");                               // removes the mapping from the map
map.values().removeIf(v -> v == 0);                 // removes all mappings with value 0
map.entrySet().removeIf(e -> e.getKey().startsWith("tmp"));
```
Views don't support `add`. Iterate `entrySet()` (or use `forEach`) when you need both key and value.

`Map.entry(k, v)` (Java 9) creates an immutable entry; `new AbstractMap.SimpleEntry<>(k, v)` a mutable one — handy as a generic pair.

---

## 3. The Java 8 Default Methods

| Method | Behaviour | Typical use |
|---|---|---|
| `getOrDefault(k, def)` | Value, or `def` if the key is absent | Counting reads, defaults |
| `putIfAbsent(k, v)` | Puts only if absent (or mapped to `null`); returns the existing value or `null` | First-writer-wins |
| `computeIfAbsent(k, k -> v)` | If absent, computes and stores the value; returns the current (existing or new) value | **Multimap / lazy init / memoization** |
| `computeIfPresent(k, (k, old) -> v)` | If present, recomputes; returning `null` **removes** the entry | Updating or deleting existing entries |
| `compute(k, (k, old) -> v)` | Always recomputes (`old` may be `null`); `null` result removes | General updates |
| `merge(k, v, (old, v) -> combined)` | If absent puts `v`; else stores `f(old, v)`; `null` result removes | **Counting / summing / concatenating** |
| `replace(k, v)`, `replace(k, old, new)` | Replace only if present / only if current value equals `old` | Conditional updates |
| `replaceAll((k, v) -> v2)` | Transform every value | Bulk update |
| `forEach((k, v) -> ...)` | Iterate | |

```java
// Frequency count
Map<String, Integer> freq = new HashMap<>();
for (String w : words) freq.merge(w, 1, Integer::sum);
// equivalent: freq.put(w, freq.getOrDefault(w, 0) + 1);

// Group into lists (multimap)
Map<String, List<Order>> byCustomer = new HashMap<>();
for (Order o : orders) byCustomer.computeIfAbsent(o.customer(), k -> new ArrayList<>()).add(o);

// Decrement and remove when zero (sliding-window counts)
freq.computeIfPresent(w, (k, c) -> c == 1 ? null : c - 1);

// Memoization
Map<Integer, Long> memo = new HashMap<>();
long fib(int n) {
    if (n < 2) return n;
    Long cached = memo.get(n);
    if (cached != null) return cached;
    long r = fib(n - 1) + fib(n - 2);
    memo.put(n, r);
    return r;
}
```
Caution: in a `HashMap`, the mapping function passed to `computeIfAbsent`/`compute`/`merge` **must not modify the same map** — doing so (e.g., the recursive `memo.computeIfAbsent(n, k -> fib(k-1) + fib(k-2))`) throws `ConcurrentModificationException` since Java 9. That's why the memo above uses `get` + `put`.

> **Try it yourself: counting and grouping.** The two idioms you'll write most often. A `TreeMap` is used here so the output comes out sorted and identical on every run:
>
> ```java
> String text = "the cat and the dog and the bird";
>
> Map<String, Integer> freq = new TreeMap<>();
> for (String w : text.split(" ")) {
>     freq.merge(w, 1, Integer::sum);          // absent -> 1, otherwise old + 1
> }
> System.out.println(freq);    // {and=2, bird=1, cat=1, dog=1, the=3}
>
> Map<Integer, List<String>> byLength = new TreeMap<>();
> for (String w : new TreeSet<>(Arrays.asList(text.split(" ")))) {   // distinct words, sorted
>     byLength.computeIfAbsent(w.length(), k -> new ArrayList<>()).add(w);
> }
> System.out.println(byLength);  // {3=[and, cat, dog, the], 4=[bird]}
> ```
>
> `computeIfAbsent(key, k -> new ArrayList<>())` means *"give me the list for this key, creating an empty one the first time"*. That's why `.add(w)` can follow it directly.
>
> The caution above is real: the recursive `memo.computeIfAbsent(n, k -> fib(k - 1) + fib(k - 2))` on a `HashMap` failed on JDK 25 with `java.util.ConcurrentModificationException at java.base/java.util.HashMap.computeIfAbsent`.


### `null` semantics
These methods treat a key mapped to `null` the same as an absent key, and a function result of `null` means "remove/don't store". `merge` throws `NullPointerException` if the given value is `null`.

### Atomicity
* On a plain `HashMap` nothing is atomic or thread-safe — not even `merge` or `computeIfAbsent`.
* On a **`ConcurrentHashMap`**, `putIfAbsent`, `compute*`, `merge` and conditional `replace`/`remove` are **atomic**: the function runs at most once per call, under a lock on that key's bin. Keep those functions short and never touch other keys of the same map inside them (risk of deadlock or `IllegalStateException: Recursive update`).
* `if (!map.containsKey(k)) map.put(k, v);` is a **check-then-act race** even on `ConcurrentHashMap` — use `putIfAbsent`/`computeIfAbsent`.

---

## 4. Implementations

| Implementation | Order | `get`/`put` | Null keys / values | Notes |
|---|---|---|---|---|
| `HashMap` | Unspecified | O(1) avg | 1 null key / yes | Default choice (Part 40) |
| `LinkedHashMap` | Insertion (or access) order | O(1) | yes / yes | Predictable iteration; LRU caches (Part 42) |
| `TreeMap` | Sorted by key | O(log n) | no (natural order) / yes | `floorKey`, `ceilingKey`, ranges (Part 43) |
| `EnumMap` | Enum declaration order | O(1), array-backed | no / yes | Enum keys (Part 44) |
| `ConcurrentHashMap` | Unspecified | O(1) | **no / no** | Thread-safe, atomic compute methods (Part 58) |
| `Hashtable` | Unspecified | O(1) | no / no | Legacy, fully synchronized — don't use |
| `IdentityHashMap` / `WeakHashMap` | Unspecified | O(1) | special-purpose (Part 44) | Identity keys / weak keys |
| `Map.of`, `Map.copyOf` | Unspecified (randomized) | O(1) | no / no | Immutable |

---

## 5. Immutable Maps

```java
Map<String, Integer> codes = Map.of("IN", 91, "US", 1);            // up to 10 pairs
Map<String, Integer> many = Map.ofEntries(Map.entry("IN", 91), Map.entry("US", 1));
Map<String, Integer> snapshot = Map.copyOf(mutableMap);
```
* No `null` keys or values; duplicate keys in `Map.of` → `IllegalArgumentException`.
* Iteration order is deliberately randomized per JVM run — never depend on it. Need order? `new LinkedHashMap<>(...)` or `TreeMap`.

---

## 6. DSA Idioms

```java
// Two Sum: value → index
int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> seen = new HashMap<>();
    for (int i = 0; i < nums.length; i++) {
        Integer j = seen.get(target - nums[i]);
        if (j != null) return new int[]{j, i};
        seen.put(nums[i], i);
    }
    return new int[0];
}

// Subarray sum equals K: prefix-sum → count
int subarraySum(int[] nums, int k) {
    Map<Integer, Integer> count = new HashMap<>();
    count.put(0, 1);
    int sum = 0, res = 0;
    for (int x : nums) {
        sum += x;
        res += count.getOrDefault(sum - k, 0);
        count.merge(sum, 1, Integer::sum);
    }
    return res;
}

// Group anagrams: canonical key → list
Map<String, List<String>> groups = new HashMap<>();
for (String s : strs) {
    char[] cs = s.toCharArray(); Arrays.sort(cs);
    groups.computeIfAbsent(new String(cs), k -> new ArrayList<>()).add(s);
}

// Graph with arbitrary node labels
Map<String, List<String>> graph = new HashMap<>();
graph.computeIfAbsent(u, k -> new ArrayList<>()).add(v);
```
When keys are small integers or lowercase letters, an `int[]` (`new int[26]`, `new int[n]`) is faster than a `HashMap<Integer, Integer>` — no hashing, no boxing.

Boxing trap: `map.get(a) == map.get(b)` on `Map<String, Integer>` compares `Integer` references — fine for values in −128…127, false for larger equal values. Use `.equals` (or unbox to `int`).

---

## 7. Backend Perspective
* **In-memory caches:** don't use a bare static `HashMap` — it's unbounded (memory leak) and not thread-safe. Use Caffeine (Spring's `@Cacheable` with a Caffeine cache manager) for size limits and expiry.
* **Lookup tables built once** at startup can be immutable `Map.copyOf(...)` — safely shared by all request threads.
* **JSON:** Jackson maps JSON objects to `Map<String, Object>` when you don't have a DTO (prefer a DTO/record for anything with a known shape).
* **Grouping query results** in memory: `Collectors.groupingBy` (Part 47) or `computeIfAbsent`.

---

## 8. Interview Notes (Q&A)

**Q1: Why isn't `Map` a `Collection`?** Its elements are key–value pairs with different operations; it offers `Collection` views instead.

**Q2: `put` vs `putIfAbsent` vs `computeIfAbsent`?** `put` always overwrites. `putIfAbsent` writes a given value only if absent. `computeIfAbsent` computes the value lazily only if absent and returns the current value — ideal for multimaps.

**Q3: What does `merge` do?** Inserts the value if the key is absent; otherwise combines old and new values with the function (removing the entry if it returns `null`).

**Q4: Are `compute`/`merge` thread-safe?** Not on `HashMap`. On `ConcurrentHashMap` they're atomic per key.

**Q5: How do you iterate a map efficiently?** Over `entrySet()` or with `forEach`.

**Q6: `HashMap` vs `TreeMap` vs `LinkedHashMap`?** O(1) unordered; O(log n) sorted with navigation; O(1) with insertion/access order.

**Q7: Can `HashMap` have a null key? `ConcurrentHashMap`?** `HashMap`: one null key and null values. `ConcurrentHashMap`: neither (a `null` from `get` must unambiguously mean "absent").

**Q8: What happens if you mutate a key after putting it into a `HashMap`?** Its hash changes, so lookups search the wrong bucket; the entry is effectively lost (a memory leak).

---

## 9. Quick Revision Summary
- `put`/`get`/`remove`/`containsKey`; `get` → `null` is ambiguous with null values.
- Views: `keySet`, `values`, `entrySet` — live, removal writes through.
- `getOrDefault`, `putIfAbsent`, `computeIfAbsent` (multimap), `merge` (counting), `computeIfPresent` (decrement/remove).
- Don't modify the map inside its own compute functions.
- Atomic only on `ConcurrentHashMap`.
- `HashMap` default; `LinkedHashMap` ordered; `TreeMap` sorted; `EnumMap`; `Map.of` immutable, no nulls.

## 10. References
- `java.util.Map` Javadoc
- `java.util.concurrent.ConcurrentHashMap` Javadoc (atomicity of compute methods)
