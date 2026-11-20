# Measurement card

Fill this in before touching production code. Keep it next to the benchmark (comment block or README beside the test).

| Field | Required decision |
|---|---|
| User operation | Exact action and an externally observable completion condition (for example "last row of the list is drawn and input responds") |
| Workload | Fixed dimensions, distributions, seed or constants, and why they cover ordinary and tail use |
| Entry path | Production calls and composition, built artifact used; which external boundaries are faked (network, disk, clock) |
| Clock | What setup is included, cold or warm state, timing start and end, excluded costs |
| Memory | Which objects stay reachable at the endpoint, baseline, GC policy, retained versus transient limits |
| Verdict | Raw samples, chosen aggregate (median, p95), absolute and ratio limits, and the negative control |
| Behavior | The functional tests or snapshots that guard output, plus permitted minor differences |

## Sampling rules

- Run enough repetitions to see the spread (at least 5 for cheap cases, fewer for slow cold starts, but always report all). Discard none silently.
- Fresh process or app launch per cold sample; private temp directories; no shared caches between scenarios.
- Warm samples say which cache they intend to keep.
- Compare reference and candidate back to back on the same machine, with other heavy jobs stopped, thermal state similar (phones throttle).
- Budgets live in source as constants, not environment overrides. Do not scale byte counts or ratios by CPU speed; only time limits may need calibration.

## Memory and responsiveness notes

- Retained memory: force GC (or use a heap dump / Allocations snapshot / DevTools heap snapshot) with the intended result still referenced, then read the size.
- Transient pressure: run under a constrained heap or record peak; faster code that doubles peak memory can crash low-end devices.
- Responsiveness: drive real input events, record frame times or long tasks, include the last stall, and state which of first paint, scroll, paging, live updates, and hidden-but-activated views are covered.

## Result summary template

Workload -> before / after (absolute and ratio) -> endpoint and memory semantics -> behavior evidence -> negative control -> exact commands -> exclusions.
