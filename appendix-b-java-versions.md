# Appendix B — Java Versions at a Glance (Java 8 → 25, and What Came After)

> **Prerequisites:** none — use this as a reference while reading, and for revision before interviews. Each feature points to the part that teaches it.

---

## Overview

"What's new in Java 17?", "Why did your team move to 21?", "Which Java 8 features do you use?" are common opening questions. Companies also run mixed versions — a Java 17 service next to a Java 21 one — so you need to know what is available where. This appendix lists the features that matter for backend and DSA work, release by release, and summarizes the changes after Java 25 (including Spring Boot 4) that the rest of the handbook only mentions in passing.

## Learning Objectives
1. Know the LTS releases and why companies standardize on them.
2. Name the headline features of Java 8, 11, 17, 21 and 25.
3. Know which version a feature needs before using it in a codebase.
4. Know what changed after Java 25 and in Spring Boot 4.

---

## 1. The Release Model

* Since Java 10 (2018) a feature release ships every **six months** (March and September).
* Every two years, one release is designated **LTS** (long-term support): **8, 11, 17, 21, 25**. The next LTS is **Java 29 (September 2027)**. Most companies run only LTS versions in production.
* Features often arrive first as **preview** (complete but may change; needs `--enable-preview`) or **incubator** (an experimental API in a `jdk.incubator` module), and become **final** in a later release. Don't use preview features in production code.
* "Java" here means the OpenJDK feature set; vendors (Temurin, Corretto, Oracle, Zulu) ship builds of it.

---

## 2. LTS Headlines (Interview Answers)

| Release | Headline features |
|---|---|
| **Java 8** (2014) | Lambdas, streams, `Optional`, `java.time`, default/static interface methods, `CompletableFuture`, Metaspace replaces PermGen |
| **Java 11** (2018) | `HttpClient`, `var` in lambdas, new `String` methods (`isBlank`, `strip`, `lines`, `repeat`), `Files.readString`, single-file source launch, Java EE/CORBA modules removed |
| **Java 17** (2021) | Sealed classes, records and `instanceof` patterns (from 16), text blocks (15), switch expressions (14), helpful NPEs, strong encapsulation of JDK internals, new random-generator API |
| **Java 21** (2023) | Virtual threads, pattern matching for `switch`, record patterns, sequenced collections, generational ZGC |
| **Java 25** (2025) | Compact source files and instance `main`, flexible constructor bodies, scoped values, module imports, compact object headers, stream gatherers (from 24), `synchronized` no longer pins virtual threads (from 24) |

> **Try it yourself: let javac tell you which version a feature needs.** Your JDK 25 compiler can pretend to be an older Java with `--release N`. That's a quick way to learn, and later to check, which version introduced a feature:
>
> ```text
> > javac --release 11 Point.java          (Point.java: record Point(int x, int y) { })
> error: records are not supported in -source 11
>
> > javac --release 17 Sw.java             (a switch with "case Integer i ->")
> error: patterns in switch statements are not supported in -source 17
> ```
>
> Both compile fine with `--release 21` or later. Many companies still run Java 17 or 21 in production, so when a project's build sets `--release 21` (in Maven, `<maven.compiler.release>21</maven.compiler.release>`), you'll see exactly these errors if you use a newer feature.


---

## 3. Release by Release

Only features relevant to this handbook are listed. JEP numbers let you look up details.

### Java 8 (March 2014, LTS)
* Lambdas and method references (Part 32); `java.util.function`.
* Streams API (Part 47); `Optional` (Part 46).
* Default and static interface methods (Part 22).
* `java.time` — JSR-310 (Part 61).
* `CompletableFuture` (Part 57); `StampedLock` (Part 53); `LongAdder` (Part 54); `ConcurrentHashMap` redesign (Part 58).
* `HashMap` tree bins for colliding keys (JEP 180, Part 40).
* Metaspace replaces PermGen (Part 31).
* `String.join`, `Base64`, `Arrays.parallelSort`.

### Java 9 (September 2017)
* Module system — JPMS (JEP 261, Part 18).
* `List.of`, `Set.of`, `Map.of` (JEP 269, Part 33).
* Private interface methods (Part 22); try-with-resources on effectively-final variables (Part 23).
* Compact Strings (JEP 254) and `invokedynamic` string concatenation (JEP 280) (Parts 8–9).
* G1 becomes the default GC (Part 31); unified JVM logging `-Xlog` (Part 69).
* `Stream.takeWhile/dropWhile/ofNullable`, 3-argument `iterate`; `Optional.or/ifPresentOrElse/stream`; `Collectors.filtering/flatMapping` (Parts 46–47).
* `VarHandle` (Part 54); JShell (Part 1); `Flow` (reactive-streams interfaces).
* Deserialization filters (JEP 290, Part 63); `finalize()` deprecated (Part 21).

### Java 10 (March 2018)
* `var` for local variables (JEP 286, Part 3).
* `List.copyOf` and friends; `Collectors.toUnmodifiableList`; `Optional.orElseThrow()`.
* Better container awareness (CPU and memory limits from cgroups — Part 31 §8).

### Java 11 (September 2018, LTS)
* `java.net.http.HttpClient` (JEP 321, Part 65).
* `String.isBlank/strip/lines/repeat`; `Files.readString/writeString`; `Predicate.not`; `Collection.toArray(IntFunction)` (Parts 8, 32, 62).
* `var` in lambda parameters (JEP 323); single-file source launch `java Hello.java` (JEP 330, Part 2).
* Nest-based access control (JEP 181, Part 20).
* ZGC (experimental) and Epsilon GC; Flight Recorder open-sourced (Parts 31, 69).
* Java EE and CORBA modules removed (JEP 320) — JAXB/JAX-WS became separate dependencies.

### Java 12 – 16
* **12:** `Collectors.teeing` (Part 47); `String.indent/transform`; switch expressions (preview).
* **13:** legacy `Socket` implementation replaced with `NioSocketImpl` (JEP 353) — why newer thread dumps look different (Part 69).
* **14:** switch expressions final (JEP 361, Part 5); helpful NullPointerExceptions (JEP 358, Part 23); CMS GC removed; `@Serial` (Part 63).
* **15:** text blocks final (JEP 378, Part 8); ZGC and Shenandoah production-ready; biased locking disabled (JEP 374, Part 49); hidden classes (JEP 371).
* **16:** records final (JEP 395, Part 28); `instanceof` patterns final (JEP 394, Part 30); `Stream.toList()` and `mapMulti` (Part 47); JDK internals strongly encapsulated by default (JEP 396); `jpackage`.

### Java 17 (September 2021, LTS)
* Sealed classes final (JEP 409, Part 29).
* Strong encapsulation of JDK internals — `--illegal-access` gone (JEP 403, Part 18).
* Always-strict floating point; `strictfp` redundant (JEP 306, Part 10).
* Enhanced pseudo-random number generators — `RandomGenerator` (JEP 356, Appendix C).
* Context-specific deserialization filters (JEP 415, Part 63).
* `HexFormat` (Appendix C); pattern matching for `switch` (first preview).
* Security Manager deprecated for removal (JEP 411).

### Java 18 – 20
* **18:** UTF-8 by default (JEP 400, Parts 8, 62); simple web server `jwebserver` (JEP 408); core reflection reimplemented with method handles (JEP 416, Part 66); finalization deprecated for removal (JEP 421).
* **19:** virtual threads (preview); `HashMap.newHashMap` (Part 33); `Future.state/resultNow` and `ExecutorService.close()` (Part 56); `Thread.sleep/join(Duration)` (Part 48).
* **20:** scoped values (incubator); further previews of patterns and virtual threads.

### Java 21 (September 2023, LTS)
* Virtual threads final (JEP 444, Part 59); `Thread.Builder` API (Part 48).
* Pattern matching for `switch` (JEP 441) and record patterns (JEP 440) final (Part 30).
* Sequenced collections — `getFirst`, `getLast`, `reversed()` (JEP 431, Part 33).
* Generational ZGC (JEP 439, Part 31).
* `StringBuilder.repeat`, `Math.clamp`, `String.indexOf(ch, from, to)`, `String.splitWithDelimiters`; `HttpClient` becomes `AutoCloseable`.
* Previews: string templates (later **withdrawn**, Part 8), unnamed patterns, instance `main`, structured concurrency, scoped values.

### Java 22 – 24
* **22:** unnamed variables and patterns `_` final (JEP 456, Part 30); Foreign Function & Memory API final (JEP 454, Part 64); multi-file source-code programs (JEP 458, Part 2); stream gatherers (preview).
* **23:** Markdown documentation comments (JEP 467); generational mode becomes ZGC's default (JEP 474); `sun.misc.Unsafe` memory-access methods deprecated for removal (JEP 471, Part 54); primitive types in patterns (preview, Part 30).
* **24:** stream gatherers final (JEP 485, Part 47); **virtual threads no longer pinned by `synchronized`** (JEP 491, Part 59); ahead-of-time class loading & linking for faster startup (JEP 483); compact object headers (experimental); Class-File API final (JEP 484); quantum-resistant ML-KEM and ML-DSA (JEPs 496, 497); Security Manager permanently disabled (JEP 486); non-generational ZGC removed (JEP 490).

### Java 25 (September 2025, LTS)
* Compact source files and instance `main` methods (JEP 512, Part 2).
* Flexible constructor bodies — statements and field assignments before `super(...)` (JEP 513, Part 16).
* Scoped values final (JEP 506, Part 52).
* Module import declarations — `import module java.base;` (JEP 511).
* Compact object headers as a product feature (JEP 519, Parts 7, 31).
* Key Derivation Function API (JEP 510); AOT command-line ergonomics and method profiling (JEPs 514, 515) for faster startup and warm-up; generational Shenandoah (JEP 521).
* Still preview: structured concurrency (JEP 505, redesigned API, Part 59), primitive types in patterns (JEP 507, Part 30), stable values (JEP 502).

---

## 4. After Java 25

* **JDK 26** (March 2026) and **JDK 27** (September 2026) are non-LTS feature releases; **JDK 29** (September 2027) is the next LTS. JDK 26 added, among other things, HTTP/3 support in `java.net.http.HttpClient` (JEP 517) and warnings when deep reflection mutates `final` fields (JEP 500, the first step of "make final mean final"); structured concurrency and primitive patterns continued as previews. Check the release notes of the JDK you actually run before relying on a post-25 feature.
* Upgrading LTS to LTS (17 → 21 → 25) is the norm; jumping non-LTS releases in production is uncommon.

### Spring Boot 4 / Spring Framework 7 (November 2025)
The Spring examples in this handbook target Spring Boot 3.x, which is what most production code runs today. Boot 4 is the current major version; the changes you're most likely to meet:
* **Baseline:** Java 17+ (Java 21/25 recommended), Jakarta EE 11 (Servlet 6.1).
* **Jackson 3** is the default JSON library: new Maven coordinates and packages (`tools.jackson.*`), immutable mappers built with `JsonMapper.builder()`, and unchecked exceptions (`JacksonException`); the annotations stay in `com.fasterxml.jackson.annotation`, so `@JsonProperty` & co. look the same (Part 63).
* **Null-safety:** Spring's APIs are annotated with JSpecify (`@Nullable`, `@NullMarked`) for tools like NullAway (Part 46).
* Built-in **API versioning** for MVC/WebFlux endpoints, core **resilience annotations** (`@Retryable`, `@ConcurrencyLimit`) in Spring Framework 7, and further improvements to HTTP interface clients (`@HttpExchange`, Part 65).
* Modularized auto-configuration (smaller starters); `RestTemplate` still exists but `RestClient` is the recommended synchronous client.

Everything in Parts 66–69 about proxies, transactions, error handling and observability applies unchanged in concept.

---

## 5. Interview Notes (Q&A)

**Q1: Which Java version do you use, and why LTS?** LTS releases get years of security and bug-fix updates from vendors, and libraries certify against them, so teams standardize on them (17, 21 or 25 today) and upgrade every one or two LTS cycles.

**Q2: What are the key Java 8 features?** Lambdas and functional interfaces, streams, `Optional`, `java.time`, default methods, `CompletableFuture`.

**Q3: What did Java 17 bring over 11?** Records, sealed classes, `instanceof` pattern matching, switch expressions, text blocks, helpful NPEs, strong encapsulation of JDK internals, the new random-generator API, and many GC improvements (production ZGC/Shenandoah).

**Q4: What's the headline of Java 21?** Virtual threads — scalable blocking-style concurrency — plus pattern matching for `switch`, record patterns and sequenced collections.

**Q5: What's new in Java 25?** Compact source files and instance `main`, flexible constructor bodies, scoped values, module imports, compact object headers; and since 24, stream gatherers and virtual threads that no longer pin on `synchronized`.

**Q6: What does "preview feature" mean?** A fully specified feature that may still change; it must be enabled with `--enable-preview` at compile and run time, and shouldn't be used in production code.

**Q7: What breaks most often when upgrading from Java 8?** Removed Java EE modules (JAXB etc. must be added as dependencies), strong encapsulation of JDK internals (`InaccessibleObjectException` from old libraries), and changed defaults (G1 GC, UTF-8 charset). Upgrading libraries first usually resolves them.

---

## 6. Quick Revision Summary
- Six-monthly releases; LTS = 8, 11, 17, 21, 25 (next: 29 in 2027); preview ≠ production.
- 8: lambdas/streams/Optional/java.time. 11: HttpClient, String helpers. 17: records, sealed, patterns, text blocks. 21: virtual threads, pattern switch, sequenced collections. 25: compact sources, flexible constructors, scoped values, compact headers.
- 24: gatherers, no `synchronized` pinning, AOT class loading. After 25: JDK 26/27 (HTTP/3 client), Spring Boot 4 with Jackson 3 and JSpecify.

## 7. References
- OpenJDK project pages: JDK 8 through JDK 27 (feature lists with JEP links)
- JEP index: openjdk.org/jeps
- Spring Boot 4.0 and Spring Framework 7.0 release notes
