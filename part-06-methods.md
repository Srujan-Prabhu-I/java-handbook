# Part 6 — Methods: Signatures, Overloading, Recursion & the Call Stack

> **Prerequisites:** Parts 1–5.

---

## Overview

A **method** is a named, reusable block of code. Methods let you break a program into small pieces, give each piece a name, and call it with different inputs. In object-oriented programming (Part 14 onward), methods are also how objects expose their *behavior*.

> **Note for beginners:** all examples in this chapter that run from `main` use `static` methods — methods you can call without creating an object. Instance methods (which operate on an object, using `this`) are introduced properly in Part 15; the call-stack diagram below already shows an object so you can see what is coming.

However, methods in Java are more than just named blocks of code. Understanding how the JVM creates stack frames for method execution, how the compiler resolves overloaded methods, and the exact definition of a "method signature" are critical for writing predictable code. This part dissects the anatomy of a method, the mechanics of overloading, and the underlying stack execution model.

---

## Learning Objectives

- Deconstruct the syntax of a method declaration
- Understand the exact definition of a **Method Signature** in Java
- Differentiate between Instance Methods and Static Methods
- Master the rules of **Method Overloading** and how the compiler resolves ambiguities
- Understand Variable Arity Parameters (Varargs) and their array nature
- Visualize method execution via the JVM Call Stack

---

## Formal Definitions

### Method
A named block of code within a class that performs a specific task. It can take inputs (parameters), perform operations, and optionally return a result.

### Method Signature
The unique identifier for a method within a class, consisting *strictly* of the **method name** and the **parameter list (number, types, and order of parameters)**. The return type and exceptions are *not* part of the signature.

### Parameter vs. Argument
- **Parameter:** The variable defined in the method declaration (e.g., `int x`).
- **Argument:** The actual value passed to the method when it is invoked (e.g., `5`).

### Method Overloading
Defining multiple methods in the same class with the same name but different parameter lists. This is a form of compile-time (static) polymorphism.

---

## Core Concepts

### Anatomy of a Method Declaration


#### Your first methods

Start simple. Every method in this part is `static`, so you can call it straight from `main` (objects come in Part 15):

```java
public class Methods {

    static void greet(String name) {               // void: returns nothing
        System.out.println("Hello, " + name + "!");
    }

    static int square(int n) {                     // returns an int
        return n * n;
    }

    static boolean isEven(int n) {
        return n % 2 == 0;
    }

    static double average(int a, int b) {
        return (a + b) / 2.0;
    }

    public static void main(String[] args) {
        greet("Asha");                             // call it: its code runs now
        greet("Ravi");

        int s = square(7);                         // keep the returned value
        System.out.println(s);                     // 49
        System.out.println(square(3) + square(4)); // 25

        if (isEven(10)) {
            System.out.println("10 is even");
        }
        System.out.println(average(7, 8));         // 7.5
    }
}
```

```text
Hello, Asha!
Hello, Ravi!
49
25
10 is even
7.5
```

- A method is declared **inside the class** but **outside other methods**. Methods can't be nested.
- **`return value;`** sends a value back and ends the method immediately. The value must match the return type, so `square` returns an `int`.
- A **`void`** method returns nothing. It can still use a bare `return;` to stop early.
- The call `square(7)` *is* the returned value, so you can store it, print it or use it in a bigger expression.
- Defining a method does nothing by itself. Its code runs only when something calls it.

With the simple form clear, here is every part a method declaration can have:

A fully featured method declaration looks like this:

```java
public final int calculateSum(int a, int b) throws IllegalArgumentException {
    return a + b;

}
```

Breaking down the components:
1. **Access Modifier (`public`):** Controls visibility (who can call it).
2. **Non-Access Modifier (`final`):** Optional. (`static`, `final`, `abstract`, `synchronized`).
3. **Return Type (`int`):** The data type the method returns. Must be `void` if nothing is returned.
4. **Method Name (`calculateSum`):** Lower camelCase by convention.
5. **Parameter List (`(int a, int b)`):** Comma-separated list of inputs.
6. **Exception List (`throws ...`):** Optional. Declares checked exceptions the method might throw.
7. **Method Body (`{ ... }`):** The actual code block.

> **The errors you'll meet.**
>
> ```text
> static int square(int n) { int r = n * n; }   // forgot "return r;"
>   -> error: missing return statement
>
> square("7");
>   -> error: incompatible types: String cannot be converted to int
>
> square(1, 2);
>   -> error: method square in class E cannot be applied to given types;
>        required: int
>        found:    int,int
> ```
>
> An argument must match its parameter in **number, order and type**. In the full example above, `final` (Part 26) and `throws` (Part 23) are optional extras; most methods you write won't have them.


### The Method Signature

The compiler identifies a method purely by its signature. 
**Signature = Name + Parameter Types (in order)**

```java
public void print(String text) { ... }          // Signature: print(String)
public void print(int number) { ... }           // Signature: print(int)
public void print(String text, int count) { ... }// Signature: print(String, int)

public void print(int count, String text) { ... }// Signature: print(int, String)
```

**CRITICAL RULE:** The return type is NOT part of the signature. You cannot overload a method simply by changing its return type.
```java
public int calculate() { return 1; }

public double calculate() { return 1.0; } // COMPILE ERROR: calculate() is already defined
```
*Why?* Because when you call `calculate();` (ignoring the return value), the compiler has no way to know which version you intended to call.

### Instance vs. Static Methods

| Feature | Instance Method | Static Method |
|---------|-----------------|---------------|
| **Belongs to** | An object (instance of the class) | The class itself |
| **Invocation** | `objectReference.methodName()` | `ClassName.methodName()` |
| **Memory** | Operates on instance variables | Cannot access instance variables |
| **The `this` keyword**| Exists. Points to the calling object. | Does not exist. |

> **Under the hood:** When you call an instance method `emp.getName()`, the JVM silently passes the `emp` reference as a hidden first parameter to the method. Inside the method, this hidden parameter is accessible via the `this` keyword. Static methods do not receive this hidden parameter.

> **For now.** `emp.getName()` calls a method on an object named `emp`. You'll write instance methods from Part 15. Until then, every method you write is `static` and called by name (or `ClassName.method()` from another class), just as `Math.max(4, 9)` calls a static method of `Math`.


---

## Deep Dive / Internal Working

### The JVM Call Stack

Every time a thread invokes a method, the JVM creates a new **Stack Frame** and pushes it onto the thread's Call Stack.

A Stack Frame contains:
1. **Local Variables Array:** Holds parameters and local variables.
2. **Operand Stack:** Used for intermediate calculations.
3. **Reference to Constant Pool:** For method resolution.

```java
public void a() {
    int x = 10;
    User u = new User("Alice");
    b(x, u);
}
public void b(int val, User userRef) {
    int y = val * 2;
    // ...

}
```

**Visualizing the Execution (Pass-by-Value):**

```
   THREAD CALL STACK                          THE HEAP (Shared)
┌─────────────────────────┐               ┌───────────────────────┐
│ Frame: b()              │               │                       │
│ ----------------------- │               │    [User Object]      │
│ val: 10 (Primitive)     │               │    name: "Alice"      │
│ userRef: 0x88F ─────────┼───────────────┼──► age: 25            │
│ y: 20 (Primitive)       │               │                       │
└─────────────────────────┘               │                       │
┌─────────────────────────┐               │                       │
│ Frame: a()              │               │                       │
│ ----------------------- │               │                       │
│ x: 10 (Primitive)       │               │                       │
│ u: 0x88F ───────────────┼───────────────┼──┘                    │

└─────────────────────────┘               └───────────────────────┘
```
**Execution:**
1. Call `a()`. Frame for `a` is pushed. `x` is created. `u` is created, and the actual `User` object is instantiated on the Heap. `u` stores the memory address (e.g., `0x88F`).
2. Call `b(10, u)`. Frame for `b` is pushed. 
   - The *value* `10` is copied into `val`.
   - The *value* `0x88F` (the memory address) is copied into `userRef`. Both `u` and `userRef` now point to the exact same object on the Heap.
3. `b` executes. `y` is calculated.
4. `b` returns. Frame for `b` is popped and destroyed. (Memory for `val`, `y`, and the `userRef` pointer vanishes instantly). The `User` object on the heap remains untouched.
5. Resume `a()`.

This LIFO (Last-In-First-Out) structure is why local variables are thread-safe (each thread has its own stack) and why recursion can cause a `StackOverflowError` (too many frames pushed without popping).

> **Try it yourself: parameters are copies.** `User` in the example is a made-up class (classes start in Part 15). You can see pass-by-value with just an `int`:
>
> ```java
> static void addTen(int x) {
>     x = x + 10;                          // changes the method's own copy
>     System.out.println("inside:  " + x);
> }
>
> public static void main(String[] args) {
>     int score = 5;
>     addTen(score);
>     System.out.println("outside: " + score);
> }
> ```
>
> ```text
> inside:  15
> outside: 5
> ```
>
> `x` is a new variable in `addTen`'s frame, holding a copy of 5. When the method returns, the frame and `x` disappear, and `score` was never touched. To get a result *out* of a method, `return` it: `score = addTen(score);` with `addTen` returning `x`.


**Java is always pass-by-value.** Step 2 above is the whole story: the *value* of each argument is copied into the parameter. For a primitive that value is the number itself; for an object it is the *reference* (the address). So a method can modify the object a reference points to, but it can never make the caller's variable point somewhere else. Part 15 proves this with examples.

### Method Overloading Resolution

When you invoke an overloaded method, the compiler must determine which version to call. This happens at **compile time**, based on the *static* (declared) types of the arguments. The JLS (§15.12.2) does it in three phases, stopping at the first phase that finds any applicable method:

1. **Phase 1 — no boxing, no varargs:** methods applicable by exact match or **widening** (`int` → `long` → `double`, or subclass → superclass).
2. **Phase 2 — allow boxing/unboxing:** e.g., `int` → `Integer`, `Integer` → `int`.
3. **Phase 3 — allow varargs.**

Within a phase, if several methods apply, the compiler picks the **most specific** one (the one whose parameter types could be passed to all the others). If none is most specific, the call is **ambiguous** and does not compile. That is why an exact match beats widening: both are phase 1, and `process(int)` is more specific than `process(long)`.

```java
public void process(long x) { System.out.println("long"); }
public void process(Integer x) { System.out.println("Integer"); }
public void process(int... x) { System.out.println("varargs"); }

// Call site:

process(5); // '5' is an int.
```
**Resolution:**
- Is there `process(int)`? No.
- Widening to `long`? Yes. It calls `process(long)`. (Widening beats autoboxing).

If we remove `process(long)`, it will call `process(Integer)`. If we remove `process(Integer)`, it will call `process(int...)`.

**Ambiguity Error:**
```java
public void test(int a, long b) { }
public void test(long a, int b) { }

test(5, 5); // COMPILE ERROR: Reference to test is ambiguous.
```
*Why?* Both `5`s are `int`. To match the first, it must widen the second. To match the second, it must widen the first. Neither is "more specific" than the other, so the compiler reports an error.

**Overloading with `null` (classic interview question):**
```java
static void print(Object o) { System.out.println("Object"); }
static void print(String s) { System.out.println("String"); }

print(null);   // prints "String" — String is more specific than Object

static void show(String s)  { }
static void show(Integer i) { }
// show(null);  // COMPILE ERROR: ambiguous — String and Integer are unrelated
show((String) null);  // OK: the cast picks the overload
```

**Overloading with a `List<Integer>` (a real bug in DSA code — preview: `List`/`ArrayList` are covered in Parts 33–35):**
```java
List<Integer> list = new ArrayList<>(List.of(10, 20, 30));
list.remove(1);                    // remove(int index)   → removes 20 (the element at index 1)
list.remove(Integer.valueOf(10));  // remove(Object o)    → removes the value 10
// Phase 1 finds remove(int) for an int argument, so boxing to Integer never happens.
```

### Variable Arity (Varargs)

Introduced in Java 5, varargs (`...`) allow a method to accept zero or more arguments of a specified type.

```java
public void printNames(String... names) {
    for (String name : names) {
        System.out.println(name);
    }

}
```

**Under the hood:** The compiler transforms varargs into an array. `String... names` is compiled exactly as `String[] names`.
When you call `printNames("Alice", "Bob")`, the compiler translates it to `printNames(new String[]{"Alice", "Bob"})`.

**Rules for Varargs:**
1. You can have only **one** varargs parameter per method.
2. The varargs parameter must be the **last** parameter in the list. (`void do(int a, String... b)` is valid; `void do(String... a, int b)` is invalid).

> **Try it yourself.**
>
> ```java
> static int sum(int... nums) {
>     int total = 0;
>     for (int n : nums) total += n;   // nums is just an int[]
>     return total;
> }
>
> sum()                    // 0
> sum(5)                   // 5
> sum(1, 2, 3)             // 6
> sum(new int[]{4, 5})     // 9 — you may also pass an array directly
> ```
>
> You've already used a varargs method: `String.format("%d items", n)` (Part 8).


---

### Recursion

A method that calls itself is **recursive**. Every recursive method needs:
1. a **base case** that returns without recursing, and
2. a **recursive case** that moves *towards* the base case.

```java
static long factorial(int n) {
    if (n <= 1) return 1;            // base case
    return n * factorial(n - 1);     // recursive case: smaller problem
}
```

Each call gets **its own stack frame** with its own copy of `n`. For `factorial(4)` the stack grows to four frames, then unwinds as each call returns:

```
factorial(4) waits for factorial(3)
  factorial(3) waits for factorial(2)
    factorial(2) waits for factorial(1)
      factorial(1) returns 1            ← base case
    factorial(2) returns 2 * 1 = 2
  factorial(3) returns 3 * 2 = 6
factorial(4) returns 4 * 6 = 24
```

> **Try it yourself: watch the stack.** Add a print on the way in and on the way out. The extra `indent` parameter grows by two spaces per level, so the output shows how deep the stack is:
>
> ```java
> static long factorial(int n, String indent) {
>     System.out.println(indent + "factorial(" + n + ") called");
>     if (n <= 1) {
>         System.out.println(indent + "base case, returning 1");
>         return 1;
>     }
>     long result = n * factorial(n - 1, indent + "  ");
>     System.out.println(indent + "factorial(" + n + ") returns " + result);
>     return result;
> }
> // in main: System.out.println(factorial(4, ""));
> ```
>
> ```text
> factorial(4) called
>   factorial(3) called
>     factorial(2) called
>       factorial(1) called
>       base case, returning 1
>     factorial(2) returns 2
>   factorial(3) returns 6
> factorial(4) returns 24
> 24
> ```
>
> Now remove the base case. Every call makes another call, and the stack runs out:
>
> ```text
> Exception in thread "main" java.lang.StackOverflowError
> 	at Deep.forever(Deep.java:5)
> 	at Deep.forever(Deep.java:5)
> 	at Deep.forever(Deep.java:5)
> 	...
> ```


**Recursion trees and repeated work.** Naive Fibonacci makes two calls per call, so it does exponential work:
```java
static long fib(int n) {                 // O(2^n) time — fib(50) takes minutes
    if (n < 2) return n;
    return fib(n - 1) + fib(n - 2);
}

static long fibMemo(int n, long[] memo) { // O(n) time — each n computed once
    if (n < 2) return n;
    if (memo[n] != 0) return memo[n];
    return memo[n] = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);
}
```
Caching results of sub-calls (**memoization**) is the bridge from recursion to dynamic programming.

> **Try it yourself.** `long[] memo` is an array (Part 7): one slot per `n`, all starting at 0, which here means "not computed yet". Call it as `fibMemo(50, new long[51])`. It returns `12586269025` instantly, whereas the plain `fib(50)` makes billions of calls.


**Recursion vs iteration.**
- Recursion uses O(depth) stack space; Java does not optimize tail calls, so very deep recursion (tens of thousands of frames) throws `StackOverflowError`.
- Recursion is natural for trees, graphs (DFS), divide-and-conquer (merge sort, quicksort) and backtracking (permutations, N-Queens).
- Iteration is better for simple linear processing.

**Backtracking pattern (DSA — uses `List`/`ArrayList`, preview of Parts 33–35; revisit after them):** shared mutable state must be undone after each recursive call, because all calls share the same object (pass-by-value of the reference):
```java
static void permutations(List<Integer> path, boolean[] used, int[] nums, List<List<Integer>> out) {
    if (path.size() == nums.length) { out.add(new ArrayList<>(path)); return; }  // copy!
    for (int i = 0; i < nums.length; i++) {
        if (used[i]) continue;
        used[i] = true; path.add(nums[i]);        // choose
        permutations(path, used, nums, out);      // explore
        path.remove(path.size() - 1); used[i] = false;   // un-choose (backtrack)
    }
}
```
Forgetting `new ArrayList<>(path)` is a classic bug: you would store the *same* list object every time, and it ends up empty.

> **Overriding** (a subclass replacing a superclass method, including covariant return types and static-method hiding) is a different feature from overloading; it is covered in Part 19.

---

## Common Misconceptions

| Misconception | Reality |
|--------------|---------|
| "Changing the return type overloads the method." | The compiler ignores the return type when resolving overloads. Only the parameter list matters. |
| "Varargs are a special data structure." | Varargs are just syntactic sugar for standard Java arrays. |
| "`main` cannot be overloaded." | `public static void main(String[] args)` can absolutely be overloaded. However, the JVM will only invoke the exact `(String[])` signature as the application entry point. |
| "Autoboxing is preferred over widening in overloading." | False. Widening (`int` to `long`) takes precedence over autoboxing (`int` to `Integer`). Legacy code (pre-Java 5) relied on widening; changing priority would have broken existing applications. |

---

## Interview Notes

### Frequently Asked Questions

**Q: What constitutes a method signature?**
> The method name and the sequence of parameter types. Return types and thrown exceptions are not part of the signature.

**Q: Explain how the compiler resolves overloaded methods.**
> It looks for the most specific match in this order: Exact Match → Widening Conversion → Autoboxing/Unboxing → Varargs. If two paths are equally valid (ambiguity), a compilation error occurs.

**Q: What is a StackOverflowError and when does it happen?**
> It occurs when the JVM call stack exceeds its memory limit. This happens when too many method frames are pushed without returning, usually due to infinite or excessively deep recursion.

**Q: Which overload is called by `print(null)` if `print(Object)` and `print(String)` both exist?**
> `print(String)`, because `String` is more specific than `Object`. If the overloads were `print(String)` and `print(Integer)`, the call would be ambiguous and fail to compile.

**Q: `list.remove(1)` on a `List<Integer>` — does it remove the value 1 or the element at index 1?**
> The element at index 1. Overload resolution tries methods without boxing first, so `remove(int index)` is chosen before boxing `1` to call `remove(Object)`. Use `list.remove(Integer.valueOf(1))` to remove the value.

**Q: What are the two parts of every correct recursive method, and what happens if the base case is missing?**
> A base case that returns without recursing, and a recursive case that moves toward it. Without a reachable base case, each call pushes another stack frame until the thread's stack is exhausted and a `StackOverflowError` is thrown.

**Q: Can you override a static method?**
> No. Static methods belong to the class, not the instance. If a subclass defines a static method with the same signature, it *hides* the parent's method, but it does not override it (no dynamic polymorphic dispatch occurs). See Part 19.

---

## Best Practices

1. **Keep methods short.** Follow the Single Responsibility Principle. A method should do one thing and do it well.
2. **Limit parameters.** A method with 5+ parameters is hard to read. Consider grouping related parameters into a single configuration object (a Parameter Object).
3. **Avoid Overloading with Autoboxing.** Overloading methods where one takes an `int` and another takes an `Integer` is a recipe for extreme confusion.
4. **Use Varargs Sparingly.** Because varargs create an array under the hood, calling a varargs method in a tight performance loop causes unnecessary heap allocations.

---

## Backend Perspective

### Methods in Spring Boot

In backend frameworks, methods take on structural significance beyond simple logic execution.

**Controllers:**
In Spring Web, methods map directly to HTTP endpoints via annotations. The method signature dictates how Spring parses the incoming HTTP request.
```java
@GetMapping("/users/{id}")

public User getUser(@PathVariable("id") Long id) { ... }
```
Spring uses reflection (analyzing the method signature at runtime) to automatically inject the `id` from the URL into the method parameter.

**Transactions:**
The `@Transactional` annotation is usually applied at the method level, and the method boundary becomes the transaction boundary. Spring implements it with a **proxy** object that wraps your bean (Part 66): the proxy begins a transaction, calls your method, then commits — or rolls back if a `RuntimeException` escapes. Because the logic lives in the proxy, calling a `@Transactional` method from *another method of the same class* (`this.save()`) bypasses the proxy, and no transaction is started — one of the most common Spring interview questions.

---

## Quick Revision Summary

- **Method Signature** = Name + Parameter Types (order matters).
- **Return types** are not part of the signature.
- **Instance methods** receive a hidden `this` parameter; **Static methods** do not.
- **Call Stack:** Every method call pushes a Stack Frame containing local variables. Returning pops the frame.
- **Overloading Resolution:** Phase 1 (exact/widening) → Phase 2 (boxing) → Phase 3 (varargs); most specific wins; `null` picks the most specific reference type.
- **Pass-by-value:** arguments are always copied; for objects, the reference is copied.
- **Recursion:** base case + progress; each call has its own frame; memoize repeated subproblems; undo shared state when backtracking.
- **Varargs (`...`)** are syntactic sugar for arrays. Must be the final parameter.
- **Ambiguity:** Overloading that forces the compiler to guess which widening path to take results in a compile error.

---

## Glossary

| Term | Definition |
|------|-----------|
| **Stack Frame** | A block of memory pushed to the call stack to store a method's local state during execution. |
| **Varargs** | Variable arguments syntax (`Type... name`) allowing zero or more arguments. |
| **Method Hiding** | When a subclass defines a static method with the same signature as a static method in the superclass. |
| **Side Effect** | When a method modifies state outside its local environment (e.g., mutating an object, writing to a database). |

---

## References

- [JLS §8.4: Method Declarations](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.4)
- [JLS §15.12.2: Compile-Time Step 2: Determine Method Signature](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.12.2)
- [Effective Java - Item 51: Design method signatures carefully](https://www.oreilly.com/library/view/effective-java/9780134686097/)
