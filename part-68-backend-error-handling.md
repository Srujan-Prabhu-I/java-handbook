# Part 68 — Error Handling in Backend Services

> **Prerequisites:** Parts 23–24 (Exceptions), 63 (Jackson), 65 (HTTP), 67 (JDBC).

---

## Overview

Part 24 covered designing exceptions in Java. This chapter applies that to a **Spring Boot REST service**: how failures travel from the repository to the HTTP response, how to map them to the right status codes with a consistent body (RFC 9457 **Problem Details**), how to report validation errors, what to log (and what never to log), how to handle failures of downstream dependencies, and how transactions interact with exceptions. Interviewers for backend roles expect you to describe this design end to end.

## Learning Objectives
1. Classify failures: client errors, business-rule violations, infrastructure failures, bugs.
2. Design a domain exception hierarchy and map it centrally with `@RestControllerAdvice`.
3. Return RFC 9457 `ProblemDetail` responses, including validation errors.
4. Log effectively: levels, stack traces, correlation IDs, no sensitive data.
5. Handle downstream failures: timeouts, retries, circuit breakers, fallbacks.
6. Understand rollback rules and exception translation.

---

## 1. Classifying Failures


> **How to read this part.** Sections 3 and 4 use Spring Boot (`@RestControllerAdvice`, `ProblemDetail`, `@Valid`), so they need a Spring project to run. You'll build that in the Spring Boot stage of the roadmap. The ideas, though, are plain Java from Parts 23–24: a small exception hierarchy, translation at layer boundaries, and one central place that decides how each error is reported. Read these pages for the design; the code will make full sense once you have a Spring project to run it in.

| Category | Examples | HTTP | Log level |
|---|---|---|---|
| **Malformed request** | Invalid JSON, wrong types, missing required parameter | 400 | DEBUG/INFO (it's the client's problem) |
| **Validation failure** | `@Email` fails, quantity ≤ 0 | 400 (or 422) | INFO |
| **Authentication / authorization** | Missing/expired token; not allowed | 401 / 403 | INFO/WARN (watch for attacks) |
| **Not found** | Unknown order ID | 404 | INFO |
| **Business rule / conflict** | Insufficient balance, duplicate email, stale version | 409 / 422 | INFO |
| **Rate limited** | Too many requests | 429 | INFO |
| **Downstream failure** | Payment provider timeout, DB unavailable | 502 / 503 / 504 | WARN/ERROR |
| **Bug** | `NullPointerException`, `IllegalStateException` | 500 | **ERROR with stack trace** |

The principle: **4xx = the client can fix it; 5xx = we (or our dependencies) failed.** Never return 200 with `{"error": ...}`, and never leak stack traces or SQL to clients.

---

## 2. A Domain Exception Hierarchy

```java
public abstract class DomainException extends RuntimeException {
    private final String code;                                  // stable, machine-readable
    protected DomainException(String code, String message) { super(message); this.code = code; }
    public String code() { return code; }
}

public class NotFoundException extends DomainException {
    public NotFoundException(String entity, Object id) { super("NOT_FOUND", entity + " " + id + " not found"); }
}
public class BusinessRuleException extends DomainException {
    public BusinessRuleException(String code, String message) { super(code, message); }
}
public class InsufficientFundsException extends BusinessRuleException {
    public InsufficientFundsException(long accountId) { super("INSUFFICIENT_FUNDS", "Account " + accountId + " has insufficient funds"); }
}
public class ConflictException extends DomainException {
    public ConflictException(String code, String message) { super(code, message); }
}
```
* **Unchecked** — they propagate through service layers without `throws` clutter and trigger `@Transactional` rollback by default.
* Services throw *meaningful* exceptions; they don't know about HTTP. The web layer maps them to status codes.
* Include identifiers in messages (but no secrets or personal data).

---

## 3. Central Mapping with `@RestControllerAdvice` and `ProblemDetail`

Spring 6 supports **RFC 9457 Problem Details** (`application/problem+json`):
```json
{
  "type": "https://api.example.com/problems/insufficient-funds",
  "title": "Insufficient funds",
  "status": 422,
  "detail": "Account 42 has insufficient funds",
  "instance": "/api/transfers",
  "code": "INSUFFICIENT_FUNDS",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736"
}
```

```java
@RestControllerAdvice
public class ApiExceptionHandler extends ResponseEntityExceptionHandler {   // handles Spring MVC's own exceptions too
    private static final Logger log = LoggerFactory.getLogger(ApiExceptionHandler.class);

    @ExceptionHandler(NotFoundException.class)
    ProblemDetail notFound(NotFoundException ex) {
        return problem(HttpStatus.NOT_FOUND, "Resource not found", ex);
    }

    @ExceptionHandler(BusinessRuleException.class)
    ProblemDetail businessRule(BusinessRuleException ex) {
        return problem(HttpStatus.UNPROCESSABLE_ENTITY, "Business rule violated", ex);
    }

    @ExceptionHandler({ConflictException.class, OptimisticLockingFailureException.class})
    ProblemDetail conflict(RuntimeException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT,
                "The resource was modified concurrently or already exists");
        pd.setTitle("Conflict");
        return pd;
    }

    @ExceptionHandler(DataIntegrityViolationException.class)          // e.g., unique constraint
    ProblemDetail integrity(DataIntegrityViolationException ex) {
        log.info("Constraint violation: {}", ex.getMostSpecificCause().getMessage());
        return ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, "Request conflicts with existing data");
    }

    @ExceptionHandler(Exception.class)                                 // last resort: a bug
    ProblemDetail unexpected(Exception ex, HttpServletRequest req) {
        log.error("Unhandled error on {} {}", req.getMethod(), req.getRequestURI(), ex);   // full stack trace
        return ProblemDetail.forStatusAndDetail(HttpStatus.INTERNAL_SERVER_ERROR, "An unexpected error occurred");
    }

    private ProblemDetail problem(HttpStatus status, String title, DomainException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(status, ex.getMessage());
        pd.setTitle(title);
        pd.setType(URI.create("https://api.example.com/problems/" + ex.code().toLowerCase().replace('_', '-')));
        pd.setProperty("code", ex.code());
        return pd;
    }
}
```
Enable Problem Details for Spring's built-in exceptions with `spring.mvc.problemdetails.enabled=true` (or extend `ResponseEntityExceptionHandler` as above). Handler resolution picks the **most specific** matching exception type.

Exceptions thrown in **filters** (e.g., Spring Security) happen before the controller layer and aren't handled by `@RestControllerAdvice`; Security uses its own `AuthenticationEntryPoint` (401) and `AccessDeniedHandler` (403).

---

## 4. Validation Errors

```java
public record CreateOrderRequest(
        @NotNull Long customerId,
        @NotEmpty List<@Valid LineItem> items,
        @Size(max = 500) String note) { }

public record LineItem(@NotBlank String sku, @Positive int quantity) { }

@PostMapping("/orders")
ResponseEntity<OrderResponse> create(@Valid @RequestBody CreateOrderRequest req) { ... }
```
Failures throw `MethodArgumentNotValidException` (body) or `HandlerMethodValidationException` (Spring 6.1+, method parameters such as `@RequestParam @Min(1)`). Return all field errors at once:
```java
@Override
protected ResponseEntity<Object> handleMethodArgumentNotValid(MethodArgumentNotValidException ex,
        HttpHeaders headers, HttpStatusCode status, WebRequest request) {
    ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Validation failed");
    pd.setProperty("errors", ex.getBindingResult().getFieldErrors().stream()
            .map(fe -> Map.of("field", fe.getField(), "message", String.valueOf(fe.getDefaultMessage())))
            .toList());
    return ResponseEntity.badRequest().body(pd);
}
```
Layering: **syntactic validation** (formats, ranges) at the edge with Bean Validation; **business validation** (stock available, account active) in the service, throwing domain exceptions. Value objects (Part 28 §6) make many invalid states impossible after parsing.

---

## 5. Logging Failures Well

1. **Log once, at the boundary** where the exception is handled — not at every layer that rethrows (duplicate stack traces drown the signal).
2. **Pass the exception as the last argument** so the stack trace (including `Caused by:`) is printed: `log.error("Payment failed for order {}", orderId, ex);` — not `ex.getMessage()` alone.
3. **Levels:** ERROR = needs attention (bugs, failed critical dependencies); WARN = degraded but handled (fallback used, retry succeeded after failures); INFO = expected client errors at most; DEBUG for details.
4. **Correlation:** include a trace/request ID in every log line (MDC via Micrometer Tracing) and in the error response (`traceId`), so a user's report can be matched to logs.
5. **Never log** passwords, tokens, full card numbers, OTPs or unnecessary personal data; mask them.
6. **Structured logging** (JSON logs; Spring Boot 3.4+ `logging.structured.format.console=ecs`) makes errors searchable by field.
7. Count errors with metrics (`http.server.requests` is tagged with status and exception automatically) and alert on rates, not on individual log lines (Part 69).

---

## 6. Downstream Failures: Timeouts, Retries, Circuit Breakers

When your service calls payments, inventory or an external API:
* **Timeouts on every call** (Part 65 §4). Translate timeouts into a domain-level exception (`PaymentUnavailableException`) mapped to 503/504.
* **Retries** only for transient failures of **idempotent** operations, with exponential backoff + jitter and a small attempt limit. Never retry inside a retry inside a retry (layers multiply attempts).
* **Circuit breaker:** after a failure-rate threshold, stop calling the dependency for a cool-down period and fail fast (or use a fallback) — protects both services. **Bulkhead:** limit concurrent calls to one dependency so it can't consume all threads.
```java
@CircuitBreaker(name = "inventory", fallbackMethod = "stockUnknown")   // Resilience4j Spring Boot starter
@Retry(name = "inventory")
public int stockFor(String sku) { return inventoryClient.count(sku); }

private int stockUnknown(String sku, Throwable t) {
    log.warn("Inventory unavailable for {}: {}", sku, t.toString());
    return -1;                                    // degrade gracefully: UI shows "check availability"
}
```
* **Fallbacks** must be honest: showing cached or partial data is fine; pretending a payment succeeded is not.
* For asynchronous messaging: retry topics/queues with backoff and a **dead-letter queue** for poison messages, plus idempotent consumers (deduplicate by message ID).

> **Run it yourself: retry with exponential backoff, in plain Java.** Resilience4j's `@Retry` does this for you, but the core loop is short enough to write once to see what it does:
>
> ```java
> import java.util.concurrent.ThreadLocalRandom;
> import java.util.function.Supplier;
>
> public class Retry {
>     static int calls = 0;
>
>     static String flakyInventory() {                    // fails twice, then works
>         calls++;
>         if (calls <= 2) throw new IllegalStateException("inventory timeout (call " + calls + ")");
>         return "42 in stock";
>     }
>
>     static <T> T withRetry(Supplier<T> action, int maxAttempts, long baseDelayMs) throws InterruptedException {
>         for (int attempt = 1; ; attempt++) {
>             try {
>                 return action.get();
>             } catch (RuntimeException e) {
>                 if (attempt == maxAttempts) throw e;                         // give up: let the caller handle it
>                 long backoff = baseDelayMs * (1L << (attempt - 1));          // 100, 200, 400, ...
>                 long jitter = ThreadLocalRandom.current().nextLong(backoff / 2 + 1);
>                 System.out.printf("attempt %d failed (%s); retrying in ~%d ms%n", attempt, e.getMessage(), backoff + jitter);
>                 Thread.sleep(backoff + jitter);
>             }
>         }
>     }
>
>     public static void main(String[] args) throws InterruptedException {
>         System.out.println(withRetry(Retry::flakyInventory, 4, 100));
>         try {
>             withRetry(() -> { throw new IllegalStateException("inventory down"); }, 3, 50);
>         } catch (IllegalStateException e) {
>             System.out.println("gave up: " + e.getMessage());
>         }
>     }
> }
> ```
>
> ```text
> attempt 1 failed (inventory timeout (call 1)); retrying in ~143 ms
> attempt 2 failed (inventory timeout (call 2)); retrying in ~243 ms
> 42 in stock
> attempt 1 failed (inventory down); retrying in ~72 ms
> attempt 2 failed (inventory down); retrying in ~136 ms
> gave up: inventory down
> ```
>
> The waits roughly double each time (exponential backoff). The random **jitter** (the exact numbers change every run) keeps a thousand clients from retrying at the same instant. After the attempt limit, the error goes back to the caller instead of retrying forever. Only retry operations that are safe to repeat: reading stock, yes; charging a card twice, no.


---

## 7. Transactions and Exceptions

* `@Transactional` rolls back on **unchecked** exceptions and `Error`s by default; **checked exceptions commit** unless configured: `@Transactional(rollbackFor = Exception.class)`.
* Catching an exception **inside** the transactional method and swallowing it means the transaction commits whatever was done so far.
* If an inner `@Transactional` method (same transaction, `REQUIRED`) throws and the outer method catches it, the transaction is already **marked rollback-only**; the outer commit then fails with `UnexpectedRollbackException`. Use `REQUIRES_NEW` for independent sub-work (e.g., an audit record that must persist even if the main operation fails) — through another bean (self-invocation, Part 66).
* Exceptions from the database at **commit time** (constraint violations deferred until flush) surface when the proxy commits — after your method body finished. Call `repository.saveAndFlush` / `flush()` when you need to catch them inside the method.
* Spring translates SQL exceptions to `DataAccessException`s (Part 67 §7): map `DuplicateKeyException`/`DataIntegrityViolationException` to 409, `CannotAcquireLockException`/`PessimisticLockingFailureException` to a retry or 409/503.

---

## 8. Interview Notes (Q&A)

**Q1: How do you handle exceptions globally in Spring Boot?** A `@RestControllerAdvice` class with `@ExceptionHandler` methods mapping exception types to status codes and a consistent body (RFC 9457 `ProblemDetail`).

**Q2: 4xx vs 5xx?** 4xx: client errors the caller can fix (validation, not found, conflict, auth). 5xx: server-side or dependency failures and bugs.

**Q3: What is `ProblemDetail`?** Spring 6's implementation of RFC 9457: a standard JSON error format with `type`, `title`, `status`, `detail`, `instance` and custom properties.

**Q4: How do you return all validation errors?** Use `@Valid`; handle `MethodArgumentNotValidException` and return the binding result's field errors in the response.

**Q5: Where should exceptions be logged?** Once, where they're handled (usually the global handler), with the exception object for the stack trace and a correlation ID; client errors at low levels, bugs at ERROR.

**Q6: Does `@Transactional` roll back on checked exceptions?** No, not by default — use `rollbackFor`.

**Q7: What is `UnexpectedRollbackException`?** Thrown when committing a transaction that an inner participant already marked rollback-only (e.g., an inner `@Transactional` method threw and the outer caught it).

**Q8: How do you protect a service from a failing dependency?** Timeouts, limited retries with backoff for idempotent calls, circuit breakers, bulkheads and graceful fallbacks.

---

## 9. Quick Revision Summary
- Classify: malformed/validation (400), auth (401/403), not found (404), conflict/business (409/422), rate limit (429), dependency (502–504), bug (500).
- Unchecked domain exceptions with stable codes; services don't know HTTP.
- `@RestControllerAdvice` + `ProblemDetail`; most specific handler wins; filters/security handled separately.
- Validation: `@Valid` + field-error list; business rules in services.
- Log once, with stack trace and trace ID; never secrets.
- Timeouts, retries (idempotent only), circuit breakers, bulkheads, honest fallbacks, DLQs.
- Rollback on unchecked by default; `rollbackFor`; rollback-only; flush to surface constraint errors.

## 10. References
- RFC 9457: Problem Details for HTTP APIs
- Spring Framework reference: Error Responses; Exceptions (`@ExceptionHandler`)
- Resilience4j documentation (CircuitBreaker, Retry, Bulkhead)
- *Release It!* (Michael Nygard), stability patterns
