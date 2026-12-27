# Part 11 — BigDecimal & Exact Decimal Arithmetic

> **Prerequisites:** Parts 3, 4, 8 and 10. (BigDecimal is a class: you call methods on it, and it is immutable like String.)

---

## Overview

In Part 10, we established the mechanical realities of IEEE 754 floating-point arithmetic. We saw that binary floating-point types (`float`, `double`) are optimized for scientific computation, prioritizing execution speed and vast dynamic range over exact decimal representation. However, enterprise backend systems—specifically those handling financial transactions, tax calculations, and precise auditing—cannot tolerate the microscopic precision loss inherent to base-2 fractions.

This chapter introduces `java.math.BigDecimal`, Java's definitive solution for exact decimal arithmetic. We will deconstruct its internal representation, explore its performance trade-offs against primitive types, and establish the rigorous engineering standards required to use it safely in high-throughput production environments.

### Learning Objectives

By the end of this chapter, you will be able to:

1. Articulate the exact mechanical reasons why binary floating-point fails for monetary calculations.
2. Deconstruct the internal memory layout of a `BigDecimal` object (`unscaledValue`, `scale`, `precision`).
3. Defend the architectural choice of immutability in Java's exact math API.
4. Navigate the nuances of `RoundingMode` and `MathContext` in financial algorithms.
5. Prevent common production bugs related to `BigDecimal` equality, hashing, and constructor selection.
6. Use `BigInteger` for exact integers beyond the range of `long`.

### Formal Definitions

- **Exact Decimal Arithmetic:** A system of computation where base-10 fractions are represented without the approximation errors inherent to base-2 floating-point systems.
- **Unscaled Value:** An arbitrary-precision integer representing the significant digits of the number, ignoring the decimal point.
- **Scale:** A 32-bit integer representing the number of digits to the right of the decimal point.
- **Precision:** The total number of significant digits in the unscaled value.

### Core Concepts

- `BigDecimal` represents an immutable, arbitrary-precision signed decimal number.
- Its mathematical value is defined by the formula: $\text{unscaledValue} \times 10^{-\text{scale}}$.
- It decouples the *value* of a number from its *formatting* and *rounding behavior*, delegating the latter to `RoundingMode` and `MathContext`.

---

## 1. Why BigDecimal Exists

To understand `BigDecimal`, we must first understand why binary floating-point fails for decimal quantities like money.

### The Representation Error

As covered in Part 10, a `double` represents a number using a sign bit, an 11-bit exponent, and a 52-bit mantissa (fraction). Because the mantissa operates in base-2, it can only exactly represent fractions whose denominators are powers of 2 (e.g., 0.5, 0.25, 0.125).

The decimal value `0.1` (1/10) cannot be represented exactly in base-2, just as `1/3` cannot be represented exactly in base-10. It becomes an infinitely repeating binary fraction: `0.0001100110011...`

When the JVM stores `0.1` in a `double`, it **rounds** this infinite sequence to the nearest value that fits in 52 fraction bits. The stored value is actually `0.1000000000000000055511151231257827021181583404541015625` — slightly *more* than 0.1, which shows the rounding went up.

### Accumulated Error and Financial Consequences

In isolation, this microscopic error seems negligible. In a backend system processing millions of transactions, it adds up to real discrepancies.

Consider a daily interest calculation loop for a banking application:

```java
double balance = 10000.00;
double dailyInterestRate = 0.0001; // 0.01%

for (int day = 1; day <= 365; day++) {
    balance += (balance * dailyInterestRate);
}
```

Because the error compounds on every iteration, the final `balance` will drift from the mathematically exact value. In a financial system, a drift of even $0.01 across millions of accounts results in massive accounting discrepancies, failed audits, and regulatory fines.

> **What a real run shows.** Running the loop with `double` and again with `BigDecimal` gives:
>
> ```text
> double:      10371.724113025526
> BigDecimal:  10371.724113025519299020280170...   (1467 digits after 365 days!)
> rounded:     10371.72  (both, to 2 decimals)
> ```
>
> Two honest lessons come out of this:
> - After a year, one account is off by only about 0.000000000007, and both round to the same paise. The danger is scale: the same tiny error repeats across millions of accounts and operations, and exact checks such as `total == expected` or "debits equal credits" start failing.
> - Exact arithmetic has its own cost. Each multiplication adds 4 more decimal places, so the exact number keeps growing. Real systems round to a fixed scale at each step with `setScale` (§6.4), as the rules for that currency require.


**Enterprise Use Cases Demanding Exact Arithmetic:**

- **Banking & Credit Cards:** Ledger balances, compound interest, and minimum payment calculations.
- **Taxation (GST/VAT):** Statutory tax calculations require exact rounding to the nearest cent according to strict government legislation (often "Half Even" rounding).
- **Stock Trading:** Bid/ask spreads and fractional share allocations.
- **Currency Conversion:** Forex systems require exact precision up to 4 or 6 decimal places (pips).

`BigDecimal` exists because the enterprise cannot accept "close enough." It requires absolute, deterministic, base-10 mathematical correctness.


> **Your first BigDecimal program.** `BigDecimal` and `RoundingMode` live in `java.math`, so import them:
>
> ```java
> import java.math.BigDecimal;
> import java.math.RoundingMode;
>
> public class Money {
>     public static void main(String[] args) {
>         BigDecimal a = new BigDecimal("0.1");
>         BigDecimal b = new BigDecimal("0.2");
>         System.out.println(a.add(b));                    // 0.3 — exact
>
>         BigDecimal total = new BigDecimal("10");
>         total.add(new BigDecimal("5"));                  // result thrown away
>         System.out.println(total);                       // 10
>         total = total.add(new BigDecimal("5"));          // keep it
>         System.out.println(total);                       // 15
>     }
> }
> ```
>
> `BigDecimal` is immutable, just like `String` (Part 8): every operation returns a **new** object, so you must assign the result.

---

## 2. Historical Evolution

The problem of decimal representation is as old as computing.

1. **Early Mainframes (BCD):** Languages like COBOL utilized Binary-Coded Decimal (BCD), where each decimal digit is stored in a 4-bit nibble. This allowed exact base-10 arithmetic at the hardware level, but was highly inefficient for memory and CPU cycles compared to pure binary.
2. **IEEE 754 (1985):** Standardized binary floating-point, optimizing for scientific computing (C, C++, Fortran). Financial systems had to rely on custom libraries or integer arithmetic (storing cents instead of dollars).
3. **Java's Approach (1995+):** Instead of modifying the primitive type system or relying on hardware BCD (which is not universally supported across all CPUs), Java's architects introduced `java.math.BigDecimal`.
4. **Modern Enterprise Java:** `BigDecimal` was designed as an immutable, object-oriented software implementation of decimal arithmetic. It trades raw CPU speed and memory efficiency for absolute precision and platform independence.

---

## 3. Internal Representation

To master `BigDecimal`, you must understand how it achieves exactness without relying on the CPU's Floating Point Unit (FPU). It does this by separating the digits from the decimal point.

A `BigDecimal` is internally composed of three primary fields:

1. `int scale`: The number of digits to the right of the decimal point.
2. `int precision`: The total number of significant digits (cached for performance).
3. **The Unscaled Value:** The actual digits, stored as an integer.

### The `intCompact` Optimization

Prior to Java 1.5, the unscaled value was always stored as a `BigInteger` object. This caused massive memory overhead and garbage collection churn for small numbers.

Modern JVMs optimize `BigDecimal` using a `transient long intCompact` field.

- If the unscaled value fits in a `long` (anything except `Long.MIN_VALUE`, which is used as a marker — so up to about 18–19 digits), it is stored directly in the primitive `intCompact` field, and the `BigInteger intVal` reference may be null.
- Otherwise `intCompact` is set to the marker `Long.MIN_VALUE`, and the arbitrary-precision `BigInteger intVal` holds the digits.

(These are private implementation details of OpenJDK, useful for understanding performance — not something your code can or should rely on.)

### Memory Layout Example

Consider the decimal `123.45`.

```text
BigDecimal Object Layout (Value: 123.45)
+---------------------------------------+
| int scale       = 2                   |  -> Two digits after the decimal
| int precision   = 5                   |  -> Five total digits
| long intCompact = 12345               |  -> Fits in a long!
| BigInteger intVal = null              |  -> No object allocation needed
+---------------------------------------+

Mathematical Value = 12345 * 10^-2 = 123.45
```

Because `12345` is a standard integer, it is represented perfectly in binary. By tracking the `scale` separately, `BigDecimal` completely bypasses the fractional representation errors of IEEE 754.

---

## 4. Constructors and Instantiation

Choosing the correct way to instantiate a `BigDecimal` is one of the most heavily scrutinized details in a senior code review.

### 4.1 `new BigDecimal(double)` — The Anti-Pattern

**Never use this constructor unless you explicitly want the exact, corrupted binary representation of the double.**

```java
BigDecimal bad = new BigDecimal(0.1);
System.out.println(bad);
// Output: 0.1000000000000000055511151231257827021181583404541015625
```

*Why does this happen?* The `double` `0.1` is already corrupted by IEEE 754 before it is even passed to the constructor. The `BigDecimal` constructor faithfully translates that corrupted binary value into an exact decimal representation.



### 4.2 `new BigDecimal(String)` — The Standard

This is the safest and most predictable way to create a `BigDecimal`.

```java
BigDecimal good = new BigDecimal("0.1");
System.out.println(good); // Output: 0.1
```

*Internals:* The constructor parses the `String` character by character. It counts the characters after the decimal point to determine the `scale`, and parses the numeric characters into the `intCompact` or `BigInteger` unscaled value. No binary floating-point math is ever involved.

### 4.3 `BigDecimal.valueOf(double)` — The Safe Double Conversion

If you are forced to convert a `double` to a `BigDecimal`, use the static factory method `valueOf()`.

```java
double primitiveVal = 0.1;
BigDecimal safe = BigDecimal.valueOf(primitiveVal);
System.out.println(safe); // Output: 0.1
```

*Internals:* How does `valueOf` fix the corrupted `double`? If you look at the JDK source code, `BigDecimal.valueOf(double)` internally calls `Double.toString(double)`.

The `Double.toString()` algorithm is highly complex; it rounds the binary representation to the shortest decimal string that uniquely distinguishes it from adjacent `double` values. It effectively "hides" the IEEE 754 noise, returning `"0.1"`, which is then safely parsed by the `String` constructor.

---

## 5. Immutability and Thread Safety

`BigDecimal` is strictly immutable. Once instantiated, its `unscaledValue`, `scale`, and `precision` can never change. Every arithmetic operation (`add`, `multiply`, etc.) returns a completely new `BigDecimal` instance.

### Why Immutable?

1. **Thread Safety:** In highly concurrent financial systems (e.g., a payment gateway processing thousands of TPS), `BigDecimal` instances can be freely shared across threads without synchronization or `volatile` keywords.
2. **Predictability:** Passing a `BigDecimal` into a third-party tax calculation library guarantees that the original value cannot be maliciously or accidentally altered.
3. **Caching:** The JDK caches common values. `BigDecimal.ZERO`, `BigDecimal.ONE`, and `BigDecimal.TEN` are pre-instantiated static constants. Reusing them prevents unnecessary heap allocations.

### The Garbage Collection Trade-off

Immutability comes at a severe performance cost: **Object Churn**.

```java
BigDecimal sum = BigDecimal.ZERO;
for (int i = 0; i < 1_000_000; i++) {
    // Creates 1,000,000 intermediate BigDecimal objects!
    sum = sum.add(new BigDecimal("1.50"));
}
```

In this loop, 1,000,000 `BigDecimal` objects are allocated on the Heap, only to immediately become unreachable on the next iteration.

*Backend Perspective:* While modern JVM Garbage Collectors (like G1GC or ZGC) are highly optimized for short-lived object allocation (Young Generation), excessive `BigDecimal` math in tight loops will trigger frequent Minor GCs, increasing CPU overhead and latency. (We will discuss performance mitigation in Section 11).



---

## 6. Arithmetic Operations

Because `BigDecimal` is an object, Java does not allow operator overloading (you cannot use `+`, `-`, `*`, `/`). You must use method calls. While the syntax is verbose, the internal mechanics guarantee absolute precision.

### 6.1 Addition and Subtraction (`add`, `subtract`)

When adding two `BigDecimal` objects, the JVM cannot simply add their unscaled values unless their scales are identical.

```java
BigDecimal a = new BigDecimal("12.3");  // unscaled: 123, scale: 1
BigDecimal b = new BigDecimal("4.56");  // unscaled: 456, scale: 2

BigDecimal sum = a.add(b); // Result: 16.86
```

*Internals:*

1. The JVM detects a scale mismatch ($1 \neq 2$).
2. It aligns the scales by multiplying the unscaled value of `a` by $10^{(2-1)}$. `123` becomes `1230` (scale 2).
3. It performs integer addition: $1230 + 456 = 1686$.
4. It returns a new `BigDecimal` with unscaled value `1686` and scale `2`.


> **In plain words.**
>
> *Scale* is the number of digits after the decimal point (`12.3` has scale 1, `4.56` has scale 2). The *unscaled value* is the digits with the point removed (`123`, `456`). §3 introduced both.

### 6.2 Multiplication (`multiply`)

Multiplication is straightforward. The unscaled values are multiplied, and the scales are added.

```java
BigDecimal a = new BigDecimal("2.5"); // unscaled: 25, scale: 1
BigDecimal b = new BigDecimal("1.5"); // unscaled: 15, scale: 1

BigDecimal product = a.multiply(b);
// unscaled: 25 * 15 = 375
// scale: 1 + 1 = 2
// Result: 3.75
```

### 6.3 Division (`divide`) — The Danger Zone

Division is the most dangerous operation in the `BigDecimal` API. If the quotient has a non-terminating decimal expansion (e.g., $1 \div 3 = 0.3333...$), `BigDecimal` cannot represent it exactly.

If you call `divide()` without specifying a rounding behavior, and the result is non-terminating, the JVM will throw an `ArithmeticException`.

```java
BigDecimal a = BigDecimal.ONE;
BigDecimal b = new BigDecimal("3");

// throws ArithmeticException: Non-terminating decimal expansion; no exact representable decimal result.
// BigDecimal result = a.divide(b);

// SAFE: Specify scale and RoundingMode
BigDecimal safeResult = a.divide(b, 4, RoundingMode.HALF_UP);
// Result: 0.3333
```

*Backend Rule:* **Never** call `divide()` in production without explicitly providing a scale and a `RoundingMode` (or a `MathContext`).

### 6.4 `setScale`: Rounding a Value to a Fixed Number of Decimals

`setScale(newScale, roundingMode)` is the method you use most for money. It returns a new `BigDecimal` with exactly `newScale` digits after the decimal point.

```java
BigDecimal price    = new BigDecimal("19.99");
BigDecimal taxRate  = new BigDecimal("0.18");
BigDecimal rawTax   = price.multiply(taxRate);                  // 3.5982  (scale 4 = 2 + 2)
BigDecimal tax      = rawTax.setScale(2, RoundingMode.HALF_EVEN); // 3.60
BigDecimal total    = price.add(tax);                           // 23.59

new BigDecimal("2.5").setScale(0, RoundingMode.HALF_EVEN);      // 2
new BigDecimal("2.5").setScale(0, RoundingMode.HALF_UP);        // 3
new BigDecimal("1.234").setScale(2);                             // ArithmeticException: rounding necessary
new BigDecimal("1.2").setScale(3);                               // 1.200 — increasing scale never needs rounding
```

`setScale` with no rounding mode only succeeds when no digits are lost (it is equivalent to `RoundingMode.UNNECESSARY`). Use it as an assertion that a value already has the expected precision.

### 6.5 A Money Calculation, End to End

```java
// Split a bill of 100.00 between 3 people — and don't lose a cent.
BigDecimal bill   = new BigDecimal("100.00");
BigDecimal people = BigDecimal.valueOf(3);

BigDecimal share = bill.divide(people, 2, RoundingMode.DOWN);       // 33.33
BigDecimal remainder = bill.subtract(share.multiply(people));       // 0.01
// Give the remainder to the first person: 33.34, 33.33, 33.33
```
Rounding happens at well-defined points (here: each share), and the leftover is allocated explicitly. Real payment systems define these rules per currency and jurisdiction; `BigDecimal` gives you exact arithmetic to implement them.

### 6.6 Converting to Text: `toString` vs `toPlainString`

```java
new BigDecimal("1E+3").toString();       // "1E+3"   — scientific notation when the scale is negative
new BigDecimal("1E+3").toPlainString();  // "1000"
new BigDecimal("0.0000001").toString();  // "1E-7"
new BigDecimal("0.0000001").toPlainString(); // "0.0000001"
```
Use `toPlainString()` for anything a human or another system will parse (CSV exports, payment gateway payloads). `stripTrailingZeros()` can *produce* a negative scale (`new BigDecimal("100").stripTrailingZeros()` is `1E+2`), so combine it with `toPlainString()`.

### 6.7 Other Useful Methods
- `BigDecimal.valueOf(long unscaled, int scale)`: `valueOf(1999, 2)` is `19.99` — handy when amounts are stored as integer cents.
- `signum()`, `negate()`, `abs()`, `max()`, `min()`, `compareTo()`.
- `movePointLeft(n)` / `movePointRight(n)`: convert between units (cents ↔ dollars) without arithmetic error.
- `remainder(divisor)`, `pow(n)`, `sqrt(MathContext)` (Java 9+).
- `RoundingMode.UNNECESSARY`: throws if rounding would be required — useful to assert exactness.

### 6.8 `BigInteger` — Exact Integers of Any Size

`BigDecimal`'s unscaled value is a `java.math.BigInteger` — an immutable integer with as many digits as memory allows. Use it directly when values exceed `long` (≈ 9.2 × 10¹⁸): factorials and combinatorics, exact big products, cryptography, and "answer may be huge, print it exactly" problems.

```java
BigInteger a = new BigInteger("123456789012345678901234567890");   // from a String (any length)
BigInteger b = BigInteger.valueOf(42);                              // from a long
BigInteger sum = a.add(b), diff = a.subtract(b), prod = a.multiply(b);
BigInteger q = a.divide(b);                     // truncates toward zero, like int division
BigInteger r = a.remainder(b);                  // sign follows the dividend, like %
BigInteger m = a.negate().mod(b);               // always ≥ 0 (requires b > 0) — like Math.floorMod
BigInteger[] qr = a.divideAndRemainder(b);
a.pow(10); a.gcd(b); a.abs(); a.signum(); a.sqrt();   // sqrt: Java 9
a.compareTo(b) > 0; a.equals(b);                // equals is safe here: there is no scale (unlike BigDecimal)

BigInteger p = BigInteger.valueOf(1_000_000_007);
b.modPow(BigInteger.valueOf(1_000), p);         // (42^1000) mod p, fast
b.modInverse(p);                                // x such that 42·x ≡ 1 (mod p)
BigInteger.valueOf(97).isProbablePrime(20);     // probabilistic primality test

a.bitLength(); a.testBit(0); a.shiftLeft(3); a.and(b); a.or(b);
long safe = b.longValueExact();                 // ArithmeticException if it doesn't fit (longValue() silently truncates)

BigInteger fact = BigInteger.ONE;
for (int i = 2; i <= 50; i++) fact = fact.multiply(BigInteger.valueOf(i));   // 50! has 65 digits — fine
```
* **Immutable**, like `String` and `BigDecimal`: `a.add(b)` returns a new object; `a.add(b);` on its own does nothing.
* **Cost:** every operation allocates and works on an `int[]` of digits — far slower than `long`. In DSA, when a problem says "answer modulo 10⁹+7", stay in `long` and reduce after each step (Part 45); reach for `BigInteger` only when the exact huge value is required.
* **Detecting overflow without `BigInteger`:** `Math.addExact`, `Math.multiplyExact`, `Math.toIntExact` throw `ArithmeticException` instead of silently wrapping (Part 3).
* Constants: `BigInteger.ZERO`, `ONE`, `TWO` (Java 9), `TEN`.

---

## 7. Scale vs Precision

Understanding the difference between scale and precision is mandatory for formatting data for databases and APIs.

- **Precision:** The total number of significant digits (ignoring the decimal point and leading zeros).
- **Scale:** The number of digits to the right of the decimal point. (If scale is negative, the unscaled value is multiplied by $10^{-\text{scale}}$).

| Value | Unscaled Value | Scale | Precision |
| :--- | :--- | :--- | :--- |
| `123.45` | `12345` | `2` | `5` |
| `0.0012` | `12` | `4` | `2` |
| `1.200` | `1200` | `3` | `4` |
| `1.2E+3` | `12` | `-2` | `2` |

### Trailing Zeros and `stripTrailingZeros()`

Mathematically, `1.5` and `1.50` are equal. In `BigDecimal`, they are distinct objects with different scales.

When serializing data to JSON or storing it in a database, you often want to remove redundant trailing zeros to save bandwidth and normalize the data.

```java
BigDecimal val = new BigDecimal("1.5000");
System.out.println(val.scale()); // 4

BigDecimal stripped = val.stripTrailingZeros();
System.out.println(stripped); // "1.5"
System.out.println(stripped.scale()); // 1
```

*Internals:* `stripTrailingZeros()` repeatedly divides the unscaled value by 10 and decrements the scale until the unscaled value is no longer divisible by 10.

---

## 8. Rounding and `RoundingMode`

Because division and complex math (like tax calculations) often result in more decimal places than a currency supports, you must round. Java provides the `RoundingMode` enum to dictate exactly how discarded fractions affect the final digit.

### The Core Rounding Modes

1. **`UP`:** Always rounds away from zero. (e.g., `1.1` $\rightarrow$ `2`, `-1.1` $\rightarrow$ `-2`).
2. **`DOWN`:** Always rounds towards zero (truncation). (e.g., `1.9` $\rightarrow$ `1`, `-1.9` $\rightarrow$ `-1`).
3. **`CEILING`:** Always rounds towards positive infinity. (e.g., `1.1` $\rightarrow$ `2`, `-1.9` $\rightarrow$ `-1`).
4. **`FLOOR`:** Always rounds towards negative infinity. (e.g., `1.9` $\rightarrow$ `1`, `-1.1` $\rightarrow$ `-2`).
5. **`HALF_UP`:** Standard schoolhouse rounding. Rounds to the nearest neighbor. If equidistant (exactly `.5`), rounds UP. (e.g., `1.5` $\rightarrow$ `2`).
6. **`HALF_DOWN`:** Rounds to nearest neighbor. If equidistant, rounds DOWN. (e.g., `1.5` $\rightarrow$ `1`).

> **All the modes side by side.** Each value is rounded to a whole number with `new BigDecimal(v).setScale(0, mode)` (tested on JDK 25):
>
> | Mode | 2.5 | −2.5 | 1.6 | 1.1 | −1.1 |
> |---|---|---|---|---|---|
> | `UP` | 3 | −3 | 2 | 2 | −2 |
> | `DOWN` | 2 | −2 | 1 | 1 | −1 |
> | `CEILING` | 3 | −2 | 2 | 2 | −1 |
> | `FLOOR` | 2 | −3 | 1 | 1 | −2 |
> | `HALF_UP` | 3 | −3 | 2 | 1 | −1 |
> | `HALF_DOWN` | 2 | −2 | 2 | 1 | −1 |
> | `HALF_EVEN` | 2 | −2 | 2 | 1 | −1 |
>
> The `HALF_*` modes differ only on an exact tie (`.5`). Away from a tie, they all pick the nearest value.


### `HALF_EVEN` (Banker's Rounding)

This is the most important rounding mode for backend engineers. It rounds to the nearest neighbor. If equidistant (exactly `.5`), it rounds to the nearest **even** neighbor.

- `2.5` $\rightarrow$ `2` (2 is even)
- `3.5` $\rightarrow$ `4` (4 is even)

*Why do banks use this?* If you process millions of transactions using `HALF_UP`, every `.5` rounds up. Over time, this introduces a statistical bias, artificially inflating the total ledger balance. `HALF_EVEN` statistically distributes the rounding (half the time it rounds up, half the time it rounds down), minimizing cumulative error across massive datasets.

---

## 9. MathContext

While `RoundingMode` is applied to a specific operation (like `divide`), `MathContext` is an object that encapsulates both a **Precision** setting and a **RoundingMode**. It is used to enforce global arithmetic rules across complex calculations.

```java
// Enforce 5 digits of total precision, using Banker's Rounding
MathContext mc = new MathContext(5, RoundingMode.HALF_EVEN);

BigDecimal a = new BigDecimal("123.456");
BigDecimal b = new BigDecimal("0.12");

// The result will be strictly limited to 5 significant digits
BigDecimal result = a.multiply(b, mc);
// Exact: 14.81472
// Rounded to 5 precision: 14.815
```

*Backend Perspective:* `MathContext` is rarely used for standard currency (which relies on fixed scale, not fixed precision). It is primarily used in scientific, engineering, or cryptographic algorithms where you must limit the total number of significant digits to prevent memory exhaustion from infinitely expanding `BigInteger` unscaled values.

---

## 10. Equality and the `compareTo` Trap

This is the number one cause of `BigDecimal` bugs in production.

### The `equals()` Contract

In `BigDecimal`, the `equals()` method checks if both the **unscaled value** AND the **scale** are identical.

```java
BigDecimal a = new BigDecimal("2.0");
BigDecimal b = new BigDecimal("2.00");

boolean isEqual = a.equals(b); // FALSE!
```

Even though they are mathematically equivalent, they are not equal objects because `a` has a scale of 1, and `b` has a scale of 2.

### The `compareTo()` Solution

To compare the mathematical value of two `BigDecimal` objects, you must **always** use `compareTo()`. It normalizes the scales before comparing the unscaled values.

```java
// Returns 0 if mathematically equal, -1 if less than, 1 if greater than
boolean isMathEqual = (a.compareTo(b) == 0); // TRUE!
```


> **Not taught yet.** `HashSet`, `TreeSet` and `Set<BigDecimal>` come in Parts 33, 41 and 43. Read this as a preview, and keep the rule: **compare amounts with `compareTo(...) == 0`, never with `equals`.**

### The Collections Trap

Because `equals()` factors in scale, using `BigDecimal` as a key in a `HashMap` or an element in a `HashSet` is highly dangerous.

```java
Set<BigDecimal> set = new HashSet<>();
set.add(new BigDecimal("2.0"));
set.add(new BigDecimal("2.00"));

System.out.println(set.size()); // Output: 2
```

The `HashSet` relies on `equals()` and `hashCode()`. Because the scales differ, the hash codes differ, and the Set treats them as two distinct elements.

Conversely, `TreeMap` and `TreeSet` rely on `compareTo()` (if no custom Comparator is provided).

```java
Set<BigDecimal> treeSet = new TreeSet<>();
treeSet.add(new BigDecimal("2.0"));
treeSet.add(new BigDecimal("2.00"));

System.out.println(treeSet.size()); // Output: 1
```

*Backend Rule:* If you must use `BigDecimal` in hash-based collections, you must normalize them first using `stripTrailingZeros()`, or wrap them in a custom class that overrides `equals()` to use `compareTo()`.

---

## 11. Performance and Memory Characteristics

`BigDecimal` provides absolute precision at the cost of raw performance. A senior engineer must understand exactly what the JVM is doing under the hood to justify this trade-off.

### Memory Allocation

A primitive `double` consumes exactly 64 bits (8 bytes) of memory and lives on the Stack (if it is a local variable).

A `BigDecimal` object is significantly heavier. Even with the `intCompact` optimization (where the unscaled value fits in a `long`), the object header, the `int` fields for scale and precision, and the `long` field consume roughly 32 to 40 bytes of Heap memory per instance. If the number exceeds 18 digits, the `BigInteger` allocation adds another 40+ bytes.

### CPU and Escape Analysis

Primitive arithmetic (`+`, `*`) compiles to a few CPU instructions (bytecodes `dadd`, `dmul`; a handful of cycles each).

`BigDecimal` arithmetic requires method invocations, scale alignment logic, object instantiation, and potentially arbitrary-precision array manipulation inside `BigInteger`.

The JIT's **escape analysis** can sometimes eliminate the allocation of a temporary `BigDecimal` that never leaves a method (scalar replacement — the object is removed, not moved to the stack), but you cannot rely on this in complex financial workflows.

### The Trade-off

In micro-benchmarks, `double` arithmetic is roughly 100x to 1000x faster than `BigDecimal`. However, in a standard enterprise backend, the bottleneck is almost always database I/O or network latency, not CPU arithmetic. The safety of exact math far outweighs the nanosecond CPU cost.

---

## 12. Backend Engineering & Database Integration

When data leaves the JVM, it must be persisted correctly.

### JDBC and SQL Types

In relational databases (PostgreSQL, MySQL, Oracle), exact decimals are stored using the `DECIMAL(precision, scale)` or `NUMERIC(precision, scale)` column types.

- `DECIMAL(19, 4)` means the database will store up to 19 total digits, with exactly 4 digits after the decimal point.

When mapping this via JDBC or JPA/Hibernate, `BigDecimal` is the only correct Java type.

```java
@Entity
public class Transaction {
    // Maps to DECIMAL(19,4) in the database
    @Column(precision = 19, scale = 4)
    private BigDecimal amount;
}
```

### JSON Serialization (Jackson)

When exposing `BigDecimal` over a REST API, Jackson (the default JSON parser in Spring Boot) serializes it as a raw JSON number by default.

```json
{
  "amount": 123.45
}
```

**The JavaScript Trap:** If a frontend application (React/Angular) parses this JSON, JavaScript will parse it as an IEEE 754 `Number` (which is a `double`). The precision you fought so hard to protect in the backend is instantly destroyed in the browser.

*Backend Solution:* Always configure Jackson to serialize `BigDecimal` as a JSON String, forcing the frontend to handle it safely (e.g., using a JS library like `decimal.js`).

```java
@JsonFormat(shape = JsonFormat.Shape.STRING)
private BigDecimal amount;
```

---

## 13. Monetary Systems and JSR-354

While `BigDecimal` is the foundation of financial math, it only represents a *quantity*. It does not represent a *currency*. Adding `10.00 USD` to `5.00 EUR` using raw `BigDecimal` will result in `15.00`, which is a domain error.

In modern backend systems, `BigDecimal` is often wrapped in a domain object — for example a `record Money(BigDecimal amount, Currency currency)` whose methods refuse to add different currencies (Part 28 shows this "value object" pattern). The JDK itself only provides `java.util.Currency` (ISO codes and default fraction digits).

There is also a standard *specification*, **JSR-354 (Money and Currency API)**, with the `MonetaryAmount` interface and the `Money` / `FastMoney` classes. It is **not part of the JDK** (it was considered for Java 9 but never included); you add it as a library — the reference implementation is **Moneta** (`org.javamoney:moneta`). `Money` uses `BigDecimal` internally and enforces currency matching; `FastMoney` uses a scaled `long`.

---

## 14. Common Bugs and Pitfalls

1. **The `double` Constructor:** Using `new BigDecimal(0.1)` instead of `new BigDecimal("0.1")`.
2. **The `equals()` Trap:** Using `.equals()` instead of `.compareTo() == 0` for mathematical equality.
3. **Unbounded Division:** Calling `.divide()` without a `RoundingMode`, causing an `ArithmeticException` on repeating decimals.
4. **Ignoring Immutability:** Writing `amount.add(fee);` instead of `amount = amount.add(fee);`. The result of the addition is lost.
5. **Hash-Based Collections:** Using `BigDecimal` as a `HashMap` key without normalizing the scale first.

---

## 15. Engineering Decisions: The Matrix

When should you use which type?

| Type | Use Case | Pros | Cons |
| :--- | :--- | :--- | :--- |
| `double` | Scientific math, graphics, machine learning, analytics. | Very fast, minimal memory. | Precision loss. Unusable for money. |
| `long` (Cents) | High-performance trading, micro-transactions. | Fast, exact, no GC overhead. | Hard to read, manual decimal management, overflow risk. |
| `BigDecimal` | Enterprise banking, tax, general financial APIs. | Exact, arbitrary precision, standard. | Slow, high memory/GC overhead. |
| `JSR-354 Money` (library) | Multi-currency enterprise systems. | Type-safe currency math. | Heavier abstraction; external dependency (Moneta). |

---

## 16. Spring Boot Perspective

In a standard Spring Boot microservice:

- **DTOs:** Use `BigDecimal` annotated with `@JsonFormat(shape = Shape.STRING)`.
- **Validation:** Use Jakarta Bean Validation: `@DecimalMin(value = "0.01")` and `@Digits(integer = 10, fraction = 2)`.
- **JPA/Hibernate:** Map to `@Column(precision = 19, scale = 4)`.
- **Service Layer:** Perform all calculations using `BigDecimal` and apply `setScale(…, RoundingMode…)` at the points the business rules specify — often once at the end, but sometimes per line item (tax law frequently requires rounding each line). Decide this with the domain experts; don't guess.

---

## 17. Real Industry Examples

- **Stripe / PayPal:** APIs often accept amounts in the smallest currency unit (e.g., cents as integers) to avoid floating-point issues over the wire. However, internal tax and fee calculations (e.g., 2.9% + $0.30) are executed using `BigDecimal` to ensure exact fractional rounding before converting back to cents.
- **Stock Exchanges:** Matching engines use `long` for raw speed, but the clearing and settlement systems (which run asynchronously and require exact regulatory auditing) reconstruct the trades using `BigDecimal`.

---

## 18. Interview Notes (Q&A)

**Q1: Why not just use `double` for money?**

*Ideal Answer:* `double` uses base-2 IEEE 754 representation. It cannot exactly represent base-10 fractions like 0.1. This causes microscopic precision loss that compounds in loops, leading to financial discrepancies. `BigDecimal` stores the digits as an exact integer and tracks the decimal scale separately.

**Q2: What is the difference between `new BigDecimal(0.1)` and `new BigDecimal("0.1")`?**

*Ideal Answer:* The `double` constructor receives the already-corrupted binary representation of 0.1 and creates a `BigDecimal` of that exact corrupted value. The `String` constructor parses the characters directly, bypassing binary floating-point entirely, resulting in an exact 0.1.

**Q3: Why does `new BigDecimal("1.0").equals(new BigDecimal("1.00"))` return false?**

*Ideal Answer:* The `equals` method in `BigDecimal` checks both the unscaled value and the scale. Since the scales (1 and 2) differ, they are not equal objects. To check mathematical equality, you must use `compareTo() == 0`.

**Q4: What happens if you call `divide()` on 1 and 3 without a RoundingMode?**

*Ideal Answer:* It throws an `ArithmeticException`. `BigDecimal` requires an exact representation. Since 1/3 is a non-terminating decimal, it cannot be represented exactly. You must provide a scale and a `RoundingMode`.

**Q5: How do you round a `BigDecimal` to 2 decimal places?**

*Ideal Answer:* `value.setScale(2, RoundingMode.HALF_EVEN)` (or `HALF_UP`, depending on the business rule). `setScale(2)` without a rounding mode throws if digits would be lost.

**Q6: What do `new BigDecimal("2.50").scale()` and `.precision()` return, and is it equal to `new BigDecimal("2.5")`?**

*Ideal Answer:* Scale 2, precision 3. `equals` returns `false` (different scales); `compareTo` returns 0.

**Q7: Is JSR-354 (Money API) part of the JDK?**

*Ideal Answer:* No. It's a separate standard implemented by libraries such as Moneta. The JDK provides `BigDecimal` and `java.util.Currency`.

**Q8: Why might `BigDecimal.valueOf(0.1f)` surprise you?**

*Ideal Answer:* There is no `valueOf(float)`, so the `float` is widened to `double` first. The widened value is `0.10000000149011612`, and `valueOf(double)` faithfully returns that. Convert from a `String` (`new BigDecimal(Float.toString(f))`) if you start from a `float`.

**Q9: When do you use `BigInteger` instead of `long`?**

*Ideal Answer:* When exact integer values can exceed `long`'s range (≈ 9.2 × 10¹⁸) — large factorials, exact products, cryptographic math. It is immutable and much slower than `long`, so for "modulo 10⁹+7" problems you stay in `long` and reduce at each step; `Math.*Exact` methods detect overflow when you only need to know that it happened.

---

## 19. Common Misconceptions

| Misconception | Reality |
| :--- | :--- |
| `BigDecimal` is just a wrapper for `double`. | It is completely independent of `double`. It uses an integer (`intCompact` or `BigInteger`) and a scale. |
| `a.add(b)` modifies `a`. | `BigDecimal` is strictly immutable. It returns a new object. |
| `BigDecimal` is slow and should be avoided. | It is slower than primitives, but the CPU cost is negligible compared to DB/Network I/O. The safety is mandatory. |
| `HALF_UP` is the best rounding mode. | `HALF_EVEN` (Banker's Rounding) is standard in finance to prevent statistical bias over millions of transactions. |
| `valueOf(double)` is as bad as the `double` constructor. | `valueOf` is safe. It internally calls `Double.toString()`, which normalizes the IEEE 754 noise. |

---

## 20. Best Practices

1. **Always use the `String` constructor** or `BigDecimal.valueOf()`.
2. **Always use `compareTo()`** for equality checks.
3. **Always specify a `RoundingMode`** when calling `divide()`.
4. **Round deliberately:** round where the business rules say (often at the end, sometimes per line item), using `setScale` with an explicit `RoundingMode` — never by accident.
5. **Serialize as Strings** in JSON APIs to protect frontend clients from IEEE 754 corruption.
6. **Use `stripTrailingZeros()`** before using `BigDecimal` in hash-based collections (or avoid it entirely).
7. **Use `BigDecimal.ZERO`, `ONE`, `TEN`** constants to reduce GC pressure.

---

## 21. Quick Revision Summary

- **Problem:** IEEE 754 `double` cannot represent base-10 fractions exactly.
- **Solution:** `BigDecimal` separates the digits (unscaled value) from the decimal point (scale).
- **Internals:** Uses a `long intCompact` when the unscaled value fits in a `long` (about 18–19 digits), and `BigInteger` otherwise.
- **`BigInteger`:** immutable arbitrary-precision integers; `add`/`multiply`/`mod`/`modPow`/`gcd`; `equals` is safe (no scale); `longValueExact` to convert back safely.
- **Immutability:** Thread-safe, but creates object churn.
- **Equality:** `equals()` checks scale. `compareTo()` checks mathematical value.
- **Rounding:** Use `HALF_EVEN` for financial aggregates to prevent statistical bias.
- **Division:** Always provide a scale and `RoundingMode` to prevent `ArithmeticException`.
- **Rounding to cents:** `setScale(2, RoundingMode.HALF_EVEN)`; print with `toPlainString()`.
- **JSR-354** is a library (Moneta), not part of the JDK.

---

## 22. Glossary

| Term | Definition |
| :--- | :--- |
| **Unscaled Value** | The raw digits of the number, stored as an integer, ignoring the decimal point. |
| **Scale** | The number of digits to the right of the decimal point. |
| **Precision** | The total number of significant digits in the number. |
| **RoundingMode** | An enum dictating how discarded fractions affect the final digit. |
| **MathContext** | An object encapsulating a fixed precision and a RoundingMode. |
| **Banker's Rounding** | `HALF_EVEN`. Rounds to the nearest even neighbor if equidistant. |

---

## 23. References

- Oracle Java Documentation: `java.math.BigDecimal`
- Java Language Specification (JLS): Floating-Point Types
- Effective Java (Joshua Bloch): Item 60 — *Avoid float and double if exact answers are required*
- JSR-354: Java Money and Currency API
