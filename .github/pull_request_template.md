<!-- Keep these short. Diffs speak for themselves. -->

## What changed

<!-- 1-3 lines describing the change. -->

## Why

<!-- Motivation. Bug ref, issue ref, or context. -->

## Testing

<!-- How you verified. "ran the unit tests, manual smoke on X" is fine. -->

## AI use

<!-- Preferred if you used AI: the tool and what you used it for, in one line. -->

## Breaking changes

<!-- "None" if none. Otherwise note the user-facing impact. -->

## Checklist

- [ ] Conventional commit subject (Release Please builds the changelog from it)
- [ ] `bun run typecheck` and `node --test tests/*.test.js` pass locally
- [ ] No `console.log` debugging left behind
