# Jad Madi - Founder & toolsmith

[![jadmadi's GitHub badges](https://gitshine.com/badges/jadmadi)](https://gitshine.com/stats/jadmadi#badges)

Salam there 👋 I'm Jad. I build tools for Arabic AI fluency benchmarking
([Mahak مِحَكّ](https://mahak.waqf.dev)) and multi-agent governance & memory
([Sila صِلَة](https://jadmadi.net/contact/), private preview).

I work in Go, TypeScript, and SQLite: local-first, fast, and read-only by
default. Find me at [jadmadi.net](https://jadmadi.net) and
[x.com/jadmadi](https://x.com/jadmadi).

I look for thermal design partners, WaqfTech editor maintainers, and Arabic
eval annotators for Mahak.

## Featured AI devtools and MCP infrastructure

- [thermal](https://github.com/jadmadi/thermal) (`Go`, `SQLite`, `TUI`, `Web`): GitHub-style
  contribution heatmap, multi-agent streak tracker, 9-box FinOps dashboard, workload replay simulator,
  and verifiable work receipts for 14+ AI coding agents (Devin, OpenCode, MiMoCode, Codex, Claude Code,
  Antigravity/Agy, command-code, codewhale, Droid, DeepSeek, Grok CLI, Muse, Nous Hermes, ZCode).
  Includes cross-agent disjoint token accounting, token yield, reasoning effort telemetry, and embedded
  local web dashboard. Install via `curl -fsSL https://jadmadi.net/thermal/install.sh | sh`.
  Essay: [My MCP Stack: How I Run My Own Agent Tools](https://jadmadi.net/posts/my-mcp-stack/).
- [sila](https://jadmadi.net/contact/) (`Go`, `SQLite`, `MCP`, private preview): local-first
  continuity, alignment, and governance substrate for autonomous AI coding agents:
  - **58-Tool MCP Server**: equips agents across Claude Code, Cursor, Windsurf, OpenCode,
    Codex, and Antigravity with unified cross-harness memory, goal leasing, and runtime orchestration.
  - **Multi-Harness Ingestion**: non-destructive, read-only loaders (`mode=ro`) that
    ingest session transcripts across 10+ AI CLI tools in milliseconds into pure-Go SQLite
    (`modernc.org/sqlite`, FTS5) with zero telemetry.
  - **Project Skill Governor**: defeats the silent 50-skill cutoff and prompt truncation defects,
    diagnoses LCS visual collisions, and dynamically serves skills on demand via MCP.
  - **Universal Multi-Toolchain Clean (`sila clean`)**: safe disk hygiene and bloat reclamation across
    9 developer ecosystems (Go, Rust/Cargo, pnpm, aube, npm, uv/pip, bun, zig, mise).
  - **Roadmap Goals & Stage-Gates**: coordinates epistemic goal leasing, focus binding,
    multi-agent proposal comparison, and automated preflight verification (`sila goals`, `sila report`).
  - **Pre-Commit Discipline Gates (`sila gate`)**: local verification hooks enforcing test passes,
    formatting, changelog updates, and architectural scar-tissue scanning before commits.
  - **Deterministic Rule Compiler**: compiles single-source hub-and-spoke `AGENTS.md` rules
    into harness-native instructions (`CLAUDE.md`, `.cursorrules`, system prompts) and maps repository topologies.
  - **Mission Control Cockpit**: live 9-box interactive TUI cockpit (`sila watch`), telemetry
    snapshots (`sila stats`), morning standup briefings, and cross-session distillation.
  - **Data Sovereignty Covenant (`sila doctor --covenant`)**: guaranteed 100% local custody,
    open relational FTS5 export, and pre-egress secret scrubbing.
  - Install via `curl -fsSL https://sila.jadmadi.net/sila/install.sh | sh` (Linux & macOS) or `irm https://sila.jadmadi.net/sila/install.ps1 | iex` (Windows).
- [surge](https://github.com/jadmadi/surge) (`Go`, `CLI`): lightning-fast,
  concurrent HTTP load testing tool in Go — tail latency percentiles (p50/p90/p95/p99),
  real-user traffic presets (baseline, realistic, capacity, spike), automated health verdicts,
  and JSON output for CI/CD performance regression gates.
- [skills](https://github.com/jadmadi/skills) (`Agent skills`, `Markdown`): curated
  agent skills for Claude Code, Cursor, Windsurf, Codex, Devin, and Antigravity —
  ADOO structured problem-solving, backend pre-flight check, codebase-artifact HTML
  docs, and Cloudflare Workers CPU/D1 audits. Available via `npx skills add jadmadi/skills`
  and on [skills.sh](https://skills.sh/jadmadi/skills).
- [skill-cabinet-go](https://github.com/jadmadi/skill-cabinet-go)
  (`Go`, `UPX`): single-binary companion to
  [subsy/skill-cabinet](https://github.com/subsy/skill-cabinet). Scans agent
  skill drawers (`.agents`, `.claude`, `.codex`, `.cursor`), serves a local web
  desk, and provides a scriptable CLI (`ls`, `show`, `audit`, `delete`,
  `dedupe`, `snapshot`/`diff`). Byte-identical parity with Node, 3.5 MB
  UPX-packed, self-updating.
- [open-streak](https://github.com/jadmadi/open-streak) (`TypeScript`, `CLI`):
  GitHub-style terminal activity heatmap and streak tracker for OpenCode.
- [mimo-streak](https://github.com/jadmadi/mimo-streak) (`TypeScript`, `CLI`):
  terminal activity heatmap, model breakdown, and cost tracking for MiMoCode.
- [agentmeter](https://github.com/jadmadi/agentmeter) (`Go`, `CLI`, `Web`):
  local-first analytics and cross-tool comparison for Command Code, OpenCode,
  Muse, and DeepSeek Harness (dsh). Project page:
  [jadmadi.net/project/agentmeter](https://jadmadi.net/project/agentmeter).

## OpenCode plugins and themes

The [opencode-plugins](https://github.com/jadmadi/opencode-plugins) fleet
standardizes plugins on CalVer (`v2026.9.0`), `builtUnder` provenance tracking,
and OpenCode 2.0.16 compatibility:

- [opencode-sila-prime](https://github.com/jadmadi/opencode-sila-prime): primes
  each session from the Sila knowledge store.
- [opencode-compose-next](https://github.com/jadmadi/opencode-compose-next):
  structured compose-next workflow (grill, spec, workspace, implement, verify, review, finalize).
- [opencode-model-switcher](https://github.com/jadmadi/opencode-model-switcher):
  slash commands to switch model providers and variants mid-session.
- Core fleet: [workflows](https://github.com/jadmadi/opencode-workflows),
  [task-tool](https://github.com/jadmadi/opencode-task-tool),
  [skip-permissions](https://github.com/jadmadi/opencode-skip-permissions),
  [memory](https://github.com/jadmadi/opencode-memory),
  [max-mode](https://github.com/jadmadi/opencode-max-mode),
  [loop](https://github.com/jadmadi/opencode-loop),
  [goal](https://github.com/jadmadi/opencode-goal),
  [distill](https://github.com/jadmadi/opencode-distill), and
  [context-limit](https://github.com/jadmadi/opencode-context-limit).
- [opencode-MiMoCode-Theme](https://github.com/jadmadi/opencode-MiMoCode-Theme):
  warm dark/light theme pair with signature orange accents.

## Open source contributions

- [subsy/skill-cabinet](https://github.com/subsy/skill-cabinet) (PRs [#4](https://github.com/subsy/skill-cabinet/pull/4)–[#8](https://github.com/subsy/skill-cabinet/pull/8), merged):
  core performance overhaul cutting initial scan time from ~7s to ~0.83s (8x speedup)
  with byte-identical output, storage reality link census, and disk redundancy reporting.
- [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) (PR [#78](https://github.com/google-gemini/gemini-skills/pull/78), merged):
  fixed Codex plugin installation command syntax in official documentation.
- [zed-industries/extensions](https://github.com/zed-industries/extensions) (PR [#7409](https://github.com/zed-industries/extensions/pull/7409), merged):
  upstreamed `mimo-code-theme` to the official Zed extension registry.
- [muayyad-alsadi/fs-relay](https://github.com/muayyad-alsadi/fs-relay) (PRs [#2](https://github.com/muayyad-alsadi/fs-relay/pull/2)–[#40](https://github.com/muayyad-alsadi/fs-relay/pull/40), merged):
  advisory record locks across mounts, lock-race and write-behind fixes, CLI
  hardening, and a race-detector CI job for a networked filesystem.
- [danicat/kungfu](https://github.com/danicat/kungfu) (PR [#2](https://github.com/danicat/kungfu/pull/2), merged):
  subcommand help, flag parsing, and exit-code fixes for a zero-dependency
  Agent Skills CLI gateway.

## WaqfTech: Islamic tech (وقف تك)

- mahak-bench (`Astro`, `TypeScript`, `Go`): open community benchmark that evaluates
  AI models on native Arabic fluency across everyday tasks (contracts,
  correspondence, creative writing, customer support, and instruction following).
  Includes web arena, Go CLI, and MCP server at [mahak.waqf.dev](https://mahak.waqf.dev).
- [waqftech-markdown-editor](https://github.com/WaqfTech/waqftech-markdown-editor)
  (`TypeScript`, `React`): lightweight Markdown editor with built-in auto-formatting for
  Islamic texts (Quranic brackets, Hadith quotation marks, classical ligatures, and
  guided Quranic verse search). Published as
  [@waqftech/markdown-editor](https://www.npmjs.com/package/@waqftech/markdown-editor).
  [Live demo](https://markdown.waqf.dev).
- [waqf-license-draft](https://github.com/WaqfTech/waqf-license-draft)
  (`Legal`, `Spec`): Waqf-DPL 1.0 (رُخصة وَقْف الرَّقْمِيَّة العامَّة), a digital
  public license framework governing software and content released as
  continuous endowment (وقف لله تعالى) across 7 tiered levels.
- [waqf-mcp](https://github.com/WaqfTech/waqf-mcp)
  (`Astro`, `TypeScript`, `MCP`): edge-native Islamic MCP federation gateway
  connecting Muslim developers and AI assistants to authentic Islamic sources.
  Live at [mcp.waqf.dev](https://mcp.waqf.dev).
- [Athan.waqf.app](https://github.com/WaqfTech/Athan.waqf.app)
  (`TypeScript`, `Web`): interactive 3D planetary observatory visualizing
  global Islamic prayer fronts and adhan continuity. Live at
  [athan.waqf.dev](https://athan.waqf.dev).

## Tooling and themes

- [zed-mimoCode-theme](https://github.com/jadmadi/zed-mimoCode-theme)
  (`Zed theme`): warm dark and light theme pair for the Zed code editor with
  signature orange accents. Listed in the official
  [Zed Extensions](https://zed.dev/extensions/mimo-code-theme) catalog.
- [Go-OPML](https://github.com/jadmadi/Go-OPML) (`Go`):
  high-performance concurrent OPML to JSON converter and RSS processor (`GPL-3.0`).
- [91 Places to Launch](https://jadmadi.net/projects/91places/) (`Web Tool`):
  interactive distribution workbench ranking 91 high-authority startup directories
  and launch platforms by Domain Rating (DR 38–98) with real-time submission tracking.
- [SwapAudit](https://github.com/jadmadi/SwapAudit) (`Go`, `CLI`):
  swap and volatile memory auditor with surgical cleanup for Linux developer
  machines. Project page:
  [jadmadi.net/project/swapaudit](https://jadmadi.net/project/swapaudit/).

## Live proof

- Local-first agent stack essay is live:
  [My MCP Stack: How I Run My Own Agent Tools](https://jadmadi.net/posts/my-mcp-stack/).
- Mahak ranking matrix is live with 65 models and 25 benchmark tasks across
  everyday Arabic scenarios: [open the matrix](https://mahak.waqf.dev/en/matrix/).
- Markdown editor demo is live: [open the demo](https://markdown.waqf.dev).
- 91 Places to Launch distribution tracker is live:
  [open the tracker](https://jadmadi.net/projects/91places/).
- MimoCode-theme is listed in the official Zed catalog:
  [install page](https://zed.dev/extensions/mimo-code-theme).
- Upstream 8x performance scan optimization merged in
  [subsy/skill-cabinet](https://github.com/subsy/skill-cabinet).
- Documentation fix merged in Google's official
  [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills).
- Advisory record locks and lock-race fixes merged upstream in
  [muayyad-alsadi/fs-relay](https://github.com/muayyad-alsadi/fs-relay).
- Global prayer-front observatory is live:
  [open Athan](https://athan.waqf.dev).

## Connect

- Website: [jadmadi.net](https://jadmadi.net)
- X: [@jadmadi](https://x.com/jadmadi)
- GitHub: [@jadmadi](https://github.com/jadmadi)
- Email: [jadmadi@duck.com](mailto:jadmadi@duck.com)
