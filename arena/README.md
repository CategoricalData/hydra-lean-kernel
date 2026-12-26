# Arena definitions

One directory per host, `arena/<host>/`, holding `checker.yaml`, `build.sh` and `run.sh`, and `arena-rev`, the arena commit everything here is tested against (toolchains, tests, expected outcomes and the export format all depend on it).

`checker.yaml` is a template in the format of the arena's `schemas/checker.json`. The arena names a checker after its file and loads only its own `checkers/` directory, so for a local run the template is copied or linked into an arena checkout at `arena-rev` as `checkers/hydra-lean-kernel-<host>.yaml`, with a local `url` and a `ref`; a `rev` is filled in only in a submission. These files are for local runs; see [`docs/arena-build.md`](../docs/arena-build.md). Submitting to the arena is the maintainer's decision.
