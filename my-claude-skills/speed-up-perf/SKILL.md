---
name: speed-up-perf
description: Turn a vague "make it faster" request into reproducible measurements of a real user path and small, evidence-backed fixes. Use when investigating slow startup, scrolling, rendering, long lists, memory growth, or adding a benchmark or performance gate.
---

# Speed Up Performance

Measure the user path, find where the time or memory goes, remove that work, and prove it. This is guidance, not a quota: survey broadly, follow measured cost, and reject attractive changes that do not help the workload people actually run. Report first; change code only when asked.

## Agree on scope

- Pin down the user-visible endpoint (first paint, list scrolls at 60 fps, app interactive, search results shown), the workload range, the device or resource constraints, and when to stop.
- Keep layers separate. A fast data layer does not prove a fast render, scroll, or input response. Backend/model/network latency is excluded when measuring local overhead; say so instead of calling the result total latency.
- Read the current code and tests, not a stale branch or an old PR description that may describe an abandoned approach. Separate measured, estimated, and remembered evidence.

## Survey user paths, then rank

Candidate paths: cold start, first load of existing data, reopening, resuming; large and long-running data (many items, huge single items, deep nesting); first usable paint, paging, scrolling, expanding details, activating a hidden tab or screen; live updates and reconnects including cancellation and teardown.

- Vary cost drivers independently: bytes, record counts, item counts, nesting, visible views. Ten thousand tiny identical rows is not "realistic" until you know which user operation it stresses. Include typical and tail cases, not a huge matrix.
- Rank by observed latency, CPU and allocations, retained memory, frequency, and confidence. For each candidate name the real caller, the repeated work, the expected complexity, the smallest falsifiable fix, and the behavior that must stay the same. A suspicious loop, an unused cache, or a big file is not evidence of a bottleneck.

## Build a realistic benchmark first

Before changing production code, write a measurement card (see [measurement card](references/measurement-card.md)): user operation and completion condition, workload constants and seed, entry path through production code, clock and cold/warm rules, memory method, verdict rule, and the tests that guard behavior.

- Generate fixed inputs from checked-in constants. Never copy real user data, paths, tokens, or recognizable text into fixtures, logs, or screenshots. A benchmark must not depend on the home directory, ambient repo, or network.
- Measure the shipped artifact: release build, minified bundle, R8-enabled APK, Release-configuration iOS build, built Electron app. Debug builds, source loaders, and emulators in debug mode distort results.
- Do not add a production export just for measurement or copy the algorithm into a "benchmark version."
- Same input, validation, completion condition, and reachable output on both sides of a comparison. Parse-and-discard is not comparable to parse-and-retain.
- Cold samples use a fresh process or app launch; warm samples retain the intended cache. Setup must not secretly warm a cold scenario.
- Report all raw samples and the aggregate that decides. Budgets are constants in the repo. Do not widen a budget or pick a lucky run to hide a regression. Calibrate any timing budget on the actual CI runner or device class.
- Measure end-to-end latency separately from component phases. Track retained memory with intended objects still reachable, and transient pressure separately (constrained heap, peak). Faster with unbounded retention is not a win.
- For UI responsiveness use real input and observe the resulting frame. Include the final stall, distinguish scheduled timers from actual input, and bound synthetic producers so catch-up bursts do not invent a different workload. Fake DOMs and unit-level folds cannot establish responsiveness.

Tools by stack: Android uses Macrobenchmark, Perfetto/System Trace, Compose recomposition counts, Android Studio profiler; web uses DevTools Performance panel, Lighthouse, `performance.mark/measure`, long-task observer; iOS uses Instruments (Time Profiler, Allocations, Hangs), `os_signpost`, XCTest `measure`; Electron/Code-OSS uses the main and renderer profilers plus startup timing marks.

## Prove the regression, then remove work

1. Run the unoptimized workload and save command, revision, platform, fixture size, raw numbers, verdict.
2. Shrink the scenario until it still hits the real bottleneck. List falsifiable hypotheses, then use profiles, allocation samples, work counts, or phase timings to tell them apart.
3. Change one causal factor at a time. Re-run the focused scenario and its end-to-end parent.
4. Require a negative control: the tightened assertion must fail on the original code or when the targeted cost is reintroduced. A budget so loose the regression passes protects nothing; one below the measured noise floor is flaky.

Patterns worth testing, not automatic prescriptions:

- Keep compact representations compact through downstream readers; avoid per-item objects when the consumer wants one aggregate.
- Remove duplicate parsing, copying, and validation only after identifying who owns the data and where trust changes. Same-process typed borrowing is not permission to weaken parsing of files, network, or IPC input.
- Stream transformations and bound intermediate state instead of retaining every stage.
- Split read-only preparation from write/publish work without moving required work past its correctness endpoint.
- Defer inactive-screen and collapsed-detail work, then measure first activation. Deferral is not deletion; syntax-highlighting only the viewport is not virtualization. Lazy lists (`LazyColumn`, `List`/`LazyVStack`, windowed DOM) are real virtualization.
- Stabilize identities and narrow subscriptions so one changed node does not invalidate the whole list: stable keys and `remember`/`derivedStateOf` in Compose, `Equatable` rows and fine-grained `@Observable` in SwiftUI, keyed diffing or per-row updates on the web.
- Prefer a suitable data structure over repeated shifting, scanning, or rebuilding, and measure the whole consumer path.
- Cache or share in-flight work only with explicit invalidation, bounded retention, independent cancellation per waiter, and a disposal owner. Do not cache expanded forms just to make a repeated benchmark look fast.

## Preserve behavior and resource ownership

- Run or add the narrow tests for output, ordering, paging, errors, cancellation, concurrency, and disposal. Do not silently truncate data, skip results, or change lifecycle semantics to hit a number.
- State any deliberate visible difference and check it on screen. Product-visible UI changes need a screenshot or short recording as evidence.
- Reject an optimization when the gain disappears end-to-end, a typical workload regresses materially, complexity outweighs a small gain, or cancellation, retention, or durability cannot be explained and tested. Note the rejected hypothesis in a line.

## Report

Summarize each result as: workload, before/after absolute values and ratio, endpoint and memory semantics, behavior evidence, negative control, exact commands run, exclusions. Separate fresh local measurements from remembered or CI numbers. Stop at the agreed scope and keep a short ranked follow-up list instead of chasing unrelated wins. When implementing later, give only the changed files with exact paths and copy-paste build and run commands.
