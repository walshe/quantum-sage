# AGENTS.md — Quantum Sage / Trident

Instructions for any AI coding assistant working in this repo (Claude Code, Codex, Cursor,
Copilot, Gemini CLI). Codex, Cursor and Copilot read this file directly. `CLAUDE.md` and `GEMINI.md`
import it with `@AGENTS.md`. Edit rules here, not there.

**This repository is public.** Everything you commit, including this file, is world-readable.

## What this is

Quantum Sage is an umbrella for trading strategies. **Trident** is the first one: an
intraday mean-reversion engine for S&P 500 instruments (ES futures / US500 CFD). Each day a human
analyst (called "FB" in the docs) submits a setup: levels, VWAP, DVS and bias. The engine then
watches live cTrader prices, scales into up to three entries, and manages the stop, breakeven and
exits. It runs in **Phase 2**: optional auto-execution through the cTrader Open API, gated by
`execution.auto_execute` in `config.yaml`. Phase 3, where an automated pipeline replaces the
analyst, is future work.

- Stack: Node.js ≥ 20, TypeScript (ESM), Express 5 + `ws`, Winston, Vitest, promptfoo. A
  vanilla-JS dashboard with no build step (`src/web/public/`, EN/IT strings in `i18n.js`).
  Distributed as a Docker image (`ghcr.io/walshe/trident:latest`). The analyst runs it with only
  `docker-compose.yml`, `.env` and `config.yaml`, no source checkout (see `RUNNING.md`).
- The only implementation is `trident/impl/nodejs/`. `trident/impl/java/` holds a port plan, not code.
- Full picture: [`trident/docs/ARCHITECTURE.md`](trident/docs/ARCHITECTURE.md) (components,
  phases, invariants) and [`trident/docs/PRD.md`](trident/docs/PRD.md) (behaviour, data contracts,
  level mappings, state transitions).

Source map (`trident/impl/nodejs/src/`):

| Path | Covers |
|---|---|
| `index.ts` | Wiring only, no business logic: config, notifiers, engine, web server, feeds, executor, observability |
| `strategy/` | `TridentEngine` state machine (`idle → watching → in_trade → closed`, plus `blocked`), pure `calculator.ts`, snapshot `persistence.ts` |
| `signal/` | Setup YAML types, loader/watcher, and `validator.ts`, **the only trust boundary** |
| `price-feed/` | `PriceFeed` interface, `CTraderSession` (WebSocket + auth), `CTraderPriceFeed`, `MockPriceFeed` |
| `trader/` | `CTraderOrderExecutor` (Phase 2 orders), `CTraderTrader` (balance poll), `MockBrokerSession`, volume sizing |
| `notifier/` | `Notifier` interface, `MultiNotifier` fan-out, console, logger and WebSocket notifiers |
| `ai/` | Optional screenshot → setup pre-fill: providers (Anthropic default, OpenRouter, OpenAI), LangGraph pipeline, guardrail, output validator, LLM logger |
| `observability/` | Optional metrics backends (Noop / Prometheus / OTel) |
| `web/` | Express API, `/events` WebSocket, dashboard static files |
| `config/` | `config.yaml` types and loader |

Elsewhere in `trident/impl/nodejs/`: `tests/` (mirrors `src/`), `evals/` (promptfoo golden
dataset), `acceptance-tests/` (Playwright full-stack scenarios), `scripts/` (cTrader utilities),
`docker/` (Grafana, Loki, Prometheus, Promtail provisioning).

## Where the decisions are

| Document | Path |
|---|---|
| Architecture | [`trident/docs/ARCHITECTURE.md`](trident/docs/ARCHITECTURE.md) |
| PRD | [`trident/docs/PRD.md`](trident/docs/PRD.md) |
| Developer mental notes: **read before writing code** | [`trident/impl/nodejs/developer-mental-notes.md`](trident/impl/nodejs/developer-mental-notes.md) |
| Developer README | [`trident/impl/nodejs/README.md`](trident/impl/nodejs/README.md) |
| Analyst guide (Phase 1) | [`trident/docs/PHASE_1_ANALYST_GUIDE.md`](trident/docs/PHASE_1_ANALYST_GUIDE.md) |
| FAQ | [`trident/impl/nodejs/FAQ.md`](trident/impl/nodejs/FAQ.md) |
| Operator guide (Docker) | [`trident/impl/nodejs/RUNNING.md`](trident/impl/nodejs/RUNNING.md) |
| VPS deployment | [`trident/impl/nodejs/HETZNER.md`](trident/impl/nodejs/HETZNER.md) |
| Eval suite | [`trident/impl/nodejs/evals/README.md`](trident/impl/nodejs/evals/README.md) |
| Broker API research | [`trident/docs/research/api-research.md`](trident/docs/research/api-research.md) |
| Java port plan | [`trident/impl/java/IMPLEMENTATION_PLAN.md`](trident/impl/java/IMPLEMENTATION_PLAN.md) |

**OpenSpec** (`openspec` CLI, schema `spec-driven`) manages changes. Each change in
`openspec/changes/<name>/` has `proposal.md` (why), `design.md` (decisions and rejected
alternatives), `specs/` and `tasks.md`. The `design.md` files are the decision log. Read the
relevant one before changing a feature it covers. Flow: propose → apply → archive.

- `openspec list` shows changes and task progress. To resume a change, open its `tasks.md` and
  pick up at the first `- [ ]`.
- `openspec/specs/` holds the current spec for each capability. Finished changes live in
  `openspec/changes/archive/<date>-<name>/`. Archive a change once it ships (`openspec archive <name>`).
- Some behaviour predates OpenSpec and has no baseline spec: AI signal extraction, AI DVS extraction
  and the DVS gate. Their changes were archived without merging the delta, so the archived folders
  (`fix-ai-extraction-dvs-prior`, `opening-bell-dvs-unblock`) are the only record.
- `openspec/config.yaml` points artifact authors at this file, keeps secrets and personal details out
  of artifacts, and makes every `tasks.md` end with a test task and a Docs task that applies the
  checklist below.
- The `/opsx:*` slash commands are generated per tool. Only Claude Code's (`.claude/commands/opsx/`,
  `.claude/skills/openspec-*`) are committed. For another tool, run `openspec init --tools <tool>`
  (e.g. `codex`, `cursor`, `gemini`, `github-copilot`) from the repo root. It leaves
  `config.yaml` alone, and the folders it creates are gitignored.
- Changes with open tasks: `add-pr-agent` (repo secret + test PR) and `ai-observability-safety`
  (verify `AI_SESSION_METRICS` in Grafana).

**When sources disagree**, trust in this order: code → the change's `design.md` →
ARCHITECTURE/PRD → mental notes → READMEs. Some README sections are known to be stale; for
example, the developer README describes the old OpenAI-only AI stack and a `signals/` directory.

**Open question in the code:** the `TODO`s across validator, types, prompt and UI are all one
item. `ranges.*` will be removed once the analyst confirms it duplicates `levels.*`. Don't
remove it before then.

## Commands

Run from `trident/impl/nodejs/`. There is no linter. `npm run build` (`tsc`) is the type check.

| Command | What it does | Cost / risk |
|---|---|---|
| `npm install` | Install deps | free |
| `npm run build` | Type-check and compile to `dist/` | free (CI runs it) |
| `npm test` | Vitest, full suite | free, offline, no `.env` needed. **Must be green before any task is done** (CI runs it) |
| `npm run test:watch` / `npm run test:coverage` | Watch mode / v8 coverage | free |
| `npx tsx src/index.ts --mock` | Scripted demo with a mock feed, no web server | free |
| `npm run dev` | Engine + dashboard on `:3000` | needs cTrader creds in `.env` for live prices; runs without them |
| `npm run dev:fresh` | Same, after deleting local state | **destructive**: deletes `logs/engine-state.json`, `logs/trident.log` and every `setups/qs_setup_*.yaml` |
| `npm run simulate` | Drives a full trade through a running engine | needs `npm run dev` already up; dev-only endpoints |
| `npm run acceptance` | Full-stack Playwright scenarios with mock broker (`MOCK_BROKER=true`) | **slow** (minutes); one-time `npx playwright install chromium`; not in CI |
| `npm run eval` | promptfoo golden-dataset extraction eval | **paid**: real LLM calls; needs `TRIDENT_AI_PROVIDER` + that provider's key; not in CI |
| `npm run auth:ctrader` | OAuth flow, writes tokens to `.env` | needs cTrader app creds |
| `npm run list:symbols` | List broker symbols | needs cTrader creds |
| `npm run smoke:order` | Places and closes a real market order | **places a broker order** on whatever account `.env` points at (live server if `CTRADER_WS_URL` is unset). Never run without the owner's say-so |
| `docker compose up -d` | Run the app (the dev override builds locally) | needs Docker; add `--profile observability` for Prometheus/Grafana/Loki |

Copy `.env.example` to `.env` for local config. Never print or commit its values.

## Conventions and gotchas

Invariants (see ARCHITECTURE "Key design invariants" and the mental notes):
- The engine imports only interfaces, never a concrete feed, notifier or metrics backend. Wire concrete classes in `index.ts`.
- `signal/validator.ts` is the only trust boundary. Setups from the dashboard and from dropped files both go through it.
- `strategy/calculator.ts` stays pure. New engine state that must survive a restart goes into `persistence.ts` too.
- AI is optional and never authoritative. The analyst reviews every pre-fill, and the validator gates it.
- One engine process per broker account: concurrent processes race on token refresh and duplicate signals.
- Schema field names (`max_buy_1/2`, `max_sell_1/2`) are kept for YAML compatibility. In UI and docs use BUY/SELL INNER/OUTER (mapping in the PRD and mental notes).
- Tests mirror `src/` under `tests/<module>/`. No real API calls in unit tests.
- `src/web/public/` isn't compiled by `tsc`. The Dockerfile copies it explicitly.
- Deleting setup files does not reset the engine. Use the UI's Reset button (`POST /engine/reset`).
- Adding a model or provider: add its ID to `COST_RATES` in `src/ai/llmLogger.ts`.

After every code change:
1. Run `npm test` and fix failures before reporting the work done.
2. Update the docs only where the change is genuinely relevant. Don't pad them.
   - **Developer README:** dependency added or removed, new npm script, env var change, or a new capability in the tech stack.
   - **ARCHITECTURE:** a major component added or removed, a new integration point, a data-flow change, or a phase change.
   - **PRD:** a change to system behaviour, data contracts, level mappings or engine state transitions.
   - **Mental notes:** something non-obvious, such as an invariant, a workaround or a hidden constraint.
   - **Analyst guide** (`trident/docs/PHASE_1_ANALYST_GUIDE.md`): anything the analyst sees or does, such as form fields, tooltips, workflow or submission.
   - **FAQ:** a question likely to recur, or an existing answer the change invalidates.
   - **This file:** a moved or renamed file it links to, or a changed command, env var, convention, workflow or rule.

## Git workflow

- Branch from `main`: `feature/<name>`, `fix/<name>`, `poc/<name>`, `docs/<name>`. One OpenSpec change usually maps to one branch.
- Use conventional commit subjects (`feat:`, `fix:`, `docs:`, `refactor:`, `chore:`), short and imperative.
- Open a PR into `main`; PRs are merged with merge commits. PR-Agent posts an automated review (`.github/workflows/pr-agent.yml`, config in `.pr_agent.toml`).
- CI (`ci.yml`) runs build + test on pushes and PRs that touch `trident/impl/nodejs/src`, `tests` or package files.
- Pushing to `main` with source changes publishes the Docker image the analyst pulls (`docker-publish.yml`). Merging to `main` ships to them.

## Privacy / do-not-commit

- Never commit `.env` (cTrader tokens and AI keys, rewritten in place on token refresh), `.claude/settings.local.json`, or anything under `logs/`, `setups/`, `screenshots/` or timestamped `acceptance-results/`. These are gitignored; keep it that way.
- Never put API keys, tokens, broker account IDs, balances from real accounts, or screenshots showing account numbers in code, docs, test fixtures, commit messages or PR text.
- Refer to the analyst by role (or "FB", as the docs do). Don't add anyone's full name, email or contact details.
