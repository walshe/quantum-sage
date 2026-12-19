## Context

**Repo state (inventory taken 2026-12-18 from `origin/main` @ 0c80353):**

- The repo is **public** (`walshe/quantum-sage`). Everything in `AGENTS.md` is world-readable.
- The only AI context file is `CLAUDE.md`, which holds a key-documents table, the "after every code change" doc-update rules, and Docker distribution notes. There is no `AGENTS.md`, `GEMINI.md`, `.cursorrules`, `.cursor/rules/` or `.github/copilot-instructions.md`.
- Claude-only tooling is committed under `.claude/commands/opsx/` and `.claude/skills/openspec-*`.
- OpenSpec: `openspec/config.yaml` is the untouched template, with no `context:` and no `rules:`, so there are no authoring rules. `openspec/specs/` and `openspec/changes/archive/` don't exist. All 20 changes sit in `openspec/changes/`. 18 have every task ticked. Two still have open tasks: `add-pr-agent` (3/5: add the `DEEPSEEK_API_KEY` secret and confirm a review) and `ai-observability-safety` (28/29: verify `AI_SESSION_METRICS` in Grafana). Their `design.md` files are the decision record.
- Committed notes: `trident/impl/nodejs/developer-mental-notes.md` (the main decision and gotcha log), `FAQ.md`, `HETZNER.md`, `RUNNING.md`, `trident/impl/java/IMPLEMENTATION_PLAN.md` (Java-port blueprint) and `trident/docs/research/api-research.md` (broker API research).
- Untracked or ignored: no personal notes files. The ignored files are `.env` (live cTrader and AI keys), `.idea/`, `logs/` (runtime log and engine snapshot), timestamped `acceptance-results/` and `node_modules/`.
- Code comments: 7 `TODO`s that all say the same thing (remove `ranges.*` from the schema, validator, prompt and UI once the analyst confirms they duplicate `levels.*`), and 1 `NOTE` (confirm cTrader volume units on the first real run). No `DECISION`, `WHY:`, `HACK` or `FIXME`.

## Goals / Non-Goals

**Goals:**
- One tool-neutral file (`AGENTS.md`) that any assistant reads first, short enough to read in full every session.
- `CLAUDE.md` defers to it, so the two can't drift apart.
- Point to the committed docs instead of copying them. Copy in only what isn't in any clone.
- Safe for a public repo.

**Non-Goals:**
- Fixing the stale docs found in the inventory (listed under Risks). Each is its own follow-up.
- Archiving the 18 completed OpenSpec changes or filling in `openspec/config.yaml`.
- Adding Cursor, Copilot or Gemini specific files. Those tools read `AGENTS.md` natively or can be pointed at it later.

## Decisions

1. **`AGENTS.md` at the repo root is the source of truth.** Codex, Cursor, Copilot and Gemini CLI all read `AGENTS.md`, and Claude Code reads it through `@AGENTS.md` in `CLAUDE.md`. *Alternative:* keep `CLAUDE.md` as the master and symlink. Rejected because symlinks break on Windows checkouts and in some tools.
2. **`CLAUDE.md` becomes `@AGENTS.md` plus a short Claude-only block.** The only Claude-specific content is the `/opsx:propose|apply|explore|archive` slash commands under `.claude/`. Everything else in today's `CLAUDE.md` applies to every tool and moves.
3. **The doc-update checklist moves into `AGENTS.md` mostly as written, with the analyst-guide path fixed.** The current file gives two paths: the table says `trident/docs/…`, which is correct, and step 6 says `trident/impl/nodejs/…`, which doesn't exist.
4. **Point, don't copy.** The architecture, engine states, env vars and AI provider choice already live in ARCHITECTURE, PRD, the mental notes and `.env.example`. `AGENTS.md` names the file and gives at most one line of why.
5. **Name the analyst only by the role.** Committed docs already use the initials "FB". `AGENTS.md` says "the analyst (called FB in the docs)" so agents can follow the docs, and gives no full name, email or contact.
6. **Commands are marked by cost and risk.** Each one is tagged free, paid (`eval`), slow (`acceptance`), needs credentials (`auth:ctrader`, `list:symbols`), places real orders (`smoke:order`) or destructive (`dev:fresh` deletes the engine snapshot, log and setups).

## Risks / Trade-offs

- [`AGENTS.md` points at docs that are partly stale] → List the conflicts in the PR description, and in `AGENTS.md` say: when docs disagree, trust code, then `openspec/changes/*/design.md`, then ARCHITECTURE/PRD, then the README. Conflicts found:
  - `trident/impl/nodejs/README.md`: the tech stack says LangChain + OpenAI `gpt-4o` is the vision model, and the prerequisites say an OpenAI key is needed. In the code the default is the Anthropic SDK directly (`TRIDENT_AI_PROVIDER=anthropic`), with OpenRouter and OpenAI as options.
  - `trident/impl/nodejs/README.md` "Live mode": uses a `signals/` dir, `qs_signal_*.yaml` and says "no real price feed wired in". In the code it's `./setups` (`config.yaml` `signal.watch_dir`) and `qs_setup_*.yaml`, and the cTrader feed is wired in. The sample file is `qs_setup_2026-04-02_1006.yaml`. `.gitignore` still lists a `signals/` dir.
  - `developer-mental-notes.md`: the happy-path diagram still says "check invalidation, check expiry", but the same file records their removal on 2026-05-28. `CTraderSession` calls `CTraderTrader` "future", but it exists. It says Vitest needs "no config file", but `vitest.config.ts` exists (coverage settings only; the test glob claim still holds).
  - Env vars used in `src/index.ts` (`CTRADER_ACCOUNT_BALANCE`, `MOCK_BROKER`, `TRIDENT_FUN_MODE`) aren't in `.env.example` or the README env table.
  - `scripts/smoke-order.ts`: the header says "1 lot = 100 units", but the default `SMOKE_VOLUME` is 1000 and the default symbol is `GBPJPY`. It trades whichever account the `.env` points at, and that's the live server if `CTRADER_WS_URL` is unset.
  - Repo visibility: the repo is public, but `RUNNING.md` says the image is "hosted privately" and commit 43654db speaks of a "private repo". The GHCR package's own visibility is separate and wasn't checked.
  - `CLAUDE.md` analyst-guide path (Decision 3).
- [Pointers rot when files move] → The doc-update checklist in `AGENTS.md` includes "update `AGENTS.md` if you move a file it links to".
- [Public repo leaks] → Privacy section: never commit `.env`, tokens, account IDs, the analyst's identity, broker statements or screenshots with account numbers.

## Migration Plan

Docs only. Commit `AGENTS.md` and `CLAUDE.md` on `docs/agents-md`, then open a PR to `main` (after the owner approves). Rollback is reverting one commit. Nothing is deployed, and the CI and image workflows are path-filtered away from root `.md` files.

## Open Questions

- Should this change folder (`openspec/changes/add-agents-md/`) be committed? Other changes have been. The owner asked for only the two files.
- Archive the 18 completed changes and seed `openspec/specs/`? That would make "current behaviour" readable from specs rather than from change history.
- Fill in `openspec/config.yaml` `context:` and `rules:` so OpenSpec artifacts get project context?
- Out-of-repo assistant memory has one item not in any committed doc: a parked Phase 3 idea, evaluated 2026-10-20 and skipped, of an advisory bias-suggestion model. Include it under planned work, or leave it out?
