# Calibration: Canon-C on the same scale (CAL-001)

Canon-C's own modules, placed by the rules extensions are placed by, so
that an extension is compared with the Canon-C code it actually runs
(`TRUST.md`, §7) and so that its footing can be worked out (`TRUST.md`,
§3).

| | |
|---|---|
| **Record** | CAL-001, under CLS-005 |
| **Canon-C** | `64cb151a453a63410a618984b87933954da2c3fe`, as `BASELINE.md` |
| **Status** | **PROVISIONAL.** The rows below are read from Canon-C's records. Each is confirmed, module by module, by the review that closes CAL-001; until then a value marked † is an estimate and may change |

## Rules

- **CAL-1.** Canon-C's documents are right. Where a row and Canon-C's
  records differ, the row is wrong and is fixed.
- **CAL-2.** Every row cites what supports it.
- **CAL-3. E1 by equivalence.** E1's checks are written for extensions
  (`TESTING.md`). Canon-C meets their purpose by its own gates: its layer
  rule, its header-name check (`tools/header_names.py`), its MISRA and
  CERT C jobs. Canon-C rows start at E1 by that equivalence.
- **CAL-4. Assurance is this repository's fact.** Canon-C's evidence is
  public CI run by its own maintainers: `shown·public`. No one outside
  them has replayed it yet, and none of its rows is `examined`.
  Replaying the baseline is `OPEN-QUESTIONS.md`, T7.
- **CAL-5. Per function where needed.** Footing is per function and
  instantiation (`TRUST.md`, FT-2); a module row summarizes it. Where a
  module's functions differ (as `lifetime.h`'s do), the row says so.

## The rows

Canon-C's footing is not shown: Canon-C stands on nothing but its own
code and its trusted base (Canon-C `docs/verification.md`, "The tools,
and what is trusted").

| Canon-C module | evidence, with scope | assurance | notes | sources |
|----------------|----------------------|-----------|-------|---------|
| `core/primitives/`: `checked.h`, `bits.h`, `compare.h`, `ptr.h` | **E4** at x86_64 and nine more machine models, in the proved configuration; residuals named. Outside that configuration (GCC/Clang builtins), the class its tests support† | `shown·public` | `bits.h`'s twelve residual goals are proved in Coq; their copies in other units are not | `docs/verification.md`: "Overview", "The proved configuration", "Machine models"; VERIFY-060, VERIFY-061 |
| `core/`: `slice.h`, `memory.h`, `arena.h`, `pool.h`, `region.h` | **E4** at x86_64 and nine more models, in the proved configuration; residuals named (for example `arena.h`: 31 inherited from `memory.h`, 2 own) | `shown·public` | `arena.h` is also proved at 32-bit x86 | `docs/verification.md`, per-header sections; `docs/status.md` |
| `core/primitives/lifetime.h` | **Not E4 as a module.** One unit of narrower scope (VERIFY-021); its other functions at the class their tests support† | `shown·public` | the proved path is under `CANON_LIFETIME_DEBUG`; see `docs/thread-safety.md`, §3 | `docs/verification.md`; `docs/deviations.md`, VERIFY-021 |
| `core/primitives/types.h`, `sizes.h` | no code of their own to prove: declarations and constants | `shown·public` | zero-code: neutral in footing (`TRUST.md`, FT-4) | `BASELINE.md`, §3 |
| `core/primitives/contract.h` | part of every unit's proof context; no unit of its own | `shown·public` | the shipped default handler is not the proved one; the handler is Canon-C's one global; a trusted-base row for every user | `docs/verification.md`, "The proved configuration"; `docs/thread-safety.md`, §2 |
| `core/ownership.h`, `core/scope.h` | annotations: zero-code, neutral. `DEFINE_OWNED`/`DEFINE_BORROWED` and `DEFER`: the class their tests support† | `shown·public` | `TRUST.md`, FT-4 | `BASELINE.md`, §3 |
| `semantics/`: `error.h`, `option/`, `result/`, `borrow.h`, `diag.h` | **E4** at x86_64, at the instantiations their drivers prove; elsewhere the class their tests support† | `shown·public` | generic code: a caller's own types and callbacks are outside the proof | `docs/verification.md`, "Generic code: the instantiations proved"; `docs/vmacros.md` |
| `data/`: `vec/` (with `vec_range.h`, `vec_fmt.h`), `deque/`, `bitset.h`, `priority_queue.h`, `range.h`, `stringbuf.h`, `stack.h`, `array.h`, `hashmap/` | **E4** at x86_64, at the instantiations proved; elsewhere the class their tests support† | `shown·public` | some macro-body contracts are proved only by a job that runs on pushes to master | `docs/verification.md`; `docs/vmacros.md`, "Status" |
| `data/queue.h` | the class its tests support† (no unit of its own) | `shown·public` | reviewed (light): wraps deque's proved functions (VERIFY-051) | `docs/verification.md`, data/ table |
| `data/convenience/`: `dynvec.h`, `smallvec.h`, `dynstring.h` | **E2**†: tests, fuzzing, sanitizers, Valgrind; not proved by design (heap) | `shown·public` | reviewed (light), VERIFY-053 | `docs/verification.md`, data/ table |
| `algo/` (nine modules) | **E2**†, per module; proofs planned | `shown·public` | Shape A bodies appear in the MC/DC table; `fold` (Shape B) does not | `docs/verification.md`, "algo/ (longer term)"; `docs/vmacros.md` |
| `util/`: `file.h`, `log/`, `parse.h`, `random.h`, `stopwatch.h`, `str/` | **E2**†, per module; not proved | `shown·public` | `parse.h` must be fuzzed for E2; `stopwatch.h` carries MISRA-DEV-011; `log/` writes the process's streams (contact `global`) | `docs/thread-safety.md`; `docs/misra-campaign.md` |
| `integrations/autosar/` | checked against stand-ins for the AUTOSAR headers; **E2**† | `shown·public` | not checked against a real AUTOSAR stack | `docs/autosar-classic.md` |

## What the table shows

The verified core is not uniform. Its proved rows differ in machine
models, instantiations and configuration, and some of Canon-C is tested,
not proved. The Canon-C name lifts no module above what its own evidence
supports, and an extension built on `util/` stands on E2, not on E4.
