# Part 31 — JVM Memory & Garbage Collection

> **Prerequisites:** Parts 1 (How Java works), 15 (Classes & objects).

---

## Overview

Java frees you from `free()`/`delete`, but not from thinking about memory. Backend engineers debug `OutOfMemoryError`s, memory leaks, long GC pauses and containers killed for exceeding their memory limit. Interviewers ask about heap vs stack, generations, GC roots, collectors and reference types. This chapter explains how the JVM lays out memory, how garbage collection decides what to free, how the modern collectors (G1, ZGC) work at a conceptual level, and how to diagnose real problems.

## Learning Objectives
1. Describe the JVM runtime data areas and what lives in each.
2. Explain reachability, GC roots, and why cycles are not a problem.
3. Explain the generational hypothesis, minor/major collections and object promotion.
4. Compare Serial, Parallel, G1 and ZGC and know which to choose.
5. Recognize the different `OutOfMemoryError` types and common leak patterns.
6. Use soft, weak and phantom references (and `Cleaner`) correctly.
7. Size the heap in containers and gather heap dumps and GC logs.

---

## 1. Runtime Data Areas

| Area | Per | Contents | Error when exhausted |
|---|---|---|---|
| **Heap** | JVM (shared) | All objects and arrays (including `String`s and the String Pool, static field *values* that are objects) | `OutOfMemoryError: Java heap space` |
| **JVM stack** | Thread | One *frame* per method call: local variables (primitives and references), operand stack, return info | `StackOverflowError` (deep/infinite recursion) |
| **Metaspace** | JVM (native memory) | Class metadata: class structures, method bytecode, constant pools | `OutOfMemoryError: Metaspace` |
| **Code cache** | JVM (native) | JIT-compiled machine code | JIT stops compiling (warning) |
| **PC register / native stack** | Thread | Current instruction; native method frames | — |
| **Direct / native memory** | JVM | `ByteBuffer.allocateDirect`, thread stacks, GC structures, Netty buffers | `OutOfMemoryError: Direct buffer memory` or the OS kills the process |

```java
void handle() {
    int count = 5;                         // stack (local primitive)
    User u = new User("Asha");             // reference `u` on the stack; User object on the heap
    String s = "hello";                    // reference on the stack; String in the heap (pooled)
}
```

* Static fields belong to the class; since Java 8 HotSpot stores them in the `Class` mirror object on the heap. Metaspace (which replaced PermGen in Java 8) holds the class *metadata*.
* The JIT may avoid heap allocation for objects that never escape a method (**escape analysis → scalar replacement**: fields become locals). Conceptually, objects still live on the heap.
* Default thread stack size is typically 1 MB (`-Xss`). Each platform thread reserves one; virtual threads use small, growable stacks stored on the heap (Part 59).

---

## 2. What Is Garbage? Reachability and GC Roots

An object is **live** if it is reachable by following references from a **GC root**:
* Local variables and operand-stack values of active frames in all threads
* Static fields of loaded classes
* Active threads themselves
* JNI references, monitors held by `synchronized`, and some JVM-internal references

Everything not reachable is garbage — including **cycles** (`a.next = b; b.next = a;` both unreachable → both collected). Java does not use reference counting.

```java
User u = new User();     // reachable from a local variable
u = null;                // no longer reachable → eligible for GC (not necessarily collected now)
```

`System.gc()` is only a *hint* (and is often disabled with `-XX:+DisableExplicitGC`). You can't force or time collection; don't rely on it.

---

## 3. Generational Garbage Collection

**Weak generational hypothesis:** most objects die young (request DTOs, iterators, temporary strings), and the few that survive tend to live long (caches, singletons, pools).

So the heap is split:
* **Young generation:** **Eden** (new objects) + two **Survivor** spaces.
* **Old (tenured) generation:** objects that survived several young collections.

Lifecycle:
1. New objects are allocated in Eden — extremely fast: each thread has a **TLAB** (thread-local allocation buffer) and allocation is just a pointer bump.
2. When Eden fills, a **minor (young) GC** copies live objects into a survivor space; everything else in Eden is reclaimed *without being touched* — the cost is proportional to the number of **live** objects, not dead ones.
3. Objects surviving enough minor GCs (the *tenuring threshold*, up to 15) are **promoted** to the old generation.
4. When the old generation fills, a **major/mixed/full** collection is needed — much more expensive.

The consequence: creating short-lived objects is cheap; *retaining* objects is what costs.

> **Try it yourself: allocating vs retaining.** Run two programs with a tiny 16 MB heap (`-Xmx16m`). The first one keeps every array it creates:
>
> ```java
> import java.util.ArrayList;
> import java.util.List;
>
> public class Hog {
>     public static void main(String[] args) {
>         List<byte[]> kept = new ArrayList<>();
>         for (int i = 1; ; i++) {
>             kept.add(new byte[1024 * 1024]);          // 1 MB, and we keep a reference to it
>             System.out.println("Holding " + i + " MB");
>         }
>     }
> }
> ```
>
> ```text
> > java -Xmx16m Hog
> Holding 1 MB
> ...
> Holding 6 MB
> Exception in thread "main" java.lang.OutOfMemoryError: Java heap space
> ```
>
> The second allocates far more, but drops each array straight away:
>
> ```java
> public class Churn {
>     public static void main(String[] args) {
>         long total = 0;
>         for (int i = 0; i < 2_000; i++) {
>             byte[] temp = new byte[1024 * 1024];       // 1 MB, garbage after this loop turn
>             total += temp.length;
>         }
>         System.out.println("Allocated " + total / (1024 * 1024) + " MB in total");
>     }
> }
> ```
>
> ```text
> > java -Xmx16m Churn
> Allocated 2000 MB in total
> ```
>
> 2000 MB passed through a 16 MB heap without trouble, because the GC kept reclaiming arrays that nothing referenced. `Hog` failed at only 6 MB, because every array stayed **reachable** through the list. (It dies before 16 MB because the heap also needs room for its own bookkeeping, and G1 handles 1 MB arrays as "humongous" objects in whole regions.) Memory problems come from what you **keep**, not from how much you create.
>
> Add `-Xlog:gc` to watch the collector at work:
>
> ```text
> > java -Xmx16m -Xlog:gc Churn
> [0.011s][info][gc] Using G1
> [0.041s][info][gc] GC(0) Pause Young (Concurrent Start) (G1 Humongous Allocation) 7M->1M(16M) 0.738ms
> ...
> ```
>
> `7M->1M(16M) 0.738ms` means the heap held 7 MB before the collection and 1 MB after, out of 16 MB, and the pause took less than a millisecond.


### Mark, sweep, compact, copy
* **Mark:** trace from roots, marking live objects.
* **Sweep:** reclaim unmarked space (leaves fragmentation).
* **Compact:** slide live objects together (no fragmentation, but objects move and references must be updated).
* **Copy:** evacuate live objects to another region (used for the young gen and G1 regions).

### Stop-the-world and concurrent phases
Some GC work requires pausing all application threads at a **safepoint** (a *stop-the-world* pause). Modern collectors do most marking (and, for ZGC, even relocation) **concurrently** with the application, using *barriers* — small pieces of code the JIT inserts around reference reads/writes to keep the collector's view consistent.

---

## 4. The Collectors

| Collector | Flag | Design | Use when |
|---|---|---|---|
| **Serial** | `-XX:+UseSerialGC` | Single-threaded, stop-the-world | Tiny heaps, 1-CPU containers (the JVM picks it automatically there) |
| **Parallel** | `-XX:+UseParallelGC` | Multi-threaded, stop-the-world, maximizes throughput | Batch jobs where pauses don't matter |
| **G1** (default since Java 9) | `-XX:+UseG1GC` | Heap divided into equal **regions** (1–32 MB); young/old are sets of regions; concurrent marking; collects the regions with the most garbage first ("garbage first"); pause-time goal `-XX:MaxGCPauseMillis=200` | General-purpose default for services |
| **ZGC** | `-XX:+UseZGC` | Concurrent marking *and* relocation using colored pointers + load barriers; pauses typically well under 1 ms regardless of heap size; generational mode added in JDK 21, made the default in JDK 23 (JEP 474), and the only mode since JDK 24 (JEP 490) | Latency-sensitive services, large heaps |
| **Shenandoah** | `-XX:+UseShenandoahGC` | Concurrent compaction (OpenJDK builds such as Red Hat's) | Similar goals to ZGC |
| **Epsilon** | `-XX:+UseEpsilonGC` | Allocates, never collects | Benchmarks, very short-lived jobs |

CMS was removed in Java 14. For a Spring Boot service on Java 21+: start with **G1** (default); try **ZGC** if p99 latency suffers from GC pauses.

> **Check your own JVM.** `java -XX:+PrintCommandLineFlags -version` shows the defaults the JVM chose for your machine. On a laptop running JDK 25 it includes `-XX:+UseG1GC` and a `MaxHeapSize` of about a quarter of the RAM (here `3173560320` bytes, about 3 GB).


---

## 5. `OutOfMemoryError` Types

| Message | Meaning | Typical cause |
|---|---|---|
| `Java heap space` | Heap is full of live objects | Leak, or heap too small for the workload, or loading a huge result set into memory |
| `GC overhead limit exceeded` | Parallel GC spent >98% of time collecting and recovered <2% | Effectively a leak/undersized heap |
| `Metaspace` | Too much class metadata | Class-loader leaks (redeploys in app servers), runaway dynamic proxies/class generation |
| `Direct buffer memory` | `-XX:MaxDirectMemorySize` reached | NIO/Netty buffers not released |
| `unable to create native thread` | OS refused another thread | Unbounded thread creation (e.g., `new Thread` per request) |
| `Requested array size exceeds VM limit` | Array too large | Bug in size calculation |

`StackOverflowError` is a separate `Error`: the thread stack is exhausted, almost always by unbounded recursion.

Note: if the *container* limit is exceeded (heap + metaspace + threads + direct memory), the kernel **OOM-kills** the process — no Java exception, just exit code 137.

---

## 6. Memory Leaks in Java

A Java memory leak = objects that are **reachable but no longer needed**. Common sources:
1. **Unbounded caches / static collections:** `static Map<String, Object> cache = new HashMap<>();` that only grows. Use a bounded cache (Caffeine) with size/TTL.
2. **Listeners and callbacks** registered and never removed.
3. **`ThreadLocal` in thread pools** not cleared with `remove()` — the pooled thread lives forever (Part 52).
4. **Mutable keys** in `HashMap`/`HashSet` whose hash changed — entries can't be found or removed.
5. **Inner classes / lambdas** capturing a large outer object and outliving it (Part 20).
6. **Unclosed resources** (streams, connections) holding buffers — use try-with-resources.
7. **Class-loader leaks:** something from a long-lived loader references a class from a discarded loader (redeploys).

Diagnosis: heap usage climbing after every full GC (a "sawtooth with a rising floor") → take a heap dump → open it in Eclipse MAT / VisualVM / IntelliJ → look at the **dominator tree** and **retained sizes** → follow the path to GC roots.

> **Try it yourself.** Run `Hog` again with `java -Xmx16m -XX:+HeapDumpOnOutOfMemoryError Hog`. It writes a `.hprof` file at the moment of the crash. Open it in VisualVM or Eclipse MAT, and the dominator tree points straight at the `ArrayList` holding all the `byte[]` arrays.


---

## 7. Reference Types

`java.lang.ref` lets you hold references the GC is allowed to break:

| Type | Collected when | Use |
|---|---|---|
| **Strong** (normal) | Never while reachable | Everything by default |
| **`SoftReference`** | Only when memory is tight (before an OOM is thrown) | Memory-sensitive caches (but a real cache library with explicit bounds is usually better: soft refs make GC behaviour unpredictable) |
| **`WeakReference`** | At the next GC once only weakly reachable | Canonicalizing maps, metadata attached to objects you don't own (`WeakHashMap`, Part 44) |
| **`PhantomReference`** | Enqueued once the object is no longer strongly, softly or weakly reachable; `get()` always returns `null` | Post-mortem cleanup via a `ReferenceQueue` (what `Cleaner` uses) |

```java
WeakReference<byte[]> ref = new WeakReference<>(new byte[1_000_000]);
System.gc();
ref.get();                  // very likely null now — only weakly reachable
```

### Cleanup: `Cleaner` instead of `finalize()`
`finalize()` is deprecated for removal (unpredictable, slow, resurrection bugs). For native resources use `AutoCloseable` + try-with-resources as the primary mechanism, and `java.lang.ref.Cleaner` only as a safety net:
```java
public final class NativeBuffer implements AutoCloseable {
    private static final Cleaner CLEANER = Cleaner.create();
    private final Cleaner.Cleanable cleanable;

    public NativeBuffer(long address) {
        // The cleanup action must NOT reference `this` (or the object never becomes unreachable)
        this.cleanable = CLEANER.register(this, () -> free(address));
    }
    @Override public void close() { cleanable.clean(); }   // runs at most once
    private static void free(long address) { /* release native memory */ }
}
```

---

## 8. Sizing and Tuning Essentials

* `-Xms` / `-Xmx`: initial / maximum heap. In production services, set them **equal** to avoid resize pauses.
* **Containers:** the JVM is container-aware (cgroups v1/v2). By default the max heap is **25%** of the container memory limit — often too small. Prefer `-XX:MaxRAMPercentage=75` (leaving room for metaspace, thread stacks, direct buffers and the code cache) over hard-coded `-Xmx`.
* `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps` — always enable in production.
* GC logs (unified logging, Java 9+): `-Xlog:gc*:file=gc.log:time,uptime:filecount=5,filesize=20m`.
* Live inspection: `jcmd <pid> GC.heap_info`, `jcmd <pid> GC.class_histogram`, `jcmd <pid> GC.heap_dump /tmp/heap.hprof` (Part 69).
* **Compact object headers** (JEP 519, product feature in JDK 25, `-XX:+UseCompactObjectHeaders`) shrink object headers from 12 to 8 bytes, saving 10–20% heap in object-heavy apps.

Tuning order: fix the code first (allocation hot spots, leaks, loading too much data), then size the heap, then choose the collector, and only then tweak GC flags.

---

## 9. Interview Notes (Q&A)

**Q1: Stack vs heap?** Stack: per thread, method frames, local primitives and references, freed automatically on return, `StackOverflowError`. Heap: shared, all objects, managed by GC, `OutOfMemoryError`.

**Q2: How does the GC decide an object is garbage?** It is unreachable from GC roots (thread stacks, static fields, JNI refs, etc.). Cycles of unreachable objects are collected too.

**Q3: What is the generational hypothesis?** Most objects die young, so collecting the young generation frequently is cheap and reclaims most garbage.

**Q4: Minor vs major GC?** Minor collects the young generation (frequent, fast). Major/full collects the old generation or whole heap (rarer, expensive).

**Q5: What replaced PermGen?** Metaspace (Java 8), in native memory, growing as needed (cap with `-XX:MaxMetaspaceSize`).

**Q6: Can Java have memory leaks?** Yes — objects that stay reachable but are no longer needed: static collections, caches, listeners, `ThreadLocal`s in pools.

**Q7: Weak vs soft reference?** Weak: collected at the next GC once only weakly reachable. Soft: kept until memory is under pressure.

**Q8: G1 vs ZGC?** G1: region-based, default, balanced throughput and pause goals (tens to hundreds of ms). ZGC: concurrent relocation, sub-millisecond pauses at some throughput/CPU cost.

**Q9: Does `System.gc()` run the GC?** It's only a request; the JVM may ignore it.

**Q10: Your service gets OOM-killed in Kubernetes but there's no OutOfMemoryError. Why?** Total process memory (heap + non-heap) exceeded the container limit. Lower `MaxRAMPercentage`, check thread count and direct memory, use Native Memory Tracking (`-XX:NativeMemoryTracking=summary`, `jcmd <pid> VM.native_memory`).

**Q11: Why is `finalize()` deprecated?** No guarantee when (or if) it runs, it slows GC, and it can resurrect objects. Use try-with-resources and `Cleaner`.

---

## 10. Quick Revision Summary
- Heap (objects, shared), stacks (frames, per thread), Metaspace (class metadata, native), code cache, direct memory.
- Garbage = unreachable from GC roots; cycles are fine; `System.gc()` is a hint.
- Young (Eden + survivors, copying, cheap) → promotion → old (expensive).
- Collectors: Serial, Parallel, **G1 (default)**, **ZGC (low latency)**, Shenandoah, Epsilon.
- OOM types: heap space, GC overhead, Metaspace, direct buffer, native thread.
- Leaks: static collections, listeners, ThreadLocals, mutable keys, class loaders.
- References: strong > soft > weak > phantom; `Cleaner` replaces `finalize`.
- Containers: `MaxRAMPercentage`, heap dump on OOM, GC logs.

## 11. References
- *Java Performance* (Scott Oaks), 2nd ed., Ch. 5–7
- HotSpot GC Tuning Guide (Oracle, JDK 21+)
- JEP 333/377 (ZGC), JEP 439 (Generational ZGC), JEP 519 (Compact object headers)
