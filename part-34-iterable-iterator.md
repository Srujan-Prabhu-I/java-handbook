# Part 34 — Iterable & Iterator: Traversing Collections

> **Prerequisites:** Part 33 (Collections overview).

---

## Overview

How do you walk through a `HashSet`, which has no indexes, or a `TreeMap`, which is a tree? Java answers with the **Iterator pattern**: every collection hands out an `Iterator` object that knows how to visit its elements one by one. The enhanced `for` loop is built on it, `ConcurrentModificationException` comes from it, and writing your own `Iterable` is a common interview and DSA task (e.g., "implement an iterator over a binary tree" or "flatten a nested list").

## Learning Objectives
1. Distinguish `Iterable` from `Iterator` and explain how for-each is compiled.
2. Remove elements safely during iteration.
3. Explain `modCount`, fail-fast and weakly consistent iterators.
4. Use `ListIterator` and iterate maps efficiently.
5. Implement a custom `Iterable`/`Iterator` correctly.

---

## 1. `Iterable` vs `Iterator`

```java
public interface Iterable<T> {
    Iterator<T> iterator();                          // a factory for iterators
    default void forEach(Consumer<? super T> action) { ... }
    default Spliterator<T> spliterator() { ... }     // used by streams
}

public interface Iterator<E> {
    boolean hasNext();
    E next();                                        // throws NoSuchElementException when exhausted
    default void remove() { throw new UnsupportedOperationException(); }   // optional
    default void forEachRemaining(Consumer<? super E> action) { ... }
}
```
* **`Iterable`** = "I can be traversed". `Collection` extends it, so every `List`, `Set` and `Queue` is iterable. (`Map` is not; iterate its views.)
* **`Iterator`** = one traversal in progress. It holds a cursor. Each call to `iterator()` returns a **fresh**, independent iterator.

```java
Iterator<String> it = names.iterator();
while (it.hasNext()) {
    String name = it.next();
    System.out.println(name);
}
```
The cursor starts *before* the first element; `next()` advances and returns the element.

---

## 2. The Enhanced `for` Loop

```java
for (String name : names) { System.out.println(name); }
```
The compiler rewrites it as:
```java
for (Iterator<String> i = names.iterator(); i.hasNext(); ) {
    String name = i.next();
    System.out.println(name);
}
```
For **arrays**, it becomes an ordinary index loop instead (no iterator). For-each works on any `Iterable`, including your own classes. Iterating a `null` collection throws `NullPointerException` — return empty collections, never `null`.

---

## 3. Removing While Iterating

```java
List<String> names = new ArrayList<>(List.of("Alice", "Bob", "Charlie", "Dan"));

for (String n : names) {
    if (n.startsWith("B")) names.remove(n);     // ConcurrentModificationException on the next next()
}
```

> **What it looks like.**
>
> ```text
> Exception in thread "main" java.util.ConcurrentModificationException
> 	at java.base/java.util.ArrayList$Itr.checkForComodification(ArrayList.java:1096)
> 	at java.base/java.util.ArrayList$Itr.next(ArrayList.java:1050)
> ```
>
> Notice the frames: the crash happens in the hidden iterator's `next()`, which the for-each loop calls for you. The `remove` itself succeeded; the *next* step of the loop is what noticed the change.


### Why: `modCount`
Each `ArrayList`/`HashMap` keeps a counter `modCount`, incremented on every **structural** modification (add/remove — not `set`). An iterator records `expectedModCount` when created and checks it in `next()`. A modification made *not through the iterator* makes them differ → `ConcurrentModificationException`. This happens in single-threaded code; "concurrent" means "during iteration", not "multithreaded".

### The puzzle: removing the second-to-last element doesn't throw
```java
List<String> list = new ArrayList<>(List.of("a", "b", "c"));
for (String s : list) {
    if (s.equals("b")) list.remove(s);     // no exception! and "c" is never visited
}
System.out.println(list);                   // [a, c]
```
After removing `"b"`, the size drops to 2 and the cursor is 2, so `hasNext()` (`cursor != size`) returns false — the loop ends before `next()` can check `modCount`. This is why the Javadoc says fail-fast behaviour is **best-effort**: never rely on CME to catch bugs.

### The correct ways
```java
// 1. Collection.removeIf (Java 8) — clearest, and O(n) for ArrayList
names.removeIf(n -> n.startsWith("B"));

// 2. Iterator.remove — when you need extra logic per element
Iterator<String> it = names.iterator();
while (it.hasNext()) {
    if (it.next().startsWith("B")) it.remove();     // removes the element last returned by next()
}

// 3. Build a new collection
List<String> kept = names.stream().filter(n -> !n.startsWith("B")).toList();

// Maps: remove through a view
map.entrySet().removeIf(e -> e.getValue() == 0);
map.values().removeIf(v -> v == 0);
```
`Iterator.remove()` rules: call it at most once per `next()`; calling it before `next()` or twice in a row throws `IllegalStateException`.

Also note: removing inside an index-based `for` loop skips elements (each removal shifts the rest left). If you must, iterate **backwards**: `for (int i = list.size() - 1; i >= 0; i--)`.

> **Tested on JDK 25.**
>
> - The `"a", "b", "c"` puzzle printed `[a, c]` with no exception, exactly as described.
> - `removeIf(n -> n.startsWith("B"))` on `[Alice, Bob, Charlie, Dan]` gave `[Alice, Charlie, Dan]`.
> - An `Iterator` loop that removed every name longer than 4 letters left `[Bob, Dan]`.


---

## 4. Fail-Fast vs Weakly Consistent (Fail-Safe) Iterators

| | Fail-fast | Weakly consistent / snapshot |
|---|---|---|
| Collections | `ArrayList`, `HashMap`, `HashSet`, `TreeMap`, `LinkedList`, … | `ConcurrentHashMap`, `ConcurrentSkipListMap`, `ConcurrentLinkedQueue`, `CopyOnWriteArrayList` |
| On concurrent modification | Throws `ConcurrentModificationException` (best-effort) | Never throws CME |
| What you see | — | **Weakly consistent:** reflects some, all or none of the changes made after creation; each element at most once (`ConcurrentHashMap`). **Snapshot:** exactly the state at creation (`CopyOnWriteArrayList`) |
| Removal via iterator | Supported | `ConcurrentHashMap`: yes; `CopyOnWriteArrayList`: `UnsupportedOperationException` |

"Fail-safe" is informal terminology; the Javadoc calls them *weakly consistent*.

---

## 5. `ListIterator`

For lists, `listIterator()` gives a bidirectional iterator that can also modify:
```java
ListIterator<String> li = names.listIterator();
while (li.hasNext()) {
    int idx = li.nextIndex();
    String s = li.next();
    if (s.isBlank()) li.remove();
    else li.set(s.trim());                   // replace the last returned element
    if (s.equals("Bob")) li.add("Bobby");   // insert after it
}
while (li.hasPrevious()) li.previous();      // walk backwards
names.listIterator(names.size());           // start at the end
```
(Simple in-place transformation is easier with `list.replaceAll(String::trim)`.)

---

## 6. Iterating Maps

```java
for (Map.Entry<String, Integer> e : map.entrySet()) {    // best: key and value in one lookup
    System.out.println(e.getKey() + "=" + e.getValue());
    e.setValue(e.getValue() + 1);                         // allowed: updates the map
}
map.forEach((k, v) -> System.out.println(k + "=" + v));
for (String k : map.keySet()) { map.get(k); }             // avoid: an extra lookup per key
```

---

## 7. Writing Your Own `Iterable`

```java
public final class Range implements Iterable<Integer> {
    private final int start, end;            // [start, end)
    public Range(int start, int end) { this.start = start; this.end = end; }

    @Override public Iterator<Integer> iterator() {
        return new Iterator<>() {
            private int current = start;
            @Override public boolean hasNext() { return current < end; }
            @Override public Integer next() {
                if (!hasNext()) throw new NoSuchElementException();   // required by the contract
                return current++;
            }
        };
    }
}
for (int i : new Range(0, 5)) System.out.print(i);   // 01234
```
Contract checklist: `hasNext()` must be side-effect free and callable repeatedly; `next()` must throw `NoSuchElementException` when exhausted; return a new iterator from each `iterator()` call.

### DSA classic: in-order BST iterator (LeetCode 173)
```java
class BSTIterator implements Iterator<Integer> {
    private final Deque<TreeNode> stack = new ArrayDeque<>();
    BSTIterator(TreeNode root) { pushLeft(root); }
    private void pushLeft(TreeNode n) { while (n != null) { stack.push(n); n = n.left; } }
    public boolean hasNext() { return !stack.isEmpty(); }
    public Integer next() {
        if (stack.isEmpty()) throw new NoSuchElementException();
        TreeNode n = stack.pop();
        pushLeft(n.right);
        return n.val;
    }
}
```
O(h) memory and amortized O(1) per `next()` — the iterator computes elements **lazily** instead of materializing the whole traversal.

### Turning an `Iterator`/`Iterable` into a stream
```java
StreamSupport.stream(iterable.spliterator(), false);
Stream.iterate(1, x -> x <= 100, x -> x * 2);           // lazy generator, Java 9
```

---

## 8. Performance Notes
* For-each over an `ArrayList` vs `for (int i…)`: after JIT, practically identical. For a `LinkedList`, **never** use `get(i)` in a loop — that's O(n²); use for-each.
* The iterator object is usually eliminated by escape analysis.
* `Spliterator` (split-iterator) is the parallel-friendly sibling used by streams; it can split a source for parallel processing and reports characteristics such as `SIZED`, `ORDERED`, `DISTINCT`.

---

## 9. Backend Perspective
* **Streaming large result sets:** don't load a million rows into a `List`. Spring Data JPA can return `Stream<User>` (inside a transaction, closed with try-with-resources) and `JdbcTemplate.queryForStream`; with suitable fetch-size settings the driver fetches rows in chunks, so memory stays flat. Paging (`Pageable`/keyset pagination) is the other approach.
* **Batch processing:** iterate, process, and periodically `flush()`/`clear()` the persistence context to avoid memory growth.
* **Returning collections from APIs:** return empty collections instead of `null` so callers can always iterate.

---

## 10. Interview Notes (Q&A)

**Q1: `Iterable` vs `Iterator`?** `Iterable` produces iterators (and enables for-each); `Iterator` performs one traversal with `hasNext`/`next`/`remove`.

**Q2: How do you remove elements while iterating?** `removeIf`, or an explicit `Iterator` with `it.remove()`. Never call `collection.remove` inside for-each.

**Q3: What causes `ConcurrentModificationException`?** A structural modification of a fail-fast collection during iteration, made not through the iterator — detected via `modCount`. It happens in single-threaded code too.

**Q4: Why doesn't removing the second-to-last element in a for-each throw CME?** `hasNext()` returns false (cursor == new size) so `next()` — where the check happens — is never called. Fail-fast is best-effort.

**Q5: Fail-fast vs fail-safe?** Fail-fast iterators throw CME on concurrent modification; concurrent collections' iterators are weakly consistent (or snapshots) and never throw it.

**Q6: What happens if you call `it.remove()` twice?** `IllegalStateException`.

**Q7: How do you make a custom class usable in for-each?** Implement `Iterable<T>` and return a correct `Iterator<T>`.

**Q8: Best way to iterate a `HashMap`?** Over `entrySet()` (or `forEach((k, v) -> …)`), not `keySet()` + `get`.

---

## 11. Quick Revision Summary
- `Iterable.iterator()` → `Iterator` (`hasNext`, `next`, `remove`).
- for-each = iterator loop (index loop for arrays).
- Modifying during for-each → CME via `modCount`; best-effort only.
- Safe removal: `removeIf`, `Iterator.remove`, or a filtered copy; reverse index loop.
- Fail-fast (`java.util`) vs weakly consistent/snapshot (`java.util.concurrent`).
- `ListIterator`: bidirectional, `set`, `add`.
- Custom iterators: throw `NoSuchElementException`; lazy (BST iterator).

## 12. References
- JLS §14.14.2 (Enhanced for)
- `java.util.Iterator`, `ArrayList` Javadoc (fail-fast note)
- *Effective Java*, Item 58
