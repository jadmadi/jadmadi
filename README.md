# Jad Madi - Founder & toolsmith

[![jadmadi's GitHub stats](https://gitshine.com/card/jadmadi)][stats]

[stats]: https://gitshine.com/stats/jadmadi

Salam there 👋 I'm Jad. I build tools for Arabic AI fluency
benchmarking ([Mahak مِحَكّ](https://mahak.waqf.dev)) and continuity across
AI coding agents ([Sila صِلَة](https://github.com/jadmadi/sila)).

I work in Go, TypeScript, and SQLite: local-first, fast, and read-only
by default. Find me at [jadmadi.net](https://jadmadi.net) and
[x.com/jadmadi](https://x.com/jadmadi).

I look for thermal design partners, WaqfTech editor maintainers, and
Arabic eval annotators for Mahak.

## Featured AI devtools and MCP infrastructure

- [thermal](https://github.com/jadmadi/thermal)
  (`Go`, `SQLite`, `TUI`, `Web`): GitHub-style contribution heatmap,
  multi-agent streak tracker, 9-box FinOps dashboard, workload replay
  simulator, and verifiable work receipts for 14+ AI coding agents
  (Devin, OpenCode, MiMoCode, Codex, Claude Code, Antigravity/Agy,
  command-code, codewhale, Droid, DeepSeek, Grok CLI, Muse, Nous Hermes,
  ZCode, Zed). Includes cross-agent disjoint token accounting, token
  yield, reasoning effort telemetry, and an embedded local web dashboard.
  Install via `curl -fsSL https://jadmadi.net/thermal/install.sh | sh`.
  Essay: [My MCP Stack: How I Run My Own Agent
  Tools](https://jadmadi.net/posts/my-mcp-stack/).
- [sila](https://github.com/jadmadi/sila)
  (`Go`, `SQLite`, `MCP`, `MIT`): local-first continuity across Claude
  Code, Codex, OpenCode, T3 Code, and 9 more tools. A single static
  binary reads 13 session sources into one local `0600` SQLite store,
  grounds claims against repo files, and serves a 10-tool default MCP
  profile (91 full) with opt-in goals, gates, and skills. No cloud
  account, telemetry, or CGO. Install via
  `curl -fsSL https://raw.githubusercontent.com/jadmadi/sila/main/install.sh | sh`.
  Project page: [jadmadi.net/project/sila/](https://jadmadi.net/project/sila/).
- [surge](https://github.com/jadmadi/surge) (`Go`, `CLI`): lightning-fast,
  concurrent HTTP load testing tool in Go: tail latency percentiles
  (p50/p90/p95/p99), real-user traffic presets (baseline, realistic,
  capacity, spike), automated health verdicts, and JSON output for
  CI/CD performance regression gates.
- [skills](https://github.com/jadmadi/skills)
  (`Agent skills`, `Markdown`): curated agent skills for Claude Code,
  Cursor, Windsurf, Codex, Devin, and Antigravity. ADOO structured
  problem-solving, backend pre-flight check, codebase-artifact HTML docs,
  and Cloudflare Workers CPU/D1 audits. Available via
  `npx skills add jadmadi/skills` and on
  [skills.sh](https://skills.sh/jadmadi/skills).
- [dojo](https://github.com/jadmadi/dojo)
  (`Go`, `MCP`, `Apache-2.0`): static Go CLI and MCP server for Agent
  Skills. Streams one section of a skill instead of the whole file
  (`dojo toc`, `dojo load skill#section`), keeps one canonical
  `.agents/skills` store, and projects it across harnesses and machines.
  Release v1.6.0.
- [skill-cabinet-go](https://github.com/jadmadi/skill-cabinet-go)
  (`Go`, `UPX`): single-binary companion to
  [subsy/skill-cabinet](https://github.com/subsy/skill-cabinet). Scans
  agent skill drawers (`.agents`, `.claude`, `.codex`, `.cursor`), serves
  a local web desk, and provides a scriptable CLI (`ls`, `show`, `audit`,
  `delete`, `dedupe`, `snapshot`/`diff`). Byte-identical parity with Node,
  3.5 MB UPX-packed, self-updating.
- [open-streak](https://github.com/jadmadi/open-streak)
  (`TypeScript`, `CLI`): GitHub-style terminal activity heatmap and
  streak tracker for OpenCode.
- [mimo-streak](https://github.com/jadmadi/mimo-streak)
  (`TypeScript`, `CLI`): terminal activity heatmap, model breakdown, and
  cost tracking for MiMoCode.
- [agentmeter](https://github.com/jadmadi/agentmeter)
  (`Go`, `CLI`, `Web`): local-first analytics and cross-tool comparison
  for Command Code, OpenCode, Muse, and DeepSeek Harness (dsh). Project
  page: [jadmadi.net/project/agentmeter](https://jadmadi.net/project/agentmeter).

## OpenCode plugins and themes

The [opencode-plugins](https://github.com/jadmadi/opencode-plugins) fleet
standardizes plugins on CalVer (`v2026.9.0`), `builtUnder` provenance
tracking, and OpenCode 2.0.16 compatibility:

- [opencode-sila-prime](https://github.com/jadmadi/opencode-sila-prime):
  primes each session from the Sila knowledge store.
- [opencode-compose-next](https://github.com/jadmadi/opencode-compose-next):
  structured compose-next workflow (grill, spec, workspace, implement,
  verify, review, finalize).
- [opencode-model-switcher](https://github.com/jadmadi/opencode-model-switcher):
  slash commands to switch model providers and variants mid-session.
- [opencode-herdr-native-bridge](https://github.com/jadmadi/opencode-herdr-native-bridge):
  OpenCode V2 TUI plugin that shows `opencode-native` panes in the Herdr
  TUI 0.9.5 agents list with live working, idle, and blocked state.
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

- [subsy/skill-cabinet](https://github.com/subsy/skill-cabinet) (PRs
  [#4](https://github.com/subsy/skill-cabinet/pull/4)-[#8](https://github.com/subsy/skill-cabinet/pull/8),
  merged): core performance overhaul cutting initial scan time from ~7s
  to ~0.83s (8x speedup) with byte-identical output, storage reality
  link census, and disk redundancy reporting.
- [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)
  (PR [#78](https://github.com/google-gemini/gemini-skills/pull/78),
  merged): fixed Codex plugin installation command syntax in official
  documentation.
- [zed-industries/extensions](https://github.com/zed-industries/extensions)
  (PR [#7409](https://github.com/zed-industries/extensions/pull/7409),
  merged): upstreamed `mimo-code-theme` to the official Zed extension
  registry.
- [muayyad-alsadi/fs-relay](https://github.com/muayyad-alsadi/fs-relay)
  (PRs [#2](https://github.com/muayyad-alsadi/fs-relay/pull/2)-[#40](https://github.com/muayyad-alsadi/fs-relay/pull/40),
  merged): advisory record locks across mounts, lock-race and
  write-behind fixes, CLI hardening, and a race-detector CI job for a
  networked filesystem.
- [danicat/kungfu](https://github.com/danicat/kungfu)
  (PR [#2](https://github.com/danicat/kungfu/pull/2), merged): subcommand
  help, flag parsing, and exit-code fixes for a zero-dependency Agent
  Skills CLI gateway.

## WaqfTech: Islamic tech (وقف تك)

- mahak-bench (`Astro`, `TypeScript`, `Go`): open community benchmark
  that evaluates AI models on native Arabic fluency across everyday tasks
  (contracts, correspondence, creative writing, customer support, and
  instruction following). Includes web arena, Go CLI, and MCP server at
  [mahak.waqf.dev](https://mahak.waqf.dev).
- [waqftech-markdown-editor](https://github.com/WaqfTech/waqftech-markdown-editor)
  (`TypeScript`, `React`): lightweight Markdown editor with built-in
  auto-formatting for Islamic texts (Quranic brackets, Hadith quotation
  marks, classical ligatures, and guided Quranic verse search). Published
  as [@waqftech/markdown-editor](https://www.npmjs.com/package/@waqftech/markdown-editor).
  [Live demo](https://markdown.waqf.dev).
- [waqf-license](https://github.com/WaqfTech/Waqf-license)
  (`Legal`, `Spec`): Waqf-DPL 1.0 (رُخصة وَقْف الرَّقْمِيَّة العامَّة),
  the released digital public license framework governing software and
  content released as continuous endowment (وقف لله تعالى) across 7
  tiered levels, from WaqfDPL-Isnad 1.0 to WaqfDPL-Muqayyad 1.0.
  [License portal](https://waqftech.org/license).
- [waqf-mcp](https://github.com/WaqfTech/waqf-mcp)
  (`Astro`, `TypeScript`, `MCP`): edge-native Islamic MCP federation
  gateway connecting Muslim developers and AI assistants to authentic
  Islamic sources. Live at [mcp.waqf.dev](https://mcp.waqf.dev).
- [Athan](https://github.com/WaqfTech/Athan.waqf.app)
  (`TypeScript`, `Web`): interactive 3D planetary observatory visualizing
  global Islamic prayer fronts and adhan continuity. Live at
  [athan.waqf.app](https://athan.waqf.app).
- [WaqfTech](https://waqftech.org) (`Astro`, `TypeScript`): home of the
  WaqfTech digital-endowment work and the approved-works directory at
  [waqftech.org/directory](https://waqftech.org/directory).

## Tooling and themes

- [zed-mimoCode-theme](https://github.com/jadmadi/zed-mimoCode-theme)
  (`Zed theme`): warm dark and light theme pair for the Zed code editor
  with signature orange accents. Listed in the official
  [Zed Extensions](https://zed.dev/extensions/mimo-code-theme) catalog.
- [t3-mimoCode-theme](https://github.com/jadmadi/t3-mimoCode-theme)
  (`T3 Code theme`): warm dark and light theme pair for T3 Code, ported
  from the Zed and OpenCode MiMoCode themes.
- [WaqfTech-Antigravity-theme](https://github.com/WaqfTech/WaqfTech-Antigravity-theme)
  (`Antigravity theme`): dark navy and lime theme for Antigravity with an
  offline WaqfTech emblem and rotating Arabic dhikr reminders on Home and
  Chat.
- [Go-OPML](https://github.com/jadmadi/Go-OPML) (`Go`): high-performance
  concurrent OPML to JSON converter and RSS processor (`GPL-3.0`).
- [91 Places to Launch](https://jadmadi.net/projects/91places/)
  (`Web Tool`): interactive distribution workbench ranking 91
  high-authority startup directories and launch platforms by Domain
  Rating (DR 38-98) with real-time submission tracking.
- [SwapAudit](https://github.com/jadmadi/SwapAudit) (`Go`, `CLI`): swap
  and volatile memory auditor with surgical cleanup for Linux developer
  machines. Project page:
  [jadmadi.net/project/swapaudit](https://jadmadi.net/project/swapaudit/).

## Live proof

- Local-first agent stack essay is live:
  [My MCP Stack: How I Run My Own Agent Tools](https://jadmadi.net/posts/my-mcp-stack/).
- Mahak ranking matrix is live with 691 models, 25 tasks, and 3,469
  votes across everyday Arabic scenarios:
  [open the matrix](https://mahak.waqf.dev/en/matrix/).
- Waqf-DPL 1.0 license portal is live:
  [read the license](https://waqftech.org/license).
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
  [open Athan](https://athan.waqf.app).

## Connect

- Website: [jadmadi.net](https://jadmadi.net)
- X: [@jadmadi](https://x.com/jadmadi)
- GitHub: [@jadmadi](https://github.com/jadmadi)
- Email: [jadmadi@duck.com](mailto:jadmadi@duck.com)
