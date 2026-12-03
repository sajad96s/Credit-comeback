# AGENTS.md — Credit Comeback

Permanent instructions for any AI coding assistant (Claude Code, OpenAI Codex, Cursor, Copilot and others) working in this repository. `CLAUDE.md` holds the same workflow for Claude Code.

## Permanent documentation and handover workflow (applies to every AI coding assistant)

The owner switches between Claude Code, OpenAI Codex and other AI coding assistants. A session can end at any moment, for example when a usage limit is reached, so the repository itself must always hold enough context for the next assistant to carry on with no access to earlier conversations.

### Read before you change anything

1. `HANDOVER.md`: current status, the exact stopping point and the next step. **Start here.**
2. `PROJECT_OVERVIEW.md`: what the app is for and what the owner wants it to become.
3. `ARCHITECTURE.md` and `DESIGN_GUIDELINES.md`: decisions that must be preserved.
4. `TASKS.md` and `KNOWN_ISSUES.md`: open work and open bugs.
5. `SETUP.md`: how to run, test and deploy.
6. `DEVELOPMENT_LOG.md`: history, for when you need the reason behind something.

Do not rebuild, restyle or rewrite working functionality unless the owner asks for it. Extend what exists.

### The documentation set (keep every file current)

| File | What it holds |
|---|---|
| `PROJECT_OVERVIEW.md` | Purpose, features, requirements, overall vision |
| `HANDOVER.md` | Current status, unfinished work, exact stopping point, next steps |
| `DEVELOPMENT_LOG.md` | Dated history of changes, newest first |
| `ARCHITECTURE.md` | Stack, folder structure, data structure, APIs, technical decisions |
| `DESIGN_GUIDELINES.md` | Branding, colours, fonts, UI rules, layouts, design decisions |
| `TASKS.md` | Completed, in-progress and pending tasks, by priority |
| `KNOWN_ISSUES.md` | Bugs, errors, attempted fixes, outstanding fixes |
| `SETUP.md` | Install, configure, run, test, deploy |
| `AGENTS.md` / `CLAUDE.md` | Permanent instructions for AI assistants (this workflow) |

### Update the docs continuously, during the session

Do not wait for the owner to ask for a handover. After every significant checkpoint (a feature step done, a bug fixed, a decision made, tests run), and before any risky or long step:

- Add a dated entry to `DEVELOPMENT_LOG.md`: what changed, and which files were created, modified or removed.
- Record new instructions or requirements from the owner in `PROJECT_OVERVIEW.md` (requirements) or `DESIGN_GUIDELINES.md` (look and feel), in the owner's words where it matters.
- Update `HANDOVER.md`: current status, what is half-done, the exact stopping point (file and function where relevant) and **the single next step**.
- Move items in `TASKS.md`; add or close entries in `KNOWN_ISSUES.md`, including what was tried.
- Record test results and verification status: what was run, the pass/fail counts, and what could not be verified.
- Update `ARCHITECTURE.md`, `DESIGN_GUIDELINES.md` and `SETUP.md` whenever what they describe changes.

Never invent information. If something cannot be verified from the code, git history or the owner, write it down as **Unverified** and say what would confirm it.

### Git and GitHub rules

- Commit in small steps with descriptive messages, and commit the documentation updates with the code they describe.
- Push safe checkpoints to the session's authorised working branch (never `main` directly unless the owner says so).
- Never force-push, rewrite shared history, or overwrite changes you did not make. If a push is rejected, fetch and merge; do not discard remote work.
- Never merge incomplete or untested work into `main` without the owner's approval.
- Never commit passwords, API keys, access tokens, private keys, service-account files or other secrets. (Public web config that is meant to ship in the page, such as a Firebase web `apiKey` or a VAPID **public** key, is not a secret; anything private goes in GitHub Actions secrets.)
- At the end of a session, or if anything could not be committed or pushed, say so plainly in `HANDOVER.md` and to the owner.

### New repositories

Every new application starts with this full documentation set and this workflow in its `AGENTS.md` and `CLAUDE.md`.

## Project-specific rules: Credit Comeback

- **The app is one file, `index.html`** (plus `sw.js`). No framework or build step.
- **Data stays on the phone** (`localStorage['creditComeback.v1']`). Do not add servers or accounts unless the owner asks.
- **Privacy is a hard rule:** never store a full SSN, card number or account number. Keep the last-4 masking.
- **Letters must only state what the user's answers support,** and the "isn't legal advice" disclaimer must stay. Do not change legal wording (FCRA section references, letter bodies) without the owner's approval.
- **Keep old saved data loading:** extend `DEF` and normalise on load rather than renaming fields. Bump `PARSER_V` when the report parser changes.
- **Bump `CACHE` in `sw.js`** when cached assets change.
- **Keep the look:** light/dark tokens in `:root`, green primary. See `DESIGN_GUIDELINES.md`.
- **No automated tests exist yet.** Add Playwright tests (`node --test`) for what you change, and smoke-check that the page loads with no JavaScript errors.
