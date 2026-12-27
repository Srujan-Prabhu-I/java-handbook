# Part 25 — Generics: Type Safety, Wildcards & Type Erasure

> **Prerequisites:** Parts 15–22. Collections (Part 33+) use generics everywhere, so this chapter comes first; examples use `List` and `Map`, which you only need to know as "a list" and "a key→value map" for now.

---

## Overview

Before Java 5, collections held plain `Object`s: you could add a `String` and an `Integer` to the same list and discover the mistake only when a cast failed at runtime. **Generics** let classes, interfaces and methods take **type parameters** (`List<String>`), moving those errors to compile time and removing casts. Java implements generics by **type erasure**, which keeps old bytecode compatible but leads to restrictions every Java developer must understand. This chapter covers generic classes and methods, bounds, wildcards and PECS, erasure and its consequences, and how to read the generic signatures you'll meet in the JDK and Spring.

## Learning Objectives
1. Write generic classes, interfaces and methods, and use the diamond operator.
2. Apply bounded type parameters (`<T extends Comparable<? super T>>`).
3. Explain invariance and use `? extends` / `? super` correctly (PECS).
4. Explain type erasure, bridge methods and the resulting restrictions.
5. Recognise heap pollution, use `@SafeVarargs`, and recover type information with type tokens.

---

## 1. Why Generics

```java
// Before generics
List names = new ArrayList();
names.add("Alice");
names.add(42);                          // compiles!
String n = (String) names.get(1);       // ClassCastException at runtime

// With generics
List<String> typed = new ArrayList<>();
typed.add("Alice");
// typed.add(42);                       // compile error — caught early
String s = typed.get(0);                // no cast needed
```

> **Tested on JDK 25.** The two halves of this example fail at very different times:
>
> ```text
> typed.add(42);                         // with generics: rejected while compiling
>   -> error: incompatible types: int cannot be converted to String
>
> String n = (String) names.get(1);      // raw list: compiles, then crashes when it runs
>   -> Exception in thread "main" java.lang.ClassCastException:
>        class java.lang.Integer cannot be cast to class java.lang.String
> ```
>
> Generics move this whole family of bugs from "a user hits it in production" to "the compiler stops you". The raw-list version also prints `Note: … uses unchecked or unsafe operations` when it compiles. That warning is the compiler telling you it can't check the types.


---

## 2. Generic Classes and Interfaces

```java
public class Box<T> {                    // T is a type parameter
    private T value;
    public void set(T value) { this.value = value; }
    public T get() { return value; }
}

Box<String> b = new Box<>();             // String is the type argument; <> = diamond (Java 7)
b.set("hello");
String v = b.get();

public interface Repository<T, ID> {     // multiple type parameters
    Optional<T> findById(ID id);
    T save(T entity);
}
```
Conventions: `T` type, `E` element, `K`/`V` key/value, `R` result, `ID` identifier, `S`,`U` additional types.

* **Primitives can't be type arguments:** `List<int>` is illegal — use `List<Integer>` (boxing, Part 17). (Project Valhalla aims to lift this in the future.)
* A **raw type** (`List` without arguments) disables generic checks and exists only for compatibility. Don't use raw types.

> **Try it yourself: your own generic class and method.**
>
> ```java
> public class Gen {
>     static class Pair<A, B> {                    // two type parameters
>         private final A first;
>         private final B second;
>         Pair(A first, B second) { this.first = first; this.second = second; }
>         A getFirst() { return first; }
>         B getSecond() { return second; }
>         @Override public String toString() { return "(" + first + ", " + second + ")"; }
>     }
>
>     static <T> T lastOf(T[] items) {             // a generic METHOD: <T> before the return type
>         return items[items.length - 1];
>     }
>
>     public static void main(String[] args) {
>         Pair<String, Integer> score = new Pair<>("Asha", 92);
>         String name = score.getFirst();          // no cast
>         int marks = score.getSecond();           // Integer, auto-unboxed (Part 17)
>         System.out.println(name + " " + marks + " " + score);
>
>         Pair<String, String> city = new Pair<>("Hyderabad", "Telangana");
>         System.out.println(city);
>
>         System.out.println(lastOf(new String[]{"a", "b", "c"}));
>         System.out.println(lastOf(new Integer[]{1, 2, 3}) + 10);   // T = Integer, so + is maths
>     }
> }
> ```
>
> ```text
> Asha 92 (Asha, 92)
> (Hyderabad, Telangana)
> c
> 13
> ```
>
> The same `Pair` class served `<String, Integer>` and `<String, String>` without a single cast. `lastOf` also worked with two different types, and the compiler worked out `T` from the argument each time.


---

## 3. Generic Methods

A method can declare its own type parameters before the return type:

```java
public static <T> T firstOrDefault(List<T> list, T fallback) {
    return list.isEmpty() ? fallback : list.get(0);
}

String s = firstOrDefault(List.of("a", "b"), "none");   // T inferred as String
Integer i = firstOrDefault(List.of(), 7);               // T inferred as Integer
List<String> empty = Collections.<String>emptyList();   // explicit type argument (rarely needed)

public static <K, V> Map<V, K> invert(Map<K, V> map) {
    Map<V, K> out = new HashMap<>();
    map.forEach((k, v) -> out.put(v, k));   // a lambda: "for each key k and value v" (preview — Part 32)
    return out;
}
```

The compiler **infers** type arguments from the arguments and the target type. Static methods can't use the *class's* type parameters (they belong to instances); they declare their own.

---

## 4. Bounded Type Parameters

```java
// T must be a Number (or subclass): we can call Number's methods on it
public static <T extends Number> double sum(List<T> values) {
    double total = 0;
    for (T v : values) total += v.doubleValue();
    return total;
}

// Multiple bounds: at most one class, then interfaces, joined with &
public static <T extends Number & Comparable<T>> T maxOf(List<T> values) { ... }
```

### Reading the JDK's famous signature
```java
public static <T extends Comparable<? super T>> T max(Collection<? extends T> coll)   // Collections.max
```
* `T extends Comparable<? super T>`: `T` must be comparable to `T` **or to a supertype of `T`**. This allows `max` on a `List<java.sql.Date>`, where `Date` implements `Comparable<java.util.Date>` (its superclass) rather than `Comparable<java.sql.Date>`.
* `Collection<? extends T>`: the collection may hold `T` or any subtype.

You'll write `<T extends Comparable<? super T>>` yourself for generic DSA utilities (a generic binary search, a min-heap, a sorted insert).

---

## 5. Invariance and Wildcards

**Generics are invariant:** even though `Integer` is a subtype of `Number`, `List<Integer>` is **not** a subtype of `List<Number>`.

```java
List<Integer> ints = new ArrayList<>(List.of(1, 2));
// List<Number> nums = ints;    // compile error. If it were allowed:
// nums.add(3.14);              // ...a Double would end up inside a List<Integer>!
```

> **The exact error.**
>
> ```text
> List<Number> nums = ints;
>   -> error: incompatible types: List<Integer> cannot be converted to List<Number>
> ```

(Arrays are *covariant* — `Integer[]` *is* a `Number[]` — and pay for it with a runtime `ArrayStoreException` check, Part 7.)

Wildcards let a method accept a family of parameterized types:

| Wildcard | Accepts | Read elements as | Can add |
|---|---|---|---|
| `List<?>` | a list of anything | `Object` | only `null` |
| `List<? extends Number>` | `List<Number>`, `List<Integer>`, `List<Double>`, … | `Number` | only `null` |
| `List<? super Integer>` | `List<Integer>`, `List<Number>`, `List<Object>` | `Object` | `Integer` (and subtypes) |

```java
static double total(List<? extends Number> nums) {   // can READ Numbers from any list of numbers
    double t = 0;
    for (Number n : nums) t += n.doubleValue();
    return t;
}
static void fillWithOnes(List<? super Integer> sink, int count) {   // can WRITE Integers
    for (int i = 0; i < count; i++) sink.add(1);
}
total(List.of(1, 2, 3));          // List<Integer>
total(List.of(1.5, 2.5));         // List<Double>
fillWithOnes(new ArrayList<Number>(), 3);
fillWithOnes(new ArrayList<Object>(), 3);
```

### PECS: Producer `extends`, Consumer `super`
If a parameter **produces** values you read, use `? extends T`; if it **consumes** values you write, use `? super T`; if both, use plain `T`.
```java
public static <T> void copy(List<? super T> dest, List<? extends T> src)   // Collections.copy
```
Wildcards belong in **parameters** of flexible APIs; don't use them in return types (callers would have to deal with them).

### Wildcard capture
You can't add to a `List<?>`, so a method like `swap(List<?> list, int i, int j)` can't be written directly. The trick is a private generic helper that "captures" the unknown type:
```java
public static void swap(List<?> list, int i, int j) { swapHelper(list, i, j); }
private static <T> void swapHelper(List<T> list, int i, int j) {
    T tmp = list.get(i);
    list.set(i, list.get(j));
    list.set(j, tmp);
}
```

---

## 6. Type Erasure

Generics exist **only at compile time**. After type checking, `javac`:
1. replaces each type parameter with its **erasure** — its leftmost bound, or `Object` if unbounded (`<T extends Number>` → `Number`);
2. inserts **casts** where a generic value is used;
3. generates **bridge methods** where needed to keep overriding working.

```java
// Source
Box<String> b = new Box<>();
String s = b.get();
// After erasure (conceptually)
Box b = new Box();
String s = (String) b.get();
```
One class file (`Box.class`) serves every `Box<…>`. Why erasure? **Migration compatibility**: generic code could run on old JVMs and interoperate with pre-generics libraries without recompiling them.

### Bridge methods
```java
interface Node<T> { void setData(T data); }
class IntNode implements Node<Integer> {
    @Override public void setData(Integer data) { ... }
}
```
After erasure, the interface method is `setData(Object)`, but `IntNode` only declares `setData(Integer)` — so the compiler adds a synthetic **bridge**:
```java
public void setData(Object data) { setData((Integer) data); }   // generated
```
Calls through `Node` reach the bridge, which casts and delegates. (Reflection shows both methods; `Method.isBridge()` identifies the generated one.)

### Consequences of erasure (interview favourites)
1. **No `new T()`** — the runtime doesn't know `T`. Pass a factory (`Supplier<T>`) or a `Class<T>`.
2. **No `new T[n]`** or `new List<String>[n]` — arrays need their exact component type at runtime. Use `List<T>`, or `(T[]) new Object[n]` inside a class that never exposes the array (as `ArrayList` does).
3. **No `instanceof List<String>`** — use `instanceof List<?>`. (Since Java 16, `obj instanceof List<String> l` is allowed only when the compiler can prove it's safe from the static type.)
4. **No overloading that differs only by type arguments:** `void print(List<String>)` and `void print(List<Integer>)` both erase to `print(List)` — compile error.
5. **Static fields are shared** by all parameterizations — a static field can't be of type `T`.
6. **Can't catch or throw generic types:** `class MyEx<T> extends Exception` is illegal.
7. `List<String>.class` doesn't exist; there's only `List.class`.

### Getting type information back: type tokens
Erasure removes type arguments from *objects*, but the **declarations** in class files keep them (as "signature" metadata). Libraries exploit this:
```java
// Jackson: an anonymous subclass records List<User> in its superclass declaration
List<User> users = mapper.readValue(json, new TypeReference<List<User>>() {});

// Spring Data reads the type arguments of your repository interface's declaration
interface UserRepository extends JpaRepository<User, Long> { }   // → entity User, id Long
```

---

## 7. Heap Pollution and `@SafeVarargs`

**Heap pollution** is a variable of a parameterized type referring to an object that isn't of that type — possible because of unchecked casts and raw types, and detected only later as a `ClassCastException` in code with no visible cast.

Generic **varargs** create it implicitly: `static <T> List<T> listOf(T... items)` is compiled with a `T[]` that is really an `Object[]` (or the erased bound). The compiler warns ("possible heap pollution"). If the method only *reads* the array and never lets it escape, it's safe — say so with `@SafeVarargs` (allowed on `static`, `final` and `private` methods, and constructors):

```java
@SafeVarargs
public static <T> List<T> listOf(T... items) {
    return List.of(items);        // only reads the array; never stores it or exposes it
}

// UNSAFE — never do this: the T[] is really Object[] and escapes
static <T> T[] toArray(T... items) { return items; }
String[] arr = toArray("a", "b");   // fine here, but called from another generic method it can return Object[] → ClassCastException
```

---

## 8. Common Errors and How to Read Them

| Error/warning | Meaning |
|---|---|
| `incompatible types: List<Integer> cannot be converted to List<Number>` | Invariance — use `List<? extends Number>` |
| `unchecked cast` / `unchecked conversion` | The compiler can't verify a generic cast — possible heap pollution |
| `cannot add to List<? extends T>` (`capture of ?`) | You can't add to a producer-wildcard list |
| `name clash: … have the same erasure` | Two methods differ only in type arguments |
| `generic array creation` | `new T[]` / `new List<String>[]` is illegal |

---

## 9. Interview Notes (Q&A)

**Q1: What is type erasure and why does Java use it?** The compiler checks generic types, then removes type arguments (replacing type parameters with their bounds or `Object`) and inserts casts. It kept bytecode and libraries compatible with pre-Java-5 code.

**Q2: Is `List<String>` a subtype of `List<Object>`?** No — generics are invariant; otherwise you could add an `Integer` to a list of `String`s. `List<String>` is a subtype of `List<?>` and of `List<? extends Object>`.

**Q3: Explain PECS with an example.** Producer-extends, consumer-super: `Collections.copy(List<? super T> dest, List<? extends T> src)` reads from `src` (producer) and writes into `dest` (consumer).

**Q4: Why can't you write `new T()` or `new T[10]`?** `T` is erased, so the runtime doesn't know which class to instantiate or which component type the array needs. Pass a `Supplier<T>`/`Class<T>`, or use `List<T>`.

**Q5: What's the difference between `List<?>`, `List<Object>` and a raw `List`?** `List<?>`: a list of some unknown type — type-safe, read as `Object`, can't add. `List<Object>`: a list that holds any object — you can add anything, but a `List<String>` isn't assignable to it. Raw `List`: no generic checks at all (unsafe, legacy).

**Q6: What is a bridge method?** A synthetic method the compiler generates so that, after erasure, an override with a more specific parameter or return type still overrides the erased supertype method.

**Q7: Can you overload `void f(List<String>)` and `void f(List<Integer>)`?** No — same erasure, so they clash.

**Q8: Why does `Collections.max` declare `<T extends Comparable<? super T>>`?** So it works for types that are comparable via a supertype (e.g., `java.sql.Date` implements `Comparable<java.util.Date>`).

**Q9: How does Jackson deserialize into `List<User>` despite erasure?** `new TypeReference<List<User>>(){}` creates an anonymous subclass whose generic superclass declaration (kept in the class file) records `List<User>`; Jackson reads it via reflection.

**Q10: What does `@SafeVarargs` promise?** That a generic-varargs method doesn't store into or expose its varargs array, so the heap-pollution warning can be suppressed for callers.

---

## 10. Best Practices
1. Never use raw types.
2. Use bounded wildcards in parameters of public APIs (PECS); don't return wildcard types.
3. Prefer `List<T>` over `T[]` in generic code.
4. Make generic methods out of utilities that work on many types.
5. Eliminate unchecked warnings; if one is provably safe, suppress it on the smallest scope with a comment.
6. Use `@SafeVarargs` only when the varargs array is never written or leaked.

---

## 11. Backend Perspective
* **Spring Data:** `JpaRepository<User, Long>` — the type arguments tell Spring the entity and ID types.
* **API envelopes:** `ApiResponse<T>` / `Page<T>` DTOs reuse one structure for many payloads.
* **`ResponseEntity<T>`**, `Optional<T>`, `CompletableFuture<T>`, `List<T>` — almost every Spring signature is generic.
* **JSON:** use `TypeReference`/`ParameterizedTypeReference` (Spring's `RestClient`/`WebClient`) to deserialize generic types.

---

## 12. Quick Revision Summary
- Generics move type errors to compile time and remove casts; `<>` infers type arguments.
- Generic methods declare `<T>` before the return type; bounds with `extends` (one class + interfaces via `&`).
- Invariance: `List<Integer>` is not a `List<Number>`; use `? extends` to read, `? super` to write (PECS).
- Erasure: type parameters → bounds/`Object`, casts inserted, bridge methods generated.
- Erasure forbids `new T()`, `new T[]`, `instanceof List<String>`, overloads differing only by type args, generic exceptions.
- Type tokens recover declared type arguments; `@SafeVarargs` for safe generic varargs.

## 13. References
- JLS §4.5 (Parameterized types), §4.6 (Type erasure), §8.4.8.3, §15.12.2.7 (inference)
- Oracle Java Tutorials: Generics
- *Effective Java*, Chapter 5 (Items 26–33)
