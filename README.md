<div align="center">

<a href="https://touchstone-ai-lab.github.io/bench/game-swe/">
  <img src="docs/assets/readme/touchstone.png" alt="Touchstone AI" width="80" height="80">
</a>

<h1>Game-SWE</h1>

<p><strong>Evaluating coding agents in live game runtimes.</strong></p>

<p>Agents repair and build mods for real games, and the running game grades the result.</p>

<p>
  <a href="https://arxiv.org/abs/2611.39516"><img alt="arXiv:2611.39516" src="https://img.shields.io/badge/arXiv-2611.39516-b31b1b.svg"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue.svg"></a>
  <img alt="Python 3.12" src="https://img.shields.io/badge/python-3.12-3776AB.svg?logo=python&amp;logoColor=white">
  <img alt="Version 0.6.0" src="https://img.shields.io/badge/version-0.6.0-informational.svg">
  <a href="docs/games/README.md"><img alt="12 games" src="https://img.shields.io/badge/games-12-orange.svg"></a>
  <a href="docs/games/README.md"><img alt="150 tasks" src="https://img.shields.io/badge/tasks-150-orange.svg"></a>
  <a href="https://discord.gg/fADJQaMTRb"><img alt="Discord" src="https://img.shields.io/badge/Discord-join-5865F2.svg?logo=discord&amp;logoColor=white"></a>
</p>

<p>
  <a href="https://arxiv.org/abs/2611.39516">Paper</a> ·
  <a href="https://touchstone-ai-lab.github.io/bench/game-swe/">Project page</a> ·
  <a href="docs/index.md">Documentation</a> ·
  <a href="docs/games/README.md">Supported games</a> ·
  <a href="https://discord.gg/fADJQaMTRb">Discord</a>
</p>

<p>English | <a href="README.zh-CN.md">简体中文</a></p>

</div>

<p align="center">
  <img src="docs/assets/readme/hub-catalog.png" alt="The task catalog in the Rhenium Hub Web UI" width="900">
</p>

## Overview

Game-SWE is a benchmark for coding agents on real game-engineering work. Each task
asks an agent to repair an existing mod, plugin or script, or to build a new one,
for one of twelve games. The submission is then built, loaded and exercised inside
the pinned game or its official dedicated server wherever the task allows.

The benchmark runs on **Rhenium**, a game-neutral Hub that discovers task packs,
prepares licensed runtimes, runs agents in isolated attempt directories and scores
their submissions. Every game is an independent plugin.

## Highlights

- **The game is the grader.** Hidden assertions run against the real game or its
  official dedicated server wherever the task allows. Each game page documents its
  exact evaluation boundary.
- **12 games, 5 languages.** Lua, C#, Java, SourcePawn and Squirrel, across 150
  tasks in 18 packs.
- **Repair and construction.** Fix regressions in real open-source mods from a bug
  report, or build a new mod from a feature request.
- **Isolated one-shot attempts.** The agent works in a fresh anonymous attempt
  directory that holds only the exam and the starter code. In the default `strict`
  mode it scores its submission exactly once.
- **Pinned runtimes.** `rhenium runtime prepare` acquires an exact game or server
  build once. Scoring never logs in or downloads anything.
- **Plugin architecture.** Each game ships as its own distribution with its own
  evaluator and runtime builder; the core stays game-neutral.
- **CLI and local Web UI.** Run unattended benchmarks from the terminal, or browse
  tasks and manage runtimes in the Hub.

## Tasks in the game

<table>
  <tr>
    <th colspan="2" align="left">Repair · Stardew Valley · C# — the Automate mod must report standalone machines</th>
  </tr>
  <tr>
    <td width="50%"><img src="docs/assets/readme/stardew-before.webp" alt="Before: the machine report has no entry for a standalone machine"></td>
    <td width="50%"><img src="docs/assets/readme/stardew-after.webp" alt="After: the standalone furnace is reported through the existing API"></td>
  </tr>
  <tr>
    <td align="center"><sub>Before: the standalone machine is missing from the report</sub></td>
    <td align="center"><sub>After: it is reported through the existing API</sub></td>
  </tr>
  <tr>
    <th colspan="2" align="left">Construction · Palworld · Lua — a new mod must assign a Pal to every job</th>
  </tr>
  <tr>
    <td width="50%"><img src="docs/assets/readme/palworld-before.webp" alt="Before: one of two jobs has a Pal assigned"></td>
    <td width="50%"><img src="docs/assets/readme/palworld-after.webp" alt="After: both jobs have a Pal assigned"></td>
  </tr>
  <tr>
    <td align="center"><sub>Before: one of two jobs is staffed</sub></td>
    <td align="center"><sub>After: both jobs are staffed</sub></td>
  </tr>
</table>

<sub>Illustrations from the figures of the <a href="https://arxiv.org/abs/2611.39516">Game-SWE paper</a>. Game artwork belongs to its publishers.</sub>

## How it works

```mermaid
flowchart LR
    A["Task pack<br/>exam · starter · hidden tests"] --> B["Attempt directory<br/>exam and starter only"]
    B --> C["Coding agent<br/>api · codex · claude"]
    C --> D["Submission"]
    D --> E["Scorer<br/>full profile"]
    E --> F["Pinned game or<br/>dedicated server"]
    F --> G["Report<br/>per-assertion results"]
```

1. A plugin publishes each task as an exam, a starter and private assertions.
2. The Hub copies the exam and the starter into a fresh anonymous attempt directory.
3. An agent implements the task there: mini-swe-agent with your model settings, or
   the Codex or Claude Code CLI.
4. The scorer runs every required assertion against the prepared runtime. If the
   engine is unavailable, the result is incomplete and does not pass.

## Supported games

| Game | Status | Submission language |
| --- | --- | --- |
| [Don't Starve Together](docs/games/dst.md) | Experimental | Lua |
| [Garry's Mod](docs/games/garrys-mod.md) | Experimental | Lua (GLua) |
| [Palworld](docs/games/palworld.md) | Experimental | Lua (UE4SS) with a JSON manifest |
| [Balatro](docs/games/balatro-container-v1.md) | Experimental | Lua with JSON mod metadata |
| [The Binding of Isaac: Rebirth](docs/games/isaac-rebirth.md) | In Development | Lua |
| [Left 4 Dead 2](docs/games/left-4-dead-2.md) | In Development | SourcePawn, Squirrel |
| [Stardew Valley](docs/games/stardew-valley.md) | In Development | C# |
| [RimWorld](docs/games/rimworld.md) | In Development | C# |
| [Terraria](docs/games/terraria.md) | In Development | C# |
| [Mindustry](docs/games/mindustry.md) | In Development | Java |
| [Minecraft](docs/games/minecraft.md) | In Development | Java |
| [Slay the Spire](docs/games/slay-the-spire.md) | In Development | Java 8 |

Statuses follow the [status definitions](docs/statuses.md). Versions, platforms and
validation evidence for each game are in the [full support matrix](docs/games/README.md).

## Getting started

### Requirements

- [Nix](https://nixos.org/download) and [devenv](https://devenv.sh/getting-started/).
  The dev shell provides Python 3.12, Node.js and every plugin.
- Docker, for games whose engine runs in a Linux x86_64 container.
- Some games need a licensed copy or a specific host setup. Each game page lists the
  measured builds and required setup.

### Install

```sh
git clone https://github.com/Touchstone-AI-Lab/game-swe.git
cd game-swe
cp .env.example .env    # add your model API key
devenv shell
```

### Run

Inside the shell:

```sh
rhenium tasks --game dst                                  # list tasks
rhenium benchmark dst --provider claude                   # an agent solves every DST task
rhenium benchmark dst/core/dsmmo-release-regressions      # one task, default provider api
rhenium run dst/core/dsmmo-release-regressions ./my-mod   # score an existing submission
hub                                                       # Web UI at http://127.0.0.1:4317
```

- `rhenium benchmark <game>[/<pack>[/<task>]] --provider api|codex|claude` runs
  unattended. Each task gets its own anonymous attempt, the agent implements it, and
  the platform scores it exactly once; a JSON summary follows. `api` (default) is
  mini-swe-agent with the `RHENIUM_MODEL_*` settings; `codex` and `claude` are the
  installed CLIs with their own login or the keys in `.env`. Prepare the game's
  runtime first.
- `benchmark <task> [mini|codex|claude] [strict|practice]` opens one attempt
  interactively instead, and the agent runs the scorer itself.
- `rhenium run` uses the trusted `honest` mode, which is not a sandbox for hostile
  code. [Running the Hub](docs/usage.md) covers profiles, security modes and every
  command.

### Prepare a game runtime

Engine-backed tasks need their pinned game or dedicated server, prepared once:

```sh
rhenium runtime list --game dst                      # show the runtime keys
rhenium auth login container                         # or `steam` for licensed games,
                                                     # or `official-download` for non-Steam servers
rhenium runtime prepare dst/dst-dedicated-24700372
```

Scoring never logs in or downloads anything. Without the runtime, a `full`
evaluation is incomplete and does not pass. Each game page gives its runtime keys.

The Hub's Runtimes page drives the same lifecycle from the browser:

<p align="center">
  <img src="docs/assets/readme/hub-runtimes.png" alt="The Runtimes page of the Rhenium Hub Web UI" width="900">
</p>

## Repository layout

```text
src/rhenium/    Game-neutral Hub core: CLI, API, database, agent runner
plugins/        One independent distribution per game
benchmarks/     Read-only task packs: exams, starters, evaluators
providers/      Auth and runtime source providers (Steam, container, local files, official downloads)
web/            Local Web UI (React, Vite)
tools/          Authoring and study tooling
docs/           Documentation; docs/games/ has one page per game
```

## Documentation

| Topic | Pages |
| --- | --- |
| Using | [Running the Hub](docs/usage.md) · [Managed authentication and runtimes](docs/managed-runtimes.md) · [Disposable evaluation hosts](docs/disposable-evaluation-hosts.md) · [Web UI](web/README.md) |
| Games | [Supported games](docs/games/README.md) · [Status definitions](docs/statuses.md) |
| Extending | [Architecture](docs/architecture.md) · [Plugin contract](docs/plugin-contract.md) · [Adding a game](docs/adding-a-game.md) · [Clean-room authoring](tools/authoring/README.md) |

Every page is listed in the [documentation index](docs/index.md).

## Project status

Game-SWE is at version 0.6.0. Four game integrations are Experimental and eight are In
Development, so task contracts and scoring may still change before an integration
is promoted to Stable. No game files are part of this repository: licensed games and
servers are prepared locally.

The benchmark was developed under the working name GameCodeBench, which remains in
task metadata and verifier identifiers.

## Contributing

Contributions are welcome, from new games and tasks to Hub improvements. Read
[CONTRIBUTING.md](CONTRIBUTING.md) for game-owned and shared-core changes, and
[AGENTS.md](AGENTS.md) for the rules every contributor and coding agent follows:
Conventional Commits, no edits to frozen benchmark assets, and the full check list
before handoff.

```sh
check    # ruff, mypy, pytest, web lint/test/build, shellcheck, git diff --check
```

## Community

Join the [Touchstone AI Discord](https://discord.gg/fADJQaMTRb) for questions and
discussion, and see the [project page](https://touchstone-ai-lab.github.io/bench/game-swe/)
for an overview of the benchmark.

## License

Game-SWE is released under the [MIT License](LICENSE). Third-party mod sources
vendored under `benchmarks/` keep their upstream licenses, as recorded in each
vendored tree and its task's provenance notes. The repository contains no game
files; game names, artwork and screenshots belong to their respective owners.
