# drone-swarm-coverage-optimizer

> Project status: **problem definition stage**. No implementation yet — this
> README currently documents the problem the project will solve. Formal
> mathematical formulation, code, and results will be added in later stages.

## Problem

**Context.** In precision agriculture, a fleet of UAVs (drones) is used to
spray and/or monitor crops over a large field. A single drone cannot cover
the whole field on its own battery, so multiple drones need to be coordinated.

**Environment.** The field is represented as a rectangular grid of `N x M`
cells. Some cells are obstacles or no-fly zones and cannot be entered or
serviced (e.g. structures, water bodies, restricted areas).

**Fleet.** There are `D` drones. For now they are homogeneous: every drone
has the same battery capacity `B` and speed. All drones depart from, and
recharge at, a single fixed depot.

**Movement.** Drones move between orthogonally adjacent cells (up / down /
left / right — 4-connectivity, Manhattan distance). No diagonal moves.

**Task.** Every valid (non-obstacle) cell requires exactly one service:
either spraying or monitoring. Spraying and monitoring have different
service costs (battery/time) — spraying is expected to cost more than
monitoring. Every valid cell must be serviced by exactly one drone (full
coverage).

**Battery constraint.** A drone's battery is consumed by movement (one unit
per step) and by servicing cells (the task-dependent cost above). Total
consumption between leaving the depot and returning to it cannot exceed `B`.
A drone can return to the depot to recharge and go back out multiple times
during the mission — it is not limited to a single trip.

**Parallelism.** All drones operate simultaneously. The total mission time is
determined by whichever drone finishes last — this is what the objective
below is built around.

**Decision to make.** How to partition the set of valid cells among the `D`
drones, and in what order each drone visits its assigned cells (including
any recharge stops at the depot).

**Objective.** Minimize the makespan: the time until the last drone finishes
its assigned coverage.

## Current assumptions / scope

These are simplifying choices for the current stage, not permanent
constraints on the problem:

- Single depot (no multiple bases).
- Homogeneous fleet (same battery capacity and speed for all drones).
- 4-connectivity grid movement (no diagonals).
- Two task types (spray / monitor) with distinct, fixed service costs.

## Possible future extensions

Not implemented, kept here as context for where the problem could grow:

- Heterogeneous drones (different battery capacity / speed per drone).
- Priority zones (some cells more urgent than others).
- Multiple depots.
- Dynamic obstacles or weather effects.

## License

MIT — see [LICENSE](LICENSE).
