# Part 15 — Classes & Objects: Fields, Methods, `this`, `static` and References

> **Prerequisites:** Parts 1–14 (especially Part 6 on methods and Part 14 on OOP concepts).

---

## Overview

Part 14 explained *why* object-oriented programming exists. This chapter shows *how* it works in Java: how to write a class, create objects from it, and how objects live in memory. You will learn the difference between instance and `static` members, what `this` means, what a reference variable really holds, what `null` is, and why Java is always pass-by-value. Almost every later chapter builds on this one.

## Learning Objectives
- Declare a class with fields and methods, and create objects with `new`.
- Explain the difference between a reference variable and the object it refers to.
- Use `this` correctly, and distinguish instance members from `static` members.
- Predict the behaviour of code that passes objects to methods (pass-by-value of references).
- Explain where objects, references and local variables live (heap vs stack) and when objects become garbage.

---

## 1. Declaring a Class and Creating Objects

```java
public class BankAccount {
    // Fields (instance variables): every object gets its own copy
    private String owner;
    private long balanceInCents;

    // Constructor: runs when an object is created (Part 16)
    public BankAccount(String owner) {
        this.owner = owner;
    }

    // Instance methods: operate on THIS object's fields
    public void deposit(long cents) {
        if (cents <= 0) throw new IllegalArgumentException("Deposit must be positive");
        balanceInCents += cents;
    }

    public long getBalanceInCents() {
        return balanceInCents;
    }

    public String getOwner() { return owner; }
}
```

```java
BankAccount alice = new BankAccount("Alice");   // create an object
BankAccount bob   = new BankAccount("Bob");     // another, independent object
alice.deposit(5_000);
System.out.println(alice.getBalanceInCents());  // 5000
System.out.println(bob.getBalanceInCents());    // 0 — bob has his own balance
```

* A **class** is a type: it describes fields and methods.
* An **object** (or *instance*) is created at runtime with `new ClassName(...)`. Each object has its own copy of every instance field.
* Fields that you don't initialize get default values (`0`, `false`, `null`), unlike local variables (Part 3).
* The dot operator `.` accesses a member of the object a reference points to.

> **Try it yourself: a class in its own file.** The snippet that creates `alice` and `bob` has to live inside a `main` method of *some* class. The usual layout is one public class per file (Part 2):
>
> ```text
> BankAccount.java   ← the class above
> Main.java          ← the program that uses it
> ```
>
> ```java
> public class Main {
>     public static void main(String[] args) {
>         BankAccount alice = new BankAccount("Alice");
>         BankAccount bob   = new BankAccount("Bob");
>         alice.deposit(5_000);
>         System.out.println(alice.getOwner() + ": " + alice.getBalanceInCents());
>         System.out.println(bob.getOwner() + ": " + bob.getBalanceInCents());
>         System.out.println(alice);     // no toString() yet (Part 21)
>     }
> }
> ```
>
> ```text
> > javac BankAccount.java Main.java
> > java Main
> Alice: 5000
> Bob: 0
> BankAccount@1b6d3586        (the part after @ differs on every run)
> ```
>
> Compile both files together (`javac *.java` works too), then run the class that has `main`. You don't need to say which classes `Main` uses: the JVM loads `BankAccount.class` the first time `Main` needs it (Part 1).


---

## 2. References: The Variable Is Not the Object

A variable of a class type holds a **reference** — a value that identifies an object on the heap — not the object itself.

```java
BankAccount a = new BankAccount("Alice");
BankAccount b = a;        // copies the REFERENCE: a and b now point to the same object
b.deposit(100);
System.out.println(a.getBalanceInCents());   // 100 — one object, two references
```

```
 STACK (main's frame)          HEAP
┌──────────────────┐        ┌────────────────────────────┐
│ a ───────────────┼───────►│ BankAccount                │
│ b ───────────────┼───────►│  owner → "Alice"           │
└──────────────────┘        │  balanceInCents = 100      │
                            └────────────────────────────┘
```

* `a == b` compares references: `true` only if both point to the **same** object. To compare *contents*, a class overrides `equals` (Part 21).
* Assigning a reference never copies the object. To copy, you must do it explicitly (copy constructor, `clone`, etc. — Part 21).

### `null`
`null` is the value of a reference that points to no object. Any member access through it throws `NullPointerException`:
```java
BankAccount nobody = null;
// nobody.deposit(10);        // NullPointerException
if (nobody != null) nobody.deposit(10);   // guard
```
Since Java 14, NPE messages tell you exactly which reference was null (*"Cannot invoke "BankAccount.deposit(long)" because "nobody" is null"*). Primitives can never be `null`.

> **What you'll actually see.** The variable's name appears only if the class was compiled **with debug information**. A real run on JDK 25:
>
> ```text
> > javac Main.java  &&  java Main
> ...because "<local4>" is null           ← plain javac: names of local variables are not kept
>
> > javac -g Main.java  &&  java Main
> ...because "nobody" is null             ← -g keeps them
> ```
>
> IDEs and build tools (Maven, Gradle) compile with debug information by default, so at work you'll see the real names. Either way, the line number in `at Main.main(Main.java:16)` points to the exact line.


---

## 3. Where Things Live: Stack vs Heap

| What | Where | Lifetime |
|---|---|---|
| Local variables & parameters (primitives and references) | the thread's **stack**, in the method's frame | until the method returns |
| Objects (and arrays) | the **heap** | until no longer reachable, then reclaimed by the garbage collector |
| Instance fields | inside their object, on the heap | as long as the object |
| `static` fields | one copy per class (HotSpot: in the `Class` object on the heap) | while the class is loaded (normally the whole run) |

When a method returns, its frame and local references disappear. An object that is no longer reachable from any live reference (local variables of running methods, static fields, etc.) becomes **garbage**, and the GC reclaims its memory later (Part 31). You never free memory manually in Java.

```java
void demo() {
    BankAccount temp = new BankAccount("Temp");   // object created on the heap
    temp.deposit(10);
}   // frame popped; nothing refers to the object anymore → eligible for GC
```

---

## 4. `this`

Inside an instance method or constructor, `this` is a reference to **the object the method was called on**.

Uses:
1. **Disambiguating** a field from a parameter with the same name: `this.owner = owner;`.
2. **Passing the current object** to another method: `registry.add(this);`.
3. **Returning the current object** for chaining: `return this;` (builders, fluent APIs).
4. **Calling another constructor**: `this(owner, 0);` — Part 16.

> **The bug `this` prevents.** Forget `this.` and the assignment hits the **parameter**, not the field:
>
> ```java
> public class Student {
>     private String name;
>     public Student(String name) {
>         name = name;          // parameter = parameter; the field is untouched
>     }
>     public String getName() { return name; }
> }
>
> System.out.println(new Student("Ravi").getName());   // null
> ```
>
> It compiles without complaint and prints `null`. The fix is `this.name = name;`.


```java
public BankAccount withDeposit(long cents) {
    deposit(cents);      // same as this.deposit(cents)
    return this;         // allows: account.withDeposit(10).withDeposit(20);
}
```

Under the hood, an instance method receives `this` as a hidden first argument (bytecode local variable slot 0). Static methods don't have it — so they cannot use `this`.

---

## 5. Instance Members vs `static` Members

`static` means **belongs to the class, not to any object**.

```java
public class BankAccount {
    private static int accountsCreated = 0;      // ONE copy shared by all accounts
    private static final long MAX_DEPOSIT = 1_000_000_00L;  // a constant

    private final String id;                     // one per object

    public BankAccount(String owner) {
        this.owner = owner;
        accountsCreated++;                       // update the shared counter
        this.id = "ACC-" + accountsCreated;
    }

    public static int getAccountsCreated() {     // static method: called on the class
        return accountsCreated;
    }
    // ... other members ...
}

new BankAccount("A");
new BankAccount("B");
System.out.println(BankAccount.getAccountsCreated());   // 2
```

> **Read the example first.** This snippet shows only the new lines. It assumes the `owner` field from §1 and the usual `Main` class around the three statements at the bottom. `1_000_000_00L` is 100,000,000 cents (₹10 lakh, or $1 million).


| | Instance member | `static` member |
|---|---|---|
| Belongs to | each object | the class |
| Accessed via | a reference: `acct.deposit(…)` | the class name: `BankAccount.getAccountsCreated()` |
| Can use `this`? | yes | no |
| Can access instance fields directly? | yes | **no** — there is no "current object" |
| Typical uses | state and behaviour of an entity | constants, counters, factory methods, utility functions (`Math.max`) |

Rules that follow:
* A static method cannot call an instance method or read an instance field without an object reference: inside `main`, you must `new` an object first. This is why every early example used `static` helper methods.
* You *can* call a static method through a reference (`acct.getAccountsCreated()`) but it is misleading — the compiler uses the declared type, not the object. Always use the class name.
* **Static blocks** (`static { … }`) run once, when the class is initialized (Part 1, Part 16).
* **Static nested classes** are covered in Part 20; **static imports** (`import static java.lang.Math.max;`) in Part 2.
* Mutable `static` fields are global state: shared by all threads (a concurrency hazard, Parts 48–50) and hard to test. Prefer constants (`static final`) and instance state.

---

## 6. Java Is Always Pass-by-Value

When you call a method, each argument's **value** is copied into the parameter. For a reference type, the value being copied *is the reference*.

```java
static void rename(BankAccountHolder h) {
    h.setName("Changed");      // (1) modifies the object the copied reference points to → caller sees it
    h = new BankAccountHolder("New Object");   // (2) reassigns the LOCAL COPY only → caller unaffected
    h.setName("Ignored");
}

BankAccountHolder holder = new BankAccountHolder("Original");
rename(holder);
System.out.println(holder.getName());   // "Changed"
```

* Line (1): both the caller's variable and the parameter hold the same reference, so they reach the same object.
* Line (2): only the parameter now points to a new object; the caller's variable still points to the old one.

If Java were pass-by-*reference*, line (2) would have changed the caller's variable. It doesn't — so Java is pass-by-value. The same rule explains why a method cannot swap two `int`s or two references for its caller, and why mutating a shared `List` in recursion affects every level (Part 6, backtracking).

```java
static void swap(int x, int y) { int t = x; x = y; y = t; }   // swaps copies only
static void swapRefs(String a, String b) { String t = a; a = b; b = t; }  // same: no effect on caller
static void swapInArray(int[] arr, int i, int j) { int t = arr[i]; arr[i] = arr[j]; arr[j] = t; } // works: mutates the shared array
```

> **The error you'll hit first.** Calling an instance method straight from `main` is the most common beginner error with classes:
>
> ```java
> public class Counter {
>     private int count;
>     public void increment() { count++; }
>     public static void main(String[] args) {
>         increment();          // which Counter's count?
>     }
> }
> ```
>
> ```text
> error: non-static method increment() cannot be referenced from a static context
> ```
>
> `main` is `static`, so it has no current object. Create one first: `Counter c = new Counter(); c.increment();`. (`BankAccountHolder` in the example above is any small class with a `name` field, a getter and a setter.)


---

## 7. Getters, Setters, and Encapsulation (preview of Part 18)

Fields should normally be `private`; the class decides which operations are allowed:
```java
private long balanceInCents;
public long getBalanceInCents() { return balanceInCents; }   // read access
// No setBalance(...): money changes only through deposit()/withdraw() which enforce the rules
```
Blindly generating a setter for every field gives away control of the object's invariants. Part 18 covers access modifiers and encapsulation in depth.

---

## 8. Object Identity, Equality and `toString` (preview of Part 21)

Every class implicitly extends `java.lang.Object` (Part 19), so every object has:
* `toString()` — by default `BankAccount@1b6d3586` (class name + hex hash code); override it for readable logs.
* `equals(Object)` — by default the same as `==` (identity); override it for value equality.
* `hashCode()` — must be consistent with `equals`; required for `HashMap`/`HashSet` keys.

Part 21 explains how to implement these correctly.

---

## 9. Common Mistakes

1. **Using an instance member from `main`:** `deposit(10);` inside `static void main` doesn't compile — create an object first.
2. **Shadowing a field:** `owner = owner;` in a constructor assigns the parameter to itself; the field stays `null`. Use `this.owner = owner;`.
3. **Assuming assignment copies:** `b = a; b.change()` also changes what `a` sees.
4. **Comparing objects with `==`:** compares identity, not content.
5. **NPE from uninitialized fields:** a reference field defaults to `null`; calling a method on it throws.
6. **Mutable static state:** a `static List` used as a cache grows forever (memory leak) and is shared by all threads.

---

## 10. Interview Notes (Q&A)

**Q1: What is the difference between a class and an object?**
A class is a type definition (fields + methods) loaded once by the JVM. An object is an instance created at runtime with `new`, with its own copy of the instance fields, stored on the heap.

**Q2: Is Java pass-by-value or pass-by-reference?**
Always pass-by-value. For object arguments the value copied is the reference, so the method can mutate the object but cannot make the caller's variable refer to a different object.

**Q3: What does this print?**
```java
static void change(StringBuilder sb) { sb.append("!"); sb = new StringBuilder("new"); sb.append("?"); }
StringBuilder s = new StringBuilder("hi");
change(s);
System.out.println(s);
```
`hi!` — the append mutates the shared object; the reassignment only changes the parameter.

**Q4: Why can't a static method use `this` or call instance methods directly?**
A static method is not called on an object, so there is no current instance — no `this` to access instance state through.

**Q5: Can you call a static method through an object reference? What happens if the reference is `null`?**
Yes (it compiles, with a warning), and it even works when the reference is `null`, because the call is resolved by the declared type at compile time and no object is needed: `((BankAccount) null).getAccountsCreated()` runs fine. Don't write code like this.

**Q6: When does an object become eligible for garbage collection?**
When it is no longer reachable from any GC root — live local variables of running threads, static fields, and a few JVM-internal references. Going out of scope or setting the last reference to `null` makes it eligible; the GC decides when to reclaim it.

**Q7: Where are local variables, objects and static fields stored?**
Locals (including references) in the thread's stack frame; objects on the heap; static fields once per class (HotSpot stores them with the `Class` object on the heap).

**Q8: What is the default value of an object field? Of a local variable?**
Fields: `null` for references, `0`/`false` for primitives. Local variables have no default — the compiler rejects reading one before assignment.

---

## 11. Best Practices

1. Keep fields `private`; expose behaviour, not raw state.
2. Use `this.field = param` in constructors and setters.
3. Prefer instance state over mutable `static` state; reserve `static` for constants, factories and stateless utilities.
4. Call static members via the class name.
5. Guard possibly-null references, or design APIs that don't return `null` (Part 46, `Optional`).
6. Override `toString` (and `equals`/`hashCode` for value-like classes — Part 21).

---

## 12. Backend Perspective

* A Spring `@Service` is an ordinary class; Spring creates **one object** (a singleton bean) and shares it across all request threads. Instance fields of a service are therefore shared state — keep services stateless (dependencies in `final` fields, per-request data in method parameters/locals).
* JPA entities are objects whose fields map to table columns; DTOs are objects that carry data between layers. Knowing that assignment copies references, not objects, explains many "why did my entity change?" bugs.
* NullPointerExceptions are the most common production exception. Validate inputs at boundaries and prefer non-null return values.

---

## 13. Quick Revision Summary

- Class = type; object = instance created with `new`, living on the heap.
- A reference variable holds a pointer-like value; assignment copies the reference, not the object.
- `null` = no object; member access through it → NPE.
- `this` = the current object; unavailable in static context.
- `static` = one per class; instance = one per object.
- Pass-by-value always: methods get copies of primitives and of references.
- Unreachable objects are reclaimed by the GC.

## 14. Glossary

| Term | Definition |
|---|---|
| **Instance** | An object created from a class. |
| **Field / instance variable** | A variable declared in a class; each object has its own copy. |
| **Static member** | A field or method that belongs to the class itself. |
| **Reference** | A value that identifies an object on the heap. |
| **`this`** | The reference to the object on which an instance method was invoked. |
| **Reachability** | An object is reachable if a chain of references leads to it from a GC root. |

## 15. References
- JLS §8 (Classes), §4.3 (Reference types and values), §15.12 (Method invocation)
- Oracle Java Tutorials: Classes and Objects
- *Effective Java*, Items 15–17
