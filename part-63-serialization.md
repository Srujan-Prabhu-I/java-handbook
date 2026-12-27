# Part 63 — Serialization: Java Serialization vs JSON

> **Prerequisites:** Parts 21 (Object class), 27 (Singleton), 62 (File I/O).

---

## Overview

**Serialization** converts an object graph into bytes (to store or send); **deserialization** rebuilds it. Java has built-in binary serialization (`Serializable`, `ObjectOutputStream`), which interviews still ask about (`serialVersionUID`, `transient`, `readResolve`) — but which modern systems avoid because of security and versioning problems. In Spring Boot you serialize to **JSON with Jackson** almost all the time. This chapter covers both: how Java serialization works and why it's dangerous, and the Jackson essentials you'll use daily.

## Learning Objectives
1. Serialize and deserialize with `Serializable`, `ObjectOutputStream`, `ObjectInputStream`.
2. Explain `serialVersionUID`, `transient`, `static` fields and inheritance rules.
3. Customize with `writeObject`/`readObject`, `readResolve`, `Externalizable`.
4. Explain deserialization vulnerabilities and mitigations (`ObjectInputFilter`).
5. Use Jackson for JSON: annotations, records, polymorphism, common errors.
6. Choose a format (JSON, Protobuf, Avro) for real systems.

---

## 1. Java Serialization Basics

```java
public class User implements Serializable {            // marker interface
    @Serial private static final long serialVersionUID = 1L;
    private String name;
    private int age;
    private transient String password;                 // NOT serialized → null after deserialization
    private static int instances;                      // static fields belong to the class → not serialized
}

try (ObjectOutputStream out = new ObjectOutputStream(Files.newOutputStream(Path.of("user.bin")))) {
    out.writeObject(user);
}
try (ObjectInputStream in = new ObjectInputStream(Files.newInputStream(Path.of("user.bin")))) {
    User copy = (User) in.readObject();                // ClassNotFoundException is possible
}
```
Rules:
* Every object reachable from the serialized one must be `Serializable` too, or `NotSerializableException` is thrown (mark non-serializable helpers `transient`).
* The whole **object graph** is written, preserving shared references and cycles (each object written once, then back-referenced).
* **Constructors are not called** for `Serializable` classes during deserialization. Fields are set directly from the stream. The no-arg constructor of the **first non-serializable superclass** *is* called (and must exist and be accessible), initializing that superclass's fields.
* `transient` fields get default values (`null`, 0, `false`) — field initializers don't run.
* `@Serial` (Java 14) marks serialization-related members so the compiler checks their signatures.

### `serialVersionUID`
A version number stored in the stream. On deserialization, the stream's UID must equal the class's, or `InvalidClassException` is thrown.
* If you don't declare it, the JVM **computes** one from the class structure (fields, methods, interfaces) — trivial changes, or even a different compiler, change it and break deserialization of old data.
* **Always declare it explicitly**; keep it the same for compatible changes (adding fields — they get defaults when reading old data), change it deliberately for incompatible ones.

> **Run it yourself: what survives the round trip.** The `User` from above, with a constructor that prints a line, written to `user.bin` and read back (tested on JDK 25):
>
> ```java
> User u = new User("Asha", 21, "secret");          // prints: constructor ran for Asha
> Path file = Path.of("user.bin");
> try (ObjectOutputStream out = new ObjectOutputStream(Files.newOutputStream(file))) {
>     out.writeObject(u);
> }
> try (ObjectInputStream in = new ObjectInputStream(Files.newInputStream(file))) {
>     User copy = (User) in.readObject();
>     System.out.println("before: " + u);
>     System.out.println("after:  " + copy + "   same object? " + (copy == u));
> }
> ```
>
> ```text
>   constructor ran for Asha                         ← only once, for the original
> before: User[Asha, 21, password=secret]
> after:  User[Asha, 21, password=null]   same object? false
> ```
>
> Three rules from this section, all visible in the output:
> - The copy is a **new object** (`same object? false`).
> - The `transient` password came back as `null`.
> - **The constructor did not run** during deserialization. Its message printed only once, which is why `readObject` must re-check invariants itself.
>
> A `Serializable` class with a field of a non-serializable type fails at write time with `java.io.NotSerializableException: Ser$Plain`. The message names the offending class.


---

## 2. Customizing

### `writeObject` / `readObject`
```java
public class Account implements Serializable {
    @Serial private static final long serialVersionUID = 1L;
    private final String id;
    private transient BigDecimal balance;     // say we want a custom encoding

    @Serial private void writeObject(ObjectOutputStream out) throws IOException {
        out.defaultWriteObject();             // non-transient fields
        out.writeUTF(balance.toPlainString());
    }
    @Serial private void readObject(ObjectInputStream in) throws IOException, ClassNotFoundException {
        in.defaultReadObject();
        balance = new BigDecimal(in.readUTF());
        if (balance.signum() < 0) throw new InvalidObjectException("negative balance");   // re-validate invariants!
    }
}
```
Because constructors don't run, **`readObject` must validate invariants and defensively copy mutable fields** — otherwise a crafted byte stream can create objects your constructor would have rejected.

### `readResolve` — preserving singletons
```java
public final class Registry implements Serializable {
    public static final Registry INSTANCE = new Registry();
    private Registry() { }
    @Serial private Object readResolve() { return INSTANCE; }   // replace the deserialized copy
}
```
Without it, deserialization creates a second instance. Enums need nothing: they're serialized by name and always resolve to the existing constant (Part 27 §6.6). `writeReplace` is the symmetric hook on the writing side (used for the "serialization proxy" pattern).

### `Externalizable`
```java
public class Point implements Externalizable {
    private int x, y;
    public Point() { }                                  // public no-arg constructor REQUIRED (it IS called)
    @Override public void writeExternal(ObjectOutput out) throws IOException { out.writeInt(x); out.writeInt(y); }
    @Override public void readExternal(ObjectInput in) throws IOException { x = in.readInt(); y = in.readInt(); }
}
```
Full manual control of the format (and responsibility for superclass state and versioning). Rarely worth it.

### Records
Serializable records are always deserialized **through the canonical constructor**, so validation runs and invariants hold (Part 28 §8). Custom `writeObject`/`readObject` are ignored for records.

---

## 3. Why Java Serialization Is Discouraged

1. **Security:** `readObject` on untrusted bytes can instantiate any serializable class on the classpath and run its deserialization logic. Chains of such "gadget" classes in common libraries (Apache Commons Collections, Spring, etc.) have enabled **remote code execution** — one of the most damaging vulnerability classes in Java history (CVE-2015-4852 in WebLogic and many more).
2. **Fragile versioning** tied to class internals; private fields become part of your public format.
3. **Java-only**, verbose, and slow compared with modern formats.
4. **Bypasses constructors**, making invariants easy to break.

*Effective Java*, Item 85: "**Prefer alternatives to Java serialization.** There is no reason to use it in any new system."

### If you must deserialize: filters
```java
ObjectInputFilter filter = ObjectInputFilter.Config.createFilter(
        "com.example.dto.*;java.base/*;!*;maxdepth=10;maxbytes=1048576");   // allow-list, everything else rejected
try (ObjectInputStream in = new ObjectInputStream(input)) {
    in.setObjectInputFilter(filter);
    Object o = in.readObject();
}
```
(JEP 290, Java 9; JVM-wide with `-Djdk.serialFilter=...`; context-specific filter factories since Java 17, JEP 415.)

Where Java serialization still appears: HTTP session replication in some app servers, older caching (Ehcache 2) and RMI. Spring Session with Redis defaults to JDK serialization but can be switched to JSON.

---

## 4. JSON with Jackson (What You'll Actually Use)

Spring Boot auto-configures a Jackson `ObjectMapper`; controllers convert request/response bodies automatically. (The examples use Jackson 2, the default in Spring Boot 3. Spring Boot 4 defaults to Jackson 3 — `tools.jackson.*` packages, immutable `JsonMapper`, unchecked exceptions — while the `@Json…` annotations stay the same; see [Appendix B §4](appendix-b-java-versions.md).)
```java
ObjectMapper mapper = new ObjectMapper().findAndRegisterModules();   // registers JavaTimeModule etc.
String json = mapper.writeValueAsString(new UserDto(1L, "Asha", "asha@example.com"));
UserDto dto = mapper.readValue(json, UserDto.class);
List<UserDto> list = mapper.readValue(jsonArray, new TypeReference<List<UserDto>>() { });   // generics need a type token
JsonNode tree = mapper.readTree(json);                               // untyped navigation
String city = tree.path("address").path("city").asText();
```

### How Jackson finds properties
* **Serialization:** public getters (`getName()` → `name`, `isActive()` → `active`), record accessors, and **public fields** are auto-detected.
* **Deserialization:** a no-arg constructor + setters (or fields), a `@JsonCreator` constructor, or the **canonical constructor for records** (Jackson 2.12+).
* Since Jackson uses getters for output, a getter like `getFullName()` adds a `fullName` property to the JSON even without a field (`@JsonIgnore` to exclude).

### Common annotations
```java
public record UserDto(
        @JsonProperty("user_id") Long id,                 // rename
        String name,
        @JsonInclude(JsonInclude.Include.NON_NULL) String email,   // omit when null
        @JsonFormat(pattern = "yyyy-MM-dd") LocalDate joined,
        @JsonIgnore String internalNote) { }

@JsonIgnoreProperties(ignoreUnknown = true)                // tolerate extra fields from other services
public record ExternalEvent(String type, String id) { }
```
Spring Boot already disables `FAIL_ON_UNKNOWN_PROPERTIES` and `WRITE_DATES_AS_TIMESTAMPS` on its auto-configured mapper; configure globally with `spring.jackson.*` properties (e.g., `spring.jackson.property-naming-strategy=SNAKE_CASE`).

### Polymorphism
```java
@JsonTypeInfo(use = JsonTypeInfo.Id.NAME, property = "type")
@JsonSubTypes({ @JsonSubTypes.Type(value = CardPayment.class, name = "card"),
                @JsonSubTypes.Type(value = UpiPayment.class, name = "upi") })
public sealed interface Payment permits CardPayment, UpiPayment { }
```
Use **logical names** (`Id.NAME`) with an explicit subtype list. Never enable default typing with class names from untrusted input (`activateDefaultTyping` / `Id.CLASS`) — that recreates the deserialization-gadget problem in JSON form.

### Common errors
| Error | Cause |
|---|---|
| `InvalidDefinitionException: Cannot construct instance` | No usable constructor (class without no-arg constructor or `@JsonCreator`; compiled without `-parameters` for constructor binding) |
| `UnrecognizedPropertyException` | Unknown JSON field with `FAIL_ON_UNKNOWN_PROPERTIES` enabled |
| `Infinite recursion (StackOverflowError)` | Bidirectional JPA relationships (`Order ↔ Customer`) — use DTOs (best), or `@JsonManagedReference`/`@JsonBackReference`/`@JsonIgnore` |
| `LazyInitializationException` / proxies in JSON | Serializing JPA entities with lazy associations outside the transaction — return DTOs, not entities |
| `InvalidFormatException` for dates | Wrong date format; module missing |

**Return DTOs from controllers, not entities** — it avoids recursion, lazy-loading surprises, leaking internal fields (password hashes), and couples your API to your schema less.

---

## 5. Choosing a Format

| Format | Pros | Cons | Typical use |
|---|---|---|---|
| **JSON** (Jackson) | Human-readable, universal, browser-native | Verbose, no schema by default | REST APIs, configs, events |
| **Protocol Buffers** | Compact, fast, schema with backward/forward compatibility rules, code generation | Binary, needs `.proto` files | gRPC, high-throughput internal services |
| **Avro** | Schema evolution with a schema registry, compact | Tooling | Kafka event streams |
| **Java serialization** | Built in | Insecure, fragile, Java-only | Legacy only |

---

## 6. Interview Notes (Q&A)

**Q1: What is serialization?** Converting an object graph into a byte stream for storage or transmission, and back.

**Q2: What is `serialVersionUID` and why declare it?** A class version checked during deserialization; if omitted it's computed from class details and changes with unrelated edits, causing `InvalidClassException`.

**Q3: What does `transient` do?** Excludes a field from serialization; it gets its default value when deserialized.

**Q4: Are static fields serialized?** No — they belong to the class, not the instance.

**Q5: Is the constructor called during deserialization?** Not for `Serializable` classes (only the first non-serializable superclass's no-arg constructor). `Externalizable` classes need a public no-arg constructor, which is called. Records use their canonical constructor.

**Q6: How do you keep a singleton a singleton across serialization?** Implement `readResolve()` returning the instance — or use an enum.

**Q7: `Serializable` vs `Externalizable`?** Automatic field-based serialization vs fully manual `writeExternal`/`readExternal` with a required public no-arg constructor.

**Q8: Why is Java deserialization a security risk?** Deserializing untrusted data can instantiate arbitrary classes and trigger gadget chains leading to remote code execution. Avoid it; if needed, use allow-list `ObjectInputFilter`s.

**Q9: How does Jackson decide which fields appear in JSON?** Visible getters, public fields and record components (configurable with annotations and visibility settings).

**Q10: Why not return JPA entities from REST controllers?** Lazy-loading exceptions, infinite recursion on bidirectional relations, leaking internal fields, and tight coupling of API to schema. Map to DTOs.

---

## 7. Quick Revision Summary
- `Serializable` marker; graph serialization; constructors skipped; `transient` and `static` excluded.
- Declare `serialVersionUID`; `@Serial` on hooks.
- `writeObject`/`readObject` (validate!), `readResolve` (singletons), `Externalizable` (manual, needs no-arg ctor); records use canonical constructor.
- Java serialization is insecure and fragile — avoid; `ObjectInputFilter` if unavoidable.
- Jackson: getters/public fields/records; `@JsonProperty`, `@JsonIgnore`, `@JsonInclude`, `@JsonFormat`, `@JsonTypeInfo` with names; DTOs not entities.

## 8. References
- Java Object Serialization Specification
- *Effective Java*, Items 85–90 (Serialization)
- JEP 290 / JEP 415 (Serialization filters)
- Jackson documentation (jackson-databind annotations)
