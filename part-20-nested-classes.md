# Part 20 — Nested, Inner, Local & Anonymous Classes

> **Prerequisites:** Parts 15–19.

---

## Overview

Java lets you declare a class inside another class (or even inside a method). Nested classes group helpers with the only class that uses them, can access the enclosing class's private members, and power common idioms: builders, iterators, comparators, event listeners and node classes in data structures. The four kinds behave very differently in memory — the difference between a **static nested class** and an **inner class** is a classic interview question and a real source of memory leaks.

## Learning Objectives
- Distinguish static nested, inner (non-static), local and anonymous classes.
- Explain the hidden reference an inner class holds to its outer instance, and when it causes leaks.
- Explain why captured local variables must be effectively final.
- Choose the right kind (or a lambda) for a given situation.

---

## 1. The Four Kinds at a Glance

| Kind | Declared | Needs an outer instance? | Can access outer instance members? | Typical use |
|---|---|---|---|---|
| **Static nested class** | `static class X` inside a class | No | No (only static members, or through a reference) | Builders, `Node` classes, DTO groupings, helpers |
| **Inner class** | `class X` inside a class (non-static) | **Yes** | **Yes**, directly (via hidden `Outer.this`) | Iterators/views that operate on the outer object |
| **Local class** | `class X` inside a method | If declared in an instance method | Yes; plus effectively-final locals | Rare; one-off helper with a name |
| **Anonymous class** | `new Type() { ... }` expression | If created in an instance method | Yes; plus effectively-final locals | One-off implementations (mostly replaced by lambdas) |

Nested **interfaces, enums and records** are implicitly `static`.

> **See the two main kinds side by side.** The examples in the next sections use generics, interfaces and collections, which come later. Here is the core difference with plain classes only:
>
> ```java
> public class School {
>     private final String name;
>     private int studentsEnrolled = 0;
>
>     public School(String name) { this.name = name; }
>
>     static class Address {                  // static nested: no School object needed
>         final String city;
>         Address(String city) { this.city = city; }
>     }
>
>     class Classroom {                       // inner: each Classroom belongs to one School
>         final String room;
>         Classroom(String room) { this.room = room; }
>         void enroll() {
>             studentsEnrolled++;             // uses the OUTER object's field directly
>             System.out.println(room + " at " + name + ": " + studentsEnrolled + " enrolled");
>         }
>     }
>
>     public static void main(String[] args) {
>         School.Address addr = new School.Address("Hyderabad");
>         System.out.println(addr.city);
>
>         School gcet = new School("GCET");
>         School.Classroom c1 = gcet.new Classroom("Lab 1");   // note: outer.new
>         School.Classroom c2 = gcet.new Classroom("Lab 2");
>         c1.enroll();
>         c2.enroll();
>     }
> }
> ```
>
> ```text
> Hyderabad
> Lab 1 at GCET: 1 enrolled
> Lab 2 at GCET: 2 enrolled
> ```
>
> Both classrooms update the **same** school's counter, because each one holds a hidden reference to `gcet`. Compiling produces `School.class`, `School$Address.class` and `School$Classroom.class`: nested classes are still separate classes for the JVM.


---

## 2. Static Nested Classes

A static nested class is a normal class that happens to live in another class's namespace. It has no link to an instance of the outer class.

> **Not taught yet.** `<T>` in `LinkedStack<T>` is a **type parameter** (generics, Part 25). Read it as "a stack of some type T, chosen by whoever uses it", as in `LinkedStack<String>`. `Duration` in the builder is a length of time (Part 61). Focus on the structure: one `static class` inside another.


```java
public class LinkedStack<T> {
    private Node<T> head;
    private int size;

    private static class Node<T> {          // static: a Node doesn't need a LinkedStack instance
        final T value;
        Node<T> next;
        Node(T value, Node<T> next) { this.value = value; this.next = next; }
    }

    public void push(T v) { head = new Node<>(v, head); size++; }
    public T pop() {
        if (head == null) throw new java.util.NoSuchElementException();
        T v = head.value;
        head = head.next;
        size--;
        return v;
    }
}
```

* Created without an outer instance: `new Outer.Nested()` (if accessible).
* Can access the outer class's **private static** members; can access private *instance* members only through an explicit reference.
* Compiled to its own class file: `LinkedStack$Node.class`.

**The Builder pattern** is the most famous use:
```java
public final class HttpRequest {
    private final String url; private final String method; private final Duration timeout;

    private HttpRequest(Builder b) { url = b.url; method = b.method; timeout = b.timeout; }
    public static Builder builder(String url) { return new Builder(url); }

    public static final class Builder {
        private final String url;
        private String method = "GET";
        private Duration timeout = Duration.ofSeconds(10);
        private Builder(String url) { this.url = url; }
        public Builder method(String m) { this.method = m; return this; }
        public Builder timeout(Duration t) { this.timeout = t; return this; }
        public HttpRequest build() { return new HttpRequest(this); }
    }
}
HttpRequest r = HttpRequest.builder("https://api.example.com").method("POST").build();
```
The builder can call the outer class's **private** constructor because they share the same top-level class.

---

## 3. Inner Classes (Non-Static)

An inner class instance is always tied to an instance of the outer class and can use its fields directly.

> **Not taught yet.** `implements Iterable<String>` and `Iterator` let a class work with the for-each loop. Interfaces are Part 22, and iterators are Part 34. The point here is that `SongIterator` reads `songs`, a field of the *outer* `Playlist`, without any reference written in the code.


```java
public class Playlist implements Iterable<String> {
    private final String[] songs = {"A", "B", "C"};

    @Override
    public java.util.Iterator<String> iterator() {
        return new SongIterator();                 // implicitly: this.new SongIterator()
    }

    private class SongIterator implements java.util.Iterator<String> {   // inner class
        private int index = 0;
        public boolean hasNext() { return index < songs.length; }        // reads the OUTER object's field
        public String next() { return songs[index++]; }
    }
}
```

* Creating one from outside requires an outer object: `Playlist p = new Playlist(); Playlist.SongIterator it = p.new SongIterator();` (if accessible).
* Inside the inner class, `this` is the inner object and `Playlist.this` is the outer object.
* **How it works:** the compiler adds a hidden `final` field (e.g., `this$0`) holding the outer instance and passes the outer instance to the inner constructor.

### The memory-leak trap
Because every inner-class object holds a strong reference to its outer object, **the outer object can't be garbage-collected while any inner object is alive**. (Since JDK 18, `javac` can omit the hidden field when the inner class never refers to the outer instance — but don't rely on it: inner classes that do use the outer object, and code compiled by older compilers, keep the reference.) If you hand an inner object to something long-lived — a cache, a static registry, a background thread, a listener list — the entire outer object (and everything it references) stays in memory.

**Rule:** make a nested class `static` unless it genuinely needs the outer instance. (Effective Java Item 24.) Most IDEs and static analyzers flag this.

---

## 4. Local Classes and Captured Variables

```java
public List<String> longWords(List<String> words, int minLength) {
    class LengthFilter {                              // local class
        boolean accept(String w) { return w.length() >= minLength; }   // captures minLength
    }
    LengthFilter f = new LengthFilter();
    List<String> out = new ArrayList<>();
    for (String w : words) if (f.accept(w)) out.add(w);
    return out;
}
```

A local or anonymous class (and a lambda, Part 32) may read local variables and parameters of the enclosing method only if they are **final or effectively final** (never reassigned).

**Why?** The object may outlive the method call — it can be returned or handed to another thread — while the local variable disappears when the frame is popped. So the compiler copies the variable's *value* into a hidden field of the object at creation time. If the variable could still change afterwards, the copy and the original would disagree; Java forbids this instead of silently surprising you.

Workaround when you need mutable shared state: capture a mutable object (`AtomicInteger`, a one-element array, a field) rather than reassigning a local.

> **The exact error.**
>
> ```java
> int count = 0;
> Runnable r = new Runnable() {
>     public void run() { System.out.println(count); }
> };
> count++;                       // count is no longer "effectively final"
> ```
>
> ```text
> error: local variables referenced from an inner class must be final or effectively final
> ```
>
> Note that the error points at the line *inside* the anonymous class, not at the `count++` that caused it. If you see this message, look for a later assignment to the variable.


---

## 5. Anonymous Classes

An anonymous class declares and instantiates a class in one expression, implementing an interface or extending a class:

```java
Comparator<String> byLength = new Comparator<String>() {
    @Override
    public int compare(String a, String b) { return Integer.compare(a.length(), b.length()); }
};

Thread t = new Thread(new Runnable() {
    @Override public void run() { System.out.println("running"); }
});
```

* Compiled to `Outer$1.class`, `Outer$2.class`, ….
* Can't have a constructor (it has no name), but can have instance initializer blocks and fields; can pass arguments to a superclass constructor: `new Base(42) { ... }`.
* Can implement only **one** interface or extend one class.

### Anonymous class vs lambda
For **functional interfaces** (one abstract method), a lambda is shorter and preferred: `Comparator<String> byLength = (a, b) -> Integer.compare(a.length(), b.length());`. Differences that interviewers probe (Part 32):

| | Anonymous class | Lambda |
|---|---|---|
| `this` refers to | the anonymous object | the enclosing instance |
| Can have state/fields | yes | no |
| Can implement interfaces with several abstract methods / extend classes | yes | no |
| Class file | one per anonymous class | none on disk (generated at runtime via `invokedynamic`) |
| Holds the outer instance | if created in an instance context (JDK 18+ `javac` may drop it when unused) | only if the body uses `this`/instance members |

---

## 6. Access Between Nested and Outer Classes

Nested classes and their outer class can access each other's **private** members — they are all part of the same top-level class. Before Java 11, the compiler generated synthetic accessor methods (`access$000`) to allow this; since Java 11 (**nest-based access control**, JEP 181) the JVM understands "nestmates" directly, so no accessors are generated and reflection behaves consistently.

---

## 7. Interview Notes (Q&A)

**Q1: Static nested class vs inner class?** A static nested class has no link to an outer instance and can't access instance members directly. An inner class requires an outer instance, holds a hidden reference to it (`Outer.this`), and can access all of its members.

**Q2: Why can an inner class cause a memory leak?** Its hidden reference keeps the outer object reachable. Storing an inner-class instance somewhere long-lived retains the whole outer object.

**Q3: Why must captured local variables be effectively final?** The local class/lambda copies their values when it's created and may run after the method returns. Allowing reassignment would make the copy and the variable diverge, so the language forbids it.

**Q4: Can you instantiate an abstract class?** Not directly, but you can instantiate an anonymous subclass: `new AbstractTask() { void run() { … } }`.

**Q5: How do you create an inner class instance from outside the outer class?** `Outer o = new Outer(); Outer.Inner i = o.new Inner();`

**Q6: Lambda or anonymous class — what does `this` mean in each?** In an anonymous class, `this` is the anonymous object; in a lambda, `this` is the enclosing class's instance.

**Q7: Why is a `Node` class in a linked list usually `private static`?** Nodes don't need access to the list instance, and `static` avoids an extra hidden reference per node (less memory) and accidental retention.

---

## 8. Best Practices
1. Default to `private static` nested classes; use inner classes only when you need the outer instance (iterators, views).
2. Prefer lambdas over anonymous classes for functional interfaces.
3. Don't let inner or anonymous objects escape into long-lived structures unless you intend to keep the outer object alive.
4. Use the static nested Builder pattern for classes with many optional parameters.

## 9. Quick Revision Summary
- Static nested: no outer instance, namespace grouping (`Outer.Nested`).
- Inner: tied to an outer instance (`outer.new Inner()`), hidden `Outer.this` → possible leaks.
- Local/anonymous: declared in a method; capture only effectively final locals.
- Anonymous classes vs lambdas: different `this`, lambdas only for functional interfaces.
- Nested types can access each other's private members (nestmates, Java 11+).

## 10. References
- JLS §8.1.3 (Inner classes and enclosing instances), §15.9.5 (Anonymous class declarations)
- JEP 181: Nest-Based Access Control
- *Effective Java*, Item 24: Favor static member classes over nonstatic
