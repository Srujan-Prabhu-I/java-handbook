# Part 46 — `Optional`: Modelling Absence

> **Prerequisites:** Parts 23 (Exceptions), 32 (Lambdas).

---

## Overview

`Optional<T>` (Java 8) is a container that holds either one value or nothing. It was designed for one job: as a **method return type** that forces the caller to think about "no result" — instead of returning `null` and hoping they check. Spring Data's `findById` returns `Optional<T>`, so you'll use it from day one in Spring Boot. Used well, it removes a class of `NullPointerException`s; used badly (as fields, parameters, or with `get()` everywhere), it adds noise without safety.

## Learning Objectives
1. Create `Optional`s and extract values safely.
2. Chain `map`, `flatMap`, `filter`, `or`, `ifPresentOrElse`.
3. Know `orElse` vs `orElseGet` vs `orElseThrow`.
4. Apply the usage guidelines (return types yes; fields, parameters, collections no).
5. Use `Optional` idiomatically with Spring Data and streams.

---

## 1. Creating

```java
Optional<String> a = Optional.of("value");          // value must be non-null (NPE otherwise)
Optional<String> b = Optional.ofNullable(maybeNull); // empty if null
Optional<String> c = Optional.empty();
```

## 2. Consuming

```java
Optional<User> user = repo.findById(id);

user.isPresent(); user.isEmpty();                    // isEmpty: Java 11
user.ifPresent(u -> mailer.welcome(u));
user.ifPresentOrElse(u -> log.info("found {}", u), () -> log.warn("missing {}", id));   // Java 9

User u1 = user.orElse(User.GUEST);                   // default value (always evaluated)
User u2 = user.orElseGet(() -> loadDefaultUser());   // default computed only if empty
User u3 = user.orElseThrow();                        // NoSuchElementException if empty (Java 10)
User u4 = user.orElseThrow(() -> new UserNotFoundException(id));
// User u5 = user.get();                             // same as orElseThrow() — avoid: it hides intent
```

### `orElse` vs `orElseGet`
`orElse(x)` evaluates `x` **eagerly**, even when the optional has a value:
```java
repo.findByEmail(email).orElse(createUser(email));     // BUG: createUser runs (and maybe inserts a row) every time!
repo.findByEmail(email).orElseGet(() -> createUser(email));   // runs only when absent
```
Use `orElse` only for constants or already-computed values.

> **Try it yourself: Optional without a database.** The examples above assume a repository and a `User` class. This version uses a `Map` as a tiny "database" (tested on JDK 25):
>
> ```java
> import java.util.*;
>
> public class Opt {
>     record Student(String roll, String name, String city) { }
>
>     static final Map<String, Student> DB = Map.of(
>         "21A1", new Student("21A1", "Asha", "Hyderabad"),
>         "21A2", new Student("21A2", "Ravi", null));          // city unknown
>
>     static Optional<Student> findByRoll(String roll) {
>         return Optional.ofNullable(DB.get(roll));            // empty if not found
>     }
>
>     static String guestName() {
>         System.out.println("  (guestName() was called)");
>         return "Guest";
>     }
>
>     public static void main(String[] args) {
>         System.out.println(findByRoll("21A1").map(Student::name).orElse("Unknown"));  // Asha
>         System.out.println(findByRoll("99X9").map(Student::name).orElse("Unknown"));  // Unknown
>         System.out.println(findByRoll("21A2").map(Student::city).orElse("city not set"));
>
>         findByRoll("21A1").ifPresentOrElse(
>             s -> System.out.println("Welcome, " + s.name()),
>             () -> System.out.println("No such student"));
>
>         System.out.println("orElse:");
>         System.out.println(findByRoll("21A1").map(Student::name).orElse(guestName()));
>         System.out.println("orElseGet:");
>         System.out.println(findByRoll("21A1").map(Student::name).orElseGet(Opt::guestName));
>     }
> }
> ```
>
> ```text
> Asha
> Unknown
> city not set
> Welcome, Asha
> orElse:
>   (guestName() was called)      ← ran even though Asha was found
> Asha
> orElseGet:
> Asha                            ← guestName() never ran
> ```
>
> Two things to notice:
> - `map(Student::city)` on Ravi gave an *empty* Optional because `city()` returned `null`. The chain never threw a `NullPointerException`.
> - The `orElse` vs `orElseGet` difference described above is right there in the output.
>
> `findByRoll("99X9").orElseThrow(() -> new IllegalArgumentException("No student 99X9"))` throws that exception, which is the usual way to turn "not found" into an error in service code.


---

## 3. Transforming

```java
// map: transform the value if present
Optional<String> city = repo.findById(id)
        .map(User::address)              // Optional<Address> (empty if address() returns null)
        .map(Address::city);

// flatMap: when the function itself returns an Optional
Optional<Profile> profile = repo.findById(id).flatMap(profileService::findFor);   // not Optional<Optional<Profile>>

// filter: keep the value only if it matches
Optional<User> active = repo.findById(id).filter(User::isActive);

// or: alternative Optional supplier (Java 9)
Optional<Config> cfg = loadFromEnv().or(this::loadFromFile).or(() -> Optional.of(Config.DEFAULTS));

// stream: 0- or 1-element stream (Java 9) — handy for flattening
List<Email> emails = ids.stream()
        .map(repo::findById)             // Stream<Optional<User>>
        .flatMap(Optional::stream)       // drop empties
        .map(User::email)
        .toList();
```
`map` wraps a `null` result into `Optional.empty()` — that's what makes chains over nullable getters safe.

### Primitive variants
`OptionalInt`, `OptionalLong`, `OptionalDouble` (returned by `IntStream.max()`, `average()`): `getAsInt()`, `orElse(int)`. They have no `map`/`filter`.

---

## 4. Guidelines (from the API designers)

**Do:**
1. Use `Optional` as a **return type** for "might not find anything" queries: `findById`, `findFirst`, `max`.
2. **Never return `null` from a method declared to return `Optional`** — return `Optional.empty()`.
3. Prefer chaining (`map`/`orElseThrow`) over `isPresent()` + `get()`.

**Don't:**
1. **Fields:** `Optional` is not `Serializable`, adds an extra object per field, and JPA/Jackson don't treat it as a regular property type by default. Keep the field nullable and expose `Optional<T> getX()` if useful.
2. **Method parameters:** `void send(Optional<String> cc)` forces callers to wrap; use overloading or a nullable parameter with clear documentation.
3. **Collections inside `Optional`**, or `Optional` inside collections: return an empty list instead of `Optional<List<T>>`; filter out absent elements instead of `List<Optional<T>>`.
4. **Identity-sensitive operations:** `Optional` is a value-based class — don't use `==` or `synchronized` on it.
5. **Replacing every `null` check:** `Optional.ofNullable(x).ifPresent(...)` for a local variable is just a slower `if (x != null)`.

`Optional` is not a compile-time null-safety guarantee (an `Optional` reference itself can be null); it's an API signal. For broader null-safety, use annotations like JSpecify's `@Nullable`/`@NullMarked` (adopted by Spring Framework 7) with tooling such as NullAway.

---

## 5. Spring Boot Usage

```java
@Service
public class UserService {
    private final UserRepository repo;
    public UserService(UserRepository repo) { this.repo = repo; }

    public UserDto get(long id) {
        return repo.findById(id)                                 // Optional<User>
                .map(UserDto::from)
                .orElseThrow(() -> new UserNotFoundException(id)); // mapped to 404 by @RestControllerAdvice
    }

    public Optional<UserDto> findByEmail(String email) {         // let the controller decide
        return repo.findByEmail(email).map(UserDto::from);
    }
}

@GetMapping("/users/by-email")
ResponseEntity<UserDto> byEmail(@RequestParam String email) {
    return ResponseEntity.of(userService.findByEmail(email));    // 200 with body, or 404
}
```
Spring Data derived queries may return `Optional<T>` for single results; `@RequestParam Optional<String>` is also supported for optional request parameters (a framework-sanctioned exception to the "no Optional parameters" rule).

---

## 6. Interview Notes (Q&A)

**Q1: Why was `Optional` introduced?** To give methods a clear way to say "there may be no result", forcing callers to handle absence instead of returning `null`.

**Q2: `orElse` vs `orElseGet`?** `orElse` always evaluates its argument; `orElseGet` calls the supplier only when empty. Use `orElseGet` for anything expensive or side-effecting.

**Q3: `map` vs `flatMap`?** `map` wraps the function's result; `flatMap` expects the function to return an `Optional` and doesn't double-wrap.

**Q4: Should you use `Optional` for fields or parameters?** Generally no — it's meant for return types. It's not serializable and adds overhead and noise.

**Q5: What does `Optional.of(null)` do?** Throws `NullPointerException`; use `ofNullable`.

**Q6: Is `get()` bad?** It throws on empty, just like `orElseThrow()`; prefer `orElseThrow()` (clearer) or a chain that supplies a default.

---

## 7. Quick Revision Summary
- `of` (non-null), `ofNullable`, `empty`.
- Extract: `orElse` (eager), `orElseGet` (lazy), `orElseThrow`, `ifPresentOrElse`.
- Transform: `map`, `flatMap`, `filter`, `or`, `stream`.
- Return types only; never return `null` for an `Optional`; no fields/parameters/collections.
- Spring Data `findById(...).orElseThrow(...)`; `ResponseEntity.of(optional)`.

## 8. References
- `java.util.Optional` Javadoc (API note on intended use)
- Stuart Marks, "Optional: The Mother of All Bikesheds" (Devoxx 2016)
- *Effective Java*, Item 55 (Return optionals judiciously)
