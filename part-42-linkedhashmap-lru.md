# Part 42 — `LinkedHashMap` & Building an LRU Cache

> **Prerequisites:** Parts 36 (Linked lists), 39 (Map interface), 40 (HashMap internals).

---

## Overview

`LinkedHashMap` is a `HashMap` whose entries are also threaded onto a **doubly linked list**, giving predictable iteration order — either **insertion order** (default) or **access order**. Access order plus one overridable hook (`removeEldestEntry`) turns it into an **LRU cache** in a dozen lines. "Design an LRU cache" (LeetCode 146) is one of the most frequently asked coding interview problems, and you're expected to build it from scratch with a `HashMap` + doubly linked list — this chapter covers both versions.

## Learning Objectives
1. Explain `LinkedHashMap`'s structure and its two ordering modes.
2. Build a bounded LRU cache with `removeEldestEntry`.
3. Implement an O(1) LRU cache from scratch.
4. Know the limitations (thread safety) and production alternatives.

---

## 1. Structure

```java
static class Entry<K, V> extends HashMap.Node<K, V> {
    Entry<K, V> before, after;      // the doubly linked list through all entries
}
transient LinkedHashMap.Entry<K, V> head;   // eldest
transient LinkedHashMap.Entry<K, V> tail;   // youngest
final boolean accessOrder;
```
* Hashing, buckets, resizing and treeification are inherited from `HashMap` — lookups are still O(1).
* The linked list fixes the **iteration order** and makes iteration O(n) (independent of capacity).
* Cost: two extra references per entry.

### Insertion order (default)
```java
Map<String, Integer> m = new LinkedHashMap<>();
m.put("b", 2); m.put("a", 1); m.put("c", 3);
m.put("a", 10);                  // updating an existing key does NOT move it
System.out.println(m);           // {b=2, a=10, c=3}
```
Useful for: JSON-like output with stable field order, preserving the order of request parameters or CSV columns, deterministic tests.

### Access order
```java
Map<String, Integer> lru = new LinkedHashMap<>(16, 0.75f, true);   // accessOrder = true
lru.put("a", 1); lru.put("b", 2); lru.put("c", 3);
lru.get("a");                    // moves "a" to the tail (most recently used)
System.out.println(lru);         // {b=2, c=3, a=1}
```
In access order, `get`, `getOrDefault`, `put` (on an existing key), `putIfAbsent`, `compute*`, `merge` and `replace` all count as accesses and move the entry to the tail. Iterating the map or its views does not. Careful: because `get` is a **structural modification** in access-order mode, calling `get` while iterating over the map throws `ConcurrentModificationException`.

Java 21 (`SequencedMap`): `firstEntry()`, `lastEntry()`, `pollFirstEntry()`, `putFirst`, `putLast`, `reversed()`.

---

## 2. LRU Cache with `removeEldestEntry`

After every insertion, `LinkedHashMap` calls `removeEldestEntry(eldest)`; returning `true` removes the head (the least recently used entry in access order).

```java
public class LruCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;

    public LruCache(int capacity) {
        super(16, 0.75f, true);          // access order
        this.capacity = capacity;
    }

    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;
    }
}

LruCache<Integer, String> cache = new LruCache<>(2);
cache.put(1, "one"); cache.put(2, "two");
cache.get(1);                 // 1 becomes most recent
cache.put(3, "three");        // evicts 2 (least recently used)
cache.keySet();               // [1, 3]
```
With `accessOrder = false`, the same hook gives a **FIFO** cache (evicts the oldest *inserted*).

> **Tested on JDK 25.** The capacity-2 example prints `[1, 3]` for `keySet()`. Key 2 was evicted, so `cache.get(2)` now returns `null`, and `System.out.println(cache)` shows `{1=one, 3=three}`. Reading key 1 is what saved it: without `cache.get(1)`, key 1 would have been the oldest entry and would have been evicted instead.


Composition alternative (doesn't expose every `LinkedHashMap` method on your cache class):
```java
public final class Lru<K, V> {
    private final Map<K, V> map;
    public Lru(int capacity) {
        this.map = new LinkedHashMap<>(16, 0.75f, true) {
            @Override protected boolean removeEldestEntry(Map.Entry<K, V> e) { return size() > capacity; }
        };
    }
    public V get(K k) { return map.get(k); }
    public void put(K k, V v) { map.put(k, v); }
}
```

---

## 3. LRU Cache from Scratch (the Interview Version)

Requirements: `get(key)` and `put(key, value)` in **O(1)**; evict the least recently used entry when full.

Design:
* `HashMap<Integer, Node>` — O(1) key → node lookup.
* A **doubly linked list** with dummy `head` and `tail` sentinels — O(1) move-to-front and remove-from-back. Most recently used next to `head`; least recently used next to `tail`.
* Each node stores its **key** too, so eviction can remove it from the map.

```java
class LRUCache {
    private static final class Node {
        int key, value;
        Node prev, next;
        Node(int key, int value) { this.key = key; this.value = value; }
    }

    private final int capacity;
    private final Map<Integer, Node> map = new HashMap<>();
    private final Node head = new Node(0, 0);   // sentinel: head.next = most recent
    private final Node tail = new Node(0, 0);   // sentinel: tail.prev = least recent

    public LRUCache(int capacity) {
        this.capacity = capacity;
        head.next = tail;
        tail.prev = head;
    }

    public int get(int key) {
        Node n = map.get(key);
        if (n == null) return -1;
        moveToFront(n);
        return n.value;
    }

    public void put(int key, int value) {
        Node n = map.get(key);
        if (n != null) {                 // update existing
            n.value = value;
            moveToFront(n);
            return;
        }
        if (map.size() == capacity) {    // evict LRU
            Node lru = tail.prev;
            unlink(lru);
            map.remove(lru.key);
        }
        n = new Node(key, value);
        map.put(key, n);
        addFront(n);
    }

    private void unlink(Node n) { n.prev.next = n.next; n.next.prev = n.prev; }
    private void addFront(Node n) {
        n.next = head.next; n.prev = head;
        head.next.prev = n; head.next = n;
    }
    private void moveToFront(Node n) { unlink(n); addFront(n); }
}
```
Points interviewers look for: sentinels (no null checks), storing the key in the node, updating an existing key also refreshes recency, and eviction happening *before* inserting the new node. Follow-ups: make it thread-safe (a lock around both operations — `get` mutates the list too, so a read-write lock doesn't help; or segment the cache), add TTL expiry, or design LFU (LeetCode 460: map key → node, map frequency → `LinkedHashSet` of keys, track `minFreq`).

---

## 4. Thread Safety and Production Caches

* `LinkedHashMap` isn't thread-safe; in access-order mode even concurrent *reads* corrupt it (each `get` relinks nodes). `Collections.synchronizedMap(new LruCache<>(n))` works but serializes every access.
* In real services use **Caffeine** (Spring Boot's recommended local cache): thread-safe, near-optimal hit rates (Window TinyLFU policy), size and time-based eviction, statistics.
```java
Cache<String, User> users = Caffeine.newBuilder()
        .maximumSize(10_000)
        .expireAfterWrite(Duration.ofMinutes(10))
        .recordStats()
        .build();
```
or with Spring's cache abstraction: `spring.cache.type=caffeine`, `@Cacheable("users")`. Across multiple instances use a distributed cache (Redis).

---

## 5. Interview Notes (Q&A)

**Q1: `HashMap` vs `LinkedHashMap`?** Same O(1) operations; `LinkedHashMap` adds a doubly linked list for predictable insertion or access order, at a small memory cost.

**Q2: How do you make a `LinkedHashMap` an LRU cache?** Construct with `accessOrder = true` and override `removeEldestEntry` to return `size() > capacity`.

**Q3: Does re-putting an existing key change insertion order?** No (in insertion-order mode). In access-order mode, it moves to the end.

**Q4: Implement an LRU cache with O(1) operations.** `HashMap<key, node>` + doubly linked list with sentinels; move nodes to the front on access; evict from the back.

**Q5: Why store the key in the list node?** So evicting the tail node can also remove its map entry.

**Q6: Why can't you call `get` while iterating an access-ordered `LinkedHashMap`?** `get` reorders the list — a structural modification → `ConcurrentModificationException`.

---

## 6. Quick Revision Summary
- `LinkedHashMap` = `HashMap` + doubly linked list (before/after) → predictable order.
- Insertion order by default; `new LinkedHashMap<>(cap, 0.75f, true)` for access order.
- `removeEldestEntry` → bounded LRU (access order) or FIFO (insertion order) cache.
- From scratch: `HashMap` + DLL with sentinels; O(1) get/put.
- Not thread-safe (access order mutates on read); production: Caffeine / Redis.

## 7. References
- OpenJDK source: `java.util.LinkedHashMap`
- LeetCode 146 (LRU Cache), 460 (LFU Cache)
- Caffeine wiki: Efficiency (W-TinyLFU)
