# Part 33 — The Collections Framework: Overview & Choosing a Collection

> **Prerequisites:** Parts 21 (equals/hashCode), 22 (Interfaces), 25 (Generics), 32 (Lambdas).

---

## Overview

The Java Collections Framework (JCF, `java.util`) is a set of **interfaces** (`List`, `Set`, `Queue`, `Deque`, `Map`), **implementations** (`ArrayList`, `HashMap`, `ArrayDeque`, …) and **algorithms** (`Collections.sort`, `binarySearch`, …). It's the most-used part of the JDK in both backend code and DSA. This chapter is the map: the hierarchy, what each interface promises, a complexity cheat sheet, how to pick the right implementation, immutable collections, Sequenced Collections (Java 21) and the common pitfalls. Parts 34–45 then go deep on each piece.

## Learning Objectives
1. Draw the collection hierarchy and state each interface's contract.
2. Pick the right implementation from a description of the access pattern.
3. Quote time complexities for common operations.
4. Use factory methods, immutable and unmodifiable collections correctly.
5. Use the Sequenced Collections API.
6. Avoid the classic pitfalls (concurrent modification, mutable keys, `Arrays.asList`).

---

## 1. Why a Framework?

Arrays are fixed-size and have no behaviour beyond indexing. Collections give you growable structures, standard algorithms, and — most importantly — **interfaces**, so code can depend on `List` rather than on `ArrayList` (Part 22 §2). Every collection works with generics (Part 25), iterators (Part 34), the enhanced `for` loop, and streams (Part 47).

---

## 2. The Hierarchy

```
Iterable<E>
└── Collection<E>
    ├── SequencedCollection<E>  (Java 21)
    │   ├── List<E> ............ ArrayList, LinkedList, (Vector, Stack — legacy), CopyOnWriteArrayList
    │   ├── Deque<E> ........... ArrayDeque, LinkedList, ConcurrentLinkedDeque, LinkedBlockingDeque
    │   └── SequencedSet<E>
    │       ├── LinkedHashSet
    │       └── SortedSet<E> → NavigableSet<E> ... TreeSet, ConcurrentSkipListSet
    ├── Set<E> ................. HashSet, EnumSet, CopyOnWriteArraySet
    └── Queue<E> ............... PriorityQueue, (Deque above), BlockingQueue family, ConcurrentLinkedQueue

Map<K,V>    (NOT a Collection)
├── HashMap, Hashtable (legacy), IdentityHashMap, WeakHashMap, EnumMap
├── ConcurrentMap → ConcurrentHashMap
└── SequencedMap<K,V> (Java 21)
    ├── LinkedHashMap
    └── SortedMap → NavigableMap ... TreeMap, ConcurrentSkipListMap
```

`Map` is not a `Collection` because its elements are key–value pairs, but it offers collection *views*: `keySet()`, `values()`, `entrySet()`.

> **Try it yourself: the three you'll use most.** Before the details, use one of each. `List`, `Set` and `Map` cover most everyday needs:
>
> ```java
> import java.util.*;
>
> public class Tour {
>     public static void main(String[] args) {
>         // List: ordered, duplicates allowed, access by index
>         List<String> names = new ArrayList<>();
>         names.add("Asha");
>         names.add("Ravi");
>         names.add("Asha");                       // duplicate is fine
>         System.out.println(names);               // [Asha, Ravi, Asha]
>         System.out.println(names.get(1));        // Ravi
>         System.out.println(names.size());        // 3
>
>         // Set: no duplicates, fast "is it there?"
>         Set<String> unique = new HashSet<>(names);
>         System.out.println(unique.size());             // 2
>         System.out.println(unique.contains("Ravi"));   // true
>         System.out.println(unique.add("Ravi"));        // false: already present
>
>         // Map: key -> value lookups
>         Map<String, Integer> marks = new HashMap<>();
>         marks.put("Asha", 92);
>         marks.put("Ravi", 78);
>         marks.put("Asha", 95);                   // same key: value replaced
>         System.out.println(marks.get("Asha"));   // 95
>         System.out.println(marks.get("Meena"));  // null: no such key
>         System.out.println(marks.getOrDefault("Meena", 0));   // 0
>         for (Map.Entry<String, Integer> e : marks.entrySet()) {
>             System.out.println(e.getKey() + " -> " + e.getValue());
>         }
>     }
> }
> ```
>
> The last loop printed `Asha -> 95` and then `Ravi -> 78`, but a `HashMap` makes **no promise about order**, so don't rely on it (Part 40 explains why). Note the pattern on the left of each `=`: the variable's type is the **interface** (`List`, `Set`, `Map`), and only the `new` names a concrete class. That's "programming to an interface" from Part 22.
>
> How to choose between the three:
> - Do you need **positions or duplicates**? Use a `List`.
> - Do you only care **whether** something is there? Use a `Set`.
> - Do you need to **look something up by a key**? Use a `Map`.


---

## 3. The Interfaces' Contracts

| Interface | Ordered? | Duplicates? | Access | Key methods |
|---|---|---|---|---|
| `List` | Yes, by index (insertion order) | Yes | By index | `get(i)`, `set(i,e)`, `add(i,e)`, `remove(i)`, `indexOf`, `subList` |
| `Set` | Depends on implementation | **No** (uses `equals`/`hashCode`, or `compareTo` for sorted sets) | Membership | `add` (returns false if present), `contains`, `remove` |
| `SortedSet` / `NavigableSet` | Sorted | No | Range queries | `first`, `last`, `floor`, `ceiling`, `headSet`, `tailSet` |
| `Queue` | FIFO or priority | Yes | Head only | `offer`/`poll`/`peek` (return special values) vs `add`/`remove`/`element` (throw) |
| `Deque` | Both ends | Yes | Head and tail | `offerFirst/Last`, `pollFirst/Last`, `push`/`pop` (stack) |
| `Map` | Depends on implementation | Keys unique | By key | `put`, `get`, `getOrDefault`, `containsKey`, `merge`, `computeIfAbsent`, `entrySet` |

---

## 4. Complexity Cheat Sheet


> **Reading O(1), O(n), O(log n).** Big-O describes how the work **grows** as the collection gets bigger (*n* = number of elements):
> - **O(1)**, constant: the same speed with 10 elements or 10 million. Example: `list.get(i)` on an `ArrayList`.
> - **O(log n)**, logarithmic: grows very slowly. A million elements need only about 20 steps (2²⁰ ≈ 1,000,000). Example: `TreeMap.get`.
> - **O(n)**, linear: twice the elements, twice the work. Example: `list.contains(x)`, which may check every element.
> - *Amortized O(1)* means usually O(1), with an occasional expensive step (such as resizing the array) that averages out.
>
> Part 45 covers complexity in more depth for DSA.

| Implementation | add / offer | remove | get / contains | Iteration order | Nulls |
|---|---|---|---|---|---|
| `ArrayList` | O(1) amortized at end; O(n) in middle | O(n) (shift) | `get(i)` O(1); `contains` O(n) | Insertion | Yes |
| `LinkedList` | O(1) at ends | O(1) at ends / via iterator; O(n) to find | `get(i)` O(n) | Insertion | Yes |
| `ArrayDeque` | O(1) amortized at both ends | O(1) at ends | — | Head to tail | **No** |
| `PriorityQueue` | O(log n) | `poll` O(log n); `remove(Object)` O(n) | `peek` O(1); `contains` O(n) | **Not sorted** (heap order) | No |
| `HashSet` / `HashMap` | O(1) average | O(1) average | O(1) average (O(log n) worst with tree bins) | Unspecified | One null key |
| `LinkedHashSet` / `LinkedHashMap` | O(1) | O(1) | O(1) | Insertion (or access order) | One null key |
| `TreeSet` / `TreeMap` | O(log n) | O(log n) | O(log n) | Sorted | No null keys (natural order) |
| `EnumSet` / `EnumMap` | O(1) | O(1) | O(1) | Enum declaration order | No null keys |
| `ConcurrentHashMap` | O(1) average | O(1) | O(1) | Unspecified | **No nulls** |
| `CopyOnWriteArrayList` | O(n) (copies) | O(n) | O(1) get | Insertion | Yes |

---

## 5. Choosing an Implementation

| You need… | Use |
|---|---|
| An ordered list, mostly reading by index / appending | `ArrayList` (default choice) |
| A stack or FIFO queue (single thread) | `ArrayDeque` (not `Stack`, not `LinkedList`) |
| Always take the smallest/largest (top-k, Dijkstra, scheduling) | `PriorityQueue` |
| Uniqueness / fast membership test | `HashSet` |
| Uniqueness + insertion order | `LinkedHashSet` |
| Sorted unique elements, floor/ceiling/range | `TreeSet` |
| Key → value lookup | `HashMap` (default choice) |
| Key → value with predictable order / LRU cache | `LinkedHashMap` |
| Sorted keys, range queries, nearest key | `TreeMap` |
| Enum keys | `EnumMap` / `EnumSet` |
| Shared between threads | `ConcurrentHashMap`, `CopyOnWriteArrayList` (read-mostly), `BlockingQueue` (producer–consumer) — Part 58 |
| Fixed data that must not change | `List.of`, `Set.of`, `Map.of`, `List.copyOf` |

**`LinkedList` is rarely the right answer.** Its O(1) insertion only applies when you already hold an iterator at the position; finding the position is O(n), and each node costs ~24+ bytes plus poor cache locality. `ArrayList` and `ArrayDeque` beat it in almost every benchmark.

---

## 6. Creating Collections

```java
List<String> mutable = new ArrayList<>();                 // diamond infers <String>
List<String> sized = new ArrayList<>(10_000);             // pre-size if you know the size
Map<String, Integer> m = HashMap.newHashMap(100);         // Java 19: holds 100 entries without resizing
                                                           // (new HashMap<>(n) sets the bucket capacity, not the
                                                           //  entry count; with load factor 0.75 it can resize
                                                           //  before n entries — e.g. new HashMap<>(120) resizes at 97)

// Immutable factories (Java 9+)
List<String> l = List.of("a", "b", "c");
Set<Integer> s = Set.of(1, 2, 3);                          // iteration order unspecified (and varies)
Map<String, Integer> mm = Map.of("a", 1, "b", 2);          // up to 10 pairs
Map<String, Integer> big = Map.ofEntries(Map.entry("a", 1), Map.entry("b", 2));
List<String> copy = List.copyOf(mutable);                  // immutable snapshot

// Legacy helpers — know their quirks
List<String> fixed = Arrays.asList("x", "y");               // fixed-size, write-through view of the array
List<String> view = Collections.unmodifiableList(mutable);  // read-only VIEW (reflects changes to `mutable`)
List<String> empty = Collections.emptyList();
```

### Properties of `List.of` / `Set.of` / `Map.of`
* Truly unmodifiable: `add`, `remove`, `set`, `put` throw `UnsupportedOperationException`.
* **No nulls:** `List.of(null)` → NPE; even `List.of(1).contains(null)` throws NPE.
* `Set.of`/`Map.of` reject **duplicate** elements/keys with `IllegalArgumentException`.
* Shallowly immutable (elements may be mutable — Part 27 §2).
* Value-based: don't synchronize on them or rely on identity.

### `Arrays.asList` traps
```java
List<String> list = Arrays.asList("a", "b");
list.set(0, "z");        // OK — writes through to the array
// list.add("c");        // UnsupportedOperationException — fixed size
int[] nums = {1, 2, 3};
Arrays.asList(nums);     // List<int[]> with ONE element! Use Arrays.stream(nums).boxed().toList()
```

---

## 7. Sequenced Collections (Java 21)

Before Java 21 there was no common way to get "the first/last element" or "reverse view" across `List`, `Deque`, `LinkedHashSet` and `LinkedHashMap`. JEP 431 added:

```java
interface SequencedCollection<E> extends Collection<E> {
    SequencedCollection<E> reversed();
    void addFirst(E e);  void addLast(E e);
    E getFirst();        E getLast();
    E removeFirst();     E removeLast();
}
interface SequencedMap<K,V> extends Map<K,V> {
    SequencedMap<K,V> reversed();
    Map.Entry<K,V> firstEntry(); Map.Entry<K,V> lastEntry();
    Map.Entry<K,V> pollFirstEntry(); Map.Entry<K,V> pollLastEntry();
    V putFirst(K k, V v); V putLast(K k, V v);
    SequencedSet<K> sequencedKeySet(); SequencedCollection<V> sequencedValues(); ...
}
```
```java
List<Integer> nums = new ArrayList<>(List.of(1, 2, 3));
nums.getFirst();            // 1    (instead of nums.get(0))
nums.getLast();             // 3    (instead of nums.get(nums.size() - 1))
for (int n : nums.reversed()) { }   // reverse VIEW, no copy

LinkedHashMap<String, Integer> lhm = new LinkedHashMap<>();
lhm.putLast("a", 1);
lhm.firstEntry();
```
Unmodifiable lists throw `UnsupportedOperationException` from `addFirst`/`removeLast`; sorted sets throw from `addFirst`/`addLast` (position is determined by ordering). On an empty collection, `getFirst()` throws `NoSuchElementException`.

---

## 8. The `Collections` and `Arrays` Utility Classes

```java
Collections.sort(list);                         // or list.sort(null) / list.sort(comparator)
Collections.reverse(list);
Collections.shuffle(list);
Collections.swap(list, i, j);
Collections.max(list); Collections.min(list, cmp);
Collections.frequency(list, x);
Collections.binarySearch(sortedList, key);      // list must be sorted
Collections.nCopies(5, 0);                      // immutable [0,0,0,0,0]
Collections.unmodifiableMap(map); Collections.synchronizedList(list);   // wrappers (views)
Collections.reverseOrder();                     // comparator

Arrays.sort(arr); Arrays.fill(arr, -1); Arrays.binarySearch(arr, key);
Arrays.toString(arr); Arrays.deepToString(grid); Arrays.equals(a, b); Arrays.copyOf(arr, n);
```
`List.sort` and `Collections.sort` use **TimSort** — stable, O(n log n), O(n) on nearly sorted input. `Arrays.sort(int[])` uses dual-pivot quicksort (not stable, but stability is meaningless for primitives).

---

## 9. Collection Methods You Should Know (Java 8+)

```java
list.removeIf(x -> x < 0);                         // safe removal while "iterating"
list.replaceAll(String::trim);
list.forEach(System.out::println);
map.getOrDefault(k, 0);
map.putIfAbsent(k, v);
map.computeIfAbsent(k, key -> new ArrayList<>()).add(v);   // multimap idiom
map.merge(word, 1, Integer::sum);                          // frequency count idiom
map.compute(k, (key, old) -> old == null ? 1 : old + 1);
map.forEach((k, v) -> ...);
map.entrySet().removeIf(e -> e.getValue() == 0);
coll.toArray(String[]::new);                               // Java 11
coll.stream()...                                           // Part 47
```

---

## 10. Pitfalls

1. **Modifying while iterating with for-each** → `ConcurrentModificationException`. Use `Iterator.remove()` or `removeIf` (Part 34).
2. **Mutable objects as `HashMap` keys / `HashSet` elements**: changing a field used in `hashCode` after insertion "loses" the entry.
3. **Missing `equals`/`hashCode`** on element classes: `contains`, `remove` and `Set` uniqueness silently use identity.
4. **Inconsistent `compareTo` and `equals`** in `TreeSet`/`TreeMap`: elements that compare as 0 are treated as duplicates (Part 37).
5. **`List.remove(int)` vs `remove(Object)`** on a `List<Integer>` (Part 6).
6. **Assuming `HashMap`/`HashSet`/`Set.of` iteration order** — it's unspecified and can change between runs and versions.
7. **Thread safety**: none of `ArrayList`, `HashMap`, `HashSet`, `ArrayDeque`, `PriorityQueue` is thread-safe.
8. **Returning internal collections** from getters → callers can mutate your object's state. Return `List.copyOf` or an unmodifiable view.

---

## 11. Interview Notes (Q&A)

**Q1: Why doesn't `Map` extend `Collection`?** Its unit is a key–value pair with different operations (`put(k, v)`, `get(k)`); it exposes collection views instead.

**Q2: `ArrayList` vs `LinkedList`?** ArrayList: contiguous array, O(1) random access, amortized O(1) append, cache-friendly. LinkedList: doubly linked nodes, O(n) access, O(1) at the ends, more memory. Prefer ArrayList (and ArrayDeque for queues).

**Q3: `HashSet` vs `LinkedHashSet` vs `TreeSet`?** O(1) unordered; O(1) insertion-ordered; O(log n) sorted with navigation methods.

**Q4: `Collections.unmodifiableList` vs `List.of` vs `List.copyOf`?** Read-only view of a mutable list vs immutable list vs immutable copy.

**Q5: What are Sequenced Collections?** Java 21 interfaces giving a uniform `getFirst`/`getLast`/`addFirst`/`reversed()` API to ordered collections and maps.

**Q6: What is a fail-fast iterator?** One that throws `ConcurrentModificationException` when it detects structural modification not made through itself (via a `modCount` check) — best-effort, not a guarantee.

**Q7: Which collections allow `null`?** ArrayList, LinkedList, HashMap/HashSet (one null key), LinkedHashMap. Not: ArrayDeque, PriorityQueue, TreeMap keys (natural order), ConcurrentHashMap, `List.of` family.

**Q8: How do you make a collection thread-safe?** Use a concurrent collection (`ConcurrentHashMap`, `CopyOnWriteArrayList`, `BlockingQueue`) — preferred — or a `Collections.synchronizedX` wrapper (and synchronize manually when iterating).

---

## 12. Quick Revision Summary
- Interfaces: `List`, `Set`, `Queue`, `Deque`, `Map` (+ sorted/navigable/sequenced variants).
- Defaults: `ArrayList`, `HashMap`, `HashSet`, `ArrayDeque`; `PriorityQueue` for min/max; `TreeMap` for sorted/range.
- `List.of` family: immutable, no nulls, no duplicates for sets/maps.
- `Arrays.asList`: fixed-size view; with `int[]` gives `List<int[]>`.
- Java 21: `getFirst`, `getLast`, `reversed()`, `putFirst`.
- Pitfalls: CME, mutable keys, missing equals/hashCode, thread safety.

## 13. References
- Oracle Java Tutorials: Collections trail
- JEP 269 (Collection factories), JEP 431 (Sequenced Collections)
- `java.util` Javadoc: collection framework overview
