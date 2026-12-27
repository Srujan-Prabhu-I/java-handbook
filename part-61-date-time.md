# Part 61 — Date & Time (`java.time`)

> **Prerequisites:** Parts 26 (Enums), 27 (Immutability).

---

## Overview

Dates and times are a notorious source of production bugs: off-by-one-day errors around midnight, meetings shifted an hour by daylight-saving changes, timestamps that mean different things on different servers. Java 8's **`java.time`** (JSR-310) API fixes the design flaws of `Date`/`Calendar` with immutable, thread-safe types that separate **machine time** (an instant on the timeline) from **human time** (a date on a calendar in some place). Backend developers use it daily: entity timestamps, API payloads, scheduling, expiry, reports.

## Learning Objectives
1. Pick the right type: `Instant`, `LocalDate`, `LocalDateTime`, `ZonedDateTime`, `OffsetDateTime`.
2. Convert between them and handle time zones and DST correctly.
3. Use `Duration` vs `Period`, and date arithmetic/adjusters.
4. Format and parse with `DateTimeFormatter`.
5. Store and transmit time correctly (DB, JSON, Spring).
6. Make time-dependent code testable with `Clock`.

---

## 1. Why the Old API Was Replaced

| `java.util.Date` / `Calendar` / `SimpleDateFormat` | `java.time` |
|---|---|
| **Mutable** (`date.setTime(...)`) — unsafe to share | Immutable, thread-safe |
| `Date` is an instant but `toString()` prints it in the JVM's default zone, confusing everyone | Separate types for instants vs local date-times |
| Months 0-based (`Calendar.JANUARY == 0`), years from 1900 in `Date` | Months 1–12, real years |
| `SimpleDateFormat` is **not thread-safe** | `DateTimeFormatter` is immutable and thread-safe |
| No date-only or time-only type | `LocalDate`, `LocalTime` |
| Weak time-zone support | Full IANA tz database: `ZoneId`, DST rules |

Interop when a legacy API forces it: `date.toInstant()`, `Date.from(instant)`, `calendar.toZonedDateTime()`, `java.sql.Timestamp.from(instant)`/`timestamp.toInstant()`.

---

## 2. The Core Types

| Type | Example | Meaning | Use for |
|---|---|---|---|
| `Instant` | `2026-03-08T09:30:00Z` | A point on the UTC timeline (seconds + nanos since 1970-01-01T00:00Z) | **Timestamps**: createdAt, event times, logs, expiry |
| `LocalDate` | `2026-03-08` | A calendar date, no time, no zone | Birthdays, due dates, holidays |
| `LocalTime` | `09:30` | Wall-clock time, no date/zone | Store opening hours |
| `LocalDateTime` | `2026-03-08T09:30` | Date + time **without zone** — not a point in time | Rarely on its own: a future appointment *with* a separate zone field |
| `ZonedDateTime` | `2026-03-08T09:30+05:30[Asia/Kolkata]` | Date-time in a **region zone** with DST rules | Human-facing scheduling, calendar arithmetic across DST |
| `OffsetDateTime` | `2026-03-08T09:30+05:30` | Date-time with a fixed UTC offset | APIs/DB columns (`timestamp with time zone`), JSON |
| `ZoneId` / `ZoneOffset` | `Asia/Kolkata` / `+05:30` | Region with rules / fixed offset | |
| `Duration` | `PT1H30M` | Time-based amount (seconds/nanos) | Timeouts, elapsed time, TTLs |
| `Period` | `P1Y2M3D` | Date-based amount (years/months/days) | "Add 1 month", age |
| `Year`, `YearMonth`, `MonthDay`, `DayOfWeek`, `Month` | `2026-03`, `--12-25` | Partial values | Billing months, recurring dates |

**Rule of thumb:** store and compute in `Instant` (UTC); convert to `ZonedDateTime` only at the edges where a human's time zone matters.

---

## 3. Creating and Converting

```java
Instant now = Instant.now();
LocalDate today = LocalDate.now();                         // uses the JVM default zone — be explicit:
LocalDate todayInIndia = LocalDate.now(ZoneId.of("Asia/Kolkata"));

LocalDate d = LocalDate.of(2026, 3, 8);                    // or LocalDate.of(2026, Month.MARCH, 8)
LocalTime t = LocalTime.of(9, 30);
LocalDateTime ldt = LocalDateTime.of(d, t);

ZonedDateTime zdt = ldt.atZone(ZoneId.of("Asia/Kolkata"));        // attach a zone
Instant instant = zdt.toInstant();                                // → timeline point
ZonedDateTime inNy = instant.atZone(ZoneId.of("America/New_York")); // same instant, other zone
ZonedDateTime sameWallClock = zdt.withZoneSameLocal(ZoneId.of("Europe/London"));   // same 09:30, different instant
OffsetDateTime odt = zdt.toOffsetDateTime();
LocalDate dateOnly = zdt.toLocalDate();

Instant fromEpoch = Instant.ofEpochMilli(1_741_420_000_000L);
long epochMillis = now.toEpochMilli();
```
`withZoneSameInstant` vs `withZoneSameLocal`: the first converts (same moment, different wall clock); the second keeps the wall clock and changes the moment.

---

## 4. Arithmetic

All types are immutable — methods return new objects:
```java
LocalDate due = today.plusDays(30).plusMonths(1);
LocalDate lastDay = today.with(TemporalAdjusters.lastDayOfMonth());
LocalDate nextMonday = today.with(TemporalAdjusters.next(DayOfWeek.MONDAY));
LocalDate firstOfNextMonth = today.with(TemporalAdjusters.firstDayOfNextMonth());
today.plusDays(1);                      // ← result ignored: `today` is unchanged (common bug)

LocalDate.of(2026, 1, 31).plusMonths(1);   // 2026-02-28 — clamps to the last valid day
LocalDate.of(2024, 2, 29).plusYears(1);    // 2025-02-28

boolean leap = Year.isLeap(2028);
today.isBefore(due); today.isAfter(due); today.isEqual(due);
```

### `Duration` vs `Period`
```java
Duration timeout = Duration.ofSeconds(30);
Duration elapsed = Duration.between(start, Instant.now());     // Instants / times
elapsed.toMillis(); elapsed.toMinutesPart();

Period age = Period.between(LocalDate.of(2003, 8, 15), today);  // dates
age.getYears();
long days = ChronoUnit.DAYS.between(d1, d2);                    // total days
long hours = ChronoUnit.HOURS.between(i1, i2);
```

> **Run it yourself: everyday date questions.** The dates are fixed so the output is the same whenever you run it. Swap in `LocalDate.now()` to use real dates.
>
> ```java
> import java.time.*;
> import java.time.format.DateTimeFormatter;
> import java.time.temporal.ChronoUnit;
>
> public class Dt {
>     public static void main(String[] args) {
>         LocalDate today = LocalDate.of(2026, 11, 28);
>         LocalDate birthday = LocalDate.of(2004, 8, 15);
>         LocalDate exam = LocalDate.of(2027, 1, 18);
>
>         Period age = Period.between(birthday, today);
>         System.out.println("Age: " + age.getYears() + " years, " + age.getMonths() + " months");
>         System.out.println("Days until exam: " + ChronoUnit.DAYS.between(today, exam));
>         System.out.println("Exam day: " + exam.getDayOfWeek());
>
>         DateTimeFormatter indian = DateTimeFormatter.ofPattern("dd-MM-yyyy");
>         System.out.println(today.format(indian) + "  <->  " + LocalDate.parse("18-01-2027", indian));
>
>         ZonedDateTime session = ZonedDateTime.of(2026, 11, 28, 19, 0, 0, 0, ZoneId.of("Asia/Kolkata"));
>         System.out.println("Session in IST:      " + session.toLocalTime());
>         System.out.println("Same moment in NY:   " + session.withZoneSameInstant(ZoneId.of("America/New_York")).toLocalDateTime());
>         System.out.println("As an Instant (UTC): " + session.toInstant());
>     }
> }
> ```
>
> ```text
> Age: 22 years, 3 months
> Days until exam: 51
> Exam day: MONDAY
> 28-11-2026  <->  2027-01-18
> Session in IST:      19:00
> Same moment in NY:   2026-11-28T08:30
> As an Instant (UTC): 2026-11-28T13:30:00Z
> ```
>
> A 7 pm study session in Hyderabad is 8:30 am the same day in New York and 13:30 UTC: one moment, three wall clocks. The `dd-MM-yyyy` pattern formats and parses the Indian date style. The two snippets above also check out: `LocalDate.of(2026, 1, 31).plusMonths(1)` gives `2026-02-28`, and after the ignored `today.plusDays(1)`, `today` is unchanged.

Across a DST change they differ: adding `Period.ofDays(1)` to a `ZonedDateTime` keeps the wall-clock time (may be 23 or 25 real hours); adding `Duration.ofHours(24)` adds exactly 24 hours (the wall clock may shift).

---

## 5. Time Zones and DST

```java
ZoneId ny = ZoneId.of("America/New_York");
// 2026-03-08 02:30 doesn't exist in New York (clocks jump 02:00 → 03:00):
ZonedDateTime gap = LocalDateTime.of(2026, 3, 8, 2, 30).atZone(ny);   // → 03:30-04:00 (shifted forward)
// 2026-11-01 01:30 happens twice (clocks fall back 02:00 → 01:00):
ZonedDateTime overlap = LocalDateTime.of(2026, 11, 1, 1, 30).atZone(ny);   // earlier offset by default
overlap.withLaterOffsetAtOverlap();
```
* Use **region IDs** (`Europe/Berlin`), not abbreviations like `IST`/`EST` (ambiguous — IST is India, Ireland and Israel) or fixed offsets, for anything humans schedule.
* India has no DST (+05:30 all year), so Indian-only apps rarely see these bugs — until they serve users in the US/EU.
* Zone rules change by government decree; the JDK ships tzdata updates (keep the JDK patched).
* **Don't depend on the server's default zone.** Servers should run in UTC (`-Duser.timezone=UTC` or the container's TZ); pass zones explicitly in code.

---

## 6. Formatting and Parsing

```java
DateTimeFormatter iso = DateTimeFormatter.ISO_LOCAL_DATE;                 // 2026-03-08
String s = Instant.now().toString();                                       // ISO-8601: 2026-03-08T04:00:00.123Z
Instant parsed = Instant.parse("2026-03-08T04:00:00Z");
LocalDate ld = LocalDate.parse("2026-03-08");

DateTimeFormatter f = DateTimeFormatter.ofPattern("dd MMM yyyy, hh:mm a", Locale.ENGLISH);
String pretty = zdt.format(f);                                             // 08 Mar 2026, 09:30 AM
LocalDateTime back = LocalDateTime.parse("08 Mar 2026, 09:30 AM", f);

try { LocalDate.parse("2026-02-30"); }
catch (DateTimeParseException e) { /* invalid date */ }
```
Pattern traps:
* `yyyy` = year of era; `YYYY` = **week-based year** — `YYYY` formats 2025-12-29 as "2026"! Use `yyyy` (or `uuuu`).
* `MM` = month, `mm` = minute; `HH` = 0–23, `hh` = 1–12 (needs `a`).
* `DD` = day-of-year, `dd` = day-of-month.
* Always pass a `Locale` for month/day names.

`DateTimeFormatter` is immutable and thread-safe — store formatters in `static final` constants.

---

## 7. Storing and Transmitting Time

### Databases (JDBC 4.2 / JPA 2.2+ / Hibernate 6)
| Java type | SQL type (PostgreSQL) |
|---|---|
| `Instant` / `OffsetDateTime` | `timestamp with time zone` (`timestamptz` — stored as UTC) |
| `LocalDateTime` | `timestamp` (without zone — avoid for event times) |
| `LocalDate` | `date` |
| `LocalTime` | `time` |
Hibernate: `hibernate.jdbc.time_zone=UTC` normalizes. Use `@CreationTimestamp`/`@UpdateTimestamp` (Hibernate) or Spring Data's `@CreatedDate`/`@LastModifiedDate` with `Instant` fields.

### JSON (Jackson, auto-configured in Spring Boot)
* The `JavaTimeModule` is registered automatically; with `WRITE_DATES_AS_TIMESTAMPS` disabled (Boot's default), `Instant` serializes as ISO-8601 `"2026-03-08T04:00:00Z"` and `LocalDate` as `"2026-03-08"`.
* Customize per field: `@JsonFormat(pattern = "dd-MM-yyyy") LocalDate dob;`.
* APIs should exchange **ISO-8601 with offset or `Z`** for instants; date-only fields as `yyyy-MM-dd`.

### Spring MVC parameters
`@RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate from`.

---

## 8. Testable Time with `Clock`

Code that calls `Instant.now()` directly is hard to test (expiry logic, "today" boundaries). Inject a `Clock`:
```java
@Service
public class TokenService {
    private final Clock clock;
    public TokenService(Clock clock) { this.clock = clock; }

    public boolean isExpired(Token t) { return Instant.now(clock).isAfter(t.expiresAt()); }
}

@Bean Clock clock() { return Clock.systemUTC(); }                               // production

Clock fixed = Clock.fixed(Instant.parse("2026-03-08T00:00:00Z"), ZoneOffset.UTC);   // tests
Clock later = Clock.offset(fixed, Duration.ofHours(2));
```

### Measuring elapsed time
Use `System.nanoTime()` (monotonic) for durations, not `Instant.now()`/`currentTimeMillis()` (wall clock — can jump on NTP adjustments):
```java
long t0 = System.nanoTime();
work();
Duration took = Duration.ofNanos(System.nanoTime() - t0);
```

---

## 9. Interview Notes (Q&A)

**Q1: Why was `java.time` introduced?** `Date`/`Calendar` were mutable, not thread-safe (`SimpleDateFormat`), confusingly designed (0-based months, zone-less instant printed in local time), and lacked date-only types and good zone support.

**Q2: `Instant` vs `LocalDateTime`?** `Instant` is an absolute point on the UTC timeline; `LocalDateTime` is a date and time without zone — it doesn't identify a moment until you attach a zone.

**Q3: `ZonedDateTime` vs `OffsetDateTime`?** `ZonedDateTime` has a region (`ZoneId`) with DST rules; `OffsetDateTime` has a fixed offset. Use zoned for human scheduling, offset (or `Instant`) for storage/APIs.

**Q4: `Duration` vs `Period`?** Duration: time-based (hours, seconds), exact. Period: date-based (years, months, days), calendar-aware.

**Q5: Is `DateTimeFormatter` thread-safe?** Yes (immutable). `SimpleDateFormat` is not.

**Q6: How should timestamps be stored?** As UTC instants (`Instant` ↔ `timestamptz`), converting to the user's zone only for display.

**Q7: What is the `YYYY` bug?** `YYYY` is the week-based year; around New Year it prints the wrong year. Use `yyyy`/`uuuu`.

**Q8: How do you unit-test code that depends on the current time?** Inject a `Clock` and use `Clock.fixed` in tests.

---

## 10. Quick Revision Summary
- Immutable, thread-safe `java.time` replaces `Date`/`Calendar`/`SimpleDateFormat`.
- `Instant` for timestamps; `LocalDate` for dates; `ZonedDateTime` for human scheduling; `OffsetDateTime` for APIs/DB.
- Convert: `atZone`, `toInstant`, `withZoneSameInstant` vs `withZoneSameLocal`.
- `Duration` (time) vs `Period` (date); `ChronoUnit.X.between`; `TemporalAdjusters`.
- Region zone IDs; servers in UTC; DST gaps/overlaps.
- `DateTimeFormatter` constants; `yyyy` not `YYYY`; pass a `Locale`.
- DB: `Instant`↔`timestamptz`; Jackson ISO-8601; inject `Clock`; `nanoTime` for elapsed time.

## 11. References
- `java.time` package Javadoc; JSR-310
- Oracle Java Tutorials: Date Time trail
- Spring Boot reference: Jackson date/time configuration
