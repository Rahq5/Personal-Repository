# Prompt Enhancer with Spring AI

> preSoftwareProjectSearch note — case: **building a prompt enhancer engine with Spring AI**.
> Purpose: what to know and why, before writing the solution. It teaches the concepts, the tools, and the internals; it does not hand over a finished implementation.
> Version context: **Spring AI 2.1.0** is the current reference line; artifacts are pinned with `spring-ai-bom` [1][2][20].
> Last updated: 2026-12-05.

---

## 1) Concepts

### 1.1 Prompt enhancement

Prompt enhancement is a preprocessing layer that transforms a vague or under-specified user prompt into a richer instruction before it reaches the target model. It is **model-agnostic**: it changes the input, never the target model's weights. The enhanced prompt usually adds the parts the user omitted — role, context, task detail, constraints, and output format [22][12].

### 1.2 Rewriting vs augmentation

Two different operations share the word "enhancement":

| Operation | What happens | What the target model sees |
| --- | --- | --- |
| **Rewrite** | The enhancer replaces the user's text with a new version | `p' = M_p(p)` |
| **Augmentation** | The enhancer appends a complementary instruction and keeps the original | `cat(p, p_c)` where `p_c = M_p(p)` [12] |

Augmentation preserves the user's literal intent; rewriting gives the enhancer more freedom and more risk of intent drift.

### 1.3 Meta-prompting

Meta-prompting is using a prompt whose job is to produce or improve another prompt. The enhancer is driven by a meta-prompt: its input is the user's prompt, its output is the enhanced prompt [17].

### 1.4 Prompt design and prompt engineering

Prompt design is the authoring of the prompt artifact (components, order, wording, format). Prompt engineering is the iterative loop of running, evaluating, and modifying it. An enhancer automates part of that loop at request time [17][18]. (Full treatment: `Prompt Design.md` in this vault.)

### 1.5 Prompt template

A prompt template is fixed text with placeholders filled at runtime. It is what makes an enhancer reproducible: the meta-prompt is a template, and the user's prompt is a variable inside it [3].

### 1.6 Messages, roles, and the context window

A modern chat prompt is not one string; it is a list of messages with roles — **system** (behavior and rules), **user** (the request), **assistant** (previous model turns), **tool** (tool results) [3]. Everything sent competes for the **context window**, the maximum number of tokens the model can process at once. Enhancement spends context budget, so it must earn its tokens [3].

### 1.7 Structured output

Structured output is the mapping of free-form model text into a typed shape — a record, class, enum, or JSON schema. It turns "please answer in JSON" from a hope into a contract that can be validated [6].

### 1.8 Advisor (middleware for model calls)

An advisor is an interceptor around a model call. It can inspect and mutate the request before the model sees it, and inspect or mutate the response after. Advisors are ordered and chained, like servlet filters; the last element in the chain performs the actual model call [2].

### 1.9 Evaluation and LLM-as-judge

Evaluation is the measurement of output quality against a criterion. When the criterion is open-ended, a second model can act as judge using a rubric; this is **LLM-as-judge**. It is a measurement instrument with its own biases and must itself be validated [5][23].

### 1.10 Sampling parameters

Generation is sampled. **Temperature** controls randomness, **top-p/top-k** restrict the candidate token set, **max tokens** caps output length, and **stop sequences** end generation early. They are part of the design, not an afterthought [3][4].

### 1.11 Prompt injection

Prompt injection is an attack in which text in the input changes the model's behavior against the developer's intent. **Direct** injection comes from the user; **indirect** injection arrives inside content the model reads (web page, document, tool result). Instructions and data share one context window, so the model cannot reliably tell them apart. OWASP ranks it as the top LLM application risk [15][16].

### 1.12 One-shot vs closed-loop enhancement

- **One-shot (front-door):** a single enhancer call; the user may review the result before it is used.
- **Closed-loop (back-door):** generate a candidate, evaluate it, feed the failure back, repeat until a budget or quality threshold is reached — the family that includes APE, OPRO, and textual-gradient methods [18].

---

## 2) Tools

### 2.1 The Spring AI pieces that matter for this case

The table is limited to what a prompt enhancer needs; for a general language-level tour of the framework, see the independent Baeldung introduction [25].

| Tool | What it is | Role in a prompt enhancer |
| --- | --- | --- |
| `ChatModel` | Portable interface to a chat provider (OpenAI, Anthropic, Ollama, Bedrock, Google, …) | The engine that runs both the enhancer model and the target model |
| `ChatClient` | Fluent, `WebClient`-style API over `ChatModel` | Builds the request, applies defaults, executes the call |
| `PromptTemplate` / `SystemPromptTemplate` | Template engine with `{}` placeholders (StringTemplate by default) | Holds the versioned meta-prompt |
| `Advisor` / `BaseAdvisor` | Ordered interceptor around the call | Inserts the enhancement step without polluting business code |
| Structured Output (`entity(...)`) | Maps model text into records/classes, with optional schema validation and retry | Returns a typed `EnhancedPrompt` instead of parsing prose |
| `Evaluator` (`RelevancyEvaluator`, `FactCheckingEvaluator`) | Model-based evaluation API | Scores candidates; the hook for a custom "is this better?" judge |
| Micrometer observability | Metrics and traces for model calls (tokens, latency) | Makes the extra enhancer call visible and chargeable |
| Session memory (`SessionAdvisors`) | Append-only conversation log | Supplies context for enhancement in multi-turn use [2] |

### 2.2 How the main tools work

**`ChatClient`.** Created from a `ChatClient.Builder`. Spring Boot auto-configures a **prototype-scoped** builder, so each injection point gets its own instance and can carry different defaults (system text, options, advisors) [1]. The fluent call builds a `Prompt` (a list of `Message` objects plus `ChatOptions`) and sends it to the `ChatModel`; `call()` selects synchronous execution, `stream()` selects reactive execution [1][3].

```java
// Inject the auto-configured builder; build() freezes this client's defaults.
// Two clients with different defaults can coexist (e.g. enhancer vs target model).
@Bean
ChatClient enhancerClient(ChatClient.Builder builder) {
    return builder
            .defaultSystem("You rewrite user prompts. Return only the rewritten prompt.")
            .defaultOptions(ChatOptions.builder().temperature(0.2).build())
            .build();
}
```

**`PromptTemplate`.** The default renderer is `StTemplateRenderer`, based on StringTemplate. `{}` marks a variable; you can change the delimiters to avoid clashes with JSON. A template can be backed by a `Resource`, which is what makes prompts versionable as files [3].

```java
// The meta-prompt is data, not code: it can live in a .st file and be reviewed like any artifact.
PromptTemplate metaPrompt = PromptTemplate.builder()
        .template("""
                Rewrite the user prompt below so that it states:
                role, context, task, constraints, and output format.
                Keep the user's intent. Add nothing that is not implied.
                Return only the rewritten prompt.

                <user_prompt>
                {raw}
                </user_prompt>
                """)
        .build();

// render() substitutes {raw}; the result is plain text sent as the user message.
String instruction = metaPrompt.render(Map.of("raw", rawUserPrompt));
```

**Advisors.** `CallAdvisor` and `StreamAdvisor` wrap the call. `getOrder()` positions an advisor in the chain (lower runs first on the request path and last on the response path). `nextCall(request)` invokes the rest of the chain; an advisor may mutate the request first, or block the call entirely [2]. This is exactly the shape a prompt enhancer needs: intercept, rewrite, continue.

```java
// A minimal advisor: rewrite the user text before the target model sees it.
// The enhancer client must NOT include this advisor, or the rewrite would recurse.
public class PromptEnhancementAdvisor implements BaseAdvisor {

    private final ChatClient enhancer; // a separate client for the enhancer model

    public PromptEnhancementAdvisor(ChatClient enhancer) {
        this.enhancer = enhancer;
    }

    @Override
    public ChatClientRequest before(ChatClientRequest request, AdvisorChain chain) {
        String raw = request.prompt().getUserMessage().getText(); // current user text

        // One enhancer call: meta-prompt in, rewritten prompt out.
        String enhanced = this.enhancer.prompt()
                .user(u -> u.text(META_PROMPT).param("raw", raw))
                .call()
                .content();

        // augmentUserMessage appends; to replace instead, rebuild the Prompt with a new UserMessage.
        return request.mutate()
                .prompt(request.prompt().augmentUserMessage(enhanced))
                .build();
    }

    @Override
    public ChatClientResponse after(ChatClientResponse response, AdvisorChain chain) {
        return response; // nothing to change after the call in this design
    }

    @Override
    public int getOrder() {
        return 0; // lower = earlier on the request path
    }
}
```

**Structured output.** `entity(Class<T>)` asks Spring AI to add format instructions, call the model, and convert the answer with a `BeanOutputConverter`. `EntityParamSpec` adds two reliability switches: `validateSchema()` (validate the JSON and retry with error feedback, up to 3 attempts by default) and `useProviderStructuredOutput()` (send the schema as a provider-level constraint) [1][6][26].

```java
// A typed contract for the enhancer's own output: no prose parsing, no regex.
record EnhancedPrompt(String prompt, List<String> addedElements, String risk) {}

EnhancedPrompt result = chatClient.prompt()
        .user(u -> u.text(META_PROMPT).param("raw", raw))
        .call()
        .entity(EnhancedPrompt.class, spec -> spec
                .validateSchema()            // retry with feedback when JSON is invalid
                .useProviderStructuredOutput()); // ask the provider to enforce the schema
```

**Evaluation.** `Evaluator` is a functional interface: `EvaluationResponse evaluate(EvaluationRequest)`. The request carries `userText`, contextual `dataList`, and `responseContent`; the response exposes `isPass()` [5]. The built-in `RelevancyEvaluator` and `FactCheckingEvaluator` are designed for RAG grounding and fact checks, so for "is prompt B better than prompt A?" you implement your own `Evaluator` or judge template [5][23].

**Observability.** Spring AI reports model interactions through Micrometer, including token usage (`gen_ai.client.token.usage`) and traces. An enhancer adds a second model call per request, so this is not optional instrumentation — it is how you see the cost [7].

### 2.3 Real-world systems that already ship enhancement

| System | What it demonstrates |
| --- | --- |
| **Anthropic Console "prompt improver"** | A meta-LLM rewrites a draft prompt (CoT section, normalized examples, prefill) and returns a reviewable result; reported +30% accuracy on a classification test and 100% word-count adherence [9] |
| **DALL-E 3 / Azure "prompt transformation"** | The API silently rewrites short image prompts and returns `revised_prompt`; default-on and non-deterministic [10] |
| **Civitai `promptEnhancement`** | Ecosystem-specific rewriting inserted before image/video generation, with detected issues and recommendations [11] |
| **PAS (Prompt Augmentation Strategy)** | Appends a complementary prompt instead of replacing the original; state-of-the-art APE result with ~9k training pairs [12] |
| **PRewrite** | An RL-trained rewriter for frozen, API-only models; rewritten prompts double as human-readable rules [13] |
| **Claude Code hook-based enhancers (community)** | Analyzes input, selects a template, enriches the prompt before the agent processes it [24] |

### 2.4 Why Spring AI is a suitable tool *for this specific case*

- **The advisor chain matches the product shape.** A prompt enhancer is an interception layer; Spring AI already defines that layer, its ordering, its request/response mutation points, and its observability hooks. You do not have to invent a middleware abstraction [2].
- **Two models, one code path.** The enhancer model and the target model are both `ChatModel`s. Provider choice is configuration, and a cheap local model (Ollama) can enhance while a stronger model answers [1][8].
- **Typed enhancer output.** The enhancement result has a known shape (prompt + added elements + risk). `entity()` gives that shape with schema validation, so the pipeline does not depend on fragile string parsing [6].
- **Templates as artifacts.** `PromptTemplate` + `Resource` lets the meta-prompt be versioned, reviewed, and rolled back like code [3].
- **Evaluation is in the framework.** `Evaluator` provides the interface for the measurement loop; you can start with a custom judge and later add a held-out suite [5].
- **It fits the existing stack.** Dependency injection, Boot auto-configuration, `@Configuration` beans, Actuator/Micrometer, and test slicing are already the team's tools — no second runtime or language [1][7].
- **Testability.** The model sits behind an interface; isolate a fake `ChatModel` or a stubbed `ChatClient` in unit tests, and reserve real calls for integration tests [8].

### 2.5 Alternatives and their trade-offs

| Option | When it fits | What you give up |
| --- | --- | --- |
| `LangChain4j` | You want a Java AI toolkit with chains/agents and a different abstraction set | Less "Spring-native" wiring; a second abstraction to learn |
| Plain `WebClient` / provider SDK | One provider, one simple call, no portability goal | You rebuild retries, templates, structured output, metrics, advisor ordering |
| Python stacks (LangChain, LlamaIndex, DSPy) | The enhancer is a separate service owned by an ML team | A second runtime and deployment; cross-service latency and contracts |
| Provider-native prompt improvement (e.g. Anthropic console) | You only need an offline, human-reviewed improvement | Not an in-request pipeline; no control over target model or policy |

---

## 3) Methods

### 3.1 The reference algorithm

```
INPUT:  raw user prompt p, target model T, enhancer model M, optional eval set E, budget B
OUTPUT: enhanced prompt p* (and optionally a quality score)

1. ANALYZE     classify the task, detect missing elements
               (role, context, task detail, constraints, output format)
2. SELECT      choose the meta-prompt/template for that task family and target model
3. GENERATE    p' = M(meta_prompt, p)              # one enhancer call
4. VALIDATE    check shape, length, forbidden content, intent preservation
5. EVALUATE    optional: score p' with E or a judge
6. REFINE      optional: feed failures back, regenerate, until B is exhausted
7. RETURN      p' (rewrite) or cat(p, p_c) (augmentation)
8. FORWARD     send p* to T and return T's answer
```

The formal core is small: a rewriter is a function `M_p` over prompts, and the target model consumes either the rewrite or the concatenation [12]. Everything else is quality control around that function.

### 3.2 Pattern A — one-shot rewrite (front-door)

One enhancer call, one validation step, then forward. This is the pattern used by console-style prompt improvers and by API-level rewrite layers [9][10]. It is cheap, predictable in latency, and easy to explain to users. Its weakness is that there is no feedback signal: if the rewrite is wrong, the target model inherits the error.

### 3.3 Pattern B — closed-loop optimization (back-door)

```
baseline = human-written prompt
candidates = [baseline]
repeat until budget B:
    p = generate_or_mutate(candidates)          # LLM proposes
    s = evaluate(p, held_out_set)                # evaluator disposes
    keep p if s beats the current best
return best candidate
```

APE, OPRO, and textual-gradient methods differ in how they propose and how they feed back scores, but they share this loop [18]. The loop is only as good as its metric; a wrong objective is optimized just as efficiently as a right one [14][18].

### 3.4 How Spring AI executes a request internally

1. **Build time.** A starter (`spring-ai-starter-model-<provider>`) brings the provider module and its auto-configuration. The BOM pins compatible module versions [1][20].
2. **Startup.** Boot reads properties, creates the provider's `ChatModel` bean, and exposes a prototype `ChatClient.Builder`. The builder applies registered `ChatClientBuilderCustomizer`s and wires observability [1].
3. **Request construction.** `chatClient.prompt()` returns a request spec. `.system(...)`, `.user(...)`, `.param(...)`, `.options(...)`, and `.advisors(...)` fill the spec. The spec is turned into a `Prompt`: an ordered `List<Message>` plus `ChatOptions` [1][3].
4. **Advisor chain.** The framework wraps the `Prompt` in a `ChatClientRequest` with a shared `adviseContext`, then invokes advisors in `getOrder()` sequence. Each advisor may mutate the request, block, or call `nextCall`. The final advisor sends the request to the `ChatModel` [2].
5. **Model call.** The provider module serializes the messages and options into the provider's HTTP request and maps the response back into a `ChatResponse` with `Generation`s and metadata (token counts, finish reason) [1][3].
6. **Response path.** The response travels back through the advisor stack (last-in, first-out). Advisors can inspect or replace it. The final `ChatClientResponse` is returned to the caller [2].
7. **Extraction.** `content()` returns text; `entity()` runs the output converter and optional validation; `chatResponse()` exposes metadata; `stream()` returns a `Flux` instead [1].

A useful mental picture: the advisor chain is a **stack**, not a pipeline. The advisor with the lowest order processes the request first and the response last [2].

### 3.5 API breakdown — parameters and internals

| Call | Parameters | What it does internally |
| --- | --- | --- |
| `ChatClient.builder(ChatModel)` | The model to call | Creates a builder; if you bypass the auto-configured builder you also bypass observability and customizers [1] |
| `chatClient.prompt()` | none | Starts a request spec; the spec accumulates messages and options |
| `.system(String \| Consumer<PromptSystemSpec>)` | Text, or a lambda with `.param()` | Adds a `SystemMessage`; a lambda allows runtime template variables [1] |
| `.user(String \| Consumer<UserSpec>)` | Text, or a lambda with `.text().param().metadata()` | Adds a `UserMessage`; `.param(k,v)` substitutes `{k}` via the template renderer [1] |
| `.options(ChatOptions \| ChatOptions.Builder)` | Model, temperature, max tokens, top-k/p, provider options | Sets sampling and model selection for this request; provider-specific options escape the portable abstraction [4] |
| `.advisors(Advisor... \| Consumer<AdvisorSpec>)` | Advisor instances, or a lambda with `.param()` | Builds the ordered chain; order is defined by each advisor's `getOrder()` [2] |
| `.call()` | none | Selects synchronous execution; **does not** invoke the model yet |
| `.content()` / `.chatResponse()` / `.entity(...)` | Entity class and optional `EntityParamSpec` | Actually triggers the call, then extracts text, metadata, or a converted object [1] |
| `.stream()` | none | Selects reactive execution; returns `Flux<String>` or `Flux<ChatResponse>` [1] |
| `PromptTemplate.builder().template(...).renderer(...).build()` | Template text, `TemplateRenderer` | Prepares rendering; default renderer is `StTemplateRenderer` with `{}` delimiters [3] |
| `promptTemplate.render(Map)` | Variable map | Substitutes placeholders and returns a `String` [3] |
| `Advisor.adviseCall(request, chain)` | `ChatClientRequest`, `CallAdvisorChain` | Runs before/after logic; `chain.nextCall(request)` continues the chain [2] |
| `Advisor.getOrder()` | none | Position in the chain; lower runs earlier on the request path [2] |
| `Evaluator.evaluate(EvaluationRequest)` | `userText`, `dataList`, `responseContent` | Sends the evaluation prompt to a judge model and returns an `EvaluationResponse`; `isPass()` reads the verdict [5] |

### 3.6 Wiring the enhancer as a service (typed)

```java
@Service
public class PromptEnhancerService {

    private final ChatClient enhancer; // built with the enhancer model + meta-prompt defaults
    private final ChatClient target;   // built with the target model

    public PromptEnhancerService(ChatClient enhancer, ChatClient target) {
        this.enhancer = enhancer;
        this.target = target;
    }

    public Answer enhanceAndAnswer(String raw) {
        // 1) Ask the enhancer model for a typed rewrite. The record forces a stable shape.
        EnhancedPrompt rewritten = this.enhancer.prompt()
                .user(u -> u.text(META_PROMPT).param("raw", raw))
                .call()
                .entity(EnhancedPrompt.class, spec -> spec.validateSchema());

        // 2) Keep the original text next to the rewrite so intent can be audited later.
        String promptForTarget = rewritten.prompt();

        // 3) Forward to the target model. The target never sees the enhancer's instructions.
        String answer = this.target.prompt()
                .user(promptForTarget)
                .call()
                .content();

        return new Answer(promptForTarget, answer, rewritten.addedElements(), rewritten.risk());
    }

    record EnhancedPrompt(String prompt, List<String> addedElements, String risk) {}
    record Answer(String usedPrompt, String answer, List<String> added, String risk) {}
}
```

Three details make this safe: the enhancer and target are **different clients**, the enhancer's output is **typed**, and the original prompt is **retained** for audit and display.

### 3.7 Wiring the enhancer as an advisor (transparent)

If every call should be enhanced without changing each caller, put the enhancer in the chain. The advisor runs before the target model, so business code stays unaware of it. Two rules are non-negotiable:

- **No recursion.** The enhancer `ChatClient` must not include this advisor.
- **Respect the threading model.** A blocking enhancer call inside a streaming chain blocks the reactive thread; either use a non-streaming path or move the blocking work to a bounded-elastic scheduler [2].

```java
// Register once; every call through "target" is enhanced.
ChatClient target = ChatClient.builder(targetModel)
        .defaultAdvisors(new PromptEnhancementAdvisor(enhancerClient))
        .build();
```

### 3.8 Evaluation loop with a custom judge

```java
// Implement the framework's functional interface with your own rubric.
// The built-in evaluators are RAG/fact-check oriented, so a prompt-quality
// judgement needs its own template and its own pass rule.
Evaluator promptQuality = request -> {
    String verdict = judgeClient.prompt()
            .system("""
                    Score the rewritten prompt from 0 to 1 on:
                    intent preservation, specificity, constraint clarity, format clarity.
                    Return one line: score=<number>; reason=<short reason>.
                    """)
            .user("""
                    Original: %s
                    Rewritten: %s
                    """.formatted(request.userText(), request.responseContent()))
            .call()
            .content();

    // EvaluationResponse is a plain value object: (pass, score, feedback, metadata).
    // The score is a float, so parse the judge's line instead of passing the whole string.
    float score = Float.parseFloat(verdict.replaceAll("(?s).*score=([0-9.]+).*", "$1"));
    return new EvaluationResponse(score >= 0.8f, score, verdict, Map.of());
};
```

Then apply the loop from 3.3 with a hard budget: number of candidates × number of evaluation examples × tokens per call. The loop is a search, and searches need a stop condition [18].

### 3.9 Where the enhancement can live

| Placement | Strength | Cost |
| --- | --- | --- |
| Controller (explicit service call) | Obvious, easy to test, easy to skip per endpoint | Every caller must remember to use it |
| Service layer | Reusable across endpoints | Still an explicit dependency |
| Advisor | Transparent, cross-cutting, ordered, observable | Harder to debug; recursion and threading risks |
| Gateway / reverse proxy | Language-agnostic, central policy | No Spring AI types; another hop and another deployment |

---

## 4) Considerations

### 4.1 Quality — measure before and after

- **Start from a baseline and an eval set.** Anthropic's own guidance: define success criteria and a way to test before improving a prompt. For an enhancer, the baseline is the raw prompt and the metric is on the *target task*, not on how nice the rewrite reads [9][17].
- **Use a held-out test set.** Tune on one set, report on another. Overfitting looks like "0.94 on my suite, 0.71 in production" [18].
- **Pick the metric per task.** Exact match / F1 for extraction and classification; schema-valid rate for structured output; constraint compliance (word count, required sections); human or LLM-judge preference for open-ended writing [9][23].
- **Report cost too.** An enhancer that gains 2% accuracy for 2× tokens is a product decision, not a technical win [14][19].
- **Measure intent preservation explicitly.** In the prompt-adaptation experiment, automated rewriting that was aligned with the task objective improved performance only modestly, while misaligned rewriting **actively undermined** the gains from a model upgrade. The rewrite must be scored against the user's actual goal, not general "quality" [14].

### 4.2 Latency and cost

- **Every enhancement is an extra model call.** Budget it: p50/p95 latency, tokens per request, and cost per 1k requests [7].
- **Use a smaller/cheaper enhancer model** and reserve the strong model for the target answer (or the reverse, if the rewrite is the hard part) [8].
- **Cache carefully.** Semantic caching can help on repeated prompts, but prompt enhancement is sensitive to small wording differences; a cache hit can return the wrong rewrite. Scope caches per user/tenant and never cache sensitive prompts across tenants [2].
- **Stream the target answer** when the UX allows it; the enhancement call still has to finish first.

### 4.3 Non-determinism

- Temperature above 0 makes the same input produce different rewrites. Set a low temperature for extraction-style enhancement and use seeds where the provider supports them [4].
- For high-stakes prompts, use self-consistency: generate several rewrites, score them, and pick the best — at a multiple of the cost [3].
- Store the exact prompt, model, and options used with each answer; otherwise a regression cannot be reproduced.

### 4.4 Context window and token budget

- The enhancer's output becomes input to the target model; a long rewrite can push out retrieved context or history [3].
- Enforce a maximum enhanced-prompt length and a minimum information gain; reject rewrites that only pad.
- For long user inputs (documents, code), enhance the *instruction*, not the payload, and keep the payload in a separate message part [1][3].

### 4.5 Security and privacy

- **Treat the user prompt as untrusted input.** Direct injection can try to make the enhancer emit a malicious instruction; indirect injection can arrive inside pasted documents or tool results [15].
- **Keep instructions and data separated** (delimiters, message roles) and validate the enhancer's output before forwarding. Separation lowers ambiguity; it does not enforce a boundary [16].
- **Never rely on the prompt for authorization.** Tool permissions, data access, and allowlists belong in code outside the model [16].
- **Redact before logging.** `SimpleLoggerAdvisor` and request logs can capture secrets and personal data; log metadata and hashes, not raw payloads, in production [2].
- **Check the provider's data-retention terms.** Prompts may contain confidential code or customer data; a hosted enhancer sends them to a third party [8].

### 4.6 Reliability and failure handling

- **Check the finish reason, not just the text.** Spring AI exposes a portable `FinishReasonCategory`: `COMPLETED`, `TRUNCATED`, `TOOL_CALL`, `FILTERED`, `OTHER`, `UNSPECIFIED`. A `FILTERED` response is not a valid rewrite [1].
- **Catch the right exceptions.** `entity()` throws `ContentFilteredException` when a safety filter or refusal prevents conversion; guardrail advisors throw `GuardrailRefusalException`, which is a `ContentFilteredException` [1][2].
- **Define the fallback.** If enhancement fails, times out, or returns invalid output, either forward the original prompt — *fail-open*, meaning the system keeps serving but without the improvement — or refuse the request — *fail-closed*, meaning the system stops rather than serve a degraded result. Make that a product decision, not an accident.
- **Set timeouts and retries with backoff**, and cap total attempts; an enhancer that retries forever is an outage amplifier.

### 4.7 Observability

- Instrument both calls: enhancer latency, target latency, input/output tokens, finish reason, validation failures, fallback rate, and estimated cost [7].
- Trace the pair (`raw prompt → enhanced prompt → answer`) with a correlation ID, but keep the payload out of the trace by default.
- Alert on changes in enhancement rate and on spikes in fallbacks; they usually mean a provider change or a prompt regression.

### 4.8 Portability and version drift

- **Prefer portable `ChatOptions`** and use provider-specific options only where the feature justifies the lock-in [4].
- **Pin versions** with the BOM and read the upgrade notes. Spring AI's API surface still moves: for example, `MessageChatMemoryAdvisor` is deprecated in 2.1 for removal in 3.0 in favor of the session advisors [1][2][21].
- **Re-run the evaluation after every model or framework upgrade.** A prompt tuned for one model is a hypothesis, not a guarantee [19].

### 4.9 Testing

- **Unit-test the orchestration with a fake `ChatModel`**: assert that the enhancer is called once, that the original prompt is retained, that invalid output triggers the fallback [8].
- **Test the advisor order** with two advisors that append markers; order bugs are silent otherwise [2].
- **Use integration tests for real provider behavior** (schema validation, finish reasons, token metadata), ideally with Testcontainers or a local model [8].
- **Freeze a small golden set** of prompt→expected-property pairs; assert properties (contains a role, respects the length cap, keeps named entities), not exact strings.

### 4.10 UX and trust

- **Show the enhanced prompt** and let the user edit or undo it; invisible rewriting is where intent drift hides [9][14].
- **Expose intensity/modes** (light rewrite, full rewrite, domain mode) instead of one aggressive default.
- **Say what changed** ("added audience, output format"), not only "improved". Transparency is part of the product, not a debug view.

---

## References

**Concepts**
1. Spring AI — Chat Client API: https://docs.spring.io/spring-ai/reference/api/chatclient.html
2. Spring AI — Advisors API: https://docs.spring.io/spring-ai/reference/api/advisors.html
3. Spring AI — Prompts: https://docs.spring.io/spring-ai/reference/api/prompt.html
4. Spring AI — Prompt Engineering Patterns: https://docs.spring.io/spring-ai/reference/api/chat/prompt-engineering-patterns.html
5. Spring AI — Model Evaluation: https://docs.spring.io/spring-ai/reference/api/testing.html
6. Spring AI — Structured Output: https://docs.spring.io/spring-ai/reference/api/structured-output.html
7. Spring AI — Observability: https://docs.spring.io/spring-ai/reference/observability/index.html
8. Spring AI — GitHub project and feature overview: https://github.com/spring-projects/spring-ai
9. Anthropic — Improve your prompts in the developer console: https://claude.com/resources/articles/prompt-improver
10. Microsoft Learn — Azure OpenAI prompt transformation (DALL-E 3): https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/prompt-transformation
11. Civitai Developer — Prompt enhancement recipe: https://developer.civitai.com/orchestration/recipes/prompt-enhancement
12. PAS — Prompt Augmentation Strategy (arXiv:2407.06027): https://arxiv.org/abs/2407.06027
13. PRewrite — Prompt Rewriting with Reinforcement Learning (arXiv:2401.08189): https://arxiv.org/abs/2401.08189
14. Prompt Adaptation as a Dynamic Complement in Generative AI Systems (arXiv:2407.14333): https://arxiv.org/abs/2407.14333
15. OWASP — LLM01:2025 Prompt Injection: https://genai.owasp.org/llmrisk/llm01-prompt-injection/
16. OWASP — LLM Prompt Injection Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html
17. Schulhoff et al. — The Prompt Report (arXiv:2406.06608): https://arxiv.org/abs/2406.06608
18. A Systematic Survey of Automatic Prompt Optimization Techniques (arXiv:2502.16923): https://arxiv.org/abs/2502.16923
19. Wharton Generative AI Labs — The Decreasing Value of Chain of Thought in Prompting: https://gail.wharton.upenn.edu/research-and-insights/tech-report-chain-of-thought/

**Spring AI setup and versioning**
20. Spring AI — Getting Started / BOM: https://docs.spring.io/spring-ai/reference/getting-started.html
21. Spring AI — Upgrade Notes: https://docs.spring.io/spring-ai/reference/upgrade-notes.html

**Background**
22. EmergentMind — Prompt Enhancer overview: https://www.emergentmind.com/topics/prompt-enhancer-pe
23. Spring AI — LLM-as-a-Judge Evaluation guide: https://docs.spring.io/spring-ai/reference/guides/llm-as-judge.html
24. scooter-lacroix — Claude Code prompt enhancer (hook-based): https://github.com/scooter-lacroix/claude-code-prompt-enhancer
25. Baeldung — Introduction to Spring AI: https://www.baeldung.com/spring-ai
26. Spring AI — Schema Validation and Self-Correction: https://docs.spring.io/spring-ai/reference/api/structured-output/validation.html
