# Part 3 — Variables & Primitive Types

> **Prerequisites:** Parts 1–2.

---

## Overview

Every program operates on data, and every piece of data has a **type**. Types tell the compiler how much memory to allocate, what operations are valid, and how to interpret the raw bits stored in memory. Java's type system is divided into two fundamental categories: **primitive types** and **reference types** (covered in Parts 15 and 17).

Primitive types are Java's atomic building blocks — they hold single values directly in memory, without the overhead of objects. There are exactly **eight** primitive types in Java, and they have not changed since Java 1.0. Understanding their sizes, ranges, default values, and behavior is essential for writing correct, efficient code and for answering a reliable category of interview questions.

---

## Learning Objectives

- List all eight primitive types with their sizes and ranges
- Understand how variables work: declaration, initialization, scope
- Distinguish between local variables, instance variables, and class variables
- Know the default values for each type
- Understand type conversion: widening, narrowing, and casting
- Recognize type promotion rules in expressions

---

## Formal Definitions

### Variable
A **variable** is a named storage location in memory that holds a value of a specific type. It has a name (identifier), a type (determining what values it can hold), and a value (the data currently stored).

### Primitive Type
A **primitive type** is a built-in data type defined by the language itself. Primitive values are stored directly in the variable's memory location (on the stack for local variables) — they are **not objects** and have no methods, no fields, and no class hierarchy.

### Data Type
A **data type** classifies a value by defining: (1) the set of valid values, (2) the operations that can be performed on those values, and (3) the storage requirements.

### Literal
A **literal** is a source-code representation of a fixed value. For example, `42` is an `int` literal, `3.14` is a `double` literal, and `'A'` is a `char` literal.

---

## Core Concepts

### What is a Variable?

At the hardware level, memory is just an array of bytes. A variable gives a human-readable **name** to a specific memory location and constrains it to hold values of a specific **type**.

```java

int age = 25;
```

```
Memory:
┌──────────┐
│    25    │  ← 4 bytes at some address, named "age", type: int

└──────────┘
```

Three aspects of a variable:
1. **Declaration** — tells the compiler the name and type: `int age;`
2. **Initialization** — assigns a first value: `age = 25;`
3. **Combined** — both at once: `int age = 25;`

> **Try it yourself.** After a variable exists, you can **assign** it a new value. Write only the name this time, without the type, because the type is given once, when the variable is declared:
>
> ```java
> public class Variables {
>     public static void main(String[] args) {
>         int age = 25;                       // declare + initialize
>         System.out.println(age);
>         System.out.println("Age: " + age);  // + joins text and a value
>
>         age = 26;                           // assign a new value (no type this time)
>         System.out.println("Next year: " + age);
>
>         double height = 1.75;
>         char grade = 'A';
>         boolean isStudent = true;
>         String name = "Asha";               // String is not a primitive, but you'll use it everywhere
>         System.out.println(name + " " + height + " " + grade + " " + isStudent);
>     }
> }
> ```
>
> ```text
> 25
> Age: 25
> Next year: 26
> Asha 1.75 A true
> ```
>
> Two mistakes the compiler stops right away:
> - Declaring the same name twice in one method: `int total = 10; int total = 20;` gives `error: variable total is already defined in method main(String[])`.
> - Using a variable that was never declared: `error: cannot find symbol`.
>
> Note: `=` means **assign** (copy the right side into the left side), not "is equal to". Comparing uses `==` (Part 4).


### The Eight Primitive Types

Java has exactly **8 primitive types** organized into four categories:

#### Integer Types

| Type | Size | Range | Default | Use Case |
|------|------|-------|---------|----------|
| `byte` | 1 byte (8 bits) | −128 to 127 | `0` | Raw binary data, streams, saving memory in large arrays |
| `short` | 2 bytes (16 bits) | −32,768 to 32,767 | `0` | Rarely used; legacy APIs |
| `int` | 4 bytes (32 bits) | −2,147,483,648 to 2,147,483,647 (~±2.1 billion) | `0` | **Default choice** for integer values |
| `long` | 8 bytes (64 bits) | −9.2 × 10¹⁸ to 9.2 × 10¹⁸ | `0L` | Timestamps, large counts, IDs |

```java
byte  b = 127;           // max byte value
short s = 32_767;         // max short value (underscores for readability, Java 7+)
int   i = 2_147_483_647;  // max int value (Integer.MAX_VALUE)

long  l = 9_223_372_036_854_775_807L;  // max long — note the 'L' suffix
```

> **Why `int` is the default:** The JVM is optimized for 32-bit integer operations. `byte` and `short` are **promoted to `int`** in all arithmetic expressions. Use `byte`/`short` only when memory savings matter (e.g., large arrays) or when an API requires them.

> **Where do these ranges come from?** With *n* bits you can make 2ⁿ different patterns. Java splits them evenly between negative and non-negative numbers, so an *n*-bit integer holds −2ⁿ⁻¹ to 2ⁿ⁻¹ − 1. For `byte` that's 2⁸ = 256 patterns: −128 to 127, where 0 takes one of the non-negative slots. (The bit layout, *two's complement*, is explained in Part 4.)
>
> You don't need to memorise the numbers. Every type has a matching class that stores its limits:
>
> ```java
> System.out.println(Byte.MIN_VALUE + " to " + Byte.MAX_VALUE);       // -128 to 127
> System.out.println(Integer.MIN_VALUE + " to " + Integer.MAX_VALUE); // -2147483648 to 2147483647
> System.out.println(Long.MAX_VALUE);                                 // 9223372036854775807
> ```
>
> A whole-number literal is an `int` unless it ends in `L`, and that catches people out:
>
> ```text
> long population = 8000000000;     ->  error: integer number too large
> long population = 8_000_000_000L; ->  fine
> ```
>
> The variable is a `long`, but `8000000000` on its own is read as an `int`, and it doesn't fit.


#### Floating-Point Types

| Type | Size | Precision | Range | Default |
|------|------|-----------|-------|---------|
| `float` | 4 bytes (32 bits) | ~7 decimal digits | ±3.4 × 10³⁸ | `0.0f` |
| `double` | 8 bytes (64 bits) | ~15 decimal digits | ±1.7 × 10³⁰⁸ | `0.0d` |

```java
float  pi = 3.14159f;    // 'f' suffix required — without it, 3.14159 is a double

double e  = 2.718281828;  // double is the default for decimal literals
```

> **Critical:** Floating-point numbers are **approximations**, not exact values. `0.1 + 0.2 != 0.3` in floating-point. For exact decimal arithmetic (money, finance), use `java.math.BigDecimal`. IEEE 754 internals are covered in Part 10, `BigDecimal` in Part 11.

#### Character Type

| Type | Size | Range | Default |
|------|------|-------|---------|
| `char` | 2 bytes (16 bits) | 0 to 65,535 (Unicode characters) | `'\u0000'` (null character) |

```java
char letter = 'A';          // character literal
char unicode = '\u0041';    // Unicode escape for 'A'

char number = 65;           // integer value — also 'A' (ASCII/Unicode code point)
```

`char` is the **only unsigned** primitive type in Java. It stores Unicode UTF-16 code units.

#### Boolean Type

| Type | Size | Values | Default |
|------|------|--------|---------|
| `boolean` | Not precisely defined by JLS | `true` or `false` only | `false` |

```java
boolean isActive = true;

boolean hasPermission = false;
```

> **Size note:** The JLS does not specify the size of `boolean`. The JVM typically uses 1 byte for a `boolean` variable and 1 bit in a `boolean[]` array (implementation-dependent). You **cannot** cast an integer to boolean or vice versa — `boolean` is completely separate from the numeric types.

### Visualization of All Eight Types

```
                    Primitive Types (8)
                          │
          ┌───────────────┼───────────────┐
          │               │               │
       Numeric          char          boolean
          │            (2 bytes)     (true/false)
     ┌────┴────┐
     │         │
  Integer   Floating
     │         │
  ┌──┼──┐    ┌─┴──┐
  │  │  │    │    │
byte short  float double
(1)  (2)    (4)   (8)
  │         
  int  long
  (4)  (8)

(sizes in bytes)
```

> **What about String?** `String` (text such as `"Hello"`) is **not** one of the eight. It is a class, so a `String` variable holds a *reference* to an object (Parts 8 and 15). You can still use it like a simple value from day one: `String name = "Asha";`. Note the quotes: double quotes `"…"` are for a String, and single quotes `'A'` are for exactly one `char`.


### Variables by Scope

Java variables are classified by **where they are declared**:


> **Read the example first.** This example uses a whole class with `private` fields and a method, which come in Parts 15 and 18. For now, only notice **where** each variable is declared: directly inside the class (instance or static) or inside a method (local). "Heap" and "stack" are the two memory areas from Part 1. Part 6 shows the stack in action, and Part 31 covers both.

```java
public class Employee {
    // Instance variable (belongs to each object)
    // Stored on the HEAP (inside the object)
    // Gets default value if not initialized
    private String name;
    private int age;        // default: 0
    
    // Class/static variable (belongs to the class, shared by all instances)
    // One copy per class, not per object (HotSpot keeps it inside the class's Class object on the heap)
    // Gets default value if not initialized
    private static int employeeCount = 0;
    
    public void calculateBonus(int yearsWorked) {
        // Local variable (exists only during method execution)
        // Stored on the STACK
        // MUST be initialized before use — no default value
        double bonus = yearsWorked * 1000.0;
        
        // Compile error if used before initialization:
        // int x;
        // System.out.println(x);  ← ERROR: variable x might not have been initialized
    }

}
```

> **The exact error.**
>
> ```text
> Scope.java:4: error: variable x might not have been initialized
>         System.out.println(x);
>                            ^
> ```


| Variable Type | Where Declared | Where Stored | Default Value | Lifetime |
|--------------|---------------|-------------|---------------|----------|
| **Local** | Inside a method/block | Stack | **None** (must initialize) | Method/block execution |
| **Instance** | Inside a class, outside methods | Heap (with object) | Type default (0, null, false) | Object lifetime |
| **Static (Class)** | Inside a class with `static` | One copy per class (HotSpot: in the `Class` object on the heap) | Type default (0, null, false) | From class initialization until the class is unloaded (usually the whole run) |

### Default Values Table

| Type | Default Value |
|------|-------------|
| `byte` | `0` |
| `short` | `0` |
| `int` | `0` |
| `long` | `0L` |
| `float` | `0.0f` |
| `double` | `0.0d` |
| `char` | `'\u0000'` |
| `boolean` | `false` |
| Any reference type | `null` |

> **Critical rule:** Only instance and static variables get defaults. **Local variables have no default** — the compiler enforces initialization before use.

> **Block scope: where a local variable is visible.** A local variable exists from its declaration **to the closing `}` of the block it was declared in**. Outside that block, the name doesn't exist:
>
> ```java
> int total = 10;
> if (total > 5) {
>     int bonus = 2;                     // bonus lives only inside these braces
>     System.out.println(total + bonus); // 12: total is visible in inner blocks too
> }
> System.out.println(bonus);             // error: cannot find symbol
> ```
>
> To use a value after the block, declare the variable **before** the block. The `if` statement itself is taught in Part 5.


### Literals in Detail

```java
// Integer literals
int decimal     = 42;          // base 10 (default)
int binary      = 0b101010;    // base 2 — prefix 0b (Java 7+)
int octal       = 052;         // base 8 — prefix 0
int hexadecimal = 0x2A;        // base 16 — prefix 0x

// Underscores for readability (Java 7+)
long creditCard = 1234_5678_9012_3456L;
int million     = 1_000_000;

// Floating-point literals
double d1 = 3.14;             // standard
double d2 = 3.14e2;           // scientific notation = 314.0
double d3 = 0x1.0p10;         // hexadecimal float = 1024.0
float  f1 = 3.14f;            // float requires 'f' suffix

// Character literals
char c1 = 'Z';                // single character
char c2 = '\n';               // escape sequence (newline)
char c3 = '\u004A';           // Unicode escape ('J')

// Boolean literals
boolean t = true;

boolean f = false;
```

> **Escape sequences.** Some characters can't be typed directly inside quotes, so you write them with a backslash:
>
> | Write | Means |
> |---|---|
> | `\n` | new line |
> | `\t` | tab |
> | `\"` | a double quote inside a String |
> | `\'` | a single quote inside a `char` |
> | `\\` | one backslash |
>
> ```java
> System.out.println("Line one\nLine two");
> System.out.println("Quote:\" Backslash:\\");
> ```
>
> ```text
> Line one
> Line two
> Quote:" Backslash:\
> ```
>
> Watch out for the octal prefix: `052` is **42**, not 52, because a leading `0` means base 8. `System.out.println(052 + " " + 0b101010 + " " + 0x2A);` prints `42 42 42`.


**Underscore rules:** Cannot be placed at the beginning, end, or adjacent to a decimal point or type suffix:
```java
int invalid1 = _100;       // ✗
int invalid2 = 100_;       // ✗
float invalid3 = 3._14f;   // ✗
long invalid4 = 100_L;     // ✗

int valid = 1__000___000;  // ✓ (multiple underscores allowed)
```

> **In plain words.** A *suffix* is the letter after a number: `L` (long), `f` (float), `d` (double). Use a capital `L`, because a small `l` looks like the digit `1`.


---

## Deep Dive

### Type Conversion and Casting

#### Widening (Implicit) — Safe, No Data Loss
When assigning a smaller type to a larger type, Java converts automatically:

```
byte → short → int → long → float → double

              char ↗
```

```java
int i = 100;
long l = i;      // int → long: automatic (widening)

double d = l;    // long → double: automatic (widening)
```

> **Subtle trap:** `long` → `float` is considered widening (64-bit → 32-bit) because `float` can represent a *larger range* of values. However, precision may be lost because `float` has only ~7 significant digits.

```java
long bigNumber = 123_456_789_012_345L;
float f = bigNumber;  // Compiles (widening), but precision lost!

// f = 1.23456788E14 — last digits are wrong
```

> **What you actually see.** If you run this, `System.out.println(f)` prints `1.2345679E14`. Java prints the shortest decimal that identifies the float, which hides the damage. Print `(long) f` instead, and you get `123456788103168`, so the original `123456789012345` really did lose its last digits. (`E14` means "× 10¹⁴". Part 10 explains floating point.)


#### Narrowing (Explicit) — Requires Cast, Risk of Data Loss
When assigning a larger type to a smaller type, you must explicitly cast:

```java
double d = 3.99;
int i = (int) d;      // i = 3 (truncated, not rounded)

int big = 130;

byte b = (byte) big;   // b = -126 (overflow! 130 wraps around in 8-bit signed)
```

**Narrowing drops the high-order bits.** The value is not "clamped" — it wraps around.

> **Why 130 becomes −126.** `130` in binary is `1000 0010`, which fits in 8 bits. But in a `byte`, the leftmost bit means "negative", and its weight is −128. So the bits read as −128 + 2 = **−126**. A shortcut: if the value is too big, subtract 256.
>
> More casts to try:
>
> ```java
> System.out.println((int) 3.99);        // 3   — the fraction is cut off
> System.out.println((int) -3.99);       // -3  — cut toward zero, not rounded down
> System.out.println(Math.round(3.99));  // 4   — rounding is a separate method call
>
> char c = 'A';
> int code = c;                  // char -> int is widening: automatic
> char next = (char) (c + 1);    // c + 1 is an int, so going back to char needs a cast
> System.out.println(code + " " + next);   // 65 B
> ```


#### Type Promotion in Expressions

When different types appear in an expression, Java promotes smaller types to larger ones:

```java
byte a = 10;
byte b = 20;
// byte c = a + b;  // COMPILE ERROR! a + b promotes to int
int c = a + b;      // Correct — result is int

// Promotion rules:
// 1. byte, short, char → int (always, in any expression)
// 2. If any operand is long → result is long
// 3. If any operand is float → result is float

// 4. If any operand is double → result is double
```

```java
byte b = 10;
short s = 20;
char c = 'A';   // 65
int result = b + s + c;  // All promoted to int: 10 + 20 + 65 = 95

long l = 100L;
long result2 = b + l;    // b promoted to long: result is long

double d = 1.5;

double result3 = b + d;  // b promoted to double: result is double
```

> **The exact error.** Here is what `byte c = a + b;` reports:
>
> ```text
> error: incompatible types: possible lossy conversion from int to byte
>         byte c = a + b;
>                    ^
> ```
>
> "Possible lossy conversion" is how `javac` says "this needs a narrowing cast". Write `byte c = (byte) (a + b);` if you're sure the result fits.


### `var` — Local Variable Type Inference (Java 10+)

```java
var name = "Alice";       // inferred as String
var count = 42;           // inferred as int

var prices = new ArrayList<Double>();  // inferred as ArrayList<Double>
```

**Rules:**
- `var` can only be used for **local variables** with initializers (including `for`-loop variables and try-with-resources variables), and for lambda parameters (`(var a, var b) -> a + b`, Java 11+, useful when you want to add annotations)
- Cannot be used for fields, ordinary method parameters, or return types
- The type is still **static** — determined at compile time, not runtime
- `var` is not a keyword — it's a **reserved type name** (you can still have a variable named `var`)

```java
// These do NOT work:
var x;                    // ✗ no initializer — type unknown
var y = null;             // ✗ null has no type
var z = {1, 2, 3};        // ✗ array initializer — ambiguous type

// Instance/static fields:

// private var name = "Alice";  // ✗ var cannot be used for fields
```

> **Not taught yet.** `ArrayList` (Part 35), lambdas (Part 32) and try-with-resources (Part 23) appear in the rules above only as places where `var` is allowed. For now, `var` works on plain local variables, such as `var count = 42;`.


### `final` Variables (Constants)

```java
final int MAX_RETRIES = 3;
// MAX_RETRIES = 5;  // COMPILE ERROR: cannot assign to final variable

// Convention: constants use UPPER_SNAKE_CASE

public static final double PI = 3.141592653589793;
```

> **In plain words.** `public static final` on a class-level constant means: visible everywhere (`public`, Part 18), one shared copy (`static`, Part 15), and never changes (`final`). `Math.PI` in the JDK is declared exactly like this.


A `final` local variable can be initialized later (but only once):
```java
final int x;
if (condition) {
    x = 10;
} else {
    x = 20;
}

// Legal: the compiler proves x is "definitely assigned" exactly once on every path
```

**`final` vs "effectively final":** a variable *declared* `final` (like `x` above) is simply final. A variable that is **not** declared `final` but is never reassigned after initialization is called **effectively final**. The distinction matters later: lambdas and anonymous/local classes may only capture local variables that are final or effectively final (Part 32).

**Integer overflow (preview of Part 4):** integer types are stored in *two's complement*. When arithmetic exceeds the range, the value silently **wraps around** — no exception:
```java
int max = Integer.MAX_VALUE;   //  2147483647
int next = max + 1;            // -2147483648  (wraps to MIN_VALUE)
long safe = (long) max + 1;    //  2147483648  (widen BEFORE the arithmetic)
// int bad = 1_000_000 * 3_000;          // overflows int before assignment!
long ok = 1_000_000L * 3_000;            // 3,000,000,000 — the L makes it long arithmetic
```
This is one of the most common bugs in DSA solutions (sums, products, `mid = (lo + hi) / 2`). Use `long`, or `Math.addExact`/`Math.multiplyExact`, which throw `ArithmeticException` on overflow.

---

## Common Misconceptions

| Misconception | Reality |
|--------------|---------|
| "`boolean` is 1 bit" | The JLS doesn't define `boolean` size. JVMs typically use 1 byte. |
| "`float` and `double` are exact" | They are IEEE 754 approximations. `0.1 + 0.2 != 0.3`. Use `BigDecimal` for exact math. |
| "Local variables get default values" | No. Only instance and static variables get defaults. Local variables must be explicitly initialized. |
| "`char` stores ASCII characters" | `char` stores 16-bit Unicode (UTF-16). ASCII is a subset (0–127). |
| "`byte + byte` gives `byte`" | No. All integer arithmetic promotes `byte`/`short`/`char` to `int`. |
| "`var` makes Java dynamically typed" | No. `var` is compile-time type inference. The type is fixed at compilation. |

---

## Interview Notes

### Frequently Asked Questions

**Q: How many primitive types are there in Java? List them.**
> Eight: `byte` (1 byte), `short` (2), `int` (4), `long` (8), `float` (4), `double` (8), `char` (2), `boolean` (undefined size). They fall into four categories: integer, floating-point, character, and boolean.

**Q: What is the default value of a local variable?**
> Local variables have **no default value**. The compiler requires explicit initialization before use. Only instance variables and static variables receive default values (0, 0.0, false, null, '\u0000').

**Q: Why does `byte + byte` return `int`?**
> Java's type promotion rules dictate that `byte`, `short`, and `char` values are promoted to `int` before any arithmetic operation. This is because the JVM's instruction set is optimized for 32-bit integer operations — there are no bytecode instructions for byte or short arithmetic.

**Q: What is the difference between `float` and `double`?**
> `float` is 32-bit with ~7 decimal digits of precision; `double` is 64-bit with ~15 digits. `double` is the default for decimal literals. `float` requires an `f` suffix. Use `double` unless memory constraints require `float`.

**Q: Can you assign an `int` literal to a `byte` variable?**
> Yes, if the value is within `byte`'s range (-128 to 127). The compiler performs a compile-time narrowing conversion for constant expressions: `byte b = 100;` works, but `byte b = 200;` fails.

**Q: What is `var` in Java?**
> `var` (Java 10+) enables local variable type inference. The compiler determines the type from the initializer. It's purely syntactic sugar — the bytecode is identical. It cannot be used for fields, parameters, or return types.

---

## Best Practices

1. **Use `int` for integers** unless you have a specific reason for another type.
2. **Use `double` for decimals** — `float` is rarely needed.
3. **Use `BigDecimal` for money** — never use `float`/`double` for financial calculations.
4. **Use underscores** in numeric literals for readability: `1_000_000` instead of `1000000`.
5. **Always initialize local variables** at declaration when possible.
6. **Use `final` for values that shouldn't change** — it communicates intent and prevents bugs.
7. **Use `var` judiciously** — when the type is obvious from the right side: `var list = new ArrayList<String>()` is fine; `var result = service.process()` may be unclear.
8. **Prefer `long` over `int` for IDs and timestamps** — prevents overflow in long-running systems.

---

## Backend Perspective

### Primitive Types in Backend Engineering

**Database column mapping:**

| Java Type | SQL Type | JPA Annotation |
|-----------|----------|---------------|
| `int` / `Integer` | `INT` | Default mapping |
| `long` / `Long` | `BIGINT` | Preferred for primary keys |
| `double` / `Double` | `DOUBLE PRECISION` | Avoid for money |
| `boolean` / `Boolean` | `BOOLEAN` / `TINYINT` | Database-dependent |
| `BigDecimal` | `DECIMAL(p,s)` | **Use this for money** |

**Why `Long` for IDs in Spring Boot:**
```java
@Entity
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;  // Long, not int — IDs can exceed Integer.MAX_VALUE

}
```

**JSON serialization:** Jackson (Spring Boot's default JSON library) handles all primitives transparently. `boolean` maps to JSON `true`/`false`, integers to JSON numbers, etc.

**Performance note:** In high-throughput systems, using primitives (`int`, `long`) instead of wrappers (`Integer`, `Long`) avoids boxing overhead and reduces GC pressure. This matters in tight loops processing millions of requests.

---

## Quick Revision Summary

- Java has **8 primitive types**: `byte`, `short`, `int`, `long`, `float`, `double`, `char`, `boolean`
- Primitives store values **directly** (not references to objects)
- `int` and `double` are the **default** integer and floating-point types
- Floating-point is **approximate** — use `BigDecimal` for exact arithmetic
- `char` is **16-bit unsigned** (UTF-16 Unicode)
- `boolean` is **not numeric** — cannot be cast to/from integers
- **Local variables** have no default values — must be initialized
- **Instance/static variables** get type-specific defaults (0, false, null)
- **Widening** (small → large): automatic. **Narrowing** (large → small): requires explicit cast
- **Expression promotion**: `byte`/`short`/`char` → `int` in all arithmetic
- `var` (Java 10+) is compile-time type inference for local variables only
- `final` makes a variable unmodifiable after assignment

---

## Glossary

| Term | Definition |
|------|-----------|
| **Primitive Type** | One of eight built-in types that store values directly, not as objects |
| **Literal** | A source-code representation of a fixed value (e.g., `42`, `'A'`, `true`) |
| **Widening Conversion** | Automatic type conversion from a smaller to a larger type |
| **Narrowing Conversion** | Explicit type conversion (cast) from a larger to a smaller type |
| **Type Promotion** | Automatic widening during expression evaluation |
| **Local Variable** | A variable declared inside a method or block, stored on the stack |
| **Instance Variable** | A non-static field in a class, stored on the heap with the object |
| **Static Variable** | A field declared with `static`, shared across all instances |
| **Type Inference** | Compiler determining the type from context (`var`, Java 10+) |
| **Overflow** | When a value exceeds the range of its type, wrapping around |

---

## References

- [Primitive Data Types — dev.java](https://dev.java/learn/language-basics/variables/)
- [JLS §4.2: Primitive Types and Values](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html#jls-4.2)
- [JLS §5.1: Widening and Narrowing Conversions](https://docs.oracle.com/javase/specs/jls/se21/html/jls-5.html)
- [JEP 286: Local-Variable Type Inference (`var`)](https://openjdk.org/jeps/286)
