# Part 40 — `HashMap` Internals

> **Prerequisites:** Parts 21 (equals/hashCode), 39 (Map interface).

---

## Overview

"How does `HashMap` work internally?" is the single most asked Java interview question. A complete answer covers: the bucket array, how the index is computed from `hashCode()`, collisions and chaining, treeification into red-black trees, load factor and resizing (including the clever lo/hi split), the `null` key, why keys must be immutable, and why `HashMap` is unsafe across threads. This chapter covers all of it, based on the OpenJDK 8+ implementation (unchanged in its essentials through Java 25).

## Learning Objectives
1. Walk through `put` and `get` step by step.
2. Explain hash spreading and power-of-two table sizes.
3. Explain collisions, chaining and treeification thresholds.
4. Explain load factor, threshold and resizing, including how nodes are split.
5. Explain the `equals`/`hashCode` contract's role and the mutable-key problem.
6. Explain why `HashMap` isn't thread-safe and compare it with `Hashtable` and `ConcurrentHashMap`.

---

## 1. The Data Structure

```java
public class HashMap<K, V> extends AbstractMap<K, V> implements Map<K, V>, Cloneable, Serializable {
    transient Node<K, V>[] table;      // the bucket array; length is always a power of two
    transient int size;                // number of mappings
    transient int modCount;            // for fail-fast iterators
    int threshold;                     // resize when size exceeds this (= capacity * loadFactor)
    final float loadFactor;            // default 0.75

    static class Node<K, V> implements Map.Entry<K, V> {
        final int hash;                // cached (spread) hash of the key
        final K key;
        V value;
        Node<K, V> next;               // next node in the same bucket
    }
}
```

```
table:  [0] → null
        [1] → (hash, "apple", 10) → (hash, "grape", 4) → null      ← collision chain
        [2] → null
        [3] → (hash, "kiwi", 7) → null
        ...
       [15] → TreeNode root (red-black tree when the bin is large)
```
* The table is created **lazily** on the first `put` (default capacity **16**, threshold **12**).
* `new HashMap<>(n)` rounds `n` up to the next power of two (`tableSizeFor`).

---

## 2. From `hashCode()` to a Bucket Index

```java
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);   // spread high bits into low bits
}
int index = (table.length - 1) & hash;     // same as hash % length when length is a power of two
```

**Why power-of-two sizes?** `(n - 1) & hash` is a single, fast bitwise AND instead of a division, and it's always non-negative.

**Why the `h ^ (h >>> 16)` spread?** With a small table the mask keeps only the lowest bits (16 buckets → 4 bits). Hash codes that differ only in their upper bits (common for, e.g., `Float` keys or IDs with fixed low bits) would all collide. XOR-ing the upper 16 bits into the lower 16 lets them influence the index — cheaply.

**`null` key:** hashed to 0, so it always lives in bucket 0. `HashMap` allows one `null` key.

> **Try it yourself: compute real bucket numbers.** The bucket diagram above is only an illustration. This program computes the real index for a 16-bucket table, using the same two steps `HashMap` uses:
>
> ```java
> static int spread(Object key) {
>     int h = key.hashCode();
>     return h ^ (h >>> 16);                 // same as HashMap.hash()
> }
>
> for (String k : new String[]{"apple", "grape", "kiwi", "Aa", "BB"}) {
>     int index = (16 - 1) & spread(k);      // table of 16 buckets
>     System.out.printf("%-6s hashCode=%-11d bucket=%d%n", k, k.hashCode(), index);
> }
> ```
>
> ```text
> apple  hashCode=93029210    bucket=1
> grape  hashCode=98615627    bucket=11
> kiwi   hashCode=3292336     bucket=2
> Aa     hashCode=2112        bucket=0
> BB     hashCode=2112        bucket=0
> ```
>
> `"Aa"` and `"BB"` have the **same hash code** (Part 9), so they always share a bucket. `HashMap` then uses `equals` to tell them apart within that bucket. `String.hashCode` is fixed by its specification, so you'll get these exact numbers on any JVM.


---

## 3. `put(key, value)` Step by Step

1. If the table is `null` or empty → `resize()` to create it.
2. Compute `hash = hash(key)` and `i = (n - 1) & hash`.
3. **Empty bucket** → place a new `Node` there.
4. **Non-empty bucket** → walk the bin:
   * If a node has the **same hash and an equal key** (`p.hash == hash && (p.key == key || key.equals(p.key))`), replace its value and return the old value (no structural change, `modCount` unchanged).
   * If the bin is a tree → insert into the red-black tree.
   * Otherwise append a new node at the **tail** of the chain (Java 8+; Java 7 inserted at the head). If the bin already held **8** nodes (`TREEIFY_THRESHOLD`) before this append — i.e., the new node is the 9th — call `treeifyBin`.
5. `modCount++`; if `++size > threshold` → `resize()`.

Note the order of checks: comparing the cached `hash` int first is cheap and filters out most non-matches before the more expensive `equals` call.

## 4. `get(key)`

1. Compute the hash and index.
2. Check the first node in the bucket (hash, then `==`, then `equals`).
3. If it's a tree bin → tree lookup, O(log k).
4. Else walk the chain.
5. Return the value, or `null`.

Average cost: O(1) — each bucket holds about `loadFactor` entries on average when hash codes are well distributed.

---

## 5. Collisions and Treeification

A **collision** is two keys landing in the same bucket — either because their hash codes are equal (`"Aa".hashCode() == "BB".hashCode()`, both 2112), or because different hashes map to the same index.

* **Chaining:** colliding entries form a singly linked list in the bucket.
* **Treeification (Java 8):** when a node is added to a chain that already has **8** nodes (`TREEIFY_THRESHOLD`) **and the table has at least 64 buckets** (`MIN_TREEIFY_CAPACITY`), the bin is converted to a **red-black tree** of `TreeNode`s → worst-case lookup in that bin becomes O(log k) instead of O(k). If the table is smaller than 64, `HashMap` **resizes** instead — doubling usually spreads the chain out.
* **Untreeify:** when a tree bin shrinks to **6** or fewer nodes (`UNTREEIFY_THRESHOLD`) during a resize split, it converts back to a list. (The gap between 8 and 6 avoids flipping back and forth.)
* **Ordering inside a tree bin:** nodes are ordered primarily by **hash value**. For equal hashes, if the keys are `Comparable` with the same class, `compareTo` is used; otherwise a tie-breaking order (class name, then `System.identityHashCode`) is used. Keys don't have to be `Comparable` — but for many keys with *identical* hash codes, being `Comparable` lets lookups stay O(log k).
* Why 8? Under random hash codes and load factor 0.75, bin sizes follow a Poisson distribution with λ ≈ 0.5; the probability of a bin reaching 8 is about 0.00000006. Tree bins are a defence against **bad `hashCode` implementations** and **hash-flooding attacks** (an attacker sending many keys with colliding hashes, e.g., crafted JSON field names or query parameters), not a normal-case optimization. `TreeNode`s are about twice the size of `Node`s.

---

## 6. Load Factor, Threshold and Resizing

* **Load factor** (default **0.75**): how full the table may get. `threshold = capacity × loadFactor` (16 × 0.75 = 12).
* When `size > threshold`, the table **doubles** (16 → 32 → 64 …) and every entry is moved.
* 0.75 balances memory (fewer empty buckets) against collisions (shorter chains). Higher → less memory, more collisions; lower → the opposite.
* Maximum capacity is 2³⁰ buckets.

### The lo/hi split (why resizing is cheaper than rehashing)
With capacity doubling from `n` to `2n`, the new index of each node depends on exactly **one extra bit** of its hash — the bit `hash & n`:
* if `(hash & oldCap) == 0` → the node stays at **index `j`** (the "lo" list),
* otherwise → it moves to **index `j + oldCap`** (the "hi" list).

```
oldCap = 16, node in bucket 5:
  hash ...0 0101  → (hash & 16) == 0  → new bucket 5
  hash ...1 0101  → (hash & 16) != 0  → new bucket 21 (5 + 16)
```
So `resize()` walks each old bucket once, splits its chain into two lists **preserving their relative order**, and places them at `j` and `j + oldCap`. No `hashCode()` calls are repeated — the cached `hash` field is reused. Tree bins are split the same way and untreeified if a half has ≤ 6 nodes.

### Pre-sizing
Every resize is O(n) and allocates a new array. If you know the number of entries, size the map up front:
```java
Map<String, User> users = HashMap.newHashMap(10_000);       // Java 19+: room for 10,000 entries
Map<String, User> old = new HashMap<>((int) (10_000 / 0.75f) + 1);   // pre-Java 19 equivalent
```
Note `new HashMap<>(10_000)` sets the *capacity* (rounded to 16,384, threshold 12,288) — fine here, but in general capacity ≠ entry count.

---

## 7. `equals` and `hashCode` — the Contract in Action

* If two keys are `equals`, they **must** have the same `hashCode`; otherwise `get` looks in the wrong bucket and never finds the entry.
* Equal hash codes for unequal keys are allowed (collisions) — just slower.
* A class that overrides `equals` but not `hashCode` breaks `HashMap`/`HashSet` (Part 21).

### Mutable keys
```java
class Key { int id; Key(int id) { this.id = id; }
    @Override public boolean equals(Object o) { return o instanceof Key k && k.id == id; }
    @Override public int hashCode() { return Integer.hashCode(id); } }

Map<Key, String> m = new HashMap<>();
Key k = new Key(1);
m.put(k, "one");
k.id = 2;                       // hash changes, but the node stays in bucket for hash(1)
m.get(k);                       // null — looks in the bucket for hash(2)
m.get(new Key(1));              // null — right bucket, but equals fails (k.id is now 2)
m.size();                       // 1 — the entry is stranded: a memory leak
```
Use immutable keys: `String`, wrappers, records with immutable components, enums.

### Why `String` makes a great key
Immutable, good distribution, and its hash is **cached** in the `String` object after the first computation — so repeated lookups don't rehash the characters.

---

## 8. Iteration Order and Fail-Fast

* Iteration goes through the table bucket by bucket — the order depends on hash codes and capacity, **can change after a resize**, and is not insertion order. Need order → `LinkedHashMap`/`TreeMap`.
* Iterators are fail-fast via `modCount` (Part 34).
* Iteration cost is O(capacity + size): a huge mostly-empty table (after many removals) iterates slowly — the table never shrinks.

---

## 9. Thread Safety: `HashMap` vs `Hashtable` vs `ConcurrentHashMap`

`HashMap` is **not thread-safe**. Concurrent writes can:
* **lose updates** (two threads write the same empty bucket; one node is overwritten),
* make `size` inaccurate,
* leave readers seeing partially constructed state during a resize,
* in **Java 7**, create a **cycle in a bucket's linked list** during concurrent resizes — because Java 7's transfer reversed chains (head insertion). A later `get` on that bucket would loop forever at 100% CPU. Java 8's order-preserving tail insertion and lo/hi split removed that specific failure, but `HashMap` is still unsafe — data loss and corrupted structure remain possible.

| | `HashMap` | `Hashtable` | `Collections.synchronizedMap` | `ConcurrentHashMap` |
|---|---|---|---|---|
| Thread-safe | No | Yes | Yes | Yes |
| Locking | None | Every method on `this` | Every method on a mutex | CAS for empty bins; per-bin `synchronized` on the first node for updates; lock-free reads |
| Null keys/values | 1 / yes | No / no | as wrapped map | **No / no** |
| Atomic compound ops | No | No (beyond single calls) | No | `putIfAbsent`, `compute*`, `merge` |
| Iterators | Fail-fast | Fail-fast (Enumeration not) | Fail-fast; must lock while iterating | Weakly consistent |
| Status | Default | Legacy | Rarely needed | Use for shared maps |

`ConcurrentHashMap` (Java 8+) is covered in Part 58: it uses the same table + chaining + treeification ideas, with CAS-based insertion into empty bins, fine-grained locks per bin, cooperative multi-threaded resizing, and `LongAdder`-style size counting. Why no nulls? In a concurrent map, `get(k) == null` must unambiguously mean "absent" — otherwise there's no atomic way to distinguish "absent" from "mapped to null".

---

## 10. Performance Summary

| Operation | Average | Worst (Java 8+) |
|---|---|---|
| `get`, `put`, `remove`, `containsKey` | O(1) | O(log n) per bin with tree bins (O(n) if keys aren't comparable and all hashes are identical) |
| `containsValue` | O(n) | O(n) |
| Iteration | O(capacity + n) | |
| Resize | O(n), amortized O(1) per insertion | |

Memory: each entry is a `Node` (~32 bytes with compressed oops) plus the key and value objects, plus the table slot. For large primitive-keyed maps in DSA, consider arrays, or (outside the JDK) primitive-collection libraries.

---

## 11. Interview Notes (Q&A)

**Q1: How does `HashMap.put` work?** Spread the key's `hashCode` (`h ^ h>>>16`), index with `(n-1) & hash`, place in an empty bucket or walk the bin: replace the value if an equal key exists, else append (treeify at 8 when capacity ≥ 64); then resize if size exceeds the threshold.

**Q2: Why is the capacity a power of two?** So the index is a cheap bit mask, and so resizing can split each bin into "stay" and "move by oldCap" using one hash bit.

**Q3: What happens on a collision?** Entries chain in a linked list; long chains (≥ 8, table ≥ 64) become red-black trees.

**Q4: What is the load factor? Why 0.75?** The fill ratio that triggers resizing. 0.75 trades memory against collision probability.

**Q5: What changed in Java 8?** Tree bins, tail insertion, order-preserving lo/hi resize split (no rehash), the simpler hash spreading function.

**Q6: Why did `HashMap` cause infinite loops in Java 7?** Concurrent resizes with head-insertion transfer could create a cyclic chain; `get` on it would spin forever. Java 8 fixed that symptom, but `HashMap` is still not thread-safe.

**Q7: Can you use a mutable object as a key?** You can, but if fields used by `hashCode`/`equals` change after insertion, the entry becomes unreachable. Use immutable keys.

**Q8: What if `hashCode` always returns the same value?** Every key lands in one bucket: O(n) lookups for a linked bin; after treeification O(log n) (best with `Comparable` keys).

**Q9: `HashMap` vs `Hashtable`?** `Hashtable` is synchronized, legacy, and forbids nulls. `HashMap` is unsynchronized and allows one null key. For concurrency use `ConcurrentHashMap`.

**Q10: Where is the `null` key stored?** Bucket 0 (its hash is 0).

**Q11: Does `HashMap` maintain insertion order?** No; use `LinkedHashMap`.

**Q12: How would you size a `HashMap` for 1 million entries?** `HashMap.newHashMap(1_000_000)` (Java 19+), or capacity `expected / 0.75 + 1`.

---

## 12. Quick Revision Summary
- Table of buckets (power of two, default 16, lazy); `Node{hash, key, value, next}`.
- `hash = h ^ (h >>> 16)`; `index = (n - 1) & hash`; null key → bucket 0.
- Collision → chain (tail insertion) → tree when a node joins a bin that already has 8, if capacity ≥ 64 (else resize); back to list at 6.
- Load factor 0.75; resize doubles; nodes split into lo (`j`) and hi (`j + oldCap`) by `hash & oldCap`.
- Keys need consistent, stable `equals`/`hashCode`; immutable keys.
- Not thread-safe (lost updates; Java 7 infinite loop); use `ConcurrentHashMap`.

## 13. References
- OpenJDK source: `java.util.HashMap` (see the "Implementation notes" comment at the top)
- JEP 180: Handle Frequent HashMap Collisions with Balanced Trees
- *Java Concurrency in Practice*, §5.2.1 (ConcurrentHashMap)
