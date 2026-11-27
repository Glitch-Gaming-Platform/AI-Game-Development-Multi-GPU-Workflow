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

## Budget before scaling

Estimate monthly cost as the sum of VM hourly price times allocated hours for every VM, plus persistent disks, snapshots, public networking, egress, licenses and AI usage. Check the [Azure pricing calculator](https://azure.microsoft.com/en-us/pricing/calculator/) for your region, OS and SKU. Avoid quoting a single worldwide hourly rate.

Illustration only: eight VMs at a hypothetical $1/hour for eight hours cost $64 in VM compute, before additional charges. They would cost $192 for 24 hours. A real estimate should use actual individual SKUs and rates.

Set spending alerts, a maximum number of active workers, automatic shutdown where safe, and a human approval rule for new paid capacity. Azure budgets are alerts, not guaranteed hard spend caps. Drain jobs, persist results and deallocate idle VMs (not merely shut down inside the guest). Disk and other charges may continue; deallocated VMs may still count against quota. Start with two GPU workers and add capacity after measuring job queue time, GPU utilization, cost per accepted task and integration rework.
