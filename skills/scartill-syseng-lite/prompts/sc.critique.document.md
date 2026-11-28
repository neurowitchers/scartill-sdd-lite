# Critique Document

## Goal

Run a structured, human-adjudicated critique pass on a **document under critique** without any external feedback input: analyze it against authoritative and supporting inputs along explicit lenses, ask only the clarifying questions that matter, propose accept/reject-flagged findings, then consolidate the adjudicated result into residual deviations. Where `Ingest Feedback` starts from someone else's feedback, this command *originates* the critique.

## Parameters

Take them from a seed file if the user points to one (typically `seed/critique-<PASS>.md`), otherwise from the prompt, otherwise ask. Do not guess paths; verify that each exists. State any default you apply.

| Parameter   | Meaning                                                                                              |
|-------------|------------------------------------------------------------------------------------------------------|
| `WORKSPACE` | The document workspace (see the **Workspace layout** in `SKILL.md`); all outputs are created relative to it. |
| `PASS`      | Two-digit pass number, unique per workspace. Default: next unused number in `critiques/`.            |
| `TARGET`    | The document(s) under critique, plus any provenance/mapping file (e.g. a task-to-results mapping).   |
| `PRIMARY`   | Authoritative inputs. Any deviation of the target from them MUST be flagged as its own finding.      |
| `SECONDARY` | Supporting inputs, lower authority than `PRIMARY`.                                                   |
| `LENS`      | The axes the critique tests (e.g. internal consistency; consistency with `PRIMARY`; declared maturity; applicable framework or regulatory rules). Default: internal consistency and consistency with `PRIMARY`. |

If `TARGET` or `PRIMARY` cannot be established, ask before proceeding. A seed is a hand-written intent document (`references/frontmatter.md`, artifact type: seed); if it carries `draft: true`, stop and ask the user to release it. When a seed is consumed, set `consumed: true` and stamp `consumed-at`.

### Phase 0 — Seed (optional, offered when no seed was given)

Critiques are typically repeated, so keep one seed per pass in `seed/critique-<PASS>.md`.

- **No seed, parameters given inline:** after resolving and verifying them, offer to write `seed/critique-<PASS>.md` from `templates/critique-seed.md` (`{workspace}`, `{title}`, `{PASS}` replaced, parameters filled in). Write it with `draft: false`, since the user already supplied the values.
- **Repeat pass:** if `seed/` already holds earlier critique seeds, offer to derive the new seed from the highest-numbered one, with `PASS` incremented and the user's changes applied. Carry over `TARGET`, `PRIMARY`, `SECONDARY`, `LENS` and `Notes`; show the user what was carried over and let them amend it. Copy only the seed, never the earlier critique's findings (see **ISOLATION**).
- **Seed written by this step:** it is generated, so include the shared provenance block (`generated-by: "Critique Document"`, `source`: `inline` or the earlier seed's relative path, `generated-at`).
- Never overwrite an existing seed; sequence-suffix on collision. Decline is fine: proceed with the parameters in memory.

Seeds are consumed once per pass: on use, set `consumed: true` and stamp `consumed-at`. A later pass gets a new seed rather than reusing a consumed one.

## Operating Constraints

- **HUMAN ADJUDICATION**: The agent proposes; the user decides. Stop at every gate. Never set a flag on the user's behalf and never infer a decision for a `[ ]` item.
- **EVIDENCE**: Every finding cites its evidence — an anchor in `TARGET` plus the conflicting or supporting source. No uncited findings.
- **NO TARGET EDITS**: The critique only proposes. Do not modify `TARGET` unless the user explicitly asks for amendments at Gate C.
- **NO PADDING**: Confirm in a single sentence anything that passes scrutiny. Drop finding fields that do not apply rather than filling them.
- **TRACEABILITY / RETAIN UNCERTAINTY**: Every finding reaches a definite outcome; unresolved items become explicit deviations, not assumptions.
- **ISOLATION**: Do not consult earlier critique files of the same workspace; each pass is analysed independently.
- **RELATIVE PATHS**: Use relative paths only in generated artifacts. `inputs/` is import-only: never write into it.
- **PROVENANCE**: Add an HTML-comment provenance trail (source file and section) where the repository's rules require it.

## Working Directories

Questions → `quest/`, critique → `critiques/`, residual deviations → `feedback/`. Create lazily; never overwrite (sequence-suffix on collision).

## Flag Legend

Same legend as `Ingest Feedback` (`sc.ingest.feedback.md`); include it verbatim at the top of the critique:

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

## Steps

### Phase I — Analyse (silent)

1. Read `TARGET`, then `PRIMARY`, then `SECONDARY`.
2. Test the target along every axis in `LENS`. Record findings internally with anchors. Write nothing yet. Always check:
   - claims that exceed the declared maturity, or silently drop promised work;
   - contradictions between sections, between the document and its provenance mapping, and between the document and `PRIMARY`;
   - terms or acronyms used inconsistently;
   - content that belongs to another document's scope.

### Gate A — Questions

3. Ask only what cannot be decided from the sources and materially changes the critique. Prefer multiple choice. If there is nothing to ask, say so and skip to Phase II.
4. Write `quest/critique-<PASS>-questions.md` with questionnaire frontmatter (`references/frontmatter.md`, artifact type: questionnaire): `generated-by: "Critique Document"`, `spec` set to the relative path of the critique file that will be written, `generated-at`, `status: awaiting-answers`, `round: 1`. Body: a one-paragraph scope note, then per question:

```markdown
## Q1 — <short title>

**Status:** `open`

<question>

- [ ] **A — <label>:** <consequence>
- [ ] **B — <label>:** <consequence>
- [ ] **C — Other:** <user free text>

**Answer:** <!-- user fills in -->
```

5. STOP. Give the user the file path and wait for confirmation. Do not proceed on partial answers; ask for any missing one. After confirmation set `status: resolved`.

### Gate B — Suggestions

6. Ensure `critiques/` exists. Write `critiques/critique-<PASS>.md` with critique frontmatter (`references/frontmatter.md`, artifact type: critique): `status: new`, `target` (relative path), `target-revision` (`git log -1 --format=%H -- <path>`, blank if uncommitted). Body: title, the document under critique, inputs actually used, the questions file applied, then the Flag Legend, then the findings.
7. One finding per issue, addressed to the document's authors, ordered by severity then position in the target:

```text
### CR-NN — <one-line headline>
Anchor: <section / line of TARGET>
Axis: <which LENS axis>   Severity: <Critical | Major | Minor>

Finding: <what is wrong, with the concrete contradiction or scenario>
Source conflict: <PRIMARY/SECONDARY reference, section-level>
Remedy: <the concrete change required>

Accept: [ ]
> <user comment placeholder>
```

   Flag every deviation from `PRIMARY` as its own finding. Where the workspace defines its own severity scale or finding fields (e.g. in its `AGENTS.md`), use those instead.
8. STOP and wait until the user has set the flags and confirms the critique is adjudicated.

### Gate C — Finalise

Re-read the adjudicated critique. If any `[ ]` item remains, ask the user to decide; do not infer.

9. Ensure `feedback/` exists. Write a **forward-looking** deviations document there (`<YYYY-MM-DD>-critique-<PASS>-deviations.md`) containing only items a human must still act on or track — not a log of work done:
   - the not-accepted portion of `[p]`;
   - `[c]` items awaiting clarification;
   - `[r]` items the agent still considers valid (state the reasoning once; do not relitigate);
   - `[d]` deferred items;
   - user answers that conflict with `PRIMARY`.

   Each as `D-NN — <title> (from CR-NN, [flag])` with **What remains open**, **Action required**, **Owner / when**. Items already tracked in the target's own open-question register need no duplicate; say so in a closing note.
10. For each `[a]` item, ensure `tasks/` exists and create a brainstorming task from the project's task template (`templates/task-template.md`), populating task frontmatter per the schema: `generated-by: "Critique Document"`, `source` as the critique's relative path, `generated-at`, `status: not-started`.
11. Amendments are out of scope by default. Only if the user explicitly asks, amend `TARGET` from accepted (`[x]`, valid portion of `[p]`) findings and then set the critique's `status` to `applied`. Otherwise leave the critique `status: new` and report that no amendments were applied.

## Output

| Artefact   | Path                                                       |
|------------|------------------------------------------------------------|
| Questions  | `quest/critique-<PASS>-questions.md`                       |
| Critique   | `critiques/critique-<PASS>.md`                             |
| Deviations | `feedback/<YYYY-MM-DD>-critique-<PASS>-deviations.md`      |
| Tasks      | `tasks/` (one per `[a]` item)                              |

## Follow-up Sessions

Resume from the current gate and update only the artifact that gate owns. Do not alter other files without an explicit request.
