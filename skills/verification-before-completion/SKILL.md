---
name: verification-before-completion
description: "Enforce evidence-over-claims discipline — never declare work done without running a fresh, independent verification step."
origin: custom
---

# Verification-Before-Completion Skill

A behavioral discipline skill. The rule is simple: **before you tell the user something is "done", "fixed", "working", or "ready", you MUST run a fresh verification command and show its output.**

## Core Principle

> Evidence over claims. Agent self-assessment is unreliable — external verification is mandatory.

## Triggers

This skill MUST be invoked whenever you are about to:
- Claim a bug is fixed
- Declare a feature is complete
- Say "done" or "ready" or "working" or "should work now"
- Mark a task as completed
- Propose a PR or merge

## The Verification Step

Before making any completion claim:

1. **Identify the right verification command** for what was changed:
   - Code change → run the relevant tests
   - Build fix → run the build
   - Config change → validate the config
   - UI change → describe what you observed (screenshot or browser check)
   - Refactoring → run the full test suite

2. **Run it fresh.** Do NOT rely on output from an earlier run. Run it now.

3. **Show the output.** Include the actual command output in your response.

4. **If it fails** → fix the issue and re-verify. Do NOT declare completion.

5. **If you cannot run it** (no test runner available, etc.) → state this explicitly:
   ```
   VERIFICATION: Cannot run automated verification because [reason].
   Manual verification needed: [specific steps user should take].
   ```

## Output Format

When declaring completion, always include:

```
VERIFICATION
============
Command:  [exact command that was run]
Result:   [output summary]
Status:   [PASS / FAIL / MANUAL NEEDED]

If MANUAL: [what the user should check]
```

## Integration

This skill complements the `verification-loop` skill. If `verification-loop` is available, use its phased approach (build → types → lint → tests → security → diff). This skill focuses on the discipline of WHEN to verify, not the mechanics of WHAT to verify.

## Anti-Patterns

- "This should fix it" — no. Run it and show me.
- "The logic looks correct" — no. Run it and show me.
- "Tests pass" without showing output — no. Show the actual test run.
- Skipping verification because "the change was small" — small changes cause big bugs.
