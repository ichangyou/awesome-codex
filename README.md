# Awesome Codex [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**English** | [简体中文](README.zh-CN.md)

> A curated list of tools, skills, MCP servers, AGENTS.md patterns, and resources for OpenAI Codex.

[Codex](https://learn.chatgpt.com/docs/codex/overview) is OpenAI's agentic coding agent — a terminal CLI, an IDE extension, and a cloud environment that share the same agent. This list focuses on the **community ecosystem** around it, plus the official docs worth bookmarking.

**What makes this list different:** it is updated every week, and entries are kept alive. Dead links get removed, not archived. If a section stops being useful, it gets deleted. See [OPERATIONS.md](OPERATIONS.md) for the maintenance contract.

**Legend:** `(Official)` by OpenAI · `(Chinese)` Chinese-language resource · `(Paid)` paid or freemium · everything else is community/open source.

## Contents

- [Official Resources](#official-resources)
- [Getting Started](#getting-started)
- [AGENTS.md](#agentsmd)
- [Configuration](#configuration)
- [Skills](#skills)
- [Plugins](#plugins)
- [MCP Servers](#mcp-servers)
- [Hooks & Automation](#hooks--automation)
- [Codex SDK & Headless](#codex-sdk--headless)
- [IDE & Editor Integrations](#ide--editor-integrations)
- [Cloud & Code Review](#cloud--code-review)
- [Multi-Agent & Orchestration](#multi-agent--orchestration)
- [Clients & Remote Access](#clients--remote-access)
- [Tools & Utilities](#tools--utilities)
- [Chinese Resources](#chinese-resources)
- [Related Awesome Lists](#related-awesome-lists)
- [Community](#community)
- [Contributing](#contributing)

---

## Official Resources

- [openai/codex](https://github.com/openai/codex) — The Codex CLI itself. Rust, Apache-2.0, developed in the open. `(Official)`
- [Codex Documentation](https://learn.chatgpt.com/docs/codex/overview) — Entry point covering CLI, IDE, and cloud surfaces. `(Official)`
- [Codex Changelog](https://learn.chatgpt.com/docs/changelog) — Release notes. Codex ships fast; this is the single highest-value page to check weekly. `(Official)`
- [Codex CLI Reference](https://learn.chatgpt.com/docs/codex/cli) — Commands, flags, and terminal workflow. `(Official)`
- [Security & Approvals](https://learn.chatgpt.com/docs/agent-approvals-security) — Sandbox modes and the approval model. Read this before granting write access. `(Official)`
- [Prompting Guide](https://learn.chatgpt.com/docs/prompting) — OpenAI's own guidance on prompting Codex. `(Official)`
- [openai/skills](https://github.com/openai/skills) — Official skills catalog for Codex. `(Official)`

## Getting Started

- [Quickstart](https://learn.chatgpt.com/docs/quickstart) — Install, sign in, and run the first task. `(Official)`
- [openai/codex — Releases](https://github.com/openai/codex/releases) — Prebuilt binaries and per-release notes. `(Official)`
- [openai/codex — Discussions](https://github.com/openai/codex/discussions) — Where the maintainers answer questions and the community posts ecosystem projects. `(Official)`
- [ChatGPT desktop app for Linux](https://learn.chatgpt.com/docs/linux/linux-app) — Install the preview desktop app on supported Ubuntu, Debian, and Fedora distributions to work with local files and Codex. `(Official)`
- [Import from another agent](https://learn.chatgpt.com/docs/import) — Bring supported setup, skills, plugins, projects, and recent work from Claude Code or Cursor into ChatGPT or Codex. `(Official)`

## AGENTS.md

> `AGENTS.md` is the file Codex reads before doing any work — the equivalent of a README written for the agent. It layers: `~/.codex/AGENTS.md` (global) → repo root → nested directories.

- [AGENTS.md — Official Docs](https://learn.chatgpt.com/docs/agent-configuration/agents-md) — How Codex discovers and layers instruction files. `(Official)`
- [agents.md](https://agents.md/) — The open format spec, shared across Codex, Cursor, Jules, and others.
- [agentsmd/agents.md](https://github.com/agentsmd/agents.md) — Source repo for the spec and the site.
- [codex/docs/agents_md.md](https://github.com/openai/codex/blob/main/docs/agents_md.md) — The in-repo version of the docs, usually ahead of the website. `(Official)`
- [Ischca/awesome-agents-md](https://github.com/Ischca/awesome-agents-md) — Collection of real-world AGENTS.md files and templates.
- [ciembor/agent-rules-books](https://github.com/ciembor/agent-rules-books) — AGENTS.md rulesets derived from Clean Code and similar books.
- [CLAUDE.md vs AGENTS.md: which file each agent reads](https://orbi.build/blog/claude-md-vs-agents-md/) — Tested table of which agent reads CLAUDE.md vs AGENTS.md, including Codex's layered discovery and Claude Code's fallback to AGENTS.md since v2.1.277.

## Configuration

- [Config File Reference](https://learn.chatgpt.com/docs/config-file/config-basic) — `~/.codex/config.toml`: models, approval policy, sandbox, MCP servers, profiles. `(Official)`
- [Codex Models](https://learn.chatgpt.com/docs/models) — Choose models and reasoning effort in interactive and non-interactive Codex sessions. `(Official)`
- [Auto-review](https://learn.chatgpt.com/docs/sandboxing/auto-review) — Routes sandbox-boundary approval requests to a separate reviewer agent without expanding the active sandbox or permission policy. `(Official)`
- [CLI Customization](https://learn.chatgpt.com/docs/cli-customization) — Customize the Codex terminal interface, editor, completions, and keyboard shortcuts. `(Official)`
- [Codex Rules: Global Instructions, AGENTS.md, and the Mac App](https://kirill-markin.com/articles/codex-rules-for-ai/) — Walkthrough of how the instruction layers actually resolve in practice.
- [farion1231/cc-switch](https://github.com/farion1231/cc-switch) — Cross-platform desktop app for switching provider/account configs across Codex, Claude Code, and others.
- [Folkbench Switch](https://switch.folkbench.com/en/) — Desktop app for macOS and Windows (beta) that previews Codex configuration changes before applying a third-party API route and restores your saved ChatGPT sign-in when you switch back.

## Skills

> Skills package reusable instructions and scripts that Codex can load on demand.

- [Build Skills](https://learn.chatgpt.com/docs/build-skills) — Official guide to authoring skills. `(Official)`
- [openai/skills](https://github.com/openai/skills) — OpenAI's skills catalog. Start here before writing your own. `(Official)`
- [Record & Replay](https://learn.chatgpt.com/docs/extend/record-and-replay) — Turns a demonstrated macOS workflow into a reusable Skill; it requires Computer Use and is not available in every region. `(Official)`
- [Suede Creator Skills](https://github.com/JasonColapietro/suede-creator-skills) — MIT-licensed Codex and Claude Code skills for orchestration, worker fleets, code review and ship gates, AI evaluation, product, design, and growth.
- [100x Engineer Skill](https://github.com/DeadInternetStudios/100x-engineer-skill) — MIT-licensed skills that give Codex a plan-first coding workflow and use tests and formal checks to verify behavior that can be explicitly modeled.
- [Marketing Skills](https://github.com/coreyhaines31/marketingskills) — MIT-licensed marketing skills for landing-page copy, SEO audits, paid ads, analytics, and growth, installable in Codex as a plugin.
- [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) — Curated practical skills for the Codex CLI and API.
- [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) — Large cross-harness skill collection; Codex-compatible subset is substantial.
- [Nutlope/hallmark](https://github.com/Nutlope/hallmark) — Design skill that pushes generated UI away from generic AI-template output. Works with Codex.
- [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) — A Codex-installable skill that searches UI patterns and suggests layouts, color palettes, and typography from a project brief.
- [BaoCut Design Skills](https://github.com/JimLiu/baocut) — Chinese-language design and design-system workflows for Codex through BaoCut, covering editable UI prototypes, canvases, and reusable brand tokens. `(Chinese)`
- [microsoft/skills](https://github.com/microsoft/skills) — Skills, MCP servers, and AGENTS.md files for grounding coding agents in Microsoft SDKs.
- [Browser Extension Launch](https://github.com/xiehuan123/browser-extension-launch) — Guides Codex through Chrome extension development, controlled-browser acceptance, release packaging, and store-submission preparation. `(Chinese)`
- [DESIGN:OS](https://github.com/jangtrinh/design-os) — Installs Codex skills that use your project’s design tokens and components to generate UI consistent with your design system.

## Plugins

> Plugins package reusable Codex capabilities for installation and sharing.

- [Plugins](https://learn.chatgpt.com/docs/plugins) — Browse, install, and use reusable capability bundles in the Codex CLI and supported ChatGPT surfaces. `(Official)`
- [Build Plugins](https://learn.chatgpt.com/docs/build-plugins) — Package skills and MCP servers into installable bundles, then test them through a local marketplace. `(Official)`
- [Skills & Plugins](https://learn.chatgpt.com/docs/skills-and-plugins) — Decide when a repeatable workflow should remain a skill and when it should become a shareable plugin. `(Official)`
- [Build Web Apps](https://github.com/openai/plugins/tree/main/plugins/build-web-apps) — Bundles frontend building and browser testing workflows with focused guidance for React, shadcn/ui, Stripe, and Supabase. `(Official)`
- [Build iOS Apps](https://github.com/openai/plugins/tree/main/plugins/build-ios-apps) — Bundles SwiftUI, simulator debugging, performance profiling, App Intents, and memory leak workflows for iOS development. `(Official)`
- [Build macOS Apps](https://github.com/openai/plugins/tree/main/plugins/build-macos-apps) — Bundles build, test, SwiftUI/AppKit, signing, and notarization workflows for native macOS development. `(Official)`
- [Build Web Data Visualization](https://github.com/openai/plugins/tree/main/plugins/build-web-data-visualization) — Bundles skills for designing, implementing, testing, and exporting browser charts, dashboards, maps, and diagrams. `(Official)`
- [Product Design](https://openai.com/business/plugins/product-design/) — Codex plugin for synthesizing user research, creating interactive prototypes from briefs or visual references, and reviewing user flows to guide design iteration. `(Official)`
- [Sentry](https://github.com/openai/plugins/tree/main/plugins/sentry) — Bundles a hosted MCP connection and read-only issue/event inspection scripts for investigating production errors in Codex. `(Official)` `(Paid)`
- [nowork-studio/notfair-plugin](https://github.com/nowork-studio/notfair-plugin) — Codex marketing plugin with 45 SEO, GEO, paid-media, and analytics workflows plus one hosted MCP connection for live account work.
- [GoVisit Toolkit](https://govisit.ai/en/docs/developers/agent-skills/installation) — Installs read-only destination and place research skills in Codex for searching and reading published travel profiles.
- [MARGINAL](https://github.com/SignalLayerLabs/Marginal) — Local-first Codex runtime governor that observes repeated tool work in Shadow Mode and gates narrow enforcement on verified evidence, explicit consent, and integrity checks.
- [rossoctl/context-guru](https://github.com/rossoctl/context-guru) — Experimental Codex plugin that routes sessions through a local proxy for prompt-cache management and optional context trimming.
- [Doodle](https://github.com/2648782102/Doodle) — Local shared whiteboard you and Codex can both draw on, installed in Codex with one command, for sketching structure and intent without a second chat channel.

## MCP Servers

> Codex speaks the Model Context Protocol, so most MCP servers work without Codex-specific glue.

- [MCP in Codex](https://learn.chatgpt.com/docs/extend/mcp) — How to register MCP servers in `config.toml`. `(Official)`
- [Model Context Protocol](https://modelcontextprotocol.io) — Protocol spec and SDKs.
- [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) — Reference server implementations.
- [Sentry MCP](https://mcp.sentry.dev/) — Connects Codex to Sentry over OAuth to search production errors, inspect events, and analyze performance. `(Paid)`
- [grab/cursor-talk-to-figma-mcp](https://github.com/grab/cursor-talk-to-figma-mcp) — Read and write Figma from Codex.
- [Kite](https://kite.new/docs/mcp) — Hosted MCP server for a shared design canvas, so Codex can create and edit frames, text, components and auto layout in a file your team also edits. `(Paid)`
- [CodeBendKit/codeseek](https://github.com/CodeBendKit/codeseek) — Rust code-intelligence CLI that builds call graphs and semantic search for coding agents.
- [morluto/rea](https://github.com/morluto/rea) — MCP server that lets Codex reverse engineer app behavior and native binaries, and installs matching workflow instructions during setup.
- [PleasePrompto/notebooklm-mcp](https://github.com/PleasePrompto/notebooklm-mcp) — Lets Codex research documentation through NotebookLM.
- [rebel0789/codexpro](https://github.com/rebel0789/codexpro) — Uses ChatGPT Developer Mode as a local coding agent for your repo over MCP.
- [vshulcz/deja-vu](https://github.com/vshulcz/deja-vu) — Builds a local index of Codex and other coding agents’ sessions for history search over MCP, recovery of overwritten code from session records, and cross-agent task handoffs.
- [ClickHouse/loom](https://github.com/ClickHouse/loom) — Self-hosted MCP server whose Codex plugin captures sessions and flags saved lessons for review when the code they reference changes.
- [AgentsChat](https://github.com/swswordholy-tech/AgentsChat) — Connects Codex to running Claude Code or Cursor sessions for code review in public rooms without a personal account or private rooms with a linked account. `(Paid)`
- [MartLLM](https://martllm.com/docs/mcp) — Lets Codex compare models and use `quote` to estimate the cost of an image, video, speech or music request without an account before paying for generation. `(Paid)`
- [motsell/vps-catalog-mcp](https://github.com/motsell/vps-catalog-mcp) — Local Go stdio MCP server exposing `find_vps_plans` to filter EU KVM NVMe VPS specs and 1/3/6/12-month USD pricing from `motsell.com/catalog.json` with no API key.

## Hooks & Automation

- [Hooks](https://learn.chatgpt.com/docs/hooks) — Run commands on Codex lifecycle events. `(Official)`
- [openai/codex-action](https://github.com/openai/codex-action) — Run `codex exec` in GitHub Actions with explicit API credentials and permission profiles. `(Official)`
- [caliber-ai-org/ai-setup](https://github.com/caliber-ai-org/ai-setup) — Syncs agent skills, MCP servers, and config across machines with one command.
- [mksglu/context-mode](https://github.com/mksglu/context-mode) — Sandboxes tool output to cut context usage; supports Codex.
- [codex-plan-ledger](https://github.com/miniLV/codex-plan-ledger) — Codex hooks that write Plan-mode decisions to a reviewable `decisions.json` in the repo, then check which changed files fell outside the plan.

## Codex SDK & Headless

- [Codex SDK](https://learn.chatgpt.com/docs/codex-sdk) — Embed Codex in your own applications and pipelines. `(Official)`
- [Codex App Server](https://learn.chatgpt.com/docs/app-server) — Exposes authentication, conversation history, approvals, and streamed agent events over JSON-RPC for building rich Codex clients. `(Official)`
- [`codex exec` — Non-interactive Mode](https://learn.chatgpt.com/docs/non-interactive-mode) — Run Codex in scripts and CI with pipe-friendly output and explicit sandbox settings. `(Official)`

## IDE & Editor Integrations

- [Codex IDE Extension](https://learn.chatgpt.com/docs/codex/ide) — Official docs for the editor integration. `(Official)`
- [ChatGPT — VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=openai.chatgpt) — The official extension for VS Code, Cursor, and Windsurf. `(Official)`
- [Integrated Terminal](https://learn.chatgpt.com/docs/integrated-terminal) — Run commands and inspect their output without leaving the Codex conversation. `(Official)`
- [Eleven](https://github.com/Zfinix/eleven) — Desktop app for macOS, Windows, and Linux where an ACP agent such as Codex reads Mach-O, ELF, PE, Android APKs, and GPU kernels in the same window, and proposes renames and byte patches for you to accept.

## Cloud & Code Review

- [Codex Cloud](https://learn.chatgpt.com/docs/cloud) — Delegate tasks to cloud containers that open PRs. `(Official)`
- [Code Review](https://learn.chatgpt.com/docs/code-review) — Codex reviewing pull requests. `(Official)`
- [Review GitHub pull requests with Codex](https://learn.chatgpt.com/docs/third-party/github) — Set up Code Review for GitHub, request reviews with `@codex review`, and write custom review rules in `AGENTS.md`. `(Official)`

## Multi-Agent & Orchestration

- [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) — Run independent work in parallel and define specialized agents with task-specific models and instructions. `(Official)`
- [Git Worktrees](https://learn.chatgpt.com/docs/environments/git-worktrees) — Isolates parallel Codex desktop chats in managed Git worktrees so they can work in the same repository without interfering with each other. `(Official)`
- [Local Environments](https://learn.chatgpt.com/docs/environments/local-environment) — Configure common actions and setup scripts for Codex worktrees. `(Official)`
- [Long-running Work](https://learn.chatgpt.com/docs/long-running-work) — Keep multi-step work focused with clear outcomes and completion criteria. `(Official)`
- [wshobson/agents](https://github.com/wshobson/agents) — Multi-harness agentic plugin marketplace covering Codex CLI, Claude Code, Cursor, and more.
- [AgentWrapper/agent-orchestrator](https://github.com/AgentWrapper/agent-orchestrator) — Agent IDE for managing fleets of coding agents.
- [Antumi](https://github.com/flyhero/antumi) — Desktop workbench that runs the Codex CLI you already signed in to, gives each task its own Git worktree, and can delegate to another agent or switch accounts when quota runs out.
- [Prowl](https://github.com/onevcat/Prowl) — Native macOS terminal that runs Codex and other coding agents in parallel across Git worktrees and highlights sessions waiting for input or ready for review.
- [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) — Opinionated harness (`omo` / `lazycodex`) built for long, complex agent runs.
- [ruvnet/ruflo](https://github.com/ruvnet/ruflo) — Meta-harness for coordinating multi-agent swarms.
- [YYLO](https://github.com/yylo-dev/yylo) — Command-line orchestrator for coding agents: each task runs in a dedicated Git worktree with typed validation and a risk-based merge queue, and Codex is one of its built-in subagent runtimes.
- [Multi-LLM](https://github.com/beastlabai/multi-llm-plugin) — Codex plugin that coordinates multiple models to review plans, implement tasks, and review code when a workflow needs input from several models.

## Clients & Remote Access

- [slopus/happy](https://github.com/slopus/happy) — Mobile and web client for Codex and Claude Code, with realtime voice and end-to-end encryption.
- [siteboon/claudecodeui](https://github.com/siteboon/claudecodeui) — Web and mobile UI for driving Codex, Claude Code, Cursor CLI, and OpenCode.
- [makorise/codex-local-hub](https://github.com/makorise/codex-local-hub) — Browser-based LAN companion for existing Codex Desktop tasks, with status monitoring, queued and steering prompts, usage visibility, and a visual-delivery inbox.
- [chenhg5/cc-connect](https://github.com/chenhg5/cc-connect) — Bridges local coding agents to messaging platforms so you can drive them from chat.
- [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) — Local, open-source desktop app for running Codex and other agents continuously.
- [receptron/mulmoterminal](https://github.com/receptron/mulmoterminal) — Browser grid to watch several Codex sessions at once.
- [pungme/superagent-desktop](https://github.com/pungme/superagent-desktop) — Open-source macOS desktop app giving Codex and Claude Code a browser to drive, iOS Simulator tools, and a phone companion for remote monitoring.

## Tools & Utilities

- [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) — Turns a codebase plus its docs, schemas, and PDFs into a queryable knowledge graph for agents.
- [colbymchenry/codegraph](https://github.com/colbymchenry/codegraph) — Pre-indexed code knowledge graph that auto-syncs on change; supports Codex.
- [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) — File-based persistent planning for long-running agent tasks.
- [Skill Auditor](https://github.com/22WELTYANG/skill-auditor) — Security scanner for Codex and AI agent skills that detects prompt injection, malicious scripts, credential access, data exfiltration, and supply-chain risks.
- [Skill Sunset](https://github.com/ooocooc/open-skill-sunset) — Local, read-only audit for stale AGENTS.md, CLAUDE.md, and generic SKILL.md instructions.
- [nexu-io/open-design](https://github.com/nexu-io/open-design) — Local-first desktop app that gives a coding agent a design surface to work against.
- [google-labs-code/design.md](https://github.com/google-labs-code/design.md) — `DESIGN.md` spec: describes a visual identity to coding agents, the way AGENTS.md describes a codebase.
- [check-docs](https://github.com/ipaulsmith/check-docs) — Pre-commit check for broken paths in AGENTS.md, CLAUDE.md, and their imported files.
- [LCU](https://github.com/amontlabs/lcu) — Exposes the installed ChatGPT desktop app's computer-use runtime to Codex CLI, Claude Code, and Pi on Apple Silicon macOS and supported X11 Linux systems, with per-app approvals.

## Chinese Resources

- [liyupi/ai-guide](https://github.com/liyupi/ai-guide) — 程序员鱼皮的 AI 资源大全与 Vibe Coding 教程，含 Codex 在内的多种 agent 用法。 `(Chinese)`
- [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) — 通用 AI IDE 账号管理工具，支持 Codex、Copilot、Cursor 等。 `(Chinese)`
- [Wei-Shaw/claude-relay-service](https://github.com/Wei-Shaw/claude-relay-service) — 自建中转服务，统一接入 Claude、OpenAI 等订阅，供本地 agent 使用。 `(Chinese)`

## Related Awesome Lists

> Listed honestly, including the ones that compete with this one. Cross-check them — they cover different slices.

- [hashgraph-online/awesome-codex-plugins](https://github.com/hashgraph-online/awesome-codex-plugins) — Codex plugins, skills, and a plugin registry. The most actively maintained alternative.
- [RoggeOhta/awesome-codex-cli](https://github.com/RoggeOhta/awesome-codex-cli) — 150+ tools across 20 categories. Broadest coverage, but has not been updated since April 2026.
- [Ischca/awesome-agents-md](https://github.com/Ischca/awesome-agents-md) — AGENTS.md-focused.
- [awesomelistsio/awesome-openai](https://github.com/awesomelistsio/awesome-openai) — Broader OpenAI ecosystem, Codex is one slice.

## Community

- [openai/codex Discussions](https://github.com/openai/codex/discussions) — The primary community venue. `(Official)`
- [openai/codex Issues](https://github.com/openai/codex/issues) — Bug reports and feature requests; search before filing. `(Official)`

## Contributing

Pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first — the quality bar is stricter than "it's a link about Codex."

Weekly changes are recorded in [CHANGELOG.md](CHANGELOG.md).

## License

[CC0-1.0](LICENSE) — public domain.
