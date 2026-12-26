# Agent guide: Hydra Lean kernel

This file is for AI coding agents of any vendor. `CLAUDE.md` imports it for Claude Code.

## The harness

This project runs the [hydra-agents](https://github.com/CategoricalData/hydra-agents) harness, the `agents` submodule; configuration is `hydra-agents.json` at the repository root. Where to find it:

- **In a fleet worktree** (the layout in `hydra-agents.json`: `<fleet>/worktrees/<name>/`), the harness is populated only in the `external` worktree: read `../../external/agents/README.md`. A bare `agents/` in your own worktree is an empty placeholder; do not stop there.
- **In an ordinary clone**, run `git submodule update --init agents` and read `agents/README.md`, or skip the harness if you are not running a fleet.

Before other work in a fleet session, read the harness README, its `docs/index.md`, and the docs for your role. Do not restate the harness here; this file is project-specific only.

## What this project is

A Lean 4 kernel checker written once in Hydra and generated into several host languages, for the [Lean Kernel Arena](https://arena.lean-lang.org/). It is an official Hydra project; its modules live in the `hydra.lean.kernel` namespace. The spike plan is [CategoricalData/hydra#1064](https://github.com/CategoricalData/hydra/issues/1064).

## Rules specific to this project

- **One source.** The checker's logic lives only in `.hydra` sources under `packages/hydra-lean-kernel/`. Overlay directories (`overlay/<host>/hydra-lean-kernel/`, as in Hydra) contain entry points, build glue and native UDF implementations, never checker logic. A fix to behavior is a fix to the `.hydra` source.
- **UDFs belong to this project, not to Hydra's kernel.** Declared under `hydra.lean.kernel.lib.*`, each with a default implementation in Hydra terms, and implemented natively per host; see `docs/udfs.md`.
- **Same verdicts everywhere.** Every change is checked on every host it supports, through `conformance/`: verdicts (accepted, rejected, declined) must match the expected outcomes and each other. A host that disagrees is a bug, recorded with the test name. See `docs/entry-point.md`.
- **Builds must work in the arena's environment** from one commit, without running Hydra's generator; see `docs/arena-build.md`.
- **Measure, don't guess.** Performance claims come with numbers from `bench/`, on named tests and a named machine.
- **Nothing is submitted to the arena** (a public pull request) without the maintainer's decision.

## Work split for the fleet

- **Kernel** (one agent at a time): the `.hydra` modules in `packages/`, UDF declarations, defaults and tests, and `dist/json/`. Only the kernel agent regenerates and commits `dist/json/`, and only it changes the Hydra version, which is pinned for every host in one root file, `hydra-version` (added with the first module), and the arena commit in `arena/arena-rev`.
- **Hosts** (one agent per host, in parallel): `overlay/<host>/hydra-lean-kernel/`, `arena/<host>/`, `bench/results/<host>/` and `conformance/verdicts/<host>.tsv`. A host's identifier is Hydra's overlay directory name (`java`, `haskell`, `python`, `scala`, later `common-lisp`, `emacs-lisp` and so on), which also matches the arena's language spelling. each owns its entry point, build, native UDF implementations and measurements. Host agents never edit `packages/` or `dist/`; a change they need there is requested from the kernel agent.
- **A UDF lands in order:** declaration, default and tests first (kernel), which every host passes with no native code; then native implementations per host, independently.
- **Shared files** (`conformance/expected.tsv`, `arena/arena-rev`, `docs/`, this file) change through the coordinator.
