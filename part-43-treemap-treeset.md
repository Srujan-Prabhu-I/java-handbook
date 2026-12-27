# Part 43 — `TreeMap` & `TreeSet`: Sorted, Navigable Collections

> **Prerequisites:** Parts 37 (Comparator), 39 (Map interface), 41 (HashSet).

---

## Overview

`TreeMap` keeps its keys **sorted** at all times, and `TreeSet` (built on it) keeps sorted unique elements. They're backed by a **red-black tree**, so every operation is O(log n). Their real value is the **navigation** API: "the largest key ≤ x", "all events between 9:00 and 17:00", "the next available slot". These are workhorses in DSA (interval problems, sweep lines, sliding windows with order statistics) and handy in backend code (time-series buckets, rate tiers, consistent hashing rings).

## Learning Objectives
1. Explain the red-black tree backing and the O(log n) guarantees.
2. Use `floor`, `ceiling`, `lower`, `higher`, `first`, `last`, `poll*`.
3. Use range views (`headMap`, `tailMap`, `subMap`, `descendingMap`).
4. Understand comparator-based equality and null handling.
5. Apply `TreeMap`/`TreeSet` to classic problems.

---

## 1. Internals

* `TreeMap` stores `Entry{key, value, left, right, parent, color}` nodes in a **red-black tree** — a self-balancing binary search tree whose height is at most ~2·log₂(n+1).
* Keys are ordered by their **natural order** (`Comparable`) or a `Comparator` passed to the constructor.
* `TreeSet<E>` wraps a `TreeMap<E, Object>` (like `HashSet` wraps `HashMap`).
* `get`, `put`, `remove`, `containsKey`, `floorKey`, etc.: **O(log n)**; `firstKey`/`lastKey` O(log n); iteration in sorted order O(n).
* Implements `NavigableMap` → `SortedMap` → `SequencedMap` (Java 21).

**Equality comes from the comparator**, not `equals`: two keys with `compare(a, b) == 0` are the same key (Part 37 §3.3). Comparators must be consistent and transitive.

**Nulls:** with natural ordering, `null` keys throw `NullPointerException` (`compareTo` can't be called on null). Null *values* are fine. A comparator such as `Comparator.nullsFirst(...)` can permit null keys.

---

## 2. Navigation

```java
TreeMap<Integer, String> grades = new TreeMap<>(Map.of(90, "A", 80, "B", 70, "C", 60, "D"));

grades.firstKey();          // 60
grades.lastEntry();         // 90=A
grades.floorKey(85);        // 80   — greatest key ≤ 85
grades.ceilingKey(85);      // 90   — least key ≥ 85
grades.lowerKey(80);        // 70   — greatest key < 80
grades.higherKey(80);       // 90   — least key > 80
grades.floorKey(50);        // null — nothing ≤ 50
grades.floorEntry(85).getValue();   // "B" — score 85 earns a B
grades.pollFirstEntry();    // removes and returns 60=D
```

| Method | Returns | When nothing qualifies |
|---|---|---|
| `floorKey(x)` | greatest ≤ x | `null` |
| `ceilingKey(x)` | least ≥ x | `null` |
| `lowerKey(x)` | greatest < x | `null` |
| `higherKey(x)` | least > x | `null` |
| `firstKey()` / `lastKey()` | min / max | **throws** `NoSuchElementException` |
| `firstEntry()` / `pollFirstEntry()` | min entry (/ and remove) | `null` |

`TreeSet` has the same methods without the `Key` suffix: `floor`, `ceiling`, `lower`, `higher`, `first`, `last`, `pollFirst`, `pollLast`.

Careful with unboxing: `int k = map.floorKey(x);` throws NPE when there's no such key. Store the result as `Integer` and check for `null`.

> **Try it yourself: a grading table in five lines.** `floorEntry` answers "which band does this score fall in?", which would otherwise take a chain of `if`s:
>
> ```java
> static String grade(TreeMap<Integer, String> cutoffs, int score) {
>     Map.Entry<Integer, String> e = cutoffs.floorEntry(score);   // greatest cutoff ≤ score
>     return e == null ? "F" : e.getValue();
> }
>
> TreeMap<Integer, String> cutoffs = new TreeMap<>(Map.of(90, "A", 80, "B", 70, "C", 60, "D"));
> for (int s : new int[]{95, 85, 70, 61, 42}) System.out.print(s + "=" + grade(cutoffs, s) + " ");
> // 95=A 85=B 70=C 61=D 42=F
> System.out.println(cutoffs);    // {60=D, 70=C, 80=B, 90=A} — always sorted by key
> ```
>
> The unboxing trap, as JDK 25 reports it:
>
> ```text
> int bad = cutoffs.floorKey(50);
> NullPointerException: Cannot invoke "java.lang.Integer.intValue()" because the return value
> of "java.util.TreeMap.floorKey(Object)" is null
> ```
>
> To add a new band later (say `50 → "E"`), you change one `put` and nothing else.


---

## 3. Range Views

```java
NavigableMap<Integer, String> sub = grades.subMap(70, true, 90, false);   // [70, 90)
SortedMap<Integer, String> below80 = grades.headMap(80);                  // keys < 80
NavigableMap<Integer, String> from80 = grades.tailMap(80, true);          // keys ≥ 80
NavigableMap<Integer, String> desc = grades.descendingMap();              // reverse order view
NavigableSet<Integer> keys = grades.navigableKeySet();

TreeSet<Integer> set = new TreeSet<>(List.of(1, 5, 9, 13));
set.subSet(4, true, 10, true);    // [5, 9]
set.headSet(9);                   // [1, 5]
set.descendingSet();              // [13, 9, 5, 1]
```
Views are **live**: changes flow both ways, and inserting a key outside a view's range through the view throws `IllegalArgumentException`. Building a view is O(log n); iterating it is proportional to its size. `subMap(...).size()` is O(size of range), not O(1).

---

## 4. `TreeMap` vs `HashMap` vs `PriorityQueue`

| Need | Use |
|---|---|
| Fast lookups, no order | `HashMap` — O(1) |
| Sorted keys, floor/ceiling, ranges | `TreeMap` — O(log n) |
| Only repeated access to the min (or max) | `PriorityQueue` — O(1) peek, O(log n) poll, less memory |
| Min **and** max, or removal of arbitrary elements, plus ordering | `TreeMap`/`TreeSet` (`PriorityQueue.remove(Object)` is O(n)) |
| Sorted multiset (duplicates) | `TreeMap<E, Integer>` counts |

---

## 5. DSA Patterns

### Sorted multiset with counts
```java
TreeMap<Integer, Integer> ms = new TreeMap<>();
void add(int x)    { ms.merge(x, 1, Integer::sum); }
void remove(int x) { ms.computeIfPresent(x, (k, c) -> c == 1 ? null : c - 1); }
int min() { return ms.firstKey(); }
int max() { return ms.lastKey(); }
```
Used for "sliding window maximum − minimum ≤ limit" (LeetCode 1438) and similar problems.

### Contains Duplicate III (|i − j| ≤ k and |a[i] − a[j]| ≤ t)
```java
boolean containsNearbyAlmostDuplicate(int[] nums, int k, int t) {
    TreeSet<Long> window = new TreeSet<>();
    for (int i = 0; i < nums.length; i++) {
        Long ceil = window.ceiling((long) nums[i] - t);      // smallest ≥ nums[i] - t
        if (ceil != null && ceil <= (long) nums[i] + t) return true;
        window.add((long) nums[i]);
        if (i >= k) window.remove((long) nums[i - k]);
    }
    return false;
}
```

### Interval booking (My Calendar I)
```java
class MyCalendar {
    private final TreeMap<Integer, Integer> bookings = new TreeMap<>();   // start → end
    public boolean book(int start, int end) {
        Map.Entry<Integer, Integer> prev = bookings.floorEntry(start);
        Integer nextStart = bookings.ceilingKey(start);
        if (prev != null && prev.getValue() > start) return false;   // overlaps previous
        if (nextStart != null && nextStart < end) return false;      // overlaps next
        bookings.put(start, end);
        return true;
    }
}
```

### Sweep line / difference map (Meeting Rooms II — max overlap)
```java
int minMeetingRooms(int[][] intervals) {
    TreeMap<Integer, Integer> delta = new TreeMap<>();
    for (int[] iv : intervals) {
        delta.merge(iv[0], 1, Integer::sum);
        delta.merge(iv[1], -1, Integer::sum);
    }
    int rooms = 0, best = 0;
    for (int d : delta.values()) { rooms += d; best = Math.max(best, rooms); }   // sorted by time
    return best;
}
```

### Time-based key-value store
```java
Map<String, TreeMap<Integer, String>> store = new HashMap<>();
void set(String k, String v, int ts) { store.computeIfAbsent(k, x -> new TreeMap<>()).put(ts, v); }
String get(String k, int ts) {
    TreeMap<Integer, String> tm = store.get(k);
    if (tm == null) return "";
    Map.Entry<Integer, String> e = tm.floorEntry(ts);    // latest value at or before ts
    return e == null ? "" : e.getValue();
}
```

---

## 6. Backend Uses
* **Tiered pricing / tax slabs:** `slabs.floorEntry(income)` → applicable rate.
* **Consistent hashing ring:** `ring.ceilingEntry(hash(key))`, wrapping to `firstEntry()` — picks the server for a key.
* **Time-series bucketing:** `TreeMap<Instant, Metric>` with `subMap(from, to)` for range queries in memory.
* For persisted data, a database index with `ORDER BY`/`WHERE ts BETWEEN` does the same job at scale.

---

## 7. Interview Notes (Q&A)

**Q1: How is `TreeMap` implemented?** A red-black tree (self-balancing BST); O(log n) for get/put/remove/navigation.

**Q2: `TreeMap` vs `HashMap`?** Sorted with navigation methods, O(log n), no null keys (natural order) vs unordered O(1) with one null key.

**Q3: How does `TreeSet` decide duplicates?** By `compareTo`/`compare` returning 0 — not `equals`.

**Q4: `floorKey` vs `lowerKey`?** `floorKey(x)` is ≤ x; `lowerKey(x)` is strictly < x.

**Q5: Why does `new TreeSet<>().add(null)` throw?** Natural ordering calls `compareTo` on the key; null can't be compared.

**Q6: When would you use `TreeMap` over `PriorityQueue`?** When you need both ends, arbitrary removal in O(log n), floor/ceiling queries or range views.

**Q7: What does `headMap(k)` return?** A live view of all entries with keys strictly less than `k` (`headMap(k, true)` to include `k`).

---

## 8. Quick Revision Summary
- Red-black tree; O(log n) operations; sorted iteration.
- Order by natural order or comparator; comparator decides equality.
- No null keys under natural ordering.
- `floor ≤`, `ceiling ≥`, `lower <`, `higher >`; `first/last` throw when empty, `*Entry`/`poll*` return null.
- Live range views: `headMap`, `tailMap`, `subMap`, `descendingMap`.
- DSA: multisets, sliding windows with order, intervals, sweep lines, floor lookups.

## 9. References
- OpenJDK source: `java.util.TreeMap` (CLR red-black tree)
- CLRS, Ch. 13 (Red-Black Trees)
- `java.util.NavigableMap` Javadoc
