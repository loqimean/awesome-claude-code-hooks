# Awesome Claude Code Hooks [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of hooks, guides, tools, and examples for [Claude Code](https://docs.claude.com/en/docs/claude-code) hooks — the shell-command lifecycle events that let you intercept, block, log, or augment what your coding agent does.

Claude Code hooks fire on events like `PreToolUse`, `PostToolUse`, `SessionStart`, `SessionEnd`, `Notification`, `Stop`, and `UserPromptSubmit`, running arbitrary shell commands with structured JSON in/out. This list collects the best real-world implementations, so you don't have to write your security guardrail or notification hook from scratch.

Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## Contents

- [Official Docs](#official-docs)
- [Getting Started / Guides](#getting-started--guides)
- [Security & Guardrail Hooks](#security--guardrail-hooks)
- [Notification Hooks](#notification-hooks)
- [Observability & Logging Hooks](#observability--logging-hooks)
- [Git & Commit Hooks](#git--commit-hooks)
- [Formatting / Linting / Testing Gates](#formatting--linting--testing-gates)
- [Voice / TTS Hooks](#voice--tts-hooks)
- [Session Memory & Context Hooks](#session-memory--context-hooks)
- [Frameworks & Toolkits (bundle many hooks)](#frameworks--toolkits-bundle-many-hooks)
- [Multi-Agent / Cross-Tool Hooks](#multi-agent--cross-tool-hooks)

## Official Docs

- [Claude Code Hooks Reference](https://docs.claude.com/en/docs/claude-code/hooks) — official event list, JSON schema, exit code semantics.
- [Claude Code Hooks Guide](https://docs.claude.com/en/docs/claude-code/hooks-guide) — official walkthrough with examples.

## Getting Started / Guides

- [Ar9av/agent-manual](https://github.com/Ar9av/agent-manual) — cross-tool hooks reference comparing event names, exit-code blocking rules, and config paths for Claude Code and 40+ other coding agents.
- [ChrisWiles/claude-code-showcase](https://github.com/ChrisWiles/claude-code-showcase) — full project config example wiring hooks, skills, agents, and commands together.
- [diet103/claude-code-infrastructure-showcase](https://github.com/diet103/claude-code-infrastructure-showcase) — skill auto-activation + hooks + agents infrastructure example.
- [disler/claude-code-hooks-mastery](https://github.com/disler/claude-code-hooks-mastery) — the most complete hands-on reference for every hook event, with working examples for each.
- [FlorianBruniaux/claude-code-ultimate-guide](https://github.com/FlorianBruniaux/claude-code-ultimate-guide) — 430K+ line guide covering hooks alongside skills, agents, and MCP.
- [wesammustafa/Claude-Code-Everything-You-Need-to-Know](https://github.com/wesammustafa/Claude-Code-Everything-You-Need-to-Know) — a practical guide that covers hooks alongside skills, agents, and MCP servers with copy-paste examples.

## Security & Guardrail Hooks

Hooks that block destructive commands, exfiltration attempts, or unsafe file access before they execute.

- [94soon/agent-guard](https://github.com/94soon/agent-guard) — local-first secret-leak guard for Claude Code and Codex: blocks `.env` reads and secret-like writes before the tool runs, redacts secrets in tool output, and scans staged lines with gitleaks before `git commit`/`git push` (refusing `--no-verify`), with a native Git hook and GitHub Action as backstops.
- [clemcube/seatbelt-lite](https://github.com/clemcube/seatbelt-lite) — Stop hook that sends Claude back when it says a deploy is live with no check after the deploy, plus `PreToolUse` guards for Supabase views readable by anon, `rm -rf` on `/`, `~`, `$HOME` or the current folder, force push and staging every file at once.
- [agentkitco/claude-code-guard-hooks](https://github.com/agentkitco/claude-code-guard-hooks) — three bash + `jq` hooks (`PreToolUse` dangerous-command block, `PreToolUse` secret-file guard that still allows `.env.example`, and an opt-in `Stop` test gate that honors `stop_hook_active`) with a non-destructive installer that has dry-run, doctor, and uninstall modes; MIT, 59 self-checks.
- [charge0315/claude-code-stop-hook-windows](https://github.com/charge0315/claude-code-stop-hook-windows) — minimal Windows/PowerShell 7 `PreToolUse` example with two executable tests and documented PowerShell 5.1 encoding failures and string-matching limitations.
- [DataFog/datafog-python](https://github.com/DataFog/datafog-python) — `datafog-hook` gates tool calls (shell commands, web requests, file writes, MCP tools) and blocks PII from leaving the machine, entirely offline in ~70-90ms.
- [Dicklesworthstone/destructive_command_guard](https://github.com/Dicklesworthstone/destructive_command_guard) — Rust `PreToolUse` hook that blocks destructive git, filesystem, database, Kubernetes, cloud, and Terraform commands (including ones hidden in heredocs and inline scripts) via 50+ rule packs, with explain mode and a CI scan mode; installs into Claude Code, Codex, Gemini CLI, Copilot, Cursor, and more.
- [durgavarapraveen/provguard](https://github.com/durgavarapraveen/provguard) — `PreToolUse`/`PostToolUse` hooks that label a session untrusted or sensitive from what the agent reads, then block exfiltration, persistence and remote code that untrusted content drives; also covers Cursor, Codex, Copilot and six more agents.
- [dwarvesf/claude-guardrails](https://github.com/dwarvesf/claude-guardrails) — hardened Claude Code security config with permission deny rules, shell hooks, and prompt-injection defense in full and lite variants.
- [GetSHIM/shim-cli](https://github.com/GetSHIM/shim-cli) — `PreToolUse`/`PostToolUse`/`UserPromptSubmit` hooks that mask secrets and personal data in tool results before the model reads them, refuse writes that would put a masked placeholder back, and print a per-turn summary of what was masked; also installs for Codex and Copilot CLI.
- [hahahahahahahahah6/agent-guard](https://github.com/hahahahahahahahah6/agent-guard) — dependency-free guard stack that blocks the "green by editing the test" cheat (snapshots test/source hashes, blocks `Stop` until a changed test is proven to fail without the fix), plus an outbound-action denylist for pushes, publishes, deploys, and mass-send channels, with mutation-testing and comment-slop checks on top.
- [hahahahahahahahah6/edit-guard](https://github.com/hahahahahahahahah6/edit-guard) — stops one agent session from overwriting a file another session changed underneath it: watches Read/Edit/Write and blocks the stale write, telling the agent to re-read first; Python stdlib only.
- [hamarshehmhmd/agentfence](https://github.com/hamarshehmhmd/agentfence) — `PreToolUse` hook for Claude Code (and `beforeShellExecution`/`beforeReadFile` for Cursor) that parses each command like a shell and denies or asks before `rm -rf ~`, `curl | bash`, force-pushes to protected branches, `DROP TABLE` and secret exfiltration, with per-project TOML policy; Python stdlib only.
- [hanlulong/overleaf-sync-now](https://github.com/hanlulong/overleaf-sync-now) — `PreToolUse` hook that pulls fresh Overleaf web edits before every `.tex`/`.bib` read or write, stopping the agent from silently overwriting them with a stale local Dropbox copy.
- [hashgraph-online/hol-guard](https://github.com/hashgraph-online/hol-guard) — Local security checks and approval controls for supported Claude Code hook events, including shell commands and MCP calls; coverage depends on the event and integration.
- [IliasAlmerekov/aegis-shellguard](https://github.com/IliasAlmerekov/aegis-shellguard) — Rust `PreToolUse` hook for Claude Code and Codex that pauses recognized destructive commands for approval and first takes a best-effort snapshot with the configured plugins (git by default; Docker and database plugins are opt-in). `aegis rollback` restores a snapshot; gitignored files are not captured.
- [JeongJaeSoon/agent-guard](https://github.com/JeongJaeSoon/agent-guard) — `PreToolUse` guardrail that blocks an agent from reading `.env` files or writing secret-like values, using gitleaks for detection, with matching Git hook and CI backstops.
- [kaboumou/agent-run-guard](https://github.com/kaboumou/agent-run-guard) — dependency-free hook CLI for repeat-call and call-budget limits, with a documented Claude Code adapter (simulated hook tests; fails open on internal errors).
- [kaynly-lab/claude-code-guard](https://github.com/kaynly-lab/claude-code-guard) — Python `PreToolUse` guard that reduces the risk of an agent reading secrets (`.env`, SSH and cloud keys), calling hosts outside a hand-written allowlist or running common irreversible commands; judges the command text only (not a security boundary), with a 98-case test and its known limits documented.
- [kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net) — `PreToolUse` guardrail hook blocking destructive git/filesystem commands and secret file access; also supports Codex, Cursor, Gemini CLI, and other agent runtimes.
- [kornysietsma/tool-gate-hook](https://github.com/kornysietsma/tool-gate-hook) — `PreToolUse` hook for Claude Code and GitHub Copilot CLI that auto-allows, auto-denies, or forces a prompt on tool calls via TOML rules, and logs every decision (payload, matched rules, outcome) to a JSONL audit trail. Rename/rework of the old `claude-code-permissions-hook`.
- [li-zhixin/claude-ignore](https://github.com/li-zhixin/claude-ignore) — `PreToolUse` hook that blocks Claude from reading files matching `.claudeignore` patterns, mirroring `.gitignore` semantics.
- [lijizhi/human-led-gate](https://github.com/lijizhi/human-led-gate) — `PreToolUse` gate that denies `Edit`/`Write` calls outside a human-approved path list, with that list in `.humanled/approvals.json` rather than in agent-editable settings; also blocks secrets in shell commands, force pushes, `curl | sh` and destructive git commands. Bypassable by a shell command that constructs a protected path at runtime.
- [liberzon/claude-hooks](https://github.com/liberzon/claude-hooks) — `PreToolUse` hook that decomposes compound bash commands and checks each sub-command individually against allow/deny permission patterns.
- [MaxwellCalkin/sentinel-ai](https://github.com/MaxwellCalkin/sentinel-ai) — safety guardrails that use fast scanners to detect prompt injection, PII, and code vulnerabilities.
- [Murphy2909/claude-code-secrets-guard](https://github.com/Murphy2909/claude-code-secrets-guard) — single-file Node `PreToolUse` hook that blocks reading, searching, and editing credential files such as `.env` and key files; no dependencies, tests included.
- [Pantheon-Security/medusa](https://github.com/Pantheon-Security/medusa) — scans `.claude/` hooks, permissions, and skills for compromise before you clone/run a repo; 40,000+ attack-signature patterns.
- [sangrokjung/claude-forge](https://github.com/sangrokjung/claude-forge) — 6-layer security hook stack bundled into a full Claude Code plugin framework.
- [team-humaki/agent-seatbelt-lite](https://github.com/team-humaki/agent-seatbelt-lite) — single-file, stdlib-only Python `PreToolUse` hook that blocks `rm -rf` on home/root/system dirs, force-pushes to `main`/`master`, `curl | bash`, and `.env` reads, including inside `bash -c` and `&&` chains.
- [talcaldeg/claude-code-cost-hooks](https://github.com/talcaldeg/claude-code-cost-hooks) — guards against unintended model inheritance in subagents and flags shell commands that launch untracked background processes.
- [mcncarl/agent-desktop-router](https://github.com/mcncarl/agent-desktop-router) — `PreToolUse` hook plus a CoreGraphics window check that stops agents from clicking into private chats, password managers, and Notification Center on macOS; also covers Codex and Antigravity.
- [Pantheon-Security/medusa](https://github.com/Pantheon-Security/medusa) — scans `.claude/` hooks, permissions, and skills for compromise before you clone/run a repo; 40,000+ attack-signature patterns.
- [sangrokjung/claude-forge](https://github.com/sangrokjung/claude-forge) — 6-layer security hook stack bundled into a full Claude Code plugin framework.
- [SebastienDegodez/skraft-plugin](https://github.com/SebastienDegodez/skraft-plugin) — fail-closed guardrail hooks for a RESEARCH → DESIGN → DISTILL → DELIVER pipeline; they block out-of-order sub-agent dispatch, unloaded mandatory skills, and phase advances without an artifact, an `APPROVED` verdict, and a verified commit.
- [mcncarl/agent-desktop-router](https://github.com/mcncarl/agent-desktop-router) — `PreToolUse` hook plus a CoreGraphics window check that blocks agent clicks and snapshots from landing on private chats, password managers, and Notification Center on macOS; config-driven app blocklist, fails closed, Python stdlib only.
- [Pantheon-Security/medusa](https://github.com/Pantheon-Security/medusa) — scans `.claude/` hooks, permissions, and skills for compromise before you clone/run a repo; 40,000+ attack-signature patterns.
- [sangrokjung/claude-forge](https://github.com/sangrokjung/claude-forge) — 6-layer security hook stack bundled into a full Claude Code plugin framework.
- [SebastienDegodez/skraft-plugin](https://github.com/SebastienDegodez/skraft-plugin) — nine fail-closed guardrail hooks (G1–G9) that block out-of-sequence subagent dispatch, unloaded mandatory skills, and phase progress without a real artifact, an `APPROVED` verdict, and a verified commit; ships for Claude Code and GitHub Copilot.
- [tillmeier/claude-code-guardrails](https://github.com/tillmeier/claude-code-guardrails) — guardrail hooks derived from real incidents, paired with a plan→implement→verify→crosscheck loop, backed by 35 bats tests and measured hook overhead.
- [ulukaya/pawl](https://github.com/ulukaya/pawl) — deterministic `PreToolUse`/`Stop` gates for Claude Code, Codex and Antigravity that refuse home/root deletions (following scripts, Makefiles and `npm run`), ask before destructive git and credential reads, block token egress, and auto-approve provably read-only commands; stdlib Python, no network.
- [usenightlatch/nightlatch-lite](https://github.com/usenightlatch/nightlatch-lite) — Claude Code and Cursor hooks that deny `rm -rf`, force-push, and `.env` reads before the agent runs them, plus a Codex rule file that forbids force-push and `rm -rf` of `/`, `~`, or `.`.
- [ValorBrain/side-effect-guard](https://github.com/ValorBrain/side-effect-guard) — `PreToolUse`/`PostToolUse`/`PostToolUseFailure` hook that takes an `O_EXCL` claim before each send, comment, PR or POST, so two sessions of the same scheduled job can't both run it; a timed-out or interrupted call is kept for a person to check instead of being retried; stdlib Python, 16 tests.
- [wangbooth/Claude-Code-Guardrails](https://github.com/wangbooth/Claude-Code-Guardrails) — protective hooks preventing accidental code loss via branch protection, automatic checkpointing, and safe commit squashing.
- [randommonicle/claude-skills](https://github.com/randommonicle/claude-skills) — a four-layer architecture of guardrail hooks and norms distilled from real shipped defects across four production codebases.
- [yomachichi/operator-guardrails](https://github.com/yomachichi/operator-guardrails) — `PreToolUse` hook (also packaged as a Claude Code plugin) that blocks money-moving shell commands (ad budgets, refunds, Stripe calls, discount codes) unless they run through a wrapper you approve, refuses destructive ones (`DROP TABLE`, `rm -rf` on root/home, force-push to `main`), and halts all spending while a `STOP` file exists; stdlib Python, no network.
- [yurukusa/cc-safe-setup](https://github.com/yurukusa/cc-safe-setup) — interactive installer for `PreToolUse`/`PostToolUse`/`SessionStart`/`Stop`/`SubagentStop` hooks that block destructive commands (`rm -rf`, force-push, `git reset --hard`, secret writes) at the tool boundary, with plugin variants for git protection, credential guarding, and token budgets.
- [49Agents/browser-use-permission-layer](https://github.com/49Agents/browser-use-permission-layer) — Claude Code hook for browser tools that lets safe steps through and asks for sign-off before steps that pay, send, delete, upload or accept terms.

## Notification Hooks

Send a ping to Slack, Telegram, desktop notification center, etc. when Claude needs input or finishes a task.

- [777genius/agent-notifications](https://github.com/777genius/agent-notifications) — sends desktop and webhook alerts from Claude Code lifecycle hooks, with sounds and click-to-focus on macOS, Linux and Windows.
- [ac-bridge/claude-codex-notify-hooks](https://github.com/ac-bridge/claude-codex-notify-hooks) — zero-dependency Windows, macOS, Linux, and ntfy.sh phone notification hooks, custom `statusLine` scripts, safer permission presets, and a read-only `hook-doctor.mjs` for Claude Code and Codex.
- [disler/claude-code-hooks-mastery](https://github.com/disler/claude-code-hooks-mastery) — includes `Notification` and `Stop` hook examples with TTS + desktop notification dispatch.
- [radres/call-me](https://github.com/radres/call-me) — a `Stop` hook plus answer waiter that rings your real phone when Claude parks a question you have not answered, and returns your spoken reply.
- [shanraisshan/claude-code-hooks](https://github.com/shanraisshan/claude-code-hooks) — adds a distinct voice announcement per hook event so you know what Claude is doing without watching the terminal.
- [resandy008-ship-it/dering](https://github.com/resandy008-ship-it/dering) — `Stop` + `UserPromptSubmit` hooks that ring your Android phone full screen when a session has waited 2.5 minutes for you and the wait would cost something; you answer by voice and the answer goes into that session's next prompt. Self-hosted.

## Observability & Logging Hooks

- [alexeyw/lot-map](https://github.com/alexeyw/lot-map) — plugin that draws a live local map beside the chat, pulsing each tool call, model step, skill, subagent, and hook refusal to its station, with per-call context-growth estimates.
- [alexeyw/lot-map](https://github.com/alexeyw/lot-map) — plugin that draws a live map beside the chat; tool calls, model steps, subagents, and settings hooks (refusals, permission prompts, added context) light up as they happen, all local.
- [coleam00/claude-memory-compiler](https://github.com/coleam00/claude-memory-compiler) — hooks capture full sessions, an LLM compiler distills them into a structured, cross-referenced project knowledge base.
- [disler/claude-code-hooks-multi-agent-observability](https://github.com/disler/claude-code-hooks-multi-agent-observability) — real-time dashboard for monitoring multiple Claude Code agents via hook event tracking.
- [hansipie/ecotokens](https://github.com/hansipie/ecotokens) — `PreToolUse`/`PostToolUse` hooks filter and compress shell output, file reads, and grep results before they hit the model, with a TUI dashboard tracking token savings per project.
- [noambrand/ai-time-estimator](https://github.com/noambrand/ai-time-estimator) — a `Stop` hook scores every "how long will this take?" estimate against the session transcript, so the estimator's ranges are measured on your machine and correct themselves.

## Git & Commit Hooks

- [blader/taskmaster](https://github.com/blader/taskmaster) — `Stop` hook that keeps the agent working until all plan items and user requests are fully complete, rather than stopping early.
- [malaysherasia-ai/claude-never-again](https://github.com/malaysherasia-ai/claude-never-again) — turns each bug you fix into a `PreToolUse` hook on `git commit` that blocks the mistake (warn first, then deny after five correct fires), also run from git’s own pre-commit; the rest become one capped line in LESSONS.md.
- [parcadei/Continuous-Claude-v3](https://github.com/parcadei/Continuous-Claude-v3) — hooks maintain ledgers/handoffs for context continuity across sessions and commits.

## Formatting / Linting / Testing Gates

- [ai-guard-dev/eslint-plugin-ai-guard](https://github.com/ai-guard-dev/eslint-plugin-ai-guard) — ESLint rules for AI-written JS/TS wired in through `PostToolUse`/`Stop`/`PreToolUse` hooks that feed lint findings back after each edit, block finishing on weakened tests, ask before `git commit --no-verify`, and optionally check npm packages for typosquats before install; also covers Cursor and Codex.
- [carlrannaberg/claudekit](https://github.com/carlrannaberg/claudekit) — toolkit of custom hooks/commands including lint/format/test gate hooks.
- [ckorhonen/jev-lint](https://github.com/ckorhonen/jev-lint) — fuzzy linting hook that checks Claude Code and Codex edits against team standards and test-hygiene rules, returning findings to the agent.
- [kennywu411-dev/honestly](https://github.com/kennywu411-dev/honestly) — `Stop` and `PreToolUse` hooks that hold a reply claiming tests pass, pushed or built when no check ran after the agent's last edit, and refuse pipes like `pytest | tail` that hide a failing exit code.
- [krishansubudhi/ratchet](https://github.com/krishansubudhi/ratchet) — `Stop` hook that won't let the turn end while the repo's code is over a line budget recorded by `ratchet init`; the agent has to delete code or ask a human for a logged grant. The plugin version adds a `PostToolUse` meter that warns as soon as an edit goes over.
- [IgorGanapolsky/aplus-loop](https://github.com/IgorGanapolsky/aplus-loop) — stdlib-only Python `Stop` hook (`claim_gate.py`) that holds back a "done", "fixed" or "deployed" claim until the final message cites a passing receipt under `.aplus/evidence/` or labels it REPORTED/UNKNOWN; blocks at most once per stop, so it cannot trap a session.
- [severity1/claude-code-prompt-improver](https://github.com/severity1/claude-code-prompt-improver) — `UserPromptSubmit` hook that rewrites loose prompts into precise ones before Claude sees them.
- [taipei49314/checkwash](https://github.com/taipei49314/checkwash) — Local, no-LLM CLI that flags loosened asserts, skipped tests, and weakened CI checks in a Git diff, with official Claude Code Stop and PreToolUse hooks (`checkwash hook install --agent claude-code --local`).

## Voice / TTS Hooks

- [disler/claude-code-hooks-mastery](https://github.com/disler/claude-code-hooks-mastery) — TTS-on-completion example.
- [shanraisshan/claude-code-hooks](https://github.com/shanraisshan/claude-code-hooks) — per-event voice announcements.

## Session Memory & Context Hooks

- [ajwann/next-context](https://github.com/ajwann/next-context) — a mod whose `turn.step`, `turn.complete` and `session.compact` hooks keep a context-window band above the prompt: a bar by `/context` category, tokens loaded before the first message with the largest MCP server, growth per turn, projected turns until auto-compaction, and warnings at thresholds you set.
- [bulatko/SMCReader](https://github.com/bulatko/SMCReader) — a `PostToolUse` hook puts large `Bash` and `WebFetch` outputs on disk behind a short pointer, and an MCP server lets the model pull exact lines or ask a Haiku reader, so the full output stays available without entering the context.
- [coleam00/claude-memory-compiler](https://github.com/coleam00/claude-memory-compiler) — auto-captures sessions and compiles a persistent, evolving knowledge base.
- [vshulcz/deja-vu](https://github.com/vshulcz/deja-vu) — single Go binary that indexes session history already on disk across Claude Code, Codex, Cursor, and 35+ other agents, surfacing matching past fixes via local search, MCP, and hooks with no LLM in the loop.
- [entireio/cli](https://github.com/entireio/cli) — installs `PreToolUse`/`PostToolUse` hooks that capture full agent sessions (prompts, files touched, tool calls) into a separate git branch, indexed and searchable alongside your commit history.
- [mksglu/context-mode](https://github.com/mksglu/context-mode) — hooks that compress tool output to save context window space and persist session memory.
- [parcadei/Continuous-Claude-v3](https://github.com/parcadei/Continuous-Claude-v3) — ledger/handoff hooks for context management across long sessions.
- [rfc1180/englessias](https://github.com/rfc1180/englessias) — a `UserPromptSubmit` hook that adds a file path from a local glossary even when dictation splits a project name into separate words.
- [SethGammon/Citadel](https://github.com/SethGammon/Citadel) — persistent project memory, intent routing, safety hooks, and cost telemetry as one operating layer.
- [shimo4228/harness-scope](https://github.com/shimo4228/harness-scope) — a mod whose `prompt.context`, `prompt.attachment`, `agent.offer` and `tool.call` hooks hide global skills, agents, rules files and tools per repo through named profiles, so each repo's context carries only what it uses.
- [team-humaki/token-diet-lite](https://github.com/team-humaki/token-diet-lite) — single-file, stdlib-only Python `PreToolUse` hook that blocks full reads of lockfiles, minified bundles, `node_modules`/`.venv` files and binaries, telling Claude to grep or read a narrow range instead.
- [taberfin/memoryvault-lite](https://github.com/taberfin/memoryvault-lite) — a `SessionStart` hook that loads your rules, project overview and last session result from a plain Markdown (Obsidian) folder and lists every other note as a one-line index, under a fixed byte budget so the start context stays small.

## Frameworks & Toolkits (bundle many hooks)

- [CloudAI-X/claude-workflow-v2](https://github.com/CloudAI-X/claude-workflow-v2) — plugin bundling 14 hooks (formatting, security, metrics, notifications) with 7 agents, 26 commands, and 14 skills in one marketplace install.
- [composio-community/awesome-claude-plugins](https://github.com/composio-community/awesome-claude-plugins) — curated Claude Code plugins that bundle hooks with commands/agents/MCP servers.
- [davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude) — hub for finding hooks alongside skills, agents, commands, and marketplace plugins.
- [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates) — registry and CLI with 63 ready-made hooks (conventional commits, blocking direct pushes, and more) that install into your settings with `npx claude-code-templates --hook <name>`.
- [fcakyon/claude-codex-settings](https://github.com/fcakyon/claude-codex-settings) — battle-tested hook configs across Claude Code, Codex, and Cursor.
- [ITW-Creative-Works/workkit](https://github.com/ITW-Creative-Works/workkit) — issue-pipeline plugin with 28 hooks in four groups (safety, docs, manager, workflow) that gate commits on Conventional Commits and test proof, guard vendor files, and keep GitHub issue labels in step with the work.
- [kyu1204/oh-my-harness](https://github.com/kyu1204/oh-my-harness) — generates a catalog of enforcement hooks (TDD guard, branch guard, command guard, commit-test gate, auto-lint, auto-PR) from a plain-English project description, with `omh sync --check` as a CI drift gate.
- [melthond/sharpen](https://github.com/melthond/sharpen) — plugin whose `SessionStart`, `UserPromptSubmit` and `PreToolUse` hooks, when turned on, rewrite each eligible prompt into a specific one from the conversation, codebase and installed tools, and show it for approval before work starts.
- [rohitg00/awesome-claude-code-toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit) — 20+ hooks bundled with agents, skills, commands, and rules.
- [vibeeval/vibecosystem](https://github.com/vibeeval/vibecosystem) — 73 hooks as part of a larger self-learning multi-agent swarm setup.
- [yotamleo-org/Himmel](https://github.com/yotamleo-org/Himmel) — an orchestrated harness for running Claude Code that includes guardrail hooks, a Jira CLI, and a cross-session handover system.

## Multi-Agent / Cross-Tool Hooks

Hooks designed to work across Claude Code, Codex, Cursor, Gemini CLI, and other agent runtimes.

- [first-fluke/oh-my-agent](https://github.com/first-fluke/oh-my-agent) — stop-hook gates and independent judges verifying agent work by artifacts, across multiple agent runtimes.
- [JakeSelby/model-citizen](https://github.com/JakeSelby/model-citizen) — a control plane that projects your hooks, guardrails, and telemetry rules into Claude Code and Codex.
- [kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net) — cross-runtime guardrail hook (Claude Code, Codex, Cursor, Gemini CLI, Hermes Agent, and more).
- [Kruhlikau/subagent-tuner](https://github.com/Kruhlikau/subagent-tuner) — a `tool.call` hook on the Agent tool that sets the model and reasoning effort of each Claude Code subagent: asks first, recommends by task kind, or applies a saved default over what the agent requested.
- [publicmain/codex-delegation-guard](https://github.com/publicmain/codex-delegation-guard) — PreToolUse/SessionStart hooks that make Claude Code hand large code changes to Codex (or record why it keeps them), with local delegation stats.
- [LeeYudok/agents-scaffold](https://github.com/LeeYudok/agents-scaffold) — one command installs hooks plus a git pre-commit gate (blocks staged `.env` files and failing checks); a single `hooks.json` generates the Claude Code, Codex, and Antigravity configs.

## Contributing

New hooks, guides, and tools are added regularly — see [CONTRIBUTING.md](CONTRIBUTING.md) for the submission criteria. This list is updated frequently to track newly published hook implementations.

## License

[CC0](LICENSE) — public domain, per [awesome list convention](https://github.com/sindresorhus/awesome/blob/main/awesome.md).
