# Prompt Design

> LearningFlow note — topic: **Prompt design**. Sources are listed at the end, section by section.
> Scope: how to design the input that steers a language model. Model training, fine-tuning, and infrastructure are out of scope except where they explain a design decision.
> Last updated: 2026-12-05.

---

## 1) What is `Prompt Design`

**Definition:** prompt design is the discipline of composing and structuring the input — instruction, context, examples, role, constraints, and output format — that steers a generative model toward a desired response, **without changing the model's weights** [1][2].

- **What it is:** an input-specification layer. It is the only surface a caller controls when the model is a frozen API. The artifact it produces is usually a *prompt template*: fixed text plus placeholders that are filled at runtime.
- **What it helps in:** task fidelity (the answer matches the intent, not just the literal wording), output consistency (format, tone, structure), reliability across runs and users, cost control (fewer retries and shorter prompts), and safety (constraints, refusals, grounded answers).
- **What it does:** turns human intent into tokens. It selects the components a task needs, orders them, marks the boundaries between instruction and data, and chooses generation parameters such as temperature and maximum output tokens [1][2][3].
- **What it offers:** a *reusable and testable* artifact instead of a one-off sentence. A designed prompt can be versioned, evaluated on a dataset, shared across a team, and moved between models with known trade-offs [2][4].

**Design vs engineering.** The literature does not use the two labels consistently, so keep the distinction practical:

| Term | What it covers |
| --- | --- |
| Prompt **design** | Authoring the artifact: choosing and arranging components, writing the wording, defining the template |
| Prompt **engineering** | The iterative loop around that artifact: run on data → measure → modify → repeat [2] |
| Prompt **template** | The reusable form of a prompt, with placeholders for runtime values [1][5] |
| **Context engineering** | Designing everything that enters the context window — retrieved documents, tools, memory, history — not only the instruction [6] |

**The components of a prompt** (the vocabulary this note uses) [2]:

| Component | Job | Example |
| --- | --- | --- |
| Directive / instruction | States the task; the core intent | "Classify each review as positive, neutral, or negative." |
| Additional information / context | Supplies facts the model cannot know | "The product is a refundable annual subscription." |
| Examples (exemplars) | Demonstrate the expected input→output pattern; zero-shot = none, few-shot = some | Two labelled reviews before the new one |
| Role / persona | Narrows the point of view and style | "You are a senior Java reviewer." |
| Output formatting | Fixes the shape of the answer | "Return JSON with fields `label` and `reason`." |
| Style instructions | Controls tone, length, audience | "At most 80 words; no jargon." |

**Naming neighborhood:** *prompt design*, *prompt engineering*, *prompt programming*, *in-context learning* (learning the task from examples inside the prompt, with no weight update) [7], *meta-prompting* (a prompt whose output is another prompt) [8], and *automatic prompt optimization* (searching the prompt space with an evaluator instead of a human) [9].

One-line mental model: **the prompt is the specification, the model is the executor, and the evaluation set is the judge** — a prompt that has not been measured is only a guess [2][4].

---

## 2) `Prompt Design` Properties

These are the **design properties** — the decisions that define a prompt, not a list of tricks.

1. **Component composition.** A prompt is assembled from the parts in the table above. Strong prompts are rarely one long sentence; they separate the task from the data and from the format [1][2].
2. **Explicit boundaries.** Instructions and data must be distinguishable. Delimiters — XML-style tags, Markdown headings, triple quotes — tell the model where user-supplied text starts and ends. A consistent delimiter style is part of the design, not decoration [1][3].
3. **Specificity with brevity.** Every instruction should change the output in a way you can name. The 2026 tutorial formulation adapts *Occam's razor* (do not add what the task does not need) and *Chekhov's gun* (do not keep an instruction that never fires) [10]. Longer is not better; irrelevant text dilutes attention and costs tokens.
4. **Order and salience.** Position matters. For long inputs, official guidance places the context first and the question at the end, with a transition phrase ("Based on the information above…") [3]. For chat models, persistent behavior belongs in the system message [1][5].
5. **Parametrization.** A production prompt is a template, not a literal string. Placeholders make it reusable and testable independently of the data [1][5].
6. **Model-relativity.** There is no universally best prompt. The same prompt can help on one model/dataset and hurt on another; a systematic sweep found "the only real trend may be no trend" [11]. Design against the model you will actually run.
7. **Measurability.** A prompt design is only complete when paired with success criteria, an evaluation set, and a metric. Anthropic's guidance puts this *before* prompt engineering: define success, build tests, then write the prompt [4].
8. **Composability.** Complex work is split into prompt chains, parallel calls, or agent loops; the output of one prompt becomes the input of the next [1][3]. Composition is a design property because it changes where errors can be caught.
9. **Modality-awareness.** Modern messages can mix text, images, audio, and files. The design must state how each part should be read and referenced [1][3].
10. **Versionability.** A prompt changes behavior like code changes behavior. It needs an identifier, a changelog, and a rollback path; otherwise a "small wording fix" becomes an untraceable production incident [2][12].

**The technique layer** sits on top of these properties. Each technique is a named structure you can choose:

| Technique | Structure it adds | Typical use |
| --- | --- | --- |
| Zero-shot | Directive only | Simple, well-known tasks |
| Few-shot | Directive + examples | Format control, edge cases, ambiguous taxonomy [3] |
| Role prompting | Persona + style | Tone, expertise framing, audience adaptation |
| Chain-of-Thought (CoT) | Worked reasoning steps, or "think step by step" | Multi-step arithmetic/logic on non-reasoning models [13] |
| Self-consistency | Several sampled reasoning paths + majority vote | High-stakes answers, at higher cost [14] |
| Step-back | A general question first, then the specific one | Problems that need principles before details |
| Decomposition / chaining | One prompt per step or per data slice | Long tasks, parallelizable work [3] |
| ReAct | Reason → act (tool call) → observe, repeated | Agents and tool use |
| APE / automatic optimization | Generate variants → score → select | When manual tuning has plateaued [9] |

---

## 3) `Prompt Design` Assumptions & Expectations

### Assumptions (what must already be true)

- **The model is prompt-sensitive.** Semantically equivalent prompts can produce materially different outputs; punctuation, ordering, and formatting matter. This is documented as *input-format sensitivity* and is the reason design work pays off at all [2][11].
- **The capability is latent.** Prompting *elicits* behavior the model already learned; it does not install knowledge or skills the model lacks [7][10].
- **The task can be expressed in natural language** (or as a schema plus examples). If it cannot, the problem is architecture, not wording.
- **The input fits the context window**, including examples, retrieved context, and history [5].
- **Outputs are observable and scorable.** Without a way to run and measure, "better" is an opinion [4].
- **Few-shot examples represent the real distribution.** Misleading or unrepresentative examples teach the wrong pattern [3].

### Expectations (what you should get)

- **Higher adherence and consistency:** the model follows the format, stays inside constraints, and produces fewer correction rounds. Anthropic reports its prompt improver raised accuracy by **30% on a multilabel classification test** and reached **100% word-count adherence** on a summarization task [15].
- **Large gains are possible on the right task/model pair.** Chain-of-thought raised PaLM 540B from **17.9% to 56.9%** on GSM8K without any training [13].
- **Gains shrink as models improve.** Instruction-tuned models already follow ordinary instructions; on reasoning models, explicit CoT produced only ~3% average improvement (and −3.3% on one model) while adding **20–80% response time** [16].
- **The prompt is part of the product, not a one-time trick.** Expect to re-measure after every model upgrade; behavior drift is normal [11][12].

### Realistic limits — what not to expect

- Prompt design does **not** guarantee facts. A better prompt does not make a claim true; grounding needs retrieval, tools, or verification [5].
- It does **not** supply private context you never provided [4].
- It is **not** a substitute for fine-tuning when the task needs a new skill, a fixed style at scale, or latency below what a long prompt allows [7].
- Improvements are **not monotonic**: more instructions can reduce quality, and prompt optimization can overfit the evaluation set [9][17].

---

## 4) How `Prompt Design` Works / Operate

### The design loop

1. **Define success.** Write the criteria the answer must satisfy — correctness, format, tone, refusal behavior — before writing the prompt [4].
2. **Build an evaluation set.** Collect representative inputs and expected outputs (or a rubric), including hard and edge cases. Keep a *tuning* set and a *held-out test* set [4][17].
3. **Choose the task framing.** Decide what the model must produce: a label, an extraction, a summary, code, a plan, or a tool call. The framing decides which components are needed.
4. **Choose the technique.** Start with the simplest structure that could work (zero-shot with a clear directive), then add examples, decomposition, or reasoning only when the evaluation shows a specific failure [10].
5. **Assemble the template.** Order the parts: role and rules → context/data → task → output contract. Mark boundaries with one consistent delimiter style [1][3].
6. **Set generation parameters.** Temperature, top-p/top-k, max tokens, stop sequences, and (where supported) seed. Low temperature for extraction/classification, higher for ideation [3][5].
7. **Run on the tuning set and score it.** Use an exact metric when possible; use a rubric or an LLM judge when the output is open-ended [4][18].
8. **Diagnose the failure, not the vibe.** Is the model missing context, misunderstanding the task, ignoring the format, or lacking the capability? Each cause has a different fix.
9. **Iterate and keep the winner.** Change one variable at a time (wording, order, examples, parameters), re-score, and keep the baseline as the comparison point.
10. **Validate on the held-out set, then version and monitor.** Report the test score, not the tuning score; ship the prompt with an identifier and watch production quality [2][17].

### A template that separates the parts

```java
// A prompt template as a Java text block. Each section is labelled so the model can
// tell the instruction, the data, and the question apart. {code} is filled at runtime.
String template = """
        <role>
        You are a senior Java code reviewer.
        </role>

        <task>
        Review the code below and report only real defects.
        </task>

        <constraints>
        - List at most 5 issues.
        - For each issue give: file, line, problem, fix.
        - If there are no defects, say "no defects found".
        </constraints>

        <code>
        {code}
        </code>

        <question>
        What must change before this code is safe to merge?
        </question>
        """;
```

```java
// Fill the template and send one request. Low temperature keeps a review repeatable;
// maxTokens caps the answer so a chatty model cannot flood the review.
String review = chatClient.prompt()
        .user(u -> u.text(template).param("code", source))          // inject the data
        .options(ChatOptions.builder()
                .temperature(0.1)                                   // near-deterministic
                .maxTokens(800)                                     // hard output budget
                .build())
        .call()                                                     // synchronous call
        .content();                                                 // plain-text answer
```

```java
// Minimal evaluation loop: the prompt is a variable and the score decides whether it survives.
for (String candidate : candidates) {
    double total = 0;

    for (Example e : testSet) {                         // held-out examples, never the tuning set
        String output = ask(candidate, e.input());      // run the candidate prompt
        total += e.metric().score(output, e.expected()); // task metric, not "looks good"
    }

    // Compare against the human-written baseline; report the held-out average.
    System.out.println(candidate + " -> " + total / testSet.size());
}
```

### Doing it rightly — rules that survive contact with production

- **Write the contract before the prose.** State the input, the output shape, and the failure behavior; then make the wording serve that contract [4][10].
- **Use one delimiter style consistently.** Mixed XML, Markdown, and quotes inside one prompt make the boundaries ambiguous [1][3].
- **Prefer affirmative targets over long prohibition lists**, reserving prohibitions for hard boundaries [10].
- **Give the model an exit.** "If the context does not contain the answer, say so" prevents confident guessing in grounded tasks [3].
- **Keep prompts human-readable.** If nobody can explain why a phrase works, it will not survive the next model version [17].
- **Test the prompt against adversarial input**, not only happy paths; instructions and data share one context window [19].
- **Do not optimize without a budget.** Automatic prompt search can burn tokens indefinitely and overfit the metric; cap it and keep the baseline [9][17].

---

## 5) `Prompt Design` Use Cases

**Task families where designed prompts are the main control surface:**

| Use case | What the prompt must achieve | Why design matters |
| --- | --- | --- |
| Classification / routing | Fixed label set, no extra text | A wrong format breaks the parser even when the label is right [1] |
| Extraction → JSON | Schema adherence and null handling | Schema-constrained output is more reliable than "please return JSON" [5] |
| Summarization | Length, audience, what to keep/drop | Word-count and coverage are directly controllable [15] |
| RAG answer synthesis | Answer only from retrieved context, cite it | Grounding instructions reduce hallucination [5] |
| Code generation / review / translation | Correct API usage, tests, language idioms | Low temperature plus a review checklist changes defect rates [3] |
| Agents and tool use | When to call a tool, with which arguments, when to stop | The prompt is the policy of the loop (ReAct) [6] |
| LLM-as-judge / evaluation | A rubric, a scale, and a verdict format | The judge's prompt is itself a measurement instrument [18] |
| Multimodal analysis | How to read images/audio alongside text | Modalities must be referenced explicitly, not assumed [3] |
| Education and onboarding | Explanation depth, examples, checks for understanding | Audience and depth are prompt-level decisions [10] |
| Enterprise standardization | Same behavior regardless of who writes the request | Templates make quality reproducible across teams [2] |

**When prompt design helps most** [4][10][16]:

- The task is new and the model is general-purpose.
- The output must follow a strict format or policy.
- The same task runs repeatedly and can be templated.
- A model or version changed and behavior must be re-stabilized.
- The team needs a cheap first improvement before investing in RAG, tools, or fine-tuning.

**When it helps least:**

- The model lacks the required knowledge → use retrieval or tools.
- The task needs a skill the model does not have → fine-tune or change models.
- The bottleneck is latency or cost → choose a smaller model, cache, or shorten context.
- The model is a reasoning model that already plans internally → extra CoT instructions mostly add latency [16].

---

## 6) Pros & Cons

### Pros

- **Cheap and fast to change.** No training run, no weights, no deployment of a new model — just text [7].
- **Works with closed APIs.** It is the only steering surface when the provider exposes no parameters [9].
- **Measurable.** With an evaluation set, improvements can be quantified and regressions caught [4].
- **Composable with everything else.** RAG, tools, memory, and agents all depend on prompt-level contracts [5][6].
- **Interpretable.** A prompt can be read, reviewed, diffed, and explained, unlike a weight update [17].
- **Portable with care.** The same design can move between providers, though wording usually needs re-tuning [3].

### Cons

- **Brittle.** Small wording, order, or formatting changes can move results; prompt sensitivity is documented [2][11].
- **No universal best.** A prompt tuned for one model/dataset can fail on another ("no trend") [11].
- **Model drift.** A new model version can silently invalidate a tuned prompt [12].
- **Evaluation overfitting.** Optimization against a small set produces great scores that do not transfer [9][17].
- **Security surface.** Instructions and data share one channel, which makes direct and indirect **prompt injection** possible; OWASP ranks it as the top LLM application risk [19].
- **Token and latency cost.** Long prompts, examples, and reasoning traces increase both [16].
- **False sense of control.** Natural-language instructions are guidance, not enforcement; hard rules belong in code, schemas, and permissions [19].
- **Maintenance burden.** Prompts multiply per task, model, locale, and tenant; without versioning they become unmanageable [12].
- **Tricks expire.** Techniques that were decisive in 2022 (e.g. "let's think step by step") are absorbed by instruction tuning and reasoning models [16].

---

## 7) Why We Needed `Prompt Design`

### The root problem

A language model is a conditional text generator: it produces the next token given everything in its context. The same weights can translate, classify, summarize, or hallucinate depending only on what is in that context. Before prompt design was a discipline, there was no standard way to tell a model what task to perform — fine-tuning required labelled data, compute, and access to the weights. **The prompt became the only interface available to everyone** [7][9].

The problem has three parts:

1. **Intent is under-specified.** A short request leaves role, context, constraints, and format for the model to guess [8].
2. **The space is huge and non-obvious.** Wording, order, examples, and parameters interact; humans cannot search that space reliably by hand [9].
3. **Behavior is model-specific and unstable.** The same prompt is not portable across models or versions, so the artifact must be tested, not assumed [11][12].

### History and the decisions that led here

> Dates and events below are cross-checked against the primary papers and two secondary histories [27][28].

- **2019 — LAMA probe.** Cloze-style sentences extract facts from a frozen model, proving the input alone can steer behavior [20].
- **2020 — GPT-3 / in-context learning.** A 175B model performs new tasks from a handful of examples in the prompt, with no gradient updates. The prompt becomes the interface, and "prompting" becomes a practice [7].
- **2021 — Prompt programming and the survey.** Practitioners argue that a well-designed zero-shot prompt can beat few-shot; *Pre-train, Prompt, and Predict* names the paradigm shift and formalizes prompt templates and answer engineering [21][22].
- **2022 — Reasoning becomes promptable.** Chain-of-thought shows that structure, not just content, unlocks multi-step reasoning [13]; self-consistency adds sampling and voting [14]. **InstructGPT / RLHF** shows a 1.3B instruction-tuned model preferred over 175B GPT-3, beginning the absorption of prompting tricks into training [23]. ChatGPT launches and prompting becomes mass-market.
- **2023 — Production patterns and hype.** RAG, tool use, and agent frameworks turn prompting into system design; automated methods (APE, DSPy) treat prompts as parameters to optimize [9][24]; "prompt engineer" becomes a job title, briefly and controversially [25].
- **2024 — Context engineering and long context.** Million-token windows and agentic loops shift attention from clever phrasing to what enters the context, in what order, with which tools [6].
- **2025–2026 — Reasoning models and evaluation.** Models reason internally, so explicit CoT instructions lose value [16]; the field's center of gravity moves to specifications, structured outputs, evaluation, and security [17][19]. The "prompt engineering is dead" argument is really an argument that *tricks* died while *design and evaluation* became mandatory [11].

### The evidence that settled the argument

- **Instruction tuning beats clever wording.** A 1.3B InstructGPT model was preferred over 175B GPT-3, showing that much of the early "magic" was compensating for models that had not been trained to follow instructions [23].
- **Prompt adaptation is real and measurable.** In a preregistered experiment (3,750 participants, ~37,000 prompts), prompt adaptation accounted for **roughly half** of the performance gain from a model upgrade — but only on the task with fixed evaluation criteria and an unambiguous goal; on the open-ended creative task the model's own capability drove the gain. That "adapt the input to the model" layer is exactly what a prompt design process (or an enhancer) automates [26].
- **The effect is not free.** The same study warns that automated rewriting aligned with the task objective helps only modestly, and misaligned automated rewriting **actively undermines** the gain from a better model; separate prompt-optimization studies report overfitting and unexplainable phrasings [17][26].

> From author: this note defines the design discipline. `Prompt Enhancer.md` covers the system that automates it, and `Prompt Enhancer with Spring AI.md` covers building that system in Java.

---

## References

**Section 1 — What is prompt design**
1. Google — Prompt design strategies: https://ai.google.dev/gemini-api/docs/prompting-strategies
2. Schulhoff et al. — The Prompt Report: A Systematic Survey of Prompt Engineering Techniques (arXiv:2406.06608): https://arxiv.org/abs/2406.06608
3. OpenAI — Prompt engineering guide: https://platform.openai.com/docs/guides/prompt-engineering
4. Anthropic — Prompt engineering overview: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview
5. Spring AI — Prompts: https://docs.spring.io/spring-ai/reference/api/prompt.html
6. Anthropic — Building effective agents (context engineering): https://www.anthropic.com/engineering/building-effective-agents
7. Brown et al. — Language Models are Few-Shot Learners (arXiv:2005.14165): https://arxiv.org/abs/2005.14165
8. PromptHub — A Complete Guide to Meta Prompting: https://www.prompthub.us/blog/a-complete-guide-to-meta-prompting
9. Zhou et al. — Large Language Models Are Human-Level Prompt Engineers (APE, arXiv:2211.01910): https://arxiv.org/abs/2211.01910

**Section 2 — Properties**
10. A Tutorial on Prompt Engineering: From Messy Thoughts to AI Workflows (arXiv:2609.22249): https://arxiv.org/abs/2609.22249
11. IEEE Spectrum — AI Prompt Engineering Is Dead (VMware prompt-sensitivity study): https://spectrum.ieee.org/prompt-engineering-is-dead
12. Amazon Web Services — Prompt engineering best practices / versioning: https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-engineering-guidelines.html
13. Wei et al. — Chain-of-Thought Prompting Elicits Reasoning in Large Language Models (arXiv:2201.11903): https://arxiv.org/abs/2201.11903
14. Wang et al. — Self-Consistency Improves Chain of Thought Reasoning (arXiv:2203.11171): https://arxiv.org/abs/2203.11171

**Section 3 — Assumptions & Expectations**
15. Anthropic — Prompt engineering for business performance: https://www.anthropic.com/news/prompt-engineering-for-business-performance
16. Wharton Generative AI Labs — The Decreasing Value of Chain of Thought in Prompting: https://gail.wharton.upenn.edu/research-and-insights/tech-report-chain-of-thought/
17. A Systematic Survey of Automatic Prompt Optimization Techniques (arXiv:2502.16923): https://arxiv.org/abs/2502.16923
18. Zheng et al. — Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena (arXiv:2306.05685): https://arxiv.org/abs/2306.05685

**Section 4–6 — How it works, use cases, pros & cons**
19. OWASP — LLM01:2025 Prompt Injection: https://genai.owasp.org/llmrisk/llm01-prompt-injection/
20. Petroni et al. — Language Models as Knowledge Bases? (LAMA, arXiv:1909.01066): https://arxiv.org/abs/1909.01066

**Section 7 — Why we needed it**
21. Reynolds & McDonell — Prompt Programming for Large Language Models (arXiv:2102.07350): https://arxiv.org/abs/2102.07350
22. Liu et al. — Pre-train, Prompt, and Predict: A Systematic Survey of Prompting Methods in NLP (arXiv:2107.13586): https://arxiv.org/abs/2107.13586
23. Ouyang et al. — Training language models to follow instructions with human feedback (InstructGPT, arXiv:2203.02155): https://arxiv.org/abs/2203.02155
24. Khattab et al. — DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines (arXiv:2310.03714): https://arxiv.org/abs/2310.03714
25. MIT Technology Review — Job titles of the future: AI prompt engineer (2024): https://www.technologyreview.com/2024/04/24/1091125/ai-prompt-engineer-generative-ai-job-titles/
26. Prompt Adaptation as a Dynamic Complement in Generative AI Systems (arXiv:2407.14333): https://arxiv.org/abs/2407.14333

**Background used for the history timeline**
27. GeraQuest — A Short History of Prompt Engineering (2020–2026): https://geraquest.com/blog/history-of-prompt-engineering
28. Taskade — History of Prompt Engineering: From Magic Words to Context Engineering: https://www.taskade.com/blog/prompt-engineering-history
