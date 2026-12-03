# Credit Comeback: handover

_Last updated: 2026-12-03, by Claude Code (documentation setup session)._

## Current status

- **On `main`:** `fe235dd` (2026-12-01) — My Info, tap-only dispute flows, inquiry review, Letters tracker, offline.
- **Tests:** none exist. Smoke check passed (loads, 5 tabs, no JS errors).
- **Open pull requests:** none. Branches `claude/loving-fermi-2r6kzc` (same as `main`) and `claude/sweet-bohr-s2tsf6` (merged, 1 behind) hold no extra work.

## What was done in the last session

Documentation only: the full handover set plus `AGENTS.md` / `CLAUDE.md`. No code changed.

## Working branch

`claude/dreamy-ride-9rpsan`, pushed. Not merged into `main` — waiting for the owner's approval.

## Unfinished work

None known in code. Owner's next goals are **unverified**.

## Exact stopping point

Documentation committed and pushed.

## Next step

Ask the owner what they want next (and remind them to save a backup from Learn → Backup). Before changing the parser or letters, add tests for them.

## Decisions that must not be undone

Data stays on the phone; never store full SSNs or account numbers; letters only say what the user's answers support; keep the "isn't legal advice" disclaimer; single `index.html`; network-first service worker.
