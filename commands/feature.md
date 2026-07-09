---
description: Full pipeline — explore, architect plan, implement, review
agent: build
---
Run the full delivery pipeline for: $ARGUMENTS

Follow the plan handoff protocol strictly:
1. @explore — gather context relevant to this feature (entry points, existing patterns, files to touch). Skip only if the work area is already fully known in this session.
2. @architect — produce a plan at .opencode/plans/<slug>.md using the explore findings. Relay the explore report into its brief.
3. Implement: dispatch each brief to the executor the plan names (@coder or @coder-light), passing the plan PATH and brief numbers.
4. @reviewer — review the resulting diff against the plan file.
5. If the reviewer requests changes, resume the SAME coder session (task_id) with the findings; re-review. Apply the two-failures-escalate rule.
6. Report: plan path, briefs completed, review verdict, and anything needing my decision. Do NOT commit unless I ask.
