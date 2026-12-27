# Part 19 — Inheritance & Polymorphism

> **Prerequisites:** Parts 14–18.

---

## Overview

Inheritance lets a class (*subclass*) build on another class (*superclass*), reusing its fields and methods and **overriding** behaviour. Polymorphism lets code written against the superclass work with any subclass, with the JVM choosing the right method at runtime. Together they are the most interview-tested part of Java OOP: overriding rules, `super`, dynamic dispatch, casting, static/field "hiding", abstract classes, and the classic "what does this print?" puzzles.

## Learning Objectives
1. Write subclasses with `extends` and call superclass constructors and methods with `super`.
2. State the complete rules for a legal override, and use `@Override`.
3. Explain dynamic dispatch, and why fields, static methods and private methods are **not** polymorphic.
4. Upcast and downcast safely (`instanceof`, pattern matching) and explain `ClassCastException`.
5. Use abstract classes and `final`, and decide when inheritance is the wrong tool.

---

## 1. `extends`: Building on a Superclass

```java
public class Account {
    protected final String id;
    protected long balance;

    public Account(String id) { this.id = id; }

    public void deposit(long amount) { balance += amount; }
    public long monthlyFee() { return 500; }
    public String describe() { return "Account " + id; }
}

public class SavingsAccount extends Account {
    private final double rate;

    public SavingsAccount(String id, double rate) {
        super(id);                      // call the superclass constructor
        this.rate = rate;
    }

    @Override
    public long monthlyFee() { return 0; }            // override: different behaviour

    @Override
    public String describe() {
        return super.describe() + " (savings, " + rate + "%)";   // reuse the parent's version
    }

    public void addInterest() { balance += (long) (balance * rate / 100); }  // new behaviour
}
```

What a subclass gets:
* It **inherits** all accessible members: `public` and `protected` ones, and package-private ones if it's in the same package. `private` members exist inside the object (the superclass's code uses them) but the subclass cannot access them by name.
* It does **not** inherit constructors. Every constructor must call a superclass constructor — explicitly with `super(...)`, or implicitly `super()` (Part 16).
* Every class has exactly one direct superclass. If you write none, it is `java.lang.Object`. (Multiple inheritance of *types* is done with interfaces — Part 22.)

**IS-A test:** inheritance models "a `SavingsAccount` *is an* `Account`". If the sentence sounds wrong (*a `Stack` is a `Vector`?*), use composition instead (Section 9).

> **Try it yourself.** Put both classes in files (or as `static class` members of one test class, Part 20), then run:
>
> ```java
> Account[] accounts = { new Account("A-1"), new SavingsAccount("S-1", 3.5) };
> for (Account acc : accounts) {
>     acc.deposit(10_000);
>     System.out.println(acc.describe() + " | fee " + acc.monthlyFee());
> }
> SavingsAccount s = (SavingsAccount) accounts[1];   // we know this one is savings
> s.addInterest();
> System.out.println(s.balance);
> ```
>
> ```text
> Account A-1 | fee 500
> Account S-1 (savings, 3.5%) | fee 0
> 10350
> ```
>
> One loop and one call to `describe()`, but each object answers in its own way. `deposit` was written once in `Account` and inherited. `10350` is 10000 plus 3.5% interest.


---

## 2. Overriding: The Rules

An instance method in a subclass **overrides** a superclass method if it has the same name and the same parameter types (after generics erasure). For the override to be legal:

| Rule | Detail |
|---|---|
| Same signature | Same name and parameter types. A different parameter list is an **overload**, not an override. |
| Return type | Same, or a **subtype** for reference types (*covariant return*). Primitives must match exactly. |
| Access | Same or **wider** (`protected` → `public` OK; `public` → `protected` not allowed). |
| Checked exceptions | May throw fewer, narrower, or no checked exceptions — never new or broader ones (Part 24). Unchecked exceptions are unrestricted. |
| Not `final` | A `final` method cannot be overridden. |
| Not `static` | A static method can't override an instance method (and vice versa is a compile error); static methods are *hidden*, not overridden (Section 5). |
| Not `private` | Private methods aren't inherited, so a same-named method in the subclass is a new, unrelated method. |

```java
class Animal {
    protected Animal create() throws java.io.IOException { return new Animal(); }
}
class Dog extends Animal {
    @Override
    public Dog create() { return new Dog(); }   // wider access, covariant return, fewer exceptions — all legal
}
```

### Always use `@Override`
`@Override` asks the compiler to verify that you really are overriding something. Without it, a typo creates a silent overload:
```java
class Money {
    // BUG: equals(Money) OVERLOADS equals(Object); HashSet and most libraries call equals(Object)
    public boolean equals(Money other) { return true; }
    // @Override public boolean equals(Money other)  → compile error, bug caught
}
```

> **The errors `@Override` gives you.**
>
> ```text
> @Override public void sav() {}     // typo for save()
>   -> error: method does not override or implement a method from a supertype
>
> @Override void m() {}              // Base declares public void m()
>   -> error: m() in Sub cannot override m() in Base
>        (attempting to assign weaker access privileges; was public)
> ```
>
> The second error is the "access may not be reduced" rule from the table, enforced for you.


### Covariant returns and bridge methods
When a subclass narrows the return type, `javac` generates a hidden **bridge method** in the subclass with the original return type (`Animal create()`) that calls the new one, so old callers still link correctly. You see these as `isBridge()` methods in reflection (Part 25 shows bridges for generics too).

---

## 3. Polymorphism and Dynamic Dispatch

```java
Account a = new SavingsAccount("S-1", 3.5);   // reference type: Account; object type: SavingsAccount
System.out.println(a.monthlyFee());          // 0 — SavingsAccount's override runs
System.out.println(a.describe());            // "Account S-1 (savings, 3.5%)"
// a.addInterest();                          // COMPILE ERROR: Account has no addInterest()
```

Two different types are involved:
* The **declared (static) type** of the variable — `Account` — determines **which methods you may call** (checked at compile time).
* The **runtime type** of the object — `SavingsAccount` — determines **which implementation runs** for an overridden instance method (chosen at run time).

This is **dynamic dispatch** (late binding). The compiler emits `invokevirtual Account.monthlyFee()`; at runtime the JVM looks at the actual object's class and runs the most specific override. HotSpot implements this with a per-class method table (*vtable*) and, when a call site only ever sees one or two classes, the JIT inlines the target directly (Part 1).

Why it matters: code written against `Account` keeps working when new account types are added — the core of extensible designs and of Spring's "program to an interface".

### Overloading is resolved at compile time; overriding at run time
```java
class Printer {
    void print(Object o) { System.out.println("Object"); }
    void print(String s) { System.out.println("String"); }
}
Object o = "hello";
new Printer().print(o);   // "Object" — overload chosen by the DECLARED type (Object) at compile time
```
Combine the two and you get a classic puzzle:
```java
class A { void show(Object o) { System.out.println("A.Object"); } }
class B extends A {
    @Override void show(Object o) { System.out.println("B.Object"); }
    void show(String s) { System.out.println("B.String"); }   // overload, only in B
}
A ref = new B();
ref.show("x");   // "B.Object" — compiler sees only A.show(Object) for type A; at run time B's override runs
```

---

## 4. `super`

* `super(...)` — call a superclass constructor (Part 16).
* `super.method(...)` — call the superclass's version of an overridden method, typically to extend rather than replace it (as in `describe()` above).
* `super.field` — access a hidden superclass field (rarely needed; see Section 5).

`super` is not a reference you can store or pass; and `super.super.x()` does not exist — you can only reach the immediate superclass's implementation.

---

## 5. What Is *Not* Polymorphic: Fields, Static Methods, Private Methods

### Fields are hidden, not overridden
```java
class Parent { String name = "parent"; String getName() { return name; } }
class Child extends Parent { String name = "child"; @Override String getName() { return name; } }

Parent p = new Child();
System.out.println(p.name);       // "parent" — field access uses the DECLARED type
System.out.println(p.getName());  // "child"  — method call uses the RUNTIME type
```
The `Child` object actually contains **two** `name` fields. Declaring a field with the same name as a superclass field is legal but confusing — avoid it.

### Static methods are hidden
```java
class Parent { static String type() { return "Parent"; } }
class Child extends Parent { static String type() { return "Child"; } }

Parent p = new Child();
System.out.println(p.type());     // "Parent" — static calls are bound at compile time to the declared type
System.out.println(Child.type()); // "Child"
```
`@Override` on a static method is a compile error. Call static methods through the class name to avoid this confusion.

### Private methods aren't overridden
```java
class Parent {
    private void secret() { System.out.println("Parent.secret"); }
    void run() { secret(); }                 // always calls Parent.secret
}
class Child extends Parent {
    private void secret() { System.out.println("Child.secret"); }   // unrelated method
}
new Child().run();   // "Parent.secret"
```

| Member | Chosen by | Polymorphic? |
|---|---|---|
| Instance method (non-private, non-final) | runtime type | **Yes** |
| Field | declared type | No (hiding) |
| Static method | declared type | No (hiding) |
| Private method | the class that declares the calling code | No |
| Overloaded variant | declared argument types, at compile time | No |

---

## 6. Upcasting, Downcasting and `instanceof`

* **Upcasting** (subclass → superclass) is implicit and always safe: `Account a = new SavingsAccount(...)`.
* **Downcasting** (superclass → subclass) needs an explicit cast and is checked at run time. If the object isn't really of that type, the JVM throws **`ClassCastException`**.

```java
Account a = new Account("A-1");
SavingsAccount s = (SavingsAccount) a;      // compiles, but throws ClassCastException at run time

if (a instanceof SavingsAccount sa) {       // test + cast in one step (pattern matching, Java 16+)
    sa.addInterest();
}
```
* `x instanceof T` is `false` when `x` is `null` (never throws).
* The compiler rejects casts that can never succeed, e.g. between two unrelated classes (`(String) someInteger`). Casts to an interface are usually allowed, because a subclass might implement it.
* Frequent downcasting is a design smell: it often means the behaviour belongs in an overridden method. Exceptions: `equals(Object)` implementations, and processing data you don't own (where sealed types + pattern matching are the modern tool, Parts 29–30).

> **What a bad downcast looks like.**
>
> ```text
> Exception in thread "main" java.lang.ClassCastException:
>   class Account cannot be cast to class SavingsAccount
> ```
>
> (The real message also names the class loader, which you can ignore.) The cast compiled because an `Account` variable *might* hold a `SavingsAccount`. At run time it didn't, so the JVM refused the cast.


---

## 7. Abstract Classes

An **abstract class** can't be instantiated; it exists to be extended. It may declare **abstract methods** (no body) that concrete subclasses must implement, alongside ordinary fields, constructors and concrete methods.

```java
public abstract class Report {
    private final String title;
    protected Report(String title) { this.title = title; }

    // Template method: fixed algorithm, customizable steps
    public final String render() {
        return header() + "\n" + body() + "\n" + footer();
    }
    protected String header() { return "== " + title + " =="; }
    protected abstract String body();             // subclasses MUST implement
    protected String footer() { return "-- end --"; }
}

public class SalesReport extends Report {
    public SalesReport() { super("Sales"); }
    @Override protected String body() { return "Total: 42"; }
}
```

> **Try it yourself.** `System.out.println(new SalesReport().render());` prints:
>
> ```text
> == Sales ==
> Total: 42
> -- end --
> ```
>
> `new Report("x")` doesn't compile: `error: Report is abstract; cannot be instantiated`.


Rules:
* A class with any abstract method must itself be declared `abstract`.
* A subclass must implement all inherited abstract methods or be declared `abstract` too.
* An abstract class may have **no** abstract methods (just to prevent instantiation).
* It can have constructors (called via `super(...)` by subclasses), state, and any access levels.
* `abstract` cannot be combined with `final`, `private` or `static` on a method.
* You can instantiate an *anonymous subclass*: `new Report("Ad hoc") { protected String body() { return "..."; } }`.

The `render()` method above is the **Template Method** pattern: the abstract class fixes the algorithm's skeleton and lets subclasses fill in steps. Many framework base classes work this way. Interfaces vs abstract classes is discussed in Part 22.

---

## 8. `final` and Inheritance

* A `final` **class** can't be extended (`String`, `Integer`, records). Use it for value types and classes not designed for extension.
* A `final` **method** can't be overridden — useful for template methods like `render()` and for methods called from constructors.
* Effective Java's rule: **design and document for inheritance, or else prohibit it.** Subclasses depend on implementation details of their superclass (the *fragile base class* problem), so open classes are a long-term commitment.

---

## 9. Composition over Inheritance

Inheritance couples the subclass to the superclass's implementation. The classic example:

```java
// Count how many elements were ever added to a set
public class CountingSet<E> extends HashSet<E> {
    private int addCount = 0;
    @Override public boolean add(E e) { addCount++; return super.add(e); }
    @Override public boolean addAll(Collection<? extends E> c) { addCount += c.size(); return super.addAll(c); }
    public int getAddCount() { return addCount; }
}
CountingSet<String> s = new CountingSet<>();
s.addAll(List.of("a", "b", "c"));
System.out.println(s.getAddCount());   // 6, not 3 — HashSet.addAll calls add() internally, counting twice
```

The subclass broke because it relied on an undocumented detail of `HashSet`. **Composition** — holding the object and delegating — avoids this:
```java
public class CountingSet<E> {
    private final Set<E> delegate = new HashSet<>();
    private int addCount = 0;
    public boolean add(E e) { addCount++; return delegate.add(e); }
    public boolean addAll(Collection<? extends E> c) { addCount += c.size(); return delegate.addAll(c); }
    public int getAddCount() { return addCount; }
}
```
Use inheritance for genuine IS-A relationships within code you control (or classes explicitly designed for extension); use composition to reuse behaviour.

---

## 10. Liskov Substitution Principle (LSP)

A subclass should be usable anywhere its superclass is expected **without breaking the caller's expectations**: it shouldn't strengthen preconditions, weaken postconditions, or throw where the parent promised success. The textbook violation is `Square extends Rectangle`: code that sets width and height independently on a `Rectangle` breaks when handed a `Square` that forces them equal. Java's override rules (no narrower access, no broader checked exceptions, covariant returns) are the compiler-enforced part of LSP; the behavioural part is your responsibility.

---

## 11. Interview Notes (Q&A)

**Q1: Overloading vs overriding?**
Overloading: same name, different parameter lists, usually in the same class; chosen at **compile time** from the declared argument types. Overriding: subclass replaces a superclass instance method with the same signature; chosen at **run time** from the object's actual class.

**Q2: List the rules for a valid override.** Same name and parameters; same or covariant return type; same or wider access; no new/broader checked exceptions; the superclass method must not be `final`, `static` or `private`.

**Q3: What prints?**
```java
class P { int x = 10; int get() { return x; } }
class C extends P { int x = 20; @Override int get() { return x; } }
P obj = new C();
System.out.println(obj.x + " " + obj.get());
```
`10 20` — fields resolve by declared type, methods by runtime type.

**Q4: Can you override a static method? A private method? A final method?** No, no, no. Static methods are hidden (binding by declared type); private methods aren't inherited; final methods can't be overridden.

**Q5: Can a constructor be overridden or inherited?** Neither. Each class declares its own constructors, which must call a superclass constructor.

**Q6: Why doesn't Java support multiple inheritance of classes?** To avoid ambiguity when two parents provide the same state or method implementation (the diamond problem) and the complexity it brings. Java allows multiple inheritance of type through interfaces, with explicit rules for conflicting default methods (Part 22).

**Q7: What is dynamic dispatch and how does the JVM implement it?** Selecting an overridden method's implementation from the receiver's runtime class. HotSpot uses virtual method tables and inline caches; the JIT inlines monomorphic/bimorphic call sites.

**Q8: When do you get `ClassCastException`?** When a downcast is applied to an object whose runtime class is not the target type (or a subtype). Guard with `instanceof` or pattern matching.

**Q9: What does this print?**
```java
class Base { Base() { hello(); } void hello() { System.out.println("Base"); } }
class Sub extends Base { String s = "Sub"; @Override void hello() { System.out.println(s); } }
new Sub();
```
`null` — the overridden `hello()` runs during `Base`'s constructor, before `Sub`'s field initializer.

**Q10: Abstract class vs interface?** Abstract classes can hold instance state and constructors and give single inheritance; interfaces define capabilities a class can combine (multiple), can't hold instance state, and since Java 8 can carry default/static methods. Prefer interfaces for types, abstract classes for shared implementation in a closed hierarchy (Part 22).

**Q11: Why prefer composition over inheritance?** Inheritance exposes subclasses to the superclass's implementation details and fixes the relationship at compile time; composition depends only on the public API and can be changed or decorated freely.

---

## 12. Best Practices

1. Use `@Override` on every override.
2. Keep hierarchies shallow; prefer composition for reuse.
3. Make classes `final` unless designed for extension; make template methods `final`.
4. Never call overridable methods from constructors.
5. Don't redeclare superclass fields or rely on static method "overriding".
6. Avoid downcasts in business logic; push behaviour into overridden methods or use sealed types + pattern matching.
7. Honour the superclass's contract (Liskov).

---

## 13. Backend Perspective

* **Spring and polymorphism:** you inject an interface (`PaymentGateway`) and Spring supplies an implementation; the *calls* are dynamically dispatched — and often go first to a Spring proxy subclass that adds transactions or caching (Part 66). That is why `final` classes/methods can't be proxied with CGLIB.
* **JPA inheritance:** `@MappedSuperclass` shares mapped fields (e.g., `createdAt`, `updatedAt`) among entities without a table of its own; `@Inheritance` strategies (`SINGLE_TABLE`, `JOINED`, `TABLE_PER_CLASS`) map class hierarchies to tables, each with query-performance trade-offs.
* **Exception hierarchies** are the most common inheritance you'll design: `OrderNotFoundException extends NotFoundException extends DomainException`, letting handlers catch at the right level (Parts 24 and 68).

---

## 14. Quick Revision Summary

- `extends` = single class inheritance; `Object` is the root; constructors aren't inherited.
- Override rules: same signature, covariant return, ≥ access, ≤ checked exceptions, not final/static/private; use `@Override`.
- Declared type decides *what you can call*; runtime type decides *which override runs*.
- Fields, static methods and private methods are not polymorphic.
- Overload resolution is compile-time; override dispatch is run-time.
- Downcast with `instanceof`/pattern matching; bad casts → `ClassCastException`.
- Abstract classes: can't instantiate, may hold state and constructors; template method pattern.
- `final` prevents extension/overriding; prefer composition for reuse; respect Liskov.

## 15. References
- JLS §8.4.8 (Inheritance, overriding and hiding), §15.12.4 (Runtime method invocation)
- *Effective Java*, Items 18 (Favor composition over inheritance), 19 (Design for inheritance or prohibit it)
- Liskov, B. & Wing, J. — *A Behavioral Notion of Subtyping* (1994)
