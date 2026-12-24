# File I/O in Java and Spring Boot

## 1. What is File I/O in Java and Spring Boot

### What is it
- **File I/O (Input/Output)** is the way a program reads data from a source and writes data to a destination. In Java, that “source/destination” can be a file on disk, a network socket, memory buffer, or another stream. For file work specifically, Java provides two main API families:
  - **`java.io` (classic I/O):** stream-based, blocking APIs (`InputStream`/`OutputStream`, `Reader`/`Writer`, `File`).
  - **`java.nio.file` (NIO.2, since Java 7):** path- and file-system–oriented APIs (`Path`, `Files`, `FileSystem`, channels) with richer operations (copy/move, attributes, walking trees, watching directories).
- In **Spring Boot**, file I/O usually means handling files at the web/application boundary (upload/download), then using Java’s file APIs (or Spring abstractions like `Resource`) to store, read, and serve file content safely.

### What it helps in
- Persisting and exchanging data outside application memory (logs, reports, uploads, exports, configs).
- Moving data between systems (import/export CSV/JSON/PDF, backups).
- Serving user content (download an image/PDF) and accepting user content (upload a profile picture).

### What it does
- Opens a source/target (file, stream, channel).
- Reads bytes/characters from input.
- Transforms or validates data.
- Writes bytes/characters to output.
- Closes resources reliably (to avoid leaks and file locks).

### What it offers
- **Java (standard library):**
  - Low-level control: byte streams, character streams, buffered I/O, random access.
  - Modern file operations via `Files` (create/copy/move/delete/read/write, metadata, walking).
  - Interop with channels/buffers (`SeekableByteChannel`, `FileChannel`) for more advanced I/O.
- **Spring Boot / Spring MVC:**
  - Easy multipart upload binding with `MultipartFile`.
  - `Resource` abstraction for reading/serving files from filesystem, classpath, URLs, etc.
  - Configurable upload limits via `spring.servlet.multipart.*` properties.

## 2. File I/O Properties (Design Properties)

- **Stream-oriented vs Buffer/Channel-oriented**
  - `java.io` is stream-oriented: you read/write sequentially from a stream.
  - `java.nio` is buffer-oriented: data is read into a `Buffer` and processed; channels connect buffers to sources/sinks.
- **Blocking behavior (classic view)**
  - Traditional `java.io` streams are blocking (a read/write call waits until it completes).
  - NIO introduces channels/selectors for non-blocking I/O in networking; for everyday file operations, NIO.2 (`Path`/`Files`) is commonly used with a simpler API.
- **Abstraction level**
  - `File` (old) represents a pathname with limited capabilities and weaker error reporting.
  - `Path` + `Files` (NIO.2) separate the path representation from operations and provide richer, more consistent methods and exceptions.
- **Resource management**
  - I/O resources (streams/channels) must be closed. Java’s *try-with-resources* ensures deterministic cleanup.
- **Text vs Binary**
  - Binary data: `InputStream`/`OutputStream` (bytes).
  - Text data: `Reader`/`Writer` (characters) with an explicit charset (e.g., UTF-8) to avoid corruption.
- **Buffered vs Unbuffered**
  - Buffered wrappers (`BufferedInputStream`, `BufferedReader`, `BufferedWriter`) reduce expensive system calls by batching.
- **Atomicity and filesystem semantics**
  - Operations like move/copy can have options (`REPLACE_EXISTING`, atomic moves where supported). Behavior can depend on the filesystem.
- **Security boundaries (especially in web apps)**
  - Never trust user-supplied filenames/paths. Normalize and enforce that resolved paths stay inside an allowed root directory (path traversal defense).
- **Size/limits**
  - File size affects memory and time. Prefer streaming (copy stream-to-stream) over loading whole files into memory. Spring Boot exposes multipart size limits.

## 3. File I/O Assumptions & Expectations

- **Assumptions**
  - The application has permission to read/write the target location.
  - The path exists (or the code creates parent directories).
  - The file encoding is known when handling text (prefer UTF-8).
  - For uploads, the client sends `multipart/form-data` and the server enforces size/type rules.
- **Expectations (what you get when used correctly)**
  - Predictable read/write behavior with explicit error handling (`IOException` and its subclasses).
  - Safer resource handling (no leaked file descriptors) using try-with-resources.
  - Better portability and maintainability using `Path`/`Files` instead of string path hacks.
  - In Spring Boot, straightforward mapping of uploaded files to `MultipartFile` and easy file serving via `Resource` + HTTP headers.

## 4. How File I/O Works / Operates (Java + Spring Boot)

### 4.1 Core workflow (Java)
1. **Identify the path/source**: build a `Path` (NIO.2) or locate a resource.
2. **Open a stream/channel**: `Files.newInputStream`, `Files.newBufferedReader`, etc.
3. **Read/Write in chunks**: avoid loading large files fully into memory.
4. **Handle options**: create/truncate/append, copy/move options.
5. **Close the resource**: try-with-resources closes even on exceptions.
6. **Handle failures**: missing file, permissions, disk full, invalid path.

### 4.2 Java example: write then read a text file (NIO.2)
```java
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardOpenOption;
import java.util.List;

public class BasicFileIoExample {
    public static void main(String[] args) throws IOException {
        // Path represents a location in the filesystem (NIO.2 API).
        Path file = Path.of("demo-notes.txt");

        // Write text to the file using UTF-8.
        // CREATE creates the file if it does not exist.
        // TRUNCATE_EXISTING clears old content if the file already exists.
        Files.writeString(
                file,
                "Hello File I/O\nSecond line\n",
                StandardCharsets.UTF_8,
                StandardOpenOption.CREATE,
                StandardOpenOption.TRUNCATE_EXISTING
        );

        // Read the whole file back as a list of lines (convenient for small files).
        List<String> lines = Files.readAllLines(file, StandardCharsets.UTF_8);

        // Print each line to show what was read.
        for (String line : lines) {
            System.out.println(line); // Output goes to standard output.
        }
    }
}
```

### 4.3 Java example: copy a file using streams (safe for larger files)
```java
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardCopyOption;

public class CopyFileExample {
    public static void main(String[] args) throws IOException {
        // Source and target paths for the copy operation.
        Path source = Path.of("input.bin");
        Path target = Path.of("output.bin");

        // try-with-resources guarantees both streams are closed automatically.
        try (InputStream in = Files.newInputStream(source);
             OutputStream out = Files.newOutputStream(target)) {

            // Buffer holds chunks of bytes during copy (reduces overhead).
            byte[] buffer = new byte[8192];
            int bytesRead;

            // Read returns -1 when there is no more data.
            while ((bytesRead = in.read(buffer)) != -1) {
                // Write only the bytes that were actually read.
                out.write(buffer, 0, bytesRead);
            }
        }

        // Alternative one-liner using Files.copy (also efficient and clear).
        // Files.copy(source, target, StandardCopyOption.REPLACE_EXISTING);
    }
}
```

### 4.4 Spring Boot workflow (upload/download)
1. **Client sends multipart request** (`multipart/form-data`) with a file field.
2. **Spring MVC binds the file** to a `MultipartFile` parameter.
3. **Controller delegates to a storage service** (separation of concerns).
4. **Service validates and stores** the file (check empty, normalize path, prevent traversal, copy stream to destination).
5. **Download endpoint loads file as `Resource`** and returns it with `Content-Disposition`.
6. **Configure limits** with `spring.servlet.multipart.max-file-size` and `spring.servlet.multipart.max-request-size`.

### 4.5 Spring Boot example: minimal upload & download controller
```java
import java.io.IOException;
import java.io.InputStream;
import java.net.MalformedURLException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardCopyOption;

import org.springframework.core.io.Resource;
import org.springframework.core.io.UrlResource;
import org.springframework.http.HttpHeaders;
import org.springframework.http.ResponseEntity;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.multipart.MultipartFile;

@Controller
public class FileController {

    // Root directory where uploaded files will be stored.
    private final Path rootLocation = Path.of("upload-dir");

    @PostMapping("/upload")
    public ResponseEntity<String> handleFileUpload(@RequestParam("file") MultipartFile file) throws IOException {
        // Reject empty uploads early to avoid creating useless files.
        if (file.isEmpty()) {
            return ResponseEntity.badRequest().body("Empty file");
        }

        // Ensure the storage directory exists before saving.
        Files.createDirectories(rootLocation);

        // Use only the filename part and normalize to prevent path traversal (e.g. ../../etc/passwd).
        Path destination = rootLocation
                .resolve(Path.of(file.getOriginalFilename()).getFileName())
                .normalize()
                .toAbsolutePath();

        // Security check: destination must stay inside the root storage directory.
        if (!destination.getParent().equals(rootLocation.toAbsolutePath())) {
            return ResponseEntity.badRequest().body("Invalid file path");
        }

        // Copy the uploaded data stream to the target file; replace if it already exists.
        try (InputStream inputStream = file.getInputStream()) {
            Files.copy(inputStream, destination, StandardCopyOption.REPLACE_EXISTING);
        }

        // Return a simple success response.
        return ResponseEntity.ok("Uploaded: " + destination.getFileName());
    }

    @GetMapping("/files/{filename:.+}")
    public ResponseEntity<Resource> serveFile(@PathVariable String filename) throws MalformedURLException {
        // Resolve the requested file inside the storage root.
        Path file = rootLocation.resolve(filename).normalize();

        // Wrap the file as a Spring Resource so it can be returned in the HTTP response.
        Resource resource = new UrlResource(file.toUri());

        // If the file does not exist or is not readable, return 404.
        if (!resource.exists() || !resource.isReadable()) {
            return ResponseEntity.notFound().build();
        }

        // Tell the browser to download the file with the given filename.
        return ResponseEntity.ok()
                .header(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=\"" + resource.getFilename() + "\"")
                .body(resource);
    }
}
```

### 4.6 Spring Boot config example (upload limits)
```properties
# Limit a single uploaded file to 10 MB to protect memory/disk usage.
spring.servlet.multipart.max-file-size=10MB

# Limit the whole multipart request (all parts together) to 10 MB.
spring.servlet.multipart.max-request-size=10MB
```

## 5. File I/O Use Cases

- **Java (general):**
  - Read configuration or data files (JSON/CSV) at startup.
  - Write logs, reports, or exported data to disk.
  - Copy/move files during batch jobs or maintenance tasks.
  - Walk a directory tree to index or clean files.
- **Spring Boot (web/apps):**
  - User profile picture upload and later download/serve.
  - Import endpoint: accept a CSV file, parse it, store records in DB.
  - Export endpoint: generate a PDF/CSV and return it as a downloadable `Resource`.
  - Temporary storage before forwarding to object storage (S3, etc.).
- **When to use which API:**
  - Small text files: `Files.readString` / `Files.writeString`.
  - Large binary files: stream copy (`InputStream` -> `OutputStream`) or `Files.copy`.
  - Need metadata/tree walking/watch: `Files` + `Path` (NIO.2).
  - Web upload/download: Spring `MultipartFile` + `Resource` on top of Java NIO.2.

## 6. Pros & Cons

### Pros
- **Standard and available:** part of the JDK (no extra dependency for core file operations).
- **NIO.2 is expressive:** `Path`/`Files` cover common tasks (copy, move, attributes, walk) with clear APIs.
- **Streaming scales:** chunked I/O handles large files without loading everything into memory.
- **Spring integration:** `MultipartFile` and `Resource` simplify web file flows; properties make limits easy to configure.

### Cons / Downsides
- **Easy to misuse:** loading big files into memory (`readAllBytes`) can cause `OutOfMemoryError`.
- **Security risks:** path traversal, overwriting files, accepting dangerous file types if validation is missing.
- **Filesystem differences:** behavior (permissions, atomic moves, locking) can vary across OS/filesystems.
- **Blocking I/O costs threads:** for many concurrent large transfers, thread-per-request models can become a bottleneck (needs careful design).
- **Partial/failed operations:** without careful handling, you can leave corrupted/partial files (need temp files + atomic move patterns in robust systems).

## 7. Why We Needed File I/O (and why NIO.2 / Spring abstractions)

- **Core problem:** Programs are useless in isolation if they cannot read or persist data. RAM is temporary; files (and other I/O targets) provide durable storage and data exchange.
- **Why Java evolved beyond classic `java.io`:**
  - The old `File` API had limitations (poor error reporting, limited metadata/atomic operations, harder cross-platform handling).
  - Java 7 introduced **NIO.2** (`java.nio.file`) to provide a more comprehensive, modern file-system API with `Path`, `Files`, better exceptions, and features like directory walking and file watching.
- **Why Spring Boot adds abstractions:**
  - Raw servlet multipart handling is verbose and error-prone.
  - Spring MVC binds uploads to `MultipartFile` and provides `Resource` for consistent access/serving, so application code focuses on validation and storage policy rather than plumbing.

## References

- Oracle Java Tutorials (Java SE 8 tutorial, NIO.2): *File I/O (Featuring NIO.2)* — https://docs.oracle.com/javase/tutorial/essential/io/fileio.html
- Oracle Java Tutorials: *Reading, Writing, and Creating Files* — https://docs.oracle.com/javase/tutorial/essential/io/file.html
- Oracle Java Tutorials: *What Is a Path?* — https://docs.oracle.com/javase/tutorial/essential/io/path.html
- OpenJDK / Java SE 21 API: `java.nio.file.Files` — https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/Files.html
- OpenJDK / Java SE 21 API: `java.nio.file.Path` — https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/Path.html
- OpenJDK / Java SE 21 API: `java.nio.file` package summary — https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/package-summary.html
- Spring Guides (official): *Uploading Files* — https://spring.io/guides/gs/uploading-files
- Spring Boot Reference (multipart config properties): `spring.servlet.multipart.*` (Application Properties appendix) — https://docs.spring.io/spring-boot/appendix/application-properties/index.html#application-properties.web.spring.servlet.multipart.enabled
- Baeldung (practical overview, secondary): *Java NIO vs IO* — https://www.baeldung.com/java-io-vs-nio
