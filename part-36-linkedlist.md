# Part 36 — `LinkedList`

> **Prerequisites:** Parts 33–35.

---

## Overview

`java.util.LinkedList` is a **doubly linked list** that implements both `List` and `Deque`. In theory it offers O(1) insertion and removal; in practice it is almost always slower than `ArrayList` or `ArrayDeque` because of pointer chasing and memory overhead. You need to know how it works, when (rarely) to use it, and — separately — how to write your own linked list, because linked-list manipulation is a core DSA interview topic.

## Learning Objectives
1. Describe `LinkedList`'s node structure and operation costs.
2. Explain why `LinkedList` usually loses to `ArrayList`/`ArrayDeque`.
3. Use it as a `List` and as a `Deque`.
4. Implement and manipulate singly linked lists for DSA problems.

---

## 1. Internal Structure

```java
public class LinkedList<E> extends AbstractSequentialList<E>
        implements List<E>, Deque<E>, Cloneable, Serializable {
    transient int size;
    transient Node<E> first;
    transient Node<E> last;

    private static class Node<E> {
        E item;
        Node<E> next;
        Node<E> prev;
    }
}
```

`[first] ⇄ [A] ⇄ [B] ⇄ [C] ⇄ [last]` — each element lives in its own `Node` object.

Memory per element on a 64-bit HotSpot JVM with compressed oops: a `Node` is **24 bytes** (12-byte header + three 4-byte references, padded to 8) — plus the element object itself. An `ArrayList` uses ~4 bytes per element (one reference slot) plus spare capacity.

---

## 2. Complexity

| Operation | `LinkedList` | `ArrayList` |
|---|---|---|
| `addFirst` / `removeFirst` | O(1) | O(n) |
| `addLast` / `removeLast` | O(1) | O(1) amortized / O(1) |
| `get(i)` / `set(i)` | **O(n)** — walks from the nearer end (≤ n/2 steps) | O(1) |
| `add(i, e)` / `remove(i)` | O(n) to find + O(1) to link | O(n) shift |
| Insert/remove at an iterator's position | **O(1)** | O(n) |
| `contains` | O(n) | O(n) (but faster in practice) |

The famous "O(1) insertion" only holds when you're *already at* the position (via a `ListIterator`). Finding the position is O(n).

### Why it loses in practice
* **Cache misses:** nodes are scattered across the heap; each `next` dereference may miss the CPU cache. `ArrayList`'s contiguous array is prefetched efficiently, and `System.arraycopy` shifts are very fast.
* **Allocation and GC:** one object per element.
* **Memory:** ~6× more per element than an `ArrayList` slot.

Even Josh Bloch, who wrote it, has said he never uses it. For a queue/stack use `ArrayDeque`; for a list use `ArrayList`.

### When it's acceptable
* You perform many insertions/removals **through a `ListIterator`** in the middle of a long list.
* You need a `List` *and* a `Deque` that permits `null` elements (`ArrayDeque` rejects nulls) — rare.

---

## 3. Using It as a `List` and a `Deque`

```java
LinkedList<String> ll = new LinkedList<>(List.of("b", "c"));
ll.addFirst("a");          // [a, b, c]
ll.addLast("d");           // [a, b, c, d]
ll.getFirst(); ll.getLast();
ll.removeFirst();          // "a"
ll.pollLast();             // "d" (null if empty; removeLast throws NoSuchElementException)
ll.push("x");              // stack push = addFirst
ll.pop();                  // stack pop  = removeFirst

ListIterator<String> it = ll.listIterator();
while (it.hasNext()) if (it.next().equals("b")) it.add("b2");   // O(1) insertion at the cursor
```
Never loop with `for (int i = 0; i < ll.size(); i++) ll.get(i)` — that is O(n²).

> **How bad is O(n²)? Measured on JDK 25.** Summing 100,000 numbers three ways on an ordinary laptop:
>
> ```java
> static long sumByIndex(List<Integer> list) {
>     long sum = 0;
>     for (int i = 0; i < list.size(); i++) sum += list.get(i);
>     return sum;
> }
> ```
>
> ```text
> ArrayList  get(i) loop:      6 ms
> LinkedList get(i) loop:   5478 ms      ← about 5 seconds
> LinkedList for-each:         3 ms      ← same list, using its iterator
> ```
>
> All three give the same sum. The slow one isn't slow because of the list, but because of **how it was walked**: each `get(i)` starts again from an end of the list. Your timings will differ, but the gap of about 1000× won't. (Simple timing with `System.nanoTime()` is fine for a gap this big; Part 69 shows how to benchmark properly.)


---

## 4. Linked Lists in DSA (Your Own Nodes)

Interview problems use a hand-written node, not `java.util.LinkedList`:
```java
class ListNode {
    int val;
    ListNode next;
    ListNode(int val) { this.val = val; }
}
```

### Reverse a list (iterative) — O(n) time, O(1) space
```java
ListNode reverse(ListNode head) {
    ListNode prev = null, curr = head;
    while (curr != null) {
        ListNode next = curr.next;   // save
        curr.next = prev;            // reverse the link
        prev = curr;                 // advance
        curr = next;
    }
    return prev;
}
```

### Fast and slow pointers
```java
ListNode middle(ListNode head) {                  // middle (second middle for even length)
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) { slow = slow.next; fast = fast.next.next; }
    return slow;
}
boolean hasCycle(ListNode head) {                 // Floyd's cycle detection
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next; fast = fast.next.next;
        if (slow == fast) return true;
    }
    return false;
}
```

### Dummy (sentinel) head — avoids special-casing the head
```java
ListNode merge(ListNode a, ListNode b) {          // merge two sorted lists
    ListNode dummy = new ListNode(0), tail = dummy;
    while (a != null && b != null) {
        if (a.val <= b.val) { tail.next = a; a = a.next; }
        else                { tail.next = b; b = b.next; }
        tail = tail.next;
    }
    tail.next = (a != null) ? a : b;
    return dummy.next;
}

ListNode removeNthFromEnd(ListNode head, int n) { // two pointers n apart
    ListNode dummy = new ListNode(0); dummy.next = head;
    ListNode fast = dummy, slow = dummy;
    for (int i = 0; i <= n; i++) fast = fast.next;
    while (fast != null) { fast = fast.next; slow = slow.next; }
    slow.next = slow.next.next;
    return dummy.next;
}
```

Other classics to practice: detect cycle start (Floyd phase 2), intersection of two lists, palindrome list (reverse second half), reorder list, add two numbers, copy list with random pointer (`HashMap<Node, Node>`), LRU cache (doubly linked list + `HashMap` — Part 42), merge k sorted lists (`PriorityQueue` — Part 38).

Tips: draw the pointers; always check `null` before `.next`; use a dummy head whenever the head might change.

---

## 5. Interview Notes (Q&A)

**Q1: How is `LinkedList` implemented?** A doubly linked list of `Node` objects with `first` and `last` pointers and a `size` field.

**Q2: Is `LinkedList` insertion O(1)?** Only at the ends or at an iterator's position. Inserting at an index is O(n) because the node must be found first.

**Q3: Why is `ArrayList` usually faster even for insertions?** Contiguous memory and cache-friendly `System.arraycopy` beat pointer chasing; `LinkedList` also allocates a node per element and uses far more memory.

**Q4: `LinkedList` vs `ArrayDeque` for a queue?** `ArrayDeque`: faster, less memory, no per-element allocation. `LinkedList` only if you need `null` elements.

**Q5: How do you detect a cycle in a linked list?** Floyd's tortoise and hare: slow moves 1, fast moves 2; they meet iff there's a cycle. O(n) time, O(1) space.

**Q6: How do you find the middle in one pass?** Fast/slow pointers.

---

## 6. Quick Revision Summary
- Doubly linked nodes (24 bytes each + element); implements `List` and `Deque`.
- O(1) at ends and at iterator position; O(n) indexed access.
- Usually slower than `ArrayList`/`ArrayDeque` (cache misses, allocation, memory).
- DSA: write your own `ListNode`; reverse, fast/slow, dummy head, two pointers.

## 7. References
- OpenJDK source: `java.util.LinkedList`
- *Cracking the Coding Interview*, Ch. 2 (Linked Lists)
