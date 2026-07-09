# Agent system architecture standards

Framework-agnostic. These are the review criteria for any agentic service design.

## Separation of concerns — five layers
Every agent service separates these; mixing them is the primary architectural smell:

| Layer | Contains | Rule |
|---|---|---|
| **Policy** | Instructions/prompts, guardrail definitions, routing rules, model/effort selection | Versioned artifacts, reviewable like code, separate from plumbing. Changing behavior must not mean editing the runtime. |
| **Runtime** | Run loop, retries, streaming, tracing, budget/turn limits, error taxonomy | Generic infrastructure. Knows nothing about the domain. One implementation shared by all agents in the service. |
| **Case (state)** | Conversation/session state, run state for approvals, per-request context | Explicitly persisted and serializable. A run must survive process death (approvals, long tasks). No implicit state in closures. |
| **Knowledge** | Retrieval, MCP resources, reference docs, memory | Injected on demand, never baked into prompts. Progressive disclosure: name/description always visible, full content loaded when relevant. |
| **Action (tools)** | Tool schemas + thin execute adapters over domain services | Tools validate, delegate, and shape output. Business logic lives in plain services that are unit-testable without any LLM. |

Practical test: can you (a) change a prompt without touching runtime code, (b) unit-test every tool's underlying service without a model call, (c) resume a half-finished run from a database row? If any answer is no, the layers are tangled.

## Orchestration pattern selection
In order of preference — take the earliest pattern that fits:
1. **Single agent, good tools.** Most "multi-agent" designs are one agent with poorly-factored tools. Add agents only when instructions conflict or context bloats.
2. **Code-orchestrated pipeline** — deterministic chaining, branching on structured outputs, parallel fan-out, evaluator loop. Cheapest, testable, debuggable. Default for known workflows.
3. **Manager with agents-as-tools** — one agent owns the conversation, consults specialists. Use when composition of specialist outputs is the job.
4. **Handoffs / decentralized** — control transfers to a specialist who owns the conversation from there. Use for triage-style routing where domains are disjoint.
Escalating down this list needs justification in the design doc, not vibes.

## Tool design rules
- Few, well-named, orthogonal tools beat many overlapping ones. If the model confuses two tools, merge them or sharpen the contract; don't add prompt apologies.
- Schema is the contract: required fields actually required, enums over free strings, units in field names (`timeoutMs`, `amountMinorUnits`), descriptions state when to use AND when not to.
- Outputs are for the model: compact, decision-relevant, stable shape. Include an explicit failure shape (`{ok:false, reason, retryable}`) so the model can recover.
- Idempotency and blast radius: read tools freely; write tools idempotent where possible; irreversible tools gated behind approval (human-in-the-loop) or never exposed to the model at all.
- One authorization model: the tool layer enforces permissions server-side. Never trust the model to self-restrict.

## Prompt engineering standards
- Structure instructions: role → task → constraints → output format → examples. Keep each agent's prompt about ONE job; conflicting duties = split agents.
- State positive instructions ("respond with X when Y") over prohibitions; models follow "do" better than "don't".
- Put stable content first (cache-friendly), volatile context last.
- Examples are the strongest lever: 1–3 canonical input→output pairs beat paragraphs of description.
- Escalation and uncertainty policy belongs IN the prompt: what to do when tools fail, when confidence is low, when the request is out of scope. Undefined behavior becomes hallucinated behavior.
- Prompts are versioned artifacts with owners and changelogs; every prompt change runs the eval suite before deploy.

## Reliability & safety
- Budgets on everything autonomous: max turns, max tokens, wall-clock timeout, spend ceiling. An agent without limits is an incident.
- Guardrails layered: cheap input classification (block before spend) → tool-level checks (validate the action) → output validation (schema + policy before the result leaves the service).
- Error taxonomy at the service boundary: model refusals, guardrail trips, tool failures, budget exhaustion are distinct, typed outcomes — not one generic 500.
- Degradation path: what happens when the model/provider is down or slow? Queue, fallback model, or honest failure — decided at design time.

## Evaluation & observability
- No agent ships without an eval set: golden transcripts for regression, task-completion metrics for quality, adversarial cases for guardrails. Evals run in CI on prompt or tool changes.
- Trace every run end-to-end (model calls, tool calls, handoffs) with correlation IDs; token/cost accounting per run and per tool.
- Log the full transcript somewhere queryable — debugging agents without transcripts is guessing.

## Model tiering
- Match model to sub-task, not one model for the whole service: cheap models for classification/extraction/guardrails, mid-tier for tool-calling execution, frontier only where judgment is the product.
- Make the model per agent/step a configuration (policy layer), so tiering is tunable without code changes.
