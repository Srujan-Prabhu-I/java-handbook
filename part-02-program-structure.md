# Part 2 — Program Structure & Your First Program

> **Prerequisites:** Part 1.

---

## Overview

You've learned *how* Java executes (Part 1). Now it's time to understand *how* a Java source file is structured — what rules govern it, how classes map to files, why only one public class is allowed per file, and what the `main` method signature actually means.

These rules aren't arbitrary. They emerge from Java's design philosophy: predictable file-to-class mapping, straightforward compilation, and a well-defined program entry point. This part covers the structural rules of Java programs from the ground up.

---

## Learning Objectives

- Understand the structure of a Java source file (package, imports, class declarations)
- Explain why only one `public` class per `.java` file is allowed
- Deconstruct the `public static void main(String[] args)` signature
- Know the compilation and execution commands
- Understand the relationship between file names and class names

---

## Formal Definitions

### Source File
A **Java source file** is a plain-text file with a `.java` extension containing one or more class, interface, enum, or record declarations, along with optional package and import statements.

### Compilation Unit
A **compilation unit** is the formal term for a single `.java` file. It is the smallest unit processed by `javac`. Each compilation unit belongs to exactly one package.

### Package
A **package** is a namespace that groups related classes and interfaces. Packages map directly to directory structures on the file system. They prevent naming conflicts and control access.

### Entry Point
The **entry point** of a Java application is the `main` method with the exact signature `public static void main(String[] args)`. The JVM looks for this method in the class specified at launch.

---

## Core Concepts

### Structure of a Java Source File

Every `.java` file follows this exact ordering:

```java
// 1. Package declaration (optional, but always used in practice)
package com.example.myapp;

// 2. Import statements (optional)
import java.util.List;
import java.util.ArrayList;

// 3. Type declarations (classes, interfaces, enums, records)
public class MyApplication {
    // fields, constructors, methods
}

class Helper {
    // another class in the same file (non-public)

}
```

**Rules:**
1. **Package declaration** must be the first non-comment statement (if present)
2. **Import statements** come after the package declaration
3. **Type declarations** come after imports
4. This order is enforced by the compiler — violating it causes a compilation error

> **Words you haven't met yet.** The example mentions things taught later. For now: a **class** is the container your code lives in (Part 15). *Interfaces*, *enums* and *records* are other kinds of types (Parts 22, 26 and 28). `List` and `ArrayList` are collection classes (Part 35); here they only show what an `import` line looks like.


### The One-Public-Class Rule

> **Rule:** A `.java` file can contain **at most one `public` class**, and if a public class exists, the **file name must exactly match** the public class name (case-sensitive).

```
// File: Calculator.java ✓
public class Calculator { ... }
class CalculatorHelper { ... }  // non-public class — allowed

// File: Calculator.java ✗
public class Calculator { ... }

public class Helper { ... }  // COMPILE ERROR: only one public class allowed
```

**Why does this rule exist?**

It exists for the **compiler**, not the runtime. When `javac` compiles code that uses `com.example.Calculator` and that class hasn't been compiled yet, `javac` must find its *source* file. Because a public class must live in a file of the same name, the compiler knows exactly where to look:

```
Package: com.example
Class:   Calculator

Source:  com/example/Calculator.java   ← javac can find it without scanning
Output:  com/example/Calculator.class  ← one .class file per class, always
```

Public classes are the ones other files are expected to reference, so they are the ones that need a predictable source location. (The JLS phrases this as a rule a compiler *may* enforce for types referenced from other compilation units; `javac` enforces it.)

> **Common wrong answer:** "So the ClassLoader can find the class." The ClassLoader never reads `.java` files — it loads `.class` files, and **every** class (public or not) is compiled into its own `.class` file anyway (see below). The rule is purely about locating source code at compile time.

**What happens during compilation?**

Each class in a source file produces its **own `.class` file**, regardless of how many classes are in the `.java` file:

```
Calculator.java  →  javac  →  Calculator.class

                              CalculatorHelper.class
```

**Can a file have zero public classes?**

Yes. A `.java` file can contain only package-private (default access) classes. In this case, the file name does not need to match any class name — but by convention, it should match the primary class.

> **Try it yourself.** Make the compiler enforce the rule, so you recognise the message later. Save this as `Calc.java`:
>
> ```java
> public class Calculator {
> }
> ```
>
> ```text
> > javac Calc.java
> Calc.java:1: error: class Calculator is public, should be declared in a file named Calculator.java
> public class Calculator {
>        ^
> 1 error
> ```
>
> Now rename the file to `Calculator.java` and add a second public class below the first one:
>
> ```text
> Calculator.java:4: error: class Helper is public, should be declared in a file named Helper.java
> public class Helper {
>        ^
> ```
>
> The message tells you the real rule: **every public class must sit in a file named after it**, so two public classes can never share one file. Finally, make `Helper` non-public (`class CalculatorHelper { }`), compile again and list the folder: you get `Calculator.class` *and* `CalculatorHelper.class`, one per class.
>
> "Package-private" (no `public` in front) means "visible only inside the same package". Part 18 covers access levels.


### The `main` Method — Java's Entry Point

```java
public static void main(String[] args) {
    // program starts here

}
```

This is the **classic** entry point, and what you will see in Spring Boot applications and in most codebases. Each keyword has a reason:

| Keyword | Why It's There |
|---------|---------------|
| `public` | The JVM must access this method from outside the class. If it were `private`, the JVM couldn't invoke it. |
| `static` | The JVM calls `main()` *before* creating any objects. A static method belongs to the class, not an instance — so no object creation is needed. |
| `void` | The method returns nothing to the JVM. The exit status is communicated via `System.exit(int)` if needed. |
| `main` | This exact name is what the JVM searches for. It is not a keyword — it's a convention enforced by the JVM specification. |
| `String[] args` | Command-line arguments passed to the program. The parameter name (`args`) can be anything, but the type (`String[]`) is fixed. |

> **Try it yourself: command-line arguments.** `String[]` means "an array of Strings", a numbered list of words. Arrays are taught in Part 7; for now you only need `args.length` (how many there are) and `args[0]` (the first one).
>
> ```java
> public class Greet {
>     public static void main(String[] args) {
>         System.out.println("Arguments received: " + args.length);
>         System.out.println("First one: " + args[0]);
>     }
> }
> ```
>
> ```text
> > javac Greet.java
> > java Greet Alice Bob
> Arguments received: 2
> First one: Alice
>
> > java Greet
> Arguments received: 0
> Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 0 out of bounds for length 0
> 	at Greet.main(Greet.java:4)
> ```
>
> The words after the class name become `args`. With no words, `args` is empty, and asking for `args[0]` crashes the program. Read the error from the bottom up: line 4 of `Greet.java` asked for a position that doesn't exist. (`+` here joins text and numbers into one String; Part 4 explains it.)
>
> If a class has no `main` at all, compiling works but running fails:
>
> ```text
> > java NoMain
> Error: Main method not found in class NoMain, please define the main method as:
>    public static void main(String[] args)
> ```


**Valid variations:**

```java
// All of these are valid main method signatures:
public static void main(String[] args) { }
public static void main(String args[]) { }    // C-style array syntax
public static void main(String... args) { }   // varargs (Java 5+)

```

**Java 25: instance `main` methods and compact source files (JEP 512, final).**
After previews in Java 21–24, Java 25 made a simpler entry point standard for small programs and learning:

```java
// File: Hello.java — a "compact source file": no class declaration needed
void main() {
    IO.println("Hello, World!");   // java.lang.IO: simple console helpers (Java 25)
}
```

Run it with `java Hello.java`. The rules the launcher now follows:
- `main` may be an **instance** method and may omit `String[] args`. If it is an instance method, the launcher creates an object using the class's no-argument constructor and calls `main` on it.
- If both `main(String[])` and `main()` exist, the one with the `String[]` parameter is chosen.
- `public` is no longer required; `static` is optional.

For applications (and interviews), keep using `public static void main(String[] args)` — it works on every Java version, and frameworks generate it. Know the Java 25 rules so you aren't surprised when an interviewer asks "is `static` still mandatory?" (Answer: not since Java 25 — but the classic signature remains the norm.)

> **Try it yourself.** Save the compact `Hello.java` from above and run `java Hello.java`. It prints `Hello, World!`. You can also compile it normally: `javac Hello.java` creates `Hello.class` (the compiler invents a class named after the file), and `java Hello` runs it.
>
> In this handbook, and in real projects, you'll keep seeing the classic `public class … { public static void main(String[] args) … }` form, so get comfortable with both.


### Hello World — Deconstructed

```java
package com.example;

public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }

}
```

Breaking down `System.out.println("Hello, World!")`:

```
System        → A final class in java.lang (auto-imported)
  .out        → A static field of type PrintStream (standard output stream)
    .println  → An instance method of PrintStream that prints a line

      ("Hello, World!")  → The String argument
```

> **In plain words.**
>
> - A **field** is a variable that belongs to a class or object. `out` is a field of `System`.
> - **static** means it belongs to the class itself, so you write `System.out` without creating anything first.
> - `PrintStream` is the class of the object stored in `out`; it knows how to write text.
> - A **method** is a named block of code. `println` prints its argument and then moves to a new line; `print` prints without the new line.
>
> Classes, objects, fields and static are all taught properly in Part 15. Until then, treat `System.out.println(...)` as "print this line".


### Compilation and Execution

```bash
# Compile (creates HelloWorld.class in current directory)
$ javac HelloWorld.java

# Compile with package structure (recommended)
$ javac -d out src/com/example/HelloWorld.java
#   -d out  → place .class files in the "out" directory, maintaining package structure

# Execute (specify the fully-qualified class name, not the file name)
$ java com.example.HelloWorld
#   Note: no .class extension, use dots not slashes

# Execute with classpath
$ java -cp out com.example.HelloWorld

# Since Java 11: Single-file source-code launch (no explicit compile step)
$ java HelloWorld.java

#   Compiles in memory and runs. Java 11–21: the program must fit in that one file.
#   Java 22+ (JEP 458): the launched file may use classes from other .java files in the same
#   directory tree — the launcher compiles them on demand. (Real projects still use Maven/Gradle.)
```

> **Try it yourself: a class inside a package.** Make this folder layout and save the packaged `HelloWorld` above as the `.java` file:
>
> ```text
> src/
> └── com/
>     └── example/
>         └── HelloWorld.java      (first line: package com.example;)
> ```
>
> Then, from the folder that contains `src`:
>
> ```text
> > javac -d out src/com/example/HelloWorld.java
> > java -cp out com.example.HelloWorld
> Hello, World!
> ```
>
> `javac -d out` created `out/com/example/HelloWorld.class`, recreating the package as folders. The most common beginner mistake is to use the short name:
>
> ```text
> > java -cp out HelloWorld
> Error: Could not find or load main class HelloWorld
> Caused by: java.lang.ClassNotFoundException: HelloWorld
> ```
>
> Once a class is in a package, its real name is the **fully-qualified name**: `com.example.HelloWorld`. `-cp out` (classpath) tells the JVM which folder to search for `.class` files.


### Statements, Comments and Names

The handbook goes straight from Hello World to packages. Before that, here are the small rules every Java line follows. You'll use them in every program from now on.

#### Statements and blocks

- A **statement** is one instruction, such as `int count = 25;` or `System.out.println(count);`. Most statements **end with a semicolon** `;`. Forget it and `javac` says `';' expected`.
- A **block** is a group of statements between braces `{ }`. Classes, methods, `if` and loops all use blocks. Every `{` needs a matching `}`.
- Java ignores extra spaces, tabs and line breaks. Indent anyway (4 spaces per level is the norm), because people need to read your code.

#### Comments

Comments are notes for humans. The compiler throws them away, so they don't reach the `.class` file.

```java
/*
 * A block comment can span
 * several lines.
 */
public class Basics {

    /** A Javadoc comment: documents the method below. */
    public static void main(String[] args) {
        // A line comment: the compiler ignores everything after //
        int studentCount = 25;                  // a statement ends with ;
        int maxScore = 100;
        System.out.println(studentCount);       /* comments can sit mid-line too */
        System.out.println(maxScore);

        {   // a block groups statements between braces
            int inside = 1;
            System.out.println(inside);
        }
    }
}
```

This prints `25`, `100` and `1`, one per line. (`int studentCount = 25;` creates a whole-number *variable*; Part 3 is all about variables.)

| Comment | Syntax | Use it for |
|---|---|---|
| Line | `// …` | short notes, temporarily disabling one line |
| Block | `/* … */` | longer notes |
| Javadoc | `/** … */` | documenting classes and methods; the `javadoc` tool (Part 1) turns these into HTML docs |

Write comments that explain **why**, not what: `i++; // increment i` adds nothing, while `// retry once: the payment gateway drops the first call after idle` saves the next reader real time.

#### Names (identifiers)

The names you choose for classes, methods and variables are called **identifiers**.

**Rules (the compiler enforces them):**
- Use letters, digits, `_` and `$`, but don't start with a digit. `2count` is illegal, while `count2` is fine.
- No spaces, and you can't use a **keyword** (a word Java reserves) such as `class`, `int`, `public`, `static`, `void`, `new`, `if` or `for`.
- Names are **case-sensitive**: `count` and `Count` are different names, and `system` is not `System`.

```text
int 2count = 0;              ->  error: not a statement
int class = 0;               ->  error: not a statement   (class is a keyword)
system.out.println("hi");    ->  error: package system does not exist
System.out.println(Count);   ->  error: cannot find symbol  (the variable is called count)
```

Notice that the error messages don't say "bad name". Learn to suspect a naming mistake when you see `not a statement` or `cannot find symbol`.

**Conventions (everyone follows them, so follow them too):**

| Kind of name | Style | Examples |
|---|---|---|
| Class, interface, record, enum | `PascalCase` (each word capitalised) | `HelloWorld`, `OrderService` |
| Method, variable | `camelCase` (first word lowercase) | `main`, `studentCount`, `calculateTotal` |
| Constant (`static final`) | `UPPER_SNAKE_CASE` | `MAX_SCORE`, `DEFAULT_TIMEOUT` |
| Package | all lowercase, dots | `com.example.myapp` |

Choose names that say what something holds or does: `totalPrice`, not `tp` or `x2`. `_` and `$` are legal but unusual in normal code; leave `$` to generated code.


---

## Deep Dive

### Package Naming Conventions

```
com.company.project.module.submodule
 │    │       │       │       │
 │    │       │       │       └── Specific submodule
 │    │       │       └── Feature/module name
 │    │       └── Project name
 │    └── Company name

 └── Top-level domain (reversed)
```

| Convention | Example |
|-----------|---------|
| Reversed domain | `com.google.guava` |
| Lowercase only | `com.example.myapp` (never `com.example.MyApp`) |
| No Java keywords | `com.example.mypackage` (never `com.example.class`) |

**The default package:**
If no `package` statement is present, the class belongs to the **default (unnamed) package**. This is acceptable for quick tests but **never used in production** — classes in the default package cannot be imported by classes in named packages.

### Import Mechanics

```java
// Specific import (preferred — explicit and clear)
import java.util.ArrayList;

// Wildcard import (imports all public types from the package)
import java.util.*;

// Static import (imports static members)
import static java.lang.Math.PI;

import static java.lang.Math.*;
```

**What `import` does NOT do:**
- It does not "include" code (unlike C's `#include`)
- It does not increase bytecode size
- It is purely a **compile-time convenience** — it tells the compiler the full class name so you can use the short name

Without import, you can always use the **fully-qualified name**:
```java

java.util.List<String> names = new java.util.ArrayList<>();
```

**`java.lang` is auto-imported.** You never need to write `import java.lang.String` or `import java.lang.System`.

### Multiple Classes in One File — When and Why

Having multiple classes in one file is **legal but uncommon** in production code. It's used for:

1. **Small helper classes** that are only relevant to the primary class
2. **Examples and tutorials** (for brevity)

In professional codebases, the convention is **one top-level class per file**. IDEs enforce this, and it makes navigation trivial.

**Inner classes** (classes defined *inside* another class) are different — they are covered in Part 20 and are a standard Java feature.

### The `java.lang` Auto-Import

The following classes are always available without import:

| Class | Purpose |
|-------|---------|
| `Object` | Root of all class hierarchies |
| `String` | Immutable character sequences |
| `System` | Standard I/O, environment access |
| `Math` | Mathematical functions |
| `Integer`, `Long`, `Double`, etc. | Wrapper classes for primitives |
| `Thread` | Threading support |
| `Exception`, `RuntimeException` | Exception hierarchy roots |
| `StringBuilder` | Mutable character sequences |
| `Comparable` | Natural ordering interface |

> **Don't learn this table now.** Every class here gets its own part later: wrappers in Part 17, `Thread` in Part 48, exceptions in Part 23, `StringBuilder` in Part 8 and `Comparable` in Part 37. The point today is only that `java.lang` classes need no `import`. Everything else (`java.util.List`, `java.util.Scanner`, …) does.


---

## Common Misconceptions

| Misconception | Reality |
|--------------|---------|
| "File name MUST match the class name" | Only if the class is `public`. Non-public classes can have any file name. |
| "A .java file can only have one class" | It can have multiple classes — but at most one `public` class. |
| "import increases the .class file size" | No. Import is a compile-time shortcut only. It doesn't add any bytecode. |
| "`main` is a Java keyword" | `main` is not a keyword. It's a standard method name that the JVM is programmed to look for. You can have methods called `main` with different signatures. |
| "You must always compile before running" | Since Java 11, single-file programs can be run directly with `java File.java`. |
| "`String args[]` won't work" | Both `String[] args` and `String args[]` are valid. The former is preferred Java style. |

---

## Interview Notes

### Frequently Asked Questions

**Q: Why can there be only one public class in a Java file?**
> So the *compiler* can find the source of a public class from its name: `com.example.Calculator` must be in `com/example/Calculator.java`. Public classes are the ones referenced from other files, so they need a predictable source location. It has nothing to do with the ClassLoader — every class, public or not, is compiled to its own `.class` file.

**Q: Can we run a Java program without a `main` method?**
> No — the launcher needs an entry point. Before Java 7, a `static { }` block could run code and call `System.exit()` before the missing-`main` error appeared; modern launchers check for `main` first. Since Java 25 the entry point can be a simpler instance `void main()` (JEP 512), but some `main` is still required. (Frameworks like Spring Boot also start from a `main` method.)

**Q: What is the default package?**
> The unnamed package that a class belongs to when no `package` statement is declared. Classes in the default package cannot be imported by classes in named packages, making it unsuitable for anything beyond trivial experiments.

**Q: Can the `main` method be overloaded?**
> Yes. You can have multiple `main` methods with different parameter lists. However, only `main(String[])` is recognized as the entry point by the JVM. The others are ordinary methods.

**Q: What happens if `main` is not `static`?**
> It depends on the Java version. Up to Java 24 (without preview features), the launcher refuses to run it and prints *"Error: Main method is not static in class X, please define the main method as: public static void main(String[] args)"*. Since Java 25, an instance `main` is legal: the launcher instantiates the class through its no-argument constructor and calls `main` on that object (and fails if there is no such constructor).

---

## Best Practices

1. **Always declare a package** — never use the default package in real projects.
2. **One top-level class per file** — even though Java allows multiple, one-per-file is the universal convention.
3. **Use specific imports** over wildcards — `import java.util.List` is clearer than `import java.util.*` and avoids ambiguity.
4. **Match file names to class names** even for non-public classes — it aids navigation.
5. **Follow the reverse-domain package convention** — `com.yourcompany.project.module`.
6. **Use `java SourceFile.java`** (Java 11+) for quick experiments instead of compiling separately.

---

## Backend Perspective

### How This Applies in Spring Boot

**Package structure matters enormously in Spring Boot:**

```
com.example.myapp/
├── MyApplication.java          ← @SpringBootApplication (main class)
├── controller/
│   └── UserController.java     ← @RestController
├── service/
│   └── UserService.java        ← @Service
├── repository/
│   └── UserRepository.java     ← @Repository
└── model/

    └── User.java               ← @Entity
```

- **Component scanning** starts from the package of the `@SpringBootApplication` class and scans all sub-packages. If your main class is in `com.example.myapp`, Spring will find beans in `com.example.myapp.service` but NOT in `com.example.other`.
- The **one-class-per-file** convention is strictly followed.
- The `main` method in a Spring Boot app:

```java
@SpringBootApplication
public class MyApplication {
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
        // Spring takes over from here — creating the IoC container,
        // scanning for beans, starting the embedded server
    }

}
```

---

## Quick Revision Summary

- A `.java` file (compilation unit) has three sections in order: **package → imports → type declarations**
- **One public class per file** — file name must match the public class name (case-sensitive)
- This rule lets the **compiler** find a public class's source file from its name (not a ClassLoader concern)
- Each class in a file compiles to its **own `.class` file**
- `public static void main(String[] args)` — the classic, universal entry point:
  - `public` → launcher accessibility
  - `static` → no object needed to start
  - `void` → returns nothing (use `System.exit(code)` for an exit status)
  - `main` → the name the launcher looks for (not a keyword)
  - `String[]` → command-line arguments
- **Java 25 (JEP 512):** compact source files and instance `void main()` are standard; `public`/`static`/`args` become optional
- `java.lang.*` is auto-imported
- `import` is compile-time only — no bytecode impact
- Default package = no `package` declaration = unusable in production
- Since Java 11: `java File.java` runs source programs without explicit compilation (single file until Java 21; multi-file since Java 22)

---

## Glossary

| Term | Definition |
|------|-----------|
| **Compilation Unit** | A single `.java` source file — the smallest unit of compilation |
| **Package** | A namespace grouping related classes, mapped to directory structure |
| **Default Package** | The unnamed package used when no `package` statement is declared |
| **Fully-Qualified Name** | The complete name including package, e.g., `java.util.ArrayList` |
| **Import** | A compile-time directive that allows using short class names |
| **Static Import** | Importing static members directly (e.g., `Math.PI` as just `PI`) |
| **Entry Point** | The `main` method where JVM execution begins |
| **Wildcard Import** | `import package.*` — imports all public types from a package |

---

## References

- [Creating a Java Program — dev.java](https://dev.java/learn/getting-started-with-java/)
- [Packages — Oracle Java Tutorials](https://docs.oracle.com/javase/tutorial/java/package/)
- [JEP 512: Compact Source Files and Instance Main Methods (Java 25)](https://openjdk.org/jeps/512)
- [JLS §7.6: Top-Level Type Declarations](https://docs.oracle.com/javase/specs/jls/se21/html/jls-7.html#jls-7.6)
