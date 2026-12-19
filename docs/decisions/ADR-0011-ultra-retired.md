# ADR-0011: Super-VL takes the escalated repairs when Ultra retires

## Status

Accepted — 2026-12-19. Removes the `ultra` entry of ADR-0005's findings table; the escalation
rule of ADR-0005 is unchanged. Follows [ADR-0010](ADR-0010-nemotron-3.5-migration.md).

## Context

Token Factory retires `nvidia/Nemotron-3-Ultra-550b-a55b` from Serverless on 21 December 2026
and does not reroute requests
([notice](https://docs.tokenfactory.nebius.com/model-deprecations-december-2026.md)). Fabloom
called it for one role, `repairer_escalated`: round 3, or round 2 when a parse failure
survived a repair. After that date such a run would fail instead of repairing, and `fabloom
doctor` would fail every night. The notice recommends `nvidia/Nemotron-3.5-Super-VL`, which
already generates and repairs.

## Decision

- `repairer_escalated` points to the `super` slot. The `ultra` slot is removed.
- The role and the escalation rule stay. They cost nothing while both repair roles share a
  model, and a stronger model can take the role again by changing one line of
  `conf/models.yaml`.
- The `ultra-raw` benchmark arm is removed, because it can no longer run. `routed` and
  `super-repair` now route identically; both stay, since the reports and the frozen baseline
  name them, and they differ again as soon as the role gets its own model.

## Findings

No new benchmark was run: this routing is the one `super-repair` measured on 4 November 2026
(ADR-0010), one run per arm and scenario.

| Arm | v0.1 | Vendors | $/scenario (v0.1 / vendors) |
|---|---|---|---|
| `routed`, escalating to Ultra | 49/49 | 25/25 | $0.0096 / $0.0109 |
| `super-repair`, this decision | 49/49 | 25/25 | $0.0087 / $0.0107 |

- The event logs show no Ultra call in the 74 `routed` runs. Of all 148 runs, 24 needed a
  repair and every one passed after the first round, so none reached the escalation rule. The
  cost difference between the arms is therefore noise, not a saving.
- With the older Nemotron 3 models Ultra did get used: 10 escalated calls across the `routed`
  arm of both sets in October, where `routed` finished 47/49 and 25/25 against 46/49 and 23/25
  for `super-repair`.

## Consequences

- A fabric that Super-VL cannot repair no longer gets a stronger model, only another attempt
  by the same one. The benchmarks contain no such fabric, so they cannot say how often that
  matters.
- Old reports, the baseline and gallery runs keep naming Ultra: they record what ran.

## Alternatives considered

- **GLM-5.4 for escalation.** It may repair what Super-VL cannot, but nothing in the benchmark
  reaches the escalation rule, so its value could not be shown.
- **A Dedicated Endpoint for Ultra.** Always-on paid capacity for a role that no Nemotron 3.5
  benchmark run used (ADR-0010 rejected the same for Nano and Super).
