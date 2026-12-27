# Part 13 — Console I/O & Fast Input

> **Prerequisites:** Parts 1–8 and the exceptions primer in Part 5. (Streams of bytes in general are covered in Part 62.)

---

## Overview

Backend services rarely read from a keyboard, but console I/O still matters:
- It is how you write CLI tools, scripts and quick experiments.
- It is the **only** I/O in coding-interview platforms and competitive programming, where slow input handling can make a correct solution time out.
- It introduces ideas used by all Java I/O: standard streams, buffering, flushing, and character encoding.

## Learning Objectives
1. Explain `System.in`, `System.out`, `System.err` and how they map to the OS standard streams.
2. Read input with `Scanner` and avoid its classic bugs (`nextInt()` + `nextLine()`, infinite loops on bad input).
3. Read and write fast with `BufferedReader`, `StringTokenizer` and `PrintWriter`/`StringBuilder` — the standard DSA template.
4. Understand buffering, `flush()`, and why you must not close `System.in`.

---

## 1. Standard Streams

When the OS starts a process (the JVM), it gives it three open streams, identified by file descriptors:

| Stream | FD | Java | Default destination |
|---|---|---|---|
| Standard input | 0 | `System.in` (`InputStream`) | keyboard / piped input |
| Standard output | 1 | `System.out` (`PrintStream`) | terminal |
| Standard error | 2 | `System.err` (`PrintStream`) | terminal |

They can be redirected by the shell without the program knowing:
```bash
java App < input.txt > output.txt 2> errors.log
```
and inside Java with `System.setIn(...)`, `System.setOut(...)`, `System.setErr(...)` (the fields are `final`, but these native setters replace them).

**Containers & logging:** in Docker/Kubernetes, applications log to stdout/stderr and the platform collects the streams. Logging frameworks (Logback, Log4j2) write there for you — application code should use a logger, not `System.out`.

---

## 2. `System.out`: `PrintStream`

```java
System.out.println("Hello");          // text + line separator
System.out.print("No newline");
System.out.printf("%s is %d%n", "Alice", 30);   // formatted (same specifiers as String.format, Part 8)
System.err.println("Something went wrong");      // separate stream; may interleave unpredictably with out
```

Things to know:
- **Never throws `IOException`.** Errors set an internal flag you can check with `checkError()`. (Convenient for printing, risky for important output.)
- **Thread-safe:** each call locks the stream. Hundreds of threads calling `println` contend on that lock — one more reason servers use asynchronous loggers.
- **Buffering:** `System.out` is buffered and configured to flush on `println` and on writing a newline. `print("Processing...")` may not appear until you call `System.out.flush()`.
- **Encoding:** characters are encoded using the console's encoding (`stdout.encoding` system property, Java 18+). Mis-matched terminal encodings are why non-ASCII output sometimes appears garbled.

---

## 3. Reading Input with `Scanner`

```java
Scanner sc = new Scanner(System.in);
int n = sc.nextInt();          // next token parsed as int
String word = sc.next();       // next whitespace-delimited token
double d = sc.nextDouble();
String line = sc.nextLine();   // rest of the current line (without the line terminator)
while (sc.hasNextInt()) { int x = sc.nextInt(); }   // read until no more ints
```

> **Your first interactive program.** The lines above are fragments. Here is a complete program you can run and type into:
>
> ```java
> import java.util.Scanner;
>
> public class Greeter {
>     public static void main(String[] args) {
>         Scanner sc = new Scanner(System.in);
>
>         System.out.print("Your name: ");
>         String name = sc.nextLine();          // reads the whole line
>
>         System.out.print("Two numbers: ");
>         int a = sc.nextInt();
>         int b = sc.nextInt();
>
>         System.out.println("Hi " + name + ", " + a + " + " + b + " = " + (a + b));
>     }
> }
> ```
>
> ```text
> Your name: Asha Rao
> Two numbers: 7 35
> Hi Asha Rao, 7 + 35 = 42
> ```
>
> - `Scanner` is in `java.util`, so it needs the `import`.
> - The two numbers can be typed on one line or on two; whitespace and Enter both separate tokens.
> - Typing `abc` when a number is expected crashes with `java.util.InputMismatchException`. Bug 2 below shows how to recover.
> - Run it from a **terminal**, with `java Greeter.java` or `javac` then `java`. An IDE "output" panel that isn't a real terminal may not let you type.


`Scanner` splits input into **tokens** using a delimiter regex (default: any whitespace) and parses them, honoring the default **locale** (in some locales `nextDouble()` expects `3,14` instead of `3.14`; use `sc.useLocale(Locale.ROOT)` if this bites you).

### Bug 1: `nextInt()` followed by `nextLine()`
```java
System.out.print("Age: ");
int age = sc.nextInt();        // user types 25<Enter>; buffer: "25\n" → reads 25, LEAVES "\n"
System.out.print("Name: ");
String name = sc.nextLine();   // immediately reads the leftover "" up to that "\n"
```
`nextInt()` consumes only the token; the newline stays. `nextLine()` then returns the empty remainder of that line. **Fix:** call `sc.nextLine()` once after `nextInt()` to discard the rest of the line, or read every line with `nextLine()` and parse it (`Integer.parseInt(line.trim())`).

> **See it happen.** With `25`, Enter, `Asha`, Enter as input, the program prints `[25] []`: the name is empty. `nextLine()` returned the empty rest of the `25` line, and `Asha` was never read.


### Bug 2: infinite loop on invalid input
```java
while (true) {
    try { int v = sc.nextInt(); break; }
    catch (InputMismatchException e) {
        System.out.println("Not a number");
        sc.next();   // REQUIRED: consume the bad token, or nextInt() fails on it forever
    }
}
```

### Bug 3: closing `System.in`
`sc.close()` closes the underlying stream. Closing a `Scanner` that wraps `System.in` closes standard input for the whole JVM; any later read fails with `NoSuchElementException`. Rule: **close only streams you opened.** (A `Scanner` over a file should be closed — use try-with-resources.)

### Why `Scanner` is slow
Every token goes through regex matching and locale-aware parsing, and its buffer is small (1024 chars). For 10⁵–10⁶ numbers this can cost hundreds of milliseconds — enough to fail a time limit.

---

## 4. Fast Input & Output (the DSA Template)

```java
import java.io.*;
import java.util.*;

public class Main {
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        PrintWriter out = new PrintWriter(new BufferedWriter(new OutputStreamWriter(System.out)));

        int t = Integer.parseInt(br.readLine().trim());           // number of test cases
        while (t-- > 0) {
            StringTokenizer st = new StringTokenizer(br.readLine());
            int n = Integer.parseInt(st.nextToken());
            long[] a = new long[n];
            st = new StringTokenizer(br.readLine());
            for (int i = 0; i < n; i++) a[i] = Long.parseLong(st.nextToken());

            long sum = 0;
            for (long x : a) sum += x;
            out.println(sum);                                     // buffered: no syscall per line
        }
        out.flush();                                              // MUST flush (or close) at the end
    }
}
```

Why this is fast:
- `BufferedReader` reads large chunks (8 KB by default) and `readLine()` just scans for `\n`.
- `StringTokenizer` splits on spaces without regex (it is a legacy class, but ideal here). `line.split(" ")` also works but uses more allocation; `split("\\s+")` uses regex.
- `PrintWriter` over a `BufferedWriter` accumulates output and writes it in large blocks. Printing 10⁵ lines with `System.out.println` can be several times slower because each call takes a lock and may flush.
- **Forgetting `out.flush()`** is the classic bug: the program runs correctly and prints nothing.

> **Try it yourself.** Save the template as `Main.java` and the input below as `input.txt`, then run `java Main.java < input.txt`. The `<` feeds the file in as if you had typed it.
>
> ```text
> 2
> 3
> 1 2 3
> 2
> 1000000000 1000000000
> ```
>
> ```text
> 6
> 2000000000
> ```
>
> The second answer doesn't fit in an `int`, which is why the template reads into `long`. `throws IOException` on `main` is needed because `readLine()` can fail with a *checked* exception (Part 5 primer; Part 23 covers it fully).


### Reading tokens across lines
Inputs sometimes spread numbers over arbitrary line breaks. A tiny helper handles that:
```java
static BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
static StringTokenizer st;

static String next() throws IOException {
    while (st == null || !st.hasMoreTokens()) {
        String line = br.readLine();
        if (line == null) return null;          // end of input
        st = new StringTokenizer(line);
    }
    return st.nextToken();
}
static int nextInt() throws IOException { return Integer.parseInt(next()); }
```

### Reading until end of input
```java
String line;
while ((line = br.readLine()) != null) { /* process line */ }   // readLine() returns null at EOF
```

### LeetCode vs competitive programming
On LeetCode you implement a method; the platform does the I/O, so none of this is needed. On Codeforces/AtCoder/HackerRank/company online assessments with stdin input, use the template above.

---

## 5. `System.console()`

Returns a `java.io.Console` attached to the real terminal, offering `readLine()` and `readPassword()` (no echo; returns `char[]` so you can wipe it). It returns `null` when there is no interactive terminal (IDE run configurations on some platforms, redirected streams, background services) — always null-check. Java 22+ reports a console in more environments, but code must still handle `null`.

---

## 6. Buffering and `flush()` in General

Every unbuffered `read()`/`write()` on a raw stream can become a system call (a switch into the OS kernel). Buffering trades a little memory for far fewer system calls. The price is that **output may sit in memory** until the buffer is full, `flush()` is called, or the stream is closed. If the JVM exits abruptly (e.g., `Runtime.halt`, a crash), unflushed data is lost. (Normal `System.exit` runs shutdown hooks but does **not** flush your own `PrintWriter` unless you close it.)

---

## 7. Common Bugs

1. `nextInt()` then `nextLine()` returns `""` — consume the leftover newline.
2. Infinite loop on `InputMismatchException` — consume the bad token with `next()`.
3. Closing a `Scanner` on `System.in` — later reads fail.
4. Forgetting to `flush()` a `PrintWriter` — no output.
5. `Integer.parseInt(" 5")` throws `NumberFormatException` — trim lines first (or tokenize).
6. Using `int` for sums of large inputs — overflow; read and sum in `long`.
7. `Scanner.nextDouble()` failing on `3.14` under a comma-decimal locale.

---

## 8. Interview Notes (Q&A)

1. **Q:** What are `System.in`, `out` and `err`? **A:** The process's standard input, output and error streams (file descriptors 0, 1, 2), exposed as an `InputStream` and two `PrintStream`s.
2. **Q:** Why does `nextLine()` return an empty string right after `nextInt()`? **A:** `nextInt()` reads only the number and leaves the line terminator; `nextLine()` returns the (empty) rest of that line.
3. **Q:** Why is `BufferedReader` faster than `Scanner`? **A:** It reads large blocks and finds line breaks without regex or locale-aware parsing; you parse numbers yourself with `Integer.parseInt`.
4. **Q:** Why should you not close a `Scanner` wrapping `System.in`? **A:** Closing it closes `System.in` itself, which cannot be reopened in that JVM.
5. **Q:** Does `System.out.println` throw `IOException`? **A:** No; `PrintStream` swallows I/O errors and sets an error flag (`checkError()`).
6. **Q:** Why might output not appear? **A:** It's buffered. `print` without a newline, or a `PrintWriter` that was never flushed/closed, keeps data in memory.
7. **Q:** Why is `System.out.println` bad for logging in a server? **A:** It's synchronous and lock-protected (contention under load), has no levels/structure/routing, and can't be configured — use SLF4J with Logback/Log4j2.
8. **Q:** What does `readLine()` return at end of input? **A:** `null`.

---

## 9. Best Practices

1. Use `Scanner` for small interactive programs; use `BufferedReader` + `StringTokenizer` + `PrintWriter` for large inputs.
2. Always flush (or close) output writers you create.
3. Don't close `System.in`/`System.out`; close streams you open, with try-with-resources.
4. Read numeric input into `long` when sums or products can be large.
5. In services, use a logging framework writing to stdout/stderr, not `System.out`.

---

## 10. Quick Revision Summary

* Standard streams: in (0), out (1), err (2); redirectable by the shell.
* `PrintStream` never throws, is synchronized, flushes on newline when auto-flush is on.
* `Scanner`: convenient, regex/locale-based, slow; watch `nextInt`/`nextLine` and bad tokens.
* Fast template: `BufferedReader` + `StringTokenizer` + `PrintWriter` (+ `flush()`).
* `readLine()` returns `null` at EOF; `System.console()` may return `null`.

## 11. References
* Javadoc: `java.util.Scanner`, `java.io.BufferedReader`, `java.io.PrintWriter`, `java.io.Console`
* JEP 400: UTF-8 by Default (and the `stdout.encoding` property)
