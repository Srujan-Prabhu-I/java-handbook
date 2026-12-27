# Appendix C — Randomness, UUIDs, Hashing & Password Storage

> **Prerequisites:** Parts 8 (Strings & charsets), 21 (`hashCode`), 48–54 (threads, for the thread-safety notes).

---

## Overview

Backend code constantly needs random numbers (retry jitter, sampling, shuffling), unique IDs (UUIDs for entities and requests), cryptographic hashes (checksums, signatures, webhook verification) and safe password storage. The JDK provides all of these, but each has a "looks right, is wrong" trap: predictable random tokens, `hashCode()` used as a security hash, passwords stored as plain SHA-256, or non-constant-time comparisons. This appendix covers the right tool for each job.

## Learning Objectives
1. Choose between `Random`, `ThreadLocalRandom`, `RandomGenerator` and `SecureRandom`.
2. Generate and use UUIDs, and know their trade-offs as database keys.
3. Distinguish `hashCode()`, checksums, cryptographic hashes and HMACs.
4. Store passwords correctly and compare secrets safely.
5. Tell encoding, hashing and encryption apart.

---

## 1. Random Numbers

| Class | Use for | Notes |
|---|---|---|
| `java.util.Random` | Simple simulations, tests with a fixed seed | 48-bit linear congruential generator — **predictable**; thread-safe but contended (CAS on one seed) |
| `ThreadLocalRandom` | Any non-security randomness in concurrent code (jitter, sampling, load balancing) | One generator per thread, no contention; always call `ThreadLocalRandom.current()` at the point of use |
| `java.util.random.RandomGenerator` (Java 17) | Choosing a modern algorithm explicitly (`RandomGenerator.of("L64X128MixRandom")`), splittable streams for parallel work | Common interface implemented by all of the above |
| `java.security.SecureRandom` | **Anything security-related:** tokens, session IDs, password-reset codes, salts, keys | Cryptographically strong, unpredictable; slower |
| `Math.random()` | Quick scripts | A shared `Random` behind the scenes; returns a `double` in [0, 1) |

```java
int dice = ThreadLocalRandom.current().nextInt(1, 7);          // 1..6 (bound exclusive)
long jitterMs = ThreadLocalRandom.current().nextLong(0, 200);  // retry backoff jitter (Part 65)
Collections.shuffle(list, new Random(42));                     // reproducible shuffle for a test

Random seeded = new Random(12345);                             // same seed → same sequence every run
RandomGenerator g = RandomGenerator.of("L64X128MixRandom");    // Java 17
```
Traps:
* **Never use `Random`/`ThreadLocalRandom`/`Math.random` for security.** From a few outputs of `Random` an attacker can compute all future values.
* Don't store `ThreadLocalRandom.current()` in a field and share it across threads — it belongs to the thread that called `current()`.
* `nextInt(bound)` is uniform; `Math.abs(rnd.nextInt()) % n` is biased, and `Math.abs(Integer.MIN_VALUE)` is negative (Part 17).
* For reproducible tests, inject a seeded generator (or a `Clock` for time — Part 61 §8) instead of calling static methods.

### Secure tokens
```java
private static final SecureRandom RNG = new SecureRandom();     // create once, reuse (thread-safe)

String newToken() {
    byte[] bytes = new byte[32];                                // 256 bits of randomness
    RNG.nextBytes(bytes);
    return Base64.getUrlEncoder().withoutPadding().encodeToString(bytes);   // URL-safe text
}
```
`new SecureRandom()` picks a good platform default and is the right choice for tokens. `SecureRandom.getInstanceStrong()` selects the strongest source, which can block on some systems — use it only for long-term keys.

---

## 2. UUIDs

A UUID is a 128-bit identifier, usually written as 36 characters: `3f1c2a9e-7b4d-4c8e-9a2f-1d5e6b7c8a90`.
```java
UUID id = UUID.randomUUID();                       // version 4: 122 random bits from SecureRandom
String s = id.toString();
UUID parsed = UUID.fromString(s);                  // IllegalArgumentException if malformed
UUID fromName = UUID.nameUUIDFromBytes("user:42".getBytes(StandardCharsets.UTF_8));   // version 3: same input → same UUID
id.version();                                      // 4
```
* **Why UUIDs:** IDs can be generated anywhere (client, any service instance, offline) without a database round trip or coordination; they don't reveal counts ("we have 1,042 orders") the way sequential IDs do.
* **Collision risk** of random v4 UUIDs is negligible in practice (you'd need around 2⁶¹ IDs for a 50% chance of one collision).
* **As database primary keys:** random v4 values scatter inserts across a B-tree index (page splits, poor cache locality) and take 16 bytes versus 8 for a `bigint`. Time-ordered **UUIDv7** (RFC 9562) fixes the locality problem; as of Java 25 the JDK has no built-in v7 factory, so use a library or let the database generate them. Many teams use a `bigint` sequence internally and expose a UUID externally.
* Store them in a native `uuid` column (PostgreSQL) or `BINARY(16)`, not as 36-character strings. JPA: `@Id @GeneratedValue(strategy = GenerationType.UUID) UUID id;`.
* A UUID is an *identifier*, not a *secret*: for password-reset links or API keys use a `SecureRandom` token (§1) and store only its hash.

---

## 3. Hashing: Four Different Tools

| Tool | Purpose | Example |
|---|---|---|
| `Object.hashCode()` | Bucket selection in hash tables (Parts 21, 40) | Not unique, trivially reversible/collidable — **never** for security |
| Checksum (`CRC32`, `Adler32`) | Detect *accidental* corruption | ZIP entries, network frames |
| Cryptographic hash (`SHA-256`) | Fingerprint data; detect *any* change; content addressing | File integrity, ETags, deduplication |
| HMAC (`HmacSHA256`) | Prove data came from someone holding a shared secret | Webhook signatures, signed tokens |

### Cryptographic hash
```java
byte[] digest = MessageDigest.getInstance("SHA-256")
        .digest(content.getBytes(StandardCharsets.UTF_8));     // 32 bytes
String hex = HexFormat.of().formatHex(digest);                 // Java 17: "9f86d0…"
```
`MessageDigest` instances are not thread-safe — create one per use (it's cheap). **MD5 and SHA-1 are broken** for security purposes (collisions can be manufactured); use SHA-256 or stronger. `java.util.zip.CRC32` is fast but offers no protection against deliberate tampering.

### HMAC — verifying a webhook
```java
boolean validSignature(byte[] body, String signatureHex, byte[] secret) throws GeneralSecurityException {
    Mac mac = Mac.getInstance("HmacSHA256");
    mac.init(new SecretKeySpec(secret, "HmacSHA256"));
    byte[] expected = mac.doFinal(body);
    byte[] received = HexFormat.of().parseHex(signatureHex);
    return MessageDigest.isEqual(expected, received);          // constant-time comparison
}
```
**Compare secrets in constant time.** `Arrays.equals` or `String.equals` return as soon as a byte differs; measuring how long the comparison takes can leak how many leading bytes were correct (a timing attack). `MessageDigest.isEqual` takes the same time regardless of where the difference is.

---

## 4. Storing Passwords

**Never store passwords in plain text, encrypted, or as a plain `SHA-256` hash.** General-purpose hashes are designed to be fast — a GPU computes billions of SHA-256 hashes per second, so leaked hashes of common passwords are cracked quickly. Use a **slow, salted password-hashing function**:
* **bcrypt** (the Spring Security default), **scrypt**, **Argon2** (winner of the Password Hashing Competition), or **PBKDF2** (available in the JDK).
* A **salt** (random, per user, stored next to the hash) makes identical passwords hash differently and defeats precomputed tables.
* A **work factor** (iterations/cost) is tuned so one hash takes tens to hundreds of milliseconds, and raised over time.

In Spring Security, use a `PasswordEncoder` — it handles salt, cost and the stored format:
```java
@Bean PasswordEncoder passwordEncoder() {
    return PasswordEncoderFactories.createDelegatingPasswordEncoder();   // bcrypt by default; stores "{bcrypt}$2a$10$…"
}
String stored = encoder.encode(rawPassword);             // at registration
boolean ok = encoder.matches(rawPassword, stored);       // at login (constant-time internally)
```
The `{id}` prefix lets you upgrade algorithms later while still verifying old hashes.

Plain-JDK PBKDF2, for completeness:
```java
byte[] salt = new byte[16];
RNG.nextBytes(salt);                                                     // SecureRandom from §1
PBEKeySpec spec = new PBEKeySpec(password, salt, 600_000, 256);           // char[] password, iterations, key bits
byte[] hash = SecretKeyFactory.getInstance("PBKDF2WithHmacSHA256").generateSecret(spec).getEncoded();
spec.clearPassword();                                                    // wipe the char[] copy (Part 9 §8)
// store salt + iterations + hash; verify by recomputing with the stored salt and comparing with MessageDigest.isEqual
```

> **Run it yourself: hashes, salt and a login check.** Tested on JDK 25. The SHA-256 lines give the same result on every machine; the salted ones change each run.
>
> ```java
> static String sha256(String s) throws Exception {
>     byte[] d = MessageDigest.getInstance("SHA-256").digest(s.getBytes(StandardCharsets.UTF_8));
>     return HexFormat.of().formatHex(d);
> }
>
> static byte[] pbkdf2(char[] password, byte[] salt) throws Exception {
>     PBEKeySpec spec = new PBEKeySpec(password, salt, 600_000, 256);
>     try { return SecretKeyFactory.getInstance("PBKDF2WithHmacSHA256").generateSecret(spec).getEncoded(); }
>     finally { spec.clearPassword(); }
> }
> ```
>
> ```text
> sha256("hello") = 2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824
> sha256("hellp") = fdd7585e08c4e2afd71dcabdb4636c89d557a3f42db9e2040c8bbd1708aa4ce7
> ```
>
> Changing **one letter** changes the whole hash. That's what makes a hash a good fingerprint. Now the same password, `Summer@2026`, for two users with different random salts:
>
> ```text
> Asha: 8ebfad2d0bfcec74...
> Ravi: 7b4f779b589e5c41...         ← same password, different stored hash
> one PBKDF2 hash took ~739 ms      ← deliberately slow: 600,000 iterations
> login check: true                 ← recompute with Asha's salt and compare
> wrong password: false             ← "summer@2026" (lowercase s) fails
> ```
>
> The ~0.7 s is the point: a real user logs in once and never notices, while an attacker trying billions of guesses is slowed down by the same factor. A plain SHA-256 takes microseconds.

Related rules: accept passwords as `char[]` where the API allows (Part 9 §8), never log them (Part 68 §5), and rate-limit login attempts (Part 60 §5).

---

## 5. Encoding vs Hashing vs Encryption

| | Reversible? | Needs a key? | Purpose | Java |
|---|---|---|---|---|
| **Encoding** | Yes, by anyone | No | Represent bytes as text safely | `Base64.getEncoder()`, `getUrlEncoder()`, `getMimeEncoder()`; `HexFormat` |
| **Hashing** | No (one-way) | No (HMAC: yes) | Fingerprints, integrity, password verification | `MessageDigest`, `Mac`, `PasswordEncoder` |
| **Encryption** | Yes, with the key | Yes | Confidentiality | `Cipher` (e.g., `AES/GCM/NoPadding`) |

Base64 is **not** security — anyone can decode it. For encryption, use AES-GCM with a fresh random 12-byte IV per message (never reuse an IV with the same key) — or, better in services, a key-management service (AWS KMS, Vault) or a vetted library such as Google Tink, rather than hand-rolled `Cipher` code.

---

## 6. Interview Notes (Q&A)

**Q1: `Random` vs `ThreadLocalRandom` vs `SecureRandom`?** `Random`: predictable LCG, contended across threads. `ThreadLocalRandom`: per-thread, fast, for non-security randomness in concurrent code. `SecureRandom`: cryptographically strong — for tokens, salts and keys.

**Q2: How do you generate a password-reset token?** 32 bytes from a shared `SecureRandom`, Base64-URL encoded; store only its SHA-256 hash with an expiry, and compare in constant time.

**Q3: Is `UUID.randomUUID()` unique? Should it be a primary key?** Practically unique (122 random bits). As a primary key, random v4 values hurt B-tree locality and use 16 bytes; prefer time-ordered UUIDv7 or a `bigint` sequence internally with a UUID exposed externally.

**Q4: Why not store passwords as SHA-256?** It's fast, so leaked hashes are brute-forced quickly. Use a salted, deliberately slow algorithm — bcrypt, scrypt, Argon2 or PBKDF2 — via Spring's `PasswordEncoder`.

**Q5: What's a salt?** A random per-user value hashed with the password and stored alongside it, so identical passwords produce different hashes and precomputed tables are useless.

**Q6: Hash vs HMAC?** A hash proves data wasn't changed only if you trust where the hash came from; an HMAC mixes in a secret key, so only someone holding the key can produce a valid tag — used for webhook signatures and signed tokens.

**Q7: Why compare secrets with `MessageDigest.isEqual`?** It runs in constant time; early-exit comparisons leak timing information that can be used to guess secrets byte by byte.

**Q8: Encoding vs encryption?** Encoding (Base64) only changes representation and is reversible by anyone; encryption needs a key to reverse and provides confidentiality.

---

## 7. Quick Revision Summary
- Randomness: `ThreadLocalRandom` for general concurrent use; `SecureRandom` for anything secret; seeded `Random`/injected generators for tests.
- UUIDs: `randomUUID()` (v4) for IDs anywhere; mind index locality (v7 or `bigint` internally); IDs aren't secrets.
- `hashCode` ≠ checksum ≠ SHA-256 ≠ HMAC; MD5/SHA-1 are broken for security.
- Passwords: bcrypt/Argon2/scrypt/PBKDF2 with salt and work factor via `PasswordEncoder`; never plain hashes.
- Compare secrets with `MessageDigest.isEqual`; Base64 is encoding, not security; AES-GCM with unique IVs, ideally via KMS/Tink.

## 8. References
- `java.util.random`, `java.security.SecureRandom`, `java.util.UUID`, `java.security.MessageDigest`, `javax.crypto.Mac` Javadoc
- JEP 356 (Enhanced Pseudo-Random Number Generators)
- RFC 9562 (UUIDs, including version 7)
- OWASP Password Storage Cheat Sheet
- Spring Security reference: Password Storage
