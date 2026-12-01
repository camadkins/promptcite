# Changelog

All notable changes to this project documented here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning: [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.2.0](https://github.com/camadkins/promptcite/compare/v2.1.0...v2.2.0) (2026-12-01)


### Added

* add JSON output to --list ([#59](https://github.com/camadkins/promptcite/issues/59)) ([8e7e0f5](https://github.com/camadkins/promptcite/commit/8e7e0f502609da43b27e7f481f2f7c0a217573f0))
* add JSON output to timeline verify ([#52](https://github.com/camadkins/promptcite/issues/52)) ([b6e248a](https://github.com/camadkins/promptcite/commit/b6e248afe51918691f673f0a81dad0f2f0c2ac98))
* add Vancouver citation style ([#60](https://github.com/camadkins/promptcite/issues/60)) ([6c0d1c2](https://github.com/camadkins/promptcite/commit/6c0d1c266ead376626ed06b161aca645609edd27))


### Fixed

* bump receipt schema to 2.3 for Vancouver ([#61](https://github.com/camadkins/promptcite/issues/61)) ([2ccb30f](https://github.com/camadkins/promptcite/commit/2ccb30f82e70b90248032c99b4ac08b1199a11e8))


### Docs

* invite students and add AI use guidelines ([#62](https://github.com/camadkins/promptcite/issues/62)) ([1e31891](https://github.com/camadkins/promptcite/commit/1e31891e5ef9127a9a81ea4921bc54bec598c195))

## [2.1.0](https://github.com/camadkins/promptcite/compare/v2.0.0...v2.1.0) (2026-11-09)


### Added

* ai levels per assignment ([05dc4fd](https://github.com/camadkins/promptcite/commit/05dc4fdd6a32804097e36a5bd39650f8287f053e))
* attest mode, check gate, ledger picker, discipline profiles ([3b2fb79](https://github.com/camadkins/promptcite/commit/3b2fb79c0cceabfd79ba1b49c5995ffc5cad67c2))
* cite the course rule in the disclosure ([e54592f](https://github.com/camadkins/promptcite/commit/e54592f7f863ba80e59e93c734454a2d5c2ce7f7))
* course policies, session hook ([#35](https://github.com/camadkins/promptcite/issues/35)) ([cbaebcf](https://github.com/camadkins/promptcite/commit/cbaebcfb7d92d2f661c5bce31a6a72e98c61cf12))
* disclosure strings in per-language locale files ([#4](https://github.com/camadkins/promptcite/issues/4)) ([f15f116](https://github.com/camadkins/promptcite/commit/f15f116bbc634905cda83bc42a7f6de89c6d8f94))
* flag unconfirmed sources ([c7da5f4](https://github.com/camadkins/promptcite/commit/c7da5f4b3681fb2c4329a6434f0e73787a1b75cb))
* more agents, offline help ([#32](https://github.com/camadkins/promptcite/issues/32)) ([d29e3fc](https://github.com/camadkins/promptcite/commit/d29e3fceb3682dc749fc8d5a344d83d3f9ba5412))
* per-file ai table for code ([1956c8d](https://github.com/camadkins/promptcite/commit/1956c8d24daccd3dcd145d2b53788c83bfd96bb5))
* policy init for instructors ([24c4fb4](https://github.com/camadkins/promptcite/commit/24c4fb46a2770840c972e0ccd2d099abd2271c2e))
* process timeline ([549e51f](https://github.com/camadkins/promptcite/commit/549e51f70d3d60c8b0978a6e4cc6db6428562de4))
* promptcite help for students and instructors ([f218921](https://github.com/camadkins/promptcite/commit/f218921ffe8598e8114c110a730f07ad06cca87d))
* reflection questions ([d5a6b30](https://github.com/camadkins/promptcite/commit/d5a6b30aaecaf314a695b7b0cfb6410ecb87b669))
* short, journal and no-ai statements ([b86ac13](https://github.com/camadkins/promptcite/commit/b86ac13dd8e44c3e50775f81009f2afb73e1c4b4))
* stage and extent per session ([c9286ef](https://github.com/camadkins/promptcite/commit/c9286ef527773ea2eb6bd4b84c111cd0e75b88f0))
* verify for instructors ([#34](https://github.com/camadkins/promptcite/issues/34)) ([1c3d703](https://github.com/camadkins/promptcite/commit/1c3d703be4e6e0ae14d1e5c711b8ff79bdb394f6))


### Fixed

* citation styles ([#33](https://github.com/camadkins/promptcite/issues/33)) ([f2df884](https://github.com/camadkins/promptcite/commit/f2df8840d9e20be092b7755ef0e17c075f245a82))
* file modes, policy init write race, timeline table escaping ([492c4f5](https://github.com/camadkins/promptcite/commit/492c4f55342be69d88a8b36f4215f7d20408299a))
* hashing recipe matches verify on non-ascii receipts ([#43](https://github.com/camadkins/promptcite/issues/43)) ([f5f5708](https://github.com/camadkins/promptcite/commit/f5f570890e103174a84b09e0bb416ae6ee36c63e))
* policy init reads the policy file instead of checking it first ([f2b8722](https://github.com/camadkins/promptcite/commit/f2b8722e453a58a448a4b324b98dcace54d14786))
* timeline and policy check edge cases ([0b4fb25](https://github.com/camadkins/promptcite/commit/0b4fb25fdc1ad930f5a44ce7f84e380a74a384c7))
* timeline never runs git diff drivers ([4f1914b](https://github.com/camadkins/promptcite/commit/4f1914be796a630cea7e34f6f7fb22dc0a30febe))
* timeline skips ledger session pointers ([0b04484](https://github.com/camadkins/promptcite/commit/0b04484d835071c7ed72a7b885b7c1680597ace9))
* warn on uses outside allowed_categories instead of narrowing them ([57aca4a](https://github.com/camadkins/promptcite/commit/57aca4a5d02850c98e51d45c8d029406f18a98ea))


### Docs

* add edit and explain example receipts ([#30](https://github.com/camadkins/promptcite/issues/30)) ([9cf585f](https://github.com/camadkins/promptcite/commit/9cf585f81afa2cd918f2354e4429f081c928c0e9))
* add instructor policy examples for writing, CS, and lab courses ([#41](https://github.com/camadkins/promptcite/issues/41)) ([fb81af9](https://github.com/camadkins/promptcite/commit/fb81af9e8c3f08748d12e261886123b97a57aef4))
* fix install, verify and flag docs ([543cafd](https://github.com/camadkins/promptcite/commit/543cafdf59b29db6998b66a45e4ab5f916a1f4ea))
* readme for 2.1.0 ([2e78032](https://github.com/camadkins/promptcite/commit/2e780325fec90d31e5b08941c41165adafcfb25c))
* refresh edit and explain examples ([e7781f6](https://github.com/camadkins/promptcite/commit/e7781f690939994f5c69378c2eb983fc1387fe18))
* schema 2.2 in the rule, ledger and timeline wording ([547937b](https://github.com/camadkins/promptcite/commit/547937b9f8046d3a551ab6280913ebe46acc26ca))
* update example citations ([#39](https://github.com/camadkins/promptcite/issues/39)) ([b1a1020](https://github.com/camadkins/promptcite/commit/b1a1020d7e8bf933efc99841df697f746b4286ad))
* update threat model ([0333115](https://github.com/camadkins/promptcite/commit/0333115b182d181a741d404f55430c1a1dc9c2e7))


### Removed

- **npm publishing.** The publish workflow is gone and PromptCite is not on the
  npm registry. It never published successfully — npm refused the credential
  because publishing from CI needs an Automation-type token to bypass 2FA — and
  the human review gate did not work as designed, since release-please creates
  its own GitHub Release and that fired the publish on merge rather than on a
  deliberate click. Installing from GitHub needs no registry account and no
  long-lived token sitting in repo secrets, so the trade was not worth it.

  Nothing about how anyone installs PromptCite changes:
  `npx -y github:camadkins/promptcite` is what the docs have always said.

  Kept from that work, because none of it was npm-specific: the CLI
  entry-point fix (below), the smaller published tree — `npm install
  github:...` honours `package.json` `files` exactly as the registry would, so
  a GitHub install is 12 files rather than 18 — and the signed provenance
  bundle attached to each GitHub Release.

## [2.0.0](https://github.com/camadkins/promptcite/compare/v1.1.0...v2.0.0) (2026-08-01)

### BREAKING

- **Receipt schema 2.0 — `ai_use` is now an ordered array of sessions.** One
  receipt covers one *assignment*, however many sessions went into it.

  This fixes silent under-disclosure, not a missing feature. `ai_use` was a
  single object, `/receipt` defaulted to `ai-receipt.json` with no collision
  check, and the rule file told students to run it once per session and "combine
  manually" — so a student working across several days overwrote their own
  earlier receipt and submitted one session believing they had disclosed all of
  them.

  `metadata_source`, the citation strings, and `appendix` move onto each session,
  because each describes one episode rather than the submission.
  `outputs` keeps only `disclosure_statement`. `submission_hash` and the
  `content_hash` algorithm are unchanged. Field-by-field mapping in
  `docs/SCHEMA-CHANGELOG.md`; reasoning in
  `docs/adr/0007-multi-session-receipts.md`, which supersedes ADR 0005.

  **Nothing is lost and no one has to migrate by hand.** `bin/verify.js` reads
  both 1.x and 2.0, and `/receipt` upgrades an older receipt in place the first
  time a session is added to it.

### Added

- ~~**npm publishing**~~ — **shipped in the 2.0.0 notes but never actually
  worked, and has been removed.** The workflow reached the registry and was
  refused (`EOTP`: npm requires an Automation-type token to bypass 2FA in CI),
  and the intended review gate did not hold either — release-please publishes
  its own GitHub Release, so `release: published` fired on merge rather than on
  a human clicking publish. PromptCite installs from GitHub, which needs no
  registry account, no token in repo secrets, and no publish step.
  `npx -y github:camadkins/promptcite` is the supported path.
- **The release tarball now ships its signed provenance bundle** as
  `promptcite-<tag>.tar.gz.intoto.jsonl`. The attestation was already being
  produced, but only to GitHub's attestation API — anything reading release
  assets, including OpenSSF Scorecard's Signed-Releases check, saw an unsigned
  tarball.
- **`bin/verify.js` reads both schema generations.** It branches on
  `schema_version`, never on the runtime type of `ai_use` — an instructor
  holding a 1.x receipt from last term is not told it is malformed. The report
  now prints one line per session with that session's own provenance, and names
  the schema generation it found. Session lists are never totalled: "5 sessions"
  reads as a severity score, and it is not one.
- **`examples/multi-session-receipt.json`** (+ `.md`) — a two-session, two-tool,
  mixed-provenance 2.0 receipt. `brainstorm-receipt.json` stays at 1.1 on purpose
  as the backwards-compatibility fixture.
- **`/receipt` appends instead of overwriting.** Step 0 now looks for a receipt
  matching this assignment and offers to add the session to it. Choosing a
  separate receipt writes to the next free filename. A receipt is never
  overwritten — replacing one destroys a disclosure the student believes they
  made.

- **AI-use ledger** (optional, off by default). An append-only local record of
  AI-insertion events that `/receipt` reads to jog the student's memory instead
  of asking them to reconstruct their AI use from recall. Lives at
  `~/.promptcite/ledgers/<hash>.jsonl` — outside any repository — and is purged
  once a receipt consumes it. Shape in `src/ledger.schema.yaml`. Never emitted
  in a receipt, never converted into a number, never presented as complete.
  See `docs/adr/0006-ledger-outside-the-repository.md`.
- **`/receipt recall`** — read-only look at your own ledger. Does not interview,
  generate, or purge.
- **`promptcite-hook`** (`bin/hook.js`) — the optional recorder that feeds the
  ledger. One binary for every agent: Claude Code and Codex CLI emit the same
  `PostToolUse` envelope, and any agent that can run a command on a post-tool
  event works unchanged. Zero dependencies, no network, silent, and always
  exits 0 — it can never block, alter, or auto-approve a tool call, and never
  the reason an edit fails. Off unless the ledger is enabled.
- **`hook-register` install strategy** (5th, alongside `global-skill`,
  `rule-drop`, `block-append`, `cli-extension`) plus the `claude-hook` and
  `codex-hook` entries. Merges a `PostToolUse` entry into the agent's own hooks
  config, preserving everything already there; backs the file up first, is
  idempotent, and uninstalls only its own entry. **Never installed by `--all`** —
  a new `optIn` manifest flag makes it an explicit `--only <id>` choice, since
  it changes how the user's agent behaves rather than dropping a rule file.
  `--list` shows these under "Optional add-ons" rather than in the agent count.
- **Optional markers** — with `markers.enabled`, the hook writes one short
  comment above a sufficiently large inserted block
  (`// @ai-assisted 2026-08-01 Claude Opus 5 via PromptCite (pc:a4f21)`).
  Off by default, skipped for whole-file writes, short edits, unrecognized file
  types, ambiguous targets, and anything already marked. Absence of a marker
  attests nothing.
- **New optional settings** `ledger` and `markers` in `promptcite.config.json`,
  and **new optional policy keys** `require_ledger` / `require_markers` in
  `promptcite.policy.json` so an instructor can set the norm for a whole class.
- **Schema 1.1** (additive; 1.0 receipts stay valid). New optional fields:
  `outputs.citation_ieee`, `outputs.citation_harvard`, and top-level
  `submission_hash`. See `docs/SCHEMA-CHANGELOG.md`.
- **IEEE and Harvard citation styles** alongside MLA / APA / Chicago.
  `/receipt` now offers all five and stores all of them in `outputs`.
- **`submission_hash`**: optional SHA-256 of the *submitted file's bytes*,
  binding a receipt to the specific document it describes (distinct from
  `content_hash`, which covers the receipt's own fields). Computed only
  when the agent has code execution and the student names the file.
- **`/receipt` command surface**: `/receipt help`, `/receipt quick`
  (fast path using saved settings), and `/receipt settings`. Bare words
  primary; `--help` / `--quick` / `--settings` accepted as aliases.
- **Persistent settings** via `promptcite.config.json` (cwd): `/receipt`
  reads defaults (citation style, name, course, instructor, flow) and
  skips the questions it already has answers for. Config is never hashed
  or emitted in a receipt.
- **`promptcite --print-rule`** (alias `--manual`): emit the `/receipt`
  rule to stdout for a universal install into any agent not in the matrix.
- **`promptcite --init-config`**: scaffold a starter `promptcite.config.json`.
- **`bin/verify.js` upgrade**: schema validation + a plain-English
  instructor report, plus new exit code `4` (hash intact but schema
  invalid). Exported `validateSchema` and `formatReport`.
- **`/receipt verify <file>`**: verify an existing receipt in-agent
  (recompute hash + schema-check + plain-English report) — mirrors the
  `promptcite-verify` CLI for people who work in the chat, not the terminal.
- **Instructor policy file** (`promptcite.policy.json`): an instructor can
  publish allowed categories, a required citation style, mandatory
  source-verification, and required appendices; `/receipt` steers the
  interview to it. Policy overrides student settings on conflict. Example
  at `docs/promptcite.policy.example.json`; documented in for-instructors.
- **`promptcite --doctor`**: diagnose an install — per-agent detection,
  rule-file presence/drift, and config/policy presence. Read-only.
- **14 more agents** (10 → 24): Amazon Q Developer, Kiro, Augment Code,
  Trae, JetBrains Junie, Goose, Replit Agent, OpenHands, Qodo, Zed —
  config paths verified against 2026 docs — plus first-class entries for
  the `AGENTS.md` family (opencode, Amp, Crush, Jules), which each detect
  via their own signal and share one idempotent `AGENTS.md` block. Jules
  is cloud-based: install explicitly, not auto-detected.
- `docs/SCHEMA-CHANGELOG.md`: canonical receipt-schema version history.
- `CONTEXT.md` (domain glossary) and `docs/adr/` (architecture decision
  records: free-form model field, no v1 signing, additive schema policy,
  zero runtime deps, single-session scope).
- `tests/install.test.js`: subprocess tests for `--doctor`, `--print-rule`,
  and `--init-config --dry-run` (write-nothing assertions).
- `tests/verify.test.js`: 18 → 26 unit tests (added schema-validation,
  exit-code-4, and report coverage).
- New CI job `Test`: runs `node --test tests/*.test.js` on Linux.
- `pr-checks` bot: two new blocker rules (examples/*.json schema
  validation, verify-against-example sanity check).

### Fixed

- **`promptcite-verify` and `promptcite-hook` did nothing when installed as a
  package.** npm installs a bin as a symlink, so `process.argv[1]` is the link
  while `import.meta.url` is the real file; the direct comparison guarding the
  CLI entry point never matched and the command exited 0 in silence —
  indistinguishable from success. Both now compare realpaths. Running the files
  from a repo checkout always worked, which is why no existing test caught it;
  there is now one that installs through a symlink and fails without the fix.


- **Scorecard results no longer post to GitHub code scanning.** Scorecard emits
  every finding at `error` severity, so posture notes ("repository was created
  within the last 90 days", "project is not fuzzed") landed in the same alert
  list as real defects and kept the aggregate code-scanning check red on every
  PR. Three genuine CodeQL race-condition findings in `bin/hook.js` were merged
  past as a direct result. Scoring still publishes to the Scorecard API, which
  is what the README badge and scorecard.dev read — only the security-tab upload
  is gone, and the job now runs without `security-events: write`.
- **`bin/hook.js` file-system races** (CodeQL). The ledger writer read the whole
  file, dropped expired lines, and wrote it back before appending — which can
  destroy an event another process appended in between, and agents run tools in
  parallel. The hook is now strictly append-only (`O_APPEND`, so concurrent
  writes interleave safely); TTL filtering already happened at read time in
  `/receipt`, so the rewrite was redundant as well as unsafe.
- **Marker writes can no longer clobber a newer file.** The marker path checked
  a path and then acted on it; it now holds one descriptor for the whole
  read-modify-write and confirms through that descriptor that size and mtime are
  unchanged before committing. If anything moved, it skips — a missing marker is
  harmless, overwriting the student's code is not.

### Changed

- **The published package is a third smaller** — 18 files to 12, 254 kB to
  186 kB unpacked. `GEMINI.md` alone was 44 kB and byte-identical to
  `src/rules/receipt.md` (CI enforces that they match), so it was shipping
  twice. Also dropped from the tarball: `CLA.md`, `INSTALL.md`, `install.sh`,
  `install.ps1`, `gemini-extension.json` — all of which belong to the GitHub
  checkout, not to an installed package. README links still resolve, because
  npm rewrites relative links against the repository.


- `docs/for-instructors.md`: new sections on recommending PromptCite without
  recommending surveillance, and a software-review table for departments
  (no network, no telemetry, no accounts, zero runtime deps, AGPL, auditable).
- `CONTRIBUTING.md`: the "add an agent" steps said `npm run typecheck && npm
  test`; the PR template says `bun`. Now consistent.
- `bin/verify.js`: exported `canonicalize`, `computeHash`, `runVerify`
  for testability. CLI entry now only runs when invoked directly.
  `computeHash` now also excludes `submission_hash` from the digest.
- `src/rules/receipt.md`: model self-report guidance now asks for the
  specific tier + version (e.g. "Claude Opus 4.8") and to flag
  uncertainty rather than invent precision.
- `bin/install.js`: refactored the 10 bespoke per-agent adapters into a
  declarative `MANIFEST` + 4 generic strategies (global-skill, rule-drop,
  block-append, cli-extension). Adding an agent is now a one-line data
  entry. Behavior preserved; install/uninstall/list/dry-run unchanged.
- `examples/brainstorm-receipt.json`: regenerated at schema 1.1 with the
  new citation fields and a recomputed `content_hash`.
- Dependencies: regenerated `bun.lock` for TypeScript 6 / @types/node 25;
  bumped 5 GitHub Actions versions (Dependabot).
- Removed the dead `format` npm script (`prettier --check` — prettier was
  never a dependency).
- README hero block: switched the sample names to the same fictional
  values as `examples/brainstorm-receipt.json` (ENGL 251, Dr. Martinez,
  C. Hawkins).

### Commits

* ai_use is re-typed from an object to a non-empty array. metadata_source, the citation strings, and appendix move onto each session; outputs keeps only disclosure_statement. Consumers must branch on schema_version. bin/verify.js reads both 1.x and 2.0, and /receipt upgrades older receipts in place, so nothing is lost.
* add hook-register install strategy for Claude Code and Codex ([017eb78](https://github.com/camadkins/promptcite/commit/017eb787054d38f2f6245da91dcdf4fcdcc375e5))
* add optional AI-use ledger and /receipt recall ([e10e89a](https://github.com/camadkins/promptcite/commit/e10e89ad1abe801bb0d2feb4a2f16fc13832fc11))
* add promptcite-hook, the observe-only ledger recorder ([04cda98](https://github.com/camadkins/promptcite/commit/04cda98df42c0bf0ecb9faf012b2f51e8b1b5419))
* receipt schema 2.0 — one receipt covers a whole assignment ([2ce04d7](https://github.com/camadkins/promptcite/commit/2ce04d7cb823d5e905da9cc7571b2ca3a80cdc5f))
* verify both schema generations and add a 2.0 example ([4f5d183](https://github.com/camadkins/promptcite/commit/4f5d18312d6ab081f6687e9ca0bef6937ff546ac))
* make the npm package correct and lightweight ([e1f8b44](https://github.com/camadkins/promptcite/commit/e1f8b441bf83c3216582ae072d0b17218e6b8327))
* remove file-system races in the hook's ledger and marker writes ([439e408](https://github.com/camadkins/promptcite/commit/439e408e1e5eaf9d558bda6b310bbbb370968029))
* add instructor guidance on the ledger and a software-review table ([2d29f41](https://github.com/camadkins/promptcite/commit/2d29f4178201a3cd60c0da037afafbffb12955a6))
* instructor guidance for multi-session receipts ([996c7ff](https://github.com/camadkins/promptcite/commit/996c7ff9aca30c1329980795976e58c0fb45bd8e))

## [1.1.0](https://github.com/camadkins/promptcite/compare/v1.0.0...v1.1.0) (2026-06-10)


### Added

* next build — 24 agents, schema 1.1, /receipt modes, verify + policy ([ea5b8c8](https://github.com/camadkins/promptcite/commit/ea5b8c8c8b7a4eefd7295dbbe40568d91f8a8fcc))


### Docs

* readme rewrite for clearer install + marketing scan ([9574492](https://github.com/camadkins/promptcite/commit/95744927e7e959e48a8069102d6e13d9038ff5d6))

## [1.0.0] — 2026-05-28

The MVP. Cross-agent `/receipt` skill + dual-license + CLA
infrastructure + supply-chain hardening, all shipped together.

### Added

**The product**
- `/receipt` slash command available across 10 AI coding/writing
  agents via native install paths (no registry dependency for v1.0)
- Receipt outputs: MLA 9 / APA 7 / Chicago 17 citation strings,
  plain-language disclosure paragraph, structured JSON receipt
  validated against `src/schema.yaml`
- Seven `use_category` values: brainstorm, outline, draft, edit,
  debug, explain, search
- **Step 0 provenance gate** with `metadata_source` field
  (`agent_reported` when the AI fills its own tool/model/date,
  `student_claimed` when the student types them in)
- Token-clumped interview flow: brainstorm path drops from 11 turns
  to ~5 with no information loss
- **`content_hash` field** (sha256 of canonical other-fields) for
  tamper-evident receipts. Agent computes it at generation time if it
  has a code-execution tool, sets null otherwise. Honest framing:
  speed bump, not signature.
- **`promptcite-verify` CLI** (`bin/verify.js`) for instructors:
  recomputes the hash and reports match / mismatch / null / user error
  with distinct exit codes (0 / 1 / 2 / 3).

**Install matrix (10 native adapters)**
- **Global install:** Claude Code (`~/.claude/skills/promptcite/SKILL.md`),
  Gemini CLI (`gemini extensions install <repo>`)
- **`--with-init` per-project rule-file drops:** Cursor, Windsurf,
  Cline, Continue, Roo Code
- **`--with-init` surgical-block append:** GitHub Copilot
  (`.github/copilot-instructions.md`), Codex CLI (`AGENTS.md`),
  Aider (`CONVENTIONS.md`)
- One-liner install for macOS / Linux / WSL / Git Bash
  (`curl … | bash`) and Windows PowerShell (`irm … | iex`)
- Installer flags: `--dry-run`, `--only <id>`, `--all`, `--with-init`,
  `--uninstall`, `--non-interactive`, `--no-color`, `--config-dir`,
  `--force`, `--list`, `--version`, `--help`
- `--all` filters by `detect()`: only installs for agents actually
  present on the user's machine
- Post-install message guides the user to a fresh agent session and
  the `/receipt` command, with a docs link.

**Licensing & contributor governance**
- AGPL-3.0-only community license + commercial license available
  (`LICENSE-COMMERCIAL`)
- Harmony Agreement HA-CLA-I-LIST 1.0 for individual contributors
  (`CLA.md`)
- Harmony Agreement HA-CLA-E stub for entity contributors
  (`CLA-ENTITY.md`)
- CLA Assistant bot live and enforced via required status check
- Maintainer chain of custody in `MAINTAINERS.md`

**CI/CD pipeline**
- 7 GitHub Actions workflows: `ci.yml`, `pr-checks.yml`, `release.yml`,
  `scorecard.yml`, `codeql.yml`, `dependabot.yml`, `CODEOWNERS`
- PR-checks bot — project-specific checklist; sticky comment shows only
  failures/warnings (or "looks good"), never exposes passed checklist
- 8 required status checks on `main` (license/cla, Typecheck,
  Install dry-run × 2 OS, Gemini extension manifest valid,
  GEMINI.md synced, PR checklist, Analyze JavaScript)
- Release workflow auto-creates GitHub Release on `v*` tag push with
  sigstore build-provenance attestation (verifiable via
  `gh attestation verify`)
- OSSF Scorecard runs weekly + on push for supply-chain hygiene
- CodeQL static analysis on every PR + weekly
- Dependabot weekly updates for npm devDeps + GitHub Actions versions
- All TypeScript / @types/node / GitHub Action major versions on
  current (TS 6.0.3, @types/node 25.x, actions/checkout v6, etc.)

**Documentation**
- `README.md` — project overview, status, install, license summary
- `INSTALL.md` — per-agent install matrix with concrete commands
- `NOTICE.md` — plain-English dual-license summary
- `SECURITY.md` — vulnerability reporting + threat model
- `MAINTAINERS.md` — chain of custody
- `CONTRIBUTING.md` — contributor guide, CLA flow, scope
- `CODE_OF_CONDUCT.md` — Contributor Covenant 2.1 (reference)
- `docs/for-instructors.md` — instructor-facing receipt-reading guide
- `examples/brainstorm-receipt.{json,md}` — sample receipt artifact

### Known limits (intentional)

- The receipt JSON is **locally editable** after generation.
  `metadata_source` is a transparency marker, not a tamper-proof
  signature. PromptCite v1.0 has no server-side signing, transparency
  log, or instructor-side verification — that's future-direction
  integration work, out of scope for v1.0.
- Long-tail agents beyond the 10 in the matrix are not yet supported.
  The vercel-labs/skills registry submission is deferred until the
  project has earned the maintainer time of other devs.
- English-only receipt output. Non-English disclosure templates are
  post-v1.0.
- Multi-session receipt aggregation is not supported — students
  needing to disclose AI use across multiple sessions run `/receipt`
  per session and combine manually.

### Security

- Repo branch protection: `enforce_admins=true`, no force-pushes,
  no deletions, `dismiss_stale_reviews=true`, all 8 required checks
- Solo collaborator (maintainer); CLA bot blocks merges from any
  external contributor without a signed CLA
- Sigstore build-provenance attestation on tagged releases — users
  can verify the release tarball wasn't tampered with via
  `gh attestation verify`
- Zero runtime dependencies in the installer (Node built-ins only)
- No telemetry, no analytics, no install IDs, no phone-home
