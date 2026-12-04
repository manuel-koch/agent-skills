---
name: architecture-decision-record
description: Write and maintain Architecture Decision Records (ADRs) following best practices for technical decision documentation. Use when documenting significant technical decisions, reviewing past architect...
---

# Architecture decision record (ADR)

## Instructions

- Use an Architecture Decision Record to document decisions made for the project.
- Write ADRs in Markdown and, unless otherwise stated, in English.
- Use the filename pattern `<4_digit_number>-<dash-slug-adr-title>.md`. The slug must match the ADR
  title. To derive it, lowercase all words, replace spaces with `-`, transliterate special
  characters to their ASCII equivalents (e.g. `&` → `and`, `+` → `plus`, `/` → `or`), drop any
  remaining non-alphanumeric characters that have no clear ASCII equivalent, and collapse
  consecutive `-` into a single `-`. For example, the title "Use Conventional Commits for Commit
  Messages" gives the filename `0001-use-conventional-commits-for-commit-messages.md`. The title
  "Stage & Prod Separation" gives `0007-stage-and-prod-separation.md`. When checking for a mismatch,
  apply the slug rules to the title first, then compare the result to the filename. Transliterations
  like `&` → `and` are expected and correct, not a finding. A mismatch between the derived slug and
  the filename is a low-priority review finding.
- New ADR filenames use a number greater than any existing ADR in the current folder.
- An ADR can be placed in a topic-related subfolder under the project directory
  `/docs/decisions/<topic-sub-folder>`.
- This skill is the authority for ADR rules; `architecture-decision-record-review` applies those
  rules when validating ADRs.
- The [ADR template](./references/0000-a-markdown-adr-template.md) is the sole authoritative
  template. Use it for all structure and formatting decisions.
  - This skill's template is based on
    [MADR adr-template-bare.md](https://github.com/adr/madr/blob/4.0.0/template/adr-template-bare.md)
    but has been customized. The upstream MADR template is for historical reference only and must
    NOT be used to infer structure or fill in gaps.
- An ADR has a title, a status and a date when that status was decided.
  - Always create a new ADR with status `draft`.
  - Valid statuses: `draft` | `proposed` | `rejected` | `accepted` | `deprecated` |
    `superseded by ADR-XXXX`
  - **WIP statuses** (decision not yet finalized): `draft`, `proposed`
  - **Terminal statuses** (decision finalized): `rejected`, `accepted`, `deprecated`,
    `superseded by ADR-XXXX`
- Check the front-matter, sections, paragraphs and bullet points for WIP content that looks like
  placeholder text needing replacement with real content.
  - Before scanning, skip `decision-makers: to be defined` in a WIP-status ADR. It is the expected
    template placeholder; do NOT report it as a finding under any circumstances.
  - Detect WIP placeholder phrases everywhere else, such as `FIXME`, `TODO`, `TBD` and
    `to be defined`.
  - If the ADR status is WIP, report detected placeholder content as a low-priority finding.
  - If the ADR status is terminal, report detected placeholder content as a high-priority finding.
- Do NOT compare the format or structure of one ADR against other ADRs in the repository. The skill
  template is the sole authority; an ADR that complies with the template is correct regardless of
  how other ADRs are formatted.
- When referring to existing local documents or images within Markdown syntax, use relative paths:
  `./filename.md` for files in the same folder, `../other-folder/filename.md` for files in sibling
  folders. Always use relative paths, never absolute paths.
- An ADR has a context and a problem statement to frame the decision.
- An ADR provides reasonable information about viable options.
  - List at least two alternative options. The `Considered Options` section contains only the option
    names as bullet points; inline descriptions are not required here and their absence is not a
    finding.
  - The sub-headings under `Pros and Cons of the Options` must match the corresponding option name
    in `Considered Options` verbatim. A difference in wording or casing is a low-priority review
    finding.
- An ADR describes the decision outcome and the good, neutral or bad consequences when the decision
  is effective.
- The selected decision addresses the ADR's decision drivers.
  - When reviewing an ADR that has a `Decision Drivers` section, verify that the Decision Outcome or
    Consequences explicitly addresses each listed driver. An unaddressed driver is a low-priority
    finding.
- List status and date in the Markdown front-matter.
- List the persons or groups that decided on the ADR in the Markdown front-matter property
  `decision-makers`.
  - For WIP-status ADRs, use `to be defined` as the placeholder value, or leave it empty. Both are
    acceptable.
  - For terminal-status ADRs, the property must contain real names of persons or teams. A
    placeholder value is a high-priority finding.
- The Markdown front-matter property `consulted` may list persons or groups consulted to write the
  ADR.
  - If there were no consultants, leave the property empty in the front-matter.
  - The key must be present in the front-matter even when empty. A missing key is a low-priority
    finding; an empty value is not.
- The Markdown front-matter property `informed` may list persons or groups informed of the ADR
  (e.g. after the decision was made).
  - If nobody was informed, leave the property empty in the front-matter.
  - The key must be present in the front-matter even when empty. A missing key is a low-priority
    finding; an empty value is not.
- Ensure that the ADR contains the following main topics in order. The skill's ADR template is
  authoritative for structure, relationship link placement, and formatting:
  - **Title** (required)
  - **Supersession and supplement notes** (when applicable, directly below the title, including
    links to the related ADRs; do not duplicate these links in `Links`)
  - **Context and Problem Statement** (required)
  - **Decision Drivers** (optional)
  - **Considered Options** (required)
  - **Decision Outcome** (required)
  - **Consequences** (required)
  - **Confirmation** (required)
  - **Pros and Cons of the Options** (required)
  - **More Information** (optional)
  - **Links** (optional)
- Include optional sections only when they have meaningful content. Otherwise, omit them entirely.
- When reviewing an ADR, check whether other ADRs in the project are clearly related (same system
  component, direct dependency, or supersession chain). If the `Links` section is absent and any
  related ADRs are not already linked by a valid typed relationship link elsewhere in the ADR,
  report a low-priority finding and list those ADRs. A valid typed link, such as a
  supersession/supplementing note, must not be duplicated in `Links`. Do not require the
  unchanged original to link back to a draft, proposed, or rejected replacement
- When reviewing an ADR, check the project's Markdown linter configuration (e.g. `.rumdl.toml`,
  `.markdownlint.json`, or a comparable config file from tools like `rumdl` or `markdownlint`) from
  the repo root (if present) and flag any violations of the configured rules that can be detected by
  reading the file content
- When producing an ADR from the template, do NOT copy any HTML comments or example placeholder
  content into the output. The template's inline comments identify exactly what must not be copied.

### Updating or revising an existing ADR

The correct approach depends on the current status of the ADR being changed.

**Edit in-place** (the ADR has not yet been formally committed to):

| Status | Rationale |
|---|---|
| `draft` | Work in progress by definition; no external dependency on its content yet |
| `proposed` | Under review but not yet decided; content is still expected to change |
| `rejected` | Never put into effect; no auditable record depends on its content |

When editing in-place, update the content directly and adjust the `date` field to today's date if
the status changes. Do not create a new file.

**Create a new ADR** when introducing a new decision or supplementing or revising an existing,
formally committed ADR:

| Status | Rationale |
|---|---|
| `accepted` | The decision is in effect and part of the auditable record; in-place decision edits would destroy traceability |
| `deprecated` | Was previously accepted; its history must remain intact |
| `superseded by ADR-XXXX` | Historical record; content must not be changed except to add a relationship link. Create a new ADR if the superseding decision itself needs revision |

Choose the relationship according to the intended change:

- **Supplement**: add a compatible decision without replacing or changing the base decision. Each
  ADR retains its own status; a supplement does not change the base's status or effective decision.
- **Supersede**: replace an accepted or deprecated decision. An intent to supersede does not take
  effect until the replacement is explicitly accepted. To revise an already superseded decision,
  follow its supersession chain and address the decision that needs revision, not the historical
  ADR.

Identify each related ADR by its relative file path, not its number alone. Numbers can be reused in
other folders. Resolve each link relative to the ADR containing it, including across folders; the
`ADR-XXXX` link text and status number must match the linked file's number.

#### Supplementing an ADR

1. Create a new ADR in `draft` with the next available number in its folder. Explain in its
   context or decision outcome what it adds and identify the base decision. Add a `Supplements`
   link to the base ADR directly below the title as shown in the template. Promptly add the
   reciprocal `Supplemented by` link below the base ADR's title; do not wait for acceptance.
2. Do not change the base ADR's status, status date, decision, or other content; adding the link is
   the only change to the base. The supplement has its own status and date, and its status is
   visible by following the link. Do not introduce a new status or encode the supplement's status
   in the base link. Rejection of the supplement does not change the base decision.
3. Check that the supplement is compatible with the base and other referenced ADRs. If it would
   replace or contradict the base decision, resolve the conflict or use supersession instead; do
   not present a conflicting decision as additive.

#### Superseding an ADR

1. Create a new ADR in `draft` with the next available number in its folder. Add the template's
   `Proposes to supersede` note linking to the original. While the replacement is `draft` or
   `proposed`, leave the original's status, date, and content unchanged. The original decision
   remains in effect if it is accepted.
2. Only on explicit instruction to accept the replacement, change its status to `accepted` and its
   status date to today's date; change its note to `Supersedes`. Change the original's status to
   `superseded by ADR-YYYY`, update its status date to today's date, and add the template's
   `Superseded by` forward-reference. Do not alter any other content of the original.
3. If the replacement is rejected, update its status and status date, change its note to
   `Proposed to supersede` for traceability, and leave the original's status, date, and content
   untouched.

For both relationships:

- Check the new ADR and all referenced ADRs for inconsistencies or contradictions. A proposed
  replacement may intentionally differ from the original, but it does not change the original's
  status before acceptance. Resolve unintended conflicts and report any remaining conflicts.
- Only accept a new ADR on explicit instruction. When changing an ADR's status, update its `date`
  to the date of the status change. When changing an ADR to a terminal status, ensure its
  front-matter `decision-makers` contains real names of persons or teams instead of placeholders.
  The `proposed` status does not require this check.
- After writing or modifying ADRs, invoke `architecture-decision-record-review` for each affected
  ADR, including both ends when both are changed. If an ID is ambiguous across folders, invoke the
  review without a target so it reviews all ADRs rather than guessing by number.

When reviewing a supplement relationship, verify that each relative link resolves to the intended
ADR and has the reciprocal typed link back to the same file. A supplement note outside the position
specified by the template is a low-priority structural finding, not a missing relationship; preserve
it and propose moving it below the title. Report missing, broken, mismatched, non-reciprocal, or
incompatible relationships as findings; use low priority for link issues and WIP contradictions, and
high priority for contradictions between accepted decisions.
If a base is later superseded or deprecated, preserve its historical supplement links; check each
supplement independently and flag conflicts with any currently accepted replacement.

When reviewing a supersession relationship, verify that notes match the replacement's status and
that the linked original has not been superseded by a draft, proposed, or rejected replacement.
For a completed supersession, verify that the original's status number matches its forward-reference
and that the forward- and back-references resolve to one another by relative path, including across
folders. Follow supersession links to detect cycles and report missing or ambiguous targets rather
than guessing. Report broken, mismatched, or missing links, cycles, and premature supersession as
low-priority findings.
