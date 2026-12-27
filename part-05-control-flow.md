# Part 5 — Control Flow: Decisions, Loops, Branching & an Exceptions Primer

> **Prerequisites:** Parts 1–4.

### Overview

In Part 4, we deconstructed how the JVM evaluates expressions and manipulates data at the bit and bytecode levels. However, a program that only executes sequentially is merely a calculator. To build dynamic, state-driven backend systems, a program must make decisions, repeat operations, and alter its execution path based on runtime data.

This chapter covers **Control Flow** in three layers. Each construct starts with working examples (`if`/`else`, `switch`, `while`, `do-while`, `for`, `break`/`continue`), then the exact rules and traps, then mechanical execution. Going deeper, we will examine how high-level Java constructs (`if`, `switch`, `for`, `while`) are translated by `javac` into JVM bytecode jumps (`goto`, `ifeq`, `tableswitch`), how the Just-In-Time (JIT) compiler optimizes these loops, and how modern CPU architectures execute these branches using predictive pipelines.

### Learning Objectives

By the end of this chapter, you will be able to:
1. Write `if`/`else if`/`else` chains, classic and arrow `switch`, and `while`, `do-while`, `for` and for-each loops, and avoid the classic traps (missing braces, fall-through, off-by-one).
2. Trace the execution of Java control flow down to the JVM Program Counter (PC) and bytecode instructions.
3. Differentiate the internal mechanics and performance profiles of `tableswitch` versus `lookupswitch`.
4. Explain how the compiler desugars the enhanced `for` loop and why it impacts performance and memory.
5. Understand CPU branch prediction and how it dictates the performance of `if-else` statements in high-throughput loops.
6. Identify and resolve complex production bugs related to loop unrolling, stack overflows, and concurrent modifications.

### Formal Definitions

*   **Control Flow:** The order in which individual statements, instructions, or function calls are executed or evaluated by the JVM.
*   **Basic Block:** A straight-line code sequence with no branches in except to the entry and no branches out except at the exit.
*   **Branch Prediction:** A CPU-level optimization technique that attempts to guess the outcome of a conditional jump to keep the instruction pipeline full.
*   **Desugaring:** The process where the Java compiler translates high-level convenience syntax (syntactic sugar) into fundamental bytecode constructs.

### Core Concepts

*   At the hardware and bytecode level, there are no `if` statements or `while` loops; there are only conditional and unconditional jumps (gotos).
*   The JVM maintains a Program Counter (PC) register for every thread, dictating the exact memory address of the next bytecode instruction.
*   Control flow constructs are heavily optimized by the JIT compiler at runtime via Dead Code Elimination, Loop Unrolling, and Loop Invariant Code Motion.

---

## 1. Why Control Flow Exists

To understand control flow, we must look at how a CPU operates. A CPU fetches instructions from memory sequentially and executes them. Without control flow, a program would run from line 1 to line $N$ and terminate.

Early programming languages (and raw assembly) relied heavily on `GOTO` statements—unconditional jumps to arbitrary memory addresses. As systems grew complex, this resulted in "Spaghetti Code," making state management and debugging nearly impossible.

In 1968, Edsger W. Dijkstra published the famous paper *"Go To Statement Considered Harmful"*, birthing **Structured Programming**. Structured programming mathematically proved that any computable algorithm could be implemented using just three constructs:
1.  **Sequence:** Executing instructions in order.
2.  **Selection:** Branching based on a boolean condition (`if`, `switch`).
3.  **Iteration:** Repeating instructions until a condition is met (`while`, `for`).

Java enforces structured programming. It completely omits the `goto` keyword (though `goto` is reserved). However, under the hood, the JVM and the CPU still rely entirely on jumps. Java's control flow keywords are simply safe, human-readable abstractions over these low-level memory jumps.

---

## 2. The `if` Statement

The `if` statement evaluates a boolean expression. If `true`, the associated basic block executes.

#### Writing `if`, `else if` and `else`

```java
int marks = 72;
if (marks >= 90) {
    System.out.println("Grade A");
} else if (marks >= 75) {
    System.out.println("Grade B");
} else if (marks >= 50) {
    System.out.println("Grade C");
} else {
    System.out.println("Fail");
}
// prints: Grade C
```

- The condition in `( )` must be a `boolean`: a comparison such as `marks >= 90`, a `boolean` variable, or a combination using `&&`, `||` and `!` (Part 4).
- Java checks the conditions **from top to bottom** and runs only the **first** block whose condition is true. That's why the order matters: put `>= 90` before `>= 75`.
- `else if` and `else` are optional. A plain `if` with no `else` just skips its block when the condition is false.

**Always use braces**, even for one line. Without them, only the *next statement* belongs to the `if`, and indentation doesn't change that:

```java
int balance = 5000;
if (balance < 1000)
    System.out.println("Low balance");
    System.out.println("Sending alert");   // NOT part of the if: always runs
// prints: Sending alert
```

Two more traps:
- `if (x = 5)` is a compile error in Java (`int cannot be converted to boolean`), which is a nice safety net. With a `boolean` variable, though, `if (done = true)` compiles and is always true (Part 4, "Production Bugs").
- To compare **text**, use `a.equals(b)`, not `a == b`. `==` checks whether two variables point to the same object (Part 4 §8).


### Bytecode Translation

Consider a simple `if-else`:
```java
public int check(int a) {
    if (a > 10) {
        return 1;
    } else {
        return 0;
    }
}
```
The compiler translates this into inverted logic. It checks if the condition is *false* to jump over the `true` block:
```text
 0: iload_1           // Load 'a' onto stack
 1: bipush 10         // Push 10 onto stack
 3: if_icmple 8       // IF 'a' <= 10, JUMP to offset 8 (the else block)
 6: iconst_1          // (True block) Push 1
 7: ireturn           // Return
 8: iconst_0          // (Else block) Push 0
 9: ireturn           // Return
```

### CPU Branch Prediction

At the backend engineering level, `if` statements are not free. Modern CPUs use deep instruction pipelines (fetching, decoding, and executing multiple instructions simultaneously). When the CPU encounters a conditional branch (`if`), it doesn't know which path to load into the pipeline.

To solve this, the CPU uses a **Branch Predictor** to guess the outcome based on historical execution.
*   If the guess is correct, execution continues without stalling.
*   If the guess is wrong (a **Branch Misprediction**), the CPU must flush its entire pipeline and load the correct instructions, wasting 10 to 20 CPU cycles.

*PRODUCTION IMPLICATION:* If you are iterating over a massive dataset (e.g., 100 million records) and applying an `if` condition, sorting the dataset first makes the `if` condition highly predictable (e.g., 50 million `false` followed by 50 million `true`). This eliminates branch mispredictions and can make the loop execute up to 5x faster.

---

## 3. The `switch` Statement

The `switch` statement is designed for multi-way branching. While beginners view it as syntactic sugar for an `if-else-if` ladder, the JVM treats it entirely differently.

#### The classic `switch` statement

```java
int day = 3;
switch (day) {
    case 1:
        System.out.println("Monday");
        break;
    case 2:
        System.out.println("Tuesday");
        break;
    case 3:
        System.out.println("Wednesday");
        break;
    default:
        System.out.println("Some other day");
}
// prints: Wednesday
```

Java jumps to the matching `case` and runs statements **until it hits a `break`**. `default` runs when no case matches. If you forget a `break`, execution "falls through" into the next case:

```java
int level = 1;
switch (level) {
    case 1:
        System.out.println("level 1");
    case 2:
        System.out.println("level 2");
    case 3:
        System.out.println("level 3");
        break;
    default:
        System.out.println("default");
}
// prints: level 1, level 2, level 3 (one per line)
```

The value you switch on can be an `int`, `char`, `byte`, `short`, a `String`, or an enum (Part 26). It can't be a `long`, `float`, `double` or `boolean`.


### `tableswitch` vs `lookupswitch`

When `javac` compiles a `switch` statement on an integer (or `enum`/`char`/`byte`/`short`), it analyzes the density of the `case` values and chooses one of two bytecode instructions:

**1. `tableswitch` (O(1) Time Complexity)**
If the `case` values are contiguous or closely packed (e.g., 1, 2, 3, 5), the compiler generates a `tableswitch`. This creates a direct lookup table (an array of jump offsets) inside the bytecode. The JVM simply uses the switch variable as an index into this array to find the jump target instantly.

**2. `lookupswitch` (O(log n) Time Complexity)**
If the `case` values are sparse (e.g., 10, 1000, 100000), a lookup table would waste massive amounts of memory. Instead, the compiler generates a `lookupswitch`. This creates a sorted array of key-value pairs. The JVM performs a binary search at runtime to find the correct jump target.

### String in Switch

Java 7 introduced `switch` on `String`. How does this work if `tableswitch` only supports integers?
The compiler desugars a `String` switch into a two-step process:
1.  A `lookupswitch` on the `String.hashCode()` (which returns an `int`).
2.  Because hash collisions can occur, the target block performs an `.equals()` check to verify the exact String before executing the logic.

> **Try it yourself.**
>
> ```java
> String command = "stop";
> switch (command) {
>     case "start" -> System.out.println("Starting");
>     case "stop"  -> System.out.println("Stopping");
>     default      -> System.out.println("Unknown: " + command);
> }
> // prints: Stopping
> ```
>
> This uses the arrow form (`->`), explained below: no `break` needed and no fall-through. The matching is exact and case-sensitive, so `"Stop"` would go to `default`.


### Modern Switch Expressions (Java 14+)

Java 14 introduced switch *expressions*, which return a value and eliminate the notorious "fall-through" bug.

```java
// Traditional Statement (Prone to missing 'break')
int days;
switch (month) {
    case 2: days = 28; break;
    case 4: case 6: case 9: case 11: days = 30; break;
    default: days = 31;
}

// Modern Expression (Safe, Exhaustive, Arrow Syntax)
int days = switch (month) {
    case 2 -> 28;
    case 4, 6, 9, 11 -> 30;
    default -> 31;
};
```
*BACKEND Note:* Switch expressions require **Exhaustiveness**. The compiler forces you to cover every possible input (via `default` or exhaustive `enum` coverage). This eliminates an entire class of production bugs where unhandled states result in uninitialized variables.

> **Not taught yet.** `GOLD` and `SILVER` in the next example are **enum** constants (Part 26). Read `tier` as a variable that holds one fixed choice out of a list. `month` and `tier` are assumed to be declared earlier.


**Arrow vs colon form.** It is the *arrow* (`->`) form that removes fall-through, not the fact that the switch is an expression. Each arrow case runs exactly one expression, block, or `throw`. Both statements and expressions may use either form.

**`yield`:** when an arrow case of a switch *expression* needs several statements, use a block and `yield` the value:
```java
int fee = switch (tier) {
    case GOLD -> 0;
    case SILVER -> {
        int base = 50;
        yield base / 2;          // 'yield' returns a value from the switch expression
    }
    default -> 100;
};
```

**`null` selector:** a classic `switch` on a `null` String or enum throws `NullPointerException`. Since Java 21 you can add `case null ->` (Part 30).

---

## 4. Pattern Matching in `switch` (Forward Reference)

While we will cover this deeply in **Part 30: Pattern Matching** (with sealed classes in Part 29), it is useful to note that modern Java (Java 21+) has evolved `switch` from a simple value-comparator into a powerful type-checking and destructuring engine.

```java
String formatted = switch (obj) {
    case Integer i -> String.format("int %d", i);
    case Long l    -> String.format("long %d", l);
    case Double d  -> String.format("double %f", d);
    case String s  -> String.format("String %s", s);
    default        -> obj.toString();
};
```
This eliminates the need for verbose `if (obj instanceof Type)` ladders, pushing the type-checking logic down into highly optimized JVM instructions.

> **First time here?** This is a preview. `obj` is a variable of type `Object` that may hold an `Integer`, a `String`, and so on; `String.format` builds text from a template (Part 8). Come back after Part 30.


---

## 5. Loops: `while`, `do-while`, and `for`

Loops execute a basic block repeatedly based on a condition.

### The Execution Lifecycle

1.  **Initialization:** Setup loop variables (executed once).
2.  **Condition:** Evaluated before every iteration (except `do-while`, which evaluates after). If `false`, the loop terminates.
3.  **Body:** The logic executed.
4.  **Update:** Modifies the loop variables.


#### `while`: repeat while a condition is true

```java
int count = 3;
while (count > 0) {
    System.out.println("count = " + count);
    count--;                        // without this, the loop never ends
}
System.out.println("Lift-off!");
```

```text
count = 3
count = 2
count = 1
Lift-off!
```

Use `while` when you **don't know in advance** how many times to repeat. For example, here's how to count the digits of a number:

```java
int n = 4096, digits = 0;
while (n > 0) {
    n = n / 10;        // drop the last digit
    digits++;
}
System.out.println(digits);   // 4
```

### `while` vs `do-while`

*   `while`: Condition is checked *before* the body. The body may execute 0 times.
*   `do-while`: Condition is checked *after* the body. The body is guaranteed to execute at least 1 time.

*BACKEND Perspective:* `do-while` is rarely used in high-level business logic, but it appears in "try at least once" loops — input prompts, retry loops, and Compare-And-Swap retry loops (Part 54).

> **Try it yourself.**
>
> ```java
> int tries = 0;
> do {
>     tries++;
>     System.out.println("Attempt " + tries);
> } while (tries < 0);       // false from the start…
> // prints: Attempt 1        …but the body still ran once
> ```
>
> Note the semicolon after `while (…)` in a `do-while`: it's required there, and only there.


### The Traditional `for` Loop

The `for` loop is merely syntactic sugar for a `while` loop, grouping the Initialization, Condition, and Update into a single line for readability.

```java
for (int i = 0; i < 10; i++) {
    // body
}
```
Translates logically to:
```java
int i = 0;
while (i < 10) {
    // body
    i++;
}
```
*Scope Advantage:* The primary advantage of the `for` loop is variable scoping. The variable `i` exists only inside the loop, so it cannot be misused afterwards, and its name can be reused by the next loop. (Primitives like `i` are not garbage-collected — they simply stop existing when they go out of scope; the compiler can reuse the slot.)

One subtle difference from the `while` translation: in a `for` loop, `continue` jumps to the **update** step (`i++`), so the loop still advances. In the hand-written `while` version above, a `continue` placed before `i++` would skip the increment and loop forever.

> **Try it yourself: everyday for loops.**
>
> ```java
> for (int i = 1; i <= 5; i++) {        // 1 to 5
>     System.out.print(i + " ");
> }
> // 1 2 3 4 5
>
> int sum = 0;
> for (int i = 1; i <= 100; i++) {      // add up 1..100
>     sum += i;
> }
> System.out.println(sum);              // 5050
>
> for (int i = 10; i >= 0; i -= 5) {    // count down in steps of 5
>     System.out.print(i + " ");
> }
> // 10 5 0
> ```
>
> **Nested loops**: the inner loop runs completely for every turn of the outer loop.
>
> ```java
> for (int row = 1; row <= 3; row++) {
>     for (int col = 1; col <= row; col++) {
>         System.out.print("* ");
>     }
>     System.out.println();             // new line after each row
> }
> ```
>
> ```text
> *
> * *
> * * *
> ```
>
> **Off-by-one** is the classic loop bug. `i < 5` runs 0,1,2,3,4 (5 times), while `i <= 5` runs 6 times. Before you run a loop, check its first value, its last value and how many times it repeats.


---

## 6. The Enhanced `for` Loop (For-Each)

Introduced in Java 5, the enhanced `for` loop provides a clean syntax for iterating over Arrays and Collections. However, it is purely syntactic sugar. The JVM has no concept of a "for-each" loop; the compiler (`javac`) **desugars** it into lower-level constructs.

A senior engineer must understand exactly what the compiler generates, because it dictates performance and memory allocation.

### Desugaring Arrays

When iterating over a primitive or object array, the compiler translates the enhanced `for` loop into a standard, index-based `for` loop.

```java
int[] numbers = {1, 2, 3};
for (int num : numbers) {
    System.out.println(num);
}
```
**Compiler Translation:**
```java
int[] numbers = {1, 2, 3};
int[] $hiddenArray = numbers;
int $hiddenLength = $hiddenArray.length;
for (int $i = 0; $i < $hiddenLength; $i++) {
    int num = $hiddenArray[$i];
    System.out.println(num);
}
```
*Performance Note:* Iterating over an array using an enhanced `for` loop is exactly as fast as a traditional `for` loop. There is zero overhead.

> **Watch out.** The loop variable is a **copy** of each element, so changing it doesn't change the array:
>
> ```java
> int[] nums = {1, 2, 3};
> for (int x : nums) {
>     x = x * 10;               // changes the copy only
> }
> System.out.println(nums[0] + " " + nums[1] + " " + nums[2]);   // 1 2 3
> ```
>
> To change elements, use an index loop: `for (int i = 0; i < nums.length; i++) nums[i] *= 10;`. Arrays themselves are taught in Part 7.


### Desugaring Collections (The Iterator Overhead) — preview of Parts 33–34

*You haven't met collections yet; read this now for the idea and revisit it after Part 34.* When iterating over any object that implements the `java.lang.Iterable` interface (like `ArrayList`, `HashSet`), the compiler translates the loop into an `Iterator` pattern.

```java
List<String> names = new ArrayList<>();
for (String name : names) {
    System.out.println(name);
}
```
**Compiler Translation:**
```java
List<String> names = new ArrayList<>();
Iterator<String> $iterator = names.iterator();
while ($iterator.hasNext()) {
    String name = $iterator.next();
    System.out.println(name);
}
```
*BACKEND Implications:*
1.  **Object Allocation:** Calling `.iterator()` creates a small `Iterator` object. The JIT's escape analysis usually eliminates it in hot loops, so this rarely matters. If it ever does, an index-based loop (`names.get(i)`) is fine for `ArrayList` — but never for `LinkedList`, where each `get(i)` walks the list and the loop becomes $O(N^2)$.
2.  **ConcurrentModificationException:** Because the enhanced `for` loop hides the `Iterator`, you cannot call `$iterator.remove()`. If you attempt to remove an element from the collection inside an enhanced `for` loop using `names.remove(name)`, the hidden iterator will detect the structural modification and throw a `ConcurrentModificationException`.

---

## 7. `break`, `continue`, and `return`

These keywords alter the standard sequential flow of loops and methods.

### `break`

Terminates the *innermost* enclosing loop or `switch` statement immediately. The PC Register jumps to the first instruction following the loop block.

> **Try it yourself.**
>
> ```java
> for (int i = 1; i <= 100; i++) {
>     if (i % 7 == 0) {
>         System.out.println("First multiple of 7: " + i);
>         break;               // stop searching: we found it
>     }
> }
> // prints: First multiple of 7: 7
> ```


### `continue`

Skips the remaining statements in the current iteration of the *innermost* loop and jumps directly to the **Update** phase (in a `for` loop) or the **Condition** phase (in a `while` loop).

```java
for (int i = 1; i <= 5; i++) {
    if (i % 2 == 0) continue;   // skip even numbers
    System.out.print(i + " ");  // prints: 1 3 5
}
```

### `return`

Exits the current method entirely, popping the current frame off the Call Stack and returning control (and optionally a value) to the calling method.

*BACKEND Best Practice (Early Exit / Guard Clauses):*
Instead of deeply nesting `if` statements, senior engineers use `return` or `continue` to handle edge cases immediately. This keeps the "happy path" un-indented and highly readable.

> **Read the example first.** `User` is an example class, and `isActive()`, `hasPermission()` and `executeTask()` are methods on it. Classes and methods come in Parts 6 and 15. The shape is what matters here: check the bad cases first and `return`, so the main work isn't buried inside three levels of `if`.


```java
// BAD: Deep nesting
public void process(User user) {
    if (user != null) {
        if (user.isActive()) {
            if (user.hasPermission()) {
                executeTask(user);
            }
        }
    }
}

// GOOD: Guard Clauses (Early Exit)
public void process(User user) {
    if (user == null) return;
    if (!user.isActive()) return;
    if (!user.hasPermission()) return;
    
    executeTask(user); // Happy path is flat
}
```

---

## 8. Labels

Java allows you to label any statement, but labels are almost exclusively used with loops to allow `break` or `continue` to affect an *outer* loop from within an *inner* loop.

> **Not taught yet.** `matrix` and `grid` are 2D arrays (Part 7): `matrix[i][j]` is row `i`, column `j`. `int[] row : grid` walks the rows one at a time.


```java
OUTER_LOOP: for (int i = 0; i < 5; i++) {
    for (int j = 0; j < 5; j++) {
        if (matrix[i][j] == target) {
            System.out.println("Found!");
            break OUTER_LOOP; // Terminates both loops
        }
    }
}
```
A labelled `continue` skips to the next iteration of the *outer* loop:
```java
OUTER: for (int[] row : grid) {
    for (int cell : row) {
        if (cell < 0) continue OUTER;   // abandon this row, move to the next one
    }
    countValidRows++;
}
```
*DSA note:* labelled `break`/`continue` are genuinely handy in grid and matrix problems.

*Production Reality:* Labels are a remnant of older programming paradigms. They are rarely used in modern enterprise Java because deeply nested loops are usually a code smell indicating that the inner logic should be extracted into a separate, private method (where a simple `return` achieves the same result as a labeled break).

---

## 9. Recursion vs Iteration

Control flow can also be achieved by a method calling itself: **Recursion**.

### The Call Stack Mechanics

Every time a method is called, the JVM allocates a new **Stack Frame** on the thread's Call Stack. This frame holds the method's local variables, operand stack, and a reference to the constant pool.

*   **Iteration (`while`/`for`):** Reuses the same stack frame. Memory footprint is $O(1)$.
*   **Recursion:** Allocates a new stack frame for every call. Memory footprint is $O(N)$, where $N$ is the depth of the recursion.

### StackOverflowError

If a recursive function lacks a proper base case, or if the recursion depth exceeds the thread's stack size (commonly 512 KB–1 MB by default on 64-bit platforms, configurable with `-Xss` or by creating a `Thread` with a larger stack size), the JVM throws a `StackOverflowError` in that thread. Recursion itself is covered properly in Part 6.

*DSA note:* a recursive DFS on a 10⁵-node path graph can overflow the default stack. Convert it to an explicit stack (`ArrayDeque`, Part 38) or run the solver in `new Thread(null, task, "solver", 1 << 26)` to get a 64 MB stack.

### Tail-Call Optimization (TCO)

In languages like Scala or Kotlin, if the recursive call is the absolute last operation in the method (Tail Recursion), the compiler optimizes it into a `while` loop, preventing stack overflow.
**Java does not support Tail-Call Optimization.** Therefore, in backend Java engineering, iteration is almost always preferred over recursion for linear processing (like processing a list). Recursion is reserved for inherently hierarchical data structures (like traversing a Tree or a File System).

---

## 10. The Program Counter and Execution Flow

To understand how Java executes branches, you must understand the **Program Counter (PC) Register**.

Every thread in the JVM has its own PC Register. If the thread is executing a Java method, the PC Register contains the exact address of the JVM bytecode instruction currently being executed.

When an `if` statement or a `loop` is encountered, the JVM does not "evaluate a block." It evaluates a boolean expression and, based on the result, updates the PC Register to point to a new bytecode offset.

```text
JVM Execution Flow (Simplified)
+-------------------------+
| PC Register: Offset 4   | ---> [0] iload_1
+-------------------------+      [1] iconst_5
                                 [2] if_icmpge 9  <-- Conditional Jump
                                 [5] iconst_1
                                 [6] istore_2
                                 [7] goto 11      <-- Unconditional Jump
                                 [9] iconst_0     <-- Target of if_icmpge
                                 [10] istore_2
                                 [11] return      <-- Target of goto
```
*BACKEND Perspective:* When you write control flow, you are explicitly instructing the compiler on how to wire these `goto` and `if_icmp` (compare and jump) instructions. Poorly structured control flow results in excessive jumping, which thrashes the CPU's instruction cache.

---

## 11. Under the Hood: How the Compilers Rewrite Your Loops (optional on first reading)

The control flow you write in Java is not exactly the control flow the CPU executes. Both `javac` and the JIT compiler (especially C2) transform it.

### 1. Dead Code Elimination

**At compile time (`javac`):** if a condition is a compile-time constant, `javac` omits the unreachable branch from the bytecode entirely. This is deliberate "conditional compilation" (JLS §14.22):
```java
private static final boolean DEBUG = false;   // compile-time constant

if (DEBUG) {
    log.trace("Expensive string concatenation: " + obj);   // not even in the .class file
}
```
**At runtime (JIT):** the JIT also removes code whose results are never used, and branches that profiling shows are never taken (with deoptimization as a safety net if one is taken later).

### 2. Loop Unrolling

Checking the loop condition (`i < 1000`) and jumping back to the start of the loop costs CPU cycles. For small, predictable loops, the JIT compiler "unrolls" the loop, duplicating the body to reduce the jump overhead.

```java
// Source Code
for (int i = 0; i < 4; i++) {
    arr[i] = 0;
}

// JIT Unrolled Machine Code (Logical Equivalent)
arr[0] = 0;
arr[1] = 0;
arr[2] = 0;
arr[3] = 0;
```

### 3. Loop Invariant Code Motion (Hoisting)

If an expression inside a loop provably yields the same result on every iteration, the JIT moves it *outside* the loop.

```java
// Source Code
for (int i = 0; i < arr.length; i++) {
    int limit = width * height;     // invariant: width and height are locals, never changed in the loop
    if (arr[i] > limit) count++;
}

// JIT Optimized (Logical Equivalent)
int $hoisted = width * height;
for (int i = 0; i < arr.length; i++) {
    if (arr[i] > $hoisted) count++;
}
```
The JIT can only do this when it can **prove** the result cannot change — e.g., arithmetic on locals, or a call it has inlined and found side-effect-free. It will not hoist an arbitrary method call it cannot see through. If you know something is invariant, hoist it yourself: it is clearer and doesn't depend on the optimizer.

### 4. Safepoints and Long-Running Loops

Several JVM operations — some phases of garbage collection, deoptimization, taking a thread dump — need every application thread paused at a **safepoint**: a point where the JVM knows exactly which stack slots hold object references. Compiled code reaches safepoints by executing small *safepoint polls*, which the JIT places at method returns and on loop back-edges.

The historical problem: to make tight loops faster, C2 used to **omit polls from "counted loops"** — loops with an `int` counter and a known bound, like `for (int i = 0; i < n; i++)`. A counted loop running over a huge array for seconds could therefore delay a safepoint, and every *other* thread would sit paused waiting for it ("time to safepoint" latency). Loops with a `long` counter or an unknown bound were *not* counted loops, so they always polled.

Since JDK 10, **loop strip mining** (enabled by default with G1, ZGC and Shenandoah) splits long counted loops into chunks with a poll between chunks, so this is rarely a problem in modern Java. You can still see it on older JVMs or with non-default flags; `-XX:+UseCountedLoopSafepoints` forces polls everywhere.

---

## 12. Bytecode Deep Dive

Let's examine how a `while` loop translates to bytecode to prove that loops are just conditional jumps.

```java
public void loop() {
    int i = 0;
    while (i < 10) {
        i++;
    }
}
```
**Bytecode (`javap -c`):**
```text
 0: iconst_0          // Push 0 onto stack
 1: istore_1          // Store in local variable 1 (i = 0)
 2: goto 8            // JUMP to condition check at offset 8
 5: iinc 1, 1         // (Loop Body) Increment local variable 1 by 1
 8: iload_1           // (Condition) Load 'i'
 9: bipush 10         // (Condition) Push 10
11: if_icmplt 5       // IF 'i' < 10, JUMP back to offset 5 (Loop Body)
14: return            // Exit method
```
Notice the architecture: The JVM jumps *forward* to the condition check first. If the condition passes, it jumps *backward* to the body. This backward jump (`if_icmplt 5`) is the mechanical definition of a loop in the JVM.

---

## 13. CPU Perspective: Instruction Locality

Why are arrays and simple `for` loops so fast? **CPU Caches (L1/L2/L3).**

When the CPU fetches data from main memory (RAM), it doesn't fetch a single byte; it fetches a "Cache Line" (typically 64 bytes).
Because an array is a contiguous block of memory, iterating over it sequentially means the CPU fetches the next 16 integers into the ultra-fast L1 cache in a single operation. This is called **Spatial Locality**.

Conversely, iterating over a `LinkedList` requires following object references scattered randomly across the Heap. This causes **Cache Misses**, forcing the CPU to stall and wait for RAM, making `LinkedList` iteration drastically slower than `ArrayList` iteration on modern hardware, despite both being $O(N)$ time complexity.

---

## Exceptions Primer: `try`, `catch`, `finally`

Before going further you need just enough exception handling to read the examples in the next chapters (Parts 6–13 use it constantly). The full treatment is in Parts 23–24.

An **exception** is an object that represents an error. When something goes wrong — dividing an integer by zero, parsing `"abc"` as a number, reading a missing file — Java *throws* an exception. Normal execution stops at that point and the JVM looks for code that *catches* it. If nothing catches it, the thread terminates and the stack trace is printed.

```java
String input = "42x";
try {
    int n = Integer.parseInt(input);        // throws NumberFormatException
    System.out.println("Parsed: " + n);     // skipped when an exception is thrown above
} catch (NumberFormatException e) {
    System.out.println("Not a number: " + input);   // runs instead
} finally {
    System.out.println("Always runs");               // runs whether or not an exception occurred
}
// Output:
// Not a number: 42x
// Always runs
```

Key ideas for now:
- **`try`** wraps code that might fail; **`catch (Type e)`** handles a specific kind of exception; **`finally`** runs no matter what (used for cleanup).
- Exceptions are classes in a hierarchy. Catching `Exception` catches almost everything — fine in a quick demo, but in real code catch the most specific type you can handle.
- Some exceptions (**checked** ones, like `IOException`) *must* be caught or declared with `throws` on the method; the compiler enforces it. Others (**unchecked**, like `NumberFormatException`, `ArithmeticException`, `NullPointerException`, `ArrayIndexOutOfBoundsException`) usually signal bugs and need not be declared.
- Java 7's **try-with-resources** — `try (var in = new FileReader("a.txt")) { ... }` — closes the resource automatically. You'll see it in I/O examples.

Common exceptions you will meet in Parts 6–13:

| Exception | Typical cause |
|---|---|
| `ArithmeticException` | Integer division by zero |
| `ArrayIndexOutOfBoundsException` | `arr[arr.length]` or a negative index |
| `NullPointerException` | Calling a method or reading a field on `null` |
| `NumberFormatException` | `Integer.parseInt("abc")` |
| `StackOverflowError` | Infinite or too-deep recursion (an `Error`, not an `Exception`) |

---

## 14. Performance

When optimizing control flow, junior engineers often focus on micro-optimizations (like replacing `for` loops with `while` loops). Senior engineers focus on algorithmic complexity (Big-O) and CPU architecture.

### Streams vs. Loops

Java 8 introduced the Streams API (covered deeply in Part 47; preview only — you can skip this subsection on first reading). Streams provide a declarative control flow.
```java
// Imperative Loop
int sum = 0;
for (int num : list) {
    if (num > 10) sum += num;
}

// Declarative Stream
int sum = list.stream().filter(n -> n > 10).mapToInt(Integer::intValue).sum();
```
*Performance Reality:* For small datasets and simple primitive loops, a plain `for` loop is usually faster than a stream, because a stream builds a pipeline of objects and calls lambdas through interfaces (the JIT removes much, but not all, of that overhead). Parallel streams can help for large CPU-bound workloads but have real costs and pitfalls (Part 47).
*Rule of Thumb:* Use whichever is clearer. Streams shine for filter/map/group transformations; loops shine for index-based algorithms, early exits, and mutating state — which is why most DSA code uses loops.

### Premature Optimization

Do not manually unroll loops or attempt to outsmart the compiler. The C2 JIT compiler has decades of optimization heuristics built into it. Writing "clever" control flow often confuses the JIT compiler, preventing it from applying its own machine-code optimizations. Write clean, predictable, idiomatic Java.

---

## 15. Common Bugs

Control flow is the primary source of logical bugs in backend systems.

### 1. The Accidental Semicolon

Placing a semicolon immediately after a loop or `if` condition terminates the control flow construct prematurely. The subsequent block executes unconditionally.
```java
for (int i = 0; i < 10; i++); // Loop does nothing 10 times
{
    System.out.println("This prints exactly once, unconditionally.");
}
```

### 2. ConcurrentModificationException (preview — full explanation in Part 34)

As discussed in Section 6, modifying a collection while iterating over it with an enhanced `for` loop usually crashes the program.
```java
for (String user : users) {
    if (user.equals("admin")) {
        users.remove(user); // THROWS ConcurrentModificationException
    }
}
```
*Fix:* Use an explicit `Iterator` and call `iterator.remove()`, or use Java 8's `users.removeIf(u -> u.equals("admin"))`.

### 3. Switch Fall-Through

Forgetting a `break` in a traditional `switch` statement causes execution to "fall through" to the next case, regardless of the condition.
```java
switch (status) {
    case PENDING:
        processPending();
        // FORGOT BREAK!
    case APPROVED:
        processApproved(); // This executes even if status was PENDING!
}
```
*Fix:* Use modern Java 14+ switch expressions (`case PENDING -> processPending();`).

### 4. Infinite Loops via Overflow

If a loop counter overflows its data type, the termination condition may never be met.
```java
// Integer.MAX_VALUE is 2147483647
for (int i = 0; i <= Integer.MAX_VALUE; i++) {
    // When i reaches MAX_VALUE, i++ overflows to -2147483648.
    // It is still <= MAX_VALUE. This loop runs forever.
}
```

---

## 16. Production Engineering & Backend Perspective

In enterprise backend engineering (e.g., Spring Boot microservices), raw `for` loops and `if` statements are often abstracted away by higher-level architectural patterns.

### Control Flow in Spring Boot

*   **Servlet Filters / Interceptors:** Instead of writing massive `if-else` blocks to check authentication on every controller method, Spring uses the **Chain of Responsibility** pattern. A request flows through a series of Filters. If a filter fails (e.g., invalid JWT token), it uses early return control flow to reject the request before it ever reaches your business logic.
*   **Validation:** Instead of `if (user.getAge() < 18) throw new Exception()`, backend engineers use Jakarta Bean Validation (`@Min(18)`). The framework handles the control flow of validation via reflection.
*   **Retry Mechanisms:** Network calls to databases or other microservices fail transiently. Instead of writing complex `while` loops with `Thread.sleep()`, engineers use libraries like Resilience4j or Spring `@Retryable` to manage the control flow of failure recovery.

### State Machines

When an entity has complex lifecycle states (e.g., an Order moving from `CREATED` $\rightarrow$ `PAID` $\rightarrow$ `SHIPPED`), using `if-else` or `switch` statements scattered across the codebase leads to fragile systems. Senior engineers manage this control flow using the **State Pattern** or dedicated State Machine frameworks (like Spring State Machine) to enforce valid transitions.

---

## 17. Interview Notes (Q&A)

**Q1: Why does Java not support the `goto` statement?**
*Ideal Answer:* `goto` leads to unstructured, unmaintainable "spaghetti code." Java enforces structured programming using `if`, `for`, and `while`. However, at the bytecode level, the JVM still uses `goto` instructions to manage the Program Counter.

**Q2: What is the difference between `tableswitch` and `lookupswitch`?**
*Ideal Answer:* The compiler generates `tableswitch` for contiguous case values, allowing $O(1)$ array-index lookups. It generates `lookupswitch` for sparse case values, requiring an $O(\log N)$ binary search at runtime to save memory.

**Q3: Why might an enhanced `for` loop throw a `ConcurrentModificationException`?**
*Ideal Answer:* The compiler desugars the enhanced `for` loop into an `Iterator`. If you modify the underlying collection directly (e.g., `list.remove()`) instead of using the iterator's remove method, the iterator detects the structural change via a `modCount` variable and throws the exception to prevent unpredictable behavior.

**Q4: Does Java support Tail-Call Optimization (TCO)?**
*Ideal Answer:* No. Unlike functional languages, the JVM does not automatically optimize tail-recursive methods into `while` loops. Deep recursion in Java will eventually result in a `StackOverflowError`. Iteration is preferred for linear processing.

**Q5: How does branch prediction affect `if` statements in loops?**
*Ideal Answer:* CPUs pipeline instructions. If an `if` condition is unpredictable, the CPU frequently guesses wrong, flushes the pipeline, and wastes cycles. Sorting data before processing can make the `if` condition highly predictable, drastically improving loop performance.

**Q6: What does this print, and why?**
```java
int i = 0;
while (i < 3) {
    if (i == 1) continue;
    System.out.println(i);
    i++;
}
```
*Ideal Answer:* It prints `0` and then loops forever. When `i == 1`, `continue` jumps back to the condition *before* `i++` runs, so `i` never changes. In a `for` loop the update would still execute.

**Q7: Does the arrow form `case X ->` fall through?**
*Ideal Answer:* No. Each arrow case runs exactly one expression, block, or throw. Fall-through only exists in the colon form (`case X:`), in both switch statements and switch expressions.

---

## 18. Common Misconceptions

| Misconception | Reality |
| :--- | :--- |
| `switch` is always faster than `if-else`. | Only if compiled to `tableswitch`. A sparse `lookupswitch` ($O(\log N)$) might be slower than a short `if-else` chain. |
| Enhanced `for` loops are faster than traditional `for` loops. | They are identical for arrays. For collections they compile to an `Iterator` loop; the iterator allocation is usually removed by escape analysis, so performance is about the same as an index loop over an `ArrayList` (and far better than `get(i)` on a `LinkedList`). |
| `break` exits all nested loops. | `break` only exits the *innermost* enclosing loop unless a label is used. |
| The JVM executes the exact loop I wrote. | The JIT compiler aggressively rewrites loops using Unrolling, Hoisting, and Dead Code Elimination. |
| Recursion is more efficient than iteration. | In Java, recursion is less efficient due to Stack Frame allocation overhead and lack of TCO. |

---

## 19. Best Practices

1.  **Use Guard Clauses:** Return early to avoid deeply nested `if` statements. Keep the happy path flat.
2.  **Prefer Enhanced `for` Loops:** Use them for readability unless you specifically need the index or need to remove elements during iteration.
3.  **Use Switch Expressions:** In Java 14+, prefer switch expressions over statements to guarantee exhaustiveness and prevent fall-through bugs.
4.  **Avoid Labels:** Extract deeply nested loops into separate methods and use `return` instead of labeled breaks.
5.  **Don't Outsmart the Compiler:** Write idiomatic, readable loops. Let the JIT compiler handle unrolling and optimization.
6.  **Beware of Object Allocation in Loops:** Avoid instantiating objects (like `new BigDecimal()`) inside tight, high-frequency loops to prevent GC churn.
7.  **Use Streams for Data Pipelines:** Prefer the Streams API for complex filtering and mapping, but fall back to `for` loops for performance-critical, CPU-bound algorithms.

---

## 20. Quick Revision Summary

*   **Mechanics:** Control flow translates to `goto` and conditional jump bytecode instructions, updating the JVM's Program Counter.
*   **`if`:** Susceptible to CPU branch misprediction. Guard clauses improve readability.
*   **`switch`:** Compiles to $O(1)$ `tableswitch` (dense) or $O(\log N)$ `lookupswitch` (sparse). Modern switch expressions prevent fall-through.
*   **Loops:** `for` is syntactic sugar for `while`. Enhanced `for` desugars to an `Iterator` for Collections, risking `ConcurrentModificationException`.
*   **Recursion:** Allocates a new Stack Frame per call. Java lacks TCO; deep recursion causes `StackOverflowError`.
*   **JIT:** Optimizes control flow at runtime via Dead Code Elimination, Loop Unrolling, and Code Hoisting.
*   **Exceptions primer:** `try` / `catch` / `finally`; unchecked exceptions signal bugs, checked ones must be handled or declared (full story: Parts 23–24).

---

## 21. Glossary

| Term | Definition |
| :--- | :--- |
| **Program Counter (PC)** | A JVM register tracking the memory address of the next bytecode instruction to execute. |
| **Branch Prediction** | CPU optimization that guesses the outcome of an `if` statement to keep the instruction pipeline full. |
| **Desugaring** | The compiler translating high-level syntax (like enhanced `for`) into basic constructs (like `Iterator`). |
| **Loop Unrolling** | A JIT optimization that duplicates loop bodies to reduce the overhead of condition checking and jumping. |
| **Guard Clause** | An `if` statement at the top of a method that returns early if conditions are not met, flattening code. |

---

## 22. References

*   Java Language Specification (JLS): Chapter 14 - Blocks and Statements
*   JVM Specification: Chapter 3 - Compiling for the Java Virtual Machine
*   Effective Java (Joshua Bloch): Item 58 - *Prefer for-each loops to traditional for loops*
*   Edsger W. Dijkstra: *"Go To Statement Considered Harmful"* (Communications of the ACM, 1968)
