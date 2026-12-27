# Part 38 — `Queue`, `Deque`, `ArrayDeque`, `PriorityQueue` (and the Legacy `Stack`)

> **Prerequisites:** Parts 33 (Collections overview), 37 (Comparator).

---

## Overview

Queues and stacks drive BFS, DFS, sliding-window problems, schedulers, top-k queries, Dijkstra, task buffers and message processing. Java provides them through the `Queue` and `Deque` interfaces with two workhorse implementations: **`ArrayDeque`** (stack and FIFO queue) and **`PriorityQueue`** (binary heap). This chapter explains the APIs, the internals, the DSA patterns, and why `Stack` and `LinkedList` are not the right choices.

## Learning Objectives
1. Use the `Queue` method pairs (throwing vs returning special values).
2. Use `ArrayDeque` as a stack, queue and deque, and explain its circular-array internals.
3. Explain how `PriorityQueue` works as a binary heap and its complexity.
4. Apply the standard patterns: BFS, monotonic stack/deque, top-k, k-way merge, two heaps.
5. Know why `Stack` is legacy, and where thread-safe queues fit (Part 58).

---

## 1. The `Queue` Interface

| Operation | Throws an exception | Returns a special value |
|---|---|---|
| Insert at tail | `add(e)` → `IllegalStateException` if full | `offer(e)` → `false` if full |
| Remove head | `remove()` → `NoSuchElementException` if empty | `poll()` → `null` if empty |
| Examine head | `element()` → `NoSuchElementException` | `peek()` → `null` |

For unbounded queues `add` and `offer` behave the same. Most code uses `offer`/`poll`/`peek`. Because `poll()` returns `null` for "empty", these queues don't allow `null` elements (except `LinkedList`).

## 2. The `Deque` Interface (double-ended queue)

| | Head (first) | Tail (last) |
|---|---|---|
| Insert | `addFirst` / `offerFirst` / `push` | `addLast` / `offerLast` / `add` / `offer` |
| Remove | `removeFirst` / `pollFirst` / `pop` / `poll` | `removeLast` / `pollLast` |
| Examine | `getFirst` / `peekFirst` / `peek` | `getLast` / `peekLast` |

**As a stack (LIFO):** `push` = `addFirst`, `pop` = `removeFirst`, `peek` = `peekFirst`.
**As a queue (FIFO):** `offer` = `offerLast`, `poll` = `pollFirst`.

```java
Deque<Integer> stack = new ArrayDeque<>();
stack.push(1); stack.push(2); stack.push(3);
stack.pop();      // 3
stack.peek();     // 2

Queue<Integer> queue = new ArrayDeque<>();
queue.offer(1); queue.offer(2); queue.offer(3);
queue.poll();     // 1
queue.peek();     // 2
```
Iterating a stack `ArrayDeque` with for-each goes from the top (most recently pushed) to the bottom.

> **Try it yourself: the classic stack problem.** Checking whether brackets are balanced is the "hello world" of stacks. Every opener waits on the stack until its matching closer arrives:
>
> ```java
> static boolean balanced(String s) {
>     Deque<Character> stack = new ArrayDeque<>();
>     for (char c : s.toCharArray()) {
>         if (c == '(' || c == '[' || c == '{') {
>             stack.push(c);                               // remember the opener
>         } else if (c == ')' || c == ']' || c == '}') {
>             if (stack.isEmpty()) return false;           // closer with no opener
>             char open = stack.pop();                     // the MOST RECENT opener
>             if ((c == ')' && open != '(') || (c == ']' && open != '[') || (c == '}' && open != '{'))
>                 return false;
>         }
>     }
>     return stack.isEmpty();                              // leftovers = unclosed openers
> }
> ```
>
> ```text
> (a[b]{c})                ->  true
> (]                       ->  false
> ((x)                     ->  false
> if (a[i] > 0) { f(); }   ->  true
> ```
>
> A stack fits because the bracket opened *last* must be closed *first*. Printing a stack built with `push(1)`, `push(2)`, `push(3)` shows `[3, 2, 1]`, top first.


---

## 3. `ArrayDeque` Internals

* A **circular (ring) buffer**: an `Object[]` plus `head` and `tail` indexes that wrap around modulo the array length. Adding/removing at either end just moves an index — no shifting.
* Default initial capacity: **16** slots (`new ArrayDeque<>(n)` pre-sizes).
* When full it grows: **doubles** while small (below 64 elements), then grows by **50%**, copying elements into a new array and "unwrapping" the ring.
* All end operations are O(1) amortized; `contains`/`remove(Object)` are O(n).
* **`null` elements are forbidden** (`NullPointerException`) — `null` is the "empty" signal of `poll`/`peek`.
* Not thread-safe; fail-fast iterators.

Why it beats the alternatives:
* vs **`Stack`**: no synchronization overhead, no inherited `Vector` methods that break LIFO (`stack.add(0, x)`, `get(i)`).
* vs **`LinkedList`**: no node allocation per element, contiguous memory, far fewer cache misses.

---

## 4. `Stack` — Why It's Legacy

`java.util.Stack` (Java 1.0) extends `Vector`:
* every method is `synchronized` (slow, and still not safe for compound actions),
* it inherits index-based methods, so a "stack" lets you insert in the middle,
* iterating it goes bottom-to-top, the opposite of `ArrayDeque`.

The Javadoc itself recommends `Deque<Integer> stack = new ArrayDeque<>();`. In interviews `Stack<Integer>` still works, but using `ArrayDeque` shows you know the API.

---

## 5. `PriorityQueue` — a Binary Heap

`PriorityQueue` always gives you the **smallest** element (per natural order or a comparator) at the head.

```java
PriorityQueue<Integer> minHeap = new PriorityQueue<>();
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());
minHeap.addAll(List.of(5, 1, 8, 3));
minHeap.peek();   // 1
minHeap.poll();   // 1, then 3, 5, 8 on subsequent polls
```

### Internals
* An array `queue[]` storing a **complete binary tree** in level order: children of index `i` are `2i+1` and `2i+2`; the parent is `(i-1)/2`.
* **Heap property:** each parent ≤ its children. Only the root is guaranteed to be the minimum; siblings are in no particular order.
* `offer`: put the element at the end and **sift up** (swap with the parent while smaller) — O(log n).
* `poll`: take the root, move the last element to the root, **sift down** (swap with the smaller child) — O(log n).
* `peek`: O(1). `contains`/`remove(Object)`: O(n). Building from a collection (`new PriorityQueue<>(collection)`) uses heapify: O(n).
* Default capacity 11; grows by doubling while small (< 64), then by 50%.

### Gotchas
```java
PriorityQueue<Integer> pq = new PriorityQueue<>(List.of(5, 1, 8, 3));
System.out.println(pq);          // e.g. [1, 3, 8, 5] — NOT sorted! toString/iteration follow the array
for (int x : pq) { }             // same: heap order, not sorted order
while (!pq.isEmpty()) pq.poll(); // the only way to get elements in priority order
```

> **Tested on JDK 25.** `System.out.println(pq)` printed `[1, 3, 8, 5]` (heap order). Polling until empty gave `1 3 5 8` (priority order). Only the head is guaranteed to be the smallest.

* Ties between equal-priority elements are broken arbitrarily (not FIFO). If you need FIFO among equals, add a sequence number as a tie-breaker.
* Changing an element's priority fields while it's inside the heap corrupts it. Remove and re-insert, or (Dijkstra) insert a new entry and skip stale ones on `poll`.
* No `null`s; elements must be `Comparable` if no comparator is given (`ClassCastException` otherwise).

---

## 6. DSA Patterns

### BFS (shortest path in an unweighted graph/grid)
```java
int bfs(List<List<Integer>> adj, int src, int target) {
    int[] dist = new int[adj.size()];
    Arrays.fill(dist, -1);
    Deque<Integer> q = new ArrayDeque<>();
    q.offer(src); dist[src] = 0;
    while (!q.isEmpty()) {
        int u = q.poll();
        if (u == target) return dist[u];
        for (int v : adj.get(u)) {
            if (dist[v] == -1) { dist[v] = dist[u] + 1; q.offer(v); }   // mark when ENQUEUED
        }
    }
    return -1;
}
```
Level-by-level traversal: process `int size = q.size();` elements per level.

### Monotonic stack — next greater element, O(n)
```java
int[] nextGreater(int[] a) {
    int[] res = new int[a.length];
    Arrays.fill(res, -1);
    Deque<Integer> st = new ArrayDeque<>();            // indexes, values decreasing
    for (int i = 0; i < a.length; i++) {
        while (!st.isEmpty() && a[st.peek()] < a[i]) res[st.pop()] = a[i];
        st.push(i);
    }
    return res;
}
```
Also used for: daily temperatures, largest rectangle in histogram, stock span, trapping rain water.

### Monotonic deque — sliding window maximum, O(n)
```java
int[] maxSlidingWindow(int[] a, int k) {
    int[] res = new int[a.length - k + 1];
    Deque<Integer> dq = new ArrayDeque<>();            // indexes, values decreasing front→back
    for (int i = 0; i < a.length; i++) {
        if (!dq.isEmpty() && dq.peekFirst() <= i - k) dq.pollFirst();        // out of window
        while (!dq.isEmpty() && a[dq.peekLast()] <= a[i]) dq.pollLast();     // dominated
        dq.offerLast(i);
        if (i >= k - 1) res[i - k + 1] = a[dq.peekFirst()];
    }
    return res;
}
```

### Valid parentheses (stack)
```java
boolean isValid(String s) {
    Deque<Character> st = new ArrayDeque<>();
    for (char c : s.toCharArray()) {
        switch (c) {
            case '(' -> st.push(')');
            case '[' -> st.push(']');
            case '{' -> st.push('}');
            default -> { if (st.isEmpty() || st.pop() != c) return false; }
        }
    }
    return st.isEmpty();
}
```

### Top-k largest with a size-k min-heap — O(n log k)
```java
int kthLargest(int[] nums, int k) {
    PriorityQueue<Integer> heap = new PriorityQueue<>();
    for (int x : nums) {
        heap.offer(x);
        if (heap.size() > k) heap.poll();   // drop the smallest; heap keeps the k largest
    }
    return heap.peek();
}
```

### Merge k sorted lists — O(N log k)
```java
ListNode mergeK(ListNode[] lists) {
    PriorityQueue<ListNode> pq = new PriorityQueue<>(Comparator.comparingInt(n -> n.val));
    for (ListNode n : lists) if (n != null) pq.offer(n);
    ListNode dummy = new ListNode(0), tail = dummy;
    while (!pq.isEmpty()) {
        ListNode n = pq.poll();
        tail = tail.next = n;
        if (n.next != null) pq.offer(n.next);
    }
    return dummy.next;
}
```

### Two heaps — running median
```java
PriorityQueue<Integer> low = new PriorityQueue<>(Comparator.reverseOrder()); // max-heap: smaller half
PriorityQueue<Integer> high = new PriorityQueue<>();                          // min-heap: larger half
void add(int x) {
    low.offer(x);
    high.offer(low.poll());                        // move the largest of low to high
    if (high.size() > low.size()) low.offer(high.poll());   // keep low.size() >= high.size()
}
double median() {
    return low.size() > high.size() ? low.peek() : (low.peek() + (long) high.peek()) / 2.0;
}
```

### Dijkstra (lazy deletion)
```java
long[] dijkstra(List<List<int[]>> adj, int src) {     // adj[u] = list of {v, w}
    long[] dist = new long[adj.size()];
    Arrays.fill(dist, Long.MAX_VALUE);
    dist[src] = 0;
    PriorityQueue<long[]> pq = new PriorityQueue<>(Comparator.comparingLong(p -> p[1]));
    pq.offer(new long[]{src, 0});
    while (!pq.isEmpty()) {
        long[] top = pq.poll();
        int u = (int) top[0];
        if (top[1] > dist[u]) continue;               // stale entry — skip
        for (int[] e : adj.get(u)) {
            long nd = dist[u] + e[1];
            if (nd < dist[e[0]]) { dist[e[0]] = nd; pq.offer(new long[]{e[0], nd}); }
        }
    }
    return dist;
}
```

---

## 7. Thread-Safe Queues (Preview)

For producer–consumer between threads use the `BlockingQueue` family — `ArrayBlockingQueue`, `LinkedBlockingQueue`, `PriorityBlockingQueue`, `DelayQueue`, `SynchronousQueue` — with blocking `put`/`take` and timed `offer`/`poll`. Non-blocking: `ConcurrentLinkedQueue`/`ConcurrentLinkedDeque`. Details in Part 58. Executors are built on these queues (Part 56).

---

## 8. Interview Notes (Q&A)

**Q1: `offer` vs `add`, `poll` vs `remove`, `peek` vs `element`?** The first of each pair returns `false`/`null`; the second throws on full/empty.

**Q2: Why use `ArrayDeque` instead of `Stack`?** `Stack` is synchronized, extends `Vector` (exposes non-LIFO operations) and is legacy; `ArrayDeque` is faster and recommended by the Javadoc.

**Q3: Why use `ArrayDeque` instead of `LinkedList` as a queue?** No node allocation, better cache locality, less memory.

**Q4: How is `PriorityQueue` implemented? Complexities?** A binary min-heap in an array. `offer`/`poll` O(log n), `peek` O(1), `remove(Object)`/`contains` O(n), heapify O(n).

**Q5: Does iterating a `PriorityQueue` give sorted order?** No — heap (array) order. Only repeated `poll` yields sorted order.

**Q6: How do you find the k largest elements efficiently?** A min-heap of size k: O(n log k) time, O(k) space.

**Q7: Can `ArrayDeque` hold `null`?** No — `null` is reserved to signal emptiness from `poll`/`peek`.

**Q8: How do you implement a queue using two stacks?** Push to an "in" stack; to dequeue, if the "out" stack is empty, move everything from "in" to "out", then pop "out". Amortized O(1).

---

## 9. Quick Revision Summary
- `Queue`: `offer`/`poll`/`peek` (safe) vs `add`/`remove`/`element` (throw).
- `Deque`: both ends; `push`/`pop`/`peek` = stack; `offer`/`poll` = queue.
- `ArrayDeque`: circular array, O(1) ends, no nulls — the default stack and queue.
- `Stack`: synchronized `Vector` subclass — legacy.
- `PriorityQueue`: binary min-heap; O(log n) offer/poll; iteration not sorted; use `reverseOrder()` for max-heap.
- Patterns: BFS, monotonic stack/deque, top-k, k-way merge, two heaps, Dijkstra.

## 10. References
- `java.util.ArrayDeque`, `java.util.PriorityQueue` Javadoc and OpenJDK source
- CLRS, Ch. 6 (Heapsort / priority queues)
