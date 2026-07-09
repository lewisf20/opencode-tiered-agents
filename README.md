# Tiered model-routing config for opencode

A dispatcher-based setup: a cheap Haiku primary agent handles your daily interaction (chat, Jira/GitLab MCPs, simple commands) and routes real work to specialists on the right model at the right effort level.

## The philosophy (from Anthropic's "model and effort" guidance)

Two distinct failure modes, two distinct fixes:

| Symptom | Fix |
|---|---|
| Model doesn't **know** enough — confidently wrong, unfamiliar domain, architectural judgment | **Bigger model** (architect/oracle) |
| Model knows enough but isn't **thinking** enough — multi-step, needs care | **Higher effort**, same tier (thinking budget / reasoningEffort) |
| Task is routine and precisely specifiable | **Smallest capable model** — paying for capability the task doesn't need is waste |

Bonus: on hard multi-step work, a big model can be *cheaper* overall — it hits the quality bar in fewer iterations while a small model grinds and burns tokens.

## The roster

| Agent | Model | Effort | Role |
|---|---|---|---|
| `build` (primary) | Haiku | default | Dispatcher: chat, MCPs, routing. Never designs or codes. |
| `plan` (primary) | GPT 5.5 | high | Read-only planning sessions you drive (Tab) |
| `architect` | GPT 5.5 | high | Design, decomposition, subtle bugs → implementation briefs |
| `oracle` | GPT 5.5 | xhigh | Adversarial plan review, stuck debugging — same model as architect, higher effort + attacker's brief |
| `coder` | Sonnet 4.6 | default | Implements from briefs; stops and asks instead of improvising |
| `coder-light` | Haiku | default | Mechanical, fully-specified edits |
| `reviewer` | Haiku | default | First-pass diff review; escalates deep concerns |
| `explore` | Haiku | default | Read-only codebase search, reports paths+lines |

The dispatcher handles git operations, docs edits, and all Jira/GitLab MCP work itself — no subagent spawn for those (a spawn's fixed context cost exceeds the task).

Standard flow for non-trivial work: `explore → architect → coder → reviewer`, all orchestrated by the dispatcher. Cost lives almost entirely in the architect step, which produces briefs so complete that Sonnet/Haiku can execute them without judgment calls.

Note: architect and oracle now share one model (GPT-5.5), differing in effort and stance. That trades away cross-model diversity — a shared blind spot won't be caught by the oracle. If you want true cross-checking back, point oracle (or architect) at a different frontier model on your proxy; the prompts already assume nothing about which family they run on.

## Workflow commands (deterministic entry points)

`commands/` removes routing judgment from the common cases entirely — the pipeline is spelled out in the command template, so even a weak dispatcher can't misroute:

| Command | What it does |
|---|---|
| `/feature <desc>` | Full pipeline: explore → architect plan file → briefed executors → review → resume-and-fix loop |
| `/fix <bug>` | Triage-tiered bug fix (injects recent `git log`); mandatory regression test; two-failures-escalate |
| `/plan <desc>` | Architect subtask only — writes the plan file, implements nothing |
| `/review [focus]` | Reviewer subtask on the current working diff (injects `git diff --stat`) |

Commands live in `~/.config/opencode/commands/`; `$ARGUMENTS` is your text, `` !`cmd` `` output is injected at invocation. `/plan` and `/review` run as subtasks so they don't pollute the dispatcher's context.

## Plan handoff: files as the communication channel

Subagents can't talk to each other — everything relays through the dispatcher, and relay summaries lose fidelity. So plans travel as files instead:

1. Architect (or the Plan primary) writes the full plan to `.opencode/plans/<slug>.md` — goal, decision, numbered self-contained briefs with suggested executor, risks & validation — and returns just a summary + path. Its edit permission allows ONLY that directory.
2. The dispatcher passes the *path* to coder ("implement briefs 1–3 from .opencode/plans/x.md") and reviewer ("review the diff against .opencode/plans/x.md"). Both read the authoritative artifact from disk; the reviewer's checklist item #0 is plan conformance.
3. Iteration resumes sessions via `task_id` (reviewer findings → same coder session) instead of respawning cold.

**Never committed**: the dispatcher ensures `.opencode/plans/` is listed in `.git/info/exclude` (git's local-only ignore — itself never committed, unlike `.gitignore`), never stages anything under it, and — as a general rule — never commits documentation produced as a byproduct of doing the work. The reviewer flags unrequested docs or plan files appearing in any diff. Plan files are ephemeral scratch: inspectable while you work, safe to delete after merge.

## Subagent context overhead (and why it still nets out cheaper)

Every subagent spawn is a fresh session whose system prompt is assembled from: the agent's own prompt + environment info + AGENTS.md/instructions + MCP tool schemas + skills metadata. Verified in source: opencode filters MCP tools and skills by the agent's *permissions*, so a `"jira*": deny` doesn't just block calls — it removes those schemas from the child's context entirely. This config uses that: code-focused subagents carry no Jira/GitLab schemas, and leaf agents (explore, reviewer, coder-light) also drop skills.

How to think about the fixed spawn cost:

- It's paid **once per spawn**, then amortized over every step of the subagent's loop. The parent's alternative is worse: its ever-growing history is re-sent on *every* step of a long task.
- Subagent output never bloats the parent — the parent receives only the final text, so your dispatcher session stays cheap all day.
- The overhead only loses when the task is tiny (1–2 steps). That's why the dispatcher's rule 1 is "do trivial things yourself".
- Keep AGENTS.md lean — it's injected into every child. Move detail into referenced files loaded on demand (see Rules docs pattern).
- Provider prompt caching softens repeat spawns of the same agent: identical system-prefix = cache hits on Anthropic/OpenAI within the cache TTL.

## Language standards via skills (dynamic reference material)

`skills/coding-standards/` is a single skill acting as an index over per-language resource files (`references/typescript.md`, `references/go.md` — the `references/` subfolder is the conventional home for read-only material; `scripts/` and `assets/` are the equivalents for executables and templates). Skills are opencode's progressive-disclosure mechanism: the roster of skills costs one name+description line in an agent's context. When an agent invokes `coding-standards`, the skill tool returns the SKILL.md index *plus the skill's base directory and a listing of its files* — the agent then reads only the resource matching the repo's language. Three levels of disclosure: description (always, ~1 line) → index (on invoke, ~10 lines) → language doc (on read, only the relevant one).

Coder, reviewer, and architect see ONLY `*-standards` skills (pattern permission — `coding-standards` matches); their prompts tell them to load it and read the right resource before writing/reviewing. To add a language: drop `references/python.md` in and add one line to the SKILL.md index — no agent or permission changes.

The references are distilled from authoritative sources: `typescript.md` from the Google TypeScript Style Guide (ts.dev/style), `go.md` from Effective Go + Go Code Review Comments + the Google Go Style Guide. Rule verbs are deliberate: MUST/NEVER are blockers in review; PREFER needs a stated reason to break.

## Agentic engineering via `agentic-standards`

`skills/agentic-standards/` gives the architect (and coder/reviewer — same `*-standards` pattern) expert material for designing agent systems:

- `references/agent-architecture.md` — framework-agnostic: the five-layer separation of concerns (policy / runtime / case / knowledge / action), orchestration pattern selection (single agent → code pipeline → manager-with-tools → handoffs, earliest fit wins), tool design rules, prompt engineering standards, budgets/guardrails, eval requirements, model tiering.
- `references/openai-agents-sdk.md` — idiomatic `@openai/agents` (TypeScript): Agent/tool/handoff/guardrail APIs verified against the current official docs, handoff-vs-asTool decision rule, HITL via serialized RunState, orchestrate-via-code-first guidance.

The architect's prompt makes loading this skill mandatory for agentic work. The SDK reference was researched from the official docs (which postdate typical model training data), so it also serves as up-to-date knowledge injection for whichever model plays architect.

Layer this with the two other retrieval mechanisms, by scope:

| Material | Mechanism | When it loads |
|---|---|---|
| Language idioms (cross-repo) | `skills/*-standards` | On demand, agent decides |
| Repo/team conventions | `AGENTS.md` in repo root | Always, every agent |
| Package-specific rules in a monorepo | `AGENTS.md` in subdirectories | Auto-attached when an agent reads files there |
| Deep reference docs | `@docs/foo.md` pointers inside AGENTS.md | Agent reads on demand |

A skill folder can also hold extra files next to SKILL.md (examples, checklists) — reference them from the skill body and agents read them only if needed.

## Install

This folder mirrors `~/.config/opencode/` exactly — copy the contents straight in.

PowerShell (Windows):
```powershell
Copy-Item -Recurse -Force .\agents,.\skills,.\commands "$HOME\.config\opencode\"
Copy-Item .\opencode.jsonc "$HOME\.config\opencode\"   # merge by hand if you already have one
```

bash (Linux/macOS/work):
```bash
mkdir -p ~/.config/opencode && cp -r agents skills commands ~/.config/opencode/
cp opencode.jsonc ~/.config/opencode/   # merge by hand if you already have one
```

Then:
1. If you already have an `opencode.jsonc`/`opencode.json`, merge the `provider`, `model`, `small_model`, and `agent` blocks rather than overwriting.
2. Note the built-in `build`, `plan`, and `explore` agents are overridden by the markdown files of the same name; `general` and `scout` are disabled in the config.
3. **Fix the provider block** — this is the part I couldn't know:
   - Set `baseURL` to your work proxy endpoint and export `WORK_PROXY_API_KEY`.
   - Run `opencode models` and make the model keys match what your proxy exposes (e.g. it may expose Vertex Claude IDs like `claude-opus-4-8@20260115`). Update the `model:` line in each agent file to match (`proxy/<exact-id>`).
   - If your proxy isn't OpenAI-compatible for the Claude models, split into two providers (e.g. built-in `google-vertex-anthropic` with custom baseURL + an `openai` block) and prefix agents accordingly.
4. Restart opencode. Tab cycles build/plan; `@agent` mentions invoke subagents manually; the dispatcher invokes them automatically via its routing table.

## Tuning knobs

- **Effort per agent**: agent frontmatter passes extra keys straight to the provider — `thinking: {type: enabled, budgetTokens: N}` for Claude, `reasoningEffort: low|medium|high|xhigh` for GPT. Raise effort before raising model.
- **Variants** (in `opencode.jsonc` provider block) let you cycle effort manually with the `variant_cycle` keybind when driving a model directly.
- **Task permissions**: each agent's `permission.task` controls who can spawn whom. Currently: dispatcher spawns anyone; architect/plan spawn explore+oracle; coder spawns explore; leaf agents spawn nobody (prevents runaway recursion).
- **Budget guardrails**: leaf agents carry `steps` caps (explore 25, reviewer 25, oracle 15, coder-light 15) — at the cap opencode forces a summarize-and-stop, protecting the daily limit from loops. Architect and coder are deliberately uncapped; cap them too if you see runaways. Coder-light hitting its cap is a misrouting signal, not a reason to raise it.
- **If Haiku misroutes**: the dispatcher prompt now uses ordered first-match-wins rules instead of a judgment table — small models follow sequenced rules far better than open-ended rubrics. Two more levers before upgrading the model: (1) subagent `description` fields are what the Task tool shows the dispatcher, so keep them decision-shaped ("use when X, not for Y"); (2) @-mention the agent yourself — user mentions bypass dispatcher judgment entirely, and rule 2 tells it to obey. If it still misroutes, bump the dispatcher to Sonnet: dispatch turns are short, so the upgrade costs little.

## Two failure patterns to watch

1. **Cheap agent thrashing** — same task failing twice means escalate the model, never a third retry. This rule is baked into the dispatcher prompt; enforce it when you see loops.
2. **Brief-quality collapse** — if coder keeps coming back with questions, the architect's briefs are too thin. That's an architect prompt problem, not a coder problem.
