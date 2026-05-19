---
name: brainstorming
description: "Pre-coding structured design discussion — clarify requirements, present alternatives with tradeoffs, get alignment before writing code."
origin: custom
---

# Brainstorming Skill

Structured design refinement before any code is written. The goal is to prevent the most expensive mistake in software: building the wrong thing.

## When to Use

Invoke this skill proactively when:
- User requests a new feature or significant change
- Requirements are ambiguous or incomplete
- Multiple implementation approaches are possible
- The task has architectural implications
- Before entering Plan Mode for non-trivial work

## Phase 1: Requirements Clarification

Before proposing any solution, ask clarifying questions:

- What problem does this solve, and for whom?
- What are the acceptance criteria? How will we know it's done?
- Are there constraints (performance, budget, timeline, compatibility)?
- What existing systems or patterns does this need to fit into?
- What's the blast radius — what could this break?

Save the clarified requirements as a short brief.

## Phase 2: Alternative Generation

Present 2-3 distinct approaches. For each alternative:

1. **Approach name** (one line)
2. **How it works** (2-3 sentences)
3. **Tradeoffs**: pros (2-3) and cons (2-3)
4. **Effort estimate**: small / medium / large
5. **Risk level**: low / medium / high
6. **Recommendation**: which scenario this fits best

Do NOT present one option as obviously correct. Give the user real choices.

## Phase 3: Alignment

After presenting alternatives:
- State a recommendation with reasoning
- Ask the user to confirm or adjust
- Document the chosen approach before proceeding to planning

## Output: Design Brief

Save a concise design brief covering:
- Problem statement
- Chosen approach with rationale
- Key constraints and non-goals
- Success criteria

Then hand off to planning (use planner agent or writing-plans) for implementation details.

## Anti-Patterns

- Jumping straight to "here's how I'll implement it"
- Presenting only one option
- Skipping constraint questions
- Writing code before design is confirmed
