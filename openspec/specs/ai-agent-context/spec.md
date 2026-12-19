# ai-agent-context Specification

## Purpose
TBD - created by archiving change add-agents-md. Update Purpose after archive.
## Requirements
### Requirement: Single tool-neutral context file
The repository SHALL have an `AGENTS.md` at its root as the one source of AI-assistant instructions, with these sections: What this is, Where the decisions are, Commands, Conventions and gotchas, Git workflow, Privacy / do-not-commit rules.

#### Scenario: Any assistant opens the repo
- **WHEN** Codex, Cursor, Copilot, Gemini CLI or Claude Code starts in the repo
- **THEN** it can read `AGENTS.md` at the root and find all six sections

### Requirement: Tool-specific files defer to AGENTS.md
`CLAUDE.md` SHALL import `AGENTS.md` (`@AGENTS.md`) and SHALL contain nothing beyond that import except notes that only apply to Claude Code.

#### Scenario: Shared rule changes
- **WHEN** a rule that applies to every assistant is added or changed
- **THEN** it is edited in `AGENTS.md` only, and `CLAUDE.md` needs no edit

### Requirement: Point to committed docs instead of copying
`AGENTS.md` SHALL link to committed files by repo-relative path rather than reproduce their content. It SHALL copy in only facts that exist in no committed file.

#### Scenario: Architecture detail is needed
- **WHEN** an agent needs engine states, env vars or provider choice
- **THEN** `AGENTS.md` names the committed file that holds it

### Requirement: Commands are labelled by cost and risk
Every command listed in `AGENTS.md` SHALL state its working directory. Commands that are paid, slow, need credentials, place broker orders or delete local state SHALL be labelled as such, with what they need.

#### Scenario: Agent wants to verify a change
- **WHEN** an agent picks a command to run after a change
- **THEN** it can tell that `npm test` is free and offline, and that `npm run eval` makes paid LLM calls

### Requirement: Public-safe content
Because the repository is public, `AGENTS.md` and `CLAUDE.md` MUST NOT contain secrets, tokens, account IDs, personal email addresses, or anyone's full name or contact details beyond what committed docs already publish.

#### Scenario: Privacy check before commit
- **WHEN** `AGENTS.md` is about to be committed
- **THEN** a search of it for key patterns, emails and personal names finds nothing new

