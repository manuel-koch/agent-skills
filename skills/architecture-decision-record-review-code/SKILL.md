---
name: architecture-decision-record-review-code
description: Reviews source code against a project's ADRs.
---

# Introduction

Read all architecture decision records and review all source files in the workspace against the
decisions selected by the status and relationship rules below.

Do NOT validate or critique ADR files themselves. Use their decisions as review criteria only;
for ADR structure validation use `architecture-decision-record-review`.

## Review steps

When invoked, follow these steps:

1. Discover all ADRs using the glob `docs/decisions/**/*.md` by default. Ask the user only if the
   path does not exist
2. Read and parse each ADR to understand its status, decision outcome and relationships. Use
   `architecture-decision-record` as the authority for relationship definitions; use ADR content
   only as review input, and do not validate or critique ADR structure
3. Discover all source code in the workspace, for example by globbing common source extensions
   (`**/*.py`, `**/*.ts`, `**/*.go`, `**/*.rs`, etc.). Exclude the `node_modules`, `.venv`, `dist`,
   `.pulumi` and `.git` directories, and anything mentioned in `.gitignore` files
4. Apply decisions from **accepted** ADRs to the source code
   - Report findings, violations or issues, or propose improvements
   - These are high-priority findings
5. Apply decisions from **WIP** ADRs (status = `draft` | `proposed`) to the source code
   - Report findings or flag code that may need to change in the future
   - These are low-priority findings because the underlying ADR is not yet decided
6. Ignore decisions from ADRs with status = (`rejected` | `deprecated`). These decisions are
   not in effect
7. Apply the following relationship and supersession rules when selecting decisions:
   - Review additive related ADRs independently according to their own status. An accepted base
     remains high priority regardless of a draft, proposed or rejected supplement; an accepted
     supplement is also high priority, and a draft or proposed supplement is low priority
   - An accepted original remains authoritative while a replacement is draft or proposed; review
     the replacement as WIP. A rejected replacement does not supersede the original
   - Follow a supersession chain only from an ADR whose status is `superseded by ADR-XXXX`. Follow
     that status recursively to the successor. Resolve the successor using its relative link from
     the current ADR, not its number alone, since numbers may be reused across folders. A
     relationship or intent to supersede alone does not change an ADR's status or remove its
     decision from review
   - If the chain resolves unambiguously to an accepted ADR, review that decision instead of the
     superseded decisions. If it ends in a deprecated ADR, none of those decisions is currently
     effective. Continue to review draft or proposed ADRs as WIP
   - If a chain is missing, ambiguous, cyclic, or ends in a draft, proposed, or rejected successor,
     do not guess which decision is authoritative or claim compliance for the affected chain.
     Report a review-coverage warning identifying the affected ADRs, the unresolved link or status
     and what could not be assessed; continue reviewing independently assessable decisions

When reporting findings, order them by ADR numbering. Separate each ADR section with `---`.
If multiple ADRs share a number, identify each by its path as well as its number and title.
Valid severity labels are `[high]` and `[low]`.
Include ADRs with findings or review-coverage warnings; omit ADRs that are fully compliant. Report
coverage warnings in the relevant ADR section as `[high]`, explicitly identifying them as coverage
limitations rather than code violations. Refer ADR structure concerns to
`architecture-decision-record-review` rather than validating them here.

ALWAYS use the following format for each ADR with findings. Do NOT use tables or any other
structure:

<output-format>
# ADR-xxxx: ADR title

**[high]** The source code of class ABC in file feature.cpp uses ... which
contradicts ADR-xxxx ...

**[low]** The function to_foo_bar() in file test.py is currently not following
the best-practice proposed by ADR-xxxx ...

**[high]** Review-coverage warning: ADR-xxxx points to ADR-yyyy, which could not be found;
compliance with the affected supersession chain could not be assessed.
</output-format>

If there are no findings or coverage warnings, report:

<output-format>
All checked source code is consistent with the considered ADRs (to the best of this
agent's assessment).
</output-format>
