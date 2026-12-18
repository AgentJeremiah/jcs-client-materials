# Claude Code entry point

Read this first, every session.

## Plan before code (owner rule, 2026-12-18)

Claude owns the design plan. Before writing any code in this repository, write the plan:

1. Goal and finish line (what "done" looks like).
2. Files and systems affected.
3. Tests that prove it works.
4. Rollback (how to undo it).

Put the plan in the pull request description. Any change touching more than one file or adding a feature needs a plan. Larger builds (new features, database or security changes) go to Jeremiah, or to ChatGPT for review, before coding starts. A one-line fix can skip the plan but is still named in the PR. Work started with another AI routes back to Claude for the plan before code is written.

## Governance

This repository follows the StratForge ICM method. The full rules live in the StratForge repository: `CLAUDE.md`, `AGENTS.md` and `Docs/Frameworks/AI_HANDOFF_FRAMEWORK.md` (decision DEC-SF015-037). Where this file and those records differ, the StratForge records win.

- Jeremiah approves every merge, deploy, spend, credential or public change.
- Never commit secrets or `.env` files.
- Use client aliases only; never real client details.
