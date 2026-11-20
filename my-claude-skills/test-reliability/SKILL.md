---
name: test-reliability
description: Design, review, and diagnose tests that fail nondeterministically from concurrency, shared ports or paths, clocks, global state, subprocesses, or async teardown. Use when adding such tests, chasing a flaky test or CI failure, or reviewing test isolation.
---

# Reliable Tests

Build tests that stay correct under the real execution topology (parallel workers, shared hosts, CI on other platforms), not just alone on a quiet machine. For diagnosing an existing flake, read [references/flake-diagnosis.md](references/flake-diagnosis.md). A diagnosis-only request stays read-only: report cause and evidence unless a fix is also requested.

## Model the topology

Assume these layers can overlap unless the config proves otherwise: tests in one file; separate files or workers; independent test processes; separate CI jobs on a shared host or emulator.

Process isolation does not isolate host ports, predictable file paths, databases, sockets, emulators/simulators, or inherited child processes. For each acquired resource identify: owner, atomic allocation, readiness signal, registered cleanup, and quiescent completion signal.

Do not serialize a whole suite because one fixture lacks isolation. Narrow the exclusive scope or fix the allocation first. A sequential block cannot protect a host resource from another process.

## Allocate atomically

- Servers bind port 0 and read the assigned address after the listening event. Never scan for a free port and bind it later.
- Private temp directories per test (`mkdtemp`, `TemporaryFolder`, `NSTemporaryDirectory` plus a UUID); no predictable shared paths.
- Unique namespaces for shared databases, sockets, sessions, and output locations. Use exclusive creation where a path must not exist.
- Keep stable recorded identifiers separate from ephemeral transport addresses; translate inside the fixture.
- Literal paths or URLs used only as parser input or expected values are not acquired resources; leave them.

## Contain global state

Environment variables, working directory, fake timers/clocks, locale and timezone, module mocks, singletons, registries, console hooks, global fetch/HTTP interception, `Dispatchers.setMain`, `UserDefaults`, and `localStorage` are exclusive mutable resources. Prefer an injected dependency. When mutation is required: capture whether the original was absent or present, restore exactly that, register restoration immediately, wrap the smallest scope in try/finally, keep an after-each fallback, and intercept only the exact call the fixture owns.

## Respect platform-owned semantics

CI or teammates may run another OS, and a value the OS owns may not round-trip.

- Writing a value back is safe only if the assertion tolerates failure. Restoring a file mtime to prove invalidation works everywhere; restoring it to prove validity assumes lossless timestamps (NTFS ticks are coarser than a fractional millisecond). Take the expected value from a fresh read.
- Windows environment variable names are case-insensitive; `http_proxy` and `HTTP_PROXY` collide.
- Windows releases file handles late; rename or delete needs a bounded retry sized to measured contention.
- Windows lacks POSIX permission and signal semantics: use an explicit platform skip with a reason, not an assertion weakened everywhere.
- Emulator, simulator, and device differences (animations, locale, timezone, API level) belong in the fixture, not in sleeps.

## Budget timeouts

A per-suite or per-case timeout overrides the runner's global timeout rather than yielding to it, so a low value lowers what CI granted. A suite bound by process creation takes the lane's budget; a tighter value needs a stated reason. Raise hook (setup and teardown) budgets together with the test budget, or contention fails in teardown instead. When a timeout is the subject, keep the outer wait far larger than the timeout under test.

## Synchronize on state

A fixed sleep is not evidence that setup finished or cleanup settled.

- Wait for a readiness event, handshake, state change, owned promise, or externally observable condition (Compose idling, `advanceUntilIdle`, `waitFor`, expectations).
- Use deferred promises or barriers to place a race at a deterministic point and prove the operations overlap.
- A timeout only bounds a wait; it is never what makes the assertion correct.
- Do not assert scheduler-dependent ordering unless ordering is the behavior. When time is the subject, inject or fake the clock and always restore real timers.

## Dispose to quiescence

Register cleanup immediately after acquisition so a failed assertion still releases it. Cleanup stops new callbacks, detaches listeners, restores global hooks, terminates owned work, and awaits child exit, server close, or worker termination. Calling `abort()`, `close()`, or `kill()` without awaiting completion is incomplete teardown. If late completion is possible, show disposal stops it from mutating another test.

## Prove the regression

- Watch an ordinary regression test fail before the fix when practical.
- For a new guard or lint rule, temporarily introduce the rejected case and see it fail.
- For a race, use barriers to prove overlap; repeated runs alone are not a race test. Stress runs supplement a deterministic test, never replace it.
- For ports, sockets, or shared paths, run independent test processes concurrently when cross-process isolation is the fix.
- When a fixture spawns a child with a deadline, assert no signal or timeout ended it before asserting exit status, so a killed child reports as a timeout.
- Verify external state (files, logs, events, exit codes), not the component's self-report.

## Reject flake-masking fixes

Do not present these as root-cause fixes: raising a timeout without naming the awaited state, adding retries, making everything serial, swallowing an error or unhandled rejection, weakening an assertion, normalizing away unstable output, or adding a sleep before cleanup or assertion. Retries are acceptable only at a documented transient external-service boundary. Restoring a budget the lane already granted, or sizing a bounded retry to contention you measured, is not masking.

## Validate and report

Run the smallest focused regression, then only the evidence the change owns: global mutation needs restoration evidence; lifecycle or subprocess work needs teardown evidence; shared ports or paths need concurrent-process evidence; a new guard needs a negative control. Use the `pre-push-checks` skill to choose outgoing commands. Report exact commands and results; never call retries, skips, or pending CI a pass.
