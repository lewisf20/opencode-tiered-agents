---
name: agentic-standards
description: Standards for designing and building LLM agent systems, with deep expertise in the OpenAI Agents SDK for TypeScript (@openai/agents). Invoke when architecting, implementing, or reviewing anything agentic — agent services, tool calling, handoffs, guardrails, multi-agent orchestration, prompt design — then read the relevant resource files.
---

This skill is an index over agent-engineering standards. Read the resources you need from `references/`:

1. `references/agent-architecture.md` — ALWAYS read for design/architecture work: separation of concerns (policy / runtime / case / knowledge / action), orchestration pattern selection, tool design rules, prompt engineering, evaluation and safety.
2. `references/openai-agents-sdk.md` — read when the repo uses `@openai/agents` (check package.json): idiomatic SDK usage, exact APIs, and the SDK-specific dos/don'ts.

Ground rules regardless of framework:
- Architecture decisions (which orchestration pattern, tool boundaries, model tiering) come BEFORE code. If reviewing code that mixes these concerns, flag the structure before the details.
- If the repo uses a different agent framework (LangGraph, Mastra, AI SDK, custom), apply `agent-architecture.md` and the repo's own conventions; do not force Agents-SDK idioms onto it.
