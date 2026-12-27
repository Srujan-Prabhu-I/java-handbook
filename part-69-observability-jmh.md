# Part 69 — JVM Observability, Troubleshooting & Microbenchmarking (JMH)

> **Prerequisites:** Parts 31 (Memory & GC), 48–59 (Concurrency).

---

## Overview

Production Java services fail in a handful of recurring ways: high CPU, memory leaks and `OutOfMemoryError`s, long GC pauses, thread-pool exhaustion, deadlocks and slow dependencies. This final chapter is a practical toolkit: the JDK's diagnostic tools (`jcmd`, thread dumps, heap dumps, JFR), GC logs, step-by-step recipes for common incidents, Spring Boot Actuator + Micrometer metrics, and how to measure performance correctly with **JMH** instead of naive timing loops. Being able to describe how you'd debug "the service is slow / using 100% CPU / getting OOM-killed" is a strong signal in senior-leaning interviews.

## Learning Objectives
1. Use `jcmd`, `jps`, `jstack`, `jmap`, `jstat` and JDK Flight Recorder.
2. Read thread dumps and identify deadlocks, blocked threads and hot loops.
3. Capture and analyse heap dumps; read GC logs.
4. Follow recipes for high CPU, memory leaks, OOM-kills and pool exhaustion.
5. Expose metrics, health and traces with Actuator, Micrometer and OpenTelemetry.
6. Write and interpret a JMH benchmark, avoiding classic benchmarking mistakes.

---

## 1. The JDK Diagnostic Toolbox

`jcmd` is the Swiss-army knife — prefer it over the older single-purpose tools:
```bash
jcmd                                   # list Java processes (like jps)
jcmd <pid> help                        # available commands
jcmd <pid> VM.version
jcmd <pid> VM.flags                    # effective JVM flags (heap sizes, GC)
jcmd <pid> VM.system_properties
jcmd <pid> Thread.print                # thread dump (= jstack <pid>)
jcmd <pid> Thread.dump_to_file -format=json /tmp/threads.json   # includes virtual threads (JDK 21)
jcmd <pid> GC.heap_info                # heap usage summary
jcmd <pid> GC.class_histogram          # instance counts and bytes per class (quick leak check)
jcmd <pid> GC.heap_dump /tmp/heap.hprof
jcmd <pid> JFR.start duration=60s filename=/tmp/rec.jfr settings=profile
jcmd <pid> VM.native_memory summary    # requires -XX:NativeMemoryTracking=summary at startup
```
* `jstat -gcutil <pid> 1000` — GC statistics every second (occupancy of eden/survivor/old, GC counts and times).
* In containers, run the tools inside the container (`kubectl exec`), as the same user as the JVM. Distroless/JRE-only images may lack them — include `jcmd` or use JFR/Actuator endpoints.

### JDK Flight Recorder (JFR) and JDK Mission Control
* JFR is a low-overhead (~1–2%) event recorder built into the JVM: CPU samples (method profiling), allocations, GC, locks/contention, I/O, exceptions, virtual-thread pinning, and more. Safe to run in production.
* Start at launch: `-XX:StartFlightRecording=duration=0,filename=/tmp/app.jfr,settings=default,maxage=1h` (continuous ring buffer), or on demand with `jcmd JFR.start` / `JFR.dump`.
* Analyse with **JDK Mission Control (JMC)**, IntelliJ's profiler, or `jfr print --events jdk.ExecutionSample rec.jfr`.
* **async-profiler** is a popular open-source alternative for CPU/allocation flame graphs.

---

## 2. Thread Dumps

```
"http-nio-8080-exec-17" #63 daemon prio=5 os_prio=0 tid=0x00007f... nid=0x4e2a waiting for monitor entry
   java.lang.Thread.State: BLOCKED (on object monitor)
	at com.example.InventoryService.reserve(InventoryService.java:42)
	- waiting to lock <0x00000006c1a2b3c8> (a java.lang.Object)
	at com.example.OrderService.place(OrderService.java:88)
	...
"http-nio-8080-exec-3" #49 ... runnable
   java.lang.Thread.State: RUNNABLE
	at sun.nio.ch.Net.poll(Native Method)                        ← waiting on a slow remote call
	at sun.nio.ch.NioSocketImpl.timedRead(NioSocketImpl.java:...)
	...
	- locked <0x00000006c1a2b3c8> (a java.lang.Object)           ← holding the lock others want
```
How to read them:
* **Take 3–5 dumps a few seconds apart**; a thread stuck at the same frame across dumps is the interesting one.
* `BLOCKED (on object monitor)` + "waiting to lock <X>": find who "locked <X>" — lock contention.
* `WAITING (parking)` at `HikariPool.getConnection` / `LinkedBlockingQueue.take`: pool exhaustion or idle workers.
* Many request threads `RUNNABLE` in socket reads (`NioSocketImpl.read`/`Net.poll` on JDK 13+, `SocketInputStream.socketRead0` on older JDKs): slow downstream calls without timeouts.
* The end of the dump reports **"Found one Java-level deadlock"** with the cycle.
* `nid` is the native thread ID in hex — matches the OS thread ID from `top -H` (see the high-CPU recipe).

> **Run it yourself: take a thread dump of your own program.** Start a program that leaves one thread holding a lock and another waiting for it:
>
> ```java
> public class Sleeper {
>     public static void main(String[] args) throws Exception {
>         Object lock = new Object();
>         Thread t = new Thread(() -> { synchronized (lock) {
>             try { Thread.sleep(60_000); } catch (InterruptedException e) { } } }, "holder");
>         t.start();
>         Thread.sleep(200);
>         Thread w = new Thread(() -> { synchronized (lock) { } }, "waiter");
>         w.start();
>         Thread.sleep(60_000);
>     }
> }
> ```
>
> Run `java Sleeper` in one terminal, and in a second terminal:
>
> ```text
> > jcmd
> 6656 Sleeper                          ← your process id (pid) will differ
> > jcmd 6656 Thread.print
> "holder" #24 ... waiting on condition
>    java.lang.Thread.State: TIMED_WAITING (sleeping)
> ...
> "waiter" #25 ... waiting for monitor entry
>    java.lang.Thread.State: BLOCKED (on object monitor)
> 	at Sleeper.lambda$main$1(Sleeper.java:7)
> 	- waiting to lock <0x000000074e81d478> (a java.lang.Object)
> ```
>
> This is the real output from JDK 25 on Windows. Search the dump for the same address `<0x…478>` with "locked", and you'll find `holder`. That is exactly how you find who is blocking whom in production. On Windows the `nid` is printed in decimal (`nid=3840`), not hex. Also try `jcmd 6656 GC.heap_info` and `jcmd 6656 VM.flags`: here they showed the G1 heap and `-XX:+UseG1GC`.


---

## 3. GC Logs

Enable in production (cheap):
```
-Xlog:gc*,safepoint:file=/var/log/app/gc.log:time,uptime,level,tags:filecount=5,filesize=20m
```
A G1 line:
```
[2026-03-08T10:15:02.113+0000][3601.442s][info][gc] GC(1832) Pause Young (Normal) (G1 Evacuation Pause) 1843M->612M(4096M) 18.734ms
```
Read: which collection (young/mixed/full), heap before → after (total), and pause time. What to look for:
* **Pause times** vs your latency SLO.
* **Heap after GC** (the live set) **trending upward** across hours → leak.
* **`Pause Full`** events in G1 → the heap is too small, or a leak, or humongous allocations (huge arrays > half a region).
* **GC frequency/overhead** — if the JVM spends > ~5–10% of time in GC, allocation rate or heap size needs attention.
Visualize with GCeasy, GCViewer or JMC.

---

## 4. Incident Recipes

### 4.1 High CPU
1. `top -H -p <pid>` (or `ps -L`) → find the busiest **thread IDs**.
2. Convert to hex (`printf '%x\n' <tid>`), take a thread dump, find the thread with that `nid`.
3. Look at its stack across several dumps — typical culprits: an infinite loop, a regex with catastrophic backtracking (Part 12), busy-wait/spin loops, heavy JSON (de)serialization, logging in hot loops, or **GC threads** (then it's a memory problem — check GC logs).
4. Better: record 60 s of JFR (or async-profiler) and look at the CPU flame graph / hot methods.

### 4.2 Memory leak / `OutOfMemoryError: Java heap space`
1. Always run with `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps` (on a persistent volume).
2. Confirm a leak: live set after full GCs keeps rising (GC logs, `jvm.memory.used` after GC in metrics).
3. Quick look: `jcmd <pid> GC.class_histogram` twice, minutes apart — which classes keep growing?
4. Heap dump → Eclipse MAT: **Leak Suspects** report, **dominator tree**, path to GC roots of the biggest retained objects. Typical findings: an unbounded static `Map` cache, ThreadLocals in pools, listeners never removed, huge query results loaded into lists, session data growth (Part 31 §6).

### 4.3 Container OOM-killed (exit code 137, no Java OOM)
Total process memory (heap + metaspace + thread stacks + direct buffers + code cache + GC overhead) exceeded the container limit.
* Use `-XX:MaxRAMPercentage=70–75` instead of a hard `-Xmx` close to the limit.
* Measure non-heap memory with Native Memory Tracking (`-XX:NativeMemoryTracking=summary`, `jcmd VM.native_memory summary`).
* Check the thread count (each platform thread reserves stack), direct buffer usage (Netty), and Metaspace growth.

### 4.4 Slow responses / thread-pool or connection-pool exhaustion
1. Metrics first: latency percentiles per endpoint, Tomcat busy threads, HikariCP `hikaricp.connections.pending` and `usage`, downstream call latencies.
2. Thread dump: are request threads waiting for DB connections, locks or remote calls?
3. Typical causes: missing timeouts on HTTP clients, long transactions holding connections (remote calls inside `@Transactional`), N+1 queries, missing DB indexes (check slow-query logs / `EXPLAIN ANALYZE`), lock contention.

### 4.5 Deadlock
Thread dump → "Found one Java-level deadlock" → fix lock ordering or use `tryLock` (Part 49 §4).

---

## 5. Application Observability with Spring Boot

The three pillars: **metrics** (numbers over time), **logs** (events), **traces** (a request's path across services).

### Actuator
```properties
management.endpoints.web.exposure.include=health,info,metrics,prometheus
management.endpoint.health.probes.enabled=true      # /actuator/health/liveness and /readiness for Kubernetes
```
* `/actuator/health` — aggregated health (DB, disk, broker…) for load balancers and orchestrators. Keep liveness checks simple (don't fail liveness because a dependency is down — that causes restart storms).
* `/actuator/metrics`, `/actuator/prometheus` — metrics; `/actuator/threaddump`, `/actuator/heapdump` — diagnostics (**secure them**; never expose actuator publicly without authentication).

### Micrometer metrics
Boot auto-instruments HTTP server requests (`http.server.requests` with uri/status/exception tags), JVM memory/GC/threads, HikariCP, executors, caches, HTTP clients. Custom metrics:
```java
@Service
public class CheckoutService {
    private final Counter failedPayments;
    private final Timer checkoutTimer;

    public CheckoutService(MeterRegistry registry) {
        this.failedPayments = Counter.builder("checkout.payment.failed").tag("provider", "razorpay").register(registry);
        this.checkoutTimer = Timer.builder("checkout.duration").publishPercentileHistogram().register(registry);
    }

    public Receipt checkout(Cart cart) {
        return checkoutTimer.record(() -> doCheckout(cart));
    }
}
```
* Prometheus scrapes `/actuator/prometheus`; Grafana dashboards and alerts sit on top.
* Prefer **percentiles/histograms** (p95/p99) over averages for latency.
* Keep **tag cardinality** low — never tag with user IDs or raw URLs (millions of time series).

### Tracing
Micrometer Tracing with an OpenTelemetry bridge propagates `traceparent` headers across HTTP/messaging and puts `traceId`/`spanId` into the logging MDC. Export spans to Jaeger/Tempo/Zipkin to see where a slow request spent its time. Alternatively, the OpenTelemetry Java agent instruments apps without code changes.

---

## 6. Microbenchmarking with JMH

### Why naive timing lies
```java
long t0 = System.nanoTime();
for (int i = 0; i < 1_000_000; i++) compute(i);     // result unused
System.out.println(System.nanoTime() - t0);
```
* **JIT warm-up:** early iterations run in the interpreter/C1; you measure compilation, not steady state.
* **Dead-code elimination:** the JIT may remove `compute` entirely if its result is unused.
* **Constant folding / loop optimizations** distort results.
* **GC and OS noise**, CPU frequency scaling, and a single measurement with no error bars.

> **Run it yourself: see warm-up in a naive loop.** Time the same work in 8 rounds of a single run:
>
> ```java
> static long work(int n) {
>     long sum = 0;
>     for (int i = 0; i < n; i++) sum += (i * 31L) ^ (sum >>> 3);
>     return sum;
> }
> // main: 8 rounds of 200 calls to work(10_000), timing each round with System.nanoTime(),
> // and adding every result into a `sink` variable that is printed at the end
> ```
>
> ```text
> round 1:  7400 µs      ← interpreter + JIT compiling
> round 2:  5816 µs
> round 3:  5719 µs
> ...
> round 8:  5664 µs      ← compiled steady state
> ```
>
> Round 1 was about 30% slower than the rest, so a single measurement would have been wrong. Even this simple fix (several rounds, using the result) still leaves noise and run-to-run variation. That's why JMH exists: it forks fresh JVMs, warms up properly and reports error bars.


### JMH (Java Microbenchmark Harness)
The OpenJDK tool that handles warm-up, forking, dead-code elimination and statistics.
```java
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@Warmup(iterations = 5, time = 1)
@Measurement(iterations = 5, time = 1)
@Fork(2)
@State(Scope.Benchmark)
public class ConcatBenchmark {
    @Param({"10", "1000"})
    int n;

    @Benchmark
    public String plusInLoop() {
        String s = "";
        for (int i = 0; i < n; i++) s += i;
        return s;                              // return results so the JIT can't eliminate the work
    }

    @Benchmark
    public String builder() {
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < n; i++) sb.append(i);
        return sb.toString();
    }

    @Benchmark
    public void consumeMany(Blackhole bh) {    // or sink values into a Blackhole
        for (int i = 0; i < n; i++) bh.consume(Integer.toString(i));
    }
}
```
Run (Maven archetype `jmh-java-benchmark-archetype`, or the Gradle `me.champeau.jmh` plugin): `java -jar target/benchmarks.jar ConcatBenchmark`.

Illustrative output shape (numbers depend entirely on hardware and JDK):
```
Benchmark                    (n)  Mode  Cnt       Score      Error  Units
ConcatBenchmark.builder       10  avgt   10      60.2 ±      1.9  ns/op
ConcatBenchmark.builder     1000  avgt   10    9050.4 ±    210.7  ns/op
ConcatBenchmark.plusInLoop    10  avgt   10     150.8 ±      6.3  ns/op
ConcatBenchmark.plusInLoop  1000  avgt   10  640000.0 ±  15000.0  ns/op
```
Read the **Error** column (confidence interval) — differences inside the error are noise. Look at how results **scale with the parameter** (here quadratic vs linear).

### Benchmarking rules
* Return or `Blackhole.consume` every computed value.
* Use `@State` fields for inputs (not constants the JIT can fold).
* Fork (separate JVMs) and warm up.
* Use profilers: `-prof gc` (allocation rate per op), `-prof stack`, `-prof async`.
* Benchmark realistic sizes and data distributions.
* **Microbenchmarks answer narrow questions.** For a service, load-test end to end (Gatling, k6, JMeter) and profile with JFR — the bottleneck is usually I/O, queries or locks, not a loop.

---

## 7. Interview Notes (Q&A)

**Q1: A Java service is at 100% CPU. How do you investigate?** Identify hot threads (`top -H`), map their IDs to a thread dump's `nid` (hex), inspect stacks across several dumps or record JFR for a flame graph; check whether GC threads are the consumers (memory pressure).

**Q2: How do you find a memory leak?** Confirm a rising live set in GC logs/metrics, compare class histograms, take a heap dump (or use the one from `HeapDumpOnOutOfMemoryError`) and analyse the dominator tree and paths to GC roots in MAT.

**Q3: What is JFR?** JDK Flight Recorder: a low-overhead, always-available event recorder in the JVM for profiling and diagnostics, analysed with JDK Mission Control.

**Q4: How do you take a thread dump?** `jcmd <pid> Thread.print`, `jstack <pid>`, `kill -3 <pid>` (to stdout), or Actuator's `/threaddump`.

**Q5: The pod restarts with exit code 137 but there's no OutOfMemoryError. Why?** The kernel OOM-killed the container: total native + heap memory exceeded the limit. Tune `MaxRAMPercentage`, inspect NMT, threads and direct memory.

**Q6: Why not benchmark with `System.nanoTime()` around a loop?** JIT warm-up, dead-code elimination, constant folding and noise make the numbers meaningless; JMH controls for them.

**Q7: What does Spring Boot Actuator provide?** Health (with liveness/readiness probes), metrics (Micrometer, Prometheus format), info, thread and heap dumps, environment, loggers — production-ready endpoints.

**Q8: Why use percentiles instead of averages for latency?** Averages hide tail latency; p95/p99 reflect what a meaningful fraction of users experience.

---

## 8. Quick Revision Summary
- `jcmd`: `Thread.print`, `GC.heap_info`, `GC.class_histogram`, `GC.heap_dump`, `JFR.start`, `VM.native_memory`, `VM.flags`.
- Thread dumps: several, seconds apart; BLOCKED/locked pairs, parked waits, deadlock section; `nid` ↔ OS thread.
- GC logs via `-Xlog:gc*`; watch pauses, live set trend, full GCs.
- Recipes: high CPU (top -H → dump/JFR), leak (heap dump → MAT), OOM-kill (MaxRAMPercentage, NMT), pool exhaustion (metrics + dumps).
- Actuator + Micrometer + Prometheus/Grafana; tracing with OpenTelemetry; low-cardinality tags; percentiles.
- JMH: warm-up, forks, Blackhole, `@State`, `@Param`, error bars; load-test systems end to end.

## 9. References
- Oracle: Java Troubleshooting Guide (jcmd, JFR, NMT)
- JDK Mission Control; async-profiler
- Spring Boot reference: Actuator; Micrometer documentation
- OpenJDK JMH samples (`jmh-samples`)
