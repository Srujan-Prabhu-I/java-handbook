# Part 4 — Operators & Expressions

> **Prerequisites:** Parts 1–3.

### Overview
In Part 3 we met Java's primitive types. Data at rest is useless, though: programs must transform, compare, and combine values. That is what operators do.

> **Reading guide for beginners:** sections 1–15 are what every Java programmer must know. Sections 16–18 (bytecode, CPU perspective, performance) are "look under the hood" material — skim them now and return later. A few examples mention classes you haven't met yet (`String`, `Integer`, `AtomicInteger`); they are labelled with the part where they are taught.

This chapter covers **Operators** in three layers. Each topic starts with working examples you can run, then the exact rules, then what happens inside the JVM. Beyond everyday use, we will explore how the Java compiler (`javac`) translates expressions into bytecode, how the JVM manages the operand stack, the strict rules of Binary Numeric Promotion, and the hidden compiler casts that frequently cause silent data corruption in production systems.

### Learning Objectives
By the end of this chapter, you will be able to:
1. Use the arithmetic, comparison, logical, assignment and bitwise operators correctly, and predict the result of everyday expressions such as `17 / 5`, `17 % 5` and `(double) total / count`.
2. Predict the exact evaluation order of complex expressions based on Java Language Specification (JLS) guarantees.
3. Explain the mechanical reasons behind Unary and Binary Numeric Promotion and why `byte + byte` results in an `int`.
4. Deconstruct the hidden type casts embedded within compound assignment operators (`+=`, `*=`).
5. Analyze how short-circuit logical operators (`&&`, `||`) translate to CPU branch instructions and affect pipeline prediction.
6. Utilize bitwise and shift operators for high-performance algorithmic optimizations and bitmasking.

### Formal Definitions
*   **Expression:** A combination of variables, operators, and method invocations that evaluates to a single value.
*   **Operand:** The data (variable, literal, or sub-expression) upon which an operator acts.
*   **Operator:** A symbol that instructs the compiler to perform a specific mathematical, relational, or logical operation.
*   **Side Effect:** An observable change in state (e.g., modifying a variable, writing to a file) that occurs during the evaluation of an expression.
*   **Evaluation Order:** The strict left-to-right sequence in which operands are evaluated, regardless of operator precedence.

### Core Concepts
*   Java inherited its operator syntax from C/C++ but intentionally removed undefined behaviors (e.g., evaluation order is strictly guaranteed in Java).
*   Operators do not execute in a vacuum; they operate on the JVM's **Operand Stack**.
*   Operator precedence dictates *which* operator binds to which operands, but it does *not* dictate the order in which those operands are evaluated.

---

## 1. Why Operators Exist

To understand operators, we must look at the evolution of computation. 

At the hardware level, a CPU's Arithmetic Logic Unit (ALU) performs basic instructions: adding registers, comparing memory addresses, and shifting bits. In raw assembly language, computation is verbose and imperative:
```assembly
LOAD R1, A
LOAD R2, B
ADD R1, R2
STORE R1, C
```
As programming languages evolved, they introduced **Expressions** to abstract these hardware instructions into human-readable mathematics: `C = A + B`. 

**Operators** are the lexical tokens that represent these hardware instructions. 

When Java was designed in 1995, it adopted the operator syntax of C and C++ to ensure familiarity for existing developers. However, C/C++ operators are notoriously dangerous; their evaluation order is compiler-dependent (leading to Undefined Behavior), and pointer arithmetic allows direct, unsafe memory manipulation. 

Java's architects retained the syntax but completely overhauled the semantics. Java guarantees strict left-to-right evaluation, enforces mandatory bounds checking, eliminates raw pointer arithmetic, and strictly defines numeric promotion rules. In Java, operators are safe, predictable abstractions over JVM bytecode instructions.

---

## 2. Expressions & Evaluation

An expression is a construct made up of variables, operators, and method invocations. The JVM's primary job during execution is **Expression Evaluation**.

### Pure Expressions vs. Side Effects
*   **Pure Expression:** Evaluates to a value without altering any state. (e.g., `a + b`).
*   **Expression with Side Effects:** Evaluates to a value *and* alters state. (e.g., `a++`, `b = 5`, `list.add(x)`).

### Evaluation Order (The Left-to-Right Guarantee)
In C++, the expression `foo() + bar()` might execute `bar()` before `foo()`. In Java, the JLS strictly guarantees that **operands are evaluated from left to right**. 

```java
int result = a() + b() * c();
```
Even though multiplication (`*`) has higher precedence than addition (`+`), the JVM will execute the methods in this exact order:
1. Execute `a()` and push the result to the operand stack.
2. Execute `b()` and push the result to the operand stack.
3. Execute `c()` and push the result to the operand stack.
4. Pop `c` and `b`, multiply them, and push the result.
5. Pop the multiplication result and `a`, add them, and push the final result.

*Backend Perspective:* This strict guarantee is crucial when operands have side effects. If `a()` modifies a database state that `b()` relies on, Java guarantees predictable, deterministic execution.

> **Try it yourself.** `a()`, `b()` and `c()` are **method calls** (methods are Part 6). Here each method prints its name, so you can watch the order:
>
> ```java
> public class Order {
>     static int a() { System.out.println("a() runs"); return 1; }
>     static int b() { System.out.println("b() runs"); return 2; }
>     static int c() { System.out.println("c() runs"); return 3; }
>
>     public static void main(String[] args) {
>         int result = a() + b() * c();
>         System.out.println("result = " + result);
>     }
> }
> ```
>
> ```text
> a() runs
> b() runs
> c() runs
> result = 7
> ```
>
> The calls run left to right (a, b, c), but the maths still follows precedence: 1 + (2 × 3) = 7.


---

## 3. Complete Operator Taxonomy

Java operators are categorized by their functionality and the number of operands they require (Unary, Binary, Ternary).

| Category | Operators | Purpose | Return Type |
| :--- | :--- | :--- | :--- |
| **Arithmetic** | `+`, `-`, `*`, `/`, `%` | Mathematical computation. | Numeric |
| **Unary** | `+`, `-`, `++`, `--` | Sign manipulation, increment/decrement. | Numeric |
| **Assignment** | `=`, `+=`, `-=`, `*=`, etc. | Assigns a value to a variable. | Type of left operand |
| **Relational** | `<`, `>`, `<=`, `>=` | Magnitude comparison. | `boolean` |
| **Equality** | `==`, `!=` | Equivalence comparison. | `boolean` |
| **Logical** | `&&`, `\|\|`, `!` | Short-circuit boolean logic. | `boolean` |
| **Bitwise** | `&`, `\|`, `^`, `~` | Raw binary manipulation. | Integer / `boolean` |
| **Shift** | `<<`, `>>`, `>>>` | Bit shifting (multiplication/division). | Integer |
| **Ternary** | `? :` | Conditional expression evaluation. | Inferred Type |
| **Type** | `instanceof`, `(Type)` | Type checking and casting. | `boolean` / Casted Type |

> **In plain words.**
>
> *Unary* operators take one operand (`-x`, `!done`), *binary* operators take two (`a + b`), and the only *ternary* operator takes three (`cond ? a : b`).


---

## 4. Arithmetic Operators

The five basic arithmetic operators (`+`, `-`, `*`, `/`, `%`) map directly to JVM bytecode instructions (e.g., `iadd`, `fmul`, `ddiv`).


#### The basics first

```java
System.out.println(17 + 5);      // 22
System.out.println(17 - 5);      // 12
System.out.println(17 * 5);      // 85
System.out.println(17 / 5);      // 3   (int / int: .4 dropped)
System.out.println(17 % 5);      // 2   (17 = 3 × 5 + 2)
System.out.println(17.0 / 5);    // 3.4 (a double operand)
```

The `/` on two `int`s is the most common beginner bug. It shows up when you compute an average:

```java
int total = 17, count = 5;
// cast first, then divide — or the int division already lost .4
System.out.println((double) total / count);   // 3.4
System.out.println((double) (total / count)); // 3.0
```

`%` is more useful than it looks: `n % 2 == 0` tests for even numbers, `n % 10` gives the last digit (`1234 % 10` is `4`), and `n / 10` drops it (`1234 / 10` is `123`).

For anything beyond these five operators, use the `Math` class (no import needed):

```java
Math.max(4, 9)    // 9
Math.min(4, 9)    // 4
Math.abs(-7)      // 7
Math.pow(2, 10)   // 1024.0  (always a double)
Math.sqrt(144)    // 12.0
```

Java has **no power operator**: `2 ^ 10` is XOR (see *Bitwise Operators* below), not "2 to the 10th".

### Overflow and Underflow
As noted in Part 3, Java prioritizes execution speed over mathematical safety for primitive integers. If an operation exceeds the maximum value of the data type, it silently wraps around according to Two's Complement arithmetic. It does **not** throw an exception.
```java
int max = Integer.MAX_VALUE;
int overflow = max + 1; // Result: -2147483648
```
*Production Fix:* In financial or critical backend systems, use `Math.addExact(a, b)`, which throws an `ArithmeticException` upon overflow.

> **How negative numbers are stored (two's complement).** Integers use **two's complement**. The leftmost bit is the sign bit, worth −2⁷ in a `byte` (−2³¹ in an `int`), and every other bit has its normal positive value. In 8 bits:
>
> | Bits | Value |
> |---|---|
> | `0000 0101` | 5 |
> | `0111 1111` | 127 (the largest byte) |
> | `1000 0000` | −128 (only the sign bit: −128) |
> | `1111 1011` | −5 (−128 + 123) |
> | `1111 1111` | −1 |
>
> To negate a number, **flip every bit and add 1**: 5 = `0000 0101` → flip → `1111 1010` → +1 → `1111 1011` = −5.
>
> This explains overflow. 127 + 1 carries into the sign bit and gives `1000 0000`, which is −128. Think of a car's odometer rolling from 999999 to 000000: the counter just keeps going round. In code, `(byte) (127 + 1)` is `-128`, and `Integer.toBinaryString(-5)` prints `11111111111111111111111111111011`, the same pattern spread over 32 bits.


### Integer vs. Floating-Point Division
*   **Integer Division:** Truncates towards zero. `10 / 3` evaluates to `3`.
*   **Floating-Point Division:** Follows IEEE-754 (Part 10). `10.0 / 0.0` evaluates to `Infinity`.
*   **Negative operands:** integer division truncates toward zero, so `-7 / 2` is `-3` (not `-4`).
*   **Division by Zero:** Integer division by zero (`10 / 0`) throws an `ArithmeticException`. Floating-point division by zero does not.

> **What it looks like.**
>
> ```text
> Exception in thread "main" java.lang.ArithmeticException: / by zero
> 	at Ops.main(Ops.java:53)
> ```
> An *exception* stops the program and names the line that failed. Exceptions are introduced in Part 5 and covered fully in Parts 23–24.


### Modulo vs. Remainder (`%`)
In mathematics, the modulo operation always returns a positive result. In Java, the `%` operator is technically the **Remainder** operator. The sign of the result always matches the sign of the **dividend** (the left operand).
```java
int a = 10 % 3;   // 1
int b = -10 % 3;  // -1 (Matches sign of -10)
int c = 10 % -3;  // 1  (Matches sign of 10)
```
The identity `(a / b) * b + (a % b) == a` always holds.

**When you need a non-negative result** (array index wrapping, circular buffers, hashing, "day of week" math), use `Math.floorMod`, whose result has the sign of the *divisor*:
```java
int idx = -1 % 5;              // -1  → would crash as an array index
int ok  = Math.floorMod(-1, 5); //  4  → correct circular index
// Common DSA pattern for rotating an array: (i + k) % n is fine for k ≥ 0,
// but (i - k) needs Math.floorMod(i - k, n).
```

---

## 5. Numeric Promotion

This is one of the most misunderstood mechanics in Java. When evaluating arithmetic or bitwise expressions, the JVM rarely operates on `byte`, `short`, or `char` directly. It promotes them.

### Unary Numeric Promotion
When a unary operator (like `+`, `-`, or `~`) is applied to a `byte`, `short`, or `char`, the operand is implicitly widened to an `int`.
```java
byte b = 10;
// byte result = -b; // COMPILATION ERROR: -b evaluates to an int.
int result = -b;     // Correct.
```

### Binary Numeric Promotion
When two operands undergo a binary operation (`+`, `*`, etc.), the JVM applies the following rules in strict order:
1. If either operand is a `double`, the other is promoted to `double`.
2. Otherwise, if either operand is a `float`, the other is promoted to `float`.
3. Otherwise, if either operand is a `long`, the other is promoted to `long`.
4. **Otherwise, BOTH operands are promoted to `int`.**

```java
byte b1 = 10;
byte b2 = 20;
// byte b3 = b1 + b2; // COMPILATION ERROR!
int b3 = b1 + b2;     // Correct.
```
**Why does `byte + byte` return an `int`?**
This is a hardware and JVM architecture decision. The JVM's operand stack is designed around 32-bit (`int`) and 64-bit (`long`, `double`) slots. There is no `badd` (byte add) bytecode instruction in the JVM. 
When `b1 + b2` executes, the JVM:
1. Loads `b1` onto the stack, sign-extending it to a 32-bit `int` (`iload`).
2. Loads `b2` onto the stack, sign-extending it to a 32-bit `int` (`iload`).
3. Executes `iadd` (integer addition).
4. The result on the stack is a 32-bit `int`.

### Constant Expressions: The Exception to the Rule
```java
final byte b1 = 10;
final byte b2 = 20;
byte b3 = b1 + b2;   // COMPILES.

byte x = 10, y = 20;
// byte z = x + y;   // DOES NOT COMPILE.
```
Why does the first one compile? Promotion still happens — `b1 + b2` is still an `int` expression. But because `b1` and `b2` are `final` and initialized with constants, `b1 + b2` is a **compile-time constant expression** with the known value `30`. The JLS (§5.2) allows a constant `int` expression to be assigned to a `byte`, `short`, or `char` **if its value fits** in that type — the same rule that lets you write `byte b = 100;`. (`final byte b1 = 100, b2 = 100; byte b3 = b1 + b2;` fails, because 200 doesn't fit.) The compiler also *folds* the constant, emitting `bipush 30` instead of an addition.

---

## 6. Assignment Operators and Hidden Casts

The assignment operator (`=`) evaluates the expression on the right and stores it in the variable on the left. It also *returns* the assigned value, allowing chained assignments: `a = b = c = 5;`.


In everyday code, compound assignment is just a shortcut:

```java
int score = 10;
score += 5;   // score = score + 5  → 15
score -= 3;   // → 12
score *= 2;   // → 24
score /= 4;   // → 6
score %= 4;   // → 2
```

The part worth studying is the hidden cast, described below.

### Compound Assignment Operators
Java provides compound assignments (`+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `|=`, `^=`, `<<=`, `>>=`, `>>>=`) as syntactic sugar. 

However, they contain a dangerous, hidden compiler mechanic: **Implicit Narrowing Casts**.

According to the JLS (§15.26.2), the expression `E1 op= E2` is equivalent to:
`E1 = (Type_of_E1) ((E1) op (E2))`
**except that `E1` is evaluated only once.** That detail matters when `E1` has side effects: `arr[i++] += 5` increments `i` once, whereas `arr[i++] = arr[i++] + 5` would increment it twice and touch two different elements.

Consider this classic interview question:
```java
short s = 5;

// Snippet A:
s = s + 1; 

// Snippet B:
s += 1;
```
*   **Snippet A fails to compile.** `s + 1` undergoes Binary Numeric Promotion. `s` is promoted to `int`, `1` is an `int`. The result is an `int`. You cannot assign an `int` to a `short` without an explicit cast.
*   **Snippet B compiles perfectly.** The compiler translates it to `s = (short) (s + 1)`. 

**The Production Bug:**
Because compound assignments hide the cast, they hide overflow truncation.
```java
short capacity = 30000;
int incoming = 50000;

capacity += incoming; // Silently compiles.
System.out.println(capacity); // Output: 14464 (Data corrupted due to hidden cast)
```
*Backend Rule:* Never use compound assignment operators when the right-hand operand is of a wider type than the left-hand operand.

> **Why 14464?** 30000 + 50000 = 80000, which doesn't fit in a `short` (the maximum is 32767). The hidden `(short)` cast keeps only the low 16 bits, and 80000 − 65536 = **14464**. It's the same wrap-around as `(byte) 130` in Part 3, just with 16 bits instead of 8.


---

## 7. Increment & Decrement Operators

The increment (`++`) and decrement (`--`) operators add or subtract `1` from a numeric variable. They can be applied as a prefix (`++i`) or a postfix (`i++`). While the mathematical result is identical, the **evaluation order** and **return value** differ drastically.

### Prefix vs. Postfix Evaluation
*   **Prefix (`++i`):** The JVM increments the variable in memory, and then pushes the *new* value onto the operand stack to be used in the expression.
*   **Postfix (`i++`):** The JVM pushes the *original* value onto the operand stack, and then increments the variable in memory.

```java
int a = 5;
int b = a++; // b gets 5, a becomes 6
int c = ++a; // a becomes 7, c gets 7
```

### The `iinc` Bytecode Instruction
Unlike standard addition (`a = a + 1`), which requires loading the variable onto the stack, adding 1, and storing it back, the `++` operator compiles to a highly optimized JVM instruction: `iinc` (integer increment).

`iinc` modifies the variable *directly in the Local Variable Array*, bypassing the operand stack entirely.

```java
int i = 0;
i++; // Compiles to: iinc 1, 1 (Increment local variable at index 1 by 1)
```


> **First time here?** The next section is about **threads**: two pieces of code running at the same time. They arrive in Part 48. On a first read, remember just the headline, *`count++` is not safe when several threads share `count`*, and jump to "The Don't Do This Rule". Come back after Part 49.

### The Concurrency Trap (Why `++` is NOT Atomic) — preview of Part 49

Notice that `iinc` only exists for **local variables**. Local variables live in a single thread's stack frame, so they can never be shared between threads — `iinc` is never the source of a race.

The variables that *are* shared between threads are **fields** (instance or static). For a field, `count++` compiles to several bytecodes:
```text
aload_0          // push 'this'
dup
getfield count   // 1. READ the current value
iconst_1
iadd             // 2. MODIFY (add 1)
putfield count   // 3. WRITE the new value back
```
This is a *read-modify-write* sequence. Two threads can both read `5`, both compute `6`, and both write `6` — one increment is lost (a **race condition**). Even if the JIT turned it into a single machine `add` instruction, that instruction is not atomic across CPU cores unless it carries a lock prefix — which plain Java code never asks for.

*Fix:* use `synchronized` (Part 49), a lock (Part 53), or `AtomicInteger.incrementAndGet()` (Part 54), which uses a hardware compare-and-swap.

### The "Don't Do This" Rule
Because Java guarantees left-to-right evaluation, expressions like `foo(i++, ++i)` are perfectly legal and deterministic. However, they are universally banned in production codebases because they destroy readability. If an expression modifies the same variable more than once, extract it into separate statements.

---

## 8. Relational & Equality Operators

Relational operators (`<`, `>`, `<=`, `>=`) compare numeric magnitudes. Equality operators (`==`, `!=`) compare equivalence.

### Primitive vs. Reference Equality
*   **Primitives:** `==` compares the actual binary values stored in memory.
*   **References (Objects):** `==` compares the memory addresses (pointers). It checks if two references point to the exact same object on the Heap. It does **not** check logical equivalence.

```java
String s1 = new String("Java");
String s2 = new String("Java");

boolean isSameRef = (s1 == s2);      // FALSE (Different objects on Heap)
boolean isSameVal = s1.equals(s2);   // TRUE  (Logical equivalence)
```
*Cross-Reference:* As Part 9 (String Pool) explains, string literals are interned, so `"Java" == "Java"` happens to be `true`. Relying on `==` for object comparison is still a bug. Always use `.equals()` for content.

### Mixed Comparisons: Wrapper vs Primitive (preview of Part 17)
If **one** side of `==` is a primitive, the wrapper is **unboxed** and the *values* are compared:
```java
Integer big = 1000;
int prim = 1000;
System.out.println(big == prim);      // true  — numeric comparison after unboxing
Integer other = 1000;
System.out.println(big == other);     // false — two objects, reference comparison
Integer nothing = null;
// System.out.println(nothing == 0);  // NullPointerException during unboxing!
```

### Floating-Point Equality Quirks (IEEE-754)
As Part 10 explains in depth, comparing `float` or `double` with `==` is dangerous due to rounding error. Furthermore, IEEE-754 dictates two bizarre rules:
1.  **Positive and Negative Zero are equal:** `0.0 == -0.0` evaluates to `true`.
2.  **NaN is never equal to itself:** `Double.NaN == Double.NaN` evaluates to `false`.

### Wrapper Class Equality (The Caching Trap)
When comparing wrapper classes (`Integer`, `Long`), using `==` is a notorious source of intermittent bugs due to the JVM's Integer Cache.

```java
Integer a = 100;
Integer b = 100;
System.out.println(a == b); // TRUE (Cached object reused)

Integer x = 200;
Integer y = 200;
System.out.println(x == y); // FALSE (Outside cache range, new objects created)
```
*Backend Rule:* Never use `==` to compare Wrapper classes or `BigDecimal`. Always use `.equals()` or `.compareTo()`.

---

## 9. Logical Operators (Short-Circuiting)

Logical operators (`&&` AND, `||` OR, `!` NOT) evaluate `boolean` expressions. Their defining characteristic is **Short-Circuit Evaluation**.

### The Mechanics of Short-Circuiting
The JVM evaluates the left operand first. If the final result of the expression can be determined solely from the left operand, the right operand is **completely ignored and never executed**.

*   **`&&` (AND):** If the left operand is `false`, the entire expression must be `false`. The right side is skipped.
*   **`||` (OR):** If the left operand is `true`, the entire expression must be `true`. The right side is skipped.

> **Truth table.** Before short-circuiting, here is the plain logic:
>
> | `a` | `b` | `a && b` | `a \|\| b` | `!a` |
> |---|---|---|---|---|
> | true | true | true | true | false |
> | true | false | false | true | false |
> | false | true | false | true | true |
> | false | false | false | false | true |
>
> ```java
> int age = 20;
> boolean hasTicket = false;
> System.out.println(age >= 18 && hasTicket); // false
> System.out.println(age >= 18 || hasTicket); // true
> System.out.println(!hasTicket);             // true
> ```
>
> In the example below, `user` stands for any object and `isActive()` for a method on it (objects arrive in Part 15). What matters is the pattern: **test for `null` on the left**.


### NullPointerException Avoidance
Short-circuiting is heavily used in backend validation to prevent `NullPointerException`s.
```java
// SAFE: If user is null, the left side is false. 
// The JVM short-circuits, preventing the NPE on the right side.
if (user != null && user.isActive()) {
    process(user);
}
```

### CPU Branch Prediction and Performance
At the machine code level, `&&` and `||` translate to conditional jump instructions (`je`, `jne`). Modern CPUs use Branch Prediction to guess the outcome of these jumps. 

*Backend Optimization:* 
*   For `&&`, place the condition most likely to be `false` (or the computationally cheapest) on the **left**.
*   For `||`, place the condition most likely to be `true` (or the computationally cheapest) on the **left**.
This allows the expression to short-circuit as early as possible, saving CPU cycles and preventing pipeline flushes.

---

## 10. Bitwise Operators

Bitwise operators (`&`, `|`, `^`, `~`) manipulate the raw binary representation of integer primitives. While rarely used in standard business logic, they are mandatory for cryptography, network protocols, and high-performance data structures (like `HashMap`).

### The Operators
*   **`&` (Bitwise AND):** Returns `1` if both bits are `1`. Used for **Masking** (extracting specific bits).
*   **`|` (Bitwise OR):** Returns `1` if at least one bit is `1`. Used for **Setting** flags.
*   **`^` (Bitwise XOR):** Returns `1` if the bits are different. Used for toggling and cryptography.
*   **`~` (Bitwise NOT):** Inverts all bits (`0` becomes `1`, `1` becomes `0`).

> **Work it out in binary.** Write the numbers in binary and compare one column at a time. With 5 = `0101` and 3 = `0011`:
>
> ```text
>   0101        0101        0101
> & 0011      | 0011      ^ 0011
>   ----        ----        ----
>   0001 = 1    0111 = 7    0110 = 6
> ```
>
> `~5` is `-6`: flipping every bit is the first half of two's-complement negation (flip, then add 1), so `~x` is always `-x - 1`. Check all four with `System.out.println((5 & 3) + " " + (5 | 3) + " " + (5 ^ 3) + " " + (~5));`, which prints `1 7 6 -6`.


### Bitwise vs. Logical
If you use `&` or `|` on `boolean` operands, they act as logical operators, but **they do not short-circuit**. Both sides are always evaluated.
```java
// UNSAFE: The bitwise & forces evaluation of both sides.
// If user is null, this throws a NullPointerException.
if (user != null & user.isActive()) { ... } 
```

### Production Use Case: Bitmasking Permissions
Instead of storing 8 separate `boolean` columns in a database for user permissions, backend systems often store a single `byte` or `int`, where each bit represents a permission.

```java
final int READ    = 1; // 0001
final int WRITE   = 2; // 0010
final int EXECUTE = 4; // 0100

int userPermissions = READ | EXECUTE; // 0101 (Decimal 5)

// Check if user has WRITE permission using Bitwise AND
boolean canWrite = (userPermissions & WRITE) == WRITE; // (0101 & 0010) == 0000 (False)
```
This is compact, and several permissions can be checked with a single bitwise operation.

---

## 11. Shift Operators

Shift operators move the binary representation of an integer to the left or right. At the hardware level, these map directly to single-cycle CPU instructions (`shl`, `sar`, `shr`).

### `<<` (Left Shift)
Shifts bits to the left, filling the right with `0`s. 
Mathematically, `x << n` is equivalent to $x \times 2^n$.
```java
int val = 3;       // 00000011
int res = val << 2; // 00001100 (Decimal 12)
```

### `>>` (Signed Right Shift)
Shifts bits to the right. To preserve the mathematical sign (Two's Complement), it performs **Sign Extension**: it fills the left with `0`s if the number was positive, and `1`s if the number was negative.
For non-negative `x`, `x >> n` equals `x / 2ⁿ`. For **negative** `x` they differ: `>>` rounds toward negative infinity (floor), while `/` truncates toward zero.
```java
System.out.println(-7 >> 1);   // -4
System.out.println(-7 / 2);    // -3
```
*DSA note:* `mid = (lo + hi) >>> 1` is a common overflow-safe midpoint for non-negative indices (it treats the overflowed sum as unsigned); `lo + (hi - lo) / 2` is the most readable alternative.

### `>>>` (Unsigned Right Shift)
Shifts bits to the right, but **always fills the left with `0`s**, ignoring the sign bit. 
This operator is unique to Java (C/C++ use unsigned data types instead). It is vital for hashing algorithms where the 32 bits are treated as raw data, not as a mathematical integer.

> **See the difference.** `-1` is all 32 bits set to 1. Shift it right by 28:
>
> ```java
> System.out.println(-1 >>> 28);   // 15: zeros came in
> System.out.println(-1 >> 28);    // -1: sign bits came in
> ```


### The Modulo 32/64 Rule (Shift Masking)
What happens if you shift a 32-bit `int` by 35 positions? 
The JVM (and the underlying CPU) masks the shift amount to prevent wasted cycles. For an `int`, it only looks at the lowest 5 bits of the shift amount (`shiftAmount & 31`). 
Therefore, `x << 35` is executed by the JVM as `x << 3`.

---

## 12. Conditional (Ternary) Operator

The ternary operator (`? :`) is Java's only operator that takes three operands. It is a concise, expression-based alternative to the `if-else` statement.

```java
// Syntax: condition ? expressionIfTrue : expressionIfFalse;
int max = (a > b) ? a : b;
```

### Evaluation and Short-Circuiting
Like `&&` and `||`, the ternary operator short-circuits. The JVM evaluates the boolean condition first. Based on the result, it evaluates *only* the true-branch or *only* the false-branch. The unselected branch is completely ignored, meaning any side effects within it will not execute.

### The Numeric Promotion Trap
The compiler requires the entire ternary expression to have a single, deterministic return type at compile-time. If the true-branch and false-branch return different primitive types, the compiler applies **Binary Numeric Promotion** to the entire expression.

```java
int i = 10;
double d = 20.0;

// The condition is hardcoded to 'true'. 
// Logically, this should return the integer 10.
var result = (true) ? i : d; 
```
If you inspect `result`, its value is `10.0`, not `10`. 
*Why?* The compiler sees an `int` and a `double`. According to promotion rules, it forces the return type of the entire expression to `double`. At runtime, `i` is evaluated, implicitly cast to `10.0`, and returned. 
*Backend Implication:* This can cause severe precision bugs in financial applications. Always ensure both branches of a ternary operator return the exact same type.

### The Unboxing Trap (a favourite interview question)
When one branch is a primitive and the other a wrapper, the result type is the **primitive**, so the wrapper branch is unboxed — even if it is `null`:
```java
// Map/HashMap (preview — Part 39): a lookup table; get() returns null for a missing key
Map<String, Integer> stock = new HashMap<>();
boolean known = false;

Integer qty = known ? stock.get("apple") : 0;   // fine here: 0 is chosen
Integer bad = true  ? stock.get("apple") : 0;   // NullPointerException!
// stock.get(...) returns null; the expression type is int, so null.intValue() is called.

Integer safe = true ? stock.get("apple") : Integer.valueOf(0);  // both Integer → no unboxing → null
```

---

## 13. `instanceof` Operator

The `instanceof` operator checks if an object reference is an instance of a specific class, subclass, or interface. It evaluates to a `boolean`.

```java
if (obj instanceof String) {
    String s = (String) obj;
    System.out.println(s.length());
}
```

### Runtime Mechanics and Null Behavior
*   **Null Safety:** If the left operand is `null`, `instanceof` always returns `false`. It never throws a `NullPointerException`.
*   **Bytecode:** It compiles directly to the `instanceof` JVM instruction, which checks the object's Klass Pointer in the Heap against the target type in the Metaspace.
*   **Compile-Time Checks:** The compiler will reject the expression if it can prove the relationship is impossible (e.g., `String s = ""; if (s instanceof Integer)` will not compile because `String` and `Integer` are final classes in separate hierarchies).

### Pattern Matching (Forward Reference)
Java 16 introduced Pattern Matching for `instanceof`, eliminating the need for the redundant cast.
```java
if (obj instanceof String s) {
    // 's' is automatically cast and scoped to this block
    System.out.println(s.length());
}
```
*(This is covered deeply in Part 30: Pattern Matching).*

> **Words you haven't met yet.** `obj` here is a variable of type `Object`, a reference that can point to **any** object. Classes and `Object` come in Parts 15 and 21. The "Klass pointer" and "Metaspace" in the bullet above are JVM internals from Part 31; you can skip them now.


---

## The String Concatenation Operator `+`

`+` is overloaded: if **either** operand is a `String`, it means concatenation. Because `+` is left-associative, the result depends on where the first `String` appears:
```java
System.out.println(1 + 2 + "3");      // "33"   → (1 + 2) = 3, then 3 + "3"
System.out.println("1" + 2 + 3);      // "123"  → ("1" + 2) = "12", then "12" + 3
System.out.println("1" + (2 + 3));    // "15"   → parentheses force numeric addition first
System.out.println('a' + 'b');        // 195    → two chars are promoted to int (97 + 98)
System.out.println("" + 'a' + 'b');   // "ab"
System.out.println('a' + 1);          // 98
System.out.println((char) ('a' + 1)); // b      → common DSA idiom for shifting letters
```
`null` concatenates as the text `"null"`. How the compiler implements `+` (a `StringBuilder` up to Java 8, `invokedynamic` since Java 9) is covered in Part 8.

---

## 14. Type Casting

Casting forces the compiler to treat a variable as a different type. 

### Primitive Casting
*   **Implicit (Widening):** Safe. Moving from a smaller type to a larger type (e.g., `int` to `long`). The compiler handles it automatically.
*   **Explicit (Narrowing):** Dangerous. Moving from a larger type to a smaller type (e.g., `long` to `int`). You must explicitly use `(type)`. The JVM will silently truncate the higher-order bits, potentially corrupting the data or changing the sign.


> **Not taught yet.** Reference casting needs inheritance (a *subclass* is a more specific kind of its *superclass*, the way every `String` is also an `Object`). That's Part 19. Read this section as a preview; primitive casting above is the part you need now.

### Reference Casting
*   **Upcasting:** Safe. Casting a subclass to a superclass (e.g., `String` to `Object`). Implicit and always succeeds.
*   **Downcasting:** Dangerous. Casting a superclass to a subclass (e.g., `Object` to `String`). You must explicitly use `(type)`. 

*The `ClassCastException`:* When you downcast, the compiler trusts you. However, at runtime, the JVM executes a `checkcast` bytecode instruction. If the object on the Heap is not actually of the target type, the JVM throws a `ClassCastException`. Always guard downcasts with `instanceof`.

---

## 15. Operator Precedence & Associativity

This is the most critical section for reading complex code. 

**Precedence** determines which operator binds to its operands first when multiple operators are present. (e.g., `*` has higher precedence than `+`, so `2 + 3 * 4` is parsed as `2 + (3 * 4)`).

**Associativity** determines the binding order when operators have the *same* precedence.
*   **Left-to-Right:** Most operators (e.g., `a - b - c` is parsed as `(a - b) - c`).
*   **Right-to-Left:** Assignment and Unary operators (e.g., `a = b = c` is parsed as `a = (b = c)`).

### The Precedence Table (highest first)

| Level | Operators | Associativity |
|---|---|---|
| 1 | Postfix: `x++` `x--` | left → right |
| 2 | Unary: `++x` `--x` `+x` `-x` `~` `!`, cast `(type)` | right → left |
| 3 | Multiplicative: `*` `/` `%` | left → right |
| 4 | Additive: `+` `-` (and string `+`) | left → right |
| 5 | Shift: `<<` `>>` `>>>` | left → right |
| 6 | Relational: `<` `>` `<=` `>=` `instanceof` | left → right |
| 7 | Equality: `==` `!=` | left → right |
| 8 | Bitwise AND: `&` | left → right |
| 9 | Bitwise XOR: `^` | left → right |
| 10 | Bitwise OR: `\|` | left → right |
| 11 | Logical AND: `&&` | left → right |
| 12 | Logical OR: `\|\|` | left → right |
| 13 | Ternary: `? :` | right → left |
| 14 | Assignment: `=` `+=` `-=` `*=` `/=` `%=` `&=` `^=` `\|=` `<<=` `>>=` `>>>=` | right → left |
| 15 | Lambda: `->` | right → left |

Traps that follow from the table:
```java
// if (flags & MASK == 0) { }   // COMPILE ERROR: == binds tighter → flags & (MASK == 0) → int & boolean
if ((flags & MASK) == 0) { }      // correct — always parenthesize bitwise tests
int x = 1 << 2 + 1;               // 8, not 5: + binds tighter than << → 1 << 3
boolean b = !a == c;              // (!a) == c — unary ! binds tighter than ==
int y = a > b ? a : b + 1;        // a > b ? a : (b + 1)
```

### The Golden Rule: Precedence $\neq$ Evaluation Order
This is a massive interview trap. Precedence only dictates the *grouping* (the parentheses). It does **not** dictate the order in which the JVM evaluates the operands. As established in Section 2, **Java always evaluates operands strictly left-to-right.**

```java
int[] arr = {0, 0};
int i = 0;

// Precedence says: arr[i] = (i = 1)
// Evaluation order says: Evaluate the left operand (arr[i]) FIRST.
arr[i] = i = 1; 
```
*What happens?*
1. The JVM evaluates the left operand: `arr[i]`. Since `i` is currently `0`, it resolves to the memory address of `arr[0]`.
2. The JVM evaluates the right operand: `i = 1`. This assigns `1` to `i` and returns `1`.
3. The JVM performs the outer assignment: It writes `1` into the memory address resolved in step 1 (`arr[0]`).
Result: `arr[0]` is `1`, `arr[1]` is `0`, and `i` is `1`. 

If you assumed precedence dictated evaluation order, you would incorrectly guess that `i` becomes `1` first, and therefore `arr[1]` gets modified.

---

## 16. Compiler & Bytecode

Let's look at how the compiler translates a complex expression into stack operations.

```java
int a = 5;
int b = 10;
int c = a + (b * 2);
```
**Bytecode (`javap -c`):**
```text
 0: iconst_5          // Push 5 onto stack
 1: istore_1          // Pop and store in local variable 'a'
 2: bipush 10         // Push 10 onto stack
 4: istore_2          // Pop and store in local variable 'b'
 5: iload_1           // Push 'a' (5) onto stack
 6: iload_2           // Push 'b' (10) onto stack
 7: iconst_2          // Push 2 onto stack
 8: imul              // Pop 2 and 10, multiply, push 20
 9: iadd              // Pop 20 and 5, add, push 25
10: istore_3          // Pop 25 and store in local variable 'c'
```
Notice how the JVM uses a Last-In-First-Out (LIFO) operand stack. The operators (`imul`, `iadd`) take no arguments; they simply pop the top two values off the stack, perform the operation, and push the result back.

---

## 17. JVM & CPU Perspective

When writing expressions, senior engineers consider how the CPU will execute them.

*   **Branching:** Logical operators (`&&`, `||`) and the ternary operator (`? :`) compile to branch instructions (`ifeq`, `ifne`). If these branches are unpredictable, the CPU's branch predictor fails, causing pipeline stalls.
*   **Bitwise vs. Arithmetic:** Historically, bitwise shifts (`<<`) were faster than multiplication (`*`). Today, the JIT compiler automatically optimizes `x * 2` into `x << 1`. However, writing bitwise operations explicitly is still standard in low-level libraries (like `HashMap` hashing) to guarantee the optimization.
*   **Constant Folding:** The compiler evaluates expressions containing only constants at compile-time. `int x = 24 * 60 * 60;` compiles directly to `int x = 86400;`. It costs zero CPU cycles at runtime.

---

## 18. Performance

In backend engineering, readability almost always outweighs micro-optimization. 
Do not write `x = (x << 3) + (x << 1)` instead of `x = x * 10` to save a CPU cycle. The JIT compiler already performs this kind of strength reduction automatically. 

The only time operator performance matters is in:
1.  **Massive Loops:** Where branch misprediction on `&&` can cost milliseconds.
2.  **Cryptography/Hashing:** Where bitwise operations are mathematically required.
3.  **Concurrency:** Where non-atomic operators (`++`) cause race conditions, requiring memory barriers or CAS operations.

---

## 19. Production Bugs

1.  **The Assignment in Condition Bug:**
    ```java
    boolean isReady = false;
    // BUG: Used '=' instead of '=='. 
    // This assigns true to isReady, evaluates to true, and executes the block.
    if (isReady = true) { ... } 
    ```
2.  **The Hidden Cast Overflow:** Using `+=` with a larger right operand, silently truncating data (Section 6).
3.  **The Wrapper Equality Bug:** Using `==` to compare two `Integer` objects outside the -128 to 127 cache range, resulting in `false` even if their values are identical.
4.  **The Non-Atomic Increment:** Using `count++` in a multithreaded web server, resulting in lost updates and inaccurate metrics.

---

## 20. Backend Perspective

Operators are the invisible glue of backend frameworks:
*   **HashMap:** Uses bitwise AND (`&`) instead of modulo (`%`) to calculate array indices cheaply: `index = hash & (capacity - 1)` (Part 40).
*   **Spring Security ACL:** Stores permissions as bitmasks (`BasePermission`: READ = 1, WRITE = 2, CREATE = 4, DELETE = 8, ADMINISTRATION = 16).
*   **Feature flags & permission masks:** Systems sometimes pack several boolean flags (e.g., `isValid`, `isExpired`, `isLocked`) into one integer column or field using bitwise OR/AND.
*   **Concurrency:** `AtomicInteger` uses low-level hardware operators (Compare-And-Swap) to achieve thread-safe increments without the massive overhead of `synchronized` locks.

---

## 21. Interview Notes (Q&A)

**Q1: Why does `byte a = 1; byte b = 2; byte c = a + b;` fail to compile?**
*Ideal Answer:* Binary Numeric Promotion. The JVM promotes both `byte` operands to `int` before addition. The result is an `int`, which cannot be assigned to a `byte` without an explicit narrowing cast.

**Q2: What is the difference between `a = a + 1` and `a += 1`?**
*Ideal Answer:* `+=` contains a hidden, implicit cast to the type of the left operand. If `a` is a `short`, `a += 1` compiles to `a = (short)(a + 1)`. `a = a + 1` will fail to compile due to numeric promotion to `int`.

**Q3: Is `count++` thread-safe? Why or why not?**
*Ideal Answer:* No. On a shared field it is a read-modify-write sequence (`getfield`, `iadd`, `putfield`); two threads can read the same value and one update is lost. (The single-instruction `iinc` applies only to local variables, which are never shared between threads.) Use `AtomicInteger`, `synchronized`, or a lock.

**Q4: What do these print? `System.out.println(1 + 2 + "3");` and `System.out.println("1" + 2 + 3);`**
*Ideal Answer:* `33` and `123`. `+` is evaluated left to right; it is numeric addition until a `String` operand appears, after which it is concatenation.

**Q5: Why can `Integer x = flag ? map.get(k) : 0;` throw a `NullPointerException`?**
*Ideal Answer:* With one `int` branch and one `Integer` branch, the conditional expression has type `int`, so the `Integer` result is unboxed. If `map.get(k)` returns `null`, unboxing throws NPE. Make both branches `Integer` (e.g., `Integer.valueOf(0)`) or use `map.getOrDefault(k, 0)`.

**Q6: What is `-7 / 2`, `-7 % 2`, `-7 >> 1`, and `Math.floorMod(-7, 2)`?**
*Ideal Answer:* `-3`, `-1`, `-4`, `1`. Division truncates toward zero, `%` takes the sign of the dividend, `>>` floors, and `floorMod` takes the sign of the divisor.

**Q7: Does operator precedence determine evaluation order?**
*Ideal Answer:* No. Precedence determines grouping (which operator binds to which operands). Java guarantees strict left-to-right evaluation of operands, regardless of precedence.

**Q8: Why do we use `&&` instead of `&` for boolean logic?**
*Ideal Answer:* `&&` is a short-circuit operator. If the left side is false, the right side is not evaluated, preventing potential `NullPointerException`s and saving CPU cycles. `&` evaluates both sides unconditionally.

---

## 22. Common Misconceptions

| Misconception | Reality |
| :--- | :--- |
| `++` is an atomic operation. | On a shared field it is read-modify-write and can lose updates under concurrency. |
| `x >> 1` is always `x / 2`. | Only for non-negative `x`; for negatives `>>` floors and `/` truncates. |
| `%` always returns a non-negative number. | It takes the sign of the dividend. Use `Math.floorMod` for a non-negative result. |
| Precedence dictates evaluation order. | Operands are strictly evaluated left-to-right, regardless of precedence. |
| `==` compares object values. | `==` compares memory addresses (references). Use `.equals()` for values. |
| `%` is the mathematical modulo operator. | It is the Remainder operator. It can return negative numbers in Java. |
| `&` and `&&` do the same thing for booleans. | `&&` short-circuits. `&` evaluates both sides unconditionally. |
| `a += b` is exactly the same as `a = a + b`. | `+=` includes a hidden narrowing cast to the type of `a`. |
| The ternary operator always returns the type of the executed branch. | The compiler applies numeric promotion to the entire expression, potentially altering the return type. |

---

## 23. Best Practices

1.  **Use Parentheses:** Even if you know operator precedence, use parentheses to make the grouping explicitly clear to other developers.
2.  **Avoid Hidden Casts:** Never use compound assignments (`+=`) if the right operand is wider than the left operand.
3.  **Use `.equals()`:** Never use `==` for Objects, Strings, Wrappers, or BigDecimals.
4.  **Leverage Short-Circuiting:** Place null-checks on the left side of `&&` to guard the right side.
5.  **Optimize Branching:** Place the most likely to fail (or cheapest) condition on the left side of `&&`.
6.  **Avoid Side Effects in Expressions:** Do not write code like `arr[i++] = i`. It is legal but unreadable.
7.  **Use `AtomicInteger`:** For concurrent increments, never use `++`.
8.  **Match Ternary Types:** Ensure both branches of a ternary operator return the exact same type to prevent silent numeric promotion.

---

## 24. Quick Revision Summary

*   **Evaluation:** Java guarantees strict left-to-right evaluation of operands.
*   **Promotion:** `byte`, `short`, and `char` are promoted to `int` before arithmetic.
*   **Compound Assignment:** `+=` and `*=` contain hidden narrowing casts.
*   **Short-Circuiting:** `&&` and `||` skip the right operand if the result is determined by the left, preventing NPEs and saving CPU cycles.
*   **Equality:** `==` compares primitive values or object memory addresses.
*   **Bitwise/Shift:** Used for high-performance masking, hashing, and cryptography. `>>>` is Java's unique unsigned right shift.

---

## 25. Glossary

| Term | Definition |
| :--- | :--- |
| **Operand Stack** | The LIFO memory structure inside the JVM where operators pop operands and push results. |
| **Binary Numeric Promotion** | The JVM rule that widens smaller primitives to `int`, `long`, `float`, or `double` before binary operations. |
| **Short-Circuit Evaluation** | Bypassing the evaluation of the right operand in logical expressions if the left operand determines the final result. |
| **Constant Folding** | A compiler optimization that evaluates expressions containing only constants at compile-time. |
| **Sign Extension** | Filling the higher-order bits with `1`s when right-shifting a negative number to preserve its sign. |

---

## 26. References
*   Java Language Specification (JLS): Chapter 15 - Expressions
*   JVM Specification: Chapter 2.11 - Instruction Set Summary
*   Effective Java (Joshua Bloch): Item 60 - *Avoid float and double if exact answers are required*
