---
name: SpecHatch
website: https://spechatch.dev/
repo: ctasca/spechatch
summary: >-
  Git-first Spec-Driven Development CLI, 11-tool MCP server, Architectural Decision Memory (`DEC-*`),
  and multi-IDE rules, skills & sandbox compiler with an optional team Incubator server.
coreApproach: >-
  Enforces the `specdriven.ai` lifecycle locally in Git using plain Markdown + YAML frontmatter
  (`specs/constitution.md`, BDD `GIVEN`/`WHEN`/`THEN` specs, `plan.md`, `tasks.md`, and standalone
  `DEC-*` ADRs) backed by deterministic pre-commit/CI drift gates, canonical command entrypoints,
  and a native Model Context Protocol (MCP) server.
workflow:
  - "`spechatch setup` — scan repository stack, configure IDEs, constitution, skills, and MCP"
  - "`/spechatch-context` — load `specs/constitution.md`, active specs, and active `DEC-*` architectural decisions"
  - "`spechatch new spec` / `spechatch clarify` / `spechatch inspect` — author BDD specs and resolve `[NEEDS CLARIFICATION]` blockers"
  - "Human Approval — explicit human checkpoint before implementation (`approved` / `done`)"
  - "`spechatch test run` & `spechatch verify --staged` (or `--diff <base>`) — attribute JUnit tests and catch roadmap, code, or scope drift"
  - "`spechatch roadmap sync` & `spechatch changelog` — regenerate `specs/ROADMAP.md` and Keep a Changelog `CHANGELOG.md`"
supportedTools:
  - Antigravity
  - Claude Code
  - Cursor
  - Codex
  - GitHub Copilot
  - Windsurf
  - Cline
  - RooCode
  - JetBrains IDEs
  - VS Code
  - Any MCP-compatible agent
  - Any skills-compatible agent
maturity: emerging
strengths:
  - "100% local-first in Git with zero LLM API keys required; works with any programming language"
  - "Native 11-tool MCP server (`full` and 5-tool `core` profiles) with strict schema token budgets"
  - "Architectural Decision Memory (`DEC-*`) with rejected alternatives auto-injected into fresh agent sessions"
  - "Multi-IDE rules, skills, and least-privilege sandbox policy compiler plus configurable canonical command entrypoints"
  - "Deterministic local BM25 search, SARIF 2.1.0 AI-rule prompt-injection/security audit, and opt-in living-spec drift & scope-creep checks"
  - "Heavily dogfooded end-to-end — its own repo carries 165+ shipped specs, ADRs, and a live `specs/ROADMAP.md`"
limitations:
  - "Requires Python 3.11+ (`pip`, `pipx`, or `uv`) to install the CLI"
  - "Strict governance mode adds upfront structure that can feel heavy for quick throwaway prototypes"
  - "Optional multi-developer coordination (atomic cross-branch IDs, soft TTL leases, human-only RBAC approvals, webhooks) requires running the FastAPI Incubator server"
added: 2026-12-20
lastReviewed: 2026-12-20
featured: false
---

SpecHatch (`spechatch`) pairs a zero-LLM local SDD CLI with a native 11-tool MCP server and a Universal Agent Compiler
so teams can author specifications, architectural decisions (`DEC-*`), canonical command entrypoints, and IDE sandbox
policies once in Git and keep AI coding agents aligned across branches and editors.

It is dogfooded end-to-end: the `ctasca/spechatch` repository itself tracks over 165 specs, epics, bugfixes, and
hotfixes under `specs/` with a continuously regenerated `specs/ROADMAP.md` and `CHANGELOG.md`. For distributed teams,
an optional stateless FastAPI Incubator server (SQLite, PostgreSQL/Neon, or MySQL/MariaDB) adds atomic cross-branch ID
allocation, soft TTL task leases, human-only checkpoint approvals (`actor_type=human`), JUnit regression attribution,
and signed webhooks.
