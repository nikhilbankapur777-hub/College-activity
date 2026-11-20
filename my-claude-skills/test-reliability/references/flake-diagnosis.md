# Flake diagnosis

Use only to investigate an existing intermittent test or CI failure. Diagnosis does not authorize a fix, rerun, or CI config change unless asked.

## Freeze the evidence

Record repo, workflow/job, commit SHA, runner or device labels, timestamps, the exact failing test or command, and the first stable failure signature. Keep infrastructure messages separate from test output.

Compare several failing and passing runs, preferring the same SHA; otherwise verify the test and CI config are identical across commits. One passing rerun does not prove an infrastructure fault, and one timeout does not prove a product race. Check whether failures overlap on one host or resource namespace. Link supporting runs rather than pasting large logs.

## Classify from recorded evidence

- **Host-resource collision:** independent processes or jobs acquire the same port, socket, database, predictable path, cache, or emulator.
- **Incomplete lifecycle:** teardown returns before children, workers, streams, servers, or callbacks are quiescent; late output or mutations show up in another test.
- **Global contamination:** results depend on test order or leaked environment, cwd, fake timers, mocks, locale, singletons, or module state.
- **Load-sensitive synchronization:** a sleep, polling interval, or assumed event-loop turn stands in for observable readiness.
- **Platform or entry-path mismatch:** failure consistently follows an OS, shell, filesystem rule, debug vs release build, or entry point. Passing on macOS says nothing about Windows or Linux lanes.
- **Product concurrency defect:** the test controls its resources, reproduces deterministically with explicit overlap, and exposes a real race in shipped behavior.
- **External-service transience:** the failure belongs to a live API or network boundary and matches its documented retry policy.
- **Runner infrastructure:** checkout, dependency download, disk, or runner service fails independently of the test. Require direct runner evidence. If a pool exposes no host metrics, say so; one signature repeating across unrelated branches on one pool is evidence of shared-host contention.

If evidence supports several independent facts, report each. Do not collapse a timeout, signal, exit code, and assertion into one inferred outcome.

## Reproduce the smallest topology

Start with the owning test file or name, and add concurrency only until the signature reproduces:

1. one test process;
2. concurrent tests or files;
3. several independent test processes;
4. the full test command with its configured worker count;
5. separate jobs or runners sharing the implicated resource.

Match config, environment, build mode, and platform. Do not lower a production timeout or add random load just to manufacture a failure. If the signature belongs to a platform you cannot run, stop at the last reachable rung and record that limit rather than substituting a pass on another platform; then use CI as the reproduction, changing one suspected cause per run.

For a suspected race, replace probabilistic timing with a barrier at the contested transition. For a suspected collision, prove simultaneous acquisition of the same identifier, or prove unique allocation removes the conflict.

## Fix at the owner

When a fix is authorized, change the component that allocates, publishes readiness, mutates global state, or owns teardown. Do not hide the failure in a snapshot normalizer, retry wrapper, broader timeout, global serialization, or weaker assertion. Keep stable fixture data separate from live allocation.

## Close the investigation

Done when: the signature has a supported classification; the smallest topology reproduces it (or external evidence suffices and the limit is stated); an authorized fix fails under a negative control or pre-fix state and passes under the same topology after; any required restoration, concurrency, or teardown proof passes; remaining CI checks are reported as passing, pending, skipped, or failing from observed state. Do not rerun until it happens to pass and call that stable.
