# SHRINCS signer copies: separate reserve and save, two copies, one counter

PQ-01 submission for #339. Model: `ShrincsSignerCopies.lean` (repo root,
next to `ShrincsState.lean`). Finite check:
`docs/shrincs-signer-copies-check.py`.

This is a model of counter handling only, with fictional counter values
and no cryptography. It is separate from `ShrincsState.lean`, which is
cited here but not resubmitted: that model has one signer and reserving
durably advances the counter in a single step. This model splits reserve
and save into separate steps and runs two copies of the same signer
against one durable counter, which is where the extra failure modes live.

## The design being modelled

One durable counter, `saved`: the next value nobody has saved past yet.
Each of the two copies is in one phase: `idle`, `reserved i`, `armed i`,
or `uncertain`.

- **Reserve** picks the current durable value and saves nothing. Both
  copies may reserve the same value. That alone is harmless, because a
  reserved value cannot be signed with.
- **Save** is a compare-and-swap. It succeeds only if the durable counter
  still equals the reserved value, and then moves the counter one past
  it. Only then is the copy `armed` and allowed to sign. If the counter
  has already moved (the other copy saved first), the save fails and the
  copy becomes `uncertain`.
- **Sign** is only possible from `armed`, so a value is only ever signed
  with after the durable counter is already past it.
- **Crash** drops volatile state. A reserved value was never signed with,
  so it may be reserved again. An armed value is burned: the counter is
  already past it, so it is never handed out again. An uncertain copy
  stays uncertain; a crash does not launder uncertainty into a fresh
  start.
- **Restore** of a backup, whatever counter the backup claims, makes the
  copy `uncertain`. The backed-up counter is never trusted.
- **Lose** (the copy notices its counter is lost or unreadable) also
  makes it `uncertain`.
- **Stateless sign** is the recovery path. It is open only to an
  uncertain copy and releases no counter value.

## What is proved (Lean, any budget, any event sequence)

- `never_reuse`: no counter value is ever released twice, under any
  interleaving of both copies' reserves, saves, signs, crashes, restores
  and losses.
- `within_budget`: every released value is below the budget `cap`.
- `saved_before_sign`: a copy that may sign is always behind the durable
  counter; the save landed before the signature could be released.
- `reserved_cannot_sign`: a reserved-but-unsaved value cannot be signed
  with.
- `run_uncertain`: once uncertain, a copy stays uncertain under every
  event, including crashes and restores.
- `uncertain_cannot_sign` and `stateless_available`: an uncertain copy
  can never sign statefully again; its only signing transition is the
  stateless one, which releases no counter value.

Worked traces are checked separately in the same file: both copies
reserve 0 and the losing copy ends uncertain and signs statelessly
(`race_trace`); crash after save burns 0 and the next signature uses 1
(`crash_after_save_burns`); crash before save may safely reuse the
never-signed value once (`crash_before_save_safe`); restoring a backup
that claims counter 0 after 0 was used leaves the copy uncertain and
stateless-only (`restore_trace`).

Axioms: the main theorems depend only on `propext` and `Quot.sound`
(printed at the end of the Lean file). No `sorryAx`.

## Broken signers (negative controls)

Four variants, each changing exactly one rule, each shown reusing a
counter value in Lean (`decide` on a concrete trace) and caught again by
the exhaustive checker below:

1. **Sign before save** (`stepSignBeforeSave`): signing from `reserved`.
   Nothing was saved, so the same value is handed out again.
2. **Trusting restore** (`stepTrustingRestore`): a restored backup
   counter is trusted and stateful signing resumes from it.
3. **Save without compare-and-swap** (`stepSaveWithoutCas`): both copies
   reserve 0, both "save", both sign with 0. This is the two-copies
   failure the compare-and-swap exists to prevent.
4. **Volatile save** (`stepVolatileSave`): the save is kept only in
   memory, the durable counter never moves, and the same value is handed
   out again after signing.

## Exhaustive finite check (separate from the proof)

`docs/shrincs-signer-copies-check.py` mirrors the same rules in Python
and explores every reachable state for `cap = 3` (both copies, restores
claiming 0, 1 or 3). It is a finite check for that budget only; the
general claim is the Lean proof. Output when run for this submission:

```text
good model, cap=3: 800 reachable states, 14400 transitions checked, all invariants hold, no reuse
broken sign_before_save: reuse caught, emitted=[0, 0], shortest trace: reserveA -> signA -> reserveA -> signA
broken trusting_restore: reuse caught, emitted=[0, 0], shortest trace: reserveA -> saveA -> signA -> restoreA(0) -> reserveA -> saveA -> signA
broken save_without_cas: reuse caught, emitted=[0, 0], shortest trace: reserveA -> reserveB -> saveA -> signA -> saveB -> signB
broken volatile_save: reuse caught, emitted=[0, 0], shortest trace: reserveA -> saveA -> signA -> reserveA -> saveA -> signA
OK
```

## What the model leaves out

- No cryptography: no SHRINCS/BIP 363 construction, key generation,
  signature sizes, or stateless-path security. Nothing here shows the
  stateless signature is safe, only that no counter value is reused.
- The save step is assumed to be an atomic compare-and-swap on the
  durable counter. If a platform cannot provide that (or an equivalent
  single-writer lease), this design does not transfer to it. Events are
  atomic in the model; torn writes, partial fsync and storage that lies
  about durability are not modelled.
- Restore is modelled per copy: a restored copy distrusts its backup.
  Rolling back the durable counter itself, together with both copies, is
  outside the model; no counter protocol survives its only durable record
  being rewound while signatures already released are forgotten.
- Two copies only, sharing one durable counter. There is no sync
  protocol between devices, no clock, no side channels, no wallet or
  hardware behaviour, and no recovery procedure beyond "uncertain copies
  sign statelessly".
- A proof about this model is not a proof about a wallet or a device.

## Reproduce

Versions used: Lean `leanprover/lean4:v4.36.0` (the repo
`lean-toolchain`), Python 3.12.3 (standard library only).

```sh
lean ShrincsSignerCopies.lean
python3 docs/shrincs-signer-copies-check.py
sha256sum ShrincsSignerCopies.lean docs/shrincs-signer-copies-check.py
```

Expected hashes for this submission:

```text
4a13bcc438ae6b0b0c4ee93a8eddbbc87ef5028f5adfc19c8bd94eee70e2e9fb  ShrincsSignerCopies.lean
0fd236f0fbd600950eb47891b14d2cce58b5641a162db05a7bea0b42d27da6f1  shrincs-signer-copies-check.py
```

AI disclosure: AI tools were used to draft and check this work. Every
proof and check above reproduces from the commands in this section.
