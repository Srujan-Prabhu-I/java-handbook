# Appendix A — SOLID Principles & Design Patterns in Java

> **Prerequisites:** Parts 14–22 (OOP and interfaces), 32 (Lambdas). Some examples use Spring annotations; read them after you've met Spring, or treat them as "the framework creates and wires these objects".

---

## Overview

Interviewers for backend roles regularly ask "explain SOLID" and "which design patterns have you used, and where does Spring use them?". The patterns are already scattered through this handbook — Builder and Singleton (Part 27), Template Method (Part 19), Proxy (Part 66), Decorator (Part 62), Iterator (Part 34), Strategy via enums (Part 26). This appendix gathers them in one place: the five SOLID principles with Java examples, the patterns that matter in day-to-day backend code, and where the JDK and Spring use each one.

## Learning Objectives
1. Explain each SOLID principle with a concrete Java example and its Spring counterpart.
2. Recognize and implement the common creational, structural and behavioural patterns.
3. Name where the JDK and Spring use each pattern.
4. Choose between similar patterns (Strategy vs State, Decorator vs Proxy, Adapter vs Facade).

---

## 1. SOLID

### S — Single Responsibility Principle
*A class should have one reason to change.*
```java
// Violates SRP: pricing rules, persistence and e-mail all change for different reasons
class OrderService {
    BigDecimal price(Order o) { ... }
    void save(Order o) { /* SQL */ }
    void sendConfirmation(Order o) { /* SMTP */ }
}

// Split by responsibility
class PricingService { BigDecimal price(Order o) { ... } }
interface OrderRepository { void save(Order o); }
interface OrderNotifier { void confirmationFor(Order o); }
class OrderService {                          // now only orchestrates the use case
    private final PricingService pricing; private final OrderRepository repo; private final OrderNotifier notifier;
    ...
}
```
In Spring this is the controller → service → repository layering, and the reason "god services" with 3,000 lines are a code-review red flag.

### O — Open/Closed Principle
*Open for extension, closed for modification:* adding a new case shouldn't require editing existing, tested code.
```java
// Closed for extension: every new payment method edits this switch
BigDecimal fee(String method, BigDecimal amount) {
    return switch (method) { case "CARD" -> ...; case "UPI" -> ...; default -> throw ...; };
}

// Open for extension: a new method is a new class (see Strategy, §3.1)
interface FeePolicy { String method(); BigDecimal fee(BigDecimal amount); }
```

> **Run it yourself: adding a case without editing old code.** The `FeePolicy` idea as a complete program. Each payment method is its own small class, and a map picks the right one:
>
> ```java
> import java.math.BigDecimal;
> import java.math.RoundingMode;
> import java.util.*;
>
> public class Fees {
>     interface FeePolicy {
>         String method();
>         BigDecimal fee(BigDecimal amount);
>     }
>
>     record CardFee() implements FeePolicy {                 // 2% of the amount
>         public String method() { return "CARD"; }
>         public BigDecimal fee(BigDecimal a) { return a.multiply(new BigDecimal("0.02")).setScale(2, RoundingMode.HALF_EVEN); }
>     }
>     record UpiFee() implements FeePolicy {                  // free
>         public String method() { return "UPI"; }
>         public BigDecimal fee(BigDecimal a) { return BigDecimal.ZERO.setScale(2); }
>     }
>     record WalletFee() implements FeePolicy {               // NEW: added without editing the others
>         public String method() { return "WALLET"; }
>         public BigDecimal fee(BigDecimal a) { return new BigDecimal("5.00"); }
>     }
>
>     public static void main(String[] args) {
>         Map<String, FeePolicy> policies = new HashMap<>();
>         for (FeePolicy p : List.of(new CardFee(), new UpiFee(), new WalletFee())) policies.put(p.method(), p);
>
>         BigDecimal amount = new BigDecimal("1250.00");
>         for (String m : List.of("CARD", "UPI", "WALLET")) {
>             System.out.println(m + " fee on " + amount + " = " + policies.get(m).fee(amount));
>         }
>     }
> }
> ```
>
> ```text
> CARD fee on 1250.00 = 25.00
> UPI fee on 1250.00 = 0.00
> WALLET fee on 1250.00 = 5.00
> ```
>
> Adding `WalletFee` meant adding one class and one entry in the list, without touching `CardFee`, `UpiFee` or the loop. In Spring, the list comes from injection (`List<FeePolicy>`), so even that line disappears. This one example combines records (Part 28), interfaces (Part 22), maps (Part 39) and `BigDecimal` (Part 11).

Trade-off: with a *sealed* hierarchy (Part 29 §3) adding a new **operation** is easy and adding a new **case** touches every switch; with polymorphism it's the reverse. OCP favours polymorphism when new cases (payment methods, notification channels, file formats) are what changes most.

### L — Liskov Substitution Principle
*A subtype must be usable wherever its supertype is expected without breaking callers* (Part 19 §10). The textbook violation is `Square extends Rectangle`. A JDK example of the tension: `List.of(...)` and `Collections.unmodifiableList(...)` are `List`s whose `add` throws `UnsupportedOperationException` — the Collections Framework documents such methods as "optional operations", a deliberate compromise that callers must know about.

### I — Interface Segregation Principle
*Clients shouldn't depend on methods they don't use* — prefer several small interfaces to one fat one.
```java
interface Readable { byte[] read(String key); }
interface Writable { void write(String key, byte[] data); }
class ReportViewer { ReportViewer(Readable store) { ... } }   // can't accidentally write
class FileStore implements Readable, Writable { ... }
```
Spring Data follows it: `Repository` (marker) → `CrudRepository` → `ListCrudRepository`, with `PagingAndSortingRepository` separate (since Spring Data 3 it no longer extends `CrudRepository`), so you expose only what a repository needs.

### D — Dependency Inversion Principle
*High-level policy depends on abstractions, not on low-level details; details depend on abstractions too.*
```java
class CheckoutService {
    private final PaymentGateway gateway;                     // abstraction owned by the domain
    CheckoutService(PaymentGateway gateway) { this.gateway = gateway; }   // injected, not `new StripeGateway()`
}
class StripeGateway implements PaymentGateway { ... }        // detail plugs in
```
Dependency **injection** (constructor injection in Spring, Part 16) is the mechanism; dependency **inversion** is the design goal. "Ports and adapters" / hexagonal architecture is DIP applied to a whole service.

### Related principles you'll hear
* **Composition over inheritance** (Part 19 §9). **Program to interfaces** (Part 22 §2).
* **DRY** (don't repeat knowledge), **KISS**, **YAGNI** (don't build for imagined requirements).
* **High cohesion, low coupling**; **Law of Demeter** ("talk to friends, not strangers": avoid `order.getCustomer().getAddress().getCity()` chains across layers).

---

## 2. Creational Patterns

### 2.1 Static factory method
```java
public static Money of(long paise, String currency) { ... }       // instead of a public constructor
```
Named, can cache or return subtypes, can return `Optional`/existing instances. JDK: `List.of`, `Integer.valueOf` (caches −128…127), `LocalDate.of`, `Executors.newFixedThreadPool`, `Optional.ofNullable` (*Effective Java* Item 1).

### 2.2 Factory Method and Abstract Factory
*Factory Method:* a method (often overridden in subclasses) decides which concrete class to create.
```java
interface Notifier { void send(String to, String text); }
final class Notifiers {
    static Notifier forChannel(Channel c) {
        return switch (c) {                    // the factory hides the concrete classes
            case EMAIL -> new EmailNotifier();
            case SMS   -> new SmsNotifier();
            case PUSH  -> new PushNotifier();
        };
    }
}
```
*Abstract Factory:* an object that creates a *family* of related objects (`DocumentBuilderFactory`, JDBC's `Connection` creating `Statement`s). In Spring, the container itself is the factory: `@Bean` methods are factory methods, and `FactoryBean<T>` creates complex beans.

### 2.3 Builder
Many optional parameters → a fluent builder producing an immutable object (Part 27 §4; Part 20 §2). JDK: `StringBuilder`, `HttpClient.newBuilder()`, `HttpRequest.newBuilder()`, `Thread.ofVirtual()`. Spring: `RestClient.builder()`, `UriComponentsBuilder`, `ResponseEntity.ok().header(...).body(...)`. Lombok: `@Builder`.

### 2.4 Singleton
One instance (Part 27 §6). Prefer an enum or the holder idiom when you truly need a JVM-wide singleton; in Spring apps, use a singleton-scoped bean instead — same "one instance" benefit, but testable and injectable.

### 2.5 Prototype
Create new objects by copying an existing one — in Java via copy constructors or static copy factories rather than `clone()` (Part 21 §7). Spring's `@Scope("prototype")` gives a new bean instance per injection/lookup.

---

## 3. Behavioural Patterns

### 3.1 Strategy — interchangeable algorithms behind one interface
```java
public interface PaymentGateway {
    String method();                       // "UPI", "CARD", ...
    PaymentResult pay(Order order);
}

@Component class UpiGateway  implements PaymentGateway { public String method() { return "UPI"; }  ... }
@Component class CardGateway implements PaymentGateway { public String method() { return "CARD"; } ... }

@Service
public class PaymentService {
    private final Map<String, PaymentGateway> byMethod;

    public PaymentService(List<PaymentGateway> gateways) {          // Spring injects every implementation
        this.byMethod = gateways.stream().collect(Collectors.toMap(PaymentGateway::method, g -> g));
    }
    public PaymentResult pay(Order order) {
        PaymentGateway g = byMethod.get(order.paymentMethod());
        if (g == null) throw new IllegalArgumentException("Unsupported method: " + order.paymentMethod());
        return g.pay(order);
    }
}
```
Adding a payment method = adding one `@Component` (OCP). JDK: `Comparator` is a strategy for ordering; lambdas make small strategies one-liners. Enums with constant-specific bodies are compact strategies (Part 26 §3).

### 3.2 Template Method — fixed algorithm, customizable steps
An abstract class's `final` method defines the steps; subclasses override some of them (Part 19 §7). JDK: `AbstractList`, `InputStream.read(byte[])` built on `read()`. Spring's `JdbcTemplate`/`TransactionTemplate`/`RestTemplate` use the **template + callback** variant: the template handles connections, transactions and exceptions, and *you* pass the varying part as a lambda (`RowMapper`, `TransactionCallback`).

### 3.3 Observer — publish/subscribe inside the application
```java
public record OrderPlaced(long orderId, String email) { }

@Service
class OrderService {
    private final ApplicationEventPublisher events;
    OrderService(ApplicationEventPublisher events) { this.events = events; }

    @Transactional
    public void place(Order o) {
        // ... save the order ...
        events.publishEvent(new OrderPlaced(o.id(), o.email()));   // doesn't know who listens
    }
}

@Component
class ConfirmationEmailer {
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)   // only if the order really committed
    void on(OrderPlaced e) { /* send the e-mail */ }
}
```
Decouples the publisher from any number of reactions (e-mail, analytics, cache eviction). Plain-Java versions: listener interfaces registered in a `CopyOnWriteArrayList` (Part 58 §3). Across services the same idea becomes a message broker (Kafka, RabbitMQ).

### 3.4 Chain of Responsibility — pass a request along a chain of handlers
Each handler processes the request and decides whether to pass it on. This is exactly how **Servlet filters** and the **Spring Security filter chain** work, as well as `HandlerInterceptor`s:
```java
@Component
class CorrelationIdFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
            throws ServletException, IOException {
        String id = Optional.ofNullable(req.getHeader("X-Correlation-Id")).orElse(UUID.randomUUID().toString());
        MDC.put("correlationId", id);
        try { chain.doFilter(req, res); }          // pass to the next handler
        finally { MDC.remove("correlationId"); }   // ThreadLocal cleanup (Part 52)
    }
}
```
A filter can also stop the chain (reject an unauthenticated request with 401 and not call `chain.doFilter`).

### 3.5 Command — a request as an object
Package an action as an object so it can be queued, scheduled, retried, logged or undone. In Java, `Runnable` and `Callable` *are* the Command pattern: you hand commands to an `ExecutorService` (Part 56). Undo/redo: keep executed commands on a stack, each with an `undo()` method.

### 3.6 State — behaviour depends on internal state
Instead of `if (status == ...)` everywhere, each state decides what's allowed. Java options: an enum with per-constant behaviour and a transition table (Part 26 §5), or a sealed interface whose states carry different data (Parts 28 §6, 29). Strategy vs State: a *strategy* is chosen by the client and rarely changes; a *state* changes itself as the object moves through its lifecycle.

### 3.7 Iterator
Traverse a collection without exposing its structure — `Iterable`/`Iterator` (Part 34), including lazy custom iterators.

---

## 4. Structural Patterns

### 4.1 Adapter — make an incompatible interface fit the one you need
```java
interface SmsSender { void send(String phone, String text); }       // our port (what the domain wants)

final class VendorSmsAdapter implements SmsSender {                  // adapts a third-party SDK
    private final VendorSmsClient client;                            // vendor's API: different names/types
    VendorSmsAdapter(VendorSmsClient client) { this.client = client; }
    @Override public void send(String phone, String text) {
        client.dispatch(new VendorMessage(phone, text, VendorMessage.Priority.NORMAL));
    }
}
```
Swapping vendors means writing a new adapter, not touching domain code (DIP). JDK: `InputStreamReader` (bytes → chars), `Arrays.asList` (array → `List`). Spring MVC's `HandlerAdapter` lets different kinds of handlers plug into the `DispatcherServlet`.

### 4.2 Decorator — add behaviour by wrapping an object with the same interface
```java
interface PriceService { BigDecimal price(String sku); }

final class CachingPriceService implements PriceService {
    private final PriceService delegate;
    private final Map<String, BigDecimal> cache = new ConcurrentHashMap<>();
    CachingPriceService(PriceService delegate) { this.delegate = delegate; }
    @Override public BigDecimal price(String sku) { return cache.computeIfAbsent(sku, delegate::price); }
}

PriceService svc = new LoggingPriceService(new CachingPriceService(new DbPriceService()));   // stack decorators
```
JDK: `java.io` streams (`new BufferedReader(new InputStreamReader(new GZIPInputStream(...)))`, Part 62 §1), `Collections.unmodifiableList` / `synchronizedList`. Decorators compose freely and avoid a subclass for every combination of features.

### 4.3 Proxy — a stand-in that controls access to the real object
Same interface as the target, but it intercepts calls: lazy loading, access control, remote calls, transactions. Spring's `@Transactional`/`@Async`/`@Cacheable` and Hibernate's lazy entities are proxies (Part 66 §4–5). **Decorator vs Proxy:** structurally similar; a decorator *adds features* and is usually composed explicitly by you, while a proxy *controls access* and is typically created by a framework, often invisibly.

### 4.4 Facade — one simple entry point to a complex subsystem
A service method `placeOrder(cart)` that coordinates pricing, inventory, payment and notification is a facade over those subsystems. SLF4J is literally the "Simple Logging **Facade** for Java" over Logback/Log4j2. **Adapter vs Facade:** an adapter converts *one* interface to *another* expected one; a facade *simplifies* many interfaces into a new, smaller one.

### 4.5 Composite — treat a group like a single item
Tree structures where a container and a leaf share an interface (UI component trees, file-system nodes, rule trees: `AndRule(List<Rule>)` implements `Rule`). Spring Boot Actuator composes health indicators this way: overall health is the aggregate of its contributors.

---

## 5. Where You've Already Seen Them

| Pattern | JDK | Spring / ecosystem | In this handbook |
|---|---|---|---|
| Static factory | `List.of`, `Integer.valueOf`, `LocalDate.of` | `ResponseEntity.ok()` | Parts 16, 27 |
| Builder | `StringBuilder`, `HttpRequest.newBuilder` | `RestClient.builder()`, Lombok `@Builder` | Parts 20, 27 |
| Singleton | `Runtime.getRuntime()` | singleton bean scope | Part 27 |
| Strategy | `Comparator` | injected `List`/`Map` of implementations | Parts 26, 37 |
| Template Method | `AbstractList` | `JdbcTemplate` (template + callback) | Part 19 |
| Observer | listener interfaces | `ApplicationEventPublisher`, `@EventListener` | Part 58 |
| Chain of Responsibility | — | Servlet filters, Security filter chain | Part 5 §16 |
| Command | `Runnable`, `Callable` | `@Async` tasks, scheduled jobs | Part 56 |
| State | — | Spring State Machine | Parts 26, 28, 29 |
| Iterator | `Iterator`, `Spliterator` | Spring Data `Stream<T>` results | Part 34 |
| Adapter | `InputStreamReader`, `Arrays.asList` | `HandlerAdapter` | Part 62 |
| Decorator | `java.io` streams, `Collections.unmodifiable*` | `TaskDecorator` | Part 62 |
| Proxy | `java.lang.reflect.Proxy` | AOP proxies, Hibernate lazy proxies | Part 66 |
| Facade | — | SLF4J, service layer | — |

---

## 6. Interview Notes (Q&A)

**Q1: Explain SOLID briefly.** Single responsibility (one reason to change), Open/closed (extend without modifying), Liskov substitution (subtypes honour the supertype's contract), Interface segregation (small, focused interfaces), Dependency inversion (depend on abstractions; inject implementations).

**Q2: Dependency injection vs dependency inversion?** Inversion is the design principle (high-level code depends on abstractions); injection is a technique to supply the concrete implementation from outside (constructor injection).

**Q3: Which design patterns does Spring use?** Singleton (bean scope), Factory (`BeanFactory`, `@Bean`), Proxy (AOP: `@Transactional`, `@Async`), Template Method / template + callback (`JdbcTemplate`), Observer (application events), Chain of Responsibility (filters, interceptors), Adapter (`HandlerAdapter`), Strategy (injecting multiple implementations), Decorator (`TaskDecorator`, wrapped beans).

**Q4: Strategy vs State?** Both delegate behaviour to interchangeable objects. A strategy is selected by the client and represents *how* to do something; a state represents *where the object is in its lifecycle* and typically changes itself (state transitions).

**Q5: Decorator vs Proxy?** Same shape (same interface, wraps a target). Decorator adds responsibilities and is usually stacked explicitly; Proxy controls access (lazy loading, security, transactions, remoting) and is often generated by a framework.

**Q6: Adapter vs Facade?** Adapter makes an existing interface match one a client expects; Facade offers a simpler interface over a complex subsystem.

**Q7: Is Singleton an anti-pattern?** The pattern isn't, but hand-rolled static singletons are global mutable state that hinders testing. Prefer a DI container's singleton scope; when you need a JVM-wide singleton, use an enum or the holder idiom.

**Q8: How would you remove a growing `switch` over types or codes?** Strategy (an interface plus one implementation per case, chosen via a `Map`) or polymorphism — unless the set of cases is closed and the operations change more often, in which case a sealed hierarchy with pattern-matching `switch` is the better trade-off.

**Q9: Give an LSP violation from the JDK.** Unmodifiable `List` implementations throw `UnsupportedOperationException` from `add` — documented as "optional operations", but a caller expecting a fully mutable `List` breaks.

---

## 7. Quick Revision Summary
- SOLID: one reason to change; extend without modifying; substitutable subtypes; small interfaces; depend on abstractions (inject implementations).
- Creational: static factory, factory method/abstract factory, builder, singleton (prefer DI scope), prototype (copy constructors).
- Behavioural: strategy (map of implementations), template method (template + callback), observer (Spring events), chain of responsibility (filters), command (`Runnable`), state (enum/sealed), iterator.
- Structural: adapter (convert an interface), decorator (wrap to add behaviour), proxy (wrap to control access), facade (simplify), composite (tree of same-type nodes).

## 8. References
- *Design Patterns* (Gamma, Helm, Johnson, Vlissides), 1994
- *Effective Java* (Bloch), Items 1–2, 18, 20, 64
- Robert C. Martin, *Clean Architecture* (SOLID chapters)
- Spring Framework reference: Core (IoC container), AOP, Application Events
