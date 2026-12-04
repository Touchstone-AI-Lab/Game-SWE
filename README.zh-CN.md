<div align="center">

<a href="https://touchstone-ai-lab.github.io/bench/game-swe/">
  <img src="docs/assets/readme/touchstone.png" alt="Touchstone AI" width="80" height="80">
</a>

<h1>Game-SWE</h1>

<p><strong>在真实运行的游戏中评测编程智能体。</strong></p>

<p>智能体为真实游戏修复和编写 mod，由运行中的游戏来判定结果。</p>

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
  <a href="https://arxiv.org/abs/2611.39516">论文</a> ·
  <a href="https://touchstone-ai-lab.github.io/bench/game-swe/">项目主页</a> ·
  <a href="docs/index.md">文档</a> ·
  <a href="docs/games/README.md">支持的游戏</a> ·
  <a href="https://discord.gg/fADJQaMTRb">Discord</a>
</p>

<p><a href="README.md">English</a> | 简体中文</p>

</div>

<p align="center">
  <img src="docs/assets/readme/hub-catalog.png" alt="Rhenium Hub Web UI 中的任务目录" width="900">
</p>

## 简介

Game-SWE 是一个面向编程智能体的游戏工程基准。每道题要求智能体为十二款游戏之一修复已有的 mod、插件或脚本，或者从头编写一个新的。提交的代码会在固定版本的游戏或其官方专用服务器中构建、加载并运行检验（在任务允许的范围内）。

基准运行在 **Rhenium** 之上。它是一个与具体游戏无关的 Hub，负责发现题包、准备正版运行时、在隔离的答题目录中运行智能体并为提交评分。每个游戏都是一个独立插件。

## 特性

- **由游戏判分。** 隐藏断言在任务允许的范围内针对真实游戏或其官方专用服务器运行，各游戏文档页写明了确切的评测边界。
- **12 款游戏，5 种语言。** Lua、C#、Java、SourcePawn 和 Squirrel，共 18 个题包、150 道题。
- **修复与构建两类任务。** 根据 bug 报告修复真实开源 mod 中的回归问题，或根据功能需求编写新 mod。
- **隔离的一次性作答。** 智能体在全新的匿名答题目录中工作，目录里只有题面和初始代码。默认的 `strict` 模式下只能评分一次。
- **固定版本的运行时。** `rhenium runtime prepare` 只需执行一次，获取确切版本的游戏或服务器。评分过程不会登录或下载任何东西。
- **插件化架构。** 每个游戏是独立发行包，自带评测器和运行时构建器；核心保持与游戏无关。
- **CLI 与本地 Web UI。** 在终端里无人值守地跑基准，或在 Hub 中浏览任务、管理运行时。

## 游戏内效果

<table>
  <tr>
    <th colspan="2" align="left">修复 · Stardew Valley · C# — Automate mod 需要上报独立放置的机器</th>
  </tr>
  <tr>
    <td width="50%"><img src="docs/assets/readme/stardew-before.webp" alt="修复前：机器状态报告中没有独立机器"></td>
    <td width="50%"><img src="docs/assets/readme/stardew-after.webp" alt="修复后：独立熔炉通过已有 API 上报"></td>
  </tr>
  <tr>
    <td align="center"><sub>修复前：独立机器不在报告中</sub></td>
    <td align="center"><sub>修复后：通过已有 API 上报</sub></td>
  </tr>
  <tr>
    <th colspan="2" align="left">构建 · Palworld · Lua — 新 mod 需要为每项工作分配帕鲁</th>
  </tr>
  <tr>
    <td width="50%"><img src="docs/assets/readme/palworld-before.webp" alt="之前：两项工作中只有一项分配了帕鲁"></td>
    <td width="50%"><img src="docs/assets/readme/palworld-after.webp" alt="之后：两项工作都分配了帕鲁"></td>
  </tr>
  <tr>
    <td align="center"><sub>之前：两项工作只有一项有人做</sub></td>
    <td align="center"><sub>之后：两项工作都有人做</sub></td>
  </tr>
</table>

<sub>插图取自 <a href="https://arxiv.org/abs/2611.39516">Game-SWE 论文</a>配图。游戏美术版权归各发行商所有。</sub>

## 工作流程

```mermaid
flowchart LR
    A["题包<br/>题面 · 初始代码 · 隐藏测试"] --> B["答题目录<br/>只含题面和初始代码"]
    B --> C["编程智能体<br/>api · codex · claude"]
    C --> D["提交"]
    D --> E["评分器<br/>full 档位"]
    E --> F["固定版本的游戏<br/>或专用服务器"]
    F --> G["报告<br/>逐条断言结果"]
```

1. 插件把每道题发布为题面、初始代码和私有断言。
2. Hub 把题面和初始代码复制到一个全新的匿名答题目录。
3. 智能体在目录中完成实现：可以是使用你的模型配置的 mini-swe-agent，也可以是 Codex 或 Claude Code CLI。
4. 评分器针对已准备好的运行时执行全部必需断言。引擎不可用时，结果为 incomplete，不会通过。

## 支持的游戏

| 游戏 | 状态 | 提交语言 |
| --- | --- | --- |
| [Don't Starve Together](docs/games/dst.md) | Experimental | Lua |
| [Garry's Mod](docs/games/garrys-mod.md) | Experimental | Lua (GLua) |
| [Palworld](docs/games/palworld.md) | Experimental | Lua (UE4SS)，附 JSON 清单 |
| [Balatro](docs/games/balatro-container-v1.md) | Experimental | Lua，附 JSON mod 元数据 |
| [The Binding of Isaac: Rebirth](docs/games/isaac-rebirth.md) | In Development | Lua |
| [Left 4 Dead 2](docs/games/left-4-dead-2.md) | In Development | SourcePawn、Squirrel |
| [Stardew Valley](docs/games/stardew-valley.md) | In Development | C# |
| [RimWorld](docs/games/rimworld.md) | In Development | C# |
| [Terraria](docs/games/terraria.md) | In Development | C# |
| [Mindustry](docs/games/mindustry.md) | In Development | Java |
| [Minecraft](docs/games/minecraft.md) | In Development | Java |
| [Slay the Spire](docs/games/slay-the-spire.md) | In Development | Java 8 |

状态含义见[状态定义](docs/statuses.md)（英文）。各游戏的版本、平台和验证记录见[完整支持矩阵](docs/games/README.md)（英文）。

## 快速上手

### 环境要求

- [Nix](https://nixos.org/download) 和 [devenv](https://devenv.sh/getting-started/)。开发 shell 会提供 Python 3.12、Node.js 和全部插件。
- Docker：引擎运行在 Linux x86_64 容器里的游戏需要它。
- 部分游戏还需要正版授权或特定主机配置，具体见各游戏的文档页。

### 安装

```sh
git clone https://github.com/Touchstone-AI-Lab/game-swe.git
cd game-swe
cp .env.example .env    # 填入模型 API key
devenv shell
```

### 运行

进入 shell 之后：

```sh
rhenium tasks --game dst                                  # 列出任务
rhenium benchmark dst --provider claude                   # 让智能体做完 DST 的全部任务
rhenium benchmark dst/core/dsmmo-release-regressions      # 只做一道题，默认 provider 为 api
rhenium run dst/core/dsmmo-release-regressions ./my-mod   # 为已有提交评分
hub                                                       # Web UI：http://127.0.0.1:4317
```

- `rhenium benchmark <game>[/<pack>[/<task>]] --provider api|codex|claude` 全程无人值守：每道题使用独立的匿名答题目录，智能体完成实现后由平台评分一次，最后输出 JSON 汇总。`api`（默认）是 mini-swe-agent，读取 `RHENIUM_MODEL_*` 配置；`codex` 和 `claude` 是本机安装的 CLI，使用它们自己的登录或 `.env` 里的 key。运行前先准备好该游戏的运行时。
- `benchmark <task> [mini|codex|claude] [strict|practice]` 则以交互方式打开一道题，由智能体自己运行评分命令。
- `rhenium run` 使用受信任的 `honest` 模式，它不是运行恶意代码的沙箱。评测档位、安全模式和全部命令见 [Running the Hub](docs/usage.md)（英文）。

### 准备游戏运行时

需要引擎的任务要先准备好固定版本的游戏或专用服务器，只需准备一次：

```sh
rhenium runtime list --game dst                      # 查看运行时 key
rhenium auth login container                         # 正版游戏改用 `steam`，
                                                     # 不在 Steam 上的官方服务器用 `official-download`
rhenium runtime prepare dst/dst-dedicated-24700372
```

评分过程不会登录或下载任何东西。缺少运行时时，`full` 评测结果为 incomplete，不会通过。各游戏的运行时 key 见对应的游戏文档页。

Hub 的 Runtimes 页面可以在浏览器里完成同样的流程：

<p align="center">
  <img src="docs/assets/readme/hub-runtimes.png" alt="Rhenium Hub Web UI 的 Runtimes 页面" width="900">
</p>

## 仓库结构

```text
src/rhenium/    与游戏无关的 Hub 核心：CLI、API、数据库、智能体运行器
plugins/        每个游戏一个独立发行包
benchmarks/     只读题包：题面、初始代码、评测器
providers/      认证与运行时来源提供方（Steam、容器、本地文件、官方下载）
web/            本地 Web UI（React、Vite）
tools/          出题和实验工具
docs/           文档；docs/games/ 下每个游戏一页
```

## 文档

文档均为英文。

| 主题 | 页面 |
| --- | --- |
| 使用 | [Running the Hub](docs/usage.md) · [Managed authentication and runtimes](docs/managed-runtimes.md) · [Disposable evaluation hosts](docs/disposable-evaluation-hosts.md) · [Web UI](web/README.md) |
| 游戏 | [Supported games](docs/games/README.md) · [Status definitions](docs/statuses.md) |
| 扩展 | [Architecture](docs/architecture.md) · [Plugin contract](docs/plugin-contract.md) · [Adding a game](docs/adding-a-game.md) · [Clean-room authoring](tools/authoring/README.md) |

全部页面见[文档索引](docs/index.md)。

## 项目状态

Game-SWE 当前版本为 0.6.0。四个游戏集成处于 Experimental，八个处于 In Development，在晋升为 Stable 之前，题目契约和评分方式仍可能调整。仓库不包含任何游戏文件：正版游戏和服务器需要在本地准备。

基准在开发阶段曾使用 GameCodeBench 这一名称，任务元数据和验证器标识符中仍保留该名称。

## 参与贡献

欢迎贡献新游戏、新题目或 Hub 改进。游戏自有改动和共享核心改动的流程见 [CONTRIBUTING.md](CONTRIBUTING.md)；所有贡献者和编程智能体都需遵守 [AGENTS.md](AGENTS.md)：使用 Conventional Commits，不改动冻结的 benchmark 资产，交付前跑完全部检查。

```sh
check    # ruff、mypy、pytest、web lint/test/build、shellcheck、git diff --check
```

## 社区

欢迎加入 [Touchstone AI Discord](https://discord.gg/fADJQaMTRb) 提问和讨论，基准的整体介绍见[项目主页](https://touchstone-ai-lab.github.io/bench/game-swe/)。

## 许可证

Game-SWE 以 [MIT 许可证](LICENSE)发布。`benchmarks/` 下引入的第三方 mod 源码保留各自的上游许可证，记录在对应的源码目录和题目来源说明中。仓库不包含任何游戏文件；游戏名称、美术和截图归各自所有者。
