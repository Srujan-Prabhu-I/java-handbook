# Part 44 — Specialized Maps: `EnumMap`, `IdentityHashMap`, `WeakHashMap`

> **Prerequisites:** Parts 26 (Enums), 31 (Reference types), 40 (HashMap internals).

---

## Overview

Beyond `HashMap`, `LinkedHashMap` and `TreeMap`, the JDK has three special-purpose maps. `EnumMap` is something you should use routinely whenever keys are enum constants. `IdentityHashMap` and `WeakHashMap` are niche tools — mostly used inside frameworks — but they come up in interviews because they deliberately break the usual `Map` rules. This chapter covers what each one does, how it works, and when (not) to use it.

## Learning Objectives
1. Use `EnumMap` (and `EnumSet`) and explain why they're faster than hash-based versions.
2. Explain `IdentityHashMap`'s reference-equality semantics and its use cases.
3. Explain how `WeakHashMap` releases entries and its pitfalls.
4. Pick the right map for a requirement.

---

## 1. `EnumMap`

```java
enum Day { MON, TUE, WED, THU, FRI, SAT, SUN }

Map<Day, List<String>> schedule = new EnumMap<>(Day.class);
schedule.put(Day.WED, List.of("Standup", "1:1"));
schedule.put(Day.MON, List.of("Planning"));
System.out.println(schedule);    // {MON=[Planning], WED=[Standup, 1:1]} — always declaration order
```

### How it works
* Backed by an **array** of length `values().length`; a key's slot is its `ordinal()`. No hashing, no collisions, no node objects.
* `get`/`put`/`remove`/`containsKey` are O(1) with a tiny constant — faster and much smaller than `HashMap`.
* Iteration is always in **enum declaration order**.
* `null` keys are not allowed (`NullPointerException`); `null` values are.
* Iterators are **weakly consistent** (never throw `ConcurrentModificationException`).
* Not thread-safe.

### `EnumSet`
The set counterpart: a **bit vector** (a single `long` for enums with ≤ 64 constants — `RegularEnumSet`; a `long[]` beyond that — `JumboEnumSet`). Bulk operations like `containsAll` and `retainAll` are single bitwise operations.
```java
EnumSet<Day> weekend = EnumSet.of(Day.SAT, Day.SUN);
EnumSet<Day> weekdays = EnumSet.complementOf(weekend);
EnumSet<Day> midweek = EnumSet.range(Day.TUE, Day.THU);
EnumSet<Permission> perms = EnumSet.noneOf(Permission.class);
```
Use `EnumSet` instead of `int` bit flags (`READ | WRITE`): it's type-safe and just as fast.

### Typical uses
* Per-state configuration or handlers: `EnumMap<OrderStatus, Handler>`.
* Counting by category: `EnumMap<Category, Long>`; or `Collectors.groupingBy(Item::category, () -> new EnumMap<>(Category.class), counting())`.
* State-transition tables (Part 26 §5).

---

## 2. `IdentityHashMap`

```java
Map<String, Integer> identity = new IdentityHashMap<>();
String a = new String("key");
String b = new String("key");
identity.put(a, 1);
identity.put(b, 2);
identity.size();      // 2 — a and b are equal() but different objects
identity.get("key");  // null — the literal is yet another object
```

### Semantics and internals
* Compares keys with **`==`** and hashes them with **`System.identityHashCode`**, ignoring `equals`/`hashCode`. This **intentionally violates** the general `Map` contract.
* Implemented with **linear probing** in a single `Object[]` that stores keys and values in alternating slots (no `Node` objects) — compact and fast.
* Allows `null` keys and values; not thread-safe.

### When it's the right tool
* **Graph traversal over object graphs** where you must track *which objects* you've visited, regardless of their `equals` — deep copy/cloning, serializers (detecting cycles and shared references), object-graph diffing.
* **Proxies or keys with broken/expensive `equals`**, where identity is what you mean.
* Canonicalization tables in frameworks.

In everyday application code you almost never need it.

---

## 3. `WeakHashMap`

Keys are held through **`WeakReference`s** (Part 31 §7). When a key is no longer strongly reachable anywhere else, the GC may clear it, and the entry is removed from the map the next time the map is accessed (it polls an internal `ReferenceQueue` on `get`, `put`, `size`, etc.).

```java
Map<Object, String> metadata = new WeakHashMap<>();
Object key = new Object();
metadata.put(key, "info");
key = null;               // no strong references left
System.gc();              // a hint; collection may happen later
metadata.size();          // very likely 0 after a GC — the entry was expunged
```

> **What a real run showed (JDK 25).** The snippet exactly as written printed **1**, not 0: in `main`, the single `System.gc()` hint didn't clear the entry. Two changes made the behaviour visible and reliable:
>
> ```java
> static Map<Object, String> metadata = new WeakHashMap<>();
> static void fill() { metadata.put(new Object(), "info"); }   // key is never stored anywhere else
>
> fill();
> System.out.println("before GC: " + metadata.size());          // 1
> for (int i = 0; i < 5 && metadata.size() > 0; i++) { System.gc(); Thread.sleep(50); }
> System.out.println("after GC:  " + metadata.size());          // 0
> ```
>
> The lesson is the one Part 31 teaches: **you can't decide when the GC runs**. A `WeakHashMap` entry disappears *eventually*, so never write code that depends on exactly when. The `EnumMap`, `EnumSet` and `IdentityHashMap` results above matched the comments exactly.


### Use case: attaching data to objects you don't control
Associate metadata with objects owned by someone else, without preventing them from being collected — for example, per-class caches in frameworks or listener registries.

### Pitfalls
1. **The value must not strongly reference the key.** If it does (directly, or via an inner class/lambda capturing the key), the key stays reachable through the map's own strong reference to the value — the entry is never cleared, and you've built a leak.
2. **Keys with value-based equality that are interned/cached** never go away: `String` literals (pooled), small `Integer`s (cached −128…127), enum constants. A `WeakHashMap<String, …>` keyed by literals behaves like a normal map.
3. **Not a general cache.** It evicts based on *key reachability*, not memory pressure or recency — entries can vanish right after creation or live forever. For caches, use Caffeine (size/time bounds, optionally `weakKeys()`/`softValues()`).
4. It uses `equals`/`hashCode` (not identity) for lookup, and it's not thread-safe (`Collections.synchronizedMap` if needed).

---

## 4. Choosing a Map

| Requirement | Map |
|---|---|
| General key → value | `HashMap` |
| Predictable order / LRU | `LinkedHashMap` |
| Sorted keys, ranges | `TreeMap` |
| Enum keys | **`EnumMap`** |
| Shared across threads | `ConcurrentHashMap` (sorted: `ConcurrentSkipListMap`) |
| Reference-equality keys | `IdentityHashMap` |
| Entries that disappear when keys are unreachable | `WeakHashMap` |
| Bounded cache with eviction | Caffeine (not a JDK map) |
| Fixed data | `Map.of` / `Map.copyOf` |

---

## 5. Interview Notes (Q&A)

**Q1: Why is `EnumMap` faster than `HashMap` for enum keys?** It's an array indexed by `ordinal()` — no hashing, collisions or node allocation — and iteration follows declaration order.

**Q2: Can `EnumMap` have a null key?** No.

**Q3: How does `IdentityHashMap` differ from `HashMap`?** It uses `==` and `System.identityHashCode` instead of `equals`/`hashCode`, and linear probing in a flat array.

**Q4: When would you use `IdentityHashMap`?** Tracking visited objects in object-graph algorithms (deep copy, serialization, cycle detection).

**Q5: How does `WeakHashMap` work?** Keys are weak references; after the GC clears a key, its entry is expunged on the next map operation.

**Q6: Why might a `WeakHashMap` entry never be removed?** The value references the key, or the key is a pooled/cached object (string literal, small Integer, enum), or the key is still referenced elsewhere.

**Q7: Is `WeakHashMap` a good cache?** No — eviction depends on key reachability, not memory or usage. Use a real cache library.

---

## 6. Quick Revision Summary
- `EnumMap`: ordinal-indexed array, O(1), declaration order, no null keys. `EnumSet`: bit vector.
- `IdentityHashMap`: `==` + identity hash, linear probing; for object-graph algorithms.
- `WeakHashMap`: weakly held keys, entries vanish after GC; values must not reference keys; not a cache.

## 7. References
- `java.util.EnumMap`, `EnumSet`, `IdentityHashMap`, `WeakHashMap` Javadoc
- *Effective Java*, Items 36 (EnumSet instead of bit fields), 37 (EnumMap instead of ordinal indexing)
