# AI Game Development: Multi-GPU Workflow

Build, test and refine your game with multiple AI agents working across real GPU machines instead of asking one AI session and one laptop to do everything.

This guide is based on the development workflow used for **War of the Worlds Trilogy**, a Three.js, TypeScript, Electron and Blender game with story, strategy and city-building modes. It is engine-agnostic: the same architecture works with Unity, Unreal, Godot and custom engines, although the build commands and graphics validation will differ.

## Why use multiple servers?

An AI coding agent can write a shader, generate an asset or change a game mechanic, but code generation alone does not prove that a game runs correctly. Game development involves expensive builds, large textures and audio libraries, GPU rendering, shader compilation, playthroughs, and platform-specific graphics and input bugs.

A fleet lets you run these jobs concurrently, preserve your main development computer for coordination, and give agents repeatable evidence of whether their changes actually work. You are renting execution hardware, not training an AI model. Eight GPUs on eight machines do not combine into one GPU or make a single shader compile eight times faster.

## Three major benefits for game developers

### 1. Make your game work across operating systems

Developing on a Mac does not prove that the Windows or Linux build works. Give AI agents access to the actual operating systems you intend to support. They can reproduce platform-specific bugs, build native packages, test graphics APIs, and check input, filesystem behavior, saves and dependencies while development continues on your primary computer. For example, one agent can fix a Windows Direct3D issue while another checks Vulkan on Linux and you review the macOS build locally. Test packaged builds as well as development builds, and use real target devices for final compatibility checks.

### 2. Develop and test in different and constrained environments

A high-end development machine can hide performance and memory problems that players encounter on older computers. Create a matrix of machines with different CPU core counts, RAM, GPU models or VRAM capacities, graphics backends and operating systems. Assign agents to reproduce low-memory crashes, slow asset loading, shader stalls and performance regressions on the relevant environment. Use controlled constraints such as lower graphics presets, limited memory and storage headroom, and throttled network conditions when appropriate. A VM is useful for repeatable tests but cannot perfectly reproduce a physical phone, Steam Deck, laptop or VR headset; use actual hardware for those targets.

### 3. Free your computer so more AI subagents can work in parallel

When multiple subagents share one computer, their builds, browsers, game instances, Blender renders and tests compete for the same CPU, GPU, memory and disk bandwidth. Adding more agents can actually slow everyone down. Move resource-intensive jobs to dedicated servers, leaving your local computer available for coordination, code review and your own work. Independent subagents can then build, render, playtest and optimize on separate workers at the same time, rather than waiting for one machine to become available. This reduces contention and can increase completed work per hour, provided the tasks are independent and integration is coordinated. It does not remove AI service quotas or guarantee linear speedups.

## Start here

1. [Understand cloud AI compute limitations and the trade-offs](docs/01-compute-and-cost.md).
2. [Provision Linux and Windows GPU servers on Azure](docs/02-azure-setup.md).
3. [Connect AI agents, coordinate tasks and use Git safely](docs/03-agent-coordination.md).
4. [Run real GPU builds, visual QA and performance tests](docs/04-gpu-qa.md).
5. [See a practical eight-server game-development example](docs/05-case-study.md).
6. [Copy the coordinator and worker prompts](templates/AGENT-PROMPTS.md), [task card](templates/TASK.md), [result report](templates/RESULT.md) and [fleet configuration example](templates/fleet.example.json).

## Architecture

~~~mermaid
flowchart TD
  H[Human developer / product owner] --> C[AI coordinator on local workstation]
  C <--> G[Git repository: source of truth]
  C --> Q[Task board and host reservations]
  Q --> L[Linux GPU workers]
  Q --> W[Windows GPU workers]
  Q --> P[Physical target devices]
  G --> L
  G --> W
  L --> E[Logs, builds, screenshots and metrics]
  W --> E
  P --> E
  E --> C
  C --> R[Review, integration tests and protected main]
  R --> G
~~~

The coordinator assigns a task, a source revision, file ownership, a machine and a time budget. Workers fetch the requested revision, make scoped changes or run tests, then return evidence and commits. The coordinator reviews results, resolves conflicts and integrates accepted changes. Only authorized release jobs publish builds.

## How many machines do I need?

| Stage | Suggested fleet | Typical use |
| --- | --- | --- |
| First playable prototype | Local workstation + one GPU VM | Remote rendering and repeatable smoke tests |
| Cross-platform game | One Linux GPU VM + one Windows GPU VM | Build and graphics compatibility |
| Production polish | Two to four GPU VMs + physical target devices | Parallel gameplay, art and performance work |
| Large simultaneous campaign | Four Linux + four Windows GPU VMs, plus local devices | Dedicated lanes, shared test gates and independent platform verification |

Start with two machines and expand only when you can demonstrate a queue of independent work. CPU-only servers are often cheaper for lint, unit tests, localization and some packaging jobs.

## Related open resources from Glitch

- [AI Prompts for Game Development](https://github.com/Glitch-Gaming-Platform/AI-Prompts-For-Game-Development): design, architecture, asset production, testing, optimization, localization and game-development prompts. Use these to define the tasks your distributed agents execute.
- [Glitch MCP](https://github.com/Glitch-Gaming-Platform/Glitch-MCP): connect a compatible AI client to game-development prompts and game/marketing data. Use it to bring playtest analytics, market research and progression tools into planning, where available. It is not a GPU scheduler or an SSH service. Use scoped credentials and approve mutations explicitly.

## What this repository is (and is not)

This is a reproducible documentation-first workflow and a collection of starter templates, not a turnkey hosted orchestration product. Adapt the examples to your engine, operating system, budget and security policies. The example commands have not been executed against a new Azure subscription. No credentials, private game source, internal hostnames, network addresses or production infrastructure configuration are included.
