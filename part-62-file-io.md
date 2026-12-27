# Part 62 — File I/O: Streams, Readers/Writers & the `Files` API

> **Prerequisites:** Parts 8 (Strings), 23–24 (Exceptions, try-with-resources), 47 (Streams).

---

## Overview

Reading configuration, processing CSV uploads, writing reports, streaming large files to an HTTP response — file I/O is everyday backend work. Java has two layers: the classic **`java.io` streams** (byte streams, character readers/writers, decorators like buffering) and the modern **NIO.2 `java.nio.file`** API (`Path`, `Files`) added in Java 7. For most tasks you'll use `Files` methods; you still need the stream model to understand buffering, encodings, decorators and the APIs that frameworks (Servlet, Spring `Resource`, `MultipartFile`) expose.

## Learning Objectives
1. Distinguish byte streams from character streams and specify charsets.
2. Use buffering correctly and understand the decorator pattern in `java.io`.
3. Use `Path` and `Files` for reading, writing, copying, walking and attributes.
4. Process large files without loading them into memory.
5. Handle resources and exceptions properly.
6. Recognize backend patterns (uploads, downloads, temp files, path traversal).

---

## 1. Two Families of Streams

| | Byte streams | Character streams |
|---|---|---|
| Base classes | `InputStream` / `OutputStream` | `Reader` / `Writer` |
| Unit | `byte` (raw binary) | `char` (text, decoded with a **charset**) |
| Files | `FileInputStream` / `FileOutputStream` | `FileReader` / `FileWriter` |
| Buffering | `BufferedInputStream` / `BufferedOutputStream` | `BufferedReader` (`readLine`) / `BufferedWriter` |
| Bridge | `InputStreamReader(in, charset)` / `OutputStreamWriter(out, charset)` decode/encode bytes ↔ chars |
| Others | `ByteArrayInputStream`, `DataInputStream`, `ObjectInputStream`, `GZIPInputStream` | `StringReader`, `StringWriter`, `PrintWriter` |

Use **byte streams for binary data** (images, PDFs, ZIPs, network protocols) and **character streams for text**.

### Decorators
`java.io` uses the decorator pattern: wrap streams to add behaviour.
```java
try (BufferedReader in = new BufferedReader(
         new InputStreamReader(
             new GZIPInputStream(new FileInputStream("logs.gz")), StandardCharsets.UTF_8))) {
    String line;
    while ((line = in.readLine()) != null) process(line);
}
```
file bytes → decompress → decode UTF-8 → buffer + `readLine`. Closing the outermost stream closes the whole chain.

---

## 2. Charsets — Always Be Explicit

Text ↔ bytes conversion needs a charset. If you omit it, older APIs used the platform default (Windows-1252 on many Windows machines), so the same code produced different results on different servers. **Java 18 (JEP 400) made UTF-8 the default** for these APIs, but being explicit remains good practice:
```java
new InputStreamReader(in, StandardCharsets.UTF_8);
Files.readString(path, StandardCharsets.UTF_8);
"नमस्ते".getBytes(StandardCharsets.UTF_8);       // 18 bytes: Devanagari chars are 3 bytes each in UTF-8
new String(bytes, StandardCharsets.UTF_8);
```
Mojibake (`Ã©` instead of `é`) means bytes were decoded with the wrong charset.

---

## 3. Buffering

Unbuffered `read()` on a `FileInputStream` makes a system call per byte — extremely slow. Buffered streams read/write chunks (8 KB default) and serve calls from memory.
```java
try (InputStream in = new BufferedInputStream(new FileInputStream(src));
     OutputStream out = new BufferedOutputStream(new FileOutputStream(dst))) {
    byte[] buf = new byte[8192];
    int n;
    while ((n = in.read(buf)) != -1) out.write(buf, 0, n);    // write only n bytes!
}
// simpler (Java 9):
try (InputStream in = Files.newInputStream(src); OutputStream out = Files.newOutputStream(dst)) {
    in.transferTo(out);
}
```
* `read(buf)` returns the number of bytes actually read (may be less than `buf.length`) or −1 at end — writing the whole buffer is a classic bug.
* Output buffers must be **flushed**; `close()` flushes. If you don't close (or flush) a `BufferedWriter`/`PrintWriter`, the tail of the output is lost.
* `PrintWriter` **swallows `IOException`s** — its `print`/`println` never throw; you must call `checkError()` to detect failures. Fine for console/debug output; for files that matter prefer `BufferedWriter` (or `Files.newBufferedWriter`), whose methods throw.

---

## 4. `Path` and `Files` (NIO.2)

```java
Path p = Path.of("data", "users.csv");              // Java 11; Paths.get(...) before
Path abs = p.toAbsolutePath().normalize();
p.getFileName(); p.getParent(); p.resolve("archive"); p.resolveSibling("old.csv");
Path rel = Path.of("/a/b").relativize(Path.of("/a/b/c/d"));   // c/d
p.toFile(); file.toPath();                              // interop with java.io.File
```

### Small files: one-liners
```java
String text = Files.readString(p);                     // Java 11, UTF-8
List<String> lines = Files.readAllLines(p);
byte[] bytes = Files.readAllBytes(p);
Files.writeString(p, "hello\n");                       // create or truncate
Files.writeString(p, "more\n", StandardOpenOption.CREATE, StandardOpenOption.APPEND);
Files.write(p, lines);
```

> **Run it yourself: write a file, read it back, compute something.**
>
> ```java
> import java.io.*;
> import java.nio.charset.StandardCharsets;
> import java.nio.file.*;
> import java.util.*;
>
> public class Fio {
>     public static void main(String[] args) throws IOException {
>         Path file = Path.of("marks.csv");                         // in the current folder
>
>         List<String> rows = List.of("name,marks", "Asha,92", "Ravi,78", "Meena,85");
>         Files.write(file, rows);                                  // UTF-8, creates or overwrites
>         System.out.println("wrote " + Files.size(file) + " bytes");
>
>         int total = 0, count = 0;
>         try (BufferedReader in = Files.newBufferedReader(file)) {
>             String line = in.readLine();                          // skip the header
>             while ((line = in.readLine()) != null) {
>                 String[] parts = line.split(",");
>                 total += Integer.parseInt(parts[1]);
>                 count++;
>             }
>         }
>         System.out.printf("%d students, average %.2f%n", count, (double) total / count);
>
>         Files.writeString(file, "Kiran,64" + System.lineSeparator(), StandardOpenOption.APPEND);
>         System.out.println(Files.readAllLines(file).size() + " lines now");
>     }
> }
> ```
>
> ```text
> wrote 40 bytes
> 3 students, average 85.00
> 5 lines now
> ```
>
> The size says **40 bytes on Windows**, but 36 on Linux or macOS. `Files.write` ends every line with the platform's line separator: two bytes (`\r\n`) on Windows, one (`\n`) elsewhere. Other things to try:
> - `Files.readString(Path.of("missing.txt"))` throws `java.nio.file.NoSuchFileException: missing.txt`.
> - `"नमस्ते".getBytes(StandardCharsets.UTF_8).length` really is `18`.
> - `throws IOException` on `main` is the quick way to satisfy the checked exception (Part 23). Real code catches it or translates it.

These load everything into memory — fine for configs and small files, wrong for multi-GB logs.

### Large files: stream them
```java
try (Stream<String> lines = Files.lines(p)) {          // lazy; MUST be closed (holds the file open)
    long errors = lines.filter(l -> l.contains("ERROR")).count();
}

try (BufferedReader r = Files.newBufferedReader(p)) {
    String line;
    while ((line = r.readLine()) != null) { /* constant memory */ }
}

try (BufferedWriter w = Files.newBufferedWriter(out)) {
    for (Row row : rows) { w.write(row.toCsv()); w.newLine(); }
}
```

### File operations
```java
Files.exists(p); Files.isDirectory(p); Files.isReadable(p); Files.size(p);
Files.createDirectories(Path.of("out/reports"));       // like mkdir -p
Files.createFile(p);                                   // FileAlreadyExistsException if present
Files.copy(src, dst, StandardCopyOption.REPLACE_EXISTING);
Files.move(tmp, dst, StandardCopyOption.ATOMIC_MOVE);  // atomic rename on the same file system
Files.delete(p);                                       // NoSuchFileException if absent
Files.deleteIfExists(p);
Path tmp = Files.createTempFile("upload-", ".csv");
Files.getLastModifiedTime(p); Files.probeContentType(p);
```
`Files` methods throw specific, informative exceptions (`NoSuchFileException`, `AccessDeniedException`, `DirectoryNotEmptyException`) — much better than the old `File` API, whose `delete()`/`mkdir()` return `false` without saying why.

### Walking directories
```java
try (Stream<Path> files = Files.walk(Path.of("logs"))) {             // recursive, lazy — close it
    files.filter(Files::isRegularFile)
         .filter(f -> f.toString().endsWith(".log"))
         .forEach(this::archive);
}
try (Stream<Path> entries = Files.list(dir)) { ... }                // one level
try (DirectoryStream<Path> ds = Files.newDirectoryStream(dir, "*.{csv,json}")) { ... }   // glob
Files.find(root, 5, (path, attrs) -> attrs.size() > 10_000_000);   // with attributes
```
Deleting a directory tree: walk, sort in reverse (children before parents), delete each — or use `Files.walkFileTree` with a `SimpleFileVisitor`.

### Watching for changes
`WatchService` notifies about created/modified/deleted entries in a directory (used for hot-reloading config).

---

## 5. Safe Writing Patterns

**Atomic replace** — readers never see a half-written file:
```java
Path tmp = Files.createTempFile(target.getParent(), "report", ".tmp");
Files.writeString(tmp, content);
Files.move(tmp, target, StandardCopyOption.REPLACE_EXISTING, StandardCopyOption.ATOMIC_MOVE);
```
**Durability:** data written is in the OS page cache; to force it to disk use `FileChannel.force(true)` (or open with `StandardOpenOption.SYNC`/`DSYNC`) — needed only for things like write-ahead logs.

---

## 6. Exceptions and Resources

* Always use **try-with-resources** for streams, readers, `Files.lines`, `Files.walk`, `DirectoryStream`. Leaking file handles eventually yields `Too many open files`.
* `IOException` is checked; inside lambdas wrap it in `UncheckedIOException` (Part 32 §6).
* Don't use `File.exists()` followed by open (check-then-act race); just open and handle the exception.

---

## 7. Backend Perspective

* **Uploads (`MultipartFile`):** don't trust the client-supplied filename; generate your own name. Stream to storage with `file.transferTo(path)` or `file.getInputStream()` rather than `getBytes()` for big files. Limit sizes (`spring.servlet.multipart.max-file-size`).
* **Path traversal:** never build paths from user input without validation:
```java
Path base = Path.of("/srv/uploads").toAbsolutePath().normalize();
Path requested = base.resolve(userInput).normalize();
if (!requested.startsWith(base)) throw new SecurityException("Invalid path");   // blocks "../../etc/passwd"
```
* **Downloads:** stream with `ResponseEntity<Resource>` (`FileSystemResource`, `InputStreamResource`) or `StreamingResponseBody`, so large files don't sit in the heap.
* **Classpath resources** (inside the JAR) are not files: read them with `getClass().getResourceAsStream("/templates/x.txt")` or Spring's `ClassPathResource.getInputStream()` — `Path.of(...)`/`new File(...)` fails when running from a JAR.
* **Containers:** the container filesystem is ephemeral; persist files in object storage (S3/GCS) or mounted volumes.
* CSV parsing: use a library (OpenCSV, Apache Commons CSV, Jackson CSV) — `split(",")` breaks on quoted fields.

---

## 8. Interview Notes (Q&A)

**Q1: Byte streams vs character streams?** Byte streams handle raw bytes (binary data); character streams handle text, decoding/encoding with a charset. `InputStreamReader`/`OutputStreamWriter` bridge them.

**Q2: Why use buffered streams?** To reduce system calls by reading/writing in chunks; unbuffered single-byte I/O is very slow.

**Q3: What's the difference between `Files.readAllLines` and `Files.lines`?** The first loads all lines into a `List` (memory ∝ file size); the second returns a lazy stream that must be closed — suitable for large files.

**Q4: What happens if you forget to close a `BufferedWriter`?** Buffered data may never be written, and the file handle leaks.

**Q5: Why should `PrintWriter` be used carefully for files?** It never throws `IOException`; errors are only reported via `checkError()`.

**Q6: `java.io.File` vs `java.nio.file.Path`/`Files`?** `Path`/`Files` give informative exceptions, symbolic link and attribute support, atomic moves, directory streams, walking and watching; `File` is legacy.

**Q7: How do you prevent path traversal?** Resolve against a base directory, `normalize()`, and verify `startsWith(base)`.

**Q8: What's the default charset?** UTF-8 since Java 18 (JEP 400); before that, the platform's charset. Specify it explicitly anyway.

---

## 9. Quick Revision Summary
- Byte streams (binary) vs Readers/Writers (text + charset); decorators; close the outermost.
- Always buffer; `read(buf)` returns a count; flush/close writers; `PrintWriter` swallows errors.
- `Path.of`, `Files.readString/writeString` for small files; `Files.lines`/`newBufferedReader` for big ones (close them!).
- `Files.copy/move(ATOMIC_MOVE)/delete/createDirectories/walk/list`.
- UTF-8 default since Java 18; still be explicit.
- Backend: stream uploads/downloads, prevent path traversal, classpath resources aren't files.

## 10. References
- Oracle Java Tutorials: Basic I/O; File I/O (NIO.2)
- `java.nio.file.Files` Javadoc
- JEP 400 (UTF-8 by Default)
