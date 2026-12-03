# 07 — Beans (Introduction)

> This folder is the deep dive on Spring Beans.
> - `introduction.md` (this file): the 7 LearningFlow questions applied to Beans.
> - [[troubleshooting beans]]: the problems you actually hit, how to track the bean down, and the exact fix for each one.

---

## 1. What is a Bean?

Official definition from the Spring Framework reference:

> "In Spring, the objects that form the backbone of your application and that are managed by the Spring IoC container are called beans. A bean is an object that is instantiated, assembled, and otherwise managed by a Spring IoC container."

Break that sentence into its parts:

| Part | Meaning |
|---|---|
| **object** | a normal Java instance, created from a class |
| **instantiated** | the container calls the constructor, not you |
| **assembled** | the container injects the dependencies (constructor args, setters, fields) |
| **managed** | the container runs lifecycle callbacks, applies post-processors, and can proxy the object |
| **IoC container** | the `ApplicationContext` (or lower-level `BeanFactory`) that owns the objects |

### Bean vs object (the distinction that caused the promptineer error)

```java
// A plain object: YOU create it, Spring does not know it exists.
Grade grade = new Grade("Harry", "Java", "A+");

// A bean: Spring finds the class, creates the object, and stores it in the container.
@Component
public class Grade {
    // Spring will instantiate this class and keep the instance in the container.
}
```

- `new Grade(...)` → object, **not** a bean.
- `@Component class Grade` → Spring creates an instance → **bean**.
- `builder.build()` inside a constructor → object stored in a field, **not** a bean unless Spring registered it.
- `@Bean public ChatClient chatClient(...)` → the returned object **is** a bean.

### Bean definition vs bean instance

| Thing | What it is | Where it lives |
|---|---|---|
| `BeanDefinition` | the recipe: class name, scope, constructor args, properties, init/destroy methods, lazy flag | `BeanDefinitionRegistry` inside the container |
| bean instance | the real object created from that recipe | singleton cache / created per request for prototype |

This is why Spring can validate configuration before creating objects: it first builds `BeanDefinition` metadata, then creates instances from it.

### What a bean helps with

- Removes manual `new` and manual wiring from application code.
- Centralizes lifecycle: construction, initialization, destruction.
- Makes dependencies replaceable (mocks in unit tests, different implementations per environment).
- Enables cross-cutting behavior through proxies: transactions (`@Transactional`), security, caching, async.
- Gives one place to configure third-party objects you cannot annotate.

### What a bean does

1. Is discovered or declared (component scan, `@Bean`, XML, programmatic registration).
2. Is instantiated by the container.
3. Gets its dependencies injected.
4. Runs initialization callbacks.
5. Is stored (singleton) or handed out (prototype).
6. Gets destroyed when the context closes.

### What a bean offers

- Dependency Injection (constructor, setter, field).
- Scopes (singleton, prototype, request, session, application, websocket).
- Lifecycle hooks (`@PostConstruct`, `@PreDestroy`, `InitializingBean`, `DisposableBean`).
- Conditional registration (`@Conditional`, `@ConditionalOnMissingBean`, `@ConditionalOnProperty`).
- Lazy initialization (`@Lazy`).
- Proxy-based features (AOP).
- Runtime introspection (you can list every bean and its type).

**One line:** a bean is not "any object"; it is an object whose full lifecycle is owned by the Spring container.

---

## 2. Bean Properties (design properties)

These are the properties that define how a bean behaves inside the container.

| Property | What it controls | Default / note |
|---|---|---|
| **Registration source** | how the definition enters the container: stereotype annotation, `@Bean` method, XML, programmatic | component scan + Java config in modern apps |
| **Bean name** | unique identifier inside the container | `@Component` → decapitalized class name; `@Bean` → method name |
| **Type** | the class or interface used for injection matching | interface type is preferred for proxies |
| **Scope** | how many instances and how long they live | `singleton` |
| **Lazy flag** | create at startup or on first request | eager for singletons |
| **Lifecycle callbacks** | init and destroy methods | `@PostConstruct` / `@PreDestroy` |
| **Dependencies** | constructor args, setters, fields | resolved by type, then qualifier/name |
| **Condition** | whether the definition is registered at all | always, unless `@Conditional*` |
| **Primary / qualifier** | which candidate wins when several match | no primary by default |
| **Proxy mode** | whether the exposed object is the raw instance or a proxy | AOP decides |
| **Thread-safety** | singleton beans are shared across threads | the bean must be stateless or synchronized |

### Scope in detail

| Scope | Instances | Lifetime | Typical use |
|---|---|---|---|
| `singleton` | one per container | until context closes | services, repositories, controllers |
| `prototype` | new instance per request | container does not track destruction | stateful short-lived helpers |
| `request` | one per HTTP request | request end | request-scoped data |
| `session` | one per HTTP session | session end | user session data |
| `application` | one per `ServletContext` | application lifetime | shared web state |
| `websocket` | one per WebSocket session | socket lifetime | socket state |

Important prototype rule: Spring creates and initializes a prototype bean, then hands it over and forgets it. Destruction callbacks are **not** called for prototypes.

```java
@Component
@Scope("prototype") // A new instance is created every time this bean is requested.
public class ReportBuilder {
    // Stateful helper: each caller gets its own instance.
}
```

### Lazy and conditional properties

```java
@Component
@Lazy // The bean is created on first use instead of at application startup.
public class ExpensiveService {
    // Useful when startup time matters and the bean is not always needed.
}
```

```java
@Configuration
public class CacheConfig {

    @Bean
    @ConditionalOnMissingBean(CacheManager.class) // Register only if the app has no CacheManager bean yet.
    public CacheManager defaultCacheManager() {
        return new ConcurrentMapCacheManager(); // Fallback bean: user-defined beans win.
    }
}
```

### `@Configuration` proxying property

`@Configuration` classes are proxied by default (`proxyBeanMethods = true`). That proxy guarantees that calling one `@Bean` method from another returns the same singleton bean.

```java
@Configuration // proxyBeanMethods = true by default: CGLIB subclass intercepts @Bean calls.
public class AppConfig {

    @Bean
    public Inventory inventory() {
        return new Inventory(); // Created once and cached by the container.
    }

    @Bean
    public Shop shop() {
        return new Shop(inventory()); // The proxy returns the SAME Inventory bean, not a new one.
    }
}
```

`@Configuration(proxyBeanMethods = false)` is "lite mode": no CGLIB subclass, so a direct `inventory()` call would create a new object. Use it when `@Bean` methods do not call each other.

---

## 3. Bean Assumptions & Expectations

Spring makes assumptions; when one fails, startup fails or injection silently breaks.

| Assumption | What happens if it is false |
|---|---|
| The class is inside the component-scan base package | no `BeanDefinition`, so "bean not found" |
| The class has a stereotype annotation or a `@Bean` method | same as above |
| Each dependency has exactly one matching bean, or a qualifier/primary resolves it | `NoUniqueBeanDefinitionException` |
| Required dependencies exist | `NoSuchBeanDefinitionException` |
| Constructor graph has no cycle (Boot 2.6+ default) | `BeanCurrentlyInCreationException` |
| Singleton beans are stateless or thread-safe | data races and corrupted shared state |
| Proxied calls go through the proxy | `@Transactional` / `@Cacheable` silently do nothing on self-invocation |
| Classes proxied by CGLIB are not `final` and methods are not `final` | proxy creation fails |
| Configuration classes are parsed before beans are created | `@Bean` definitions would not exist |

Expected outcomes:

- Startup either succeeds with a fully wired object graph, or fails fast with the name of the injection point.
- The container is the single source of truth for object creation.
- You can replace a dependency with a mock in tests without editing the class under test.
- You can see every bean at runtime.
- Lifecycle is deterministic: singleton creation at startup, destruction at context close.

---

## 4. How Beans Work / Operate

### 4.1 Startup flow (under the hood)

1. `SpringApplication.run(...)` creates the `ApplicationContext`.
   - Web app: `AnnotationConfigServletWebServerApplicationContext`.
   - Non-web: `AnnotationConfigApplicationContext`.
2. `AbstractApplicationContext.refresh()` starts the container.
3. `invokeBeanFactoryPostProcessors(...)` runs `ConfigurationClassPostProcessor`.
   - Parses `@Configuration`, `@ComponentScan`, `@Import`, `@Bean`.
   - Produces `BeanDefinition` objects and registers them in the `BeanDefinitionRegistry`.
4. Component scanning uses `ClassPathScanningCandidateComponentProvider`.
   - Reads class metadata (ASM), matches meta-annotations such as `@Component`.
   - Does not need to load every class just to detect candidates.
5. `BeanFactoryPostProcessor` implementations may modify definitions before any bean is created.
6. For each non-lazy singleton: `AbstractAutowireCapableBeanFactory#doCreateBean(...)`.
7. The singleton is stored in the singleton cache; the context is ready.
8. On shutdown, `destroySingletons()` runs destruction callbacks.

### 4.2 What `doCreateBean` does

```
BeanDefinition
   │
   ▼
createBeanInstance        → choose constructor, resolve args, instantiate
   │
   ▼
populateBean              → setter/field injection, @Autowired processing
   │
   ▼
initializeBean
   ├─ Aware callbacks                  (BeanNameAware, BeanFactoryAware, ApplicationContextAware)
   ├─ BeanPostProcessor.beforeInit     (@PostConstruct runs here via CommonAnnotationBeanPostProcessor)
   ├─ afterPropertiesSet()             (InitializingBean)
   ├─ custom init-method
   └─ BeanPostProcessor.afterInit      (AOP proxy is created here)
   │
   ▼
singleton cache / returned to caller
```

Internals worth knowing:

- **`BeanFactoryPostProcessor` vs `BeanPostProcessor`**: the first changes definitions before beans exist; the second changes bean instances during creation.
- **`AutowiredAnnotationBeanPostProcessor`**: the `BeanPostProcessor` that actually performs `@Autowired` injection and constructor selection. `@Autowired` is not magic; this processor reads the metadata and resolves dependencies.
- **Three-level singleton cache**: `singletonObjects`, `earlySingletonObjects`, `singletonFactories`. It exists mainly to support circular references and early proxy exposure.
- **Circular references**: disabled by default since Spring Boot 2.6 (`spring.main.allow-circular-references=false`). Prefer redesigning the dependency graph over enabling them.
- **`@Bean` full vs lite mode**: `@Configuration` (full) is CGLIB-proxied; a `@Bean` method inside a plain `@Component` is lite mode and direct calls create new objects.
- **AOP proxies**: created in `postProcessAfterInitialization`. JDK dynamic proxy for interfaces, CGLIB subclass for classes. `final` classes/methods cannot be proxied by CGLIB.
- **Self-invocation**: calling your own proxied method from inside the same class bypasses the proxy, so `@Transactional` and `@Cacheable` do not apply.

### 4.3 Code: stereotype bean + constructor injection

```java
package com.example.demo;

import org.springframework.stereotype.Service;

@Service // Stereotype annotation: component scan registers this class as a bean.
public class GradeService {

    private final GradeRepository repository; // final: the dependency cannot be swapped after construction.

    // Single constructor: @Autowired is optional since Spring 4.3.
    // Spring resolves GradeRepository by type and passes the bean here.
    public GradeService(GradeRepository repository) {
        this.repository = repository;
    }

    public String findGrade(Long id) {
        return repository.findById(id); // Call through the injected bean, not through "new".
    }
}
```

### 4.4 Code: `@Bean` for a third-party type

```java
package com.example.demo;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.ai.chat.client.ChatClient;

@Configuration // Marks this class as a source of bean definitions.
public class ChatClientConfig {

    @Bean // The returned object is registered as a bean of type ChatClient.
    public ChatClient chatClient(ChatClient.Builder builder) {
        // ChatClient.Builder is auto-configured by Spring AI.
        // We build the client here so the container owns it and every class can inject it.
        return builder.build();
    }
}
```

### 4.5 Code: inspecting every bean at runtime

```java
package com.example.demo;

import org.springframework.boot.CommandLineRunner;
import org.springframework.context.ApplicationContext;
import org.springframework.stereotype.Component;

@Component // This runner is itself a bean, created after the context is ready.
public class BeanInspector implements CommandLineRunner {

    private final ApplicationContext context;

    public BeanInspector(ApplicationContext context) {
        this.context = context; // The context is injectable as a bean.
    }

    @Override
    public void run(String... args) {
        // List every bean definition name and its runtime type.
        for (String name : context.getBeanDefinitionNames()) {
            System.out.println(name + " -> " + context.getType(name));
        }
    }
}
```

### 4.6 Code: field vs setter vs constructor injection

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

@Service
public class ReportService {

    // Constructor injection: recommended. The field is final and always initialized.
    private final ReportRepository repository;

    // Setter injection: use for optional or replaceable dependencies.
    private AuditService auditService;

    public ReportService(ReportRepository repository) {
        this.repository = repository; // Constructor injection: no @Autowired needed with one constructor.
    }

    @Autowired // Setter injection: Spring calls this after construction.
    public void setAuditService(AuditService auditService) {
        this.auditService = auditService;
    }
}
```

### 4.7 Registration paths

| Path | Example | When |
|---|---|---|
| Stereotype annotation | `@Component`, `@Service`, `@Repository`, `@Controller` | your own classes |
| `@Bean` method | `@Bean public ModelMapper modelMapper()` | third-party classes, configured objects |
| `@Import` | `@Import(ChatClientConfig.class)` | bring a config class into the context explicitly |
| XML | `<bean id="..." class="..."/>` | legacy projects |
| Programmatic | `BeanDefinitionRegistry.registerBeanDefinition(...)` | frameworks, dynamic registration |
| `FactoryBean` | `implements FactoryBean<T>` | the bean itself is a factory; the exposed object is `getObject()` |

`@SpringBootApplication` is the combination of `@SpringBootConfiguration`, `@EnableAutoConfiguration`, and `@ComponentScan`. That is why beans under your main package are found automatically.

---

## 5. Bean Use Cases

### 5.1 Where beans belong

| Use case | Why a bean |
|---|---|
| Controllers, services, repositories | shared stateless logic, injected into each other |
| Third-party objects (`ModelMapper`, `ObjectMapper`, `RestClient`, `PasswordEncoder`, `ChatClient`) | you cannot annotate their classes, so you register them with `@Bean` |
| Connection pools, thread pools, executors | lifecycle and shutdown must be managed |
| Configuration holders (`@ConfigurationProperties`) | one typed object bound from properties |
| Conditional implementations | choose a bean per environment or property |
| Cross-cutting features | transactions, caching, security need proxies |
| Shared caches, registries, clients | one instance reused across the app |

### 5.2 Where beans do **not** belong

- **Entities**: JPA entities are created by the persistence provider, not by Spring.
- **DTOs**: created per request by Jackson (or by you), not shared. The promptineer `UserPromptRequestDTO` is not a bean.
- **Value objects**: `new Money(...)`, `new Grade(...)`, `new ModelPromptResponseDTO()` are per-call values.
- **Short-lived state**: request-specific data should not be a singleton bean.

Rule of thumb: if the object is a **collaborator** with lifecycle/configuration/shared state → bean. If it is a **value** created and thrown away per call → `new`.

### 5.3 The Spring AI `ChatClient` case

- Spring AI auto-configures `ChatClient.Builder` (prototype-scoped).
- It does **not** auto-configure `ChatClient`.
- The official docs show two valid patterns:
  1. inject `ChatClient.Builder` and call `build()` where you use it;
  2. declare `@Bean ChatClient chatClient(ChatClient.Builder builder)` so the container owns the client.
- If only one class needs the client, pattern 1 is acceptable.
- If several classes need it, pattern 2 is required; otherwise the other classes cannot inject it.

That is exactly why the promptineer service failed: the controller built its own `ChatClient` object, so the service asked the container for a bean that was never registered.

---

## 6. Pros & Cons

### Pros

| Pro | Why it matters |
|---|---|
| Loose coupling | classes depend on interfaces/abstractions, not concrete construction |
| Testability | inject mocks; no need to start Spring for unit tests |
| Lifecycle management | init/destroy for pools, clients, caches |
| Configuration in one place | `@Bean` methods centralize third-party setup |
| Cross-cutting behavior | AOP proxies add transactions, security, caching |
| Replaceability | swap implementations per profile/environment |
| Introspection | list beans, types, definitions, conditions |

### Cons

| Con | Why it matters |
|---|---|
| Startup cost | singleton graph is built eagerly by default |
| Hidden control flow | behavior happens in post-processors and proxies, not in your visible code |
| "Magic" for beginners | errors like "bean not found" are indirect |
| Proxy pitfalls | self-invocation, `final` classes, interface vs implementation |
| Singleton thread-safety | shared mutable state is a real bug source |
| Ambiguity | multiple candidates require `@Primary`/`@Qualifier` |
| Circular dependencies | constructor cycles fail; redesign needed |
| Bean explosion | too many small beans make the graph hard to reason about |

---

## 7. Why We Needed Beans

### The problem before Spring

- Enterprise Java (J2EE/EJB) required heavyweight containers, deployment descriptors, and JNDI lookups.
- Objects created their own dependencies with `new`, so every class was tightly coupled to concrete implementations.
- Unit testing was hard: you could not replace a database repository or an external client without editing the class.
- Lifecycle code (open/close resources, pooling, transactions) was repeated everywhere.
- Configuration lived in XML descriptors and was disconnected from the code.

### The idea that changed it

Inversion of Control (IoC): the object declares what it needs; an external container creates and supplies it. Dependency Injection (DI) is the concrete form of IoC used by Spring.

### Timeline

| Year | Step |
|---|---|
| 2002–2003 | Rod Johnson publishes the ideas behind Spring; the container concept is formalized |
| 2004 | Spring Framework 1.0: IoC container, XML bean definitions, AOP |
| 2006 | Spring 2.0: XML namespaces, more configuration options |
| 2007 | Spring 2.5: annotation-based configuration (`@Component`, `@Autowired`) |
| 2009 | Spring 3.0: Java-based configuration (`@Configuration`, `@Bean`) |
| 2014 | Spring Boot 1.0: auto-configuration, starters, `@Conditional` |
| 2017+ | Spring Boot 2.x: constructor injection becomes the norm; circular refs later disabled by default |
| Now | Java config + annotations + auto-configuration; XML only for legacy systems |

### What the bean model solved

- One place owns object creation and wiring.
- Dependencies become explicit constructor contracts.
- Lifecycle is uniform and centralized.
- Tests can substitute dependencies.
- Frameworks can add behavior without touching business code (AOP).
- Auto-configuration can register defaults and back off when you define your own bean (`@ConditionalOnMissingBean`).

---

## References

- Spring Framework — The IoC Container: https://docs.spring.io/spring-framework/reference/core/beans.html
- Spring Framework — Introduction to the IoC Container and Beans: https://docs.spring.io/spring-framework/reference/core/beans/introduction.html
- Spring Framework — Bean Overview (`BeanDefinition`): https://docs.spring.io/spring-framework/reference/core/beans/definition.html
- Spring Framework — Bean Scopes: https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html
- Spring Framework — Classpath Scanning and Managed Components: https://docs.spring.io/spring-framework/reference/core/beans/classpath-scanning.html
- Spring Framework — Java-based Container Configuration (`@Configuration`, `@Bean`): https://docs.spring.io/spring-framework/reference/core/beans/java.html
- Spring Framework — Using `@Autowired`: https://docs.spring.io/spring-framework/reference/core/beans/annotation-config/autowired.html
- Spring Framework — Lifecycle Callbacks: https://docs.spring.io/spring-framework/reference/core/beans/factory-nature.html
- Spring Framework — Container Extension Points (`BeanPostProcessor`, `BeanFactoryPostProcessor`): https://docs.spring.io/spring-framework/reference/core/beans/factory-extension.html
- Spring Boot — Spring Beans and Dependency Injection: https://docs.spring.io/spring-boot/reference/using/spring-beans-and-dependency-injection.html
- Spring Boot — Auto-configuration: https://docs.spring.io/spring-boot/reference/using/auto-configuration.html
- Spring AI — Chat Client API: https://docs.spring.io/spring-ai/reference/api/chatclient.html

---

## Terms used in this note

| Term | Meaning |
|---|---|
| **stereotype annotation** | a class-level annotation such as `@Component`, `@Service`, `@Repository`, `@Controller` that marks a class for component scanning |
| **collaborator** | another object a class works with (a dependency), as opposed to a value it creates temporarily |
| **wiring** | connecting beans by injecting the right dependencies into each other |
| **ambiguity** | more than one bean matches an injection point, so Spring cannot choose |
| **lifecycle callback** | a method Spring calls at a defined moment, such as after construction or before shutdown |
| **pre-instantiation** | creating singleton beans at startup instead of on first use |
| **self-invocation** | a method calling another method on the same object, bypassing the proxy |
| **caveat** | a warning about a condition or limitation you should keep in mind |
