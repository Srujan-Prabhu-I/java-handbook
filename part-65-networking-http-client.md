# Part 65 — Networking: Sockets, HTTP & the Java `HttpClient`

> **Prerequisites:** Parts 56–57 (Executors, CompletableFuture), 62 (I/O).

---

## Overview

Every microservice talks over the network: it serves HTTP, calls other services' REST APIs, connects to databases and brokers over TCP. This chapter gives you the networking fundamentals a backend Java developer is expected to know — TCP vs UDP, sockets, what happens during an HTTP call, timeouts and connection pooling — and the modern **`java.net.http.HttpClient`** (Java 11), plus how Spring's `RestClient`/`WebClient` relate to it.

## Learning Objectives
1. Explain TCP vs UDP, ports, sockets and the client–server model.
2. Write a simple TCP client/server with `Socket`/`ServerSocket`.
3. Use `HttpClient` synchronously and asynchronously, with timeouts.
4. Explain connection pooling/keep-alive, the different timeouts, retries and idempotency.
5. Use Spring's HTTP clients idiomatically.

---

## 1. Fundamentals

| | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented (3-way handshake: SYN, SYN-ACK, ACK) | Connectionless |
| Reliability | Reliable, ordered, retransmits lost segments | Best effort: may lose, duplicate, reorder |
| Flow/congestion control | Yes | No |
| Use | HTTP/1.1, HTTP/2, databases, Kafka, SSH | DNS, video/voice, games, metrics (StatsD); HTTP/3 runs on QUIC over UDP |
| Java | `Socket`, `ServerSocket`, `SocketChannel` | `DatagramSocket`, `DatagramChannel` |

* An **IP address + port** identifies an endpoint; a **socket** is one end of a connection. A TCP connection is identified by (client IP, client port, server IP, server port).
* **DNS** resolves names to IPs (`InetAddress.getByName`); the JVM caches lookups (`networkaddress.cache.ttl` — matters when service IPs change in cloud environments).
* **HTTP request lifecycle:** DNS lookup → TCP connect → TLS handshake (HTTPS) → send request → server processes → response → connection kept alive for reuse (or closed). Most latency in service-to-service calls comes from connection setup if you don't reuse connections.

---

## 2. Sockets (Blocking)

```java
// Server: one virtual thread per connection (Java 21) — simple and scalable
try (ServerSocket server = new ServerSocket(9000);
     ExecutorService exec = Executors.newVirtualThreadPerTaskExecutor()) {
    while (true) {
        Socket client = server.accept();                 // blocks until a client connects
        exec.submit(() -> handle(client));
    }
}

static void handle(Socket socket) {
    try (socket;
         BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream(), UTF_8));
         PrintWriter out = new PrintWriter(new OutputStreamWriter(socket.getOutputStream(), UTF_8), true)) {
        socket.setSoTimeout(30_000);                     // read timeout
        String line;
        while ((line = in.readLine()) != null) out.println("echo: " + line);
    } catch (IOException e) {
        log.warn("connection error", e);
    }
}

// Client
try (Socket s = new Socket()) {
    s.connect(new InetSocketAddress("localhost", 9000), 2_000);   // connect timeout
    s.setSoTimeout(5_000);                                        // read timeout
    ...
}
```
TCP is a **byte stream**, not a message stream: one `write` may arrive as several `read`s and vice versa, so protocols need **framing** (line delimiters, length prefixes, HTTP's `Content-Length`/chunking).

Without timeouts, a socket read can block forever if the peer stops responding — **always set connect and read timeouts**.

> **Run it yourself: server and client in one program.** The server runs on a virtual thread, and the client talks to it over a real TCP connection on your own machine:
>
> ```java
> try (ServerSocket server = new ServerSocket(0)) {           // 0 = any free port
>     int port = server.getLocalPort();
>     Thread.startVirtualThread(() -> {
>         try (Socket s = server.accept();
>              BufferedReader in = new BufferedReader(new InputStreamReader(s.getInputStream(), StandardCharsets.UTF_8));
>              PrintWriter out = new PrintWriter(new OutputStreamWriter(s.getOutputStream(), StandardCharsets.UTF_8), true)) {
>             String line;
>             while ((line = in.readLine()) != null) out.println("echo: " + line);
>         } catch (IOException e) { System.out.println("server: " + e); }
>     });
>     try (Socket client = new Socket()) {
>         client.connect(new InetSocketAddress("localhost", port), 2_000);
>         client.setSoTimeout(5_000);
>         PrintWriter out = new PrintWriter(new OutputStreamWriter(client.getOutputStream(), StandardCharsets.UTF_8), true);
>         BufferedReader in = new BufferedReader(new InputStreamReader(client.getInputStream(), StandardCharsets.UTF_8));
>         out.println("hello");
>         System.out.println(in.readLine());              // echo: hello
>         out.println("Java Study Circle");
>         System.out.println(in.readLine());              // echo: Java Study Circle
>     }
> }
> ```
>
> The "protocol" here is simply **one line = one message**: `println` adds the `\n` delimiter, and `readLine` waits for it. That's the framing the paragraph above talks about.


---

## 3. `java.net.http.HttpClient` (Java 11)

```java
HttpClient client = HttpClient.newBuilder()            // create ONCE and reuse (thread-safe, pools connections)
        .connectTimeout(Duration.ofSeconds(2))
        .version(HttpClient.Version.HTTP_2)              // falls back to HTTP/1.1
        .followRedirects(HttpClient.Redirect.NORMAL)
        .build();

HttpRequest req = HttpRequest.newBuilder(URI.create("https://api.example.com/users/42"))
        .header("Accept", "application/json")
        .timeout(Duration.ofSeconds(5))                  // per-request response timeout
        .GET()
        .build();

// Synchronous
HttpResponse<String> resp = client.send(req, HttpResponse.BodyHandlers.ofString());
if (resp.statusCode() == 200) { User u = mapper.readValue(resp.body(), User.class); }

// POST JSON
HttpRequest post = HttpRequest.newBuilder(URI.create("https://api.example.com/users"))
        .header("Content-Type", "application/json")
        .POST(HttpRequest.BodyPublishers.ofString(mapper.writeValueAsString(newUser)))
        .build();

// Asynchronous — CompletableFuture
CompletableFuture<String> body = client.sendAsync(req, HttpResponse.BodyHandlers.ofString())
        .thenApply(HttpResponse::body);

// Large downloads: stream to a file instead of a String
client.send(req, HttpResponse.BodyHandlers.ofFile(Path.of("report.pdf")));
```
* **4xx/5xx are not exceptions** — check `statusCode()`. Exceptions mean transport problems (`HttpConnectTimeoutException`, `HttpTimeoutException`, `ConnectException`, `IOException`).
* `HttpClient` implements `AutoCloseable` since Java 21 (`close()`, `shutdown()`).
* `HttpURLConnection` is the old API — verbose, avoid in new code.

> **Run it yourself: HttpClient against a local server.** The JDK ships a small HTTP server (`com.sun.net.httpserver`), so you can try `HttpClient` without touching the internet:
>
> ```java
> HttpServer http = HttpServer.create(new InetSocketAddress("localhost", 0), 0);
> http.createContext("/greet", exchange -> {
>     byte[] body = "{\"message\":\"Hello from the server\"}".getBytes(StandardCharsets.UTF_8);
>     exchange.getResponseHeaders().add("Content-Type", "application/json");
>     exchange.sendResponseHeaders(200, body.length);
>     try (OutputStream os = exchange.getResponseBody()) { os.write(body); }
> });
> http.start();
> try {
>     HttpClient client = HttpClient.newBuilder().connectTimeout(Duration.ofSeconds(2)).build();
>     String base = "http://localhost:" + http.getAddress().getPort();
>     HttpRequest req = HttpRequest.newBuilder(URI.create(base + "/greet"))
>             .timeout(Duration.ofSeconds(5)).GET().build();
>     HttpResponse<String> res = client.send(req, HttpResponse.BodyHandlers.ofString());
>     System.out.println(res.statusCode() + " " + res.headers().firstValue("Content-Type").orElse("?")
>             + " " + res.body());
>     // 200 application/json {"message":"Hello from the server"}
>
>     HttpRequest missing = HttpRequest.newBuilder(URI.create(base + "/nope")).build();
>     System.out.println(client.send(missing, HttpResponse.BodyHandlers.ofString()).statusCode());   // 404
> } finally {
>     http.stop(0);
> }
> ```
>
> A 404 does **not** throw: `HttpClient` hands you the response, and checking `statusCode()` is your job. Both timeouts are set, as §4 insists. This is exactly what Spring's `RestClient` does underneath (§5).


---

## 4. Production Concerns for Outbound Calls

### Timeouts (there are several)
| Timeout | Bounds |
|---|---|
| Connect | Establishing the TCP (+TLS) connection |
| Read / socket | Waiting for bytes once connected |
| Response / request | The whole exchange |
| Pool acquisition | Waiting for a free pooled connection |

Never rely on defaults (often infinite). A slow dependency without timeouts holds your threads until the whole service stalls — **cascading failure**.

### Connection pooling and keep-alive
Reusing connections avoids TCP and TLS handshakes per request. Create **one** client per target (or per app) and reuse it; creating a new client per request defeats pooling and can exhaust ephemeral ports (`TIME_WAIT` buildup).

### Retries and idempotency
* Retry only **idempotent** operations (GET, PUT, DELETE — repeating them doesn't change the outcome) or use an **idempotency key** for POSTs (e.g., payments: `Idempotency-Key` header stored server-side).
* Use **exponential backoff with jitter** and a cap on attempts; retry on connection errors, 502/503/504 and 429 (respect `Retry-After`), not on 400/401/404.
* Combine with **circuit breakers** (Resilience4j) so a failing dependency is short-circuited instead of hammered.

### Status codes you must know
`200 OK`, `201 Created`, `204 No Content`, `301/302/304`, `400 Bad Request`, `401 Unauthorized` (not authenticated), `403 Forbidden` (not allowed), `404`, `409 Conflict`, `422 Unprocessable Content`, `429 Too Many Requests`, `500`, `502 Bad Gateway`, `503 Service Unavailable`, `504 Gateway Timeout`.

---

## 5. Spring HTTP Clients

| Client | Style | Notes |
|---|---|---|
| **`RestClient`** (Spring 6.1 / Boot 3.2) | Synchronous, fluent | Recommended for Spring MVC apps; pairs well with virtual threads |
| `WebClient` | Reactive/non-blocking (`Mono`/`Flux`) | For WebFlux, streaming, or high-concurrency non-blocking calls |
| `RestTemplate` | Synchronous, template | In maintenance mode — existing code only |
| HTTP Interface (`@HttpExchange`) | Declarative interface, backed by `RestClient`/`WebClient` | Like Feign, built into Spring |
| OpenFeign (Spring Cloud) | Declarative | Popular in Spring Cloud stacks |

```java
@Configuration
class ClientConfig {
    @Bean
    RestClient userApi(RestClient.Builder builder) {
        var factory = new JdkClientHttpRequestFactory(HttpClient.newBuilder()
                .connectTimeout(Duration.ofSeconds(2)).build());
        factory.setReadTimeout(Duration.ofSeconds(5));
        return builder.baseUrl("https://users.internal").requestFactory(factory).build();
    }
}

@Service
class UserGateway {
    private final RestClient userApi;
    UserGateway(RestClient userApi) { this.userApi = userApi; }

    UserDto get(long id) {
        return userApi.get().uri("/users/{id}", id)
                .retrieve()
                .onStatus(status -> status.value() == 404, (req, res) -> { throw new UserNotFoundException(id); })
                .body(UserDto.class);                       // other 4xx/5xx → RestClientResponseException
    }
}
```
Inject the auto-configured `RestClient.Builder` so Boot applies message converters, observability (tracing headers, metrics) and customizers.

---

## 6. Interview Notes (Q&A)

**Q1: TCP vs UDP?** TCP: connection-oriented, reliable, ordered, flow/congestion control. UDP: connectionless, no delivery or ordering guarantees, lower overhead.

**Q2: What happens when you call an HTTPS URL?** DNS resolution, TCP handshake, TLS handshake (certificate verification, key exchange), HTTP request/response over the encrypted connection, connection kept alive for reuse.

**Q3: Why must `HttpClient` be reused?** It's thread-safe and holds a connection pool; creating one per request wastes handshakes and resources.

**Q4: Which timeouts should an HTTP client have?** Connect, read/response, and pool-acquisition timeouts — never infinite.

**Q5: What's idempotency and why does it matter for retries?** Repeating an idempotent request has the same effect as doing it once; only such requests (or ones with idempotency keys) are safe to retry automatically.

**Q6: Does `HttpClient.send` throw for a 500 response?** No; check `statusCode()`. Exceptions are for transport failures.

**Q7: `RestTemplate` vs `RestClient` vs `WebClient`?** `RestTemplate`: legacy synchronous. `RestClient`: modern synchronous fluent API. `WebClient`: reactive non-blocking.

**Q8: Why is TCP described as a stream, and what does that imply?** Message boundaries aren't preserved, so protocols need framing.

---

## 7. Quick Revision Summary
- TCP reliable stream (handshake), UDP datagrams; socket = IP + port endpoint; DNS caching.
- `ServerSocket.accept` + a (virtual) thread per connection; framing; always set timeouts.
- `HttpClient`: build once, reuse; `send`/`sendAsync`; check status codes; `BodyHandlers.ofFile` for large bodies.
- Production: connect/read/pool timeouts, connection reuse, retries only for idempotent calls with backoff + jitter, circuit breakers.
- Spring: `RestClient` (sync), `WebClient` (reactive), `@HttpExchange` interfaces; `RestTemplate` legacy.

## 8. References
- `java.net.http` package Javadoc (JEP 321)
- Spring Framework reference: REST Clients
- RFC 9110 (HTTP Semantics: methods, idempotency, status codes)
