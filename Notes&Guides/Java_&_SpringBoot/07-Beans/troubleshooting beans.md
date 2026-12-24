# Troubleshooting Beans

> Companion to [[Notes&Guides/Java_&_SpringBoot/07-Beans/introduction]]. This file is symptom-first: you see an error, you find it in the map, you apply the exact fix.
> It covers the three questions you asked:
> 1. When do I use `@Autowired`?
> 2. When do I add a `@Configuration` / `@Bean` file?
> 3. When do I create the object inside the class (like `builder.build()` in `controllerAi`)?

---

## 0. How to track down a bean problem (the exact procedure)

Do not guess. Follow the same order every time.

### Step 1 — Read the exception type, not just the message

| Exception                          | What it means                                                       |
| ---------------------------------- | ------------------------------------------------------------------- |
| `NoSuchBeanDefinitionException`    | no bean definition matches the required type                        |
| `NoUniqueBeanDefinitionException`  | more than one bean matches, and no `@Primary`/`@Qualifier` decides  |
| `UnsatisfiedDependencyException`   | a bean was found but one of its dependencies could not be satisfied |
| `BeanCreationException`            | the bean was found, but its creation method/constructor threw       |
| `BeanCurrentlyInCreationException` | circular dependency while creating beans                            |
| `BeanDefinitionOverrideException`  | two definitions with the same name, and overriding is disabled      |
| `BeanNotOfRequiredTypeException`   | a bean exists with that name, but its type does not match           |

### Step 2 — Extract the exact injection point from the message

The message names the class and the constructor parameter:

```
// Startup error copied from the application log:
Parameter 0 of constructor in com.rahq.promptineer.ServiceImp.SendMessagesServiceimp
required a bean of type 'org.springframework.ai.chat.client.ChatClient' that could not be found.
```

That gives you four facts:

1. Who needs it: `SendMessagesServiceimp`.
2. How it is injected: constructor parameter 0.
3. What type is required: `ChatClient`.
4. What is missing: a definition of that type.

### Step 3 — Decide where the type should come from

Ask one question: **is this class mine or third-party?**

| Type                                                                             | Registration                                                                      |
| -------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| My class (`GradeService`, `GradeRepository`, `GradeController`)                  | stereotype annotation (`@Service`, `@Repository`, `@Controller`) + component scan |
| Third-party class (`ChatClient`, `ModelMapper`, `RestClient`, `PasswordEncoder`) | `@Bean` method in a `@Configuration` class                                        |
| Value/DTO/entity                                                                 | neither; create with `new` per call                                               |

### Step 4 — Check whether the definition actually exists

Three ways, from fastest to deepest:

```bash
# 1. Startup condition report: shows which auto-configurations matched and why.
./mvnw spring-boot:run -Dspring-boot.run.arguments=--debug
```

```properties
# 2. Same report via properties (useful in IDE run configurations).
debug=true
```

```java
// 3. Runtime check: list bean names for a type, without starting a debugger.
@Autowired
ApplicationContext context;

boolean exists = context.getBeanNamesForType(ChatClient.class).length > 0;
System.out.println("ChatClient bean present: " + exists);

// Print every bean of a type (empty map = no bean of that type).
System.out.println(context.getBeansOfType(ChatClient.class));
```

If you use Actuator, expose the endpoints:

```properties
# Actuator endpoints for bean and condition inspection.
management.endpoints.web.exposure.include=beans,conditions
```

```bash
# List every bean in the running application as JSON.
curl http://localhost:8080/actuator/beans

# Show the condition evaluation report as JSON.
curl http://localhost:8080/actuator/conditions
```

### Step 5 — Decide which of the four root causes applies

```
Bean missing?
├── 1. No definition at all
│      → my class: add stereotype + check package
│      → third-party: add @Bean
│
├── 2. Definition exists but is conditional and the condition failed
│      → read --debug conditions report, fix property/class/bean condition
│
├── 3. Definition exists but the type does not match
│      → interface vs implementation, generic type, proxy type, @Qualifier
│
└── 4. Definition exists but creation failed
       → read the cause chain: constructor threw, dependency missing, bad property
```

### Step 6 — Only then apply a fix

| Symptom in the log | Exact fix |
|---|---|
| `required a bean of type 'X' that could not be found` | register `X` (stereotype if yours, `@Bean` if third-party), or inject the builder/factory that can create it |
| `No qualifying bean of type 'X'` | same as above |
| `expected single matching bean but found 2` | add `@Primary` to one, or `@Qualifier("name")` at the injection point |
| `Requested bean is currently in creation` | break the cycle: move logic, use a setter, or `@Lazy` as a last resort |
| `BeanDefinitionOverrideException` | rename one bean, or enable overriding only if you truly need it |
| `@Autowired` field is `null` | the class was created with `new`, so Spring never processed it; make it a bean or inject it |
| Bean exists but `@Transactional`/`@Cacheable` does nothing | call through the proxy, not via self-invocation |
| `BeanNotOfRequiredTypeException` | inject the interface type, not a concrete class that is JDK-proxied |

---

## 1. Problem: When do I use `@Autowired`?

### What `@Autowired` actually does

`@Autowired` is a marker read by `AutowiredAnnotationBeanPostProcessor`. That post-processor is a `BeanPostProcessor` that runs while Spring creates a bean. It resolves each injection point by type and injects the matching bean.

It does **not** create a bean. It does **not** register a class. It only fills a dependency inside an object that Spring is already creating.

### Use `@Autowired` when

| Situation | Example |
|---|---|
| Field injection | `@Autowired private GradeRepository repo;` |
| Setter injection | `@Autowired public void setRepo(GradeRepository repo)` |
| More than one constructor, and you must choose one | `@Autowired public GradeService(GradeRepository repo)` |
| Optional dependency | `@Autowired(required = false)` or `Optional<X>` or `ObjectProvider<X>` |
| Multiple candidates plus a qualifier | `@Autowired @Qualifier("primaryRepo") GradeRepository repo` |
| JSR-330 style | `@Inject` works the same way in Spring |

### Do **not** use `@Autowired` when

| Situation | Why |
|---|---|
| Single constructor | Spring uses it automatically since 4.3; the annotation is redundant |
| The class is not a Spring bean | the post-processor never runs, so the field stays `null` |
| Static field | Spring does not inject static fields |
| You are creating the object with `new` | `new` bypasses the container entirely |
| You need to register a third-party class | `@Autowired` injects; it does not define beans |

### Code: correct and incorrect

```java
@Service
public class GradeService {

    private final GradeRepository repository;

    // Correct: one constructor, no @Autowired required.
    // Spring sees the single constructor and injects GradeRepository.
    public GradeService(GradeRepository repository) {
        this.repository = repository;
    }
}
```

```java
public class GradeService {

    @Autowired
    private GradeRepository repository; // WRONG: this class is not a bean.
    // Spring never creates it, so repository stays null and you get a NullPointerException.
}
```

```java
@Service
public class GradeService {

    private final GradeRepository repository;

    // Correct: two constructors exist, so @Autowired selects this one.
    @Autowired
    public GradeService(GradeRepository repository) {
        this.repository = repository;
    }

    public GradeService() {
        this.repository = null; // Fallback constructor, not used for injection.
    }
}
```

### The null-field rule

If an `@Autowired` field is `null`, the cause is almost always one of these:

1. You created the object with `new`.
2. The class is not annotated with a stereotype.
3. The class is outside the component-scan package.
4. The class is abstract or not instantiable.
5. You used `@Autowired` on a static field.

The fix is not "add more `@Autowired`". The fix is to make the object a bean, or to pass the dependency through the constructor.

---

## 2. Problem: When do I add a `@Configuration` / `@Bean` file?

### The decision

| Your situation                                                  | Use                                                       |
| --------------------------------------------------------------- | --------------------------------------------------------- |
| The class is yours and has a no-arg (or injectable) constructor | `@Component` / `@Service` / `@Repository` / `@Controller` |
| The class is third-party and you cannot edit it                 | `@Bean` method in `@Configuration`                        |
| You need a configured instance built by a builder               | `@Bean` method                                            |
| You need to choose an implementation at runtime                 | `@Bean` method with a condition or factory logic          |
| You need a destroy method or custom init                        | `@Bean(initMethod = ..., destroyMethod = ...)`            |
| You need to register the same type twice with different names   | two `@Bean` methods                                       |
| The class is a DTO/entity/value                                 | neither; use `new` or let Jackson/JPA create it           |

### Minimum shape

```java
package com.rahq.promptineer.Config;

import org.modelmapper.ModelMapper;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration // Declares this class as a bean-definition source; it is itself a bean.
public class ModelMapperConfig {

    @Bean // Method name "modelMapper" becomes the bean name; return type is the bean type.
    public ModelMapper modelMapper() {
        return new ModelMapper(); // The container now owns this instance and can inject it.
    }
}
```

### The same pattern for `ChatClient`

```java
package com.rahq.promptineer.Config;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration // Scanned because it is under com.rahq.promptineer.
public class ChatClientConfig {

    @Bean
    public ChatClient chatClient(ChatClient.Builder builder) {
        // The parameter is resolved by Spring: ChatClient.Builder is auto-configured.
        // The returned ChatClient is registered as a bean and can be injected anywhere.
        return builder.build();
    }
}
```

### Rules that prevent most `@Bean` mistakes

1. `@Bean` goes on a **method**, not a class.
2. The method must be inside a `@Configuration` class (or a `@Component`, but then it is "lite mode").
3. The bean name defaults to the method name. Use `@Bean("customName")` to change it.
4. The method parameters are dependencies; Spring injects them.
5. Calling one `@Bean` method from another works only in full `@Configuration` mode (CGLIB proxy). In lite mode it creates a new object.
6. `@Bean` methods should not be `private`; package-private or public is fine.
7. Static `@Bean` methods are allowed and are used for `BeanFactoryPostProcessor` definitions.
8. A `@Bean` method can throw; Spring wraps the failure in `BeanCreationException`.

### When a config file is **not** the answer

- Your own `@Service` already has a stereotype: adding a `@Bean` for it creates a second definition or a duplicate.
- The type is a DTO: DTOs are request-scoped values, not shared beans.
- The type is an entity: JPA creates it.
- You only need a value object inside one method: `new` is correct.

---

## 3. Problem: When do I build the object inside the class (`builder.build()` / `new`)?

There are two very different cases. Mixing them up is what caused the promptineer error.

### Case A — building from an injected builder/factory (what `controllerAi` does)

```java
@RestController
public class controllerAi {

    private final ChatClient chatClient;

    public controllerAi(ChatClient.Builder builder) {
        // builder is a bean injected by Spring.
        // build() creates a plain object stored in this controller's field.
        // That object is NOT registered in the container.
        this.chatClient = builder.build();
    }
}
```

This is valid when:

- only this class needs the client;
- you do not need Spring to manage its lifecycle;
- you do not need to inject the same client into another bean;
- you do not need proxy-based features on it.

The consequence you hit:

- `SendMessagesServiceimp` asked the container for `ChatClient`.
- The container had `ChatClient.Builder`, but no `ChatClient`.
- The controller's local object is invisible to the container.

### Case B — creating your own collaborator with `new`

```java
@Service
public class GradeService {

    // WRONG: this is a collaborator, not a value.
    // It is not a bean, cannot be mocked, has no lifecycle, and bypasses AOP.
    private final GradeRepository repository = new GradeRepository();
}
```

This is the tight coupling problem: `GradeService` is locked to one concrete implementation and cannot be tested in isolation.

```java
@Service
public class GradeService {

    private final GradeRepository repository;

    // CORRECT: the collaborator is injected, so it is a bean with lifecycle and testability.
    public GradeService(GradeRepository repository) {
        this.repository = repository;
    }
}
```

### When `new` is correct

```java
@Override
public ModelPromptResponseDTO sendMessage(UserPromptRequestDTO dto) {

    // CORRECT: a response value created per call. It is data, not a collaborator.
    ModelPromptResponseDTO response = new ModelPromptResponseDTO();
    response.setModelResponse("...");
    return response; // Returned to the caller; no lifecycle or injection needed.
}
```

### Decision table

| Object                                      | `new` inside the class | Register as bean                   |
| ------------------------------------------- | ---------------------- | ---------------------------------- |
| DTO / response / entity / value object      | yes                    | no                                 |
| Repository, service, controller             | no                     | yes                                |
| Third-party client configured once          | no                     | yes (`@Bean`)                      |
| Object that must be mocked in unit tests    | no                     | yes                                |
| Object with `@Transactional` / `@Cacheable` | no                     | yes                                |
| Object needed by more than one class        | no                     | yes                                |
| Short-lived helper with per-call state      | yes                    | usually no                         |
| Builder/factory already injected as a bean  | yes, call `build()`    | only if the product must be shared |

**Rule:** `new` for **values**, injection for **collaborators**.

---

## 4. Worked example: the exact promptineer failure

### The error

```
// Startup error copied from the application log:
Parameter 0 of constructor in com.rahq.promptineer.ServiceImp.SendMessagesServiceimp
required a bean of type 'org.springframework.ai.chat.client.ChatClient' that could not be found.

Action:
Consider defining a bean of type 'org.springframework.ai.chat.client.ChatClient' in your configuration.
```

### The diagnosis

| Fact | Evidence |
|---|---|
| The service needs `ChatClient` | `SendMessagesServiceimp(ChatClient chatClient)` |
| The container has `ChatClient.Builder` | Spring AI auto-configuration; the controller already injects it |
| The container has **no** `ChatClient` | the error itself; no `@Bean ChatClient` in `src/main/java` |
| The controller's client is not a bean | `builder.build()` stores it in a private field |

Official Spring AI 2.1.0 wording:

> "Spring AI provides Spring Boot autoconfiguration, creating a prototype `ChatClient.Builder` bean for you to inject into your class."

It says **Builder**, not `ChatClient`.

### Fix 1 — register the client as a bean (shared, recommended)

```java
@Configuration
public class ChatClientConfig {

    @Bean
    public ChatClient chatClient(ChatClient.Builder builder) {
        // Build once, store in the container, inject into every class that needs it.
        return builder.build();
    }
}
```

Then `SendMessagesServiceimp` works unchanged.

### Fix 2 — inject the builder where it is needed (local client)

```java
@Service
public class SendMessagesServiceimp implements SendToModelService {

    private final ChatClient chatClient;

    public SendMessagesServiceimp(ChatClient.Builder builder) {
        // The builder is a bean; each injection point receives its own prototype instance.
        // This service builds a private client and does not share it.
        this.chatClient = builder.build();
    }
}
```

Choose Fix 2 when only this service needs the client. Choose Fix 1 when the controller, service, and future classes should share one configured client.

### Verify the fix

```java
// Add this temporarily to any bean, or use the Actuator /beans endpoint.
@Autowired
ApplicationContext context;

void check() {
    // Should print a number greater than 0 after the fix.
    System.out.println(context.getBeanNamesForType(ChatClient.class).length);
}
```

### If `ChatClient.Builder` is also missing

Then the problem is one level deeper: Spring AI could not create a `ChatModel`.

Check, in order:

1. The starter is on the classpath (`spring-ai-starter-model-anthropic`).
2. `spring.ai.anthropic.api-key` resolves; the `.env` import works.
3. No multiple `ChatModel` beans without a `@Primary`.
4. Run with `--debug` and read the conditions report for the Anthropic auto-configuration.

---

## 5. Quick reference: which fix applies

| You are about to... | Correct choice |
|---|---|
| Use your own class as a dependency | `@Service` / `@Repository` / `@Component` + constructor injection |
| Use a third-party object | `@Bean` method in `@Configuration` |
| Need two differently configured instances of the same type | two `@Bean` methods with different names + `@Qualifier` |
| Need a fallback only when the user did not define one | `@Bean` + `@ConditionalOnMissingBean` |
| Need a bean only in one profile/environment | `@Profile` or `@ConditionalOnProperty` |
| Build a client from an injected builder | `builder.build()` inside the class, only if it is local |
| Create a DTO/response/entity | `new`, or let Jackson/JPA create it |
| Fix a null `@Autowired` field | make the class a bean; do not add more annotations |
| Fix two candidates | `@Primary` or `@Qualifier`, not a random rename |
| Fix a circular dependency | redesign the graph; `@Lazy` is a last resort |

---

## 6. Bean-tracking checklist (print this)

- [ ] 1. Exception type?
- [ ] 2. Required type + injection point?
- [ ] 3. Mine or third-party?
- [ ] 4. Is a definition registered? (stereotype / `@Bean` / scan / condition)
- [ ] 5. Is the type exactly right? (interface, generic, proxy)
- [ ] 6. Is it ambiguous? (`@Primary` / `@Qualifier`)
- [ ] 7. Did creation fail inside? (read the cause chain)
- [ ] 8. Did conditions skip it? (`--debug` / `/actuator/conditions`)
- [ ] 9. Did I rebuild? (`mvn clean`)

---

## References

- Spring Framework — Introduction to the IoC Container and Beans: https://docs.spring.io/spring-framework/reference/core/beans/introduction.html
- Spring Framework — Bean Overview (`BeanDefinition`): https://docs.spring.io/spring-framework/reference/core/beans/definition.html
- Spring Framework — Using `@Autowired`: https://docs.spring.io/spring-framework/reference/core/beans/annotation-config/autowired.html
- Spring Framework — Java-based Container Configuration: https://docs.spring.io/spring-framework/reference/core/beans/java.html
- Spring Framework — Classpath Scanning and Managed Components: https://docs.spring.io/spring-framework/reference/core/beans/classpath-scanning.html
- Spring Framework — Bean Scopes: https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html
- Spring Framework — Container Extension Points: https://docs.spring.io/spring-framework/reference/core/beans/factory-extension.html
- Spring Boot — Spring Beans and Dependency Injection: https://docs.spring.io/spring-boot/reference/using/spring-beans-and-dependency-injection.html
- Spring Boot — Auto-configuration (`--debug` conditions report): https://docs.spring.io/spring-boot/reference/using/auto-configuration.html
- Spring Boot — Actuator Endpoints: https://docs.spring.io/spring-boot/reference/actuator/endpoints.html
- Spring AI — Chat Client API: https://docs.spring.io/spring-ai/reference/api/chatclient.html
