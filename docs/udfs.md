# UDFs

The checker's performance primitives are user-defined functions (UDFs) of this project, not Hydra kernel primitives. Candidates: native JSON-lines parsing, immutable arrays, memo tables, parallel map ([CategoricalData/hydra#1064](https://github.com/CategoricalData/hydra/issues/1064)).

- **Declared in `.hydra`** under `hydra.lean.kernel.lib.*`, each **with a default implementation in Hydra terms**. The default is the specification and the baseline.
- **Once a UDF exists, the checker calls it through `hydra.lean.kernel.lib.*`.** Measuring it then means switching its native implementation off or on, never changing checker source.
- **Native implementations** live in `overlay/<host>/hydra-lean-kernel/`, under `hydra.lean.kernel.overlay.<host>.lib`. Each must be pure in meaning and pass the same tests as the default.
- **No host behavior may leak into results**: host hash order and native ordering must not affect any verdict or output (Hydra's `docs/getting-started.md` warns that host-native ordering differs from Hydra's).
- **Landing order:** a UDF lands first as declaration, default and tests, which every host passes with no overlay; native implementations then follow per host, independently.

**Status.** Supplying host-specific implementations for a user's primitives is expected to be supported in Hydra soon ([CategoricalData/hydra#954](https://github.com/CategoricalData/hydra/issues/954)); until then the coders redirect only `hydra.core.lib.*` to overlays. The spike therefore starts without UDFs: the checker is first written and measured with today's Hydra libraries, and UDFs are added once native implementations are supported.
