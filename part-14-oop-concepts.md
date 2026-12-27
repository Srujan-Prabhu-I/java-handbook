# Part 14 — Object-Oriented Programming: The Four Pillars

> **Prerequisites:** Parts 1-13. This chapter is conceptual; Parts 15-22 teach the Java mechanics of each pillar.

---

## Overview

Every piece of software models some aspect of the real world. Early programming approached this through sequences of instructions operating on separate data (procedural programming). As software grew in complexity, this separation of data and behavior became unmanageable. **Object-Oriented Programming (OOP)** emerged as a paradigm that binds data and the operations on that data into a single unit called an **object**, mirroring how we naturally think about entities in the real world.

Java is fundamentally an object-oriented language. Understanding OOP is not optional—it is the lens through which Java's entire design makes sense: its class hierarchy, its access modifiers, its interfaces, its polymorphic method dispatch, and even the way Spring Boot wires your application together.

This part covers the *why* and *what* of OOP before you write a single line of Java.

---

## Learning Objectives

- Understand why OOP exists and what problems it solves over procedural programming
- Define and distinguish the four pillars: Encapsulation, Abstraction, Inheritance, Polymorphism
- Identify the relationship between classes and objects
- Recognize how OOP principles appear in real-world Java and backend systems

---

## Formal Definitions

### Programming Paradigm
A **programming paradigm** is a fundamental style of organizing and structuring code. It defines how a developer models problems, manages state, and controls execution flow. Major paradigms include procedural, object-oriented, functional, and declarative.

### Object-Oriented Programming (OOP)
**Object-Oriented Programming** is a programming paradigm that organizes software design around **objects**—entities that combine state (data/fields) and behavior (methods/functions) into a cohesive unit. Programs are structured as collections of cooperating objects rather than sequences of instructions.

### Class
A **class** is a blueprint or template that defines the structure (fields) and behavior (methods) that objects of that type will have. Writing a class does not create any objects; at runtime the JVM loads the class once (its metadata and static fields take some memory), and each `new` creates a separate object.

### Object
An **object** is a runtime instance of a class. It occupies memory, holds specific values in its fields, and can execute the methods defined by its class.

### The Four Pillars

| Pillar | One-Line Definition |
|--------|-------------------|
| **Encapsulation** | Bundling data and methods together and restricting direct access to internal state |
| **Abstraction** | Exposing only essential details while hiding implementation complexity |
| **Inheritance** | Acquiring the properties and behaviors of an existing class to promote reuse |
| **Polymorphism** | The ability of a single interface to represent different underlying forms (types) |

---

## Core Concepts

### Why OOP? — The Problem with Procedural Code

In procedural programming (C, early BASIC), you have:
- **Functions** that operate on data
- **Data structures** that hold state
- No formal binding between the two

```
// Procedural thinking (pseudo-code)
struct BankAccount {
    int id;
    double balance;
}

void deposit(BankAccount* acc, double amount) { ... }

void withdraw(BankAccount* acc, double amount) { ... }
```

**Problems that emerge at scale:**
1. **Data exposure** — Any function can modify any struct. There's no way to enforce rules like "balance must never go negative."
2. **Name collisions** — As projects grow, `deposit()` for `BankAccount` and `deposit()` for `Warehouse` collide.
3. **Code duplication** — Common behavior across similar structs (e.g., `SavingsAccount`, `CurrentAccount`) must be copy-pasted.
4. **Tight coupling** — Changing a struct's internal layout breaks every function that touches it.

OOP solves each of these with its four pillars.

### Pillar 1: Encapsulation


> **How to read this part.** Part 14 is about **ideas**. The code in this part shows the shape of each idea, but uses syntax that Parts 15–22 teach one piece at a time: `private` (Part 18), `this` and constructors (Parts 15–16), `extends` and `@Override` (Part 19), and `interface` (Part 22). Don't try to memorise the syntax yet. For each pillar, be able to say in one sentence **what problem it solves**.

**What it is:** Binding data (fields) and the methods that manipulate that data into a single unit (a class), and controlling access to the data through access modifiers.

**What it solves:** Prevents external code from putting an object into an invalid state.

```java
public class BankAccount {
    private double balance;  // hidden from outside

    public void deposit(double amount) {
        if (amount <= 0) throw new IllegalArgumentException("Amount must be positive");
        this.balance += amount;
    }

    public double getBalance() {
        return this.balance;  // controlled read access
    }

}
```

**Key insight:** Encapsulation is not just "making fields private." It is about **controlling invariants**. The class author decides what states are valid and enforces them through methods.

> **In plain words.** `throw new IllegalArgumentException(...)` stops the method with an error when the amount is invalid (exceptions: Part 5 primer, Part 23). That one line is what makes the class *protect* its balance. With a public `balance` field, any code could set it to −500.


**Access Modifiers in Java (preview — covered in depth in Part 18):**

| Modifier | Class | Package | Subclass | World |
|----------|:-----:|:-------:|:--------:|:-----:|
| `private` | ✓ | ✗ | ✗ | ✗ |
| default (no keyword) | ✓ | ✓ | ✗ (✓ only if the subclass is in the same package) | ✗ |
| `protected` | ✓ | ✓ | ✓ (also in other packages) | ✗ |
| `public` | ✓ | ✓ | ✓ | ✓ |

### Pillar 2: Abstraction

**What it is:** Hiding complex implementation details and exposing only what the user of a class needs to know.

**What it solves:** Reduces cognitive load. Users interact with a simple interface without understanding the internals.

**Real-world analogy:** When you drive a car, you use the steering wheel, pedals, and gear shift. You do not manually control fuel injection timing, valve lift, or spark advance. The car *abstracts* its engine internals behind a simple interface.

**In Java, abstraction is achieved through:**
- **Abstract classes** — partially implemented classes that cannot be instantiated
- **Interfaces** — pure contracts that define *what* without specifying *how*

```java
// Abstraction: the caller doesn't know HOW notifications are sent
public interface NotificationService {
    void send(String recipient, String message);
}

// Implementation hidden behind the interface
public class EmailNotificationService implements NotificationService {
    @Override
    public void send(String recipient, String message) {
        // SMTP connection, authentication, MIME encoding... all hidden
    }

}
```

**Encapsulation vs. Abstraction — a common confusion:**

| | Encapsulation | Abstraction |
|---|---|---|
| Focus | **Data protection** — hide *fields* | **Complexity reduction** — hide *implementation* |
| Mechanism | Access modifiers (`private`, `protected`) | Abstract classes, interfaces |
| Level | Implementation level (how data is stored) | Design level (what is exposed to the user) |

### Pillar 3: Inheritance

**What it is:** A mechanism where a new class (subclass/child) acquires the fields and methods of an existing class (superclass/parent), enabling code reuse and hierarchical classification.

**What it solves:** Eliminates duplication when multiple classes share common behavior.

```java
public class Vehicle {
    protected String make;
    protected int year;

    public void start() {
        System.out.println("Vehicle starting...");
    }
}

public class Car extends Vehicle {
    private int numDoors;

    public void openTrunk() {
        System.out.println("Trunk opened");
    }

}
```

`Car` automatically has `make`, `year`, and `start()` without redefining them.

**Types of inheritance (conceptual):**

```
Single:       A → B
Multilevel:   A → B → C

Hierarchical: A → B, A → C
```

> **Java restriction:** Java supports **single class inheritance** only. A class can extend exactly one superclass. This is a deliberate design decision to avoid the **Diamond Problem** (ambiguity when two parent classes define the same method). Java uses **interfaces** for achieving multiple inheritance of *type* (covered in Part 22).

**The `IS-A` relationship:** Inheritance models an "is-a" relationship. A `Car` IS-A `Vehicle`. If the "is-a" test fails, inheritance is the wrong tool—use composition instead.

### Pillar 4: Polymorphism

**What it is:** The ability of a reference variable to take multiple forms, allowing the same method call to produce different behavior depending on the actual object type at runtime.

**What it solves:** Enables writing flexible, extensible code that works with future types without modification.

**Two forms in Java:**

#### Compile-Time Polymorphism (Method Overloading)
Same method name, different parameter lists. Resolved by the compiler.

```java
public class Calculator {
    public int add(int a, int b) { return a + b; }
    public double add(double a, double b) { return a + b; }
    public int add(int a, int b, int c) { return a + b + c; }

}
```

The compiler selects the correct `add()` based on argument types and count. This is also called **static polymorphism** or **early binding**.

#### Runtime Polymorphism (Method Overriding)
A subclass provides its own implementation of a method defined in its superclass. Resolved at runtime by the JVM based on the actual object type.

```java
public class Shape {
    public double area() { return 0; }
}

public class Circle extends Shape {
    private double radius;
    
    @Override
    public double area() { return Math.PI * radius * radius; }
}

public class Rectangle extends Shape {
    private double width, height;
    
    @Override
    public double area() { return width * height; }
}

// Runtime polymorphism in action
Shape shape = new Circle(5.0);  // Reference: Shape, Object: Circle

shape.area();  // Calls Circle's area(), NOT Shape's — decided at runtime
```

This is also called **dynamic polymorphism**, **late binding**, or **dynamic method dispatch**.

> **All four pillars in one program (run it after Part 19).** The `Shape` example above leaves out the constructors, so `new Circle(5.0)` wouldn't compile as shown. Here is a complete version. The `static class` lines let all three classes live in one file for a quick experiment; nested classes are Part 20.
>
> ```java
> public class Shapes {
>     static class Shape {
>         public double area() { return 0; }
>     }
>
>     static class Circle extends Shape {                 // inheritance
>         private final double radius;                    // encapsulation
>         Circle(double radius) { this.radius = radius; }
>         @Override public double area() { return Math.PI * radius * radius; }
>     }
>
>     static class Rectangle extends Shape {
>         private final double width, height;
>         Rectangle(double width, double height) { this.width = width; this.height = height; }
>         @Override public double area() { return width * height; }
>     }
>
>     public static void main(String[] args) {
>         Shape[] shapes = { new Circle(1.0), new Rectangle(2, 3), new Circle(2.0) };
>         double total = 0;
>         for (Shape s : shapes) {                        // abstraction: we only know "a Shape"
>             System.out.printf("%-9s area = %.2f%n", s.getClass().getSimpleName(), s.area());
>             total += s.area();                          // polymorphism: the right area() runs
>         }
>         System.out.printf("Total area = %.2f%n", total);
>     }
> }
> ```
>
> ```text
> Circle    area = 3.14
> Rectangle area = 6.00
> Circle    area = 12.57
> Total area = 21.71
> ```
>
> The loop never checks what kind of shape it has. Add a `Triangle extends Shape` tomorrow, and this loop works unchanged. That is the payoff of polymorphism.


---

## Deep Dive

### Why Java Chose Single Inheritance

Languages like C++ allow multiple class inheritance:
```cpp
class A { void doSomething(); };
class B { void doSomething(); };

class C : public A, public B { };  // Which doSomething()?
```

This is the **Diamond Problem**. Java's creator, James Gosling, considered multiple inheritance a source of more bugs than benefits. Java's solution:
- **Single class inheritance** for implementation reuse
- **Multiple interface implementation** for type flexibility (an interface carries no state that could conflict)

Since Java 8, interfaces can have `default` methods (covered in Part 22), which reintroduces a controlled form of the diamond problem — but Java resolves it with explicit rules.

### Composition over Inheritance

A widely accepted principle: **favor composition over inheritance** (Effective Java, Item 18).

```java
// Inheritance approach — tight coupling
public class InstrumentedHashSet<E> extends HashSet<E> { ... }

// Composition approach — loose coupling
public class InstrumentedSet<E> implements Set<E> {
    private final Set<E> delegate;  // HAS-A relationship
    
    public InstrumentedSet(Set<E> delegate) {
        this.delegate = delegate;
    }
    // Forward all Set methods to delegate, adding instrumentation

}
```

**When to use inheritance:** When there is a genuine IS-A relationship *and* the superclass was designed for extension.

**When to use composition:** When you need to reuse behavior without committing to a type hierarchy. This is the default choice in modern Java.

### OOP in the Real World — It's Not Just Theory

OOP is not academic decoration. Every backend system you build uses these pillars:

| Pillar | Where You'll See It |
|--------|-------------------|
| Encapsulation | Every JPA entity hides its fields behind getters/setters; every Spring `@Service` exposes methods, not internal state |
| Abstraction | Spring's `JpaRepository` — you call `save()`, Spring handles SQL generation, connection pooling, transaction management |
| Inheritance | `HttpServlet` → your custom servlet; `RuntimeException` → your custom exceptions |
| Polymorphism | Dependency Injection — Spring injects `EmailNotificationService` or `SmsNotificationService` based on configuration, not code changes |

---

## Common Misconceptions

| Misconception | Reality |
|--------------|---------|
| "OOP means using classes" | You can write procedural code inside classes. OOP is about *design principles*, not syntax. |
| "Encapsulation = making fields private" | Encapsulation is about *protecting invariants*. Private fields with public getters AND setters for every field is not true encapsulation — it's just ceremony. |
| "More inheritance = better design" | Deep inheritance hierarchies are fragile. Prefer shallow hierarchies and composition. |
| "Abstraction means abstract classes" | Abstract classes are one *mechanism* for abstraction. The *concept* is broader — any API that hides complexity is abstraction. |
| "Polymorphism only means overriding" | Overloading is also polymorphism (compile-time). Generics provide parametric polymorphism. |

---

## Interview Notes

### Frequently Asked Questions

**Q: What are the four pillars of OOP?**
> Encapsulation (data hiding + invariant protection), Abstraction (hiding complexity behind simple interfaces), Inheritance (code reuse through class hierarchies), and Polymorphism (one interface, many implementations — resolved at compile time via overloading or at runtime via overriding).

**Q: Difference between Encapsulation and Abstraction?**
> Encapsulation operates at the *implementation level* — it controls access to an object's internal state using access modifiers. Abstraction operates at the *design level* — it hides implementation complexity behind interfaces and abstract classes. Encapsulation asks "who can access this data?" Abstraction asks "what does the user need to know?"

**Q: Why doesn't Java support multiple inheritance?**
> To avoid the Diamond Problem — ambiguity when two parent classes define the same method. Java achieves multiple inheritance of *type* through interfaces, while restricting implementation inheritance to a single superclass.

**Q: What is the difference between overloading and overriding?**
> **Overloading:** Same method name, different parameters, same class, resolved at compile time. **Overriding:** Same method signature, different classes (parent-child), resolved at runtime via dynamic dispatch.

**Q: Is Java a pure object-oriented language?**
> No. Java has eight primitive types (`int`, `boolean`, etc.) that are not objects. Languages like Smalltalk and Ruby are considered purer OOP languages where everything is an object. However, Java provides wrapper classes (`Integer`, `Boolean`) to bridge primitives into the object world.

---

## Best Practices

1. **Design classes around behavior, not data.** Ask "what should this object *do*?" before "what data should it *hold*?"
2. **Keep inheritance hierarchies shallow.** Two or three levels deep is usually sufficient.
3. **Prefer composition over inheritance** for code reuse.
4. **Program to interfaces, not implementations.** Declare variables and parameters as interface types (`List`, not `ArrayList`).
5. **Respect the Single Responsibility Principle.** Each class should have one reason to change.
6. **Use `@Override` annotation** when overriding methods — the compiler will catch mistakes.

The five SOLID principles (of which SRP is the first) and the common design patterns — with JDK and Spring examples — are collected in [Appendix A](appendix-a-solid-design-patterns.md); read it after Part 22.

---

## Backend Perspective

### OOP in Spring Boot

Spring Boot is built entirely on OOP principles:

- **Encapsulation:** `@Service` classes encapsulate business logic. `@Entity` classes encapsulate database rows. Neither exposes internal implementation to controllers.
- **Abstraction:** `@Repository` interfaces abstract away JDBC, connection pooling, and SQL. You call `findById()`; Spring does the rest.
- **Inheritance:** Spring's exception hierarchy (`DataAccessException` → `EmptyResultDataAccessException`) lets you catch at the right level of specificity.
- **Polymorphism + DI:** The core of Spring. You code against interfaces; Spring injects the concrete implementation at runtime. Swapping from MySQL to PostgreSQL requires changing a configuration, not rewriting service classes.

```java
// You write this (programming to an interface):
@Service
public class OrderService {
    private final PaymentGateway gateway;  // Interface type

    public OrderService(PaymentGateway gateway) {
        this.gateway = gateway;  // Spring injects the right implementation
    }

}
```

Understanding OOP deeply is **prerequisite** to understanding Spring's design.

---

## Quick Revision Summary

- **OOP** binds data + behavior into objects; solves procedural programming's scalability problems
- **Encapsulation** = data hiding + invariant protection (access modifiers)
- **Abstraction** = complexity hiding (interfaces, abstract classes)
- **Inheritance** = code reuse through IS-A hierarchies (single class inheritance in Java)
- **Polymorphism** = one interface, multiple implementations
  - Compile-time: overloading (same name, different params)
  - Runtime: overriding (same signature, parent-child, dynamic dispatch)
- Java is not purely OOP (primitives exist)
- Favor composition over inheritance
- Program to interfaces, not implementations
- Spring Boot is a masterclass in applied OOP

---

## Glossary

| Term | Definition |
|------|-----------|
| **Class** | A blueprint defining the fields and methods of a type |
| **Object** | A runtime instance of a class |
| **Instance** | Synonym for object |
| **Field** | A variable declared within a class (also: attribute, member variable) |
| **Method** | A function defined within a class |
| **Superclass** | The parent class in an inheritance relationship |
| **Subclass** | The child class that extends a superclass |
| **Override** | Providing a new implementation for an inherited method |
| **Overload** | Defining multiple methods with the same name but different parameters |
| **Dynamic Dispatch** | The JVM mechanism that selects the correct overridden method at runtime |
| **Diamond Problem** | Ambiguity arising when a class inherits from two classes that define the same method |
| **Composition** | Building complex objects by containing instances of other objects (HAS-A) |

---

## References

- [Java Object-Oriented Programming Concepts — dev.java](https://dev.java/learn/oop/)
- [Oracle Java Tutorials — OOP Concepts](https://docs.oracle.com/javase/tutorial/java/concepts/)
- *Effective Java* by Joshua Bloch — Items 18-20 (Inheritance, Composition, Interfaces)
- *Head First Design Patterns* — Chapter 1 (Strategy Pattern as OOP in action)
