# Contributing

Thanks for showing up. Ideas are as welcome as code. If you have a
thought about how PromptCite should work, open an issue and say it, even
if you don't plan to build it.

## Students, this is for you too

PromptCite is made for students, and we want the students who use it to help
build it. If it's your first open source PR, this is a good place to start.
Pick a [good first issue](https://github.com/camadkins/promptcite/labels/good%20first%20issue),
comment to claim it, and ask questions in the issue if you get stuck.
Examples, docs, translations, and telling us what didn't work in your class
all count.

## Using AI

AI tools are okay here. We want people behind the contributions, so use AI to
help you, not to do the whole thing for you.

- **If you used AI, we'd prefer you say so.** Name the tool and what you used
  it for. One line is enough, like "Used Codex to draft the tests, then
  checked and edited them." Put it in the PR description, not in a commit
  trailer.
- **Know your change.** Read it, test it, and be ready to explain it in
  review. You're responsible for it, whatever tool you used.
- **We take your word for it.** We don't run AI detectors on contributions,
  and saying you used AI won't count against you.

## Before you PR

1. Open an issue first for substantive changes. The receipt rule
   (`src/rules/receipt.md`) is opinionated, so talk design before
   coding. Small fixes can go straight to a PR.
2. Your contribution is licensed under AGPL v3, the same as the rest of
   the project. There's nothing to sign.

## What's welcome

- Bug fixes for things you actually hit
- Tightening of the receipt rule based on real classroom use
- New agent adapters (we ship 26; see "Add an agent" below — a great first PR)
- Honest framing in docs — no overclaim of verifiability

## What's not

- Detection features. Originality scores. AI-probability estimates.
  PromptCite is a disclosure artifact, not a lie detector.
- Telemetry. Phone-home. Install IDs.
- Web app or hosted service backends. Local-only stays local-only.

## Add an agent (a good first PR)

Adding support for an AI agent is the friendliest way to contribute, and
it's usually the agent *you* already use. Thanks to the manifest in
`bin/install.js`, it's a one-line data entry — no new install logic.

**1. Find your agent's rules convention.** Where does it read project
instructions? Two shapes matter:
- Its **own rules directory** (e.g. `.youragent/rules/`) → strategy
  `rule-drop` (we write our own file there; nothing else is touched).
- A **shared single file** it reads (e.g. `AGENTS.md`, `.goosehints`) →
  strategy `block-append` (we surgically add a marked block and preserve
  whatever's already in the file).
Link the official docs for the path in your PR.

**2. Add one entry to `MANIFEST`** in `bin/install.js`. Copy the closest
existing entry. You need: `id`, `name`, `strategy`, a `detect` spec
(`cwdPaths`/`homePaths`/`command` that prove the agent is present), and
the `path`. Per-project writes use `requiresInit: true` + `onMissingInit:
'stub'`.

```js
{ id: 'youragent', name: 'Your Agent', strategy: 'rule-drop', base: 'cwd',
  path: '.youragent/rules/promptcite-receipt.md',
  requiresInit: true, onMissingInit: 'stub', detect: { cwdPaths: ['.youragent'] } },
```

**3. Verify it round-trips** (in a throwaway directory, never your real
config):
```bash
cd "$(mktemp -d)"
node /path/to/promptcite/bin/install.js --only youragent --with-init   # file appears?
node /path/to/promptcite/bin/install.js --doctor                       # shows up-to-date?
node /path/to/promptcite/bin/install.js --only youragent --with-init --uninstall  # gone?
```
For `block-append`, put some existing text in the file first and confirm
it survives both install and uninstall.

**4. Wire up the rest, then open the PR.** Add a row to the matrix in
`INSTALL.md`, run `bun run typecheck && node --test tests/*.test.js`, and
open the PR with a conventional commit subject.
Release Please writes `CHANGELOG.md` from that subject, so don't edit it. If the agent reads `AGENTS.md`, it may already be
covered — check the `AGENTS.md` family note in `INSTALL.md` first.

## Review

The maintainer reviews and merges once CI is green.

## Reporting

- Bugs: [GitHub Issues](https://github.com/camadkins/promptcite/issues)
- Security: `security@camadkins.com` (see [`SECURITY.md`](./SECURITY.md))
- Ideas and questions: [GitHub Issues](https://github.com/camadkins/promptcite/issues)
- Maintainer chain of custody: [`MAINTAINERS.md`](./MAINTAINERS.md)
