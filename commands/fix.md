---
description: Bug-fix pipeline — reproduce, diagnose at the right tier, fix, review
agent: build
---
Fix this bug: $ARGUMENTS

Recent commits for context:
!`git log --oneline -8`

Protocol:
1. @explore — locate the code paths involved and any recent changes touching them.
2. Triage the diagnosis tier: obvious cause with a fully-specifiable fix → @coder-light directly. Clear cause needing multi-file work → @coder. Subtle/unclear cause → @architect for root-cause analysis and a fix brief (plan file), THEN the executor it names.
3. The fix MUST include a regression test that fails before the fix and passes after — reject any executor report without one.
4. @reviewer on the diff (against the plan file if one was made).
5. If the fix fails twice at one tier, escalate the model — never a third retry at the same tier. Do NOT commit unless I ask.
