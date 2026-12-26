# Entry-point contract

Every host's entry point (`hydra.lean.kernel.overlay.<host>.Main`) behaves the same way, so that the arena scores verdicts and never crashes.

- **The verdict is computed in `.hydra`:** accepted, rejected or declined, each with a reason.
- **Output:** the entry point prints exactly one line `verdict: accepted|rejected|declined` (followed by the reason) and only then exits `0`, `1` or `2`, as the [Lean Kernel Arena](https://github.com/leanprover/lean-kernel-arena) expects.
- **Any other failure exits `70`:** I/O errors, stack overflow, out of memory, internal errors. An uncaught exception exits `1` on the JVM, CPython and GHC, which the arena would read as a rejection, so every host catches everything at the top level. That cannot cover failures before `Main` runs (a JVM that fails to start, a Python import error), so `arena/<host>/run.sh` passes on exit `0`, `1` or `2` only when the matching `verdict:` line was printed, and otherwise exits `70`.
- **Unknown export format versions are declined.** The arena's export format is still changing.
- **Large stacks:** each host raises its stack or recursion limit (JVM thread stack size, Python recursion limit, GHC RTS options), since Lean terms nest deeply.
- **"Identical verdicts"** across hosts is defined over accepted, rejected and declined. Timeouts and resource failures are recorded separately, not counted as disagreements.
