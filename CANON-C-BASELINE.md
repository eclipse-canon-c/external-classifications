# The verified core, at the pinned commit

What an extension builds on. Every fact here is read from Canon-C's own
sources and records at one commit:

| | |
|---|---|
| **Repository** | `eclipse-canon-c/Canon-C` |
| **Commit** | `64cb151a453a63410a618984b87933954da2c3fe` (2026-11-30) |
| **Read from** | `CONTRIBUTING.md`, `docs/verification.md`, `docs/thread-safety.md`, `docs/vmacros.md`, `docs/status.md`, `.github/workflows/README.md`, the headers |

Where this page and those files differ, they are right and this page is
wrong. Moving the pin is a record (`records/`), which re-reads every fact
below.

---

## 1. Layers

```
core/primitives/ → core/ → semantics/ → data/ → algo/ → util/
```

A header may include headers of its own layer or lower; upward and circular
includes are forbidden; each module is usable on its own
(`CONTRIBUTING.md`, "Dependency Rules"). `integrations/` holds opt-in
adapters (today `integrations/autosar/canon_autosar.h`), which no other
header includes.

Extensions sit **above all of it** (`METHODOLOGY.md`, §2).

## 2. Platform tiers

Each requirement is guarded once, at the header that introduces it, and
inherited by inclusion (`CONTRIBUTING.md`, "Platform Requirement Rules"):

| tier | requirement | enforced in |
|------|-------------|-------------|
| **T0** | 8-bit bytes, C99 exact-width types, a 4-byte `float` and an 8-byte `double` | `core/primitives/types.h`, by `#error` |
| **T1** | `size_t` of at least 32 bits | `core/primitives/sizes.h`, by `#error` |
| **T2** | hosted libc: a working `malloc`, retargeted stdio, OS clocks | by documentation at origin and by the linker (the preprocessor cannot test it) |

## 3. What is proved, and what is not

"Proved" means Frama-C 29.0's WP, with Alt-Ergo 2.6.3, Z3 4.15.2 and
CVC5 1.2.1 through Why3 1.7.2 (and Coq for twelve goals of `bits.h`),
proves the unit's functions meet their contracts with no run-time error of
the kinds `-wp-rte` checks, in the configuration `docs/verification.md`
("The proved configuration") states. The tools are trusted, not proved.
Every goal not proved is named, with its argument, in Canon-C's
`docs/deviations.md`.

### Verification units (25, and `lifetime.h` at a narrower scope)

| layer | units |
|-------|-------|
| `core/primitives/` | `checked.h`, `bits.h`, `compare.h`, `ptr.h`; `lifetime.h` (narrower scope, VERIFY-021) |
| `core/` | `slice.h`, `memory.h`, `arena.h`, `pool.h`, `region.h` |
| `semantics/` | `error.h`, `option/`, `result/`, `borrow.h`, `diag.h` |
| `data/` | `vec/` (with `vec_range.h` and `vec_fmt.h`, each a unit), `deque/`, `bitset.h`, `priority_queue.h`, `range.h`, `stringbuf.h`, `stack.h`, `array.h`, `hashmap/` |

The ten `core/` units, and the order of `compare.h`'s comparators, are
also proved at nine machine models besides x86_64 (Cortex-M4, 32-bit Arm,
RV32, RV64, AArch64, big-endian 32-bit PowerPC, LLP64 and others; see
`docs/verification.md`, "Machine models"). The rest are proved at x86_64.

### Reviewed, not proved

| header | evidence instead |
|--------|------------------|
| `data/queue.h` | wraps deque's verified functions; no unit of its own (VERIFY-051) |
| `data/convenience/` (`dynvec.h`, `smallvec.h`, `dynstring.h`) | not proved by design: heap allocation; tests, fuzzing, sanitizers, Valgrind (VERIFY-053) |

### Neither a unit nor reviewed as one

- `core/primitives/types.h`, `sizes.h`, `contract.h`: included by every
  unit, so their declarations are part of what the units' proofs see, but
  none is a unit of its own.
- `core/scope.h`, `core/ownership.h`: macros, no unit.
- `data/hashmap/hashmap_range.h`, `hashmap_fmt.h`: covered by MC/DC,
  outside the hashmap unit.
- `algo/` (nine modules): planned ("longer term" in
  `docs/verification.md`).
- `util/` (`file.h`, `log/`, `parse.h`, `random.h`, `stopwatch.h`,
  `str/`): tested, not proved.
- `integrations/autosar/`: checked in CI against stand-ins for the AUTOSAR
  headers.

An extension's **core reliance** (`CLASSIFICATION.md`) is computed from
this table.

## 4. Global state and threads

From `docs/thread-safety.md`:

- Canon-C is **single-threaded**: it owns no threads and has no locks.
- Every object is **single-owner**: one thread at a time, and handing one
  to another thread needs a happens-before edge the library does not
  provide. Concurrent reads of an object no thread writes are safe.
- There is **one global**, `canon_contract_handler`. Set it once, with
  `contract_set_handler()`, before any thread starts. The handler must be
  thread-safe if checks can fire on more than one thread.
- Under `CANON_LIFETIME_DEBUG`, lifetime tokens come from a counter whose
  atomicity depends on the target (`docs/thread-safety.md`, §3).
- None of this is machine-checked: WP has no concurrency model.

## 5. The heap

Only documented functions call the heap: `mem_alloc` / `mem_free`
(`core/memory.h`), vec's heap constructor and destructor, `util/str/`'s
`str_alloc_*` and `str_free`, and `data/convenience/`. `region_end()` calls
hooks the caller registered. In the proof units this is checked at every
call by MetAcsl (VERIFY-086).

## 6. Rules an extension inherits

From `CONTRIBUTING.md` at the pin:

- no hidden allocation; no global state; no implicit ownership;
- all behaviour explicit in headers; header-only by default, a `.c` file
  justified;
- no symbols only the system `<limits.h>` provides (use `<stdint.h>` or
  `types.h`'s `CANON_*` names);
- no header named as a C, POSIX or common platform header
  (Canon-C's `tools/header_names.py` holds the list);
- tier guards are not overridable; tuning constants use the
  `#ifndef CANON_*` override pattern.

`METHODOLOGY.md` restates each for extensions and adds what an extension
needs beyond them.
