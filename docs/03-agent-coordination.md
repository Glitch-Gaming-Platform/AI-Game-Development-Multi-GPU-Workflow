# 3. Coordinate AI agents and Git

## One coordinator, multiple independent workers

The coordinator can be a local AI coding agent with authorized terminal access, a human operating several agents, or an orchestrator you build. Use SSH, a controlled remote-command tool, approved self-hosted coding environments, or a private CI runner. Agents can run locally and dispatch heavy jobs to servers, or run directly on the workers with properly licensed AI clients. An SSH connection does not automatically give a hosted AI agent access to your network. Do not open the fleet to the internet to make an agent connect.

The coordinator reads the game's architecture and AI instructions first. Assign tasks by subsystem rather than vague prompts such as "improve the whole game." Each lane gets one primary machine, a unique ID, a task card, explicit allowed files, a base commit, acceptance criteria, a time budget and a reporting path. Use [the prompts](../templates/AGENT-PROMPTS.md) as starting points.

## Example campaign

| Lane | Work | Host |
| --- | --- | --- |
| STORY | Fix gameplay progression and checkpoint behavior | Linux 1 |
| GATE | Typecheck, unit tests, integration gates | Linux 2 |
| ART | Blender model/animation iteration | Linux 3 |
| PERF-L | Linux GPU profiling and regression checks | Linux 4 |
| PERF-W | Windows rendering and shader stalls | Windows 1 |
| INPUT | Controller/keyboard interaction and menus | Windows 2 |
| BUILD | Desktop packaging and smoke tests | Windows 3 |
| QA | Independent end-to-end playthrough | Windows 4 |

This is an example assignment, not a fixed requirement. Swap assignments according to the actual queue. Do not run concurrent performance captures on a host with a Blender bake or build competing for resources.

## Operating protocol

1. Human sets scope, spending, quality and release constraints.
2. Coordinator fetches main, reads docs and records a baseline SHA. It checks the ownership board and books workers.
3. Worker acknowledges the task, files, base SHA, deadline and machine. If another lane owns a shared file, request an interface change rather than silently edit it.
4. Worker uses an isolated branch/clone (or a carefully coordinated shared checkout if your policy requires it), edits only assigned files, commits small changes and publishes an explicitly named candidate branch when authorized.
5. The test worker fetches the exact candidate SHA and builds/tests it independently; record the base, patch hash if applicable, and actual tested SHA.
6. Worker returns a result report: changed files, tests, screenshot/log locations, renderer, failures, known issues and commit SHA. "It should work" is not verification.
7. Coordinator reviews source and visual results, reruns integration checks after resolving conflicts, and merges/pushes accepted changes to protected main without force-pushing.
8. Update docs and ownership, release locks, stop only processes owned by the task, and hand off unresolved work. Never promote an unverified snapshot.

## Git examples (editing checkout)

~~~bash
git fetch origin
git switch -c agent/story-checkpoints origin/main
git rev-parse HEAD
# Make only the scoped edits; run your tests.
git diff --check
git add path/to/changed-file path/to/test
git diff --cached
git commit -m "Fix checkpoint resume behavior"
git push -u origin HEAD
~~~

Use a pull request by default. A coordinator-only guarded main push is another pattern where it is authorized. Avoid git add . on shared projects, global resets, broad cleans, stashes of another agent's work and force pushes. On binary assets, assign explicit ownership to avoid unmergeable edits; use LFS and file locks where supported. Do not let all agents rewrite the same architecture document.

Maintain one append-only activity log and one task/status record per lane. A coordinator-owned task board records state (queued, assigned, running, blocked, review, accepted, done), owner, allowed files, dependencies, host, SHA and lease expiration. Use a single writer, GitHub Issues or a transactional queue, not uncontrolled concurrent writes to one JSON file.

## Server booking and resource locks

A coordinator-side reservation ledger should atomically grant one exclusive GPU timing lease per host. Other resource classes such as builds/tests can have separate limits if measured not to interfere. Reserve a host for a bounded window, record owner/job ID, start, expiry, heartbeat and maximum run time. Reject overlaps for exclusive jobs; record explicit timeouts and never mark an expired job successful.

Before reassigning a timed-out host, verify the prior job really stopped; a stale lock alone does not kill a process. Use tracked PIDs or scheduler job IDs and process groups, and terminate only owned tasks. Prefer FIFO or explicit priority for shared gates. Reserve build time before the GPU window.

For a minimal two-server workflow, a human/coordinator can assign exclusive slots manually using the task card; no queue software is required. At scale use a database/CI scheduler with atomic claims, heartbeats and recovery. GitHub Actions self-hosted runners can run trusted workflows, but do not expose persistent privileged runners to arbitrary public fork pull requests. See [GitHub runner security](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions).

## Use AI with context, not unlimited permissions

Store stable architecture, conventions, test commands and platform rules in docs/ and AGENTS.md (plus CLAUDE.md where relevant). Give agents only the current task and relevant docs, not a dump of unrelated conversation history. Require human approval for paid infrastructure changes, credentials, production uploads and destructive operations. Use an access broker or explicit tool allowlists. Do not disable permissions globally to speed up development.

The [AI game-development prompt library](https://github.com/Glitch-Gaming-Platform/AI-Prompts-For-Game-Development) helps define consistent tasks. The [Glitch MCP](https://github.com/Glitch-Gaming-Platform/Glitch-MCP) can supply supported game development prompts, game data, marketing research and progression operations to a compatible client. Keep MCP tokens in a secret store, give read access first, review mutations, and do not confuse MCP with a remote machine control plane.

## Recovery and handoff

When an agent loses context or a VM restarts, resume from the task card, latest commit, current ownership and results, not its old chat. Re-fetch and verify the intended revision. Revalidate the GPU after a restart. Incomplete work remains explicitly unverified until reviewed. Preserve logs and approved artifacts privately; never claim all hosts or tests passed if any were skipped.
