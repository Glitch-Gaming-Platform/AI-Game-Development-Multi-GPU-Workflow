# 1. AI cloud compute vs. your own GPU fleet

## The limitation is execution hardware, not necessarily model intelligence

A hosted coding environment is excellent for reviewing code, implementing features, editing documents and running ordinary tests. It may be a poor fit for a 3D game's actual build and rendering workload.

Anthropic's [cloud environment documentation](https://code.claude.com/docs/en/cloud-environments#resource-limits), checked November 27, 2026, specifies approximate ceilings for its managed Claude Code cloud sessions: 4 vCPUs, 16 GB RAM and 30 GB disk. These may change. It does not advertise a selectable discrete GPU or graphics-driver configuration in that resource specification. Do not assume a hardware-accelerated game can run just because Chromium, Blender or an engine launches. Test the actual graphics backend.

The managed environment can terminate memory-heavy jobs. It also has command and idle-session lifecycle limits, documented [here](https://code.claude.com/docs/en/cloud-environments#time-limits). A full engine install, source checkout with LFS, caches, intermediate builds, texture bakes and video captures can quickly exceed the disk budget.

These constraints concern Anthropic-hosted execution, not Claude Code running on your own hardware. Claude's [Remote Control](https://code.claude.com/docs/en/remote-control) and [self-hosted environment options](https://code.claude.com/docs/en/claude-code-on-the-web) are alternatives; consult current plan, organization and setup requirements. Likewise, other AI coding products may have different limits. Do not assume all cloud products lack GPU support: [GitHub Actions larger runners](https://docs.github.com/en/actions/reference/runners/larger-runners) include GPU options for eligible organizations.

| Dimension | Managed coding sandbox (Claude example) | Self-managed Azure example |
| --- | --- | --- |
| CPU / memory | Approx. 4 vCPU / 16 GB | Choose SKU; T4 examples 4 vCPU / 28 GiB or 8 / 56 GiB |
| Disk | Approx. 30 GB | Size persistent managed disks to your assets/builds |
| GPU | No selectable GPU advertised in cited spec | Choose a GPU SKU and supported driver |
| OS / graphics | Managed environment | Windows or Linux, configured graphics backend |
| Persistent toolchains | Session environment/cache policies | Persistent disks, versioned images, your cleanup policy |
| Parallelism | Product session/usage limits | Regional quotas, capacity, agent limits and budget |
| Administration | Provider handles environment | You patch, monitor and secure it |

Sources: [Anthropic environment limits](https://code.claude.com/docs/en/cloud-environments), [Azure T4 sizes](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/ncast4v3-series), [Azure VM quotas](https://learn.microsoft.com/en-us/azure/virtual-machines/quotas).

## Benefits and constraints

- Run actual hardware graphics tests: Direct3D on Windows, Vulkan/OpenGL on Linux, appropriate engine backends, and GPU-accelerated Chromium/Electron where supported.
- Keep large asset libraries and toolchains close to execution. Fetch code by commit; cache immutable assets by checksum.
- Test several independent features simultaneously. A four-hour serial queue of independent one-hour jobs can ideally finish in about one hour on four free workers, before provisioning, coordination and integration overhead.
- Reproduce issues under a consistent driver and game build. Validate on physical consumer hardware too; a cloud GPU is not a substitute for a Steam Deck, headset or phone.
- Separate performance measurements from builds and other GPU jobs. More servers can make measurements less noisy if the jobs are isolated.

More agents can also create more merge conflicts, duplicated changes and API costs. Parallel work only helps when tasks are well defined and independently testable. Extra GPUs do not increase model context length or remove provider rate limits.

## Why local resource contention limits AI subagent throughput

Even if an AI model runs in the cloud, its coding agent's build commands, game processes, asset exports and test runners may execute on your computer. A single machine can become the bottleneck long before you reach the AI provider's concurrency limit.

| Resource | Many agents on one workstation | Agents with dedicated remote execution |
| --- | --- | --- |
| CPU | Builds, bundling and tests compete | Independent jobs can use separate CPU allocations |
| GPU and VRAM | Game instances and renders compete; captures become noisy | Exclusive GPU windows or separate GPUs isolate heavy jobs |
| RAM | Editors, browsers and engines can trigger paging or out-of-memory errors | Each worker has its own memory budget |
| Disk | Asset caches and intermediate builds compete for space and I/O | Persistent per-worker storage and caches absorb most heavy work |
| Developer experience | Local desktop can become sluggish or unavailable | Coordinator stays responsive for review and interactive work |

For illustration, imagine four independent jobs taking 30 minutes each on otherwise idle workers. Running them serially takes two hours; four available workers could finish the execution phase in about 30 minutes, excluding setup, transfers, agent reasoning and integration. On one overloaded workstation, running four jobs at once may take even longer than serial execution. Benchmark actual wall-clock time, completed accepted tasks per hour, local resource usage, queue delay and cost per accepted task before expanding.

Use CPU-only workers for jobs that do not need a GPU. Assign heavy graphical jobs to GPU workers. Keep the number of simultaneous subagents within provider usage limits and the fleet's measured capacity. More machines increase execution capacity, not necessarily the number of AI sessions your subscription permits.

## Budget before scaling

Estimate monthly cost as the sum of VM hourly price times allocated hours for every VM, plus persistent disks, snapshots, public networking, egress, licenses and AI usage. Check the [Azure pricing calculator](https://azure.microsoft.com/en-us/pricing/calculator/) for your region, OS and SKU. Avoid quoting a single worldwide hourly rate.

Illustration only: eight VMs at a hypothetical $1/hour for eight hours cost $64 in VM compute, before additional charges. They would cost $192 for 24 hours. A real estimate should use actual individual SKUs and rates.

Set spending alerts, a maximum number of active workers, automatic shutdown where safe, and a human approval rule for new paid capacity. Azure budgets are alerts, not guaranteed hard spend caps. Drain jobs, persist results and deallocate idle VMs (not merely shut down inside the guest). Disk and other charges may continue; deallocated VMs may still count against quota. Start with two GPU workers and add capacity after measuring job queue time, GPU utilization, cost per accepted task and integration rework.
