# Changelog

Weekly updates to this list. Newest first.

Format: additions grouped by section, then removals/fixes, then one line on what was learned that week.

---

## 2026-W52 (2026-12-21)

### Added

- **Multi-Agent & Orchestration** — Prowl, a native macOS terminal that shows which Codex and other coding agent sessions need input or have finished across Git worktrees.

### Notes

- Prowl documents native hooks for detecting when a Codex turn ends in a session launched from an agent profile. The project links returned HTTP 200. No live session was tested during this update.

## 2026-W53 (unreleased)

### Added

- **MCP Servers** — MartLLM, a model marketplace MCP server whose `quote` tool prices a hosted image, video, speech or music call before it runs.

## 2026-W50 (2026-12-07)

### Added

- **Multi-Agent & Orchestration** — Antumi, a desktop workbench that runs an already signed-in Codex CLI in its own Git worktree per task, and delegates to another agent or switches accounts when quota runs out.
- **IDE & Editor Integrations** — Eleven, a desktop app for macOS, Windows, and Linux where an ACP agent such as Codex reads Mach-O, ELF, PE, Android APKs, and GPU kernels in the same window, and proposes renames and byte patches for you to accept.

### Notes

- Verified `https://github.com/flyhero/antumi` returns 200. Apache-2.0. Pushed 2026-12-07. The repo has a Codex adapter, account switching, and usage code under `packages/core/src/agents/codex/`. The English README lists Codex permission modes, plan approval, read-only delegation, scheduling, and account switching, and says each task starts in its own worktree.
- The 2026-11-30 inbox screen still wanted a usage record. This entry was added on request. No Antumi session was run during this sync.
- Verified `https://github.com/Zfinix/eleven` returns 200. Apache-2.0. Created 2026-10-13, pushed 2026-12-13. The README names Codex among ACP agents and says the app serves MCP tools so the agent can open functions, rename, and propose patches. Native code is read through REA, already listed under MCP Servers, or through Rizin. The macOS installer requires Apple Silicon and macOS 14 or later; Windows x64 and Linux x64 builds also exist.
- Added on request from the inbox one-liner. No Eleven session was run during this sync.

## 2026-W49 (2026-11-30)

### Added

- **Skills** — UI UX Pro Max for searching UI patterns and getting layout, palette, and typography suggestions from a project brief.

### Notes

- Verified the upstream Codex installation instructions and ran the bundled Python search from this Codex session for a searchable developer resource directory. It returned a documentation layout, a palette, and typography suggestions. The installed-skill discovery flow was not tested.

## 2026-W45 (2026-11-07)

### Added

- **Skills** — Marketing Skills, a MIT-licensed collection for landing-page copy, SEO audits, paid ads, analytics, and growth, installable in Codex as a plugin.

### Notes

- Added from the local inbox. The note says `seo-audit` and `copywriting` were the skills actually used, for landing-page copy in a Claude session; that session was not re-run in Codex before adding.
- Verified `.codex-plugin/plugin.json` (`marketing-skills`, skills path `./skills/`), the Codex marketplace install instructions, the MIT license, and a push on 2026-11-06. Listed as one collection; the inbox count of 26 skills is stale.
- Optional partner tool integrations can require separate paid data accounts. The skills themselves are MIT-licensed.

## 2026-W43 (2026-10-23)

### Added

- **Skills** — BaoCut's Chinese-language design and design-system workflows for editable UI prototypes, canvases, and brand tokens with Codex.

### Notes

- The inbox excerpt reports improved design results with GPT-6.1 Sol using skills adapted from Claude Design in Artifacts; this is a usage report, not an independently reproduced comparison or a guarantee of model performance.
- Verified BaoCut's Codex integration and built-in `design` / `design-system` skill documentation. These workflows depend on BaoCut's runtime and editor tools; they are not presented as standalone skills or an official Anthropic release. Equivalence to the latest Claude Artifacts version was not verified.
- BaoCut is source-available under its Community License; commercial software redistribution, hosting, and embedding require separate licensing.

## 2026-W42 (2026-10-15)

### Added

- **Hooks & Automation** — codex-plan-ledger, a Stop hook that records Plan-mode decisions in `decisions.json` and flags changed files outside the plan (PR #28).
- **MCP Servers** — REA for reverse engineering app behavior and native binaries.

### Notes

- codex-plan-ledger is an early v0.1 prototype with submitter-reported use; it was not run by the maintainer before merging, and its check compares file lists rather than code.
- REA was added on maintainer-reported use; the specific task was not recorded.
- Declined Tabgent (PR #27): verification was assistant-run rather than human use, and the description was AI-assisted.
- Declined DC Hub (PR #29): data-center site selection is outside this coding list's scope.

## 2026-W41 (2026-10-09)

### Added

- **Clients & Remote Access** — MulmoTerminal for viewing parallel Codex sessions (PR #20), and Superagent for browser and iOS Simulator tools with remote monitoring (PR #21).
- **Skills** — Browser Extension Launch for Chrome extension development, controlled-browser acceptance, release packaging, and store-submission preparation (PR #22).
- **Plugins** — Context Guru, an experimental local proxy for prompt-cache management and optional context trimming (PR #26).
- **Plugins** — Sentry for a hosted MCP connection and read-only issue/event inspection.
- **MCP Servers** — Sentry MCP for OAuth-based error and performance investigation.
- **Tools & Utilities** — LCU for using the installed ChatGPT desktop app's computer-use runtime from Codex CLI and other supported harnesses.

### Removed

- **AGENTS.md** — Removed the Codex team's root instruction-file example from both READMEs because its GitHub URL returns 404.

### Notes

- Processed the local inbox: LCU and Sentry had maintainer-reported use; mf-ai-skills, Emil Kowalski's skills, and OpenSEO remain pending hands-on confirmation and scope review.
- Sentry supplies observability data rather than a guaranteed fix workflow; its hosted MCP uses OAuth, while the bundled read-only script requires `SENTRY_AUTH_TOKEN`. LCU still requires the official ChatGPT desktop app and supports a limited set of platforms and harnesses.
- Added missing Chinese entries for Superagent and Context Guru and aligned the Browser Extension Launch language tags.
- Browser Extension Launch requires an extension-capable controlled browser for acceptance; Context Guru changes user-level provider routing, and context trimming is optional.
- The earlier PR resource review covered documentation, implementation files, and published usage records; those PR resources were not run by the maintainer.

## 2026-W39 (2026-09-24)

### Added

- **Plugins** — Four official development plugins: Build Web Apps, Build iOS Apps, Build macOS Apps, and Build Web Data Visualization.
- **Tools & Utilities** — check-docs, a pre-commit check for stale paths in agent instruction files (merged from PR #17).
- **Clients & Remote Access** — Codex Lookout, a LAN companion for monitoring and steering Codex Desktop tasks (merged from PR #19).

### Notes

- The official plugin entries link to their implementations in `openai/plugins`; Worklittle Jobs was not added because its public repository contains connector manifests and instructions rather than the MCP server implementation, and its job-search use case is outside this coding list's focus.

## 2026-W37 (2026-09-09)

### Added

- **Plugins** — Product Design, OpenAI's Codex plugin for user research synthesis, interactive prototyping, and user-flow reviews.

## 2026-W34 (2026-08-17)

### Added

- **Configuration** — Official CLI customization guide.
- **IDE & Editor Integrations** — Official integrated terminal guide.
- **Cloud & Code Review** — Official GitHub pull-request review guide.
- **Multi-Agent & Orchestration** — Official local-environment and long-running-work guides.

### Notes

- Codex CLI 0.149.0 added the interactive `codex agents` dashboard, `codex queue`, improved `codex doctor` diagnostics, and exact SDK configuration overrides; these remain release-note coverage rather than separate list entries.

## 2026-W33 (2026-08-10)

### Added

- **Getting Started** — Official Linux desktop preview and agent-import guides announced during this week’s Codex updates.

### Notes

- The official changelog also introduced Daybreak Blue and Daybreak Red for approved defensive-security work; it was not added as a standalone resource because it is broader than the current Codex list scope.

## 2026-W32 (2026-08-09)

### Added

- **Configuration** — Official Auto-review guide for routing sandbox-boundary approvals to a separate reviewer agent without expanding permissions.
- **Skills** — Record & Replay for turning demonstrated macOS workflows into reusable skills, with its Computer Use and regional availability limits stated explicitly.
- **Codex SDK & Headless** — Codex App Server documentation for building rich clients around authentication, conversation history, approvals, and streamed agent events.
- **Multi-Agent & Orchestration** — Official Git worktree workflow for isolating parallel Codex desktop chats in the same repository.

### Notes

- Codex 0.147.0 added Auto-review through `--approve-for-me` and removed the deprecated `codex exec --full-auto` flag; use `--sandbox workspace-write` instead.
- Portable Agent Plugins were not added again because the Plugins section already gained the relevant official guides in W31.

## 2026-W31 (2026-08-02)

### Added

- **Plugins** — Official guides for discovering plugins, building and testing installable bundles, and deciding when a workflow should be a skill or a plugin.
- **Configuration** — Official model and reasoning-effort guide for interactive and non-interactive Codex sessions.
- **Hooks & Automation** — `openai/codex-action` for running `codex exec` in GitHub Actions with explicit credentials and permission profiles.
- **Multi-Agent & Orchestration** — Official subagents guide for parallel work and custom agent definitions.

### Fixed

- **Codex SDK & Headless** — Replaced the generic `openai/codex` link for `codex exec` with the dedicated non-interactive-mode documentation.

### Notes

- Codex 0.146.0 added plugin manifests, workspace plugin publishing, more marketplaces, thread forks, and remote Code Mode, making plugins and parallel workflows the highest-value theme for this update.
- For ChatGPT-authenticated Codex sessions, GPT-5.4 and GPT-5.4 mini are scheduled to retire on 2026-08-31; OpenAI recommends GPT-5.6 Terra and GPT-5.6 Luna respectively. API-key-authenticated sessions are not affected by this retirement notice.
- Community candidates were not added because they have not yet passed the repository's hands-on-use bar.

## 2026-W30 (2026-07-21)

### Added

Initial list. 65 entries across 16 sections, all 63 unique URLs verified live on 2026-07-21.

- **Official** — `openai/codex`, docs overview, changelog, CLI reference, security & approvals, prompting guide, `openai/skills`.
- **AGENTS.md** — official docs, `agents.md` spec, the Codex team's own AGENTS.md, `awesome-agents-md`, `agent-rules-books`.
- **Configuration** — `config.toml` reference, `cc-switch`, an article on how the instruction layers resolve.
- **Skills** — official skills catalog and authoring guide, `awesome-codex-skills`, `awesome-agent-skills`, `hallmark`, `microsoft/skills`.
- **MCP** — Codex MCP docs, protocol spec, reference servers, `cursor-talk-to-figma-mcp`, `codeseek`, `notebooklm-mcp`, `codexpro`.
- **Hooks & Automation** — official hooks docs, `ai-setup`, `context-mode`.
- **SDK, IDE, Cloud & Code Review** — official docs for each surface, VS Code extension.
- **Orchestration & clients** — `wshobson/agents`, `agent-orchestrator`, `oh-my-openagent`, `ruflo`, `happy`, `claudecodeui`, `cc-connect`, `AionUi`.
- **Tools** — `graphify`, `codegraph`, `planning-with-files`, `open-design`, `design.md`.
- **Chinese** — `ai-guide`, `cockpit-tools`, `claude-relay-service`.
- **Related lists** — the four competing Codex lists, listed honestly.

### Removed

- **Community** — `r/OpenAI`. Not a Codex-specific venue; it was included to pad the section, which is exactly what rule 1 in [CONTRIBUTING.md](CONTRIBUTING.md) exists to prevent. Removed the same day it shipped.

### Notes

- OpenAI's Codex docs moved from `developers.openai.com/codex/*` to `learn.chatgpt.com/docs/*`. The old URLs still 301, but this list uses the resolved canonical URLs so the link checker stays honest.
- Codex now has first-class **Hooks** and **Skills** docs. Both are new enough that community tooling around them is thin — likely the highest-value area to cover in the coming weeks.
- Seeded entries were verified for liveness and relevance, not personally road-tested. Entries will be pruned as they get real use. The "someone used it" bar in [CONTRIBUTING.md](CONTRIBUTING.md) applies from W31 onward.
