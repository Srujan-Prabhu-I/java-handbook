# Java Handbook

Core Java from zero to interview level. 69 parts and 3 appendices, based on Java 21, with changes up to Java 25 pointed out.

Put together with the help of AI tools, as my own study material.

## How to Use This Handbook

- **Read in order the first time.** Each chapter lists its prerequisites; later chapters build on earlier ones.
- **Every chapter has the same shape:** overview → learning objectives → concepts with runnable examples → backend/Spring perspective → interview Q&A → quick revision summary → references.
- **Every topic goes in three layers: use it → understand it → under the hood.** First a short program you can run, then the exact rules and traps, then what the compiler and JVM actually do. On a first read, the *use it* layer is enough to move on; come back for the deeper layers later.
- **Callouts:** *Try it yourself* / *Run it yourself* boxes contain complete programs whose output was checked on JDK 25. *Not taught yet* boxes tell you which part explains something used early, so you can keep reading without getting stuck.
- **Revising before interviews?** Read the *Interview Notes* and *Quick Revision Summary* sections only.
- **DSA track:** Parts 1–13, 17, 25, 32–45 (with Part 45 as the hands-on toolkit), plus Part 47 for stream-based questions.
- **Spring Boot track:** everything, with special attention to Parts 18, 19, 22–24, 27–28, 31, 46–47, 48–59, 61–69 and Appendices A–C.
- **Interview revision:** add Appendix B (version features) and Appendix A (SOLID & patterns) to the per-chapter *Interview Notes*.

## Contents

### Part I — Foundations
| Part | Topic |
|------|-------|
| [Part 1](part-01-how-java-works.md) | How Java Works — JDK, JRE, JVM, Bytecode, Class Loading & JIT |
| [Part 2](part-02-program-structure.md) | Program Structure — Source Files, Packages, Imports & `main` |
| [Part 3](part-03-primitive-types.md) | Primitive Types, Variables, Casting & Overflow |
| [Part 4](part-04-operators.md) | Operators — Arithmetic, Relational, Logical, Bitwise & Shift |
| [Part 5](part-05-control-flow.md) | Control Flow — Conditionals, Switch, Loops (+ Exceptions Primer) |
| [Part 6](part-06-methods.md) | Methods — Overloading, Pass-by-Value, Varargs & Recursion |
| [Part 7](part-07-arrays.md) | Arrays — Memory Layout, Utilities & DSA Patterns |
| [Part 8](part-08-strings.md) | Strings, `StringBuilder` & Text Blocks |
| [Part 9](part-09-string-pool.md) | The String Pool, Interning, Compact Strings & Hashing |
| [Part 10](part-10-floating-point.md) | Floating Point — IEEE 754 in Practice |
| [Part 11](part-11-bigdecimal.md) | `BigDecimal` & Exact Decimal Arithmetic (Money) |
| [Part 12](part-12-regex.md) | Regular Expressions |
| [Part 13](part-13-console-io.md) | Console I/O & Fast Input for Competitive Programming |

### Part II — Object-Oriented Java
| Part | Topic |
|------|-------|
| [Part 14](part-14-oop-concepts.md) | OOP Concepts — The Four Pillars |
| [Part 15](part-15-classes-objects.md) | Classes & Objects — References, `this`, `static` |
| [Part 16](part-16-constructors.md) | Constructors & Initialization Order |
| [Part 17](part-17-wrapper-classes.md) | Wrapper Classes, Autoboxing & Their Traps |
| [Part 18](part-18-access-modifiers.md) | Access Modifiers, Encapsulation & Modules (JPMS) |
| [Part 19](part-19-inheritance-polymorphism.md) | Inheritance, Polymorphism, Abstract Classes & Composition |
| [Part 20](part-20-nested-classes.md) | Nested, Inner, Local & Anonymous Classes |
| [Part 21](part-21-object-class.md) | The `Object` Class — `equals`, `hashCode`, `toString`, `clone` |
| [Part 22](part-22-interfaces.md) | Interfaces — Default, Static & Private Methods |
| [Part 23](part-23-exceptions-fundamentals.md) | Exceptions I — Hierarchy, try/catch/finally, try-with-resources |
| [Part 24](part-24-exceptions-design.md) | Exceptions II — `throw`/`throws`, Custom Exceptions & Best Practices |
| [Part 25](part-25-generics.md) | Generics — Bounds, Wildcards, PECS & Erasure |
| [Part 26](part-26-enums-pojos-final.md) | Enums, POJOs, JavaBeans & `final` |
| [Part 27](part-27-immutability-singleton.md) | Immutable Classes & the Singleton Pattern |
| [Part 28](part-28-records-value-objects.md) | Records & Value Objects ("Parse, Don't Validate") |
| [Part 29](part-29-sealed-classes.md) | Sealed Classes & Interfaces |
| [Part 30](part-30-pattern-matching.md) | Pattern Matching & Result Types |
| [Part 31](part-31-memory-gc.md) | JVM Memory, Garbage Collection & Reference Types |
| [Part 32](part-32-lambdas-functional-interfaces.md) | Lambdas, Functional Interfaces & Method References |

### Part III — Collections & DSA
| Part | Topic |
|------|-------|
| [Part 33](part-33-collections-overview.md) | Collections Framework — Overview & Choosing a Collection |
| [Part 34](part-34-iterable-iterator.md) | `Iterable` & `Iterator` |
| [Part 35](part-35-arraylist.md) | `ArrayList` (and the Legacy `Vector`) |
| [Part 36](part-36-linkedlist.md) | `LinkedList` & Linked-List DSA Patterns |
| [Part 37](part-37-comparable-comparator.md) | `Comparable` & `Comparator` |
| [Part 38](part-38-queue-deque-priorityqueue.md) | `Queue`, `Deque`, `ArrayDeque`, `PriorityQueue` (and `Stack`) |
| [Part 39](part-39-map-interface.md) | The `Map` Interface |
| [Part 40](part-40-hashmap-internals.md) | `HashMap` Internals |
| [Part 41](part-41-hashset-linkedhashset.md) | `HashSet` & `LinkedHashSet` |
| [Part 42](part-42-linkedhashmap-lru.md) | `LinkedHashMap` & Building an LRU Cache |
| [Part 43](part-43-treemap-treeset.md) | `TreeMap` & `TreeSet` |
| [Part 44](part-44-specialized-maps.md) | `EnumMap`, `IdentityHashMap`, `WeakHashMap` |
| [Part 45](part-45-java-for-dsa.md) | **Java for DSA — Toolkit, Templates & Pitfalls** |

### Part IV — Functional Data Processing
| Part | Topic |
|------|-------|
| [Part 46](part-46-optional.md) | `Optional` |
| [Part 47](part-47-streams.md) | The Streams API, Collectors & Gatherers |

### Part V — Concurrency
| Part | Topic |
|------|-------|
| [Part 48](part-48-threads.md) | Threads — Creation, Lifecycle, Interruption, Daemons |
| [Part 49](part-49-synchronized.md) | Race Conditions, `synchronized` & Deadlock |
| [Part 50](part-50-jmm-volatile.md) | The Java Memory Model & `volatile` |
| [Part 51](part-51-wait-notify.md) | `wait`, `notify` & Producer–Consumer |
| [Part 52](part-52-threadlocal-scopedvalue.md) | `ThreadLocal` & `ScopedValue` |
| [Part 53](part-53-locks-aqs.md) | `ReentrantLock`, `ReadWriteLock`, `StampedLock` & AQS |
| [Part 54](part-54-atomics-cas.md) | Atomic Variables, CAS & `LongAdder` |
| [Part 55](part-55-synchronizers.md) | `CountDownLatch`, `CyclicBarrier`, `Semaphore`, `Phaser` |
| [Part 56](part-56-executors-thread-pools.md) | Executors & Thread Pools |
| [Part 57](part-57-completablefuture.md) | `CompletableFuture` |
| [Part 58](part-58-concurrent-collections.md) | Concurrent Collections & `BlockingQueue` |
| [Part 59](part-59-virtual-threads.md) | Virtual Threads & Structured Concurrency |
| [Part 60](part-60-concurrency-interview-problems.md) | **Concurrency Interview Problems (Worked Solutions)** |

### Part VI — I/O & Everyday APIs
| Part | Topic |
|------|-------|
| [Part 61](part-61-date-time.md) | Date & Time (`java.time`) |
| [Part 62](part-62-file-io.md) | File I/O — Streams, Readers/Writers & the `Files` API |
| [Part 63](part-63-serialization.md) | Serialization — Java Serialization vs JSON (Jackson) |
| [Part 64](part-64-nio-buffers-channels-selectors.md) | NIO — Buffers, Channels, Selectors & Memory-Mapped Files |
| [Part 65](part-65-networking-http-client.md) | Networking — Sockets, HTTP & `HttpClient` |

### Part VII — Bridge to Spring Boot & Production
| Part | Topic |
|------|-------|
| [Part 66](part-66-reflection-annotations-proxies.md) | Reflection, Annotations & Dynamic Proxies (How Spring Works) |
| [Part 67](part-67-jdbc.md) | JDBC, Transactions & Connection Pooling |
| [Part 68](part-68-backend-error-handling.md) | Error Handling in Backend Services |
| [Part 69](part-69-observability-jmh.md) | JVM Observability, Troubleshooting & JMH |

### Appendices
| Appendix | Topic |
|------|-------|
| [Appendix A](appendix-a-solid-design-patterns.md) | SOLID Principles & Design Patterns in Java (with JDK/Spring examples) |
| [Appendix B](appendix-b-java-versions.md) | Java Versions at a Glance — Java 8 → 25, JDK 26/27 and Spring Boot 4 |
| [Appendix C](appendix-c-random-uuid-hashing.md) | Randomness, UUIDs, Hashing & Password Storage |

> **Not covered here (on purpose):** unit testing (JUnit 5, Mockito) and build tools (Maven/Gradle) — learn them alongside Spring Boot.

---

## Conventions

- **Java version:** Java 21+ unless noted; features from Java 22–25 are marked with their version (e.g., Stream Gatherers — Java 24; `ScopedValue` final and compact source files — Java 25). Preview APIs are labelled as such.
- **Code:** examples are complete enough to compile in context; `...` marks omitted, unrelated code.
- **Cross-references:** "(Part N §M)" points to section M of Part N.
- **Spring Boot:** examples target Spring Boot 3.x / Spring Framework 6.x; what changes in Spring Boot 4 / Framework 7 (Jackson 3, JSpecify, Java 17 baseline) is summarized in [Appendix B §4](appendix-b-java-versions.md).
- **Forward references:** when an example uses something taught later, it is marked "preview — Part N"; skim it and come back after that part.
