# Building for the arena

**Rule: the arena never runs Hydra's generator.** The checker is generated into each host language here, and each host's generated code is entered in the arena as its own checker, built from one commit with the arena's toolchains (plus network access). Anyone can verify that Hydra regenerates the submitted code byte for byte from the `.hydra` sources at the recorded Hydra version.

What the arena provides (from its `lka.py`, `flake.nix` and CI workflow, 2026-12-26):

- It fetches one commit (`git fetch --depth 1 origin <rev>`), **without submodules**, and runs `build` and `run` in the repository root.
- Toolchains are those of its `flake.nix`: `ghc` (no cabal or stack), a JDK (no Maven, Gradle or sbt), `python3`, `nodejs`. There is no SBCL, Clojure, Emacs or Guile yet. Builds have network access.
- The flake supports `x86_64-linux` only, so local arena runs need Linux (a machine or a container) and an arena checkout at the commit recorded in `arena/arena-rev`.
- Each checker runs as its own CI job on an 8-CPU, 16 GB runner.

Consequences for this repository:

- **Generated code.** Commits entered in the arena contain the generated host code. As in Hydra, `main` tracks only `dist/json/`; a release script (to be written, for example `bin/make-arena-release`) produces a tag that adds `dist/<host>/` (ignored on `main`, so added with `git add -f`) and each host's dependency bootstrap.
- **Reproducible.** The release records the Hydra version used (`hydra-version`) and a script that regenerates `dist/<host>/` and checks it is byte-identical to the tagged code. An entered commit depends only on released Hydra artifacts (Maven, PyPI, Hackage and so on), or carries the runtime it needs.
- **Dependencies.** Hydra's Haskell runtime needs packages that bare `ghc` lacks (aeson, scientific, vector, regex-tdfa and others), so the Haskell build needs its own bootstrap or a `flake.nix` change in the submission. Each host README lists what its build may assume.
- **Enforcement.** Development is mostly on macOS; the arena is Linux. Once the first host builds, a CI job builds each host under the arena's flake at `arena/arena-rev`.
- **Per-host files** live in `arena/<host>/`: `checker.yaml`, `build.sh`, `run.sh`. The YAML calls the scripts, so only its `rev` changes between versions.

## Entering the arena (later)

- The arena's `dir` field names a directory inside the arena's own `checkers/`, not a subdirectory of our repository. Several entries from one repository are separate YAML files with the same `url` and `rev` and different `build` and `run` (as `kefir` and `kefir-wasm` do). All hosts share one tag and one `version`.
- A checker's `timeout` can only shorten a test's limit, which is a multiple of the official checker's time. A timeout scores as declined. `threads` must equal the workers actually used.
- A language the arena lacks needs its schema enum, `LANGUAGES` in `lka.py`, a logo, and a toolchain in `flake.nix`.
- Entering four to nine checkers from one project, in a field of about 35, should be raised on the arena's Zulip thread before any pull request.
- Submitting is the maintainer's decision.
