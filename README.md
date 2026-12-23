# Crust-SVM

A research toolchain for native Crust-to-Solana sBPF compilation and independently checkable evidence. The goal is a stable Crust frontend, deterministic native code generation, and a precise account of what each verification step establishes.

**Crust-SVM is not a released standalone compiler yet.** The existing Apache-2.0 [Crust compiler](https://github.com/Solizardking/Crust) is the implementation baseline. [Toly's Lean-SVM](https://github.com/aeyakovenko/lean-svm) and the [Solizardking fork](https://github.com/Solizardking/lean-svm) are reference toolchains, not renamed dependencies. Their results are not Crust-SVM results.

## Start here

- [Architecture and first milestone](docs/ARCHITECTURE.md)
- [Pinned source manifest](sources.json)
- [Comparison protocol](docs/REPRODUCE.md)

The first milestone compares ordinary counter and pure arithmetic behavior on synthetic local inputs using the same runtime and equivalent semantics. No signing, RPC, deployment, wallet, or funds. We will report unsupported paths and discrepancies, not silently remove them.

## Evidence policy

Keep source model, emitted artifact checks, local runtime observations, and deployment correspondence separate. Do not label an unknown result as proved. Proofs from Lean-SVM do not automatically apply to another compiler. No production safety or performance superiority claim is made.

Research only, unaudited.
