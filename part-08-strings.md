# Part 8 — Strings, StringBuilder & Text Blocks

> **Prerequisites:** Parts 1–7. `String` is a class; you'll learn what that means fully in Part 15. For now, treat a `String` as a value you call methods on (`s.length()`).

---

## Overview

Every HTTP request, JSON payload, SQL query, log line and most coding-interview problems are text. Java represents text with three main types:

- **`String`** — an *immutable* sequence of characters. Every "modification" creates a new `String`.
- **`StringBuilder`** — a *mutable* buffer for building text efficiently.
- **Text blocks** (`"""…"""`, Java 15) — a syntax for writing multi-line string literals.

This chapter covers the String API, Unicode pitfalls, building strings efficiently, formatting, splitting/joining, character encodings and text blocks. Part 9 goes under the hood: the String Pool, immutability and internal representation.

## Learning Objectives

1. Use the core `String` methods correctly, including edge cases (`split`, `compareTo`, `strip` vs `trim`, `substring` indexes).
2. Distinguish code units, code points and grapheme clusters, and know why `length()` can "lie" for emoji.
3. Build strings efficiently with `StringBuilder`, and explain how `+` is compiled.
4. Convert between `String` and bytes safely with explicit charsets.
5. Write and control text blocks.
6. Apply the standard string techniques used in DSA problems.

---

## 1. Creating Strings

```java
String a = "hello";                      // literal (pooled — Part 9)
String b = new String("hello");          // forces a new object; almost never needed
String c = String.valueOf(42);           // "42"   — works for any primitive or object
String d = String.valueOf(new char[]{'h', 'i'}); // "hi"
String e = Integer.toString(255, 16);    // "ff"  — radix conversion
String f = "" + 3.5;                     // "3.5" — concatenation with "" converts too
String empty = "";                       // empty string: length 0, NOT null
```

`null` and `""` are different: `""` is a real object with length 0; `null` means "no object", and calling any method on it throws `NullPointerException`.

> **The one rule to learn first: Strings never change.** Every String method returns a **new** String and leaves the original alone. Calling a method without keeping its result does nothing useful:
>
> ```java
> String name = "asha";
> name.toUpperCase();              // result thrown away!
> System.out.println(name);        // asha
> name = name.toUpperCase();       // keep the new String
> System.out.println(name);        // ASHA
> ```
>
> This property is called **immutability**. Part 9 shows how and why Java enforces it.


---

## 2. Character Encoding Fundamentals (The Unicode Trap)

Java strings are sequences of **UTF-16 code units** (`char`, 16 bits).

* **Code point:** the number Unicode assigns to a character, e.g. `U+0041` for `A`, `U+1F600` for 😀.
* **Code unit:** one 16-bit `char`. Characters up to `U+FFFF` (the Basic Multilingual Plane) take one `char`; characters above it (most emoji, some CJK) take **two** `char`s, called a **surrogate pair**.
* **Grapheme cluster:** what a human sees as one character, which may be several code points (e.g., 👍🏽 = thumbs-up + skin-tone modifier; `é` can be `e` + combining accent).

```java
String text = "Hi 😀";
System.out.println(text.length());                       // 5 — 3 + 2 code units
System.out.println(text.codePointCount(0, text.length())); // 4 — code points
System.out.println(text.charAt(3));                      // '\uD83D' — half of the emoji!
text.codePoints().forEach(cp -> System.out.println(Character.toChars(cp)));  // iterate safely (lambda: Part 32)
```

Since Java 9, HotSpot stores strings that contain only Latin-1 characters with one byte per character (*Compact Strings*, Part 9), but the API always behaves as UTF-16.

*Practical rule:* for user-facing length limits ("max 20 characters"), count code points (or graphemes with `java.text.BreakIterator`), and never cut a string in the middle of a surrogate pair.

> **First time here?** `codePoints().forEach(cp -> …)` uses a lambda (Part 32). The idea to keep from this section: **`length()` counts `char`s, not visible characters**, and an emoji uses two `char`s. Plain English text has no such surprises.


---

## 3. The Core String API

| Method | What it does | Complexity / notes |
|---|---|---|
| `length()` | Number of UTF-16 code units | O(1) |
| `charAt(i)` | `char` at index `i` | O(1); `StringIndexOutOfBoundsException` if out of range |
| `isEmpty()` / `isBlank()` (11) | length 0 / only whitespace | `isBlank` is O(n) |
| `equals(o)` / `equalsIgnoreCase(o)` | content comparison | O(n) |
| `compareTo(o)` | lexicographic order by `char` values | O(n) |
| `indexOf(s)` / `lastIndexOf(s)` / `contains(s)` | search | O(n·m) worst case, heavily optimized intrinsics |
| `startsWith(p)` / `endsWith(s)` | prefix/suffix test | O(len of prefix) |
| `substring(b)` / `substring(b, e)` | new string `[b, e)` | O(e − b): copies since Java 7u6 |
| `toLowerCase()` / `toUpperCase()` | case conversion | uses the **default locale** unless you pass one |
| `trim()` / `strip()` (11) | remove leading/trailing whitespace | see §5 |
| `replace(a, b)` | replace **literal** text, all occurrences | no regex |
| `replaceAll(re, r)` / `replaceFirst(re, r)` | regex replacement | compiles a regex |
| `split(re)` / `split(re, limit)` | split around regex matches | see §8 |
| `toCharArray()` | copy into a new `char[]` | O(n) |
| `chars()` / `codePoints()` | `IntStream` of chars / code points | |
| `repeat(n)` (11) | `"ab".repeat(3)` → `"ababab"` | |
| `lines()` (11) | `Stream<String>` of lines | lazy |
| `String.join(d, parts…)` | join with delimiter | |
| `formatted(args…)` (15) | instance version of `String.format` | |


> **Try it yourself.**
>
> ```java
> String s = "Java Study Circle";
> s.length()                  // 17
> s.charAt(0)                 // 'J'
> s.charAt(s.length() - 1)    // 'e'   — the last character
> s.indexOf("Study")          // 5     — where it starts
> s.indexOf('z')              // -1    — not found
> s.contains("Circle")        // true
> s.startsWith("Java")        // true
> s.toUpperCase()             // "JAVA STUDY CIRCLE"
> s.replace("Java", "Kotlin") // "Kotlin Study Circle"
> s.substring(5, 10)          // "Study"
> "  hi  ".isBlank()          // false — it has letters
> "".isEmpty()                // true
> "ab".repeat(3)              // "ababab"
> ```
>
> Indexes work like array indexes (Part 7): they start at 0, and the last one is `length() - 1`. "(11)" and "(15)" in the table above mean "added in Java 11/15". The `IntStream` and `Stream` in the table are Part 47; skip those rows for now.

### Substring indexes: start inclusive, end exclusive
```java
String s = "backend";
s.substring(0, 4);   // "back"  — indexes 0,1,2,3
s.substring(4);      // "end"
s.substring(2, 2);   // ""      — empty, not an error
// s.substring(3, 2); // StringIndexOutOfBoundsException: begin > end
```

### `compareTo` — what number does it return?
It compares character by character; at the first difference it returns `this.charAt(k) - other.charAt(k)`. If one string is a prefix of the other, it returns the **length difference**.
```java
"apple".compareTo("apricot");  // 'p' - 'r' = -2
"ab".compareTo("abc");         // 2 - 3 = -1
"b".compareTo("a");            // 1
"Zebra".compareTo("apple");    // 'Z'(90) - 'a'(97) = -7 → uppercase sorts BEFORE lowercase
```
Only the **sign** is part of the contract — test `< 0`, never `== -1`. For case-insensitive ordering use `String.CASE_INSENSITIVE_ORDER` or `compareToIgnoreCase`.

### Case conversion and the locale trap
`toLowerCase()` with no argument uses the JVM's default locale. In a Turkish locale, `"TITLE".toLowerCase()` produces `"tıtle"` (dotless ı), which breaks comparisons such as checking HTTP header names or enum names. For machine-oriented text use `toLowerCase(Locale.ROOT)`. (`equalsIgnoreCase` compares character by character with locale-independent case mapping.)

---

## 4. Comparing Strings

```java
String a = "java";
String b = new String("java");
a == b;                 // false — different objects
a.equals(b);            // true  — same characters
"JAVA".equalsIgnoreCase(a);   // true

String input = null;
"ADMIN".equals(input);         // false — safe: call equals on the literal
// input.equals("ADMIN");      // NullPointerException
Objects.equals(input, "ADMIN"); // false — null-safe for two variables
```

> **Import needed.** `Objects` lives in `java.util`, so add `import java.util.Objects;` at the top. `String` itself never needs an import, because it's in `java.lang`.


For sorting text shown to users (accents, language rules), plain `compareTo` is wrong — "Ä" sorts after "Z". Use `java.text.Collator.getInstance(locale)`.

---

## 5. Whitespace: `trim()` vs `strip()`

* `trim()` removes leading/trailing characters with code ≤ `U+0020` (space and ASCII control characters).
* `strip()`, `stripLeading()`, `stripTrailing()` (Java 11) remove characters for which `Character.isWhitespace` is true — this includes Unicode spaces like `U+2003` (em space) and `U+3000` (ideographic space).
* **Neither removes the non-breaking space `U+00A0`** (or `U+2007`, `U+202F`): `Character.isWhitespace` deliberately returns `false` for non-breaking spaces. Text pasted from web pages often contains `U+00A0`; remove it explicitly:

```java
String raw = "   hello ";   // NBSP, two spaces, "hello", em space
raw.trim();                           // unchanged: NBSP (U+00A0) and em space (U+2003) are both > U+0020
raw.strip();                          // "   hello" — em space removed (it is whitespace), NBSP kept
raw.replace(' ', ' ').strip();   // "hello"
```
`isBlank()` uses the same definition as `strip()`.

---

## 6. `StringBuilder` (and `StringBuffer`)

Strings are immutable, so building one in a loop with `+=` creates a new string each time and copies all previous characters: **O(n²)** total work.

```java
String s = "";
for (int i = 0; i < 10_000; i++) s += i;          // O(n²) — avoid

StringBuilder sb = new StringBuilder();
for (int i = 0; i < 10_000; i++) sb.append(i);    // amortized O(n)
String result = sb.toString();
```

**Internals.** A `StringBuilder` holds a growable array (`byte[]` since Java 9, plus a flag saying whether it is Latin-1 or UTF-16) and a `count`. Default capacity is 16; when full it grows to roughly `2 × old + 2` and copies. If you know the final size, pass it: `new StringBuilder(10_000)`.

| Method | Effect | Complexity |
|---|---|---|
| `append(x)` | add at end | amortized O(len(x)) |
| `insert(i, x)` | insert at index | O(n) — shifts the tail |
| `delete(b, e)` / `deleteCharAt(i)` | remove range / one char | O(n) |
| `setCharAt(i, c)` / `charAt(i)` | in-place write/read | O(1) |
| `reverse()` | reverse in place (keeps surrogate pairs together) | O(n) |
| `setLength(0)` | clear for reuse | O(1) |
| `toString()` | copy into a new `String` | O(n) |

> **Try it yourself.**
>
> ```java
> StringBuilder sb = new StringBuilder();
> sb.append("Hello").append(", ").append("World").append('!');
> System.out.println(sb);           // Hello, World!
> sb.insert(0, ">> ");
> System.out.println(sb);           // >> Hello, World!
> sb.reverse();
> System.out.println(sb);           // !dlroW ,olleH >>
> System.out.println(sb.length());  // 16
> String done = sb.reverse().toString();   // back to a normal String
> ```
>
> Unlike a String, a `StringBuilder` **does** change in place, so you don't assign the result. (`append` also returns the same builder, which is why calls can be chained.) Use `toString()` when you need a real `String`, for example to compare with `equals`.


`StringBuilder` is **not thread-safe**. **`StringBuffer`** is the same API with every method `synchronized`. Since text is almost always built inside one thread (a request, a method), prefer `StringBuilder`; `StringBuffer` remains only for legacy APIs.

---

## 7. How `+` Is Compiled

* **Compile-time constants** are folded: `"a" + "b"` becomes the literal `"ab"`; with `final String x = "a";`, `x + "b"` is also a constant (Part 9 shows why this affects `==`).
* **Java 8 and earlier:** `a + b + c` compiled to `new StringBuilder().append(a).append(b).append(c).toString()`.
* **Java 9+ (JEP 280):** `javac` emits an `invokedynamic` call to `java.lang.invoke.StringConcatFactory`. At first execution the JVM generates an optimized concatenation strategy that can size the result exactly. So a single expression `a + b + c` is fine — often better than a hand-written `StringBuilder`.
* **Loops are different:** each `s += x` is its own expression, so the loop still copies the growing string every iteration. Use a `StringBuilder` across loop iterations.

---

## 8. Splitting and Joining

```java
"a,b,c".split(",");              // ["a", "b", "c"]
"a, b ,c".split("\\s*,\\s*");    // ["a", "b", "c"]  — regex: comma with optional spaces
"one  two   three".split("\\s+"); // ["one", "two", "three"]
"1.2.3".split("\\.");            // ["1", "2", "3"]  — '.' must be escaped (it's a regex)
"1.2.3".split(".");              // []  — every char is a delimiter; all-empty results are dropped

",a,,b,,".split(",");            // ["", "a", "", "b"]  — leading empty kept, TRAILING empties removed
",a,,b,,".split(",", -1);        // ["", "a", "", "b", "", ""] — negative limit keeps trailing empties
"a,b,c,d".split(",", 2);         // ["a", "b,c,d"] — at most 2 parts
"".split(",");                   // [""] — length 1, not 0!
```

`split` takes a **regular expression** (Part 12). For single-character, non-metacharacter delimiters it has a fast path that avoids the regex engine; for anything else, a hot loop should reuse a precompiled `Pattern`.

Joining:
```java
String.join("-", "2026", "10", "17");             // "2026-10-17"
String.join(", ", List.of("a", "b", "c"));        // "a, b, c"
list.stream().collect(Collectors.joining(", ", "[", "]"));  // "[a, b, c]" (Part 47)
StringJoiner j = new StringJoiner(", ", "{", "}");
j.add("x").add("y");                              // "{x, y}"
```

> **Try it yourself.** To see what `split` produced, print the array with `Arrays.toString` (Part 7):
>
> ```java
> System.out.println(Arrays.toString("a,b,c".split(",")));     // [a, b, c]
> System.out.println(Arrays.toString(",a,,b,,".split(",")));   // [, a, , b]
> System.out.println(",a,,b,,".split(",").length);             // 4
> ```
>
> `List.of`, streams and `Collectors` in the joining examples come in Parts 33 and 47. `String.join` and `StringJoiner` need nothing new.


---

## 9. Formatting

```java
String name = "Alice";
double balance = 1234.567;
String.format("User %s has $%.2f", name, balance);   // "User Alice has $1234.57"
"User %s has $%.2f".formatted(name, balance);        // same (Java 15+)
String.format("%05d", 42);       // "00042"
String.format("%-6s|", "ab");    // "ab    |" — left-justified width 6
String.format("%,d", 1234567);   // "1,234,567" (locale-dependent separator)
String.format("%x", 255);        // "ff"
String.format("%n");             // platform line separator
```

> **The format specifiers you'll use most.**
>
> | Specifier | For | Example | Result |
> |---|---|---|---|
> | `%s` | any value as text | `format("%s!", "Hi")` | `Hi!` |
> | `%d` | whole numbers | `format("%d", 42)` | `42` |
> | `%.2f` | decimals, 2 places | `format("%.2f", 1234.567)` | `1234.57` |
> | `%5d` / `%-5d` | width 5, right / left aligned | `format("[%5d]", 42)` | `[   42]` |
> | `%05d` | pad with zeros | `format("%05d", 42)` | `00042` |
> | `%n` | new line | | |
> | `%%` | a literal % sign | | |
>
> `System.out.printf` prints with the same specifiers: `System.out.printf("%s scored %d%%%n", "Ravi", 92);` prints `Ravi scored 92%`. The number of values must match the specifiers, and their types must fit: `%d` with a `double` throws `IllegalFormatConversionException`.


`String.format` creates a `Formatter`, parses the format string, and applies locale-aware number formatting, so it is much slower than `append`. That is irrelevant for logs and reports but matters in hot serialization loops. (Older articles say it uses regular expressions; since JDK 17 the format string is parsed by hand-written code, but it is still comparatively expensive.) Note that `%.2f` rounds using `RoundingMode.HALF_UP` on the decimal value — for money use `BigDecimal` (Part 11).

---

## 10. Strings and Bytes: Charsets

Text crosses I/O boundaries (files, sockets, HTTP bodies, databases) as **bytes**. Converting requires a **charset** (encoding):

```java
byte[] utf8 = "café".getBytes(StandardCharsets.UTF_8);      // 5 bytes: é is 2 bytes in UTF-8
byte[] latin1 = "café".getBytes(StandardCharsets.ISO_8859_1); // 4 bytes
String back = new String(utf8, StandardCharsets.UTF_8);       // "café"
String wrong = new String(utf8, StandardCharsets.ISO_8859_1); // "cafÃ©" — mojibake
```

* `getBytes()` and `new String(bytes)` **without** a charset use the default charset. Since Java 18 (JEP 400) the default is UTF-8 on every OS; before that it depended on the platform (e.g., windows-1252). Always pass a charset explicitly — it documents intent and works on every version.
* Decoding invalid bytes silently produces the replacement character `U+FFFD` (�). Use a `CharsetDecoder` if you need to reject bad input.

> **Import needed.** `StandardCharsets` is in `java.nio.charset`: add `import java.nio.charset.StandardCharsets;`.


---

## 11. Text Blocks (Java 15, JEP 378)

A text block is a multi-line string literal delimited by `"""`. It is compiled to an ordinary `String` constant — no new type, no runtime cost.

```java
String json = """
    {
      "user": "Alice",
      "age": 30
    }
    """;
```

### How the compiler processes a text block
1. **Line terminators** are normalized to `\n` (regardless of the OS the file was written on).
2. **Incidental indentation** is removed: the compiler finds the smallest indentation among the non-blank content lines **and the closing `"""` line**, and strips that many leading whitespace characters from every line. **Trailing** whitespace on each line is also removed.
3. **Escape sequences** (`\n`, `\t`, `\"`, …) are interpreted last.

### Controlling the result
```java
String a = """
    Hello
    """;          // "Hello\n" — closing delimiter on its own line adds a final newline

String b = """
    Hello""";     // "Hello"   — no trailing newline

String c = """
        Indented
    """;          // "    Indented\n" — closing """ is 4 columns left of the text, so 4 spaces stay

String sql = """
    SELECT id, name \
    FROM users \
    WHERE active = true""";    // "\<newline>" joins lines: one-line SQL

String padded = """
    Name:\s
    Age:\s
    """;          // "\s" is a space that survives trailing-whitespace stripping
```

* You don't need to escape `"` inside a text block — only a run of three quotes (`\"""`).
* Tabs and spaces each count as one whitespace character when computing indentation, so mixing them leads to surprises. Use spaces.
* Text blocks are compile-time constants, so they are interned like literals: a text block whose content is `Hello\nWorld` is the *same object* as the literal `"Hello\nWorld"` (Part 9).
* Inject values with `formatted`: `"""{"user": "%s"}""".formatted(name)`. Never build SQL this way with user input — use `PreparedStatement` (Part 67).

> **String templates** (`STR."Hello \{name}"`) were previewed in Java 21–22 and then **withdrawn** in Java 23. They are not part of Java; don't use them.

Related helpers: `stripIndent()` and `translateEscapes()` (Java 15) apply steps 2 and 3 to strings built at runtime.

---

## 12. Production Bugs

1. **Emoji truncation:** `s.substring(0, 10)` can cut a surrogate pair, storing a broken character. Truncate by code points (`s.offsetByCodePoints(0, n)`).
2. **NBSP in user input:** `strip()` doesn't remove `U+00A0`; validation like "must not be blank" passes for a string of non-breaking spaces.
3. **`replaceAll(".", "-")`:** replaces *every* character, because `.` is a regex. Use `replace(".", "-")`.
4. **Locale-dependent case conversion:** `toUpperCase()` in a Turkish locale breaks keyword matching. Use `Locale.ROOT`.
5. **`+=` in a loop:** quadratic time on large inputs. Use `StringBuilder`.
6. **Default charset:** `new String(bytes)` behaved differently on Windows and Linux before Java 18.
7. **`split` dropping trailing fields:** parsing CSV `"a,b,,"` with `split(",")` loses the empty last columns. Use `split(",", -1)`.

---

## 13. Backend Perspective

* **Logging:** `log.info("User {} logged in", id)` (SLF4J) defers string building until the level is enabled; `log.info("User " + id)` always builds the string.
* **SQL injection:** never concatenate user input into SQL. Use `PreparedStatement` placeholders (Part 67).
* **JSON:** Jackson parses and writes text with internal buffers; your DTO fields are ordinary `String`s.
* **Passwords:** prefer `char[]` so you can wipe them; `String`s can't be cleared (Part 9).

---

## 14. DSA Corner: String Techniques

```java
// Character tests and conversions
Character.isDigit('7');            // true
Character.isLetter('x');           // true
Character.isLetterOrDigit('_');    // false
Character.toLowerCase('Q');        // 'q'
int digit = '7' - '0';             // 7    — char → int digit
char letter = (char) ('a' + 2);    // 'c'  — int offset → char
int idx = 'k' - 'a';               // 10   — letter → 0..25 index

// Iterate characters
for (char ch : s.toCharArray()) { /* ... */ }
for (int i = 0; i < s.length(); i++) { char ch = s.charAt(i); }

// Anagram key: sort the characters
char[] cs = s.toCharArray();
Arrays.sort(cs);
String key = new String(cs);       // "listen" and "silent" → "eilnst"

// Frequency count for lowercase letters
int[] freq = new int[26];
for (char ch : s.toCharArray()) freq[ch - 'a']++;

// Palindrome check with two pointers — O(n), no extra string
boolean isPal(String t) {
    int i = 0, j = t.length() - 1;
    while (i < j) if (t.charAt(i++) != t.charAt(j--)) return false;
    return true;
}

// Build / modify efficiently
StringBuilder sb = new StringBuilder(s);
sb.reverse();                      // reversed copy
sb.setCharAt(0, 'X');              // in-place change
sb.deleteCharAt(sb.length() - 1);  // pop last char (useful in backtracking)

// Split words on any whitespace (strip first to avoid a leading empty token)
String[] words = "  the quick  brown ".strip().split("\\s+");   // ["the", "quick", "brown"]

// Compare by value — never ==
if (a.equals(b)) { }
```

Complexity reminders: `charAt` O(1); `substring`, `toCharArray`, `equals`, `indexOf` O(n); `+` inside a loop O(n²) total; `StringBuilder.append` amortized O(1) per char.

---

## 15. Interview Notes (Q&A)

**Q1: Why does `"Hi 😀".length()` return 5?** `length()` counts UTF-16 code units. The emoji is outside the BMP, so it is stored as a surrogate pair (two `char`s). Use `codePointCount` to count code points.

**Q2: Difference between `trim()` and `strip()`?** `trim()` removes characters ≤ `U+0020`; `strip()` removes characters for which `Character.isWhitespace` is true, so it also handles Unicode spaces. Neither removes the non-breaking space `U+00A0`.

**Q3: `replace` vs `replaceAll`?** `replace` replaces literal text (all occurrences); `replaceAll` treats its first argument as a regex and its second as a replacement pattern where `$1` etc. refer to groups.

**Q4: Why use `StringBuilder` in a loop when the compiler optimizes `+`?** The `invokedynamic` optimization applies to one concatenation expression. Inside a loop, each `s += x` creates a new string and copies all prior characters, giving O(n²) total work. A single `StringBuilder` grows its buffer and appends in amortized O(1) per character.

**Q5: `StringBuilder` vs `StringBuffer`?** Same API; `StringBuffer` synchronizes every method (thread-safe, slower), `StringBuilder` doesn't. Use `StringBuilder` unless a legacy API requires `StringBuffer`.

**Q6: What does `"apple".compareTo("apricot")` return?** `-2` — the difference between `'p'` and `'r'` at the first differing index. Only the sign is guaranteed by the contract.

**Q7: What is `",a,,b,,".split(",").length`?** 4: `["", "a", "", "b"]`. `split` keeps a leading empty string but removes trailing empty strings. Use `split(",", -1)` to keep them.

**Q8: What does `"".split(",").length` return?** 1 — the result is an array containing one empty string.

**Q9: Is `substring` O(1)?** Not since Java 7 update 6. It copies the characters into a new array, so it is O(length of the substring). (Before that it shared the parent's array, which could leak memory.)

**Q10: Why should you call `toLowerCase(Locale.ROOT)` for identifiers?** The no-argument version uses the default locale; in Turkish, `I` lowercases to dotless `ı`, which breaks comparisons of keywords, header names and enum names.

**Q11: How is `a + b + c` compiled in Java 9+?** To an `invokedynamic` call bootstrapped by `StringConcatFactory`, which generates an optimized concatenation strategy at runtime. Constant expressions like `"a" + "b"` are folded at compile time.

**Q12: What is a text block's value when the closing `"""` is on its own line?** The content ends with `\n`. Its indentation also influences how much incidental leading whitespace is stripped from every line.

**Q13: Are text blocks a new type? Do they cost anything at runtime?** No and no. They compile to ordinary interned `String` constants.

**Q14: Why can `new String(bytes)` produce different text on different machines?** Before Java 18 it used the platform default charset. Always pass a charset such as `StandardCharsets.UTF_8`.

---

## 16. Common Misconceptions

| Misconception | Reality |
| :--- | :--- |
| `length()` returns the number of visible characters. | It returns UTF-16 code units. Emoji count as 2. |
| `strip()` removes all whitespace-looking characters. | Not non-breaking spaces (`U+00A0`, `U+2007`, `U+202F`). |
| `replace()` uses regex. | `replace` is literal; `replaceAll`/`replaceFirst`/`split`/`matches` use regex. |
| `substring()` shares memory with the original. | Only before Java 7u6. It now copies. |
| `+` is always slow. | Single expressions are optimized; only repeated `+=` in loops is a problem. |
| `compareTo` returns -1, 0 or 1. | It returns any negative/zero/positive int. |
| `split` returns every field. | Trailing empty fields are dropped unless you pass a negative limit. |
| Text blocks keep your source indentation. | Incidental indentation (relative to the least-indented line and the closing delimiter) is removed. |

---

## 17. Best Practices

1. Compare content with `equals`; for possibly-null values use `"literal".equals(var)` or `Objects.equals`.
2. Use `StringBuilder` for loops; pre-size it when the length is known.
3. Use `strip()`/`isBlank()` for Unicode-aware validation, and handle `U+00A0` explicitly if input comes from the web.
4. Use `replace` for literal replacement; precompile `Pattern`s used in hot paths.
5. Always specify charsets when converting bytes ↔ text.
6. Use `Locale.ROOT` for case conversion of machine identifiers.
7. Use text blocks for embedded SQL/JSON/HTML; keep the closing delimiter aligned with the content.
8. Never put secrets in `String`s you can't control, and never log them.

---

## 18. Quick Revision Summary

* `String` is immutable; every change returns a new string. `""` ≠ `null`.
* `length()` counts UTF-16 code units; use code points for user-visible length.
* `substring(b, e)` = `[b, e)`; copies since 7u6.
* `compareTo` = difference of first differing chars, or length difference.
* `trim()` ≤ U+0020; `strip()` = `Character.isWhitespace`; neither strips NBSP.
* `StringBuilder` for loops (unsynchronized); `StringBuffer` is synchronized legacy.
* `+` → `invokedynamic`/`StringConcatFactory` since Java 9; constants are folded.
* `split` uses regex, drops trailing empties (use limit −1 to keep them).
* Always pass a `Charset`; UTF-8 is the default since Java 18.
* Text blocks: normalize line endings → strip incidental indentation → interpret escapes; `\s` and `\<newline>` give fine control.

---

## 19. Glossary

| Term | Definition |
| :--- | :--- |
| **Code point** | The integer Unicode assigns to a character (e.g., U+1F600). |
| **Code unit** | One 16-bit `char` in UTF-16. |
| **Surrogate pair** | Two code units encoding one code point above U+FFFF. |
| **Grapheme cluster** | A user-perceived character, possibly several code points. |
| **Charset** | A mapping between characters and bytes (UTF-8, ISO-8859-1, …). |
| **Mojibake** | Garbled text from decoding bytes with the wrong charset. |
| **Incidental whitespace** | Text-block indentation that exists only to align with source code and is removed by the compiler. |

## 20. References
* JLS §3.10.5 (String literals), §3.10.6 (Text blocks), §15.18.1 (String concatenation)
* JEP 254 (Compact Strings), JEP 280 (Indify String Concatenation), JEP 378 (Text Blocks), JEP 400 (UTF-8 by Default)
* Javadoc: `java.lang.String`, `java.lang.StringBuilder`, `java.lang.Character`, `java.nio.charset.StandardCharsets`
