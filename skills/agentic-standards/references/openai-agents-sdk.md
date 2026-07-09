# OpenAI Agents SDK (TypeScript) — idiomatic usage

For `@openai/agents`. Verified against the official docs (openai.github.io/openai-agents-js). Exact API names matter; when in doubt, check the installed version's types.

## Agent definition
- `new Agent({ name, instructions, model, modelSettings, tools, outputType, handoffs, ... })`. Type the DI context and output: `Agent<TContext, TOutput>`.
- Use `Agent.create(...)` instead of `new Agent(...)` when handoff targets have differing output types — TypeScript then infers the `finalOutput` union correctly.
- `instructions` accepts a function `(runContext, agent) => string | Promise<string>` — use this for dynamic, context-dependent prompts instead of string concatenation at construction time.
- `outputType` takes a Zod schema → structured outputs. Any agent whose result feeds code (routing, chaining, persistence) MUST have an `outputType`; free-text is only for terminal user-facing answers.
- `agent.clone({...})` for variants; don't rebuild near-identical agents.
- Model config: `modelSettings.reasoning.effort` (`'none'|'minimal'|'low'|'medium'|'high'|'xhigh'`), `text.verbosity`, `toolChoice`, `parallelToolCalls`, `maxTokens`, `retry` (opt-in, use `retryPolicies` helpers). Runner-level settings override per-agent (except `retry`, which deep-merges). Pin models explicitly per agent — match model tier to task difficulty, don't default everything to the biggest model.

## Tools
- `tool({ name, description, parameters: z.object({...}), async execute(args, runContext) {...} })`.
- Tools are thin adapters: validate → call a domain service → shape the result for the model. Business logic lives in the service layer where it's unit-testable without an LLM.
- `description` and parameter descriptions are prompt engineering: state when to use the tool, when NOT to, and units/formats. Vague tool descriptions are the #1 cause of bad tool selection.
- Return compact, model-shaped results (what the model needs to decide the next step), not raw API payloads. Big payloads burn context and degrade reasoning.
- `errorFunction` to convert failures into model-readable guidance; never let a tool throw raw stack traces into the transcript.
- Side-effecting or irreversible tools set `needsApproval: true` (or an async predicate) — see HITL below.
- Tool guardrails: `defineToolInputGuardrail` / `defineToolOutputGuardrail` with `ToolGuardrailFunctionOutputFactory.allow() | .rejectContent(...)`; note they do NOT apply to handoffs, hosted tools, or `agent.asTool()`.
- MCP: hosted (`hostedMcpTool({serverLabel, serverUrl, requireApproval, allowedTools})`) when the Responses API should execute it; `MCPServerStreamableHttp` / `MCPServerStdio` for local/self-managed. Set `cacheToolsList: true` for stable servers; filter exposed tools (`createMCPToolStaticFilter`) rather than dumping entire servers into context.

## Handoffs vs agents-as-tools
Decision rule:
- **Handoff** (`handoffs: [agent]` or `handoff(agent, opts)`) when the specialist should OWN the rest of the conversation (triage → specialist). Control transfers.
- **`agent.asTool({toolName, toolDescription})`** when a manager consults specialists but keeps control and composes the final answer. Nested run happens inside the tool call.
- Handoff hygiene: set `handoffDescription` on every handoff target; prepend `RECOMMENDED_PROMPT_PREFIX` (from `@openai/agents-core/extensions`) to instructions of agents involved in handoffs; use `inputFilter` (e.g. `removeAllTools`) to strip irrelevant history crossing the boundary; `inputType` (Zod) when the router should pass structured routing metadata (reason, priority, language).

## Running
- `run(agent, input, { context, stream, session, conversationId, previousResponseId })`; or a configured `Runner` instance for shared defaults.
- Multi-turn: pass `result.history` back in, or use a session / `conversationId` — never manually re-stringify transcripts.
- Read `result.finalOutput` (typed by `outputType`), `result.lastAgent`, `result.newItems`, `result.interruptions`.
- Set `maxTurns` deliberately for anything autonomous; handle the max-turns and guardrail-tripwire error types explicitly at the service boundary.

## Human-in-the-loop
- Approval-needing tool calls pause the run: pending items appear in `result.interruptions`; resolve with `result.state.approve(i)` / `.reject(i)` (options: `alwaysApprove/alwaysReject/message`) and resume via `run(agent, result.state)`.
- `RunState` serializes: `result.state.toString()` → persist → `RunState.fromString(agent, s)` (or `fromStringWithContext` with `contextStrategy: 'merge'|'replace'`). This is the mechanism for approvals that outlive a process — build on it, don't invent a parallel one.

## Guardrails
- Input guardrails run on the FIRST agent only; output guardrails on the final agent. Shape: `{ name, execute: async ({input|agentOutput, context}) => ({ tripwireTriggered, outputInfo }) }`; tripwires throw `Input/OutputGuardrailTripwireTriggered`.
- Run guardrail classifiers as cheap-model agents (`await run(guardrailAgent, ...)` inside `execute`).
- `runInParallel: true` (default) for latency; `false` when the guardrail must block token spend before the main model runs.

## Orchestration patterns (from the SDK docs)
- **Orchestrate via code** when the workflow is knowable: chaining (structured output → next input), classification via structured output then branch, `Promise.all` for independent agents, evaluator-optimizer `while` loop. Deterministic, cheaper, testable — the default choice.
- **Orchestrate via LLM** (handoffs / manager with agent-tools) when the task genuinely requires open-ended planning. Then: invest in prompts and evals, use specialized single-task agents, allow self-critique loops.
- Don't build an LLM-orchestrated mesh where a code-orchestrated pipeline would do.

## Observability
- Tracing is on by default in server runtimes (view at the OpenAI dashboard /traces); disabled in browsers/`NODE_ENV=test`. Keep it on in dev/staging; `setTracingDisabled(true)` only with a replacement exporter.
- Watch `runContext.usage` for token/request budgets; use `modelSettings.promptCacheRetention` and context-management settings for long-running agents.
