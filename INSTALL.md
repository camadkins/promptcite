# Install PromptCite

One install. Adds `/receipt` to every supported AI coding/writing agent
on your machine.

> The one-liner URLs below resolve against the `main` branch by default.
> For maximum determinism, install from a tagged release (e.g.,
> `…/main/install.sh` → `…/v2.0.0/install.sh`) — tagged releases include
> a sigstore build-provenance attestation you can verify with
> `gh attestation verify <tarball> --repo camadkins/promptcite`.

## One-liner

**macOS / Linux / WSL / Git Bash**

```bash
curl -fsSL https://raw.githubusercontent.com/camadkins/promptcite/main/install.sh | bash
```

**Windows (PowerShell 5.1+)**

```powershell
irm https://raw.githubusercontent.com/camadkins/promptcite/main/install.ps1 | iex
```

What it does:

- Auto-detects every supported agent installed on your machine
  (Claude Code, Cursor, Codex, Gemini CLI, Copilot, etc.).
- For each one, writes that agent's rule where it reads it (a global skill,
  or for per-project agents a rule file in your project when you pass
  `--with-init`).
- Leaves the optional AI-use hooks alone. Those install only with `--only`.
- Skips anything you don't have. Safe to re-run. ~30 seconds end-to-end.

### The command-line tools

The `promptcite`, `promptcite-verify`, and `promptcite-check` commands need
one more step, since the install above only sets up your agents:

```bash
npm install -g github:camadkins/promptcite
```

Or run any of them without installing: `npx -y github:camadkins/promptcite help`
for `promptcite`, and `npx -y -p github:camadkins/promptcite promptcite-verify ...`
for the other two.

Want to preview before installing? Use `--dry-run`:

```bash
curl -fsSL https://raw.githubusercontent.com/camadkins/promptcite/main/install.sh | bash -s -- --dry-run
```

## Per-agent install

If you want to install for one agent (or want to see exactly what command
runs under the hood), use the table below. Every row also works as
`--only <id>` to the unified installer.

| Agent | Install command | Auto-activates? |
|---|---|:-:|
| **Claude Code** | `npx -y github:camadkins/promptcite --only claude` | Global: skill at `~/.claude/skills/promptcite/SKILL.md` (type `/receipt`) |
| **Gemini CLI** | `gemini extensions install https://github.com/camadkins/promptcite` | Yes |
| **Codex CLI** | `npx -y github:camadkins/promptcite --only codex` | Global: surgical block in `~/.codex/AGENTS.md`. With `--with-init`, also `AGENTS.md` at project root |
| **Cursor** | `npx -y github:camadkins/promptcite --only cursor` | Global: skill at `~/.cursor/skills/receipt/SKILL.md` (type `/receipt`). With `--with-init`, also `.cursor/rules/promptcite-receipt.md` |
| **Windsurf** | `npx -y github:camadkins/promptcite --only windsurf --with-init` | Per-project rule file at `.windsurf/rules/promptcite-receipt.md` |
| **Cline** | `npx -y github:camadkins/promptcite --only cline` | Global: `~/Documents/Cline/Rules/promptcite-receipt.md`. With `--with-init`, also `.clinerules/promptcite-receipt.md` |
| **GitHub Copilot** | `npx -y github:camadkins/promptcite --only copilot --with-init` | Repo-wide instructions via `--with-init` |
| **Continue** | `npx -y github:camadkins/promptcite --only continue --with-init` | Per-project rule file at `.continue/rules/promptcite-receipt.md` |
| **Roo Code** | `npx -y github:camadkins/promptcite --only roo` | Global: `~/.roo/rules/promptcite-receipt.md` and the `/receipt` command at `~/.roo/commands/receipt.md`. With `--with-init`, also `.roo/rules/promptcite-receipt.md` |
| **Aider** | `npx -y github:camadkins/promptcite --only aider --with-init` | Surgical block in `CONVENTIONS.md` at project root (load via `--read CONVENTIONS.md` or `.aider.conf.yml`) |
| **Amazon Q Developer** | `npx -y github:camadkins/promptcite --only amazonq --with-init` | Per-project rule file at `.amazonq/rules/promptcite-receipt.md` |
| **Kiro** | `npx -y github:camadkins/promptcite --only kiro` | Global: `~/.kiro/steering/promptcite-receipt.md`. With `--with-init`, also `.kiro/steering/promptcite-receipt.md` |
| **Augment Code** | `npx -y github:camadkins/promptcite --only augment --with-init` | Per-project rule file at `.augment/rules/promptcite-receipt.md` |
| **Trae** | `npx -y github:camadkins/promptcite --only trae --with-init` | Per-project rule file at `.trae/rules/promptcite-receipt.md` |
| **JetBrains Junie** | `npx -y github:camadkins/promptcite --only junie --with-init` | Surgical block in `.junie/guidelines.md` |
| **Goose** | `npx -y github:camadkins/promptcite --only goose` | Global: surgical block in `~/.config/goose/.goosehints`. With `--with-init`, also `.goosehints` at project root |
| **Replit Agent** | `npx -y github:camadkins/promptcite --only replit --with-init` | Surgical block in `replit.md` at project root |
| **OpenHands** | `npx -y github:camadkins/promptcite --only openhands --with-init` | Surgical block in `.openhands/microagents/repo.md` |
| **Qodo** | `npx -y github:camadkins/promptcite --only qodo --with-init` | Surgical block in `best_practices.md` at project root |
| **Zed** | `npx -y github:camadkins/promptcite --only zed --with-init` | Surgical block in `.rules` at project root |
| **opencode** | `npx -y github:camadkins/promptcite --only opencode` | Global: block in `~/.config/opencode/AGENTS.md` and the `/receipt` command at `~/.config/opencode/commands/receipt.md`. With `--with-init`, also `AGENTS.md` at project root |
| **Amp (Sourcegraph)** | `npx -y github:camadkins/promptcite --only amp` | Global: surgical block in `~/.config/amp/AGENTS.md`. With `--with-init`, also `AGENTS.md` at project root |
| **Crush (Charm)** | `npx -y github:camadkins/promptcite --only crush` | Global: surgical block in `~/.config/AGENTS.md`. With `--with-init`, also `AGENTS.md` at project root |
| **GitHub Copilot CLI** | `npx -y github:camadkins/promptcite --only copilot-cli` | Global: surgical block in `~/.copilot/copilot-instructions.md` |
| **Factory Droid** | `npx -y github:camadkins/promptcite --only droid` | Global: surgical block in `~/.factory/AGENTS.md`. With `--with-init`, also `AGENTS.md` at project root |
| **Jules (Google)** | `npx -y github:camadkins/promptcite --only jules --with-init` | Surgical block in `AGENTS.md` (cloud agent — install explicitly; not auto-detected) |

Agents marked **Global** install to your user-level config with a plain
`promptcite` run, so one install covers every project. `--with-init` adds the
per-project file too. Uninstall removes exactly what install wrote and leaves
the rest of your own `AGENTS.md` / rules files alone.

The full agent matrix lives in `bin/install.js` under the `MANIFEST`
array — each agent is one declarative entry (strategy + detect + path).

**`AGENTS.md` family.** Codex, opencode, Amp, Crush, Droid, and Jules all read
`AGENTS.md`. A plain install writes each one's own global file (for example
`~/.codex/AGENTS.md`). With `--with-init`, installing any of them also writes
the same idempotent block to the project's root `AGENTS.md`, which they share.
They're listed separately for discoverability. Any *other* `AGENTS.md`-aware agent picks
up `/receipt` automatically once that block exists. For anything still
unlisted, `promptcite --print-rule` is the universal fallback.


## Optional: the AI-use hook

Separate, explicit, and never part of a normal install. The hook records your
AI insertions locally so `/receipt` can remind you what you did instead of
asking you to remember. Install it only if you want that:

| Agent | Install command | Registers in |
|---|---|---|
| **Claude Code** | `npx -y github:camadkins/promptcite --only claude-hook` | `~/.claude/settings.json` (hooks block) |
| **Codex CLI** | `npx -y github:camadkins/promptcite --only codex-hook` | `~/.codex/hooks.json` |

Both agents use the same hooks format, so one recorder (`bin/hook.js`) serves
both. It registers for three events: after a tool runs, when you send a prompt,
and when a session starts. Any other agent that can run a command on those
events is a one-line `MANIFEST` entry away.

**Registering the hook turns nothing on.** It stays inert until you opt in:

```json
// promptcite.config.json
{ "ledger": { "enabled": true } }
```

What it does and doesn't do:

- Records **only** timestamp, tool, model, file, and lines added — never your
  code, never your prompts. It also notes where your agent keeps its own
  session transcript on your machine (the file path only, once per session), so
  `/receipt` can read it later if your agent has compacted or cleared its
  context. It never copies the transcript.
- If you have a course file saved (`promptcite course`), it also reminds your
  agent of that course's rules when you mention the course in a prompt. That
  writes nothing to disk and works whether or not the ledger is on.
- Writes to `~/.promptcite/ledgers/`, deliberately **outside** any repository,
  so it can't be swept into a submission. `/receipt` purges what it uses.
- Never blocks, alters, or auto-approves a tool call. It observes after the
  fact and always exits 0 — it cannot be the reason an edit fails.
- Backs up the config before its first write, is safe to run twice, and
  `--uninstall` removes only its own entry, leaving your other hooks alone.

Add `"markers": { "enabled": true }` if you also want a one-line
`// @ai-assisted …` comment above larger inserted blocks. Off by default.

## Any other agent (universal install)

Using an agent that isn't in the matrix above? PromptCite still works —
the `/receipt` behavior is a single rule file, so any agent that reads a
custom-instructions / rules / system-prompt file can run it. Print the
rule and drop it wherever that agent looks:

```bash
npx -y github:camadkins/promptcite --print-rule > my-agent-rules.md
# then paste/point your agent at my-agent-rules.md
```

`--print-rule` (alias `--manual`) writes nothing and makes no network
calls — it just emits the rule to stdout.

## Settings (skip the repeat questions)

`/receipt` reads an optional `promptcite.config.json` in the current
directory for the things that don't change between assignments — your
citation style, your name/ID, your default course and instructor. When
present, `/receipt` uses them and stops asking; `/receipt quick` uses
them to run the fastest possible flow.

Scaffold one:

```bash
npx -y github:camadkins/promptcite --init-config   # writes promptcite.config.json
```

Or just run `/receipt settings` inside your agent to set them
conversationally. Settings are local config — never hashed, never part of
a receipt, never sent anywhere.

## Course files (one per class)

Each class has its own AI rules, usually in the syllabus. Give PromptCite the
syllabus once, inside your agent:

```text
/receipt course add ~/Downloads/csce423-syllabus.pdf
```

It drafts a course file from what the syllabus actually says: each rule with
the syllabus's own words quoted under it, and a list of what the syllabus
leaves unclear. Nothing is saved until you say yes. It reads a local file only;
if your syllabus is a web page, download it first.

Course files live in `~/.promptcite/courses/<id>.json`, outside any repo.

```bash
promptcite course                      # list your course files
promptcite course show csce-423        # what the syllabus says, with quotes
promptcite course use csce-423         # this folder is CSCE 423 work
promptcite course clear                # unbind this folder
promptcite course check my-course.json # validate a hand-edited file (exit 1 if not usable)
```

With a folder bound, `/receipt` uses that class's rules without asking. In an
unbound folder, mention the course ("working on CSCE 423") and it asks once
to confirm. `/receipt course` shows the active course's rules and
`/receipt ask <question>` answers from them. An assignment's
`promptcite.policy.json` still wins over a course file, and a course file can't
turn recording on: `require_ledger`, `require_markers`, and
`require_attestation` stay assignment-only.

**AI levels.** If the syllabus gives a level per assignment ("homework is AIAS
Level 2, the final project is Level 3"), the course file keeps each level
with its quote. Before writing a receipt, `/receipt` checks what you logged
against the level and shows the rule if a use goes past it. It still writes
the receipt. You can run the same check yourself:

```bash
promptcite policy check draft edit                    # this folder's level
promptcite policy check draft --assignment final      # one assignment in the bound course
promptcite policy check --course engl-150             # just show the level
```

Instructors write an assignment's level with `promptcite policy init` (see
[docs/for-instructors.md](./docs/for-instructors.md)).

A course file is your reading of the syllabus, for your screen. It is never
written into a receipt, and the syllabus and your instructor stay the
authority. The one exception is yours to make: when a rule allows what you
did, `/receipt` can offer to open your disclosure with it, quoted, and shows
you the sentence first. Say no and it doesn't.

## Process timeline

If your work gets flagged or questioned, `promptcite timeline` puts this
folder's receipts and git commits in date order in one file you can hand
over:

```bash
promptcite timeline                       # writes promptcite-timeline.json and .md
promptcite timeline --since 2026-11-01    # only commits from this date on
promptcite timeline --with-ledger         # add your ledger notes, shown to you first
promptcite timeline verify promptcite-timeline.json
promptcite timeline verify promptcite-timeline.json --json
```

Each entry is hash-chained to the one before, so an edit shows. It's evidence
of process, not proof: it can't show the list is complete or when it was made.
Hand the head hash in with your work and a later copy can be checked against
it. The ledger never goes in unless you ask, and `/receipt` clears ledger
entries it has used, so run the timeline first if you want them. See ADR 0015.

## Manual install (no `curl | bash`)

If you'd rather see exactly what runs:

```bash
git clone https://github.com/camadkins/promptcite.git
cd promptcite
node bin/install.js --dry-run --all   # preview every command
node bin/install.js --list             # inspect the agent matrix
node bin/install.js --all              # install for everything detected
```

## Flags

| Flag | Effect |
|---|---|
| `--all` | Install for every detected agent. The full ride. |
| `--only <id>` | One agent only. |
| `--dry-run` | Print every command. Write nothing. |
| `--with-init` | Drop always-on rule files into the current repo (`.cursor/`, `.windsurf/`, `.clinerules/`, `.github/copilot-instructions.md`, `AGENTS.md`). |
| `--config-dir <path>` | Override Claude Code config dir. Default: `$CLAUDE_CONFIG_DIR` or `~/.claude`. |
| `--non-interactive` | Never prompt. Auto-default when stdin is not a TTY. |
| `--no-color` | Disable ANSI colors. |
| `--list` | Print the full agent matrix and exit. |
| `--json` | With `--list`, print the agents as a JSON array. |
| `--doctor` | Diagnose your install: per-agent detection, whether each rule file is present / stale, and whether `promptcite.config.json` / `promptcite.policy.json` exist. Writes nothing. |
| `--print-rule` / `--manual` | Print the `/receipt` rule to stdout (universal install for any agent not in the matrix). Writes nothing. |
| `--init-config` | Scaffold a starter `promptcite.config.json` in the current directory. |
| `--force` | Re-run even if already installed. |
| `--uninstall` | Remove everything. |
| `--version` / `-v` | Print version and exit. |
| `--help` / `-h` | Print this help and exit. |

### Turning it on and off

Recording is per folder and off until you say otherwise. Turn it on when you
start an assignment, off when it's handed in.

```bash
promptcite on          # record AI edits here, mark larger blocks @ai-unverified
promptcite on --no-attest   # record and mark, but nothing to clear
promptcite off         # stop recording here
promptcite status      # what's on in this folder
```

`off` writes `"enabled": false` into `promptcite.config.json`, which stops the
hook doing anything in this directory. It does not remove markers already in
your files or entries already in your ledger, because those are a record of
work you actually did.

**The switch beats an instructor's policy file, on purpose.** A policy sets the
expectation for an assignment; it cannot make your machine record against your
wishes. `promptcite status` tells you when the two disagree so you don't hand
something in having quietly turned it off.

### `promptcite-check`

Lists AI-written blocks you haven't verified yet and exits non-zero while any
remain, so it drops into a pre-submit script the same way a linter does.

```bash
npx -y -p github:camadkins/promptcite promptcite-check        # this directory
npx -y -p github:camadkins/promptcite promptcite-check src    # one subtree
```

Exit `0` nothing pending, `1` something is still unverified, `3` bad path.
(`--files` exits `0`, or `3` for a bad path.)
It needs the hook installed with `markers.attest` (or an instructor's
`require_attestation`) turned on, since it reads the markers the hook writes.
A clean run means no pending markers, which is not the same as no AI use.

`promptcite-check --files` lists every file with a PromptCite marker, with
the model and date from each one, for the receipt's file table. `/receipt`
runs it on code assignments and asks you what the AI did to each file. Add
`--json` for the raw list.

## Uninstall

```bash
curl -fsSL https://raw.githubusercontent.com/camadkins/promptcite/main/install.sh | bash -s -- --uninstall
```

Or, from a clone: `node bin/install.js --uninstall`.

Install also copies a few help pages to `~/.promptcite/help/`, matching the
version you installed, so your agent can answer "how do I..." and
troubleshooting questions offline. A full `--uninstall` removes them.

Removes the slash command from every agent the installer touched, the
shared rule file, and any `--with-init` artifacts in the current repo.

Removing one agent with `--only <id> --uninstall` keeps a block another
agent still reads (one project `AGENTS.md` block serves Codex, opencode, Amp,
Crush, Droid, and Jules). Add `--force` to remove it anyway. Folders left empty
are listed at the end with an `rmdir` line; they're yours to keep or delete.

## Privacy

PromptCite makes **no network calls** during receipt generation. The
installer invokes the agent CLIs you already have installed and (with
`--with-init`) writes to known config directories — nothing else leaves
your machine. There is no telemetry, no analytics, no install ID.
`promptcite timeline` reads your local `git log`, and it writes only into the
current folder.

See [`SECURITY.md`](./SECURITY.md) for the full threat model.
