# Rigid Pipeline and Flexible Agent: Architecture for Predictable AI Development

---

## Abstract

Giving an agent the prompt "write the backend" and waiting for a miracle is a path to nowhere. Agents lose context, ignore checklists, run in circles, and cannot evaluate the quality of their own work. This article describes an approach to AI development where the illusion of pure autonomy is replaced by a strict division of labor.

Orchestration, cycles, and checks are deterministic code (LangGraph + Python). Writing code, analysis, and planning are the LLM (OpenHands). The approach is based on:

- A semantically annotated documentation layer (Context Engineering);
- External task memory via task cards;
- A fixed phase-driven pipeline: `collect -> plan -> execute -> validate -> human_gate`;
- A universal quality loop `TaskUnit`, where Python guardrails act as a "software cage" for the model.

This framework makes multi-pass work with AI predictable: the system forces context acquisition, strictly enforces checklist completion, supports review/test loops, and provides diagnostic support through logs that can simply be "grepped" rather than read by the thousands of lines.

---

## 1. Problem Statement

The main practical problem with AI agents in development is not that the model "sometimes makes mistakes." Model errors are expected. The problem is that we try to use the LLM as a "Deus ex Machina".

Without a strictly managed process, a human is forced to manually patch all the gaps around the model's response. In practice, it looks like this:

- The agent proposes a solution;
- A human separately checks if standards are violated;
- Then separately asks for a review;
- Then separately asks to run tests;
- Then separately restores missing context;
- Then manually explains to the model via logs what exactly happened during the integration run.

This workflow scales poorly. Even if the model is strong, most of the time is spent not on creating the solution, but on **routine management of the response quality**.

This leads to an important engineering conclusion: the system should not be built around the idea that "the agent must do everything itself," but around the idea of **division of labor**. Orchestration and checks are strict code, while writing code and planning are the LLM.

---

## 2. System Design Goals

If we formulate the task from an engineering perspective rather than a marketing one, such an AI system must have the following goals.

### 2.1. Reduce Manual Supervisory QA

The system must automatically demand from the agent what a human would otherwise ask manually:

- Do not forget the review;
- Do not forget testing;
- Do not skip a mandatory artifact;
- Do not start execution without sufficient context;
- Do not bypass compliance and local conventions.

### 2.2. Preserve the Strengths of the LLM

The model remains useful where heuristic choices are needed:

- How to decompose the task;
- How to interpret domain context;
- How to propose an implementation;
- How to read logs and understand what actually happened;
- How to conduct a meaningful review.

### 2.3. Move Memory from Chat to Artifacts

Chat history is a poor fit for working memory:

- It is noisy;
- It is hard to audit;
- It degrades in long sessions;
- It is not a stable source of truth for the human and the agent.

### 2.4. Make Quality Reproducible

Critical steps must depend not on the operator's discipline or a "lucky prompt," but on an explicit process:

- Which phases to pass;
- Which documents to read;
- What to return as a result;
- When to replan;
- When to stop and hand the decision over to a human.

---

## 3. Architectural Principle: Separate Control and Thinking

The key idea of the system is to explicitly separate two layers.

### 3.1. Deterministic Layer

This layer must not depend on the probabilistic nature of the model:

- Phase graph;
- Allowed transitions;
- Status model;
- Mandatory output formats;
- Minimum guardrails;
- Escalation points;
- Human-in-the-loop rules.

This layer must live in code and configuration.

### 3.2. Probabilistic Layer

This is the layer where the LLM is truly strong:

- Gather missing context;
- Understand which information is relevant to the task;
- Build a decomposition;
- Execute a subtask within a domain;
- Interpret diagnostic signals;
- Propose a fix;
- Conduct a meaningful review.

In other words, the model should answer the question **"how to solve the subtask"**, but it should not arbitrarily answer the question **"how the entire process is structured"**.

This is the transition from a "free agent loop" to a **Rigid Pipeline**.

### 3.3. Division of Responsibility: Code, Model, and Human

| Level | Who is Responsible | Example Tasks |
|---|---|---|
| **Orchestration & Control** | **Deterministic Code (Python / LangGraph)** | Phase routing, checking checklist completion, validating JSON/YAML contracts, stopping on errors, invoking the right agents. |
| **Thinking & Execution** | **LLM (OpenHands / Prompts)** | Writing code, searching logs (grep), reading guides, planning subtasks, semantic review, fixing bugs. |
| **Strategy & Decisions** | **Human (Human Gate)** | Approving architecture, resolving unresolvable conflicts, approving deployments, adjusting business logic. |

---

## 4. Comparing Approaches

To understand why this specific architecture was chosen, it's useful to compare it with popular alternatives:

- **ReAct / Autonomous Agents (AutoGPT):** The agent decides what to do next. *Con:* It quickly loses its mind on long tasks, gets stuck in loops, ignores local standards, and requires a massive context window.
- **Naive RAG:** Vector search across the entire codebase. *Con:* Poor recall for code, loses causal relationships, feeds the model garbage instead of rules.
- **Devin-like:** A powerful model in a closed sandbox with tools. *Con:* A black box. If the agent takes a wrong turn, it's hard for a human to intervene mid-process and fix the belief state (the agent will just say "I'm working" and continue breaking the build).
- **Rigid Pipeline + Context Engineering (Our Approach):** The model is locked into strict phases. Context is provided via semantic guides. Errors are caught by scripts. *Pro:* Predictability, manageability, cheap debugging, and transparency for the human.

---

## 5. Why a Hard Pipeline is Needed

Most agentic systems start with a loop like:

- think,
- act,
- observe,
- think again.

This is convenient for a demo, but poorly suited for an engineering environment where:

- Different types of tasks require different knowledge;
- There are mandatory local standards;
- You need to distinguish between a lack of context and an implementation error;
- It is crucial to understand when the agent must stop.

Therefore, the top-level process is fixed as a pipeline:

```mermaid
graph TD
    Start((Start)) --> Collect[1. Collect<br/>Context & Baseline]
    Collect --> Plan[2. Plan<br/>Decompose to Subtasks]
    Plan --> Execute[3. Execute<br/>Domain Roles]
    Execute --> Validate[4. Validate<br/>Cross-domain Check]
    Validate --> HumanGate{5. Human Gate<br/>Approval / Escalation}
    HumanGate -->|Approve| Done((Done))
    HumanGate -->|Replan| Plan
    HumanGate -->|Fix| Execute
```

Such a pipeline is needed not for "rigidity for rigidity's sake," but to remove repetitive control noise from human work:

- Reminding the agent to gather context;
- Reminding it to review;
- Reminding it to test;
- Manually deciding when a replan is needed;
- Manually explaining that a dangerous operation cannot be done without approval.

---

## 6. Phase Model and Its Engineering Meaning

### 6.1. `collect`: Managed Context Acquisition

The `collect` phase exists because obtaining the full context for a task is complex work in itself.

An important practical fact: the model usually **does not know in advance which guides to read**. It does not know:

- Which domain is actually affected by the task;
- Which standards are mandatory;
- Which runbooks are related to the change;
- Which parts of the knowledge layer must be opened before execution begins.

Therefore, `collect` is not just a "prep step." It is a separate engineering phase that:

- Defines the scope;
- Gathers a baseline snapshot;
- Finds relevant guides and skills;
- Extracts important constraints;
- Prepares data for planning.

From this perspective, the `collector` can be understood as **Context Engineering**. Essentially, it is an earlier and more controlled alternative to heavy agentic RAG:

- The system first forcibly brings the agent to the right set of context;
- Then the agent locally builds a search through code and artifacts;
- Rather than trying to "guess everything itself" on the fly.

### 6.2. `plan`: Decomposition into a Mutable Plan

After the baseline is gathered, the task is translated into a mutable plan of subtasks with dependencies.

This is needed not for a pretty list of steps, but to reduce cognitive load:

- The executor no longer holds the entire project scope in its head;
- An explicit dependency structure appears;
- The plan itself can be validated separately;
- You can distinguish between a planning problem and an execution problem.

### 6.3. `execute`: Domain Specialization within a Controlled Loop

In the `execute` phase, the task is handed over to a role of the appropriate type:

- backend,
- devops,
- architect,
- etc.

OpenHands acts here not as an omnipotent mind, but as a replaceable Worker that performs a strictly typed micro-task and returns a `StructuredOutput`.

### 6.4. `validate`: Cross-Cutting Control

The `validate` phase is needed to check the system as a whole after a set of local successful steps:

- Are the changes coordinated across domains?
- Are there any conflicts?
- Was the plan formally completed but practically broken?
- Is a replan needed?
- Is a human decision required?

### 6.5. `human_gate`: Controlled Stop

`human_gate` is not an emergency patch inside the agent, but a mandatory architectural component at the graph level. It is needed where:

- A business decision is missing;
- The operation is dangerous;
- The context is ambiguous;
- The cost of an error becomes higher than the cost of the team lead's time.

Thus, the phase model distributes work so that the system knows not only how to act, but also **how to correctly not act**.

---

## 7. Context Engineering: Smart Guides Instead of Complex RAG

For an agent to work stably within a specific project, full access to the code is not enough. A **curated knowledge layer** is needed, optimized for both the human and the model.

Different types of documents are used in this layer:

- `guides` — domain and architectural knowledge;
- `skills` — step-by-step runbooks for repeatable operations;
- `roles` — specialization of behavior, knowledge, and constraints;
- `standards` — unified formats for code, logs, documentation, and roles;
- `templates` — standard artifacts.

Spinning up Vector DBs and knowledge graphs for code is expensive, slow, and often yields poor recall. Searching for a strict architectural invariant using cosine distance is like searching for the meaning of life by word matching: you'll find a lot of similar text, but you're unlikely to grasp the essence. The key thesis of our approach: documentation ceases to be passive text and becomes an **operational part of runtime thinking** via Domain/Role Guides + Semantic Markup.

### 7.1. Why Semantic Markup for Guides is Needed

Standard markdown poorly distinguishes types of knowledge. For a model, it is just linear text.

Semantic markup introduces stable categories:

- `AI:DECISION` — why the system is designed this way;
- `AI:GUARDRAILS` — what must not be violated;
- `AI:CURRENT_STATE` — the actual current state;
- `AI:TODO` — technical debt and roadmap;
- `AI:ANCHOR` — stable navigation points between documents.

This provides several engineering advantages:

1. You can search not just for text, but for the specific type of knowledge.
2. Less noise when loading context.
3. Easier to build cross-guide navigation.
4. The human and the agent rely on the same semantic contract.

### 7.2. Why This is Useful Even Without Heavy RAG

For engineering tasks, retrieval by embeddings often yields poor recall. The problem is usually not finding a "similar piece of text," but not losing:

- Domain boundaries;
- Architectural decisions;
- Invariants;
- Actual prohibitions;
- The difference between policy and current state.

It is easier for the agent (the `collector`) to read `BACKEND_GUIDE.md` and extract the necessary sections by semantic tags than to rely on blind cosine search.

Even knowledge about the DB, infrastructure, and runtime specifics can initially be stored in annotated guides, from which the necessary fragment is pulled via a tool/skill. This is cheaper and more reliable than building a heavy semantic backend before it becomes clear that you can't live without it.

---

## 8. Skills as a Procedural Layer

A guide answers the questions:

- What is this layer?
- Why is it designed this way?
- Where are the constraints?

A skill answers a different class of questions:

- Exactly how to perform a procedure;
- In what order to proceed;
- What to check before and after;
- How stage differs from prod;
- Where the typical agent mistakes are.

This is important because even a strong model on a repeatable operational task often wastes effort reinventing an already known runbook.

Skills reduce this loss:

- Make standard operations reproducible;
- Reduce the risk of dangerous improvisation;
- Maintain environment-specific distinctions;
- Allow the system not to "know everything," but to quickly activate the right procedure based on a symptom.

---

## 9. External Task Memory

The next layer is the task card as an external `Belief State`.

The reason is simple: a complex task is almost never solved in one pass, and chat history is a poor fit for stable working memory.

A task card records:

- Goal;
- Task context;
- Execution plan;
- Hypotheses and decisions;
- Structured output and review/test state;
- Evidence and rollback considerations;
- Product requirements that were read or changed;
- Open questions and notes;
- Commits and **documentation updates (Guides Changes) to prevent knowledge drift**.

This is needed not for bureaucracy, but for managing multi-pass work:

- The second and third passes must rely on the same state;
- The human and the agent must see the same context;
- Decisions must not be recreated from the model's memory;
- Errors and replans must be observable.

This is why the external task artifact acts as the **working memory of the process**, not just a report.

Below is an abbreviated example. In a real task card, fields such as `Parent`, `Areas`, `Created at`, `Updated at`, `Reviewer feedback`, `Product Requirements files read and changes`, `Open Questions and Notes`, and `Commits` are also mandatory and should not be skipped. Because the same template is used for both `Task` and `Subtask`, the example below shows an **executor / subtask-style card** with a filled `StructuredOutput`; in a parent `TASK.md`, this block is usually aggregated from neighboring subtask files rather than filled manually.

**Example of a typical subtask card (abbreviated):**
````markdown
# Task 2026-04-02_0123__add-payment-method

## Meta
- Status: in_progress
- Parent: none
- Role: backend
- Areas: backend
- Repos:
  - /root/dev-stage-squadder/app
- Created at: 2026-04-02 01:23
- Updated at: 2026-04-02 01:41
- Template ver 0.3

## Cognitive State
### Goal
Add Stripe support to the payment gateway.
### Task context
Read `PAYMENT_GUIDE.md`. Stripe API keys are already in the Vault.

## Execution Plan
- [x] Study the current `PaymentProviderInterface`
- [x] Implement `StripeProvider`
- [ ] Write integration tests (in progress)

## StructuredOutput
<structured_output role="backend">
```yaml
task_id: "2026-04-02_0123__add-payment-method"
subtask_id: "backend-stripe"
role: "backend"
status: "failed"
changes: ["app/src/Payment/StripeProvider.php"]
commands_executed: ["composer require stripe/stripe-php"]
tests_passed: []
commits: []
warnings: ["Tests are failing due to the Stripe API mock"]
escalation: null
summary: "Implementation is ready, but tests are failing."
```
</structured_output>

## Review
- Reviewer verdict: pass
- Reviewer feedback: The code matches the interface, but the test harness needs rework.
- Tester result: fail (mocking error)

## Result/Answer
- StripeProvider was added, but the task is not complete because the integration tests are still failing.
### Evidence
- [ ] API Tests passed
- [x] Logs confirm (Stripe API returns 200 in dev mode)
- [x] Reviewed by: Agent
### Rollback Plan
- [x] Revert composer.json and delete StripeProvider.php

## Details
### History / Decisions / Contracts
- D1: Decided to use the official Stripe SDK instead of raw Guzzle (according to PAYMENT_GUIDE).

### Hypotheses
- H1: The issue is localized in the test mock rather than the production integration.

### Product Requirements files read and changes
- Not applicable: the task is technical/infrastructural and does not change product requirements.

### Open Questions and Notes
- Q1: Do we need a dedicated helper for mocking Stripe webhook signatures?
- N1: Without updating the guide, the next agent will likely repeat the same mistake.

## Commits
- none

## Guides Changes
- PAYMENT_GUIDE.md — added a section on mocking Stripe in tests.
````

---

## 10. Universal Quality Loop: `TaskUnit`

Inside the working phases, the same pattern is used — **UNIVERSAL EXECUTION PIPELINE**. At the conceptual level, this is the cycle `executor -> reviewer -> tester`, but in the real runtime mandatory guardrails are inserted between each step, so the actual loop looks like `executor -> guardrails -> reviewer -> guardrails -> tester -> guardrails`:

```mermaid
graph LR
    Input[Subtask] --> Exec[Executor<br/>LLM]
    Exec --> G1{Guardrails<br/>Python}
    G1 -->|Fail| Exec
    G1 -->|Pass| Rev[Reviewer<br/>LLM]
    Rev --> G2{Guardrails<br/>Python}
    G2 -->|Fail| Rev
    G2 -->|Pass| Test[Tester<br/>LLM]
    Test --> G3{Guardrails<br/>Python}
    G3 -->|Fail| Test
    G3 -->|Pass| Output[Structured<br/>Output]
    
    Rev -.->|Needs Fix| Exec
    Test -.->|Needs Fix| Exec
```

In the specific implementation, Python guardrails are placed after every LLM step. The engineering meaning: **do not trust a single pass and a single representation of quality**.

### 10.1. Why a `reviewer` is Needed

Why are LLM reviewers insufficient on their own? **They are prone to sycophancy.** Two language models left without strict boundaries quickly turn into a mutual admiration club, where any generated code is declared brilliant.

A reviewer is needed as an independent loop:

- Check completeness;
- Catch missed constraints;
- Evaluate substantive adequacy;
- Return feedback for the next pass.

### 10.2. Why a `tester` is Needed

Even a good review does not replace checking observable behavior. A `tester` is needed to:

- Run relevant checks;
- See runtime signals;
- Rely on real effects, not the model's explanation;
- Turn integration problems into data for the next pass.

### 10.3. Why `guardrails` are Needed

Guardrails are a "software cage" for the AI. Not all problems need to be solved by another model.

If the agent:

- Did not return the mandatory format;
- Forgot a required field;
- Did not fulfill the minimum contract;
- Skipped a mandatory output type,

this should be caught by deterministic code, not expensive repeated reasoning.

For example, a Python script parses `TASK.md`, checks that all `[ ]` checkboxes are closed, and that the `<structured_output>` block contains exactly 10 mandatory YAML fields (including `changes`, `commits`, `tests_passed`). If anything is missing, the script itself returns OpenHands for rework with the pipeline status `NEEDS_FIX_EXECUTOR`. It is important that this is a **pipeline repair-loop status**, not a `structured_output.status` value: the artifact itself stores portable statuses such as `done | failed | escalated | cancelled`. This guarantees quality without wasting tokens on AI checking basic things.

This is how hard parts relieve the human of the most useless burden: manually forcing the model to be process-accurate.

---

## 11. LangGraph and OpenHands: Separating Control Plane and Execution Plane

The combination of these two components is useful because they solve different tasks.

### 11.1. LangGraph as the Control Plane

LangGraph is needed not as "just another AI framework," but as:

- The executor of the phase state machine;
- An environment for status-driven routing;
- An interrupt/resume point;
- A container for pipeline state.

Its role is to guarantee that the process follows a permissible trajectory.

### 11.2. OpenHands as the Execution Plane (Headless API)

OpenHands is needed where real action is required:

- Launch via Headless API (through AgentDriver);
- Run commands;
- Get output;
- Modify code;
- Return the step result.

That is:

- **LangGraph manages State and cycles**;
- **OpenHands executes a micro-task and returns a StructuredOutput**.

This is an important architectural separation: the same LLM should not simultaneously determine the entire route and execute every step without external control.

---

## 12. SEM and AI-friendly Logging: Logs for `grep`, Not for Reading

For an AI to not only generate code but also stably work with an existing system, the code itself must be more machine-readable.

Two standards are used for this.

### 12.1. SEM as an Anti-Drift Contract

Semantic markup fixes the meaning of a method next to its implementation. In the standard, this is not an arbitrary comment: SEM has a **stable id**, all fields are mandatory, the order is fixed, and in PHP it uses plain `//` / `/* */` comments to avoid conflicts with docblock annotations and generators. In the repository itself, human-facing fields such as `use_case` and `feature` are written in Russian; the example below is translated into English for readability.

**Example of an SEM contract in PHP:**
```php
// SEM_BEGIN billing.payment_service.withdraw:v1
// type: METHOD
// use_case: Withdraws funds from user balance
// feature:
//   - Subscription payment or one-time service
// pre:
//   - user.isActive() == true
//   - user.balance >= amount
// post:
//   - user.balance == oldBalance - amount
// invariant:
//   - user.id remains unchanged
// modifies (internal):
//   - db.users
//   - db.transactions
// emits (external): -
// errors:
//   - InsufficientFundsException: pre[1] violated
// depends:
//   - TransactionRepository
// sft: withdraw money from user balance after checking constraints
// idempotent: false
// logs: command: kubectl logs -n app -l app=php-fpm | grep PaymentService
public function withdraw(User $user, int $amount): void {
    // === PRE[1]: user.balance >= amount ===
    if ($user->balance < $amount) {
        throw new InsufficientFundsException();
    }
    // implementation...
}
// SEM_END billing.payment_service.withdraw:v1
```

This solves two tasks.

First — current:

- Code and its meaning drift less from each other;
- A reviewer can compare the implementation with the declared contract;
- The next agent can more easily understand the intent of the block, not just the syntax.

Second — strategic:

- Code begins to be indexed not only by name and function body,
- But also by meaning, side effects, invariants, and intended use case.

This creates a solid foundation for a future semantic fetch/indexing layer.

### 12.2. AFL as a Runtime Interface for Human and Agent

AI-friendly logging is needed not only for observability.

Its engineering value is that we force the system to write logs in such a way that OpenHands (Tester) can instantly find the cause of an error via `grep`, rather than reading thousands of lines of garbage. The critical part of the concept is not just "structured logs," but the **`[BELIEF] -> [GROUND] -> [DELTA]`** triad: what the system expected, what it actually got, and where exactly the mismatch occurred.

**Example of an AI-Friendly Log (AFL):**
```text
[MatrixClient][createRoom][ExternalCall][BELIEF] trace_id=req-123-abc | Expecting room creation. task_id=42, attempt=1/3
[MatrixClient][createRoom][ExternalCall][GROUND] trace_id=req-123-abc | response received. status_code=500, attempt=1/3
[MatrixClient][createRoom][ExternalCall][DELTA] trace_id=req-123-abc | expected_status=2xx, actual_status=500. task_id=42
[MatrixClient][createRoom][ErrorHandled][ERR:EXTERNAL] trace_id=req-123-abc | Matrix API 5xx. task_id=42, status_code=500, attempt=1/3
```

This is especially important in integration tests. If the agent can:

- Run the check;
- Look at structured logs;
- Localize the point of divergence;
- Build a hypothesis and make the next pass,

then the human ceases to be a manual translator between the system and the model.

This is why logging in such a framework is not just a support function, but part of the self-correction mechanism.

---

## 13. How This Approach Improves Development Quality

In short, this approach improves quality not through a "smarter answer," but through **better management of the cycle of obtaining and refining the answer to an engineering-acceptable state**.

The practical effects are as follows.

### 13.1. Reduced Decision Drift

Because decisions are anchored in:

- guides;
- standards;
- skills;
- role contracts;
- task artifacts.

### 13.2. Reduced Freedom for Harmful Improvisation

Because there are:

- A phase graph;
- A status model;
- Guardrails;
- Controlled escalation.

### 13.3. Increased Reproducibility

The same types of tasks go through the same framework:

- collect;
- plan;
- execute;
- validate.

### 13.4. Simplified Audit and Debugging

You can see:

- What context was gathered;
- What plan was built;
- What exactly was changed;
- What checks were performed;
- Where the failure occurred;
- Why a replan or escalation arose.

### 13.5. Multi-Pass Work Ceases to be Chaos

AI rarely gives a perfect result on the first pass. Therefore, the real goal is not to eliminate repeated passes, but to make them controlled:

- The first pass forms the baseline;
- The second corrects substantive feedback;
- The next uses runtime signals and logs;
- A human connects only at the nodes where it is truly needed.

---

## 14. Why Context Engineering is More Useful Than "Immediately Building a Big Agentic RAG"

When designing such systems, there is a natural desire to immediately build a heavy knowledge stack:

- Vector index;
- Graph of entities;
- Semantic database;
- Auto-updating retrieval layer.

This may be justified later, but in the early stages, it is often overkill.

A more lightweight path consists of something else:

- Annotated guides act as the knowledge layer;
- `collector` is responsible for managed context acquisition;
- Anchors and cross-guide links maintain navigation;
- Skills cover repeatable procedures;
- Local code search picks up details near the change point.

This approach is cheaper, more understandable, and easier to review. At the same time, it does not close the door to stronger semantic retrieval in the future; on the contrary, it prepares a high-quality foundation for it.

---

## 15. Scaling: From a Single Task to Spec-Driven Development

In this article, we look at the pipeline using the example of a single task (`TASK.md`). But the semantic framework is designed modularly, making it easy to scale to large projects and the full lifecycle.

### Expanding the Flow (Upstream and Downstream)
The described cycle `collect → plan → execute → validate` is the Execution Core.

- **Upstream (Before Development):** Beyond the scope of this article are the phases of product requirements and system architecture. They can also be formalized through their own graphs, outputting an architectural manifest.
- **Downstream (After Tests):** A logical continuation of the flow are the `deploy` and `monitor` phases. The agent, using DevOps guides and skills, rolls out the release and monitors metrics, returning to the cycle upon alerts.

### Spec-Driven Task Generation
For large features, a Spec-Driven approach is used. An architectural agent (or a human) writes a high-level specification, and then the system generates a tree of strictly typed `TASK.md` files for AI workers. Each micro-task goes into its own isolated TaskUnit.

### Modular Management
Since management in this framework is separated from execution, management becomes modular. It is easy to add a "methodology router": use a strict waterfall-like flow with deep review for one part of the project, and a fast agile cycle for another. The executing agents (OpenHands) won't even know about the methodology change, as they work inside a standardized "software cage."

---

## 16. Pipeline Economics: Model Routing (Frontier vs SLM)

This strict division of labor has another non-obvious but powerful consequence: **economic efficiency**.

In the classic approach, you are forced to use the most expensive and heavy models (Frontier models) for all tasks because the agent must hold the entire project context in its head and make architectural decisions at every step.

In our semantic framework, tasks are strictly isolated. This allows for **model routing based on complexity**:

- **Expensive models (Frontier)** are used in the `collect` and `plan` phases, and as the `reviewer`. Their job is to analyze the architecture, write the specification, decompose the task into `TASK.md` files, and conduct a deep semantic review.
- **Cheap and fast SLMs (Small Language Models)** are used in the `execute` phase. Modern open models (e.g., in the 27B-31B class like Gemma or Qwen) show outstanding coding benchmarks but often fail at complex system planning.

Here, their weakness is mitigated by the architecture. Why is an SLM excellent for coding? Because thanks to the pipeline, **it doesn't need to think about the architecture**. It receives a perfect micro-task: gathered context, a precise plan, semantic contracts (SEM), and ready-made interfaces.

Its only job is to quickly and cheaply "type out" the code according to the contract. If it makes a syntax error or forgets to close a checklist, free Python guardrails will catch it. If it makes a logical error, the expensive `reviewer` will send it back for rework.

As a result, the cost of generating a feature drops dramatically, the speed (Time-to-First-Token of smaller models) increases significantly, and the final quality is maintained by the rigid framework of the pipeline.

---

## 17. Final Positioning

This approach should not be described as a "fully autonomous AI engineer."

The following is much more accurate:

> This is an engineering pipeline where the LLM is embedded into a system of documents, artifacts, phases, roles, and checks.
> The goal of the system is not to get a perfect answer on the first pass, but to make joint refinement with AI manageable, reproducible, and cheap in terms of human attention.

This is exactly the point of the hard parts:

- They do not replace reasoning;
- They remove the routine of control;
- They reduce the number of meaningless manual reminders to the model;
- They turn repeated passes from a chaotic dialogue into an engineering process.

And semantic docs, skills, SEM, task memory, and logging give the model structured support where reasoning is truly needed.

---

## Conclusion: The Future of Development

If we formulate the main conclusion of the article in one sentence, it would be this:

**Context engineering and pipeline architecture are more important than model size.**

A model can be very strong, but without:

- Phase control flow,
- External memory,
- A structured knowledge layer,
- Review/test loops,
- Diagnostically useful logs,

it quickly turns a human into a manual supervisory runtime.

When process management and layer responsibilities are properly separated, AI ceases to be an "interesting demo with tool calling" and begins to become a **managed engineering subsystem**.

---

*I invite you to discuss! The source code of the orchestrator, examples of semantic markup, and guide templates can be found in this repository.*
