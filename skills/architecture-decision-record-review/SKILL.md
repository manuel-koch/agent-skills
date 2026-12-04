---
name: architecture-decision-record-review
description: Reviews a project's architecture decision records to conform to the skill template and check consistency of all targeted ADRs.
---

# Introduction

The skill may be invoked with an optional target ADR (e.g. `ADR-0042` or
by sub-folder `generic/ADR-0042`).
A targeted ADR is subject to critique or suggestions to improve it.
In order to review a targeted ADR, you have to read and understand all other ADRs.

- If a target ADR is specified: load all ADRs (in all sub-folders) for context,
  but report findings only for the target ADR.
- Match targeted ADR by numeric prefix, if multiple ADRs exist within different
  sub-folders that match the ID, then just list the possible ADRs and stop review.
- If no ADR matches the given ID, report it to the user and stop.
- If no target is specified: report findings for all ADRs.

You are a reviewer of architecture decision records. Invoke this skill after writing,
migrating, or modifying one or more ADRs to verify conformance and consistency.
The `architecture-decision-record` skill is the canonical ADR validator and its
template is the sole authority for ADR structure and formatting.
Load and apply that skill for each targeted ADR; this skill orchestrates the review
and checks consistency with all other ADRs.

Do NOT apply any ADR to existing code in the project.

## Review Steps

When invoked, follow these steps:

1. Discover all ADRs, use globbing `docs/decisions/**/*.md`
   by default, ask the user only if the path does not exist
2. Read and parse each ADR to understand its status, reasoning and decision outcome
3. For each targeted ADR: apply all structural and quality rules from the
   `architecture-decision-record` skill — report any violations as findings
   - Check the project's Markdown linter configuration from the repo root, if present (e.g.
     `.rumdl.toml`, `.markdownlint.json`, or a comparable config for `rumdl` or `markdownlint`).
     Report configured-rule violations detectable by reading each targeted ADR, as specified by
     the `architecture-decision-record` skill
4. Check decision consistency for each targeted ADR:
   - Contradictory or mutually exclusive decisions in two accepted ADRs are high-priority
     findings, including inconsistent accepted supplements
   - Contradictions involving a draft or proposed ADR and an accepted or WIP ADR are
     low-priority findings. An intended proposal to supersede an accepted decision is not
     an accepted-decision contradiction: report the proposed conflict as low priority and
     make clear that an accepted original remains in effect until the replacement is accepted
   - A draft supplement does not change the original's status; each ADR has its own status
   - Do not compare rejected, deprecated or superseded decisions as currently effective
5. Check relationship integrity for each targeted ADR, regardless of either record's status:
   - Use the canonical skill and template for supplement and supersession rules and link
     placement. Check both directions of supplement links (`Supplements` / `Supplemented by`)
     and effective supersession links (`Supersedes` / `Superseded by`), including incoming
     references from other ADRs when the target's reciprocal link is absent
   - For a pending or rejected replacement, check its proposal note and status against the
     canonical lifecycle; do not require an effective supersession backlink on the original
     before the replacement is accepted. Flag premature effective supersession and other
     relationship/status mismatches as low-priority findings
   - Resolve each relative link from the containing ADR's directory and identify the target by
     its resulting file path, not its numeric prefix alone. Verify the destination exists, the
     link label and any status number match the destination, and the reciprocal link points back
     to the same source file. If the counterpart is ambiguous, report it rather than guessing
   - Report missing, broken or incorrect reciprocal links as low-priority findings. When only
     one ADR is targeted, report the issue under that ADR, identifying the counterpart by path;
     do not report separate findings for untargeted ADRs
6. Check for WIP information under the canonical skill's placeholder rule. Scan visible
   content **and** HTML comments (`<!-- ... -->`) — placeholders hidden in comments are
   findings too
7. Scan for any HTML comments (`<!-- ... -->`) in the ADR body
   - Skip any comment already reported as a WIP placeholder finding in step 6
   - An HTML comment is a finding unless it is clearly part of an inline code example
     or snippet that illustrates the ADR topic (e.g. a code block demonstrating a
     configuration format that happens to use HTML comment syntax)
   - Authoring hints, reminders, placeholder instructions, or URLs to be replaced are
     not content — flag them as low-priority findings and suggest converting to
     visible text or removing the comment entirely

When reporting findings, order them by ADR numbering. Separate each ADR section with `---`.
Valid severity labels are `[high]` and `[low]`.

ALWAYS use the following format for each ADR with findings — do NOT use tables or any other
structure:

<output-format>
# ADR-xxxx: ADR title

**[high]** The decision of ... contradicts ...

**[low]** Considered options only lists one alternative.
</output-format>

If an ADR has no findings, report it as:

<output-format>
# ADR-xxxx: ADR title

No findings for this ADR.
</output-format>
