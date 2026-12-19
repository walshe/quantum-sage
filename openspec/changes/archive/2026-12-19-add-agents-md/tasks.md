## 1. Confirm inputs with the owner

- [x] 1.1 Get the owner's answers to the design.md open questions (commit this change folder? include the parked Phase 3 idea?)

## 2. Write AGENTS.md

- [x] 2.1 "What this is": one paragraph, the stack, the module map of `trident/impl/nodejs/src/*`, and the phase (2, auto-execution), linking ARCHITECTURE/PRD
- [x] 2.2 "Where the decisions are": key-docs table (moved from CLAUDE.md, analyst-guide path fixed), OpenSpec usage, how to find in-progress changes (`openspec list`), the two changes with open tasks, and the source-of-truth order (code → change design.md → ARCHITECTURE/PRD → README)
- [x] 2.3 "Commands": run from `trident/impl/nodejs/`, each labelled free / slow / paid / needs credentials / places orders / destructive
- [x] 2.4 "Conventions and gotchas": the invariants and the doc-update checklist (moved from CLAUDE.md, plus "update AGENTS.md when linked files move"), and the open `ranges.*` TODO
- [x] 2.5 "Git workflow": branch prefixes, conventional commits, PRs merged with merge commits, PR-Agent review, CI and image-publish triggers
- [x] 2.6 "Privacy / do-not-commit": public repo, `.env`, `.claude/settings.local.json`, `logs/`, `setups/`, `screenshots/`, account IDs, the analyst's identity

## 3. Rewrite CLAUDE.md

- [x] 3.1 Replace CLAUDE.md with `@AGENTS.md` plus a short Claude-only block for the `/opsx:*` commands

## 4. Verify and commit

- [x] 4.1 Check that every path in AGENTS.md exists (script it)
- [x] 4.2 Privacy grep on AGENTS.md/CLAUDE.md for keys, emails, full names and account IDs
- [x] 4.3 Show the owner the notes inventory, the conflicts and what was left out for privacy, and get an OK
- [x] 4.4 Commit only AGENTS.md and CLAUDE.md on `docs/agents-md`. Stop before pushing or opening a PR
