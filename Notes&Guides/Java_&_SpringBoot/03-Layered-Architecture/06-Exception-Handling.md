### Exception Handling

#### Introduction

**Exception handling** is the part of an application that decides what happens when something goes wrong — it catches a failure, decides whether it can be recovered, and turns it into either a retry, a fallback value, or a controlled response to the caller.

In a Spring Boot REST API there are **two separate layers** of it:

| Layer | Mechanism | Owner |
|---|---|---|
| Java language | `throw`, `try-catch`, `throws`, exception classes | the JVM compiler/runtime |
| Spring MVC (HTTP) | `@ExceptionHandler`, `@ControllerAdvice`, `HandlerExceptionResolver` | the framework |

The language layer decides *what* a failure is. The Spring layer decides *what HTTP response* that failure becomes.

**What it helps in**

- Keeping the "happy path" readable — the service method reads as a straight line of business steps, and failures leave through a single side door instead of through `if` checks on every line.
- Giving the client **one consistent error contract** instead of every endpoint inventing its own body shape.
- Hiding internals — a stack trace, a SQL error, or a class name must never reach a client.

**What it does**

1. **Detects** the failure (`throw new XxxException(...)`).
2. **Propagates** it up the call stack until something catches it.
3. **Translates** it into a status code + body (Spring's job on the HTTP boundary).

**What it offers**

- `@ExceptionHandler` — one method that handles one exception type.
- `@ControllerAdvice` / `@RestControllerAdvice` — makes those handler methods global instead of per-controller.
- `@ResponseStatus` — attaches a status code to an exception class or a handler method.
- `ResponseEntity` — full control over status + headers + body.
- `ResponseStatusException` — throw status + reason as a single object.
- `ProblemDetail` (RFC 9457) — the standard machine-readable error body.

> **Note:** validation failures are a *category* of exception, not a different mechanism. `@Valid` failing produces `MethodArgumentNotValidException`, which travels through exactly the same resolver chain described here. The validation-specific part lives in `[[07-Field-Validation-Error-Handling]]`.

---

#### Exception Handling Properties

The design properties — the things that define how exceptions behave, independent of Spring.

##### Exception Hierarchy

```
Throwable                        ← everything that can be thrown
├── Error                        ← JVM-level, do NOT catch (OutOfMemoryError, StackOverflowError)
└── Exception
    ├── RuntimeException         ← unchecked
    └── (everything else)        ← checked
```

Only `Throwable` subclasses can be thrown. `Error` signals the JVM is in a state your code cannot fix, so catching it is almost always wrong.

##### Checked vs Unchecked

**The only real difference:**

- **Checked** → the method declares `throws` → Java **forces** you to handle it at compile time.
- **Unchecked** → no declaration → Java stays silent, it crashes at **runtime** if it triggers.

| | Checked | Unchecked |
|---|---|---|
| Extends | `Exception` | `RuntimeException` |
| Java forces handling? | ✅ Yes | ❌ No |
| When it fails | Compile time | Runtime |
| Fault | Outside world (file, db, network) | Your code (bad index, null, bad id) |

##### Checked Exception

```java
// declared on the method signature — every caller is forced by the compiler to deal with it
private int findIndexById(String id) throws NoContactException {
    return list.stream()
        .findFirst()
        .orElseThrow(() -> new NoContactException()); // fail here, propagate to the caller
}

// the caller has no choice: it MUST catch it or declare it too
try {
    Contact contact = contactService.getContactById(id);   // may throw the checked exception
    return new ResponseEntity<>(contact, HttpStatus.OK);   // happy path
} catch (NoContactException e) {
    return new ResponseEntity<>(HttpStatus.NOT_FOUND);     // 404
}
```

Checked exceptions are for **recoverable external failures** — the caller can realistically do something else (retry, use a fallback, ask the user for another input).

##### Unchecked Exception

```java
// extends RuntimeException — no throws declaration needed anywhere in the chain
public class ContactNotFoundException extends RuntimeException {
    public ContactNotFoundException(String id) {
        super("The id '" + id + "' does not exist"); // message travels with the object
    }
}

// just throw it — no try-catch required by the compiler
.orElseThrow(() -> new ContactNotFoundException(id));
```

Unchecked exceptions are for **programming and business rule violations** — "this id should exist but does not" is not a recoverable condition for the caller of that method.

##### Propagation

An exception travels **up** the call stack until it either hits a `catch` that matches its type (or a supertype), or reaches the top of the thread.

- Catching a supertype (`catch (Exception e)`) swallows every subtype — useful at the outer boundary, dangerous in the middle of business logic.
- `throw e;` inside a `catch` block **rethrows** while keeping the original object; `throw new RuntimeException(e);` **wraps** it and preserves the original as `cause`.
- Spring's exception matching also walks the `cause` chain, so wrapping does not hide the real type from a handler (Spring Framework 5.3+ matches at arbitrary cause depth).

##### Translation

An exception has no HTTP meaning. Something must map:

```
ContactNotFoundException   → 404 NOT FOUND
PromptTooShortException    → 400 BAD REQUEST
DuplicateEmailException    → 409 CONFLICT
anything unhandled         → 500 INTERNAL SERVER ERROR
```

Where that mapping lives is the entire design decision of this topic.

##### Scope

| Scope | Mechanism | Applies to |
|---|---|---|
| Local | `@ExceptionHandler` inside a `@Controller` | that controller only |
| Global | `@ExceptionHandler` inside `@ControllerAdvice` | every controller by default, or a package slice via `basePackages` |
| No handler | nothing matches | the resolver chain returns `null`, the exception bubbles to the servlet container → `/error` |

##### Precedence

`@ExceptionHandler` methods in the **same controller** are checked before any `@ControllerAdvice`. Among several advices, `@Order` decides. Among several matching methods, the **closest** type in the hierarchy wins (`ExceptionDepthComparator`).

##### Payload

An error body is a contract with the frontend. Minimum useful shape:

```json
{
  "timestamp": "08-12-2026 09:14:02",
  "status": 400,
  "error": "Bad Request",
  "message": "Request validation failed",
  "fieldErrors": { "userPrompt": "Prompt is too short" }
}
```

The `status` field inside the body is **duplicate information** (the HTTP status line already carries it) but it is what makes logged bodies and frontend handling self-describing.

---

#### Assumptions & Expectations

What you are allowed to rely on once this is set up.

**Expectations (you can rely on these):**

- **Exactly one** resolver handles a given exception. Once a resolver returns a non-`null` result, the chain stops.
- An exception thrown from a **controller method, a service called by it, or an argument resolver** (like `@Valid` failing) is seen by the chain — it all happens inside `DispatcherServlet`.
- A handler returning `ResponseEntity<T>` decides the status itself; a handler returning a bare object inherits the status from `@ResponseStatus` (or `200` if absent).
- `@RestControllerAdvice` is `@ControllerAdvice` **plus** `@ResponseBody`, so the return value is serialized by `HttpMessageConverter` (Jackson → JSON) instead of being resolved as a view name.
- An exception that **no** resolver handles bubbles out of `DispatcherServlet`; the servlet container then does an `ERROR` dispatch to `/error`, which Spring Boot maps to `BasicErrorController`.

**Non-expectations (it does NOT do these):**

- It does **not** catch exceptions thrown in a `Filter` or a `HandlerInterceptor`'s `preHandle` before the handler — those are outside the `try` that `DispatcherServlet` wraps around handler invocation. They end up in `/error` with no advice involvement.
- It does **not** make the app correct. It converts failure into a response; it cannot undo a half-written transaction.
- It does **not** guarantee `500` is never returned — any exception with no matching handler still produces one.
- It does **not** transport the stack trace to the client by design. If you need it in dev, that is a *logging* concern (or `spring.web.error.include-stacktrace`), not a handler return value.

---

#### How Exception Handling Works

##### The Request Path

```
Request
  ↓
DispatcherServlet.doDispatch
  ├─ handler mapping              → which controller method
  ├─ argument resolution          → read body, and @Valid runs HERE
  ├─ handler method invocation    → your controller + service code runs HERE
  │     any exception thrown here is caught by DispatcherServlet
  ↓
DispatcherServlet.processHandlerException
  ↓
HandlerExceptionResolverComposite   (tries each resolver in order)
  ├─ 1. ExceptionHandlerExceptionResolver   → @ExceptionHandler / @ControllerAdvice
  ├─ 2. ResponseStatusExceptionResolver     → @ResponseStatus / ResponseStatusException
  ├─ 3. DefaultHandlerExceptionResolver     → standard Spring MVC exceptions → status codes
  ↓ (all returned null → unresolved)
rethrow → servlet container ERROR dispatch → /error → BasicErrorController
```

The `HandlerExceptionResolver` contract is three-valued:

| Return | Meaning |
|---|---|
| `ModelAndView` | handled, render this view |
| empty `ModelAndView` | handled here, response already written |
| `null` | not mine — pass to the next resolver |

This is exactly why an `@ExceptionHandler` wins over everything else: nothing runs before it.

##### Resolver Registry (official table)

| `HandlerExceptionResolver` | What it handles |
|---|---|
| `SimpleMappingExceptionResolver` | maps exception class names to error *view* names (server-rendered pages) |
| `DefaultHandlerExceptionResolver` | built-in Spring MVC exceptions → status codes |
| `ResponseStatusExceptionResolver` | `@ResponseStatus`-annotated exceptions and `ResponseStatusException` |
| `ExceptionHandlerExceptionResolver` | invokes `@ExceptionHandler` methods in `@Controller` / `@ControllerAdvice` |

##### How `ExceptionHandlerExceptionResolver` Finds Your Method

1. Look inside the **controller** that failed (`ExceptionHandlerMethodResolver` per controller type).
2. Look inside every **advice** bean, ordered by `@Order` / `Ordered`.
3. Build the candidate list by matching the thrown type **and its causes**.
4. Sort candidates by depth (`ExceptionDepthComparator`) so `ContactNotFoundException` beats a handler for `RuntimeException`.

A handler can also **decline** an exception by rethrowing it; Spring then continues down the chain as if the handler never matched.

##### From Try-Catch to `@ControllerAdvice`

```
[Service Class] orElseThrow(() -> new ContactNotFoundException(id))
        ↓
[Spring Internals] DispatcherServlet catches it
        ↓
[Spring Internals] ExceptionHandlerExceptionResolver scans @ControllerAdvice beans
        ↓
[GlobalExceptionHandler] handleContactNotFoundException(ex) is invoked
        ↓
[GlobalExceptionHandler] returns ResponseEntity → status + JSON body
        ↓
client
```

The alternative — the same `try-catch` copy-pasted into every controller method — produces exactly the same response but duplicates the mapping N times and lets one forgotten endpoint leak a `500`.

##### Working Example (global advice, `@ResponseStatus` style)

```java
package com.rahq.promptineer.Exceptions;

import java.util.HashMap;
import java.util.Map;

import org.springframework.http.HttpStatus;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestControllerAdvice;

// @RestControllerAdvice = @ControllerAdvice + @ResponseBody
//   → applies to every controller
//   → return value is serialized to JSON instead of treated as a view name
@RestControllerAdvice
public class GlobalExceptionHandler {

    // @ResponseStatus sets the HTTP status line of the response (400)
    // @ExceptionHandler names the exact exception type this method owns
    //   → this method runs instead of the DefaultHandlerExceptionResolver
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public Map<String, String> handleValidationErrors(MethodArgumentNotValidException ex) {

        // one entry per field, field name → message
        Map<String, String> errors = new HashMap<>();

        // getBindingResult() is the report card produced by @Valid
        // getFieldErrors() gives only the field-level violations
        ex.getBindingResult().getFieldErrors().forEach(error ->
            // merge() instead of put(): one field can break several constraints
            // (@NotEmpty AND a custom word-count constraint on userPrompt)
            // put() would silently keep only the last message
            errors.merge(error.getField(), error.getDefaultMessage(), (a, b) -> a + "; " + b)
        );

        // the returned Map is serialized by Jackson; the Map itself has no status,
        // so the 400 comes from @ResponseStatus above
        return errors;
    }
}
```

Resulting response for `{"userPrompt":"too short"}`:

```json
{
  "userPrompt": "Prompt is too short"
}
```

##### Alternative Style (`extends ResponseEntityExceptionHandler`)

```java
// extends a Spring base class that ALREADY handles all standard MVC exceptions.
// You override one method instead of declaring @ExceptionHandler for each exception.
@RestControllerAdvice
public class ApplicationExceptionHandler extends ResponseEntityExceptionHandler {

    // fixed signature from the parent class — the framework calls it
    @Override
    protected ResponseEntity<Object> handleMethodArgumentNotValid(
            MethodArgumentNotValidException ex,
            HttpHeaders headers,      // headers Spring would have produced
            HttpStatusCode status,    // 400, decided by the framework
            WebRequest request) {

        // getAllErrors() = field errors + global (object-level) errors
        // getAllErrors() vs getFieldErrors(): use the former when a constraint
        // lives on the class instead of on a single field
        List<String> messages = new ArrayList<>();
        ex.getBindingResult().getAllErrors().forEach(error ->
                messages.add(error.getDefaultMessage())); // the annotation's message= value

        // returning ResponseEntity keeps explicit control of status + body
        return new ResponseEntity<>(messages, HttpStatus.BAD_REQUEST);
    }
}
```

> **Difference in one line:** `@ExceptionHandler` is *opt-in per exception type*; `extends ResponseEntityExceptionHandler` is *opt-out* — you inherit handlers for ~15 standard MVC exceptions and override only what you dislike.

##### The Fallback (`/error`)

If nothing handles the exception:

```properties
# Default Spring Boot behavior when no @ExceptionHandler matched.
# /error is served by BasicErrorController: JSON for API clients, HTML "whitelabel" page for browsers.
spring.web.error.path=/error
spring.web.error.whitelabel.enabled=true

# What the fallback body is allowed to contain.
# include-message=never is the default → the body has status/error/path but NO message,
# which is why an unhandled exception looks like a silent 400/500.
spring.web.error.include-message=never
spring.web.error.include-stacktrace=never
spring.web.error.include-binding-errors=never
```

---

#### Use Cases

##### When a Custom Exception Is the Right Tool

| Situation | Exception | Status |
|---|---|---|
| Entity looked up by id does not exist | `ContactNotFoundException` | 404 |
| Request body breaks a constraint | `MethodArgumentNotValidException` (framework) | 400 |
| Business rule says the operation is illegal now | `PromptTooShortException` | 400 |
| Unique field already taken | `DuplicateEmailException` | 409 |
| Caller is not authenticated / not allowed | `AuthenticationException` / `AccessDeniedException` | 401 / 403 |
| Mandatory downstream service is down | `ServiceUnavailableException` | 503 |
| Anything you did not anticipate | no handler → `/error` | 500 |

##### When It Is the Wrong Tool

- **Expected outcomes.** `findById` returning `Optional.empty()` is not exceptional; converting it to an exception just to use the handler is control flow dressed as error handling.
- **Retry logic.** A `try-catch` *around the failing call* is correct for retry/fallback, because the handler runs after the method has already unwound — it cannot retry anything.
- **Resource cleanup.** That belongs to `try-with-resources` / `finally`, not to a global advice.
- **Filters and interceptors.** As noted in Assumptions, the advice never sees them.
- **Validators.** Throwing out of `ConstraintValidator#isValid` is a documented anti-pattern — see the last section.

##### Typical Layered Placement

```
Controller   → no try-catch at all; just calls the service
Service      → throws domain exceptions when a business rule is broken
Repository   → lets persistence exceptions escape (or the service translates them)
Advice       → the only place that knows about HTTP status codes
```

---

#### Pros & Cons

| | Details |
|---|---|
| ✅ Single contract | One body shape and one status mapping for the whole API |
| ✅ No duplication | No `try-catch` per endpoint |
| ✅ Clean layers | Service layer throws domain exceptions; it never imports `HttpStatus` |
| ✅ Testable | The advice can be tested with `MockMvc` independently of business logic |
| ✅ Central logging | One place to log the exception once, with full context |
| ❌ Hidden flow | Reading the controller no longer tells you what can fail |
| ❌ Over-broad handlers | A `@ExceptionHandler(Exception.class)` quietly turns bugs into `500`-with-nice-JSON and hides them during development |
| ❌ Coupling to Spring | Advice + annotations tie the error strategy to the framework; `@ResponseStatus` even ties the *exception class* to HTTP, so a non-web caller inherits a meaningless status |
| ❌ Order sensitivity | With several advices, `@Order` becomes load-bearing and easy to break silently |

---

#### Why We Needed Exception Handling

**The original problem.** Early C-style APIs returned error codes that callers were free to ignore. Java's first answer (1996) was **checked exceptions**: if a method declared `throws`, the compiler forced every caller to deal with it. That solved "ignored errors" but produced the opposite problem — deep `throws` chains, wrapper classes, and `try-catch` noise in code that had nothing to do with the failure.

**The correction.** `RuntimeException` existed from the start, but Java's own libraries (and JPA, JDBC, most of the platform) still used checked exceptions. Spring made the opposite choice for its own APIs: `DataAccessException`, `JdbcTemplate`, and later `WebClient` all throw **unchecked** exceptions, so business code is not forced to catch what it cannot fix.

**The web problem.** Even with good exception types, every servlet-era controller ended up with the same `try-catch` returning the same JSON. Spring's answer was progressive:

| Version | Addition | What it solved |
|---|---|---|
| Spring 2.5 | `@ExceptionHandler` on a controller | error mapping without an XML `HandlerExceptionResolver` bean |
| Spring 3.2 | `@ControllerAdvice` | the same mapping, globally, instead of per controller |
| Spring 5.0 | `ResponseStatusException` | throw status + reason in one object, no custom class needed |
| Spring 6.0 | `ProblemDetail` / RFC 9457 | one *standard* error body instead of a hand-rolled one |

**The standard.** RFC 7807 (2016) defined `application/problem+json`; it was superseded by **RFC 9457** in 2023. Spring Boot exposes it behind `spring.mvc.problemdetails.enabled`, and in Boot 4.2 that property defaults to **`false`** — which is why a stock Boot app returns a generic 400 with no per-field messages until you either enable it or write an advice.

---

#### References

- Spring Framework — Exceptions (`@ExceptionHandler`, cause matching, `ExceptionDepthComparator`): https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-exceptionhandler.html
- Spring Framework — Controller Advice (`@ControllerAdvice`, `basePackages`, ordering): https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-advice.html
- Spring Framework — `HandlerExceptionResolver` chain and the `/error` container dispatch: https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet/exceptionhandlers.html
- Spring Framework — Error Responses / RFC 9457 `ProblemDetail`: https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-rest-exceptions.html
- Spring Boot — Error Handling (`/error`, `spring.web.error.*`, `spring.mvc.problemdetails.enabled`): https://docs.spring.io/spring-boot/reference/web/servlet.html#web.servlet.spring-mvc.error-handling
- Spring Boot — Common Application Properties (defaults for every `spring.web.error.*` key): https://docs.spring.io/spring-boot/appendix/application-properties/index.html
- `@ResponseStatus` Javadoc: https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/ResponseStatus.html
- `ResponseStatusException` Javadoc: https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/server/ResponseStatusException.html
- `ResponseEntityExceptionHandler` Javadoc: https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/servlet/mvc/method/annotation/ResponseEntityExceptionHandler.html
- Jakarta Bean Validation 3.1 specification (`ConstraintValidator` contract): https://jakarta.ee/specifications/bean-validation/3.1/jakarta-bean-validation-spec-3.1.html
- Hibernate Validator — Custom Constraints (`isValid` must be thread-safe): https://docs.jboss.org/hibernate/stable/validator/reference/en-US/html_single/#validator-customconstraints
- RFC 9457 — Problem Details for HTTP APIs: https://www.rfc-editor.org/rfc/rfc9457.html
- Java `Throwable` Javadoc (checked vs unchecked, `Error` semantics): https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Throwable.html

---

#### How to Make a Custom Exception

A custom exception exists for one reason: to give a *named* failure that both the service layer and the handler can agree on.

##### Step 1 — Choose Checked or Unchecked

| Pick | When |
|---|---|
| **Unchecked** (`extends RuntimeException`) | business rule broken, entity missing, invalid state — the default in Spring code |
| **Checked** (`extends Exception`) | crossing a boundary where the caller genuinely can recover (a library API used outside Spring) |

Reason for the default: with unchecked, the service method signature stays clean, and the failure still reaches the `@ControllerAdvice` because Spring's resolver chain does not care about `throws` declarations.

```java
// UNCHECKED — no throws clause anywhere, still caught by the advice
//   "extends RuntimeException" is the whole mechanism: nothing else makes it unchecked
public class PromptTooShortException extends RuntimeException {

    // pass the human-readable reason up to Throwable.message
    //   → ex.getMessage() returns exactly this string in the handler
    public PromptTooShortException(int minimumWords) {
        super("Prompt must contain at least " + minimumWords + " words");
    }
}
```

##### Step 2 — Add Machine-Readable Data (Optional but Useful)

The message is for humans; a **code** is for the frontend to branch on without parsing English.

```java
public class PromptTooShortException extends RuntimeException {

    // stable, language-independent identifier the frontend can switch on
    private final String errorCode;

    public PromptTooShortException(int minimumWords) {
        super("Prompt must contain at least " + minimumWords + " words");
        this.errorCode = "PROMPT_TOO_SHORT"; // never translated, never formatted
    }

    // plain getter — Jackson or the handler reads it
    public String getErrorCode() {
        return errorCode;
    }
}
```

> Keep the human message in `message` and the stable identifier in its own field. Do not encode both into one string and split it later.

##### Step 3 — Throw It Where the Rule Is

```java
@Service
public class PromptService {

    public String enhance(String userPrompt) {

        // the rule is checked where the data is, NOT in the controller
        //   → the controller stays free of business decisions
        if (userPrompt == null || userPrompt.trim().split("\\s+").length < 5) {
            throw new PromptTooShortException(5); // unchecked → no throws clause needed
        }

        return callModel(userPrompt);
    }
}
```

```java
@RestController
public class PromptController {

    private final PromptService promptService;

    public PromptController(PromptService promptService) {
        this.promptService = promptService;
    }

    @PostMapping("/enhancePrompt")
    public ResponseEntity<String> enhance(@Valid @RequestBody UserPromptRequestDTO dto) {

        // NO try-catch here — the exception leaves through the advice
        // wrapping this in try-catch would duplicate the mapping per endpoint
        return ResponseEntity.ok(promptService.enhance(dto.getUserPrompt()));
    }
}
```

##### Step 4 — Map It to a Status: Two Options

**Option A — `@ResponseStatus` on the exception class.** Zero handler code, handled by `ResponseStatusExceptionResolver` (resolver #2).

```java
// the status lives WITH the exception → any throw site is automatically a 400
// trade-off: the exception class now imports Spring's HTTP types, so a non-web caller inherits it
@ResponseStatus(HttpStatus.BAD_REQUEST)
public class PromptTooShortException extends RuntimeException {
    public PromptTooShortException(int minimumWords) {
        super("Prompt must contain at least " + minimumWords + " words");
    }
}
```

**Option B — `@ExceptionHandler` in the advice.** Full control over body, headers, logging.

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    // matches the exact type (and subclasses); @ResponseStatus is not needed here
    // because ResponseEntity carries the status explicitly
    @ExceptionHandler(PromptTooShortException.class)
    public ResponseEntity<ErrorResponse> handlePromptTooShort(PromptTooShortException ex) {

        // build the same body shape used for validation errors, so clients see ONE contract
        ErrorResponse body = new ErrorResponse(ex.getMessage());

        // 400 + JSON body
        return ResponseEntity.badRequest().body(body);
    }
}
```

> **Precedence warning:** if the exception is *both* annotated with `@ResponseStatus` *and* handled by an advice, the **advice wins** — `ExceptionHandlerExceptionResolver` runs before `ResponseStatusExceptionResolver`. A mismatch between the two (400 on the class, 409 in the handler) means the class annotation silently does nothing.

##### Step 5 — Give It a Body

```java
public class ErrorResponse {

    // what failed, for the human reading the JSON
    private String message;

    // formatted instead of raw ISO so clients do not need a date parser
    @JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "dd-MM-yyyy hh:mm:ss")
    private LocalDateTime timestamp;

    public ErrorResponse(String message) {
        this.message = message;
        // set at construction so every error is stamped at the moment it is reported
        this.timestamp = LocalDateTime.now();
    }
}
```

```json
{
  "message": "Prompt must contain at least 5 words",
  "timestamp": "08-12-2026 09:14:02"
}
```

##### Step 6 — Verify It End to End

```bash
# send a body that breaks the business rule
curl -i -X POST http://localhost:8080/enhancePrompt \
  -H "Content-Type: application/json" \
  -d '{"userPrompt":"too short"}'
```

Expected: status line `HTTP/1.1 400`, `Content-Type: application/json`, body = the `ErrorResponse` JSON above. If you get `500`, no resolver matched — check the exact class in `@ExceptionHandler` and that the advice class is in a scanned package.

##### Pitfalls (each one costs a debugging session)

- **Do not throw from `ConstraintValidator#isValid`.** Two hard reasons:
  1. Your `try-catch` in the controller can never see it — `@Valid` runs inside `MethodArgumentNotValidException`'s argument resolver, *before* the controller method is invoked. The controller frame is not on the stack.
  2. Hibernate Validator catches any `RuntimeException` from `isValid` and rethrows `jakarta.validation.ValidationException` with the message `Unexpected exception during isValid call.` — your type and message are demoted to `cause`, the `BindingResult` stays empty, and the remaining constraints are never evaluated. A clean `400` becomes a `500`.

  Correct signal from a validator is `return false;`.

- **Do not catch `Exception` in the advice without logging.** `@ExceptionHandler(Exception.class)` is a fine safety net only if it logs the throwable first; otherwise every bug becomes an indistinguishable `500`.

- **Do not put `@ResponseStatus` on a class you also map in an advice.** See the precedence warning in Step 4.

- **Do not use `Map<String, String>` with `put()` for field errors.** When one field breaks two constraints, the second `put()` overwrites the first; use `merge()` or `Map<String, List<String>>`.

- **Do not let the exception constructor do work.** It runs on the failure path; throwing from a constructor of the exception itself replaces the original error with a new one.
