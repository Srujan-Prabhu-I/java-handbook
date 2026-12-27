# Part 41 — `HashSet` & `LinkedHashSet`

> **Prerequisites:** Parts 39 (Map interface), 40 (HashMap internals).

---

## Overview

A `Set` stores **unique** elements. `HashSet` is the general-purpose implementation — O(1) `add`/`contains`/`remove` — and it's literally a `HashMap` underneath. `LinkedHashSet` adds predictable insertion order. You'll use sets for deduplication, "have I seen this?" checks (visited sets in BFS/DFS, cycle detection), membership filters and set algebra.

## Learning Objectives
1. Explain how `HashSet` is built on `HashMap` and how uniqueness is decided.
2. Know what `add` returns and how `equals`/`hashCode` affect behaviour.
3. Use `LinkedHashSet` when order matters.
4. Perform union, intersection and difference.
5. Apply sets to DSA problems.

---

## 1. `HashSet` = `HashMap` Keys

```java
public class HashSet<E> extends AbstractSet<E> implements Set<E>, Cloneable, Serializable {
    private transient HashMap<E, Object> map;
    private static final Object PRESENT = new Object();   // shared dummy value

    public boolean add(E e)          { return map.put(e, PRESENT) == null; }
    public boolean contains(Object o) { return map.containsKey(o); }
    public boolean remove(Object o)   { return map.remove(o) == PRESENT; }
}
```
Everything from Part 40 applies: hashing, buckets, collisions, treeification (chains ≥ 8 when the table has ≥ 64 buckets), load factor 0.75, resizing, one `null` element allowed, unspecified iteration order, fail-fast iterators, not thread-safe.

### Uniqueness
Two elements are duplicates when `a.hashCode() == b.hashCode()` **and** `a.equals(b)`. The consequences:
```java
record Point(int x, int y) { }                 // records generate equals/hashCode
Set<Point> pts = new HashSet<>();
pts.add(new Point(1, 2));
pts.add(new Point(1, 2));                      // false — duplicate
pts.size();                                    // 1

class P { int x, y; P(int x, int y) { this.x = x; this.y = y; } }   // no equals/hashCode
Set<P> ps = new HashSet<>();
ps.add(new P(1, 2)); ps.add(new P(1, 2));
ps.size();                                     // 2 — identity comparison
```

### `add` returns a boolean — use it
```java
if (!seen.add(x)) { /* x was already present: a duplicate */ }
```
`add` keeps the **original** element when a duplicate is added (it doesn't replace it) — `HashMap.put` replaces the value, but the key object in the node stays the same.

### Mutable elements
Changing a field used in `hashCode` after adding an element strands it in the wrong bucket: `contains` returns false, `remove` fails, and a second "equal" copy can be added. Keep set elements immutable.

---

## 2. Set Algebra

```java
Set<Integer> a = new HashSet<>(Set.of(1, 2, 3, 4));
Set<Integer> b = Set.of(3, 4, 5);

Set<Integer> union = new HashSet<>(a);  union.addAll(b);        // [1, 2, 3, 4, 5]
Set<Integer> inter = new HashSet<>(a);  inter.retainAll(b);     // [3, 4]
Set<Integer> diff  = new HashSet<>(a);  diff.removeAll(b);      // [1, 2]
boolean subset = a.containsAll(Set.of(1, 2));                   // true
boolean disjoint = Collections.disjoint(a, b);                  // false
```
These mutate the receiver — copy first, as above.

Performance trap: `a.removeAll(b)` on a `HashSet` iterates whichever side is smaller; if it iterates `a` and calls `b.contains` on a `List` `b`, it's O(|a|·|b|). Pass sets, not lists, to `removeAll`/`retainAll` on large inputs.

---

## 3. `LinkedHashSet` — Insertion Order

```java
Set<String> tags = new LinkedHashSet<>();
tags.add("java"); tags.add("spring"); tags.add("java");    // duplicate ignored
System.out.println(tags);                                   // [java, spring] — insertion order
```
* Extends `HashSet`, but is backed by a `LinkedHashMap`: each entry is also linked into a **doubly linked list** in insertion order.
* Same O(1) operations; slightly more memory (two extra references per entry).
* Re-inserting an existing element does **not** change its position.
* Iteration is O(n) regardless of capacity (follows the linked list, not the table).
* Java 21: implements `SequencedSet` → `getFirst()`, `getLast()`, `reversed()`, `addFirst`/`addLast` (which *move* an existing element to that end).

> **Try it yourself: three sets, three orders.** The same five sign-ups, with duplicates, put into each kind of set (tested on JDK 25):
>
> ```java
> List<String> signups = List.of("ravi", "asha", "ravi", "meena", "asha");
> System.out.println(new HashSet<>(signups));        // [asha, ravi, meena]  — no promised order
> System.out.println(new LinkedHashSet<>(signups));  // [ravi, asha, meena]  — first-seen order
> System.out.println(new TreeSet<>(signups));        // [asha, meena, ravi]  — sorted (Part 43)
> ```
>
> All three removed the duplicates; they differ only in order. A good rule: use `LinkedHashSet` to **remove duplicates while keeping the original order**.
>
> `add` returning `false` is the standard way to spot duplicates in a single pass: for `{4, 7, 1, 7, 9, 4}`, `if (!seen.add(x))` reports `7` and then `4`.


**Order-preserving deduplication:**
```java
List<String> unique = new ArrayList<>(new LinkedHashSet<>(listWithDuplicates));
List<String> unique2 = listWithDuplicates.stream().distinct().toList();   // also keeps first occurrences in order
```

When you need **sorted** order instead, use `TreeSet` (Part 43).

---

## 4. Immutable Sets and Other Implementations

* `Set.of(...)`, `Set.copyOf(...)`: immutable, no nulls, duplicates in `Set.of` throw `IllegalArgumentException`, iteration order randomized per run.
* `EnumSet`: bit-vector set for enum constants — use it for enums (Part 26).
* `Collections.newSetFromMap(new ConcurrentHashMap<>())` or `ConcurrentHashMap.newKeySet()`: a concurrent set.
* `CopyOnWriteArraySet`: small, read-mostly concurrent sets.

---

## 5. DSA Patterns

```java
// Contains duplicate
boolean hasDuplicate(int[] nums) {
    Set<Integer> seen = new HashSet<>();
    for (int x : nums) if (!seen.add(x)) return true;
    return false;
}

// Longest consecutive sequence in O(n)
int longestConsecutive(int[] nums) {
    Set<Integer> s = new HashSet<>();
    for (int x : nums) s.add(x);
    int best = 0;
    for (int x : s) {
        if (!s.contains(x - 1)) {                 // start of a sequence
            int len = 1;
            while (s.contains(x + len)) len++;
            best = Math.max(best, len);
        }
    }
    return best;
}

// Longest substring without repeating characters (sliding window)
int lengthOfLongestSubstring(String str) {
    Set<Character> window = new HashSet<>();
    int best = 0, left = 0;
    for (int right = 0; right < str.length(); right++) {
        while (!window.add(str.charAt(right))) window.remove(str.charAt(left++));
        best = Math.max(best, right - left + 1);
    }
    return best;
}

// Visited set for graph traversal with non-integer nodes
Set<String> visited = new HashSet<>();
// Grid cells as keys: encode as r * cols + c (an int), or use a record Cell(int r, int c)
Set<Integer> seenCells = new HashSet<>();
seenCells.add(r * cols + c);
```
Prefer `boolean[]`/`int[]` visited arrays when nodes are dense integers — no hashing or boxing. Don't use `int[]` as a set element: arrays use identity `equals`/`hashCode`; use a `record` or `List.of(r, c)` or an encoded `long`/`int` instead.

---

## 6. Interview Notes (Q&A)

**Q1: How does `HashSet` work internally?** It wraps a `HashMap`; elements are the keys and a shared dummy `PRESENT` object is the value.

**Q2: How does `HashSet` detect duplicates?** Same bucket via `hashCode`, then `equals`. Both must be overridden consistently.

**Q3: What does `add` return for a duplicate?** `false`, and the set is unchanged (the original element is kept).

**Q4: `HashSet` vs `LinkedHashSet` vs `TreeSet`?** Unordered O(1); insertion-ordered O(1) with a bit more memory; sorted O(log n) with navigation methods.

**Q5: Can a `HashSet` contain `null`?** Yes, one. `TreeSet` (natural order) and `Set.of` can't.

**Q6: Is `HashSet` thread-safe?** No. Use `ConcurrentHashMap.newKeySet()`.

**Q7: What's the time complexity of `contains`?** O(1) average; O(log n) worst for a tree bin.

---

## 7. Quick Revision Summary
- `HashSet` = `HashMap` keys + dummy value; O(1) add/contains/remove.
- Uniqueness = `hashCode` + `equals`; `add` returns false on duplicates.
- One null; unspecified order; not thread-safe; keep elements immutable.
- `LinkedHashSet`: insertion order (re-insert doesn't move); `SequencedSet` in Java 21.
- Set algebra: `addAll`, `retainAll`, `removeAll`, `containsAll` (mutate the receiver).
- DSA: seen/visited sets, consecutive sequences, sliding windows.

## 8. References
- OpenJDK source: `java.util.HashSet`, `java.util.LinkedHashSet`
- `java.util.Set` Javadoc
