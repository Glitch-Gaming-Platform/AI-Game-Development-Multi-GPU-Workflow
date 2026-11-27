# 5. Case study: War of the Worlds Trilogy

War of the Worlds Trilogy is a game developed using a multi-machine AI workflow. The game has three major modes, multiple platforms, an Electron desktop client built with Three.js and TypeScript, and an extensive Blender asset pipeline. Its development requires simultaneous gameplay fixes, visual polish, localization, testing, packaging and graphics performance work.

The following is a sanitized architectural description based on the game's development documentation, not a claim that every host is currently online or every planned capability is implemented. No private source, configuration or identifiers are reproduced.

## Documented fleet pattern

| Role | Configuration | Purpose |
| --- | --- | --- |
| Local Mac | Developer workstation | Human/AI coordination, Git integration, macOS reference |
| Four Linux GPU VMs | T4-class GPU, 4 vCPUs, 28 GiB RAM each | Remote builds, tests, Blender jobs, Linux rendering |
| Four Windows GPU VMs | T4-class GPU, 8 vCPUs, 56 GiB RAM each | Windows rendering, builds, game automation and captures |
| Physical Windows device | Consumer gaming GPU | Real desktop experience, input, platform and VR checks as appropriate |

The active eight-VM configuration was documented with 320 GiB managed OS disks per machine. Each server had a local build environment and assets. The documented architecture uses a local coordinator issuing SSH commands, remote Git fetches, dedicated worker stages, and result retrieval; workers do not need to talk to one another. Read-only build caches are kept separate from editable clones. Write access for editing workers is a distinct permission that must be tested independently.

## How work flows

A campaign is divided into lanes, such as story progression, character animation, rendering performance, platform QA and localization. The coordinator assigns file ownership and a host, publishes a baseline revision, and maintains a handoff document. Most heavy builds/tests run remotely so local development remains responsive. Each host can build the requested source locally rather than receiving a complete upload from the Mac. A dedicated shared gate handles typecheck/unit-test work.

The project uses explicit host bookings and different resource lock classes to avoid overlapping GPU captures with other jobs. Performance runs are time-bounded and results identify the tested source SHA. Player-visible changes require real in-game inspection, and performance work requires repeatable platform-specific evidence. Integration is coordinated with guarded Git pushes, scoped commits and conflict avoidance; release actions are separately authorized.

An illustrative workflow: an agent fixes a loading issue, a Linux worker runs tests against the candidate, a Windows worker reproduces the transition in a real graphical session, and a separate worker compares frame-time data against a baseline. The coordinator accepts the change only after the required gates and visual evidence pass. Meanwhile an art lane on a different worker can refine assets without consuming the performance worker's GPU.

## Why the fleet matters in practice

The benefit is not simply having eight GPUs. Windows and Linux builds can be validated on their own operating systems while the developer continues on macOS. The physical reference device adds a different consumer graphics environment. This makes platform-specific errors visible earlier instead of waiting until a release candidate is built.

The documented T4 fleet uses different CPU and system-memory allocations for Linux and Windows workers. These are useful execution environments, not a full low-end hardware matrix: the T4 GPU is shared as a model across them. To cover constrained player hardware, add smaller GPU/VRAM tiers, CPU and RAM limits for controlled experiments, and real target devices as appropriate.

Offloading builds, Blender work, browser automation and performance runs also reduces pressure on the coordinator's workstation. Separate subagents can execute independent jobs without competing for its local GPU or exhausting its RAM and disk. A dedicated test gate can keep validation moving while other lanes work on gameplay or assets. Actual speedup depends on job independence, agent limits, remote machine availability and the coordinator's review capacity; no measured speedup is claimed here.

## Lessons worth reusing

- Treat code and assets as separate but version-linked inputs; use exact commits, manifests, checksums and pinned stages.
- Keep benchmarks isolated. A perfectly valid build job can invalidate another lane's timing data.
- Recheck the GPU after driver/kernel changes; successful SSH and nvidia-smi alone are not a complete graphics test.
- An agent restart should not lose the task. Store the task, decisions, state and unfinished work in documented handoffs.
- Maintain real device tests for platforms the VMs cannot reproduce. Do not mistake a VM for consumer hardware or VR certification.
- Protect production access and keep secrets out of shared logs, prompts and public repositories.

The workflow is not proof of a specific speedup or cost saving. Its practical advantage is that independent jobs have separate hardware and their results can be reviewed and reproduced. Measure your own throughput, cost and quality before adding workers.
