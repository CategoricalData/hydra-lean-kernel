# haskell overlay

Hand-written haskell code for the `hydra-lean-kernel` package, following Hydra's layout (`overlay/<language>/<package>/src/{main,test}/<language>/...`), in the host namespace `hydra.lean.kernel.overlay.haskell`:

- `.Main`: the command-line entry point, which follows [`docs/entry-point.md`](../../../docs/entry-point.md);
- `.lib.<udf>`: native implementations of the project's UDFs, which must agree with their defaults (see [`docs/udfs.md`](../../../docs/udfs.md)).

No checker logic lives here; see `AGENTS.md`.
