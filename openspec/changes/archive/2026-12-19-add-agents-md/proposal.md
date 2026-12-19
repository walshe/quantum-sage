## Why

The repo's AI-assistant instructions live only in `CLAUDE.md`, so Codex, Cursor, Copilot and Gemini CLI get none of the project's rules, and even Claude misses context that sits in scattered places (20 unarchived OpenSpec changes, a 940-line mental-notes file, stale README sections). The repo is public, so this file also has to be safe to publish.

## What Changes

- Add `AGENTS.md` at the repo root as the single, tool-neutral context file. Sections: What this is · Where the decisions are · Commands · Conventions and gotchas · Git workflow · Privacy / do-not-commit rules.
- It points to the committed docs (PRD, ARCHITECTURE, mental notes, FAQ, RUNNING, evals README, `openspec/changes/*/design.md`) instead of copying them.
- Move everything in today's `CLAUDE.md` that applies to every tool (key-documents table, "after every code change" doc-update rules, distribution notes) into `AGENTS.md`, fixing the wrong analyst-guide path on the way.
- Replace `CLAUDE.md` with `@AGENTS.md`, plus a short Claude-only block for the `/opsx:*` slash commands.
- Flag the stale docs and notes found during the inventory in the PR description. They are fixed in follow-up changes, not here.
- No source code, config or runtime behaviour changes.

## Capabilities

### New Capabilities
- `ai-agent-context`: the rules for the repo's AI-assistant context file: where it lives, what it must contain, how tool-specific files defer to it, and what it must never contain because the repo is public.

### Modified Capabilities
<!-- none: openspec/specs/ is empty -->

## Impact

- New: `AGENTS.md`. Rewritten: `CLAUDE.md`.
- No code, dependencies, CI, Docker image or analyst-facing behaviour touched. CI and the image build are path-filtered to `trident/impl/nodejs/src/**` etc., so neither runs.
- Only `AGENTS.md` and `CLAUDE.md` are committed. This change folder stays uncommitted unless the owner asks for it.
