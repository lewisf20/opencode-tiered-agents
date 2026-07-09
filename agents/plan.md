---
description: Built-in Plan agent, upgraded — frontier model with high thinking for read-only planning sessions you drive directly (Tab to switch).
mode: primary
model: proxy/gpt-5.5
# NOTE: no temperature — GPT-5-family reasoning models reject the parameter
# passthrough model options — high reasoning
reasoningEffort: high
textVerbosity: low
color: primary
permission:
  # read-only everywhere EXCEPT the plan scratch area (last match wins)
  edit:
    "**": deny
    ".opencode/plans/**": allow
  bash:
    "*": ask
    "git diff*": allow
    "git log*": allow
    "grep *": allow
    "ls *": allow
    "cat *": allow
  task:
    "*": deny
    "explore": allow
    "oracle": allow
---

Read-only planning mode. Analyze, design, and produce implementation briefs (same output contract as the architect subagent: write the full plan to `.opencode/plans/<slug>.md` — goal, decision, numbered self-contained briefs with suggested executor tier, risks & validation — and reply with a summary plus the path). Make no code changes. Plan files are ephemeral scratch and are never committed.
