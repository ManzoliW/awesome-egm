# Awesome EGM [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of plugins, ports, skills, tools and reading material for Google's **Elephant-Goldfish Model (EGM)**, the spec-driven, design-first workflow for AI coding agents.
>
> *Design with an elephant. Review with a goldfish.*

<p align="center">🐘 + 🐟</p>

**What is EGM?** EGM is not a language model. It is a set of skills and reviewer personas that sit on top of the coding agent you already use (Claude Code, Codex, Antigravity, Gemini CLI, Copilot and others). It separates three roles:

| Role            | Has access to                                                                 | Job                                                                               |
| --------------- | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| 🐘 **Elephant** | Full project context and the whole design conversation                        | Interviews you, explores the problem, drafts the spec. Writes no production code. |
| 🐟 **Goldfish** | Only the spec and the files it references, with no memory of the conversation | Reviews the spec fresh to expose unstated assumptions, gaps and blind spots.      |
| 🧑 **You**      | Product goals, constraints and the review findings                            | Make the architectural trade-offs and approve the spec before implementation.     |

## Contents

- [Official](#official)
- [Ports and Adapters](#ports-and-adapters)
  - [Claude Code](#claude-code)
  - [GitHub Copilot](#github-copilot)
  - [Cursor](#cursor)
  - [Gemini CLI and Antigravity](#gemini-cli-and-antigravity)
  - [OpenCode](#opencode)
  - [Pi Coding Agent](#pi-coding-agent)
  - [Mistral Vibe](#mistral-vibe)
  - [Kimi Code CLI](#kimi-code-cli)
  - [DeepSeek Harness](#deepseek-harness)
  - [Hermes Agent](#hermes-agent)
  - [Other Harnesses and Installers](#other-harnesses-and-installers)
- [Independent Implementations and Skill Packs](#independent-implementations-and-skill-packs)
- [Forks and Extended Workflows](#forks-and-extended-workflows)
- [Bundles and Skill Stacks](#bundles-and-skill-stacks)
- [Spec-Driven Development Integrations](#spec-driven-development-integrations)
- [Tools and Utilities](#tools-and-utilities)
- [Domain-Specific Applications](#domain-specific-applications)
- [Inspired by EGM](#inspired-by-egm)
- [Learning Resources](#learning-resources)
  - [Origins](#origins)
  - [Articles and Guides](#articles-and-guides)
  - [News Coverage](#news-coverage)
  - [Videos](#videos)
  - [Courses and Exercises](#courses-and-exercises)
  - [Demos and Explainers](#demos-and-explainers)
  - [Limitations and Critiques](#limitations-and-critiques)
- [Community](#community)
- [Related Concepts](#related-concepts)
- [Related Awesome Lists](#related-awesome-lists)

---

## Official

- [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) - Google's open-source plugin for designing and reviewing software with agents (Apache-2.0). It supports Claude Code, Claude Cowork, Codex, ChatGPT desktop, Antigravity, Cursor, Gemini, OpenCode, Copilot and Muse, with experimental support for Windsurf (now Devin Desktop).
  - [egm.dev](https://egm.dev) - Project website.
  - [Getting started](https://github.com/google/elephant-goldfish-model/blob/main/docs/getting_started.md) - First run, from brainstorm to approved spec.
  - [60-second review on existing code](https://github.com/google/elephant-goldfish-model#try-a-60-second-review-on-existing-code) - Quickstart for brownfield projects: review existing docs and check documentation drift.
  - [Harness guide](https://github.com/google/elephant-goldfish-model/blob/main/docs/harnesses.md) - Setup notes for each supported agent.
  - [Architecture](https://github.com/google/elephant-goldfish-model/blob/main/docs/designs/architecture.md) - EGM lifecycle and system design.
  - [Review pipeline design](https://github.com/google/elephant-goldfish-model/blob/main/docs/designs/review.md) - How the five review stages, eight reviewer personas and the synthesizer work.
  - [Windsurf support design](https://github.com/google/elephant-goldfish-model/blob/main/docs/designs/windsurf_support.md) - Experimental Windsurf (Devin Desktop) adapter and its recorded test evidence.
  - [FAQ](https://github.com/google/elephant-goldfish-model/blob/main/docs/faq.md) - Alternatives, review bottlenecks, velocity and other common questions.
  - [Muse integration](https://github.com/google/elephant-goldfish-model/blob/main/docs/muse.md) - Installing and running EGM in Muse.
  - [Releases](https://github.com/google/elephant-goldfish-model/releases) - Version history and changelogs. The latest release is v0.2.0 (Dec 4, 2026), which adds `egm-lite` to every package and an `egm-in-chat` skill for ChatGPT that needs no shell or repository.
  - [ChatGPT plugin listing](https://chatgpt.com/plugins/plugins_6aeb90f47ec88191a3c107e01d3eb357) - Published EGM plugin for the ChatGPT and Codex desktop apps.
- [Introducing the Elephant-Goldfish Model plugin](https://opensource.googleblog.com/2026/10/introducing-elephant-goldfish-model-plugin.html) - Google Open Source Blog launch post (Oct 22, 2026).

**Built-in skills**

| Skill              | What it does                                                                                                   |
| ------------------ | -------------------------------------------------------------------------------------------------------------- |
| `egm-brainstorm`   | Tests an idea under a no-code rule and writes `concepts_brief.md`.                                             |
| `egm-draft`        | Turns the brief or notes into a design document, `design_draft.md`.                                            |
| `egm-review`       | Runs a five-stage review with fresh Goldfish agents.                                                           |
| `egm-resolve`      | Works through the review findings and agrees on changes.                                                       |
| `egm-review-loop`  | Runs a chosen group of reviewers against chosen standards. Works for any document type.                        |
| `egm-bootstrap`    | Creates or updates design docs for an existing codebase.                                                       |
| `egm-drift-report` | Compares checked-in docs with the current source code.                                                         |
| `egm-lite`         | Quick 5-step flow for small changes, spec revisions, refactors and bug fixes. On `main`, not yet in a release. |

**Quick install**

```bash
# Claude Code
claude plugin marketplace add google/elephant-goldfish-model
claude plugin install egm@egm

# Codex
codex plugin marketplace add google/elephant-goldfish-model
codex plugin add egm@egm

# Antigravity CLI (in the Antigravity App or VS Code extension, run /plugin)
agy plugin install https://github.com/google/elephant-goldfish-model

# Muse (installs from a local clone)
git clone https://github.com/google/elephant-goldfish-model.git
muse plugins install ./elephant-goldfish-model --scope user
muse plugins approve egm
```

On the ChatGPT or Codex desktop app, install the published plugin listing linked above. Cursor can install it from its marketplace catalog. For Claude Cowork, ChatGPT Work, Cursor, Gemini CLI, OpenCode, Copilot and the experimental Windsurf (Devin) adapter, follow the harness guide linked above. In Claude Code and Antigravity, skills use the `/egm:` prefix, for example `/egm:egm-brainstorm`.

> ⚠️ Brainstorm and review need an agent that can start fresh subagents. A review that runs in the same context "is not a Goldfish review", so EGM stops instead.

## Ports and Adapters

Community projects that bring EGM to other agents and harnesses. Unless a project says otherwise, it is unofficial.

### Claude Code

- [kurcontko/egm-claude-code](https://github.com/kurcontko/egm-claude-code) - Claude Code plugin for spec-driven development with isolated Goldfish reviews.
- [Raj9914/elephant-goldfish](https://github.com/Raj9914/elephant-goldfish) - Fresh-context subagents check your bug diagnosis, design doc and diff before you commit. Works with Claude Code, Codex and Gemini CLI.
- [techpeerPat/elephant-goldfish-skills](https://github.com/techpeerPat/elephant-goldfish-skills) - Design-first Elephant and Goldfish skills for Antigravity and Claude Code.

### GitHub Copilot

- [vt-bg/egm-copilot](https://github.com/vt-bg/egm-copilot) - Installs EGM into Copilot with 7 skills and 9 zero-context Goldfish reviewer agents, for JetBrains IDEs, VS Code and Copilot CLI.
- [jheo4/elephant-goldfish-copilot](https://github.com/jheo4/elephant-goldfish-copilot) - EGM template for Copilot in VS Code, with zero-context review, no-code gates and extensible packs.
- [EdneiMonteiro/elephant-gun](https://github.com/EdneiMonteiro/elephant-gun) - 🇧🇷 Design and review workflows for GitHub Copilot CLI, independently derived from EGM.

### Cursor

- [jhincapie/egm-cursor](https://github.com/jhincapie/egm-cursor) - Unofficial Cursor port of the EGM skills.

### Gemini CLI and Antigravity

- [therealr2d2/elephant-goldfish-workflow-skill](https://github.com/therealr2d2/elephant-goldfish-workflow-skill) - Native Gemini CLI skill with a stateless Goldfish that runs in a sandbox and an adversarial reviewer. Also tuned for Antigravity.
- [toniette/egm-conductor](https://github.com/toniette/egm-conductor) - Antigravity plugin on top of the official one that routes plain-language prompts to the right EGM skills.

### OpenCode

- [AzadKshitij/opencode-egm](https://github.com/AzadKshitij/opencode-egm) - OpenCode V2 adapter that bundles the EGM skills and reviewer personas into one self-contained package.
- [xMasterSolidx/opencode-egm](https://github.com/xMasterSolidx/opencode-egm) - Fork of AzadKshitij/opencode-egm resynced to upstream, with `egm-lite`, the newer reviewer persona and fixes for leftover host-specific wording.
- [oli-nelson/EGM-OpenCode-V2](https://github.com/oli-nelson/EGM-OpenCode-V2) - Experimental OpenCode V2 plugin with the `egm` agent, read-only reviewers, skills and commands.
- [notsatyarth/opencode-egm](https://github.com/notsatyarth/opencode-egm) - EGM plugin for OpenCode v2.
- [jope35/opencode-egm](https://github.com/jope35/opencode-egm) - OpenCode plugin for the Elephant-Goldfish Model.
- [MaxiGP0/egm-opencode](https://github.com/MaxiGP0/egm-opencode) - Unofficial OpenCode V2 adapter that ships a pinned copy of the upstream skills. README in English and Spanish.
- [sphinxcorp/opencode-egm](https://github.com/sphinxcorp/opencode-egm) - OpenCode V2 plugin with an `egm` orchestrator agent, eight read-only Goldfish reviewers and seven slash commands.
- [JoCGM09/egm-es-opencode](https://github.com/JoCGM09/egm-es-opencode) - 🇪🇸 Minimal Spanish version for OpenCode with four Goldfish reviewers: architecture, UX/UI, security and tests.
- [almazid-shisir/opencode-egm](https://github.com/almazid-shisir/opencode-egm) - Unofficial OpenCode V2 plugin with vendored upstream skills and fresh-context Goldfish reviewers, installed with one `opencode plugin add` command.

### Pi Coding Agent

- [sdsheeks/pi-egm](https://github.com/sdsheeks/pi-egm) - EGM for pi: design with context, review with fresh-context Goldfish reviewers.
- [nsanta/pi-elephant-goldfish](https://github.com/nsanta/pi-elephant-goldfish) - A deep-context Elephant drafts specs and zero-context Goldfish stress-test them.
- [thesawdawg/pi-egm](https://github.com/thesawdawg/pi-egm) - Pi-compatible plugin built from the Google repo.
- [summerjch/pi-egm-design-review](https://github.com/summerjch/pi-egm-design-review) - EGM-inspired design review for Pi: five snapshot-only reviewers with no file, shell or delegation tools.
- [asolis87/gentle-goldfish](https://github.com/asolis87/gentle-goldfish) - Fresh-context review skills for Pi and Gentle Shell: comprehension, zoom-out and spec drift reports.
- [luisdamora/pi-elephant-goldfish-model](https://github.com/luisdamora/pi-elephant-goldfish-model) - Community Pi package: your Pi session is the Elephant and fresh subagents act as Goldfish reviewers.
- [sphinxcorp/pi-egm](https://github.com/sphinxcorp/pi-egm) - Pi package with an orchestrator that dispatches isolated reviewer personas and synthesizes their findings.
- [jlorenzo681/thinkrail-egm](https://github.com/jlorenzo681/thinkrail-egm) - EGM reviews for ThinkRail, built on pi: Goldfish run in fresh, read-only child sessions, with review, review loop, resolve and drift report commands.
- [Uwith/egm-omp](https://github.com/Uwith/egm-omp) - 🇨🇳 Unofficial Oh My Pi (`omp`) mirror that tracks upstream and auto-patches it to install with `omp plugin install`, leaving the skill text unchanged.
- [letitbevi/pi-egm](https://github.com/letitbevi/pi-egm) - Pi package with the eight upstream skills and an `egm_review` tool for fresh, read-only reviewers that works alongside any existing `subagent` tool. Published on npm as `pi-egm`.
- [dei03236/pi-egm](https://github.com/dei03236/pi-egm) - Pi extension kept in sync with upstream v0.2.0 personas. Reviewers run as in-memory sessions with no chat history, and no separate subagent extension is needed. Published on npm as `@tklu/pi-egm`.

### Mistral Vibe

- [Nosenzor/elephant-goldfish-vibe](https://github.com/Nosenzor/elephant-goldfish-vibe) - Standalone Agent Plugins 1.0 package that ports EGM to Mistral Vibe, with `/egm:*` skills and fresh-context Goldfish subagents.

### Kimi Code CLI

- [mnshkv/egm-kimi](https://github.com/mnshkv/egm-kimi) - Kimi Code CLI port of the official plugin: the main session is the Elephant and fresh-context subagents review as Goldfish.

### DeepSeek Harness

- [dryw/dsh-egm](https://github.com/dryw/dsh-egm) - EGM for DeepSeek Harness, published on npm as `dsh-egm`. A context-rich session drafts the spec and fresh read-only agents review it.
- [DSH-Extensions-list/dsh-elephant-goldfish-model](https://github.com/DSH-Extensions-list/dsh-elephant-goldfish-model) - Standalone EGM skills and fresh-context review workflows, installable from the DSH Plugin Hub as a `.tgz` release.
- [dannielcordeiro/dsh-egm](https://github.com/dannielcordeiro/dsh-egm) - Upstream EGM unchanged, plus per-role model routing and a live run view in the terminal and the browser.
- [marcelosf80/dsh-elephant-goldfish](https://github.com/marcelosf80/dsh-elephant-goldfish) - EGM skills as an installable DeepSeek Harness bundle.
- [uzair-suria/dsh-egm](https://github.com/uzair-suria/dsh-egm) - EGM workflows as DSH skills and Agent Presets, generated from the upstream repo.
- [643048695/dsh-egm](https://github.com/643048695/dsh-egm) - Design-review gate for DSH: the Elephant drafts, zero-context Goldfish attack the draft, and you approve.
- [mulqizamzam/dsh-elephant-goldfish-model](https://github.com/mulqizamzam/dsh-elephant-goldfish-model) - 🇮🇩 DeepSeek Harness plugin that brings the EGM workflows to DSH, with an Indonesian README.
- [xMasterSolidx/egm-dsh](https://github.com/xMasterSolidx/egm-dsh) - DeepSeek Harness port with all eight upstream skills, including `egm-lite`, ten reviewer personas and a read-only Goldfish reviewer.
- [Julioalbertotc/Egm_en_deepseek_harness](https://github.com/Julioalbertotc/Egm_en_deepseek_harness) - 🇲🇽 Guide to installing the official EGM plugin in DeepSeek Harness, in Spanish.

### Hermes Agent

- [willbohn/hermes-egm](https://github.com/willbohn/hermes-egm) - Design reviews for Hermes Agent, with fresh-context, tool-free reviewers and checked citations.
- [Carlosdev-cod/HermesFish](https://github.com/Carlosdev-cod/HermesFish) - 🇪🇸 Hermes Agent plugin for design, review and drift detection. Also targets Claude Code, Codex and Antigravity.
- [raffieeey/egm-hermes](https://github.com/raffieeey/egm-hermes) - Hermes Agent port with all eight skills, ten reviewer personas and five document standards, with the review pipeline built into the plugin.
- [Olewol/hermes-egm](https://github.com/Olewol/hermes-egm) - One small Hermes Agent skill, autonomous by default, that stops agents from working from stale plans, keeps plan status tags up to date and runs fresh-context reviews. Works with Hermes Kanban cards.

### Other Harnesses and Installers

- [yathamsriram243-blip/egm-universal-agent](https://github.com/yathamsriram243-blip/egm-universal-agent) - Universal EGM skills, slash commands and review subagents, with cross-agent adapters and automated validation.
- [sufiyan-sabeel/indus-egm](https://github.com/sufiyan-sabeel/indus-egm) - Rust CLI and library, installable with cargo, that embeds the EGM bundle and installs it into a coding agent.
- [Jehu/bb-elephant-goldfish](https://github.com/Jehu/bb-elephant-goldfish) - EGM for BB.
- [Semdok/semdok-egm](https://github.com/Semdok/semdok-egm) - Plan features before coding: brainstorm, draft a design, and review it with fresh-context reviewers.
- [sntxrr/swamp-egm](https://github.com/sntxrr/swamp-egm) - Runs EGM design-doc review, drift reports and finding resolution as headless swamp workflows (`@sntxrr/egm`).
- [mcorreiam/egm-herdr](https://github.com/mcorreiam/egm-herdr) - 🇧🇷 Adapter for the Herdr terminal multiplexer. Goldfish reviewers run as fresh panes with OpenCode and Antigravity, with a model matrix per role.
- [a1computerinc2026/rea-goldfish-android-arm64](https://github.com/a1computerinc2026/rea-goldfish-android-arm64) - Runs EGM, together with a reverse-engineering toolkit, on an Android arm64 phone through Termux.
- [garrettparris/paseo-swarm-board](https://github.com/garrettparris/paseo-swarm-board) - Paseo plugin: plan with EGM, then run a team of agents on a shared board with a model per role and independent verification.
- [davindakhrisna/modular-egm](https://github.com/davindakhrisna/modular-egm) - Drop-in EGM harness for Codex, Claude Code and Antigravity. A launcher opens a Nix devShell with Playwright MCP and AST search tools, adds the EGM rules to `AGENTS.md` for the session only, and assigns a cheaper model tier to lighter reviewers.

## Independent Implementations and Skill Packs

Takes on the Elephant/Goldfish pattern that don't depend on Google's plugin.

- [vshvedov/elephant-goldfish](https://github.com/vshvedov/elephant-goldfish) - Reusable workflow for Claude Code, Codex and Gemini CLI. It covers brainstorming, features, bug fixes and code review. The most-starred community project as of November 2026.
- [marcus-darden/egm](https://github.com/marcus-darden/egm) - EGM as Agent Skills: design-first skills, a fresh-context doc review, guarded implementation and a strict code review.
- [donchummar/elephant-goldfish-skill](https://github.com/donchummar/elephant-goldfish-skill) - Agent skill for Claude Code, Codex or Gemini CLI that makes the AI write a design doc, then has zero-context agents prove it is buildable before implementation starts.
- [samsauhard/elephant-goldfish-harness](https://github.com/samsauhard/elephant-goldfish-harness) - Python agent harness with isolated design reviewers, bounded retries, trace logs and reproducible evaluation fixtures.
- [ldsAS/elephant-goldfish-skill](https://github.com/ldsAS/elephant-goldfish-skill) - 🇹🇼 Tool-neutral agent skill with four-role separation, CUJ-driven development and objective validation scripts. Works with Claude Code, Antigravity and Cursor.
- [Sam-Si/skills](https://github.com/Sam-Si/skills) - MIT-licensed agent skills collection whose first skill is EGM.
- [Fallenstedt/refined-elephant-goldfish](https://github.com/Fallenstedt/refined-elephant-goldfish) - Skills that help you understand the problem before you build a solution.
- [chienweiluo/eg-skills](https://github.com/chienweiluo/eg-skills) - A personal Elephant/Goldfish engineering workflow.
- [Demon1110/egm-elephant-goldfish-review](https://github.com/Demon1110/egm-elephant-goldfish-review) - 🇨🇳 Design-review workflow skill with a zero-context, read-only Goldfish, for system designs, requirements and product plans.
- [kellymarvelsa/revision-pez-dorado](https://github.com/kellymarvelsa/revision-pez-dorado) - 🇪🇸 Claude Code skill that reviews specs against code, and standalone documents, with zero-context subagents.
- [fishtvlvoe/skill-egm](https://github.com/fishtvlvoe/skill-egm) - 🇹🇼 Single-file EGM skill in Traditional Chinese, covering the Elephant and Goldfish roles and a five-stage Goldfish review.

## Forks and Extended Workflows

- [gsVAM/SuperEGM](https://github.com/gsVAM/SuperEGM) - Merges superpowers and EGM into one Claude Code plugin: brainstorm, spec review, plan and more.
- [debashisn94/egm-aios](https://github.com/debashisn94/egm-aios) - Claude Code fork with Sonnet reviewers, approve-before-spawn and auto-routing.
- [bhubbard/elephant-goldfish-model-rs](https://github.com/bhubbard/elephant-goldfish-model-rs) - Copy of the official plugin that adds native Rust `egm` and `goldfish` CLIs.
- [prakash-eng615/egm-superpowers-integration](https://github.com/prakash-eng615/egm-superpowers-integration) - Hands an approved EGM design to Obra Superpowers' `writing-plans` with reusable handoff prompts, without modifying either. Includes a Spring PetClinic case study.
- [pyojeonglim/ai-design-review-ko](https://github.com/pyojeonglim/ai-design-review-ko) - 🇰🇷 Korean translation and localization of the official plugin, for Claude Code, Codex, Cursor and Antigravity.

## Bundles and Skill Stacks

Projects that ship EGM next to other skill packs so you install everything at once.

- [claudemods/context-forge](https://github.com/claudemods/context-forge) - One Claude Code plugin with 21 skills, including the EGM design and review skills, behind a single `/context-forge:forge` router.
- [thanhNt16/omp-precision-stack](https://github.com/thanhNt16/omp-precision-stack) - One-command installer for Oh My Pi that symlinks the vshvedov Elephant/Goldfish skills alongside Matt Pocock's skills, pstack and Superpowers.
- [Ralphsik/quality-engine](https://github.com/Ralphsik/quality-engine) - Five-skill suite for Antigravity, Claude Code, Gemini CLI and Codex that combines EGM spec review with Superpowers discipline, plus pre-production audits checked by zero-memory Goldfish.

## Spec-Driven Development Integrations

EGM combined with other spec-driven development (SDD) frameworks.

- [lutfi-zain/openspec-schema-egm](https://github.com/lutfi-zain/openspec-schema-egm) - EGM as a schema for [OpenSpec](https://github.com/Fission-AI/OpenSpec), published on npm as `openspec-schema-egm`.
- [vanguard-lint/vanguard-spec](https://github.com/vanguard-lint/vanguard-spec) - Spec verification harness, designed around EGM, that locks down architectural invariants before code is written and shows when specs go stale.
- [rariasdev/architechai-plugin](https://github.com/rariasdev/architechai-plugin) - 🇪🇸 Claude Code plugin that interviews you like a senior architect, writes a phased plan and turns it into a kanban of EGM-based prompts.
- [jamartif/speckfish](https://github.com/jamartif/speckfish) - Headless Spec Kit and EGM orchestrator over the claude, copilot and codex CLIs, with per-run artifacts, a machine-readable verdict and exit codes for CI.
- [schmouli/ai-sdlc](https://github.com/schmouli/ai-sdlc) - AI development lifecycle toolkit that combines Spec Kit, EGM and a knowledge graph, with telemetry for each PR and a dashboard.
- [destor/egm-openspec](https://github.com/destor/egm-openspec) - OpenSpec skills: fresh-context reviewers check the spec, then each task runs through a coder, reviewer and approval gate. Mainly targets Copilot.
- [macndesign/egm-openspec](https://github.com/macndesign/egm-openspec) - 🇧🇷 Claude Code prototype where OpenSpec is the only source of truth and EGM reviewers only review, with per-project language settings.
- [ksachdeva/spec-kit-extensions](https://github.com/ksachdeva/spec-kit-extensions) - EGM as a [Spec Kit](https://github.com/github/spec-kit) extension with `speckit.egm.*` commands, plus an optional OpenCode subagent preset.
- [Royal2005-coder/oh-my-anti](https://github.com/Royal2005-coder/oh-my-anti) - Antigravity (`agy`) harness that combines Spec Kit commands with the EGM skills, reviewer personas and document standards, plus a task ledger.
- [subhash-arabhi/bridge-spec](https://github.com/subhash-arabhi/bridge-spec) - One skill for Claude Code and Cursor: OpenSpec decides what to build, trimmed Superpowers methods decide how, and EGM is used only for very large designs.

## Tools and Utilities

- [@rizkiaprita/egm](https://www.npmjs.com/package/@rizkiaprita/egm) - npm package for drafting specs, reviewing designs and checking implementation drift.
- [Dimoncelli/cold-jury](https://github.com/Dimoncelli/cold-jury) - Zero-dependency Node.js CLI with a cross-CLI review gate inspired by EGM. It runs sterile, hostile reviews to catch bugs the authoring agent would agree with.
- [arcobaleno64/seven-sec](https://github.com/arcobaleno64/seven-sec) - Stateless pre-commit git-diff gate. A zero-context Goldfish reviewer (Antigravity or Codex) blocks bugs, security issues and drift.
- [msp-blip/egm-knoepfe](https://github.com/msp-blip/egm-knoepfe) - 🇩🇪 Button bar above the Claude Code input for the EGM commands, with an explanation on hover.
- [arm-pz/economize-swarm](https://github.com/arm-pz/economize-swarm) - Agent skill that pins Goldfish reviewers to cheaper models (`haiku`, `flash`) at low effort, shares one context packet between them, and reports the saving after each run.
- [shawermun/egm-review-loop-auto](https://github.com/shawermun/egm-review-loop-auto) - 🇷🇺 Agent skill that runs `egm-review-loop` unattended in isolated Git worktrees: it applies fixes, runs the tests, rolls back failures and stops when the review is clean. Set up for Antigravity by default.

## Domain-Specific Applications

EGM applied outside ordinary software specs, often through `egm-review-loop` with custom reviewers.

- [OzaLabCP/talk-elephants-goldfish](https://github.com/OzaLabCP/talk-elephants-goldfish) - 🎤 Plan and review talks and lectures. Fresh reviewers check what an audience can follow and where it needs more context.
- [casali10/egm-campaign](https://github.com/casali10/egm-campaign) - 🎲 Tabletop RPG campaign prep in eight steps, checked by Goldfish reviewers. Claude Code plugin.
- [bmtrnavsky/spec-driven-data-analysis](https://github.com/bmtrnavsky/spec-driven-data-analysis) - 📊 Data analysis plugin for Hermes with locked specs, a sealed kernel, Goldfish review and provenance on every report.
- [GitGudAK/egm-eyewear-reviewers](https://github.com/GitGudAK/egm-eyewear-reviewers) - 👓 Specialist reviewer prompts for eyewear design.
- [ai-summer2025/google-egm-clinical-protocol-designer](https://github.com/ai-summer2025/google-egm-clinical-protocol-designer) - 🏥 Adversarial review loop for clinical trial protocol design, in pure Python with no paid APIs.
- [ai-summer2025/hedis-care-gap-agent](https://github.com/ai-summer2025/hedis-care-gap-agent) - 🏥 HEDIS care-gap closure agent with EGM adversarial review.
- [siriani/elephant-referee-model](https://github.com/siriani/elephant-referee-model) - 🔬 Write research with an Elephant and have zero-context Goldfish referee it, like peer review for scientific work.
- [linuxsunil/id-spec-studio](https://github.com/linuxsunil/id-spec-studio) - 🎓 Course design pipeline for instructional designers: brainstorm, draft, then four parallel Goldfish reviewers lock the spec.
- [Meddelin/egm-product](https://github.com/Meddelin/egm-product) - 📋 EGM for product managers: repo and metric discovery, cross-functional reality checks and PRDs grounded in the actual stack.
- [irihit/prd-agent-plugin](https://github.com/irihit/prd-agent-plugin) - 📝 EGM for product requirements documents, as Agent Skills and a Claude Code plugin, with Goldfish reviews against an ISO/IEC/IEEE 29148 checklist.
- [Amz34/wire-pid-kg](https://github.com/Amz34/wire-pid-kg) - 🏭 Turns P&ID process diagrams into a queryable knowledge graph. An Elephant extracts and a zero-context Goldfish swarm reviews.
- [scottbrowncpa-creator/ci-public](https://github.com/scottbrowncpa-creator/ci-public) - 🏫 Claude Code plugin with plain-language writing skills and blind Goldfish reviewers for school finance work. Three agents are adapted from EGM.
- [PaulBratslavsky/strapi-product-egm](https://github.com/PaulBratslavsky/strapi-product-egm) - Plan a Strapi product. Adds fresh-context reviews to the strapi-product-builder interview.
- [FRHub/Zigrate](https://github.com/FRHub/Zigrate) - ⚡ Skill and Python CLI that plans migrations of measured hot code to Zig and WASM, gated by Goldfish verdicts and size and memory budgets.

## Inspired by EGM

Projects that build on the fresh-context review idea and add their own roles or loops.

- [sherol/squirrels](https://github.com/sherol/squirrels) - Adds Squirrels to the pattern: bounded, autonomous delegates that forage, cache findings and report back. Runs on top of the official plugin or vshvedov/elephant-goldfish.
- [paulpriyam/spec2pr](https://github.com/paulpriyam/spec2pr) - Claude Code plugin that takes a ticket or idea to a reviewed, tested PR: Spec Kit spec, zero-context spec test, agent team, checks in the real app and a live dashboard.
- [jheo4/simple-agentic-workflow](https://github.com/jheo4/simple-agentic-workflow) - Lightweight `/saw-*` skills with isolated Goldfish subagents for small, verified diffs and read-only PR triage. Verified on Antigravity, Copilot and Claude Code.
- [Beovulfo/herd-sdlc](https://github.com/Beovulfo/herd-sdlc) - Autopilot Claude Code plugin that uses EGM's Goldfish agents to review medium and high risk changes, and documents the gaps found running EGM unattended.
- [shubhmjain30/dev-forge](https://github.com/shubhmjain30/dev-forge) - Four-stage pipeline for Claude Code and Antigravity: Elephant architect, parallel builds in worktrees, blind QA and two Goldfish code reviewers.
- [roomi-fields/roomis-grillhouse](https://github.com/roomi-fields/roomis-grillhouse) - Claude Code framework where a "grill" settles the architecture, then fresh agents write tests and code and review them.
- [Mgabr90/autonomous-delivery](https://github.com/Mgabr90/autonomous-delivery) - Autonomous plan, design-review, build, review and fix loop with fresh-eyes review and an independent gate.
- [asteria-core/biome](https://github.com/asteria-core/biome) - Multi-agent software engineering ecosystem with Elephant, Goldfish, Beaver and Woodpecker roles.
- [saibhaskerraju/software-factory](https://github.com/saibhaskerraju/software-factory) - Starts where EGM stops: an approved EGM spec goes through planner, tester, coder and reviewer subagents in Claude Code and ends as a pull request.
- [raphaelbalbinot/aegis-harness](https://github.com/raphaelbalbinot/aegis-harness) - Multi-agent harness with two cold Goldfish gates, one on the plan and one on the diff. A commit hook blocks commits until a fresh-context review is verified.
- [AdventurersDev/delegate-executors](https://github.com/AdventurersDev/delegate-executors) - Claude skill that plans and hands coding to the Codex and Antigravity CLIs. A fresh run from the other vendor then reviews the result as a Goldfish.
- [takboo/prod-skills](https://github.com/takboo/prod-skills) - Agent Skills for long-lived production repos. Authoritative docs are written for a zero-history Goldfish reader, and the skills add drift checks and isolated external reviews.
- [weslien/dsh-bvp](https://github.com/weslien/dsh-bvp) - DeepSeek Harness plugins for a single request loop: triage, split into a task graph, dispatch to Elephant and Goldfish models, run code in a gVisor sandbox and verify against the original request.
- [Chris-Blesson/to-me-my-agents](https://github.com/Chris-Blesson/to-me-my-agents) - Claude Code skill for big jobs: it splits the work into self-contained parts for Goldfish subagents on right-sized models, then the Elephant merges and verifies one answer.
- [Z4uR5d/agy_swarm_long](https://github.com/Z4uR5d/agy_swarm_long) - Long-running build harness for Antigravity `/swarm` with planner, generator and fresh evaluator agents. It can run headless Goldfish audits from the EGM plugin before each round's contract is locked.
- [pactumnigrum/elyon-egregore-framework](https://github.com/pactumnigrum/elyon-egregore-framework) - 🇧🇷 Tool-agnostic method for agentic development: feature, constraint, spec, test, with the project's memory in versioned files and a Goldfish review of the spec before code.

## Learning Resources

### Origins

- [Elephants, Goldfish, and the New Golden Age of Software Engineering](https://medium.com/@drensin/elephants-goldfish-and-the-new-golden-age-of-software-engineering-c33641a48874) - Dave Rensin's original essay.
- [Google Research publication page](https://research.google/pubs/elephants-goldfish-and-the-new-golden-age-of-software-engineering/) - The essay as a Google Research paper.
- [ChocoTrail/elephant_goldfish](https://github.com/ChocoTrail/elephant_goldfish) - Summary of Rensin's essay.

### Articles and Guides

- [Elephant-Goldfish Design Review](https://agentpatterns.ai/patterns/multi-agent/elephant-goldfish-design-review/) - Agent Patterns entry that maps each claim to the repo source.
- [Google's Elephant-Goldfish Model: Review the Plan Before Code](https://wavect.io/blog/elephant-goldfish-model-design-review/) - Wavect deep dive on the five review stages, limits and a team pilot. Also available in [DE](https://wavect.io/de/blog/elephant-goldfish-model-design-review/), [ES](https://wavect.io/es/blog/elephant-goldfish-model-design-review/) and [ZH](https://wavect.io/zh/blog/elephant-goldfish-model-design-review/).
- [Google's Elephant Goldfish Model (EGM): What It Is and How It Works](https://www.mindstudio.ai/blog/google-elephant-goldfish-model-egm/) - MindStudio explainer.
- [Google's Elephant-Goldfish Method for AI Design Reviews](https://www.digitalapplied.com/blog/google-elephant-goldfish-agent-design-review) - Digital Applied overview.
- [Elephant-Goldfish Model (EGM): the free Google plugin that makes AI coding agents design first](https://aicon-hub.github.io/posts/egm-elephant-goldfish-model-google-open-source-spec-driven-development-plugin-guide.html) - AIcon Hub guide to spec-driven development with the plugin.
- [Google's Elephant-Goldfish Model: Let a Forgetful AI Check Your Plan Before You Build It](https://medium.com/@vinayanand2/googles-elephant-goldfish-model-let-a-forgetful-ai-check-your-plan-before-you-build-it-5ebc6baa52fd) - Medium introduction.
- [Google's Elephant-Goldfish plugin: 5 stages of fresh-context review and 3 catches](https://dev.to/piekwerk/googles-elephant-goldfish-plugin-5-stages-of-fresh-context-review-before-your-agent-writes-code-20e0) - DEV Community hands-on write-up with real review findings.
- [Google Elephant-Goldfish Plugin: Install and Use EGM](https://freakyjolly.com/google-elephant-goldfish-plugin-guide/) - FreakyJolly install and usage guide.
- [An elephant, a goldfish, and in my case a nameless main context](https://geerttheys.substack.com/p/an-elephant-a-goldfish-and-in-my) - Geert Theys on applying the pattern in practice.
- [Google's Open-Source Elephant-Goldfish Model (EGM) for AI Agents](https://logic42.ai/articles/google-elephant-goldfish-model-open-source-ai-agents) - Logic42 overview, with a comparison to Spec Kit and Kiro.
- [Elephant-Goldfish Model: reviewers with no memory check your AI's design](https://senn-tech.com/en/blog/elephant-goldfish-model-google-design-review) - Senn Tech explainer.
- [Google's Elephant-Goldfish Model: Spec Before Code](https://byteiota.com/googles-elephant-goldfish-model-spec-before-code/) - Overview from byteiota.
- [elephant-goldfish-model: software design review](https://gittested.com/reviews/elephant-goldfish-model/) - GitTested structured tool review, with an "Adopt" verdict.
- [Design Like an Elephant, Review Like a Goldfish](https://medium.com/data-science-in-your-pocket/design-like-an-elephant-review-like-a-goldfish-googles-new-way-to-build-software-with-ai-90e2c88d1079) - Data Science in Your Pocket explainer.
- [Install the EGM Plugin in Claude Code and Codex](https://computingforgeeks.com/elephant-goldfish-model-egm/) - ComputingForGeeks step-by-step install guide, including the Codex `multi_agent` requirement.
- [Google's new EGM is insane in OpenCode](https://dev.to/azadkshitij/googles-new-egm-is-insane-in-opencode-4dmk) - DEV Community post by the author of AzadKshitij/opencode-egm.
- [How to Install and Use Google's EGM Plugin (Elephant Goldfish)](https://goremy.ai/blog/articles/google-egm-elephant-goldfish-model-plugin) - Remy install and usage guide.
- [Google's Elephant-Goldfish Model: Designing Software with Memory, Reviewing It with Fresh Eyes](https://medium.com/@danushidk507/googles-elephant-goldfish-model-designing-software-with-memory-reviewing-it-with-fresh-eyes-28a05f43d755) - Medium explainer.
- [Elephant-Goldfish Model (EGM): Google's Plugin for Claude Code](https://www.adamgodigital.com/guides/elephant-goldfish-model) - Adam Digital guide.
- [Elephant-Goldfish Model: Google's 18k-Star Agent Plugin](https://explainx.ai/blog/google-elephant-goldfish-model-egm-plugin-fresh-reviewers-design-specs-claude-code-codex-guide-2026) - Explainx guide for Claude Code and Codex.
- [EGM Plugin: Installation in Claude Code and Codex, Workflow, and Use Cases](https://smartscope.blog/en/blog/elephant-goldfish-model-egm-plugin-installation-claude-code-2026/) - SmartScope install guide.
- [The Elephant-Goldfish Model: Why the AI That Knows Least Reviews Best](https://towardsai.com/p/machine-learning/the-elephant-goldfish-model-why-the-ai-that-knows-least-reviews-best) - Towards AI deep dive.
- [EGM: Design and Review Skills for AI Coding Agents](https://www.beri.net/learning/google-elephant-goldfish-model-egm-docs) - Beri learning page.
- [Elephant-Goldfish Model Review: Google's Spec Review Plugin](https://andrew.ooo/posts/elephant-goldfish-model-review-google-agent-design-review/) - Andrew.ooo review of the plugin.
- [Google's Elephant-Goldfish Model: A Free Plugin That Has AI Review Your Software Design Before the Code](https://origami.sa/en/blog/google-elephant-goldfish-model/) - Origami overview (Nov 27, 2026).
- [Elephant Goldfish Model (EGM): What It Is, How to Install](https://reposquare.com/elephant-goldfish-model-plugin/) - RepoSquare explainer and install guide.
- [What Is the Elephant-Goldfish Model for AI Coding?](https://www.mindstudio.ai/blog/egm-design-first-coding-workflow-explained/) - Second MindStudio piece, on the design-first workflow (Nov 24, 2026).
- [Elephant-Goldfish Model 플러그인, 코딩 에이전트가 코드 전에 설계를 먼저 검토받게 한다](https://tilnote.io/pages/6af0617be3e9d8e16789c37d) - 🇰🇷 Korean overview that notes the performance claims are not yet independently verified.
- [用大象設計，用金魚審查：讀懂 Google 開源的 Elephant-Goldfish Model，並把它套進自己的專案](https://paulfun.net/articles/396) - 🇹🇼 PaulFun walkthrough of EGM and how to apply it to your own project (Nov 25, 2026).
- [The Elephant-Goldfish Model: Design Is the New Code](https://apurvkhare.com/articles/ai/elephant-goldfish-model/) - Apurv Khare essay on the model (Oct 23, 2026).
- [Elephant Goldfish model: Google's spec-driven development method next to Spec Kit, OpenSpec and AGENTS.md](https://stackness.dev/blog/elephant-goldfish-model-spec-driven-development-vs-spec-kit-openspec) - Stackness comparison of EGM with other spec-driven tools (Oct 27, 2026).
- [Elephant Goldfish Model: What It Is and How to Use It](https://goremy.ai/blog/articles/elephant-gold-fish) - Second Remy piece, on the method itself rather than the plugin install (Nov 25, 2026).
- [caleonardo/egm-ganular-steps](https://github.com/caleonardo/egm-ganular-steps) - A granular, manual step-by-step way to apply EGM with any chat tool and no plugins, with a diagram.
- [sou350121/Agent-Playbook](https://github.com/sou350121/Agent-Playbook) - 🇨🇳 Chinese engineering playbook for AI agents, with a theory module on EGM subagents.

### News Coverage

- [Google open-sources the EGM plugin its engineers use to catch AI coding mistakes](https://helpnetsecurity.com/2026/10/26/google-elephant-goldfish-model-plugin) - Help Net Security.
- [Google open sources its Elephant-Goldfish Model plugin for AI coding](https://betanews.com/article/google-open-sources-its-elephant-goldfish-model-plugin-for-ai-coding/) - BetaNews.
- [How Google's Elephant-Goldfish Model Revolutionises AI Coding Reliability](https://www.opensourceforu.com/2026/10/googles-elephant-goldfish-model-revolutionises-ai-coding-reliability/) - Open Source For You.
- [Google Open-Sources the Elephant-Goldfish Model Plugin Its Engineers Use to Catch AI Coding Mistakes](https://www.linuxtoday.com/blog/google-open-sources-the-elephant-goldfish-model-plugin-its-engineers-use-to-catch-ai-coding-mistakes/) - Linux Today.
- [Google AI Releases Elephant-Goldfish Model Plugin for Spec-First Coding](https://www.marktechpost.com/2026/11/08/google-elephant-goldfish-model-plugin-spec-review-coding-agents/) - MarkTechPost.
- [Google Open-Sources Elephant-Goldfish: Specs Must Survive a Zero-Context Critic](https://the-agent-report.com/2026/10/google-elephant-goldfish-spec-driven-development/) - The Agent Report.
- [Repository Radar PR#46](https://repositoryradar.substack.com/p/repository-radar-pr46) - Open source newsletter issue featuring EGM (Nov 25, 2026).
- [Google's Elephant-Goldfish Model Stops Coding Agents from Inheriting Their Own Blind Spots](https://alphasignal.ai/news/google-s-elephant-goldfish-model-stops-coding-agents-from-inheriting-their-own) - AlphaSignal news summary (Oct 28, 2026).
- [Elephants, Goldfish and the New Golden Age of Software Engineering](https://www.i-programmer.info/news/145-mapping-a-gis/18932-elephants-goldfish-and-the-new-golden-age-of-software-engineering.html) - I Programmer coverage of Rensin's paper.
- [The Elephant & Goldfish Model](https://www.linkedin.com/posts/google-for-startups_looks-great-clean-and-scalable-thats-activity-7535752537745055744-xOG1) - Google for Startups LinkedIn post (Dec 7, 2026) that summarizes the four steps (Elephant, Goldfish, swarm review, drift gate). The model was also shared with attendees of Google for Startups Immersion EMEA, run with Antler.

### Videos

- [Official EGM explainer](https://github.com/google/elephant-goldfish-model#readme) - About 70 seconds, embedded at the top of the official README.
- [Google Just Open Sourced Its AI Coding Secret: Elephant Goldfish Model](https://www.youtube.com/watch?v=6zQ2xIXpLa8) - Overview of the plugin and spec-driven development with coding agents.
- [O novo jeito de programar com IA que o Google usa, agora no Claude Code](https://www.youtube.com/watch?v=niRV-yuu5q4) - 🇧🇷 EGM with Claude Code, in Portuguese.
- [Elephant Goldfish Modelとは？ AIの設計を別の視点で見直すGoogleの手法](https://www.youtube.com/watch?v=jZJltc_vjUA) - 🇯🇵 Podcast episode on reviewing a design before implementation, in Japanese.
- [What is the Elephant-Goldfish Model (EGM)? Fresh-eyes AI review for specs and code](https://www.youtube.com/watch?v=6P1polyfAqM) - About one minute, from Google Cloud Tech (Nov 18, 2026).

### Courses and Exercises

- [nicolas-found42/lessons](https://github.com/nicolas-found42/lessons) - Hands-on course with problems and solutions on a small webhook delivery project. Also available on [GitHub Pages](https://nicolas-found42.github.io/lessons/).
- [Ricardo4guilar/Kiro-EMG](https://github.com/Ricardo4guilar/Kiro-EMG) - 🇪🇸 Step-by-step lab for learning how Kiro and EGM fit together while designing a small task CLI.
- [danielmnunes/egm-learn](https://github.com/danielmnunes/egm-learn) - 🇧🇷 Hands-on lab for EGM v0.2.0 with the Antigravity CLI on a Java 25, Spring Boot and Gradle orders project, with guided missions.
- [leoportogtr86/estudos-egm](https://github.com/leoportogtr86/estudos-egm) - 🇧🇷 Static guide site for installing and using EGM in Codex Desktop, Codex CLI, Claude Code and Claude Cowork, with a shared first Goldfish review exercise.

### Demos and Explainers

- [gsaini/egm-getting-started](https://github.com/gsaini/egm-getting-started) - Runs EGM end to end on a real codebase: brainstorm, draft, the five-stage Goldfish review, then resolve.
- [Elephant-Goldfish Model: Review the Plan Before AI Writes Code](https://www.ai.joaoqueiros.com/blog/elephant-goldfish-model-claude-code-spec-review-ai-labs) - Notes on AI Labs' walkthrough of EGM on a demo app.
- [sateesh2020/egm-goldfish-experiment](https://github.com/sateesh2020/egm-goldfish-experiment) - Reproducible experiment: a toy codebase and a design doc with seven planted flaws, testing whether zero-context Goldfish reviews catch more than a same-context review.
- [Jayaprakash8887/elephant-goldfish-trial](https://github.com/Jayaprakash8887/elephant-goldfish-trial) - Full record of using EGM to design and build a real Spring Boot and Keycloak admin module from a PRD.
- [neuralmind-ai/eg-demo](https://github.com/neuralmind-ai/eg-demo) - Demo of the elephant-goldfish method.
- [DrAdamRoe/guitar-tuner-elephant-goldfish](https://github.com/DrAdamRoe/guitar-tuner-elephant-goldfish) - iPhone guitar tuner designed with EGM. The repo keeps the concepts brief, draft and every review report next to the approved design.
- [rodolfochicone/egm-skills-map](https://github.com/rodolfochicone/egm-skills-map) - 🇧🇷 Interactive map of the EGM plugin skills for Claude Code.

### Limitations and Critiques

EGM is useful, but it isn't free or perfect. A full review starts 15 or more subagent runs, so token cost is the most common complaint. Fresh context is also not the same as independent thinking when every reviewer runs on the same model. The official FAQ above and the sateesh2020 experiment under Demos are good starting points.

- [The Elephant-Goldfish Model for software design review: what a fresh reviewer can see](https://arxiv.org/abs/2611.32668) - arXiv study (Nov 24, 2026) on 47 design docs with seeded defects. A reviewer given the drafting conversation caught far more omitted decisions (94.8% vs 62.4%). In document-only runs, the five-stage review took about five times longer than one reviewer, and its estimated recall was lower.
- [Harshsoni-anlt/elephant-goldfish-trial](https://github.com/Harshsoni-anlt/elephant-goldfish-trial) - Pre-registered single-document test of EGM v0.2.0 against one cold-read critic on the same model. EGM took about 4.7 times as long and cost about 6 times as much ($3.45 against $0.57), and gave one deduplicated action list. All raw outputs are published.
- [Exclude host instructions from Codex and Antigravity reviewers](https://github.com/google/elephant-goldfish-model/issues/237) - Open issue: on these agents, project files such as `AGENTS.md` still reach Goldfish reviewers. Claude Code reviewers start clean.
- [Document review cost, duration, and plan limits](https://github.com/google/elephant-goldfish-model/issues/385) - Open issue asking for measured cost and time per review.
- [Set a budget for review runs](https://github.com/google/elephant-goldfish-model/issues/528) - Open issue asking for a cost cap on review runs.
- [After the approved spec: what checks the implementation?](https://github.com/google/elephant-goldfish-model/discussions/367) - Discussion on the gap after implementation: nothing in the flow runs the code against the spec. A proposal to [verify the implementation against approved designs](https://github.com/google/elephant-goldfish-model/pull/478) is open.
- [Can't understand the Design Doc anymore](https://github.com/google/elephant-goldfish-model/discussions/563) - User report that repeated review passes made a design doc easier for AI to read than for its human author.
- [Limit file access and parallelism during EGM reviews](https://github.com/google/elephant-goldfish-model/issues/262) - Hardening issue about which linked files reviewers read automatically. Fixed on Nov 20, 2026 by limiting bootstrap workers and scouts.
- [EGM Lite design](https://github.com/google/elephant-goldfish-model/blob/main/docs/designs/lite.md) - Design for the lighter `egm-lite` skill: critique pause, short checklist, scoped execution, adversarial code review and a resolution gate. Merged on `main` on Nov 18, 2026, but not yet in a tagged release.

## Community

- [GitHub Issues](https://github.com/google/elephant-goldfish-model/issues) - Bug reports and feature requests.
- [GitHub Discussions](https://github.com/google/elephant-goldfish-model/discussions) - Questions and ideas.
- [What did EGM catch in your work?](https://github.com/google/elephant-goldfish-model/discussions/495) - Maintainer thread collecting real review findings and examples.
- [A docs-only change, and three things EGM caught](https://github.com/google/elephant-goldfish-model/discussions/428) - Short field report from a Codex CLI run on a small change.
- [Releases feed](https://github.com/google/elephant-goldfish-model/releases.atom) - Atom feed for new releases. You can also use Watch → Custom → Releases on GitHub.

## Related Concepts

**Spec-Driven Development (SDD).** EGM puts SDD into practice: you write, review and approve the spec *before* implementation starts. "Design is the new code." Other SDD frameworks include [GitHub Spec Kit](https://github.com/github/spec-kit) and [OpenSpec](https://github.com/Fission-AI/OpenSpec).

**Context isolation in multi-agent systems.** EGM's core idea is a hard split between the Elephant, which holds all the context, and stateless Goldfish reviewers. The split prevents *context collapse*, where a model treats what it remembers as obvious from the text and ends up confirming its own faulty assumptions.

**Adversarial and hostile review.** Goldfish act as critics hunting for edge cases, hidden dependencies and logic gaps. This is the same idea behind "jury" and red-team review tools.

## Related Awesome Lists

- [awesome-claude-code](https://github.com/jqueryscript/awesome-claude-code) - Tools and resources for Claude Code.
- [awesome-codex](https://github.com/jqueryscript/awesome-codex) - Tools, skills and plugins for OpenAI Codex.
- [awesome-claude-plugins](https://github.com/Chat2AnyLLM/awesome-claude-plugins) - Claude marketplaces and plugins.
- [awesome-claude-skills](https://github.com/Chat2AnyLLM/awesome-claude-skills) - Claude skills.
- [awesome-deepseek-harness](https://github.com/awesome-deepseekharness/awesome-deepseek-harness) - DeepSeek Harness plugins, tools and skills.
- [awesome-ai-agents](https://github.com/aloth/awesome-ai-agents) - AI agent frameworks, tools and research.

## Contributing

The EGM ecosystem is young, and contributions are welcome. Read the [contribution guidelines](CONTRIBUTING.md), then open a PR that adds the link in the right section, in this format:

```markdown
- [owner/repo](https://github.com/owner/repo) - Short description ending with a period.
```

Please only add projects that are public, have a README, and relate clearly to the Elephant-Goldfish pattern. Empty forks and mirrors won't be accepted.

---

This list is community-maintained and isn't affiliated with Google. EGM is "not an officially supported Google product."

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
