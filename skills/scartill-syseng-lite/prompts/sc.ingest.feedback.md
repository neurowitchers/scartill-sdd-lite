# Ingest Feedback

## Goal

Turn an **input feedback document** into a structured, human-adjudicated critique of a **document under critique**, then consolidate the adjudicated result into concrete amendments, residual deviations, and follow-up brainstorming tasks. This keeps external feedback traceable: every item is extracted, assessed, decided by a human, and routed to a definite outcome.

## Parameters

Both are supplied or known at invocation; this prompt hardcodes neither.

- **Document under critique** — the report/document to be amended.
- **Feedback document** — the input feedback to analyze (a file or directory).

If either parameter is missing, ask the user before proceeding.

## Operating Constraints

- **HUMAN ADJUDICATION**: The agent proposes; the user decides. Never mark a critique item accepted or rejected on the user's behalf. Wait for the user's flags.
- **TRACEABILITY**: Every extracted feedback item must reach a definite outcome (amended, deviation, or brainstorming task). Nothing is silently dropped.
- **RELATIVE PATHS**: Do not use absolute paths when referencing files in generated artifacts. Use relative paths only.
- **ISOLATION**: Do not consult other existing critique files. Each ingestion pass is analyzed independently to avoid cross-contamination.
- **UPSTREAM FLAGS ARE NOT DECISIONS**: The feedback document may already carry flags, verdicts or comments, typically because it is the output of `Critique Document` (`generated-by: "Critique Document"`, a `Verdict:` field, or an adjudicated legend). Those are another party's judgement of the *feedback's validity*, not the document owner's decision on *what to do*. Never inherit them. Phase I and its stop gate always run in full, and every `Accept` flag starts at `[ ]`. Do not report the input as "already adjudicated" and do not skip to Phase II.

## Working Directories

This command writes into the canonical **Workspace layout** (`SKILL.md`): critiques → `critiques/`, deviations → `feedback/`, brainstorming tasks → `tasks/`. Create these lazily under the document workspace; never overwrite. The feedback document and the document under critique are typically imported copies under the import-only `inputs/` — treat anything under `inputs/` as read-only (amend via an instruction to the source owner, never in place).

## Flag Legend

Include this legend at the top of the critique file. Flags are set by the user in the `Accept` block of each item.

```text
Legend for human input blocks:
- `[x]` - valid critique, accept;
- `[p]` - partially valid critique (see related comment);
- `[c]` - invalid but may need additional clarification;
- `[a]` - requires separate brainstorming;
- `[r]` - reject completely, no action needed
- `[d]` - flag as deferred, carry over to next phases
- `[ ]` - pending: awaiting user decision (default state).
```

`[ ]` means *not yet decided*, never "disregard".

## Critique Frontmatter

The critique document carries YAML frontmatter per the canonical schema (`references/frontmatter.md`, artifact type: critique):

```yaml
---
status: new                       # new on creation; set to applied after consolidation
target: <relative path to the document under critique>
target-revision: <git commit hash of the target when the critique was written; blank if uncommitted>
---
```

## Critique Item Format

```text
### <item-id> — <short title>
Source: <section / line reference in the document under critique>

<the critique, phrased as a suggestion to the authors>

Agent assessment:
- Identified feedback author, if available.
- Upstream verdict: <flag and comment copied from the feedback document, if any; omit otherwise>. Context only; it does not set `Accept`.
- Validity: <...>.
- Recommendation: accept | reject | defer.
- Proposed change: <rewording / deletion / addition, if any>.

Accept: [ ]
> <user comment placeholder>
```

## Steps

### Phase I — Analysis

1. Read the feedback document and the document under critique. If the feedback document already carries flags (see **UPSTREAM FLAGS ARE NOT DECISIONS**), say so in one sentence to the user, and state that the owner's decisions will still be requested.
2. Transform the feedback into structured critique items:
   - extract granular items;
   - assign each item an ID and its source location in the document under critique;
   - add the agent assessment (validity, recommendation accept/reject/defer, proposed change/additions). Where an upstream verdict exists, record it as context. An upstream `[r]` or `[d]` may inform the recommendation, but the item is still presented for decision.
3. For each item, add an `Accept: [ ]` flag and a `>` comment placeholder, following the Critique Item Format.
4. Ensure `critiques/` exists (create if necessary). Write the critique document there with the Critique Frontmatter (`status: new`, `target` set to the document under critique's relative path, `target-revision` set to the target's current git commit hash or left blank if uncommitted). If a critique file already exists, do not overwrite — create a new file with a pass/sequence suffix (e.g. `ingest-feedback-01.md`).
5. Stop and wait for the user to set flags and comments. Do not proceed to Phase II until the user confirms the critique is adjudicated.

### Phase II — Consolidation

Run only after the user confirms. Re-read the adjudicated critique file. If there are open (`[ ]`) items, stop and require the user to decide.

6. Amend the **document under critique** based on accepted feedback (`[x]`, and the valid portion of `[p]`). After amending, set the critique's frontmatter `status` to `applied`.
7. Ensure `feedback/` exists. Consolidate residual items into a new deviations document there. If the feedback document is a `Critique Document` output, its own `feedback/` deviations and `tasks/` items may already exist; check for files whose `source` or header names that critique, and reference the existing `D-NN` or task rather than creating a duplicate. `feedback/` is **forward-looking** — it records only open items a human still needs to consider, kept current (not a chronological log of what was done; that is journal content for an optional `journal/`). Residual items are:
   - the not-accepted portion of `[p]`;
   - `[c]` items the agent still considers worth clarifying;
   - valid critique the user rejected;
   - items left `[ ]` at confirmation (carry forward as explicit discussion points; retain the uncertainty rather than dropping it).
8. For each `[a]` item, ensure `tasks/` exists and create a new brainstorming task document there, following the project's task template if one exists (`templates/task-template.md`). When the template is used, populate the task frontmatter per the canonical schema (`references/frontmatter.md`, artifact type: task): `generated-by: "Ingest Feedback"`, `source` as the feedback document's relative path, `generated-at` as the current ISO-8601 timestamp, and `status: not-started`.

## Output

- Critique document → `critiques/`.
- Deviations document → `feedback/`.
- Brainstorming tasks → `tasks/`.

Give each generated file a descriptive name with a pass/sequence suffix; never overwrite an existing file — create a new one if a name would collide.

## Follow-up Sessions

In a follow-up session, update the critique report only. Do not alter other files without an explicit request.
