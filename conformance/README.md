# Conformance

Checks that every host gives the same verdicts, and the expected ones.

- A script (to be written) takes a checker command and a directory of exports and writes `verdicts/<host>.tsv` (test and verdict only, so tracked tables change only when verdicts do; times belong in `bench/`). Each host's table is owned by that host's agent.
- `expected.tsv` (tracked) holds the arena's expected outcome per test, at the arena commit in `arena/arena-rev`: `accept`, `reject`, or `either` for the arena's tests whose outcome is not fixed (where hosts must still agree with each other).
- A compare step fails on any difference between hosts, or from `expected.tsv`, over accepted, rejected and declined (see [`docs/entry-point.md`](../docs/entry-point.md)).

It is independent of host language: adding a host means adding one command. Unit-level tests, including each UDF against its default, are `.hydra` test modules under `hydra.lean.kernel.test`. Whether Hydra's per-host test runners can run a downstream package's test modules is not yet known; finding out is an early kernel task.
