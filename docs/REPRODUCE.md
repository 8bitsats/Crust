# Reproduction protocol (proposed)

The first comparison is not yet executed. The commands below only illustrate the existing Crust entry point documented in its repository. Run from your own reviewed checkout at the Crust pin in sources.json. Install dependencies through the documented, trusted package sources. Use a fresh local environment without wallet or network credentials.

- In the pinned Crust checkout, follow its first-program guide and compile its documented ordinary counter example using the existing CLI.
- Select the corresponding ordinary counter from each pinned Lean-SVM checkout, inspect the ABI and arithmetic semantics, and reproduce the upstream documented local build. If the interfaces differ, use a separately reviewed adapter or report the cases as not comparable.
- Compare normalized outputs on synthetic cases. Keep each compiler's actual artifact and toolchain hash. Measure the same accepted cases in the same local VM independently of proof status.
- Separate setup/compile timing (cold and warm), binary size, measured compute, replay counts and proof verdicts. Unknown or unsupported stays unknown. Publish attempted, passed, refused, and excluded counts and justification.

Do not assume that a matching benchmark guarantees correctness. No live network actions or deployments are part of the baseline.
