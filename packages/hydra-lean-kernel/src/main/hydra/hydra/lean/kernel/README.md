# Checker modules

The checker's `.hydra` modules, in the `hydra.lean.kernel` namespace: for example the export format, universe levels, expressions, reduction, definitional equality, declarations, and the verdict. The package manifest (`packages/hydra-lean-kernel/package.json`) is added with the first module.

- **UDFs** (this project's performance primitives) are declared under `hydra.lean.kernel.lib`, each with a default implementation in Hydra terms; see [`docs/udfs.md`](../../../../../../../../docs/udfs.md).
- **Tests** are modules under `hydra.lean.kernel.test`, following Hydra's convention of test modules in the main source root.

See [CategoricalData/hydra#1064](https://github.com/CategoricalData/hydra/issues/1064) for the planned subset.
