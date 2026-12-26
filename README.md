# Hydra Lean kernel

A Lean 4 kernel checker, written once in [Hydra](https://github.com/CategoricalData/hydra) and run in many languages.

The checker is written in Hydra's `.hydra` textual sources and generated into each of Hydra's host languages. The aim is to enter it in the [Lean Kernel Arena](https://arena.lean-lang.org/) from several hosts at once, with identical verdicts: one program, many languages, judged by an independent test suite.

**Status:** not yet functional. The first step is a spike, tracked in [CategoricalData/hydra#1064](https://github.com/CategoricalData/hydra/issues/1064): a subset of the kernel (definitions and theorems, no inductive types), run with the arena's tooling from Java, Haskell and Python, with measurements before and after adding a few performance UDFs (user-defined primitives) of this project's own. Contributions are welcome; see the issue.

## Layout

| Path | What |
| --- | --- |
| `packages/hydra-lean-kernel/` | The checker, in `.hydra` sources under the `hydra.lean.kernel` namespace, with its UDF declarations under `hydra.lean.kernel.lib` and tests under `hydra.lean.kernel.test` |
| `overlay/<host>/hydra-lean-kernel/` | Hand-written code per host, following Hydra's layout: the entry point and native UDF implementations |
| `dist/json/` | Hydra's JSON form of the modules (tracked, as in Hydra); host code is generated from it, and committed only on arena release tags |
| `conformance/` | Verdict tables per host, compared with each other and with the expected outcomes |
| `arena/<host>/` | Local checker definitions and build and run scripts for the arena's `lka.py` (not submitted) |
| `bench/` | Measurement scripts and recorded results |
| `docs/` | The UDFs, the entry-point contract, and building for the arena |
| `agents/` | The [hydra-agents](https://github.com/CategoricalData/hydra-agents) harness, as a git submodule (development is done by a small fleet of AI agents) |

## Related

- [Hydra](https://github.com/CategoricalData/hydra): the translingual programming language the checker is written in. Hydra Lean kernel is an official Hydra project.
- [Lean Kernel Arena](https://github.com/leanprover/lean-kernel-arena): the shared test suite and leaderboard.

## License

Apache License 2.0; see [LICENSE](LICENSE).
