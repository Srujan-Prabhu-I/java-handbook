# Part 9 — String Pool, Immutability & String Internals

> **Prerequisites:** Parts 1–8. (Heap/stack basics appear again in Part 15; garbage collection in Part 31.)

---

## Overview

`String` is the most used class in Java, and it gets special treatment from both the compiler and the JVM:

- **String literals are pooled:** identical literals share one object.
- **Strings are immutable:** once created, their characters never change.
- **Their internal representation is optimized:** compact one-byte storage for Latin-1 text and a cached hash code.

These facts explain a whole family of interview "what does this print?" questions, why `String` is the ideal `HashMap` key, and why passwords shouldn't live in `String`s.

## Learning Objectives

- Explain where the String Pool lives and how literals, `new String(...)` and `intern()` interact with it.
- Predict the result of `==` comparisons involving literals, constants, concatenation and `intern()`.
- Explain how immutability is implemented and the benefits it brings.
- Describe the internal layout of a `String` (Java 8 vs Java 9+ Compact Strings) and its cached hash code.
- Know the `String.hashCode()` formula and why distinct strings can collide.

---

## 1. Literals vs `new String(...)`

```java
String a = "Hello";
String b = "Hello";
String c = new String("Hello");

System.out.println(a == b);       // true  — both refer to the pooled literal
System.out.println(a == c);       // false — c is a separate object
System.out.println(a.equals(c));  // true  — same characters
```

* A **string literal** in source code becomes a constant in the class file. When the code runs, the JVM resolves the literal to a `String` object in the **String Pool** (HotSpot calls this table the *StringTable*). Every occurrence of the same literal — in any class — resolves to the **same** object.
* `new String("Hello")` always creates a **new** object on the heap, copying the pooled literal's contents. It is almost never what you want.

### "How many objects does `new String("Hello")` create?" (classic)
**Up to two.** The literal `"Hello"` is a pooled object (created when the literal is first resolved, if no equal literal was pooled before), and `new` creates one more, separate object. If `"Hello"` was already in the pool, only one *new* object is created by this line. (Strictly, a `String` also owns an internal `byte[]`; interviewers usually mean `String` objects.)

### When literals are resolved
The JVM spec allows resolution early or late; **HotSpot resolves a string literal lazily**, the first time the instruction that loads it (`ldc`) executes. You rarely need this detail, but it explains one `intern()` puzzle below.

---

## 2. Compile-Time Constants and `==`

The compiler evaluates **constant expressions** — literals, and `final` variables of primitive/`String` type initialized with constant expressions — and stores the *result* as a literal.

```java
String s1 = "ab";
String s2 = "a" + "b";             // constant expression → folded to "ab" at compile time
System.out.println(s1 == s2);      // true

final String fa = "a";             // a "constant variable"
String s3 = fa + "b";              // still a constant expression → "ab"
System.out.println(s1 == s3);      // true

String na = "a";                   // NOT final
String s4 = na + "b";              // computed at runtime → a NEW String object
System.out.println(s1 == s4);      // false
System.out.println(s1 == s4.intern()); // true — intern() returns the pooled "ab"

final String fromMethod = getA();  // final, but initialized by a method call → not a constant
String s5 = fromMethod + "b";
System.out.println(s1 == s5);      // false
```

> **Try it yourself.** `getA()` stands for any method that returns `"a"`, for example `static String getA() { return "a"; }`. With that method added, every comment in this section matches a real run on JDK 25. Predict each line before you run it: all of these puzzles reduce to one question, *"could the compiler know the whole value?"*


**Rule:** if every operand is a compile-time constant, `+` produces a pooled literal; if any operand is computed at runtime, `+` creates a new object.

---

## 3. `intern()`

`s.intern()` returns the canonical pooled string with the same contents as `s`:
* If the pool already contains an equal string, that pooled object is returned.
* Otherwise, the pool stores **`s` itself** (since Java 7; Java 6 stored a copy in PermGen) and returns `s`.

```java
String x = new String("Ja") + new String("va");   // "Java" built at runtime, not pooled
String y = x.intern();
System.out.println(x == y);        // true — if no "Java" was pooled before, x itself became the pooled instance
System.out.println(y == "Java");   // true — the literal resolves to the pooled instance

String p = new String("Hello");    // the literal "Hello" is pooled by this line
System.out.println(p.intern() == p);  // false — pool already had the literal object; p is a different object
```

The first result depends on whether an equal string was already in the pool (in a large program, `"Java"` may already be there from some library) — another reason to compare strings with `equals`, not `==`.

> **Tested on JDK 25.** In a small test program, `x == y` printed `true` and `p.intern() == p` printed `false`, as the comments say. The same check with an unusual string built at runtime, `new String("Stu") + new String("dyCircle42")`, also gives `q == q.intern()` = `true`. Remember these results as *"usually, on a recent JDK"*, never as something to rely on in code.


**When to use `intern()`:** rarely. It can deduplicate a *bounded* set of repeated values (e.g., country codes parsed from a large file). Never intern unbounded user input: the pool is a JVM-wide hash table, interning has a cost, and you gain nothing over `equals`. The pool's entries are garbage-collected when no longer referenced (since Java 7), and its table size can be tuned with `-XX:StringTableSize`.

---

## 4. Where the Pool Lives

| Java version | Location of interned strings |
|---|---|
| ≤ 6 | PermGen (fixed-size; heavy interning caused `OutOfMemoryError: PermGen space`) |
| 7+ | Main **heap** (garbage-collected like other objects) |
| 8+ | PermGen removed; class metadata moved to Metaspace (native memory) — **the String Pool stays on the heap** |

So "string literals live in Metaspace" is wrong; string *objects*, pooled or not, are on the heap.

---

## 5. Immutability: How It Is Implemented

A `String` cannot change because:
1. The class is **`final`** — no subclass can add mutating methods or override behaviour.
2. Its content array is **`private final`** and never exposed. Constructors that take a `char[]` or `byte[]` **copy** it, and methods like `toCharArray()` return a **copy**.
3. **No method mutates** the object: `toUpperCase`, `replace`, `concat`, `substring` all return new strings (or `this` when nothing changes).

> **Words you haven't met yet.** A `final` class can't be extended (inheritance is Part 19), and a `private final` field can be read only inside its own class and is assigned exactly once (Parts 18 and 26). Together they mean nobody, including a subclass, can reach in and change the characters.


```java
String s = "java";
s.toUpperCase();        // result discarded — s is still "java"
s = s.toUpperCase();    // reassigning the VARIABLE to a new object: s is now "JAVA"
```

The variable can be reassigned; the *object* cannot change.

### Why Java made `String` immutable
1. **Security:** strings carry file paths, URLs, class names, credentials. A string passed to a security check can't be changed between the check and its use.
2. **Pooling:** sharing one object among all users of a literal is only safe if nobody can modify it.
3. **Thread safety:** immutable objects can be shared across threads with no synchronization (and, because the fields are `final`, safely published — Part 50).
4. **Hash-code caching:** the hash never changes, so it can be computed once — making `String` an ideal `HashMap` key (Part 40).
5. **Class loading:** class names are strings; if they could change, the loader could be tricked into loading the wrong class.

---

## 6. Inside a `String` Object

### Java 8
```java
private final char[] value;   // 2 bytes per character
private int hash;             // cached hash code (0 = not computed yet)
```

### Java 9+ — Compact Strings (JEP 254)
```java
private final byte[] value;   // the characters
private final byte coder;     // LATIN1 (0) or UTF16 (1)
private int hash;             // cached hash code
private boolean hashIsZero;   // (Java 13+) distinguishes "hash is 0" from "not computed yet"
```
If every character fits in Latin-1 (`U+0000`–`U+00FF`), the string uses **one byte per character**; otherwise two bytes per character (UTF-16). Most strings in typical backend apps (identifiers, JSON keys, English text) are Latin-1, so this roughly halves their memory. It is on by default; `-XX:-CompactStrings` disables it. The public API is unchanged — `charAt`, `length` and friends behave exactly as UTF-16.

### The hash code
```java
// s[0]*31^(n-1) + s[1]*31^(n-2) + ... + s[n-1]   (computed with int overflow)
public int hashCode() {
    int h = hash;
    if (h == 0 && !hashIsZero) {
        // compute from the characters, then cache it in 'hash' (or set hashIsZero)
    }
    return h;
}
```
* **Why 31?** It is an odd prime, so multiplication spreads bits well and doesn't lose information the way an even multiplier would; and `31 * i == (i << 5) - i`, which is cheap.
* The value is **specified** (it's part of the `String` Javadoc), so it is identical on every JVM — code such as `switch` on strings relies on it.
* `"".hashCode()` is `0`.
* **Different strings can collide.** `"Aa".hashCode()` and `"BB".hashCode()` are both `2112` (65·31 + 97 = 66·31 + 66). Concatenating such blocks yields many colliding strings — the basis of hash-flooding attacks that Java 8's tree bins in `HashMap` defend against (Part 40).

---

## 7. String Deduplication (GC feature)

Many strings with identical content may exist at runtime (e.g., the same JSON field value parsed a million times). **String deduplication** (`-XX:+UseStringDeduplication`; available for G1 since Java 8u20 and for the other collectors since Java 18) makes such strings share one backing `byte[]` in the background. It does **not** make them the same object — `==` is still `false` — it only saves memory. It's a tuning option, not something code relies on.

---

## 8. Strings and Sensitive Data

Because a `String` is immutable, you can't wipe its contents after use; the characters stay in the heap until the GC reuses that memory, and they appear in heap dumps. That is why APIs such as `java.io.Console.readPassword()` and `javax.security` key specs use `char[]`/`byte[]`, which you can clear with `Arrays.fill(pw, '\0')`. (Many web frameworks still pass passwords as `String`s — the advice reduces exposure; it isn't absolute protection.)

---

## 9. Common Misconceptions

| Misconception | Reality |
|--------------|---------|
| "`new String("x")` creates exactly one object." | Up to two: the pooled literal (if not already pooled) and the new heap object. |
| "String literals live in Metaspace/PermGen." | Since Java 7, pooled strings are on the heap. Metaspace holds class metadata. |
| "Immutability means the variable can't change." | The variable can be reassigned; the `String` object can't be modified. |
| "`a + b` is pooled if `a` and `b` are pooled." | Only if both are compile-time constants. Runtime concatenation creates a new object. |
| "Equal hash codes mean equal strings." | Collisions exist (`"Aa"` vs `"BB"`). Equal strings always have equal hash codes, not the reverse. |
| "String deduplication makes `==` work." | It only shares backing arrays; the objects remain distinct. |

---

## 10. Interview Notes (Q&A)

**Q1: What is the String Pool and where is it?**
> A JVM-wide table of canonical `String` instances. Every string literal (and every explicitly interned string) refers to the pooled instance with its contents. Since Java 7 the pooled strings live on the heap and can be garbage-collected.

**Q2: Predict the output.**
```java
String a = "hello";
String b = "hel" + "lo";
String c = "hel";
String d = c + "lo";
final String e = "hel";
String f = e + "lo";
System.out.println((a == b) + " " + (a == d) + " " + (a == f) + " " + (a == d.intern()));
```
> `true false true true`. `"hel" + "lo"` and `e + "lo"` (with `e` a final constant) are folded at compile time into the literal `"hello"`; `c + "lo"` is computed at runtime and creates a new object; `intern()` returns the pooled instance.

**Q3: Why is `String` immutable?** Security (paths, URLs, class names can't change after a check), safe sharing via the pool, thread safety without locks, cacheable hash codes (ideal map keys), and class-loading integrity.

**Q4: Why is `String` declared `final`?** So no subclass can add mutable state or override methods like `equals`, `hashCode` or `length` — every `String` is guaranteed to behave like a real, immutable `String`.

**Q5: How is the hash code computed, and is it recomputed every time?** `s[0]·31ⁿ⁻¹ + … + s[n−1]` in `int` arithmetic. It is computed on first call and cached in a field, so later calls are O(1).

**Q6: Do `"Aa"` and `"BB"` collide? What does it mean for `HashMap`?** Yes, both hash to 2112. They land in the same bucket and are distinguished with `equals`. Many such collisions degrade a bucket to a list; since Java 8, `HashMap` converts large buckets to balanced trees, bounding the damage to O(log n).

**Q7: What changed in Java 9's String internals?** Compact Strings: the content is a `byte[]` plus a `coder` flag. Latin-1-only strings use one byte per character instead of two.

**Q8: What does `intern()` do in Java 7+ when the string isn't in the pool?** It adds a reference to *that same* string object to the pool and returns it (Java 6 copied it into PermGen).

**Q9: Should you intern every string to save memory?** No. Interning costs a hash-table lookup and only helps for a small, bounded set of frequently repeated values. For memory savings on duplicate data, G1's string deduplication works automatically.

**Q10: Why prefer `char[]` for passwords?** A `char[]` can be overwritten after use; a `String` can't, and stays readable in memory and heap dumps until it is garbage-collected.

---

## 11. Best Practices

1. Compare with `equals`, never `==` (the `==` puzzles exist to test understanding, not to be used).
2. Never write `new String("literal")`.
3. Don't intern unbounded or user-supplied data.
4. Use `String` (or other immutable types) as `HashMap`/`HashSet` keys.
5. Hold secrets in `char[]`/`byte[]` where the API allows, and clear them after use.

---

## 12. Quick Revision Summary

- Literals → one pooled instance per distinct content (StringTable, on the heap since Java 7).
- `new String("x")` → a new heap object (plus the pooled literal if not already present).
- Constant expressions (`"a" + "b"`, `final` constant + literal) are folded and pooled; runtime concatenation is not.
- `intern()` returns the pooled instance; since Java 7 it can add the string itself to the pool.
- Immutability: `final` class, `private final` array, defensive copies, no mutators → security, pooling, thread safety, cached hash.
- Java 9+ Compact Strings: `byte[]` + `coder`; Latin-1 text uses 1 byte/char.
- `hashCode` = polynomial with 31, cached; collisions such as `"Aa"`/`"BB"` exist.

---

## 13. Glossary

| Term | Definition |
|------|-----------|
| **String Pool / StringTable** | The JVM's table of canonical string instances for literals and interned strings. |
| **Interning** | Mapping a string to its canonical pooled instance (`intern()`). |
| **Constant expression** | An expression the compiler can evaluate (literals, `final` constants); for strings its result is pooled. |
| **Compact Strings** | Java 9+ representation storing Latin-1 strings with one byte per character. |
| **String deduplication** | A GC feature that makes equal strings share a backing array. |

## 14. References

- JLS §3.10.5 (String literals) and §15.29 (Constant expressions)
- JEP 254: Compact Strings; JEP 192: String Deduplication in G1
- Javadoc: `String.intern()`, `String.hashCode()`
- *Effective Java*, Item 17: Minimize mutability
