# 4. Remote builds, visual QA and performance

## Build on the server that will test the game

The coordinator should not have to compile and upload a giant game eight times. Each worker fetches source from Git, resolves the exact SHA, restores dependencies from a versioned cache, downloads required LFS/assets, and builds locally. Save an immutable artifact manifest with source SHA, toolchain versions, asset checksums, build flags, target OS, and output digest. Keep QA and release builds distinct.

Example for a Node-based game (adapt to your package scripts and lockfile):

~~~bash
# Run in a dedicated, clean QA checkout, never a developer's working directory.
git fetch origin
git checkout --detach "$CANDIDATE_SHA"
git rev-parse HEAD
git lfs pull
npm ci
npm run typecheck
npm test
npm run build
~~~

Set CANDIDATE_SHA to a known full commit hash before executing. Not every project defines the above scripts; use its documented equivalents. Use engine-specific CLI packaging for Unity/Unreal/Godot. Never run another lane's mutable build directory or overwrite a stage that has a live reservation. Pin referenced builds until test jobs are complete; prune only unreferenced artifacts.

## Verify the real renderer

- Electron/Chromium: launch on the GPU host with the real supported graphics backend; check chrome://gpu or Electron's GPU information, renderer/adapter name and software-fallback status. Playwright can drive a headed browser on the worker, but a fake display does not guarantee acceleration.
- Windows native engines: check Direct3D adapter and feature level, dedicated VRAM, display context and engine logs. RDP can change the rendering environment.
- Linux: validate Vulkan/OpenGL/EGL as appropriate. Confirm that llvmpipe or SwiftShader is not being used in a hardware performance run.
- Blender: configure the intended GPU compute device for supported rendering, and verify actual GPU use and output. Some operations remain CPU-bound.
- Physical targets: verify real controls, Steam overlay, VR headset/compositor, touch and mobile memory separately. Cloud GPU results cannot certify those devices.

A screenshot proves a frame rendered, not that it rendered on the intended GPU. Record adapter and backend evidence with each test.

## Functional test matrix

For each feature, exercise success and failure paths, pause/resume, retry, save/load, transition, input variants and supported quality levels. Use an actual playable build with real game actions. Capture the sequence, not only the title screen. Compare source SHA and build digest across platforms. A failed or skipped gate must be reported as such.

## Cross-platform and constrained-environment test matrix

Choose the matrix from your intended player hardware and minimum/recommended specifications, not just the most convenient cloud SKU.

| Environment | Example checks |
| --- | --- |
| Windows | Native package launch, Direct3D or selected backend, native dependencies, paths and permissions, controller and store integration |
| Linux | Vulkan/OpenGL, case-sensitive paths, shared libraries, executable permissions, packaging and distribution compatibility |
| macOS | Apple Silicon or Intel where supported, Metal or applicable graphics backend, app signing/notarization, native modules and packaged app behavior |
| Lower-memory environment | Peak process memory, loading transitions, texture residency, recovery from memory pressure |
| Lower GPU / VRAM tier | Frame times, shader warm-up, texture streaming, visual quality and GPU memory exhaustion |
| CPU-constrained environment | Simulation, NPCs, physics, background streaming, input latency and loading times |
| Storage/network-constrained environment | Cold cache, slow downloads, interruption and retry, disk-full handling, offline saves where supported |
| Physical mobile, handheld and VR devices | Actual thermal limits, device graphics APIs, battery, touch, controller or headset behavior |

Use an appropriate smaller VM or a documented resource limit for repeatable constrained tests. For example, a Linux cgroup or systemd scope can cap CPU and process memory when configured with the necessary permissions. Such caps do not reproduce every characteristic of low-end hardware. Reducing display resolution or selecting a low preset also does not simulate lower VRAM or a slower GPU. For those tests, choose real smaller GPU SKUs or actual devices. Apply limits only inside dedicated QA jobs, never to the coordinator or unrelated workers.

Record the specific OS, CPU, RAM allocation, GPU, VRAM, driver, graphics API, preset and resolution. For comparative results, hold everything except the intended variable constant. Assign the same candidate SHA to multiple agents testing different environments, and return a pass/fail/blocked result for each supported platform. The coordinator must not mark the game cross-platform ready when one target remains untested.

## Performance gate

Agree on a scenario, save state, resolution, graphics preset, camera path, warm-up and sample duration. Test cold start separately from steady-state and repeat the same scenario at least three times when practical. Capture:

- Median and 1% low FPS; p95/p99 and maximum frame time (ms).
- Loading time and first-use shader stalls.
- CPU/GPU utilization, VRAM and system RAM peaks, draw calls where available.
- Crashes, context loss, visual regressions and device/backend details.

At 60 FPS the average frame budget is about 16.67 ms. Averages alone hide stalls. Use project-specific thresholds, not a universal target, and compare like-for-like against a known-good baseline. Reject quality reductions that were not authorized.

## Example result

| Test | Baseline | Candidate | Verdict |
| --- | ---: | ---: | --- |
| p95 frame time | 24 ms | 18 ms | Improved, still above 60 FPS frame budget |
| Maximum frame time | 650 ms | 90 ms | Improved |
| Peak VRAM | 7.1 GiB | 7.4 GiB | Investigate trade-off |
| Visual review | Reference | No visible regression in tested route | Pass for that route |

Numbers above are illustrative, not measured game results. A result is only accepted after meeting the task's criteria and independent review.

## Artifact and cleanup policy

Keep per-job logs, screenshots, short videos, timing CSV/JSON and build manifests in a private artifact store with access control, checksums, expiry, and a link in the result report. Do not publish QA data containing player information, credentials, private URLs, or licensed content without review. Limit capture size, monitor available disk, and clear only your own expired outputs.

Every run needs a hard timeout and bounded lock wait. On timeout stop only the task's processes, capture failure evidence, release the reservation after confirming cleanup, and report failure. Do not launch endless retries. The coordinator owns release approvals, and production credentials never belong on routine QA machines.
