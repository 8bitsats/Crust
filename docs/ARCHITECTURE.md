# Architecture

```text
.crust source
  → typed program representation
  → explicit native lowering / optimizations
  → sBPF ELF + ABI
  → scoped artifact evidence
  → independent local runtime comparison
```

The current implementation is the pinned Crust repository, not a newly implemented compiler in this repo.

| Layer | Lean-SVM reference | Crust-SVM plan |
|---|---|---|
| Frontend | Lean 4 monomorphic LCNF | Existing Crust language; document accepted syntax and types |
| IR/lowering | Lean-SVM's explicit compiler stages | Document a versioned typed IR contract; reuse Crust lowering where available |
| Optimizer | SSA and register allocation | Measure existing passes; add independently reviewed deterministic stage checks |
| Code generation | Direct sBPF ELF | Existing Crust native emitters; record exact target and supported ABI |
| Validation | Lean-SVM translation validation and scoped proof artifacts | Existing Crust Z3 program/artifact path, then independent validation evidence |
| Runtime evidence | Lean-SVM local test VM fixtures | Same-host, same semantics, pinned local fixtures |
| Developer workflow | Lean toolchain | Crust program workflow without requiring Lean; optional reference research |

The pins in sources.json establish what was inspected, not proof correspondence. Upstream and fork may differ. Preserve copyright, Apache-2.0 license and NOTICE requirements for future reuse; review source-specific licenses before copying. No upstream code is copied in this bootstrap.

## Milestones

1. One ordinary counter and pure arithmetic corpus; compare outputs and rejection behavior on defined synthetic cases.
2. Pin each compiler, artifact, ABI, runtime, fixture digest and exact replay commands. Measure cold/warm compile time, program size and accepted case compute units separately.
3. Reproduce with a fresh local environment; label model vs executable evidence and unsupported features.
4. Define IR/ABI contracts and acceptance rules before broadening the backend.
5. Invite independent review of concrete small milestones before expanding.

This is a research project. It is not a security audit or an operational financial program.
