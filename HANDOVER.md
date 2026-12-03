# Credit Comeback: handover

_Last updated: 2026-12-03, by Claude Code, after the documentation pull request was merged._

## Current status

- **On `main`:** `fe235dd` (2026-12-01) — My Info, tap-only dispute flows, inquiry review, Letters tracker, offline.
- **Tests:** none exist. Smoke check passed (loads, 5 tabs, no JS errors).
- **Documentation system merged:** https://github.com/sajad96s/Credit-comeback/pull/1 was merged into `main` on 2026-12-03 with the owner's approval (merge commit `07c15e1`). All 10 documentation files are on `main`.
- **Tests on the merged `main`:** no automated tests exist; smoke check passed (page loads, 5 tabs, no JavaScript errors).
- **Open pull requests:** only the small follow-up that records this merge in the docs (if it is still open, it just needs the owner's approval). Branches `claude/loving-fermi-2r6kzc` (same as `main`) and `claude/sweet-bohr-s2tsf6` (merged, 1 behind) hold no extra work.

## What was done in the last session

Documentation only: the full handover set plus `AGENTS.md` / `CLAUDE.md`. No code changed.

## Working branch

`claude/dreamy-ride-9rpsan`. Its documentation was merged into `main` through https://github.com/sajad96s/Credit-comeback/pull/1. A new session should start from `main` on a new branch.

## Unfinished work

None known in code. Owner's next goals are **unverified**.

## Exact stopping point

The documentation system is merged into `main` (https://github.com/sajad96s/Credit-comeback/pull/1, merge commit `07c15e1`) and synchronised with GitHub. No code work is in progress. The repository is ready for any assistant (Claude Code, OpenAI Codex and others) to continue: read `AGENTS.md`, then this file.

## Next step

Ask the owner what they want next (and remind them to save a backup from Learn → Backup). Before changing the parser or letters, add tests for them.

## Decisions that must not be undone

Data stays on the phone; never store full SSNs or account numbers; letters only say what the user's answers support; keep the "isn't legal advice" disclaimer; single `index.html`; network-first service worker.
