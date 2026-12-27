# Part 35 — `ArrayList` (and the Legacy `Vector`)

> **Prerequisites:** Parts 7 (Arrays), 33 (Collections overview), 34 (Iterator).

---

## Overview

`ArrayList` is the most used collection in Java: a **resizable array**. It is the default `List` in backend code and the go-to dynamic array in DSA (`List<List<Integer>>` for adjacency lists, result lists, etc.). Knowing how it grows, what each operation costs, and its traps (`remove(int)` vs `remove(Object)`, `subList` views, `Arrays.asList`) is expected in every Java interview.

## Learning Objectives
1. Explain the internal structure and growth policy of `ArrayList`.
2. State the complexity of each operation and why.
3. Avoid the common API traps.
4. Use `ArrayList` effectively in DSA.
5. Explain why `Vector` is obsolete and what replaces it.

---

## 1. Internal Structure


> **Use it first: the everyday ArrayList API.** This part starts with the internals. Here first is how you use an `ArrayList` day to day (tested on JDK 25):
>
> ```java
> List<String> tasks = new ArrayList<>();
> tasks.add("revise Part 34");
> tasks.add("write notes");
> tasks.add(0, "set up laptop");           // insert at index 0 (others shift right)
> System.out.println(tasks);               // [set up laptop, revise Part 34, write notes]
>
> tasks.set(2, "write summary");           // replace what's at index 2
> System.out.println(tasks.get(2));        // write summary
> System.out.println(tasks.contains("write notes"));   // false — it was replaced
> System.out.println(tasks.indexOf("revise Part 34")); // 1
>
> tasks.remove("set up laptop");           // remove by value
> System.out.println(tasks + " size=" + tasks.size()); // [revise Part 34, write summary] size=2
>
> List<Integer> scores = new ArrayList<>(List.of(72, 35, 90, 48));
> Collections.sort(scores);                // [35, 48, 72, 90]
> scores.sort(Comparator.reverseOrder());  // [90, 72, 48, 35]
> System.out.println(Collections.max(scores));          // 90
> for (int i = 0; i < scores.size(); i++) {
>     scores.set(i, scores.get(i) + 5);    // grace marks: [95, 77, 53, 40]
> }
> ```
>
> Compared with an array (Part 7): `size()` replaces `.length`, `get(i)`/`set(i, x)` replace `[i]`, and the list **grows by itself**. A bad index still fails at run time: `scores.get(10)` throws `IndexOutOfBoundsException: Index 10 out of bounds for length 4`. (`Comparator.reverseOrder()` is Part 37.)

```java
public class ArrayList<E> extends AbstractList<E>
        implements List<E>, RandomAccess, Cloneable, Serializable {
    transient Object[] elementData;   // the backing array (capacity = elementData.length)
    private int size;                 // number of elements actually stored
}
```
* **Size** = elements in the list; **capacity** = length of the backing array. Capacity ≥ size.
* `new ArrayList<>()` starts with a shared **empty** array; the first `add` allocates capacity **10**.
* `new ArrayList<>(n)` allocates exactly `n` slots up front.
* Generics are erased, so the backing array is `Object[]` (Part 25) — which is why `toArray()` returns `Object[]` and you pass `toArray(String[]::new)` for a typed array.
* `RandomAccess` is a marker interface (Part 22) signalling O(1) `get(i)`; algorithms like `Collections.binarySearch` check it.

### Growth
When `add` finds the array full, it allocates a new array **1.5× larger** (`newCapacity = old + (old >> 1)`) and copies the elements with `Arrays.copyOf` (a fast `System.arraycopy`). The growth is to *at least* the required size — `addAll` of a large collection grows straight to what's needed.

Capacities from the default: 10 → 15 → 22 → 33 → 49 → …

**Amortized O(1) append:** a resize costs O(n), but it happens after Θ(n) cheap appends since the last one, so the average cost per `add` is constant. (Geometric growth is what makes this work; growing by a fixed +10 would make appends O(n) on average.)

The array **never shrinks** automatically. After removing most elements from a huge list, call `trimToSize()` if memory matters (or just let the list be garbage collected). `ensureCapacity(n)` pre-grows before a bulk insert.

---

## 2. Complexity

| Operation | Cost | Why |
|---|---|---|
| `get(i)`, `set(i, e)` | O(1) | Direct array index |
| `add(e)` (at end) | O(1) amortized | Occasional resize |
| `add(i, e)` | O(n − i) | Shifts the tail right (`System.arraycopy`) |
| `remove(i)` | O(n − i) | Shifts the tail left; removing the last element is O(1) |
| `remove(Object)` | O(n) | Linear search + shift |
| `contains`, `indexOf` | O(n) | Linear search with `equals` |
| `removeIf` | O(n) | Single compaction pass |
| `clear()` | O(n) | Nulls out slots so the GC can reclaim elements |
| Iteration | O(n) | Contiguous, cache-friendly |

Removing from the front repeatedly is O(n²) in total — use `ArrayDeque` for queues. Calling `remove(i)` in a loop over many elements is also O(n²) — use `removeIf`.

---

## 3. API Traps

### `remove(int)` vs `remove(Object)`
```java
List<Integer> nums = new ArrayList<>(List.of(10, 20, 30));
nums.remove(1);                   // removes the element AT INDEX 1 → [10, 30]
nums.remove(Integer.valueOf(10)); // removes the VALUE 10 → [30]
```
Overload resolution picks `remove(int)` for an `int` argument without boxing (Part 6).

> **Remember.** This is the same trap shown in Part 6 (overloading) and Part 17 (boxing). Interviewers like it because it touches three topics at once.


### `subList` is a view
```java
List<Integer> list = new ArrayList<>(List.of(1, 2, 3, 4, 5));
List<Integer> mid = list.subList(1, 4);   // [2, 3, 4] — a VIEW, not a copy
mid.set(0, 99);                            // list becomes [1, 99, 3, 4, 5]
list.subList(1, 3).clear();               // idiom: remove a range from the original
list.add(6);                               // structural change to the parent...
// mid.get(0);                            // ...makes the old view throw ConcurrentModificationException
List<Integer> copy = new ArrayList<>(list.subList(0, 2));   // take a real copy when you need one
```
Keeping a small `subList` of a huge list alive also keeps the whole backing array alive.

### `Arrays.asList` is fixed-size
`Arrays.asList(arr)` → `set` works, `add`/`remove` throw `UnsupportedOperationException`. Wrap it: `new ArrayList<>(Arrays.asList(arr))`.

### Equality and sorting depend on the element class
`contains`, `indexOf` and `remove(Object)` use `equals`; elements without a proper `equals` are compared by identity. `list.sort(null)` requires `Comparable` elements.

### Not thread-safe
Concurrent `add`s from multiple threads can lose elements, leave `null` gaps or throw `ArrayIndexOutOfBoundsException` during a resize. Use `CopyOnWriteArrayList` (read-mostly), `Collections.synchronizedList`, or — better — avoid sharing mutable lists (Part 58).

### `toArray`
```java
String[] arr = list.toArray(new String[0]);   // preferred over new String[list.size()] — equally fast or faster
String[] arr2 = list.toArray(String[]::new);  // Java 11
```

---

## 4. Memory Footprint

An `ArrayList<Integer>` with 1,000,000 elements stores 1,000,000 *references* (4 bytes each with compressed oops) plus 1,000,000 `Integer` objects (~16 bytes each), plus up to 50% unused capacity. An `int[]` of the same length takes 4 MB. In memory-sensitive or performance-critical code (DSA with 10⁶+ elements), prefer primitive arrays.

---

## 5. `ArrayList` in DSA

```java
// Dynamic result lists
List<Integer> result = new ArrayList<>();

// Adjacency list for a graph with n vertices
List<List<Integer>> adj = new ArrayList<>(n);
for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
adj.get(u).add(v);

// Backtracking: add, recurse, remove the last element (O(1))
void backtrack(List<Integer> path, ...) {
    path.add(x);
    backtrack(path, ...);
    path.remove(path.size() - 1);              // or path.removeLast() (Java 21)
}
results.add(new ArrayList<>(path));            // COPY when saving — `path` keeps changing

// Initialize with n copies
List<Integer> zeros = new ArrayList<>(Collections.nCopies(n, 0));

// Sort, reverse, swap
Collections.sort(list); list.sort(Comparator.reverseOrder());
Collections.reverse(list); Collections.swap(list, i, j);
```
Common bug: `results.add(path)` instead of `results.add(new ArrayList<>(path))` — every saved result ends up pointing to the same (eventually empty) list.

---

## 6. `Vector` and `Stack` — Legacy

`Vector` (Java 1.0) is like `ArrayList`, but:
* Every method is `synchronized` — a lock on every call, even in single-threaded code.
* It grows by **2×** by default (or by a configured `capacityIncrement`).
* It has legacy methods (`addElement`, `elementAt`, `Enumeration`).

Synchronizing individual methods doesn't make compound actions safe:
```java
if (!vector.contains(x)) vector.add(x);   // check-then-act race: two threads can both add x
```
so `Vector` gives a false sense of thread safety and costs performance. **Don't use it** in new code — use `ArrayList`, or a concurrent collection if the list really is shared. `Stack extends Vector` and is covered in Part 38 (use `ArrayDeque` instead).

---

## 7. Interview Notes (Q&A)

**Q1: What is the default capacity of an ArrayList, and how does it grow?** The no-arg constructor allocates 10 on the first add; it grows by 1.5× (`old + old >> 1`) by copying into a new array.

**Q2: Why is `add` amortized O(1)?** Resizes are O(n) but geometric growth means they occur rarely enough that the total cost of n appends is O(n).

**Q3: `ArrayList` vs array?** Arrays are fixed-size, can hold primitives, and have no methods; `ArrayList` grows, holds only objects (boxing for numbers), and has a rich API.

**Q4: `ArrayList` vs `LinkedList`?** ArrayList: O(1) random access, cache-friendly, amortized O(1) append. LinkedList: O(1) at the ends but O(n) access and more memory. ArrayList wins in almost all practical cases.

**Q5: `ArrayList` vs `Vector`?** Vector is synchronized (slower, and still unsafe for compound actions), grows 2×, and is legacy.

**Q6: What does `list.remove(1)` do on a `List<Integer>`?** Removes the element at index 1, not the value 1.

**Q7: Is `subList` a copy?** No, a view. Structural changes to the parent invalidate it (CME).

**Q8: How do you make an `ArrayList` thread-safe?** `Collections.synchronizedList` (and synchronize while iterating), `CopyOnWriteArrayList` for read-mostly use, or confine it to one thread.

**Q9: Does an ArrayList shrink when elements are removed?** No; call `trimToSize()`.

---

## 8. Quick Revision Summary
- Backing `Object[]`; size ≤ capacity; default 10 on first add; grows 1.5×; never shrinks automatically.
- O(1) get/set, amortized O(1) append, O(n) insert/remove in the middle and contains.
- Traps: `remove(int)` vs `remove(Object)`, `subList` view, fixed-size `Arrays.asList`, not thread-safe.
- DSA: adjacency lists, backtracking (`removeLast`), copy when saving results.
- `Vector`: synchronized, 2× growth, legacy — avoid.

## 9. References
- OpenJDK source: `java.util.ArrayList` (`grow`, `newCapacity`)
- `java.util.List` Javadoc
- *Effective Java*, Item 64 (Refer to objects by their interfaces)
