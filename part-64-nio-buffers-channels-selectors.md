# Part 64 — NIO: Buffers, Channels, Selectors & Memory-Mapped Files

> **Prerequisites:** Parts 31 (Memory), 62 (File I/O).

---

## Overview

`java.nio` (Java 1.4) introduced **buffers**, **channels** and **selectors** — the building blocks of high-performance I/O. You'll rarely use them directly in a Spring Boot service, but they power the things you do use: Tomcat's NIO connector, Netty (behind Spring WebFlux, gRPC, Kafka clients, Redis clients), and fast file copying. Interviews ask how non-blocking I/O differs from blocking I/O, what a `Selector` does, the buffer `flip()` dance, and direct vs heap buffers. This chapter covers those concepts at the depth a backend developer needs.

## Learning Objectives
1. Use `ByteBuffer` correctly: capacity, position, limit, `flip`, `clear`, `compact`.
2. Distinguish heap and direct buffers and when each is appropriate.
3. Use `FileChannel` for efficient copying (`transferTo`) and memory-mapped files.
4. Explain blocking vs non-blocking I/O and how a `Selector` multiplexes many connections.
5. Relate NIO to Tomcat, Netty, WebFlux and virtual threads.

---

## 1. Stream I/O vs NIO

| | `java.io` streams | `java.nio` channels |
|---|---|---|
| Model | Stream of bytes, one direction | Channel + buffer, often bidirectional |
| Blocking | Always blocking | Blocking or **non-blocking** (sockets) |
| Unit | Byte/char at a time (buffered by decorators) | Blocks of data in `Buffer`s |
| Multiplexing | One thread per connection | One thread can serve many connections via a `Selector` |
| Extras | — | Memory-mapped files, zero-copy transfer, file locking, scatter/gather |

---

## 2. Buffers

A `ByteBuffer` is a fixed-capacity container with three indexes:
* **capacity** — size, fixed at creation,
* **position** — where the next read/write happens,
* **limit** — the first index that must not be read/written.

`0 ≤ position ≤ limit ≤ capacity`

```java
ByteBuffer buf = ByteBuffer.allocate(16);   // position=0, limit=16, capacity=16 (write mode)
buf.put((byte) 1).put((byte) 2).put((byte) 3);   // position=3

buf.flip();                                 // switch to read mode: limit=3, position=0
while (buf.hasRemaining()) System.out.println(buf.get());   // reads 1, 2, 3

buf.clear();                                // back to write mode: position=0, limit=capacity (data not erased)
```
| Method | Effect | When |
|---|---|---|
| `flip()` | limit = position; position = 0 | After writing, before reading |
| `clear()` | position = 0; limit = capacity | Before writing fresh data |
| `compact()` | Copies unread bytes to the start; position after them; limit = capacity | Partially consumed; continue writing |
| `rewind()` | position = 0 (limit unchanged) | Re-read |
| `mark()` / `reset()` | Remember / return to a position | Lookahead parsing |
| `remaining()` | limit − position | |

> **Run it yourself: watch the three indexes move.** A helper prints the indexes after each step of an 8-byte buffer's life (tested on JDK 25):
>
> ```java
> static void show(String step, ByteBuffer b) {
>     System.out.printf("%-22s position=%d limit=%d capacity=%d%n", step, b.position(), b.limit(), b.capacity());
> }
> ```
>
> ```text
> allocate(8)            position=0 limit=8 capacity=8
> after 3 puts           position=3 limit=8 capacity=8
> after flip()           position=0 limit=3 capacity=8     ← now only the 3 written bytes are readable
> read: 10 20
> after 2 gets           position=2 limit=3 capacity=8
> after compact()        position=1 limit=8 capacity=8     ← the unread 30 moved to index 0
> after clear()          position=0 limit=8 capacity=8
> ```
>
> The classic bug is forgetting `flip()`. After two `put`s on a fresh buffer, `remaining()` is `6` and the first `get()` returns `0`: you read the *empty* part after your data, not the data.


**Forgetting `flip()`** is the classic bug: you read from the current position to the limit — i.e., the empty space after your data.

Other features: typed views (`asIntBuffer()`), `getInt()/putLong()` with byte order (`order(ByteOrder.LITTLE_ENDIAN)`; default big-endian), `slice()`/`duplicate()` (shared content, independent indexes), `wrap(byte[])`, read-only views.

### Heap vs direct buffers
```java
ByteBuffer heap = ByteBuffer.allocate(8192);          // backed by a byte[] on the Java heap
ByteBuffer direct = ByteBuffer.allocateDirect(8192);  // off-heap native memory
```
| | Heap | Direct |
|---|---|---|
| Allocation | Cheap, GC-managed | Expensive (native allocation, zeroing) — **reuse/pool them** |
| I/O | The JDK copies data into a temporary direct buffer for each native I/O call | Passed straight to OS calls — no extra copy |
| Freed | By the GC | When the `ByteBuffer` object is collected (via a `Cleaner`) — native memory can lag behind heap pressure |
| Limit | `-Xmx` | `-XX:MaxDirectMemorySize` (defaults to roughly the max heap size); exceeding it → `OutOfMemoryError: Direct buffer memory` |
| Counted in heap dumps | Yes | Only the small wrapper object — use Native Memory Tracking to see usage |

Direct buffers pay off for **long-lived, reused** buffers doing lots of I/O (Netty pools them). Short-lived direct buffers are slower than heap ones. Direct memory adds to the container's memory footprint on top of the heap (Part 31 §8).

---

## 3. File Channels

```java
try (FileChannel in = FileChannel.open(src, StandardOpenOption.READ);
     FileChannel out = FileChannel.open(dst, StandardOpenOption.CREATE, StandardOpenOption.WRITE,
                                        StandardOpenOption.TRUNCATE_EXISTING)) {
    long pos = 0, size = in.size();
    while (pos < size) pos += in.transferTo(pos, size - pos, out);   // may transfer less than requested
}
```
* `transferTo`/`transferFrom` can use OS **zero-copy** (`sendfile` on Linux): data moves between file and socket/file without passing through user space — how servers send static files efficiently.
* `read(buffer)`/`write(buffer)` at the current position, or positional `read(buffer, position)` (thread-safe for concurrent positional reads).
* `force(true)` — flush to the storage device (durability).
* `lock()` / `tryLock()` — OS-level file locks between **processes** (not between threads of one JVM).
* Scatter/gather: `read(ByteBuffer[])` fills several buffers (e.g., header + body) in one call.

### Memory-mapped files
```java
try (FileChannel ch = FileChannel.open(path, StandardOpenOption.READ)) {
    MappedByteBuffer map = ch.map(FileChannel.MapMode.READ_ONLY, 0, ch.size());
    while (map.hasRemaining()) { byte b = map.get(); /* ... */ }
}
```
* The file is mapped into the process's virtual memory; the OS pages it in on demand and caches it. Reads look like memory accesses — very fast for random access to large files.
* Used by databases, search engines (Lucene/Elasticsearch), Kafka's index files, and Chronicle-style messaging.
* Caveats: a `MappedByteBuffer` is limited to 2 GB (int indexing) — map in chunks; the mapping is released only when the buffer is garbage collected (on Windows the file can't be deleted meanwhile). Java 22's Foreign Function & Memory API (`Arena`, `MemorySegment`, `FileChannel.map(..., arena)`) supports >2 GB segments and deterministic unmapping.

---

## 4. Non-Blocking Sockets and Selectors

### The problem with blocking I/O
With blocking sockets, `read()` parks the calling thread until data arrives. Serving 10,000 mostly idle connections (WebSockets, long polling, chatty clients) needs 10,000 platform threads — too much memory and scheduling overhead.

### The NIO answer: an event loop
* Put channels in **non-blocking** mode: `read()` returns immediately (possibly 0 bytes), `write()` may write only part of the buffer.
* Register them with a **`Selector`** for the events you care about: `OP_ACCEPT`, `OP_CONNECT`, `OP_READ`, `OP_WRITE`.
* One thread calls `selector.select()`, which blocks until **at least one** registered channel is ready, then handles each ready channel. The OS mechanism underneath is `epoll` (Linux), `kqueue` (macOS) or `IOCP`-style polling on Windows.

```java
// Minimal echo server (single-threaded event loop)
try (Selector selector = Selector.open();
     ServerSocketChannel server = ServerSocketChannel.open()) {
    server.bind(new InetSocketAddress(8080));
    server.configureBlocking(false);
    server.register(selector, SelectionKey.OP_ACCEPT);

    while (true) {
        selector.select();                                     // wait for readiness events
        Iterator<SelectionKey> it = selector.selectedKeys().iterator();
        while (it.hasNext()) {
            SelectionKey key = it.next();
            it.remove();                                       // must remove handled keys
            if (key.isAcceptable()) {
                SocketChannel client = server.accept();
                client.configureBlocking(false);
                client.register(selector, SelectionKey.OP_READ, ByteBuffer.allocate(1024));   // attachment
            } else if (key.isReadable()) {
                SocketChannel client = (SocketChannel) key.channel();
                ByteBuffer buf = (ByteBuffer) key.attachment();
                int n = client.read(buf);
                if (n == -1) { client.close(); continue; }      // peer closed
                buf.flip();
                client.write(buf);                             // may be partial — real servers register OP_WRITE
                buf.compact();
            }
        }
    }
}
```
Real servers add: partial reads/writes and framing (a message can span reads), `OP_WRITE` interest when the socket buffer is full, a pool of event-loop threads, and handing CPU-heavy or blocking work off the event loop. That complexity is why people use **Netty** instead of raw NIO.

### Who uses this
* **Tomcat's NIO connector** (the default) uses selectors to accept and watch connections, then dispatches each ready request to a worker thread — so idle keep-alive connections don't hold worker threads.
* **Netty** (Spring WebFlux/Reactor Netty, gRPC-Java, Lettuce, Kafka-style clients): a few event-loop threads per core handle thousands of connections; **never block an event-loop thread** (no JDBC, no `Thread.sleep`, no `.block()` there).
* **Virtual threads (Java 21)** give the same scalability with blocking-style code: the JDK's socket implementation uses non-blocking sockets and an internal poller under the hood, parking the virtual thread instead of an OS thread (Part 59).

### NIO.2 asynchronous channels
`AsynchronousSocketChannel`/`AsynchronousFileChannel` (Java 7) offer callback/`Future`-based I/O. Rarely used directly.

---

## 5. Interview Notes (Q&A)

**Q1: IO vs NIO?** IO: stream-oriented, blocking, a thread per connection. NIO: buffer- and channel-oriented, supports non-blocking sockets multiplexed by selectors, plus memory mapping and zero-copy transfers.

**Q2: What does `flip()` do?** Sets limit to the current position and position to 0, switching a buffer from writing to reading.

**Q3: `clear()` vs `compact()`?** `clear` discards everything (resets indexes); `compact` keeps unread data, moving it to the start.

**Q4: Direct vs heap buffers?** Direct buffers live off-heap and avoid an extra copy for native I/O but are expensive to allocate and freed only via GC/cleaner; heap buffers are cheap and GC-managed. Reuse direct buffers.

**Q5: What is a `Selector`?** A multiplexer that lets one thread wait for readiness events on many non-blocking channels (backed by epoll/kqueue).

**Q6: What is zero-copy?** Moving data between channels (e.g., file → socket) inside the kernel without copying through user space — `FileChannel.transferTo`.

**Q7: When are memory-mapped files useful?** Fast random access to large files and shared OS caching (databases, indexes); mind the 2 GB per-mapping limit and delayed unmapping.

**Q8: Why must you not block a Netty event-loop thread?** It serves many connections; blocking it stalls all of them.

**Q9: Do virtual threads replace NIO?** For application code, mostly — they provide blocking-style APIs implemented on non-blocking I/O internally. Frameworks like Netty still use NIO directly.

---

## 6. Quick Revision Summary
- `ByteBuffer`: capacity/position/limit; write → `flip()` → read → `clear()`/`compact()`.
- Heap (cheap, GC) vs direct (off-heap, no extra copy, pooled; `MaxDirectMemorySize`).
- `FileChannel`: `transferTo` zero-copy, positional I/O, `force`, process-level `lock`, `map` (memory-mapped, ≤2 GB per mapping).
- Non-blocking sockets + `Selector` = event loop; one thread, many connections.
- Tomcat NIO, Netty/WebFlux use it; virtual threads hide it behind blocking APIs.

## 7. References
- `java.nio`, `java.nio.channels` Javadoc
- *Java NIO* (Ron Hitchens), *Netty in Action* (Maurer & Wolfthal)
- JEP 454 (Foreign Function & Memory API)
