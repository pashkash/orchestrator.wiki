# An Engineering Approach to AI Development: Semantic Framework and Managed Orchestration

## Working Title

**The Illusion of Pure Autonomy: How a Software Cage and Semantic Framework Turn an AI Agent into an Engineer**

Alternative options:
- **Rigid Pipeline and Flexible Agent: Architecture for Predictable AI Development**
- **Context Engineering over RAG: How We Forced the Agent to Read Documentation**
- **From Prompts to Pipelines: LangGraph, OpenHands, and the Death of the "Deus ex Machina"**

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

1. `collect`
2. `plan`
3. `execute`
4. `validate`
5. `human_gate`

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
- Context;
- Plan;
- Hypotheses;
- Decisions;
- Execution artifacts;
- Review/test state;
- Evidence and rollback considerations.

This is needed not for bureaucracy, but for managing multi-pass work:

- The second and third passes must rely on the same state;
- The human and the agent must see the same context;
- Decisions must not be recreated from the model's memory;
- Errors and replans must be observable.

This is why the external task artifact acts as the **working memory of the process**, not just a report.

---

## 10. Universal Quality Loop: `TaskUnit`

Inside the working phases, the same pattern is used — **UNIVERSAL EXECUTION PIPELINE**:

**`executor -> reviewer -> tester -> guardrails`**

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

For example, a Python script parses `TASK.md`, checks that all `[ ]` checkboxes are closed, and if not—it returns OpenHands for rework (`NEEDS_FIX_EXECUTOR`) with strict feedback. This guarantees quality without wasting tokens on AI checking basic things.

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

Semantic markup fixes the meaning of a method next to its implementation:

- `pre`;
- `post`;
- `invariant`;
- `modifies`;
- `errors`;
- `depends`;
- `idempotent`;
- `logs`.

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

Its engineering value is that we force the system to write logs in such a way that OpenHands (Tester) can instantly find the cause of an error via `grep`, rather than reading thousands of lines of garbage:

- There are stable address tokens;
- There is a `trace_id`;
- There is a clear event format;
- It is easy to link expectation, ground truth, and error path.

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

## 16. Final Positioning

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

*I invite you to discuss! The source code of the orchestrator, examples of semantic markup, and guide templates can be found in this repository*

---