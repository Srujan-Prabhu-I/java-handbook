# Part 66 — Reflection, Annotations & Dynamic Proxies (How Spring Works)

> **Prerequisites:** Parts 18 (Access modifiers & modules), 19 (Inheritance), 22 (Interfaces), 25 (Generics).

---

## Overview

Spring Boot feels like magic: annotate a class with `@Service` and it's created and injected; add `@Transactional` and a transaction appears around the method; declare an interface extending `JpaRepository` and an implementation exists at runtime. The machinery behind all of it is plain Java: **reflection** (inspecting and invoking classes at runtime), **annotations** (metadata), **class loaders** and **dynamic proxies** (generated classes that intercept method calls). Understanding these explains Spring's behaviour — including its most famous trap, **self-invocation** — and is common in interviews for Spring roles.

## Learning Objectives
1. Use the reflection API: `Class`, `Field`, `Method`, `Constructor`, and `setAccessible`.
2. Define custom annotations with retention and targets, and read them at runtime.
3. Build a JDK dynamic proxy with `InvocationHandler`, and explain CGLIB/ByteBuddy subclass proxies.
4. Explain how Spring uses proxies for `@Transactional`, `@Async`, `@Cacheable`, and why self-invocation bypasses them.
5. Know the costs and limits of reflection (performance, encapsulation, JPMS, GraalVM native images).

---

## 1. The Reflection API

```java
Class<?> c1 = User.class;                          // class literal
Class<?> c2 = user.getClass();                     // runtime class of an object
Class<?> c3 = Class.forName("com.example.User");   // by name (loads + initializes)

c1.getName(); c1.getSimpleName(); c1.getSuperclass(); c1.getInterfaces(); c1.getModifiers();
c1.isInterface(); c1.isRecord(); c1.isEnum(); c1.isAnnotationPresent(Entity.class);

Field[] declared = c1.getDeclaredFields();         // all fields declared in this class (any access)
Field[] pub = c1.getFields();                      // public fields, including inherited
Method[] methods = c1.getDeclaredMethods();
Constructor<?> ctor = c1.getDeclaredConstructor(String.class, int.class);
```
`getDeclaredX` = everything declared in *this* class (including private, excluding inherited); `getX` = public members including inherited.

### Creating objects and invoking members
```java
Object u = ctor.newInstance("Asha", 22);           // replaces deprecated Class.newInstance()

Field name = c1.getDeclaredField("name");
name.setAccessible(true);                          // bypass `private` (subject to module rules)
name.set(u, "Ravi");
Object value = name.get(u);

Method greet = c1.getDeclaredMethod("greet", String.class);
Object result = greet.invoke(u, "Hello");          // exceptions thrown by greet are wrapped in InvocationTargetException
```
Generic type information survives erasure **in declarations** (field types, method signatures, superclass): `field.getGenericType()` returns a `ParameterizedType` like `List<String>` — that's how Jackson and Spring know an injected `List<PaymentGateway>`'s element type.

### Costs and limits
* **Performance:** reflective calls are slower than direct calls, though modern JDKs implement core reflection with method handles (JEP 416, JDK 18) and the JIT optimizes hot paths. Frameworks cache `Method`/`Field` objects and do the expensive scanning at startup.
* **Type safety lost:** errors move from compile time to runtime (`NoSuchMethodException`, `IllegalAccessException`).
* **Encapsulation:** `setAccessible(true)` breaks it — and since JDK 16/17, **strong encapsulation** of JDK internals means deep reflection into `java.*` internals fails with `InaccessibleObjectException` unless the module is opened (`--add-opens java.base/java.lang=ALL-UNNAMED`). Your own classes on the classpath (unnamed module) remain accessible to frameworks.
* **GraalVM native images** (Spring Boot native) need reflection metadata at build time — Spring's AOT processing generates it.

---

## 2. Annotations

Annotations are **metadata** attached to declarations. They do nothing by themselves; some tool must read them — the compiler (`@Override`), an annotation processor at build time (Lombok, MapStruct, JPA metamodel), or a framework at runtime via reflection (Spring, JPA, Jackson, Bean Validation).

### Defining one
```java
@Retention(RetentionPolicy.RUNTIME)                // keep in the .class file AND visible via reflection
@Target(ElementType.METHOD)                        // where it can be applied
@Documented
public @interface Timed {
    String value() default "";                     // elements: primitives, String, Class, enums, annotations, arrays thereof
    long warnAboveMs() default 500;
}
```
| Retention | Available |
|---|---|
| `SOURCE` | Only to the compiler (`@Override`, `@SuppressWarnings`, Lombok) |
| `CLASS` (default) | In the `.class` file, not at runtime |
| `RUNTIME` | Via reflection at runtime (Spring, JPA, Jackson) |

Other meta-annotations: `@Inherited` (class annotations inherited by subclasses), `@Repeatable`. Spring adds **meta-annotations/composed annotations**: `@RestController` = `@Controller` + `@ResponseBody`; `@SpringBootApplication` = `@Configuration` + `@EnableAutoConfiguration` + `@ComponentScan`.

### Reading annotations — a tiny framework
```java
public class TimingRunner {
    public static void runAll(Object target) throws Exception {
        for (Method m : target.getClass().getDeclaredMethods()) {
            Timed t = m.getAnnotation(Timed.class);
            if (t == null || m.getParameterCount() != 0) continue;
            long start = System.nanoTime();
            m.setAccessible(true);
            m.invoke(target);
            long ms = (System.nanoTime() - start) / 1_000_000;
            if (ms > t.warnAboveMs()) System.out.printf("%s took %d ms%n", m.getName(), ms);
        }
    }
}
```
This is exactly how JUnit finds `@Test` methods and how Spring finds `@Bean` methods, `@Scheduled` methods and `@EventListener`s.

---

## 3. Class Loaders (Brief)

* Classes are loaded by **class loaders** in a parent-delegation hierarchy: bootstrap (core JDK) → platform → application (your classpath) (Part 1).
* A class's identity is **(class name + defining class loader)** — the same class loaded by two loaders gives two distinct types (`ClassCastException: com.x.User cannot be cast to com.x.User`).
* Spring Boot's executable JAR uses a custom loader to read nested JARs; DevTools uses a "restart" class loader for your code so it can reload quickly.
* Frameworks generate classes at runtime (proxies, lambdas' hidden classes) and define them in a loader — the source of Metaspace growth if done unboundedly.

---

## 4. Dynamic Proxies

A **proxy** is an object that stands in for another and intercepts calls to add behaviour (transactions, logging, security, caching, retries) — the Proxy design pattern, generated at runtime.

### 4.1 JDK dynamic proxies (interface-based)
```java
public interface OrderService { Order place(Cart cart); }

public class LoggingHandler implements InvocationHandler {
    private final Object target;
    public LoggingHandler(Object target) { this.target = target; }

    @Override
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        long start = System.nanoTime();
        try {
            return method.invoke(target, args);              // call the real object
        } catch (InvocationTargetException e) {
            throw e.getCause();                              // rethrow the original exception
        } finally {
            System.out.printf("%s took %d µs%n", method.getName(), (System.nanoTime() - start) / 1_000);
        }
    }
}

OrderService real = new OrderServiceImpl();
OrderService proxy = (OrderService) Proxy.newProxyInstance(
        OrderService.class.getClassLoader(),
        new Class<?>[] { OrderService.class },
        new LoggingHandler(real));
proxy.place(cart);          // → LoggingHandler.invoke → real.place
```
* `Proxy.newProxyInstance` generates, at runtime, a class implementing the given **interfaces**; every call goes to `InvocationHandler.invoke`.
* Limitation: only **interface** methods can be proxied. The proxy is not an instance of `OrderServiceImpl`.

### 4.2 Subclass proxies (CGLIB / ByteBuddy)
To proxy a class without an interface, a library generates a **subclass** at runtime that overrides each method to call the interceptor, then `super.method()`. Spring uses (repackaged) CGLIB; Hibernate uses ByteBuddy for lazy-loading entity proxies; Mockito uses ByteBuddy for mocks.

Consequences of subclassing:
* **`final` classes and `final` methods can't be proxied** (no subclass / no override) — the interceptor is silently skipped for final methods.
* **`private` methods** aren't overridden either — annotations like `@Transactional` on private methods have no effect.
* The proxy class name looks like `OrderService$$SpringCGLIB$$0`.
* Since Spring Boot 2.0, Spring uses CGLIB **by default** even when the bean implements an interface (`spring.aop.proxy-target-class=true`).
* Kotlin classes are final by default — hence the `kotlin-spring` (all-open) compiler plugin.

> **Run it yourself: a tiny framework in 40 lines.** This one program uses everything in this part: a custom annotation, reflection on private fields, and a dynamic proxy. It's how Bean Validation and Spring work underneath, in miniature.
>
> ```java
> import java.lang.annotation.*;
> import java.lang.reflect.*;
> import java.util.*;
>
> public class Mini {
>     @Retention(RetentionPolicy.RUNTIME)        // keep it in the class file AND visible at runtime
>     @Target(ElementType.FIELD)
>     @interface NotBlank { String message() default "must not be blank"; }
>
>     static class SignupForm {
>         @NotBlank private String name;
>         @NotBlank(message = "email is required") private String email;
>         private String referral;                // no annotation: never checked
>         SignupForm(String name, String email) { this.name = name; this.email = email; }
>     }
>
>     // A 10-line "validation framework": reads annotations and private fields by reflection
>     static List<String> validate(Object obj) throws IllegalAccessException {
>         List<String> errors = new ArrayList<>();
>         for (Field f : obj.getClass().getDeclaredFields()) {
>             NotBlank rule = f.getAnnotation(NotBlank.class);
>             if (rule == null) continue;
>             f.setAccessible(true);                                  // read a private field
>             Object value = f.get(obj);
>             if (value == null || value.toString().isBlank()) errors.add(f.getName() + ": " + rule.message());
>         }
>         return errors;
>     }
>
>     interface OrderService { String placeOrder(String item); }
>
>     public static void main(String[] args) throws Exception {
>         System.out.println(validate(new SignupForm("Asha", "asha@example.com")));
>         System.out.println(validate(new SignupForm("  ", null)));
>
>         OrderService real = item -> "order placed for " + item;
>         OrderService proxy = (OrderService) Proxy.newProxyInstance(
>                 OrderService.class.getClassLoader(),
>                 new Class<?>[]{OrderService.class},
>                 (p, method, margs) -> {                              // the "receptionist"
>                     System.out.println("[proxy] before " + method.getName() + Arrays.toString(margs));
>                     Object result = method.invoke(real, margs);     // call the real object
>                     System.out.println("[proxy] after, result = " + result);
>                     return result;
>                 });
>         System.out.println(proxy.placeOrder("Java book"));
>         System.out.println(proxy.getClass().getSimpleName());
>     }
> }
> ```
>
> ```text
> []
> [name: must not be blank, email: email is required]
> [proxy] before placeOrder[Java book]
> [proxy] after, result = order placed for Java book
> order placed for Java book
> $Proxy2
> ```
>
> The `SignupForm` class contains no validation code at all; the rules live in annotations that another piece of code reads. And the caller of `proxy.placeOrder` can't tell it isn't talking to the real service, so "before" and "after" logic (a transaction, a timer, a security check) wraps every call for free. Remove `@Retention(RUNTIME)`, and `getAnnotation` returns `null`, so nothing gets validated: the annotation no longer exists at runtime.


---

## 5. How Spring Uses All This

1. **Component scanning:** Spring scans the classpath for classes annotated with `@Component` (and its stereotypes `@Service`, `@Repository`, `@Controller`, `@Configuration`) — reading class metadata, mostly without even loading the classes (ASM).
2. **Bean creation and DI:** it picks a constructor (the single one, or `@Autowired`), resolves parameter types (with generics via reflection) and instantiates via reflection; `@Value`/`@ConfigurationProperties` bind configuration.
3. **Post-processing:** `BeanPostProcessor`s inspect each bean; if it has `@Transactional`, `@Async`, `@Cacheable`, `@Retryable`, `@PreAuthorize`, … methods (or matches an `@Aspect` pointcut), the bean is **wrapped in a proxy**, and **the proxy** is what gets injected everywhere.
4. **Spring Data repositories:** for `interface UserRepository extends JpaRepository<User, Long>`, Spring creates a JDK dynamic proxy whose handler parses method names (`findByEmailAndActiveTrue`) into queries.
5. **`@Configuration` classes** are CGLIB-subclassed so that calling one `@Bean` method from another returns the container's singleton instead of creating a new object (`proxyBeanMethods = true`).

### `@Transactional` through the proxy
```
Controller ──calls──▶ [Proxy: begin tx] ──▶ OrderService.place() ──▶ [Proxy: commit / rollback on RuntimeException]
```

### The self-invocation trap
```java
@Service
public class OrderService {
    public void placeAll(List<Cart> carts) {
        for (Cart c : carts) place(c);          // this.place(c) — a direct call on the TARGET, not the proxy
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void place(Cart cart) { ... }        // NO new transaction when called from placeAll!
}
```
The proxy only intercepts calls that **come through the proxy reference**. An internal `this.method()` call goes straight to the target object, so `@Transactional`, `@Async`, `@Cacheable`, `@Retryable` on the called method are ignored.

Fixes:
* Move the annotated method to **another bean** and inject it (cleanest).
* Inject the bean into itself lazily (`@Lazy` self-reference, or `ObjectProvider<OrderService>`) and call through it.
* Use `TransactionTemplate` for programmatic transaction boundaries.
* (AspectJ compile/load-time weaving intercepts self-calls too, but adds build complexity.)

Other proxy-related gotchas:
* `@Transactional` on `private`/`final` methods silently does nothing.
* By default, transactions **roll back only on unchecked exceptions** (`RuntimeException`, `Error`); a checked exception commits unless you specify `rollbackFor = Exception.class` (Part 24).
* Calling `getClass()` on an injected bean returns the proxy class; use `AopUtils.getTargetClass(bean)`/`ClassUtils.getUserClass` to get yours.
* Hibernate lazy proxies: `entity.getClass()` may be a subclass proxy — use `instanceof` or `Hibernate.getClass(entity)` in `equals` (Part 21).

---

## 6. Method Handles (Optional)

`java.lang.invoke.MethodHandle` (Java 7) is a typed, directly executable reference to a method/field/constructor — faster than reflection once looked up and the basis of `invokedynamic`, lambdas and (since JDK 18) core reflection itself.
```java
MethodHandle len = MethodHandles.lookup()
        .findVirtual(String.class, "length", MethodType.methodType(int.class));
int n = (int) len.invokeExact("hello");   // 5
```

---

## 7. Interview Notes (Q&A)

**Q1: What is reflection, and where is it used?** Inspecting and manipulating classes, fields, methods and constructors at runtime. Used by DI containers, ORMs, serializers (Jackson), test frameworks (JUnit, Mockito).

**Q2: `getDeclaredMethods` vs `getMethods`?** Declared: all methods declared in that class (any access, not inherited). `getMethods`: public methods including inherited.

**Q3: What are the downsides of reflection?** Slower, no compile-time checking, breaks encapsulation, restricted by the module system, requires metadata for native images.

**Q4: What does `@Retention(RUNTIME)` mean?** The annotation is kept in the class file and readable via reflection at runtime — required for framework annotations.

**Q5: How does a JDK dynamic proxy work?** `Proxy.newProxyInstance` generates a class implementing given interfaces; every method call is routed to an `InvocationHandler.invoke(proxy, method, args)`.

**Q6: JDK proxy vs CGLIB?** JDK proxies implement interfaces only; CGLIB generates a subclass, so it can proxy classes but not final classes/methods or private methods. Spring Boot uses CGLIB by default.

**Q7: How does `@Transactional` work?** Spring wraps the bean in a proxy whose interceptor begins a transaction before the method, and commits or rolls back after it.

**Q8: Why doesn't `@Transactional` work when a method calls another method of the same class?** Self-invocation bypasses the proxy; only external calls through the proxy are intercepted. Move the method to another bean or use `TransactionTemplate`.

**Q9: Why is `@Transactional` on a private method ignored?** Proxies can't override/intercept private methods.

**Q10: How does Spring Data create repository implementations from interfaces?** With a dynamic proxy whose handler derives queries from method names, `@Query` annotations, or delegates to a default implementation (`SimpleJpaRepository`).

---

## 8. Quick Revision Summary
- Reflection: `Class.forName`, `getDeclaredFields/Methods`, `newInstance`, `setAccessible`, `invoke` (`InvocationTargetException`).
- Annotations: metadata; `RUNTIME` retention for frameworks; targets; composed annotations.
- Class identity = name + loader.
- JDK proxy: interfaces + `InvocationHandler`. CGLIB/ByteBuddy: subclass proxies — not final/private.
- Spring: scan → reflectively create → post-process → proxy for `@Transactional`/`@Async`/`@Cacheable`.
- Self-invocation, private/final methods and checked exceptions are the classic `@Transactional` traps.

## 9. References
- `java.lang.reflect` Javadoc (`Proxy`, `InvocationHandler`)
- Spring Framework reference: AOP Proxies ("Understanding AOP Proxies" — self-invocation)
- JEP 416 (Reimplement Core Reflection with Method Handles), JEP 403 (Strongly Encapsulate JDK Internals)
