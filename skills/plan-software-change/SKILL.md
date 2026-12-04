---
name: plan-software-change
description: Create and update a plan to change software by introducing new features or fixing bugs.
---

# Plan software change

Given an input file path or provided requirements, plan the change to existing or new software.

**The sidecar plan file must be fully self-contained.** A new agent session given only that file
and access to the repository must have all the context needed to implement the change without
reading the original input file or this conversation.

**Before writing, verify the plan contains:**

- [ ] The system or component being changed
- [ ] The goal and motivation for the change
- [ ] Acceptance criteria or definition of done
- [ ] Key constraints (dependencies, contracts, shared state)
- [ ] Concrete starting point (first file to open, first test to run)
- [ ] A new agent could begin implementing without reading the original input

**Planning gate:** Before drafting the **Implementation Plan** (step 4), run step 2 to verify
pre-plan topics. While any entry in **Open Questions** or **Consistency Issues** is marked
`[blocking]`, do not draft the plan; run the *Resolving pre-plan topics* loop first.
If planning blockers arise during later steps, mark them `[blocking]` and apply the same loop.

1. Analyze the input/requirements.

   Output: **Context** (goal, motivation, acceptance criteria, constraints, background).

2. Verify pre-plan topics. List every topic that must be settled before drafting a coherent plan:
   missing decisions, missing resources or credentials, unknown data formats, field names or field
   data types, unresolved requirement conflicts, security or compliance constraints, and
   contradicting invariants.

   Output: **Open Questions** and/or **Consistency Issues** entries (triage below).
   - For each topic, attempt resolution with agent research first, then escalate:
     - If research resolves it, fold the fact into **Implementation Hints** (no entry needed).
     - If it needs a user decision or external input and is not an invariant contradiction, add it
       to **Open Questions**, prefixed `[blocking]`.
     - For a contradiction with an existing invariant, add it to **Consistency Issues**, prefixed
       `[high] [blocking]`.
     - If it is fundamentally impossible regardless of resources, note it in **Context** and halt
       planning.

3. Research the current project.

   Output: **Context** (dependencies, contracts) and **Implementation Hints** (grounded facts).
   - Search for related information relevant to the change, including referenced files,
     configurations, documentation, tests, existing patterns, and project conventions. Check:
     - `AGENTS.md` first when present; otherwise check `CLAUDE.md`.
     - `CONTRIBUTING.md`, `CHANGELOG.md`, architecture decision records, coding guidelines, and
       style guides.
     - `CONTEXT.md` or `GLOSSARY.md`. These two filenames are synonyms; either may contain the
       project's summary of terms to use, usually generated or maintained by a domain-language
       skill.
   - Identify existing documentation that describes the components or behavior being changed (e.g.
     README, architecture/API docs, ADRs, changelogs, user guides) so it can be tracked for updates
     in the plan.
   - If the change touches a domain with an available skill (e.g. database, cloud, security,
     language-specific), invoke that skill and fold its findings into **Implementation Hints**.
   - If research reveals requirements are infeasible, decide where to document the blocker:
     - For a missing resource that could be obtained, use **Open Questions**, prefixed `[blocking]`.
     - For a contradiction with an existing invariant, use **Consistency Issues**, prefixed
       `[high] [blocking]`.
     - If it is fundamentally impossible regardless of resources, note it in **Context** and halt
       planning.

4. Create a structured plan to implement the change. Include necessary changes to tests and
   existing documentation that describes the affected components.

   Output: **Implementation Plan**.

5. Suggest improvements to the input/requirements.

   Output: **Proposed Improvements** (optional; omit the section if none).

6. Analyze the plan for consistency. Check whether any step, as written, would introduce or
   silently rely on a contradiction.

   Output: **Consistency Issues** (optional; omit the section if none).

   "Consistency issues" are contradictions or conflicts with existing invariants that the planned
   change would introduce or silently rely on. Prefix each entry with `[high]` if it blocks
   implementation, or `[low]` if it can be resolved during implementation. Also mark it
   `[blocking]` if it blocks planning, and apply the planning gate. Keep the entries distinct from
   the "Implementation Plan" (concrete steps) and "Implementation Hints" (grounded facts) and
   non-redundant with both. See the Output Format template for what counts as a consistency issue.

7. Note remaining open questions, unclear requirements, implications for security or topics
   that need clarification before implementation.

   Output: **Open Questions** (optional; omit the section if none remain).

   Step 2 triages topics that block planning; this step collects only what arose while drafting
   or analyzing the plan.

8. Write the output to a markdown sidecar file.

   Output: the assembled sidecar file.

   The sidecar must contain every section produced above, assembled in the order shown below.
   Before writing, ensure the **Implementation Plan** steps are numbered consecutively from 1
   with no gaps or duplicates; if steps were added, removed, or reordered, renumber them while
   preserving each step's `[ ]`/`[x]` checkbox state.
   After writing, ensure the file ends with exactly one newline and no trailing blank lines or
   `---` rules.
   **Sidecar file naming:**
   - If no input file path is given, ask the user for a name to use for the sidecar output file
     before proceeding. Propose a short or multi-word filename derived from the plan content, with
     words delimited by "-".
   - If an input file path is given, derive the sidecar name by inserting `-plan` before the
     file extension (e.g. `#123.md` → `#123-plan.md`).
   - If the input has no extension, append `-plan` to the basename (e.g. `Dockerfile` →
     `Dockerfile-plan.md`, `Makefile` → `Makefile-plan.md`).
   - If the input is a directory, ask the user for a filename.
   - Create the sidecar file if it does not exist. If it already exists, overwrite it entirely
     with the updated plan.

Produce the template sections in the order shown below. Don't duplicate content across sections.

## Resolving open questions

For a `[blocking]` question, use the *Resolving pre-plan topics* protocol instead. When the user
or agent research resolves another open question, apply steps 1–3 in one update. If no questions
remain after resolution, also apply step 4. If the plan has not yet been drafted and any
`[blocking]` entry remains, retain needed plan tasks in working notes until the gate clears.

1. Remove the question entry from the **Open Questions** section.
2. Incorporate the answer as a concrete note in **Implementation Hints**,
   a concrete task in **Implementation Plan**, or as a **Context** constraint when it
   changes the goal or acceptance criteria, subject to the gate above.
3. If the **Implementation Plan** was already drafted, update any affected steps, renumbering if
   steps were inserted or removed so numbering stays consecutive (see renumbering rule below).
4. Remove the **entire** **Open Questions** section, including its heading
   and all surrounding blank lines.

## Resolving pre-plan topics

Pre-plan topics are `[blocking]` entries in **Open Questions** or **Consistency Issues** identified
in step 2 (*Verify pre-plan topics*) or during later steps. They gate **planning**. While any
`[blocking]` entry remains in either section, do not draft the **Implementation Plan**.

When the user or agent research resolves a `[blocking]` topic, apply steps 1–3 in one update. If
other `[blocking]` topics remain in either section, continue resolving them. Otherwise, apply
step 4:

1. Remove the entry from **Open Questions** or **Consistency Issues**, whichever holds it. Remove
   the section if it is empty.
2. Incorporate the answer as a concrete note in **Implementation Hints**, a concrete task in an
   already drafted **Implementation Plan**, or as a **Context** constraint when it changes the
   goal or acceptance criteria. If the plan has not yet been drafted, retain needed plan tasks
   in working notes for step 4; do not put actionable tasks in **Implementation Hints**.
3. If the **Implementation Plan** was already drafted, update any affected steps, renumbering
   if steps were inserted or removed (see renumbering rule below).
4. Resume the workflow at step 3 (*Research the current project*), then draft or revise the plan
   in step 4 using all retained notes. If steps are inserted or removed, renumber them while
   preserving checkbox states (see renumbering rule below).

## Output format

Use the following Output Format template as a blueprint for the sidecar file (e.g. `#123-plan.md`),
not as literal output. Generate a meaningful title and write content for each applicable section
using its guidance. Then strip all HTML comments; they are authoring guidance only. Omit optional
sections when they have no content.

```markdown
# Title <!-- Generate a meaningful title for the planned task -->

## Context

<!--
Everything a new agent needs to understand the task without reading the original input:
the system/component being changed, goal and motivation, key constraints, acceptance
criteria, and relevant background (related issues, shared contracts, dependencies).
Completeness matters more than brevity. Keep high-level background here; fold concrete,
codebase-derived details (exact file paths, config keys, version constraints) into
Implementation Hints rather than restating them here.
-->

## Implementation Plan

<!--
Numbered, actionable steps describing what needs to change and why, referencing
specific files and components found in step 3. Steps should be granular enough
that a new agent can execute one step without further decomposition; prefer one
step per logical change over one step per file. Include explicit steps for
updating existing documentation affected by the change (README, architecture/API docs,
ADRs, changelogs, inline doc comments, etc.), referencing the specific doc files.
A source change that leaves its documentation stale is an incomplete
change.

Add a task-list checkbox to every numbered step and its sub-steps, using the format
`1. [ ] Step text`. Note in the plan introduction that an implementing agent must
flip `[ ]` to `[x]` immediately after completing each step and rewrite the sidecar
file in place, so progress is resumable across sessions.

Keep step numbers consecutive starting at 1, with no gaps or duplicates. Whenever
steps are inserted, removed, or reordered, renumber the remaining steps and carry
over each step's existing `[ ]`/`[x]` state — never reset a completed step back to
`[ ]` during renumbering.
-->        

## Proposed Improvements <!-- OPTIONAL — omit section entirely if none -->

<!--
Suggestions that go beyond the stated requirements and would improve quality, safety,
or maintainability.
-->

## Consistency Issues <!-- OPTIONAL — omit section entirely if none -->

<!--
Contradictions or conflicts with existing invariants that the proposed or planned change
would introduce or silently rely on. Prefix each entry with `[high]` if it blocks
implementation or `[low]` if it can be resolved during implementation; also mark
planning blockers `[blocking]`. Resolve those using the "Resolving pre-plan topics" protocol.

Triage: action → Implementation Plan; fact/constraint → Implementation Hints;
contradiction that must be acknowledged before the plan is coherent → here.

Example: "[high] Step 3 adds a REST endpoint to module A, but ADR-0007 mandates
all new external interfaces go through module B. This contradicts the architecture
decision and must be resolved before implementation."

When nothing genuinely conflicts, OMIT the entire section.
-->

## Implementation Hints

<!--
Concrete, grounded guidance derived from codebase research (step 3) and resolved open
questions (when the answer is just information and not a task). This section must contain
facts only — never actionable steps.

- exact file paths
- config keys
- version constraints
- behavior confirmed by code reading, etc.
-->

## Open Questions <!-- OPTIONAL — omit section entirely if none remain -->

<!--
Questions that must be resolved before implementation can start. Entries prefixed
`[blocking]` gate the planning phase itself and must be cleared before the
Implementation Plan is drafted. Use the "Resolving pre-plan topics"
protocol for those entries and "Resolving open questions" for the others.
-->
```
