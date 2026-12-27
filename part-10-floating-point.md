# Part 10 — Floating-Point Numbers & IEEE 754

> **Prerequisites:** Parts 3 and 4.

---

## Overview

In Part 3, we met the primitive types, including `float` and `double`. While integers (`int`, `long`) map cleanly to binary using Two's Complement, representing fractional numbers like `3.14` or `0.1` in binary is significantly more complex. The hardware must handle an infinite set of real numbers within a fixed 32-bit or 64-bit space. 

Java, like almost all modern programming languages, uses the **IEEE 754 Standard for Floating-Point Arithmetic** to represent `float` and `double`. Understanding IEEE 754 is not just theoretical computer science—it is the direct answer to why `0.1 + 0.2 != 0.3` in your code, why financial applications must never use `double`, and how the JVM represents Infinity and `NaN` (Not a Number).

This part is a deep dive into the bit-level anatomy of floating-point numbers.

---

## Learning Objectives

- Understand the problem of representing fractional numbers in fixed-width binary
- Deconstruct the IEEE 754 format: Sign, Exponent, and Mantissa (Significand)
- Differentiate between the memory layout of 32-bit `float` and 64-bit `double`
- Perform a manual translation of a decimal number to its IEEE 754 binary representation
- Understand the concept of the "Biased Exponent" and the "Implicit Leading 1"
- Identify special IEEE 754 values: Zero, Infinity, NaN, and Subnormals
- Explain floating-point precision loss and why `0.1 + 0.2` fails

---

## Formal Definitions

### IEEE 754 Standard
A technical standard established by the Institute of Electrical and Electronics Engineers (IEEE) in 1985 that defines how computers should represent and operate on floating-point numbers. It ensures predictability and consistency across different hardware architectures.

### Scientific Notation (Base-2)
A method of writing very large or very small numbers. In base-10, it looks like 1.5 × 10³. In binary (base-2), floating-point numbers are represented in the form: (-1)^sign × 1.mantissa₂ × 2^exponent.

### Mantissa (Significand)
The part of a floating-point number that contains its significant digits. In IEEE 754, it determines the *precision* of the number.

### Exponent
The part of the floating-point number that determines the *magnitude* or scale (how far the radix point is shifted).

### Biased Exponent
Instead of using Two's Complement to represent negative exponents, IEEE 754 adds a fixed constant (the "bias") to the actual exponent to ensure the stored exponent is always an unsigned positive integer. This simplifies hardware comparisons.

---

## Core Concepts


> **See the problem first.** Before the bit layout, run this and look at what Java prints:
>
> ```java
> System.out.println(0.1 + 0.2);          // 0.30000000000000004
> System.out.println(0.1 + 0.2 == 0.3);   // false
>
> double total = 0;
> for (int i = 0; i < 10; i++) total += 0.1;
> System.out.println(total);              // 0.9999999999999999
>
> System.out.println(1.1 * 3);            // 3.3000000000000003
> System.out.println(0.5 + 0.25 == 0.75); // true — these are exact in binary
> ```
>
> Some decimals are exact and others are not. This part explains which and why: `0.5` and `0.25` are sums of powers of 2, but `0.1` is not, so Java has to store the nearest value it *can* represent.

### The Anatomy of a Floating-Point Number

Every `float` (32 bits) and `double` (64 bits) in Java is divided into exactly three contiguous segments in memory:

1. **Sign bit:** 1 bit. `0` means positive, `1` means negative.
2. **Exponent:** 8 bits (for `float`) or 11 bits (for `double`). Determines the scale.
3. **Mantissa (Fraction):** 23 bits (for `float`) or 52 bits (for `double`). Determines the precision.

#### Single Precision (`float` - 32 bits)
```
  1 bit    8 bits            23 bits
┌──────┬────────────┬─────────────────────────────┐
│ Sign │  Exponent  │           Mantissa          │
└──────┴────────────┴─────────────────────────────┘

  Bit 31  Bits 30-23          Bits 22-0
```

#### Double Precision (`double` - 64 bits)
```
  1 bit     11 bits                  52 bits
┌──────┬───────────────┬───────────────────────────────────┐
│ Sign │   Exponent    │              Mantissa             │
└──────┴───────────────┴───────────────────────────────────┘

 Bit 63   Bits 62-52                Bits 51-0
```

### The Biased Exponent

In binary scientific notation, we need to represent both very large numbers (positive exponent, e.g., 2¹⁰) and very small fractions (negative exponent, e.g., 2⁻¹⁰). 

Instead of using a sign bit for the exponent or Two's Complement, IEEE 754 uses a **Bias**. 
- **Stored Exponent = Actual Exponent + Bias**

| Precision | Exponent Bits | Bias Value | Stored Exponent Range (0 and Max reserved) | Actual Exponent Range |
|-----------|---------------|------------|-------------------------------------------|-----------------------|
| `float` | 8 bits | **127** | 1 to 254 | -126 to +127 |
| `double` | 11 bits | **1023** | 1 to 2046 | -1022 to +1023 |

*Example:* If the actual exponent is `4`, the stored exponent for a `float` is `4 + 127 = 131` (binary `10000011`).

### The Implicit Leading 1 (Normalization)

In standard scientific notation, you adjust the exponent so there is exactly one non-zero digit before the decimal point: 1.23 × 10³, not 12.3 × 10².

In binary, the only non-zero digit is `1`. Therefore, every normalized binary floating-point number starts with `1.`. 
Because the leading bit is *always* `1`, **IEEE 754 doesn't bother storing it in memory.** This brilliant optimization effectively gives us an extra bit of precision for free! The stored mantissa is strictly the fractional part *after* the implicit `1.`.

The true value is calculated as:
**Value = (-1)^sign × (1 + StoredMantissa) × 2^(StoredExponent - Bias)**

---

## Deep Dive / Execution Flow

### Walkthrough: Converting Decimal `9.1` to IEEE 754 `float`

How does the JVM store the code `float f = 9.1f;` in 32 bits? Let's do the math exactly as the hardware does.

#### Step 1: Convert the Integer Part to Binary
Decimal `9` is straightforward:
9 (decimal) = 1001 (binary)

#### Step 2: Convert the Fractional Part to Binary
To convert a decimal fraction to binary, multiply by 2 and extract the integer parts.
Fraction: `0.1`
- 0.1 × 2 = 0.2 (Integer part **0**)
- 0.2 × 2 = 0.4 (Integer part **0**)
- 0.4 × 2 = 0.8 (Integer part **0**)
- 0.8 × 2 = 1.6 (Integer part **1**, remainder 0.6)
- 0.6 × 2 = 1.2 (Integer part **1**, remainder 0.2)
- 0.2 × 2 = 0.4 (Integer part **0**) ... **Notice the pattern repeating! (0011)**

> **Why multiplying by 2 works.** Binary digits after the point are worth halves, quarters, eighths, and so on:
>
> | Binary | Value |
> |---|---|
> | `0.1` | ½ = 0.5 |
> | `0.01` | ¼ = 0.25 |
> | `0.001` | ⅛ = 0.125 |
> | `0.11` | 0.5 + 0.25 = 0.75 |
>
> Multiplying a fraction by 2 shifts it one binary place to the left, so the digit that crosses the point is the next binary digit. A decimal fraction is exact in binary only if it's a sum of these halves, quarters and eighths. `0.1` isn't, which is why its digits repeat forever.


0.1 (decimal) = 0.00011001100110011... (binary) (repeating infinitely)

#### Step 3: Combine and Normalize
Combine integer and fraction:
9.1 (decimal) = 1001.00011001100110011... (binary)

Normalize it to scientific notation (shift radix point left by 3 so there is exactly one '1' before it):
1.00100011001100110011... × 2³

#### Step 4: Determine the Three IEEE 754 Fields

1. **Sign Bit:** The number is positive, so the sign bit is **`0`**.
2. **Exponent:** The actual exponent is `3`. The Bias for `float` is `127`.
   Stored Exponent = 3 + 127 = 130.
   Convert 130 to 8-bit binary: **`10000010`**.
3. **Mantissa:** Take the bits *after* the implicit `1.`. We need 23 of them, but the sequence continues forever:
   `00100011001100110011001 | 1001 1001 ...`
   The first bit we must drop is `1` and the bits after it are not all zero, so the exact value is *more* than halfway to the next representable number. IEEE 754's default mode, **round-to-nearest (ties-to-even)**, therefore rounds **up**:
   `00100011001100110011001` + 1 = `00100011001100110011010`

#### Step 5: Final 32-bit Memory Layout
```
 0 10000010 00100011001100110011010
 ┬ ────┬─── ───────────┬───────────
 |     |               |

Sign Exponent        Mantissa
```
In hexadecimal this is `0x4111999A` — exactly what `Integer.toHexString(Float.floatToIntBits(9.1f))` prints. (Had the bits simply been truncated, you would get `0x41119999`.)

Because of the rounding, the stored `float` is slightly *larger* than 9.1: it is exactly `9.1000003814697265625`. Printing it shows `9.1` because Java prints the shortest decimal that uniquely identifies the stored value.

> **Check it yourself.**
>
> ```java
> System.out.println(Integer.toHexString(Float.floatToIntBits(9.1f)));  // 4111999a
> System.out.println(new java.math.BigDecimal(9.1f));   // 9.1000003814697265625
> System.out.println(new java.math.BigDecimal(0.1));
> // 0.1000000000000000055511151231257827021181583404541015625
> ```
>
> `new BigDecimal(double)` shows the **exact** value that's stored. That's useful for learning, but it's also why you should never create a `BigDecimal` from a `double` (Part 11).


> **Crucial Takeaway:** `0.1` (and therefore `9.1`) has no finite binary representation, so the stored value is the **nearest** representable number — a *rounding* error, not truncation. Precision is also lost in arithmetic: every `+`, `-`, `*`, `/` result is rounded to the nearest representable value, so errors can appear even when the inputs are exact (e.g., adding a tiny number to a huge one: `1e16 + 1.0 == 1e16` is `true` for doubles).

### Special Values in IEEE 754

IEEE 754 reserves specific bit patterns for special mathematical concepts:

| Value | Sign Bit | Exponent Bits (Stored) | Mantissa Bits | Description |
|-------|----------|------------------------|---------------|-------------|
| **Zero** | `0` or `1` | All `0`s | All `0`s | Yes, Java has both `+0.0` and `-0.0`. They are equal (`+0.0 == -0.0` is true), but behave differently in operations like `1.0 / -0.0 = -Infinity`. |
| **Infinity** | `0` or `1` | All `1`s | All `0`s | Result of division by zero (e.g., `1.0 / 0.0`). Java provides `Float.POSITIVE_INFINITY`. |
| **NaN (Not a Number)** | `x` | All `1`s | Non-zero | Result of mathematically undefined operations (e.g., `0.0 / 0.0` or `Math.sqrt(-1)`). `NaN == NaN` is strictly **false**. |
| **Subnormal Numbers** | `0` or `1` | All `0`s | Non-zero | Used to represent numbers extremely close to zero, filling the gap between zero and the smallest normalized number (Graceful underflow). The implicit leading bit becomes `0` instead of `1`. |

> **Try it yourself.**
>
> ```java
> System.out.println(1.0 / 0);          // Infinity — no exception for doubles
> System.out.println(0.0 / 0.0);        // NaN
> System.out.println(Math.sqrt(-1));    // NaN
> System.out.println(Double.MIN_VALUE); // 4.9E-324 — smallest POSITIVE double
> ```
>
> Compare this with `1 / 0` on `int`s, which throws `ArithmeticException` (Part 4).


### Conversions and Constants That Surprise People

```java
(int) 3.99          // 3    — narrowing truncates toward zero
(int) -3.99         // -3
(int) Double.NaN    // 0    — NaN converts to 0
(int) 1e20          // 2147483647 — out-of-range values SATURATE to MAX_VALUE/MIN_VALUE; they don't wrap
(long) -1e30        // Long.MIN_VALUE
(byte) 300.7        // 44   — double → int (300) first, then int → byte wraps (300 - 256)
Math.round(2.5)     // 3    — rounds half up (toward +∞)
Math.round(-2.5)    // -2
Math.rint(2.5)      // 2.0  — half-even, returns a double
Math.floor(-1.5)    // -2.0;  Math.ceil(-1.5) → -1.0

Double.MIN_VALUE    // 4.9E-324 — the smallest POSITIVE double, not the most negative one!
-Double.MAX_VALUE   // the most negative finite double
Double.NEGATIVE_INFINITY   // a safe "minus infinity" sentinel for max-searches
```
Unlike integer narrowing (Part 3), which drops high bits and wraps, **floating-point → integer conversion clamps**. And `Double.MIN_VALUE`/`Float.MIN_VALUE` are a classic trap: initializing a running maximum with `Double.MIN_VALUE` fails as soon as every value is negative.

**`strictfp` is obsolete.** Before Java 17, the JVM was allowed to use extra precision for intermediate results (the old x87 FPU did) unless a class or method was declared `strictfp`. Java 17 (JEP 306) made all floating-point arithmetic strict again, so results are bit-for-bit identical on every platform and `strictfp` has no effect (the compiler warns that it's redundant).

---

## Common Misconceptions

| Misconception | Reality |
|--------------|---------|
| "Floating-point math is buggy in Java." | The math is perfectly accurate according to the IEEE 754 standard, which all modern CPUs implement. The "bug" is the developer's expectation that base-10 fractions perfectly map to base-2 fractions. |
| "Double is exact enough for currency." | False. `double` has ~15 decimal digits of precision, but currency calculation errors compound quickly. A $0.0000001 error over millions of transactions adds up to real accounting discrepancies. |
| "`float a = NaN; a == a` is true." | False. By definition in the IEEE 754 spec, NaN is not equal to anything, including itself. You must use `Float.isNaN(a)` to check. |
| "A 64-bit integer can hold the same values as a 64-bit double." | False. `long` holds exact integers up to ≈ 9 × 10¹⁸. `double` sacrifices precision to hold massive values up to ≈ 1.7 × 10³⁰⁸. |

---

## Interview Notes

### Frequently Asked Questions

**Q: Why does `System.out.println(0.1 + 0.2);` print `0.30000000000000004` instead of `0.3`?**
> Because `0.1` and `0.2` cannot be represented precisely in base-2 (binary), just as 1/3 cannot be represented precisely in base-10 (0.3333...). The JVM stores the closest possible binary approximation. Each stored value is *rounded* to the nearest double, and the sum is rounded again; the small rounding errors add up to a result (`0.30000000000000004`) that is not the double nearest to 0.3, so printing shows the difference.

**Q: How do you safely compare two floating-point numbers?**
> Don't use `==` on computed results. Compare within a tolerance — and choose the tolerance relative to the magnitude of the numbers, because the gap between adjacent doubles grows with their size (`Math.ulp(1.0)` ≈ 2.2e-16, `Math.ulp(1e12)` ≈ 1.2e-4).
```java
static boolean nearlyEqual(double a, double b, double relTol, double absTol) {
    double diff = Math.abs(a - b);
    return diff <= absTol                                       // handles values near zero
        || diff <= relTol * Math.max(Math.abs(a), Math.abs(b)); // scales with magnitude
}
nearlyEqual(0.1 + 0.2, 0.3, 1e-9, 1e-12);   // true
```
> A fixed absolute epsilon such as `1e-10` is fine only when you know the values are close to 1 (it is far too strict for 1e12 and far too loose for 1e-15). In DSA problems that say "answers within 1e-6 are accepted", compare with that absolute tolerance.

**Q: What do `==`, `Double.equals` and `Double.compare` say about `NaN` and `-0.0`?**
> They disagree, on purpose:

| Expression | `==` | `Double.equals` / `Double.compare` |
|---|---|---|
| `NaN` vs `NaN` | `false` | equal (`compare` returns 0) |
| `0.0` vs `-0.0` | `true` | **not** equal (`compare(-0.0, 0.0)` < 0) |

> `==` follows IEEE 754. `Double.equals`/`compare` define a *total order* so that `Double` can be used in `HashMap`, `HashSet`, `TreeMap` and sorting: a `HashSet<Double>` can contain `NaN` exactly once, and treats `0.0` and `-0.0` as different elements. `Arrays.sort(double[])` uses this same order (`-0.0` before `0.0`, `NaN` last).

**Q: What is the difference between `Float.NaN` and an `ArithmeticException`?**
> Integer division by zero (`1 / 0`) throws an `ArithmeticException`. Floating-point division by zero (`1.0 / 0.0`) does *not* throw an exception; it yields `Infinity` or `NaN` according to IEEE 754 rules, allowing the program to continue executing.

**Q: If you need absolute precision for money, what type do you use?**
> You must use `java.math.BigDecimal`. It represents numbers internally as an arbitrary-precision integer (`BigInteger`) combined with a scale (the number of digits to the right of the decimal point), avoiding binary fraction inaccuracies entirely. Alternatively, store currency as `long` cents (e.g., $10.50 stored as `1050`).

---

## Best Practices

1. **Never use `float` or `double` for currency or exact decimal calculations.** Use `BigDecimal` (Part 11), created from a `String`, e.g., `new BigDecimal("0.1")`, or store integer cents in a `long`.
2. **Don't compare computed floats/doubles with `==`.** Use a tolerance appropriate to the magnitude; use `Double.isNaN(x)` to test for NaN; use `Double.compare` when you need a consistent ordering.
3. **Prefer `double` over `float`.** Unless you are storing millions of numbers in an array and memory is a critical bottleneck, the 64-bit precision of `double` helps delay the compounding of precision errors.
4. **Be aware of NaN propagation.** Any arithmetic operation involving `NaN` results in `NaN`. If one calculation yields `NaN`, it can silently poison your entire mathematical pipeline.

---

## Backend Perspective

### IEEE 754 in Backend Engineering

**Database Mappings:**
When designing a database schema, matching Java types to SQL types requires care:
- Java `double` maps to SQL `DOUBLE PRECISION` or `FLOAT(53)`.
- **CRITICAL:** Do not map `double` to SQL `DECIMAL` or `NUMERIC`. If you need SQL `DECIMAL(10,2)` for currency, you must map it to Java's `BigDecimal`.

**JSON Serialization (REST APIs):**
When Jackson (Spring Boot's default JSON parser) serializes a `double`, it outputs a JSON number. JSON does not formally restrict precision, but JavaScript engines (which parse the JSON on the frontend) read all numbers as IEEE 754 64-bit floats. 
If you send a highly precise `BigDecimal` or a 64-bit `long` ID via JSON, the JavaScript frontend might truncate it due to IEEE 754 precision limits (JavaScript loses integer precision above 2⁵³ - 1). For exactness over REST, `BigDecimal` and large `Long` IDs are often serialized as **Strings**.

```java
// Spring Boot / Jackson annotation to send large numbers safely
@JsonFormat(shape = JsonFormat.Shape.STRING)

private BigDecimal totalAmount;
```

---

## Quick Revision Summary

- `float` and `double` are stored using the **IEEE 754 standard**.
- They consist of 3 parts: **Sign bit**, **Biased Exponent**, and **Mantissa**.
- `float`: 32 bits (1 sign, 8 exponent, 23 mantissa).
- `double`: 64 bits (1 sign, 11 exponent, 52 mantissa).
- The leading `1.` in normalized binary scientific notation is **implicit** (not stored in memory).
- Precision loss occurs because many base-10 fractions (like 0.1) are **infinitely repeating** in base-2 and must be **rounded** (round-to-nearest-even) to fit the mantissa; every arithmetic result is rounded again.
- Special values include `Infinity` (division by 0.0), `NaN` (0.0 / 0.0), and signed Zero.
- **Don't use `==`** on computed values; compare with a magnitude-aware tolerance.
- `==` vs `Double.equals`/`compare`: they disagree on `NaN` and `-0.0` (the latter define a total order for collections and sorting).
- `double` represents every integer exactly only up to 2⁵³ (9,007,199,254,740,992).
- Floating → integer casts **saturate** (`(int) 1e20 == Integer.MAX_VALUE`, `(int) NaN == 0`); `Double.MIN_VALUE` is the smallest *positive* double; `strictfp` is redundant since Java 17.
- **Never use `float`/`double` for money.** Use `BigDecimal`.

---

## Glossary

| Term | Definition |
|------|-----------|
| **Mantissa** | The fractional part of the floating-point representation that determines precision. |
| **Bias** | A constant added to the actual exponent to ensure the stored exponent is always positive. |
| **Normalization** | Shifting the radix point so the binary number starts with exactly one `1` before the point. |
| **NaN (Not a Number)** | A special IEEE 754 value representing an undefined or unrepresentable mathematical result. |
| **Epsilon / tolerance** | A threshold used when comparing floating-point numbers; should usually be relative to their magnitude. |
| **ULP** | "Unit in the last place": the gap between a double and the next representable double (`Math.ulp(x)`). |
| **Round-to-nearest-even** | IEEE 754's default rounding: round to the nearest representable value; on an exact tie, pick the one with an even last bit. |

---

## References

- [IEEE 754 Standard for Floating-Point Arithmetic](https://ieeexplore.ieee.org/document/8766229)
- [What Every Computer Scientist Should Know About Floating-Point Arithmetic (Goldberg, 1991)](https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html)
- [JLS §4.2.3: Floating-Point Types, Formats, and Values](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html#jls-4.2.3)
