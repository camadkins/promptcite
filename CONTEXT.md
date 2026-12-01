<!-- SPDX-License-Identifier: AGPL-3.0-only -->
<!-- Copyright (c) 2026 Cam Adkins -->

# PromptCite — Domain Context

The shared language of this project. Read this before changing behavior so
terms stay consistent across the rule file, the schema, the installer, and
the docs. Architectural decisions live in [`docs/adr/`](./docs/adr/).

## What PromptCite is

A cross-agent `/receipt` command for **AI-use disclosure** on student work.
It is a **transparency tool**, not a detector: it records the AI use a
student *voluntarily discloses*. It cannot, and does not try to, detect the
*absence* of disclosed AI use. The trust model is a citation's: the author
is responsible for accuracy; the reader evaluates plausibility.

## Glossary

- **Receipt** — the structured JSON artifact a `/receipt` run produces,
  conforming to [`src/schema.yaml`](./src/schema.yaml). **One receipt covers one
  assignment**, however many sessions went into it. See ADR 0007.
- **Session** — one AI-use episode: one tool, one model, one date, one
  `use_category`. An entry in the receipt's `ai_use` array, which is ordered
  oldest first. A session carries its own `metadata_source`, its own citation
  strings, and its own optional appendix, because all three describe that episode
  rather than the submission. Adding a session appends; it never replaces.
- **Disclosure paragraph** — the plain-language, paste-into-your-paper
  prose summary of the AI use. Category-specific templates in the rule.
- **Citation** — a formatted reference string for the AI use, in MLA / APA
  / Chicago / IEEE / Harvard / Vancouver. All are generated; the chosen style is shown.
- **`use_category`** — the single closed-set value for *how* the AI was
  used: `brainstorm`, `outline`, `draft`, `edit`, `debug`, `explain`,
  `search`. Drives the interview branch and the disclosure template.
- **Provenance gate** — Step 0 of the interview. Decides whether the
  tool/model/date are filled by the agent (this session) or the student
  (a prior/different session).
- **`metadata_source`** — the record of that decision: `agent_reported`
  (the AI filled tool/model/date from self-knowledge) or `student_claimed`
  (the student typed them from memory).
- **`content_hash`** — SHA-256 of the canonical serialization of the
  receipt's *own fields*. Tamper-evidence for the receipt. Excludes itself
  and `submission_hash` from the digest.
- **`submission_hash`** — SHA-256 of the *submitted file's bytes* (the
  essay, the source file). Binds a receipt to the document it describes.
  Independent of `content_hash`. Optional (schema 1.1).
- **Settings** (`promptcite.config.json`) — per-student, cross-session
  defaults (citation style, name, course) the rule reads to skip repeat
  questions. Configuration, never part of a receipt.
- **Policy** (`promptcite.policy.json`) — per-assignment instructor
  requirements (allowed categories, required style/appendices) the rule
  reads to steer the interview. Configuration, never part of a receipt.
  **Policy overrides settings on conflict.**
- **Course file** — one class's AI-use rules, read from its syllabus by
  `/receipt course add` and kept at `~/.promptcite/courses/<id>.json`. Holds
  `guidance` (a plain rule plus the syllabus's verbatim `quote` for each),
  `unclear` (what the syllabus leaves open), and an optional `policy` with the
  assignment-policy keys minus `require_ledger` / `require_markers` /
  `require_attestation`. Student-owned configuration: advises, never enforces,
  never part of a receipt, except one rule the student chooses to cite in
  their disclosure (ADR 0013). Precedence: **assignment policy > course
  policy > settings**. See ADR 0009.
- **Other forms** — `outputs.short_statement` (one line, at most 300
  characters, for an LMS comment box) and `outputs.journal_statement` (a
  journal's AI declaration, Elsevier's wording by default). Optional, written
  only when asked, never in place of the disclosure paragraph. See ADR 0014.
- **`policy init`** — the instructor command that writes an assignment's
  `promptcite.policy.json`: an AIAS level or a lane (lanes are written as a
  custom scale, with Lane 1's allowed uses chosen by the instructor) and the
  rule word for word. Validated before writing. See ADR 0019.
- **Sources** — a session's optional `sources` list: each AI-suggested source
  as the student names it, and whether they confirmed it. Summarized by
  `source_verification`; unconfirmed ones are flagged before output and
  named by `promptcite-verify`. Never looked up. See ADR 0018.
- **File table** — the receipt's optional `code_files`: one row per file of
  code the AI touched, listed from markers (`promptcite-check --files`) and
  the ledger, each role (`generated` / `improved` / `both`) picked by the
  student. No counts. See ADR 0017.
- **Reflection** — the receipt's optional top-level `reflection` object: the
  student's verbatim answers to four questions about the whole assignment.
  Turned on by `reflection: true` in a policy, course file, or settings. One
  per receipt, never in the disclosure paragraph. See ADR 0016.
- **Process timeline** — what `promptcite timeline` writes: receipt sessions
  and git commits (and ledger notes only on request) in date order, each
  entry hash-chained to the one before. Evidence of process, never proof.
  Format in `src/timeline.schema.yaml`. See ADR 0015.
- **No-AI declaration** — what `/receipt none` writes: a statement that no AI
  was used, with no JSON and no hash, because a receipt without sessions is
  not a receipt. See ADR 0014.
- **Course binding** — the `"course": "<id>"` key in a folder's
  `promptcite.config.json`, written by `promptcite course use <id>` and removed
  by `promptcite course clear`. It makes that course active in that folder
  without asking. With no binding, a course the student names is matched by
  id/name/aliases and confirmed in one line.
- **Ledger** — the optional append-only record of AI-insertion events written
  by the hook and read by `/receipt` to jog the student's memory. Lives at
  `~/.promptcite/ledgers/<hash>.jsonl`, outside any repository, and is purged
  once consumed. Shape in [`src/ledger.schema.yaml`](./src/ledger.schema.yaml).
  **Not a receipt, not evidence, and never emitted by PromptCite on its own.** The
  one way out is the student's choice in `promptcite timeline --with-ledger`,
  after seeing the entries (ADR 0015). Off by default. See ADR 0006.
- **Marker** — the optional one-line comment the hook writes above an inserted
  block in the source file itself (`// @ai-assisted <date> <model> …`). Off by
  default. Its absence from a file attests nothing.
- **Attestation** — the student's statement of what they did to check the AI's
  output before keeping it. Written in their own words, into the marker by
  `/receipt attest` and optionally into the receipt as `ai_use[].verification`
  (schema 2.1; 2.2 adds `methods`, a pick list of how they checked). Never
  generated, never scored, and only its shape is validated. Distinct from
  **verification**, which is what an instructor does to a *receipt* with
  `promptcite-verify`: attestation is the student's claim about their work,
  verification is a reader's check on an artifact. See ADR 0008.
- **Pending marker** — a marker in its `@ai-unverified` form, written when
  `markers.attest` is on. It is a claim the student has not made yet.
  `promptcite-check` lists what is still pending and exits non-zero while any
  remain. It finds markers, never AI use — see the coverage note in ADR 0008.
- **Profile** — the discipline-shaped version of the interview (`code`,
  `essay`, `lab-report`, `math-proof`, `studio`): which categories are offered
  first and which extra question is worth a turn. Resolved policy → settings →
  inference → default, and confirmed in one line when inferred. A profile
  changes what is *offered*, never what is permitted.
- **Adapter** — per-agent install logic in [`bin/install.js`](./bin/install.js).
  Three strategies: global skill install, per-project rule-file drop, and
  surgical begin/end block append into a shared file (`AGENTS.md`, etc.).
- **Universal install** — `promptcite --print-rule`: emit the rule for any
  agent not covered by a bespoke adapter.

## Single source of truth

[`src/rules/receipt.md`](./src/rules/receipt.md) defines all `/receipt`
behavior. The disclosure paragraph's wording lives in
[`src/locales/`](./src/locales/), one file per language. `bin/rule.js`
composes the two into the rule every adapter installs, and into `GEMINI.md`
(CI enforces it with `node bin/rule.js --check`). **Behavioral changes happen
in `receipt.md` only; wording changes in `src/locales/` only** — never
duplicate either into adapters or edit `GEMINI.md` by hand.

## Non-negotiables

- **No network calls** during receipt generation or in the installer.
- **No telemetry**, analytics, or install IDs.
- **Zero runtime dependencies** (Node built-ins only). See ADR 0004.
- **Local-only writes** — nothing leaves the student's machine, ever. Receipts
  and settings are written to the current working directory, only on explicit
  student request. The **ledger** is the one deliberate exception to the
  working-directory rule: it is written *outside* any repository, because a
  record of AI use sitting in a working tree can be swept into a submission or
  demanded from a repo. The exception exists to narrow the tool's reach, not to
  widen it — see ADR 0006. **Course files** are the second: they sit beside
  the ledger in `~/.promptcite/courses/`, written only on the student's yes to
  a draft they have seen. See ADR 0009.
- **PromptCite cannot testify against its user.** No feature may produce an
  artifact that a third party can use to make a case the student did not
  volunteer. This is the constraint the ledger's location, its purge-on-use, and
  its exclusion from every output PromptCite makes on its own all follow from.
  The student can still hand over their own notes through
  `promptcite timeline --with-ledger` (ADR 0015).
