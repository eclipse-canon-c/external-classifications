# Evidence: the classes E0 to E4

What an extension shows, and how much. The classes are cumulative: each
includes every requirement below it. They are modelled on what Canon-C
itself runs (`CANON-C-BASELINE.md`; Canon-C's `.github/workflows/README.md`),
scaled to what an extension can reasonably carry.

An extension's class is the highest whose every requirement holds at the
commits its entry names. Evidence is CI's, on the extension's repository:
a run anyone can open, not a local result.

---

## E0 — Listed

- It builds on Canon-C at a named commit.
- Its entry is complete (`templates/registry-entry.md`).

No other claim. E0 exists so that work in progress can be found.

## E1 — Conformant

Everything in E0, and:

- **Methodology.** It meets `METHODOLOGY.md`, every departure named.
- **Include check.** A script, run in CI, reads every `#include` of the
  extension and fails on: a Canon-C fragment included directly (M-1.3), an
  include from Canon-C into the extension (M-1.4), a cycle (M-2.2, M-2.3),
  a header name in the forbidden list (M-4.3). The same pass computes the
  core reliance (`CLASSIFICATION.md`, §2.5), so the label's value is
  measured, not declared.
- **Strict build.** Every header compiles on its own, in C99, with
  `-std=c99 -Wall -Wextra -Wpedantic -Werror`, with GCC and Clang, and
  again with `CANON_NO_GNU_EXTENSIONS` defined.

## E2 — Tested

Everything in E1, and:

- **Tests.** A test for each public function, run in CI.
- **Compilers and systems.** GCC and Clang on Linux; MSVC on Windows
  unless the extension's tier excludes Windows, which the entry then says.
- **Standards.** Built and tested at C99, C11, C17 and C23.
- **Run-time checks.** A Debug build under AddressSanitizer and
  UndefinedBehaviorSanitizer, and a run under Valgrind where the platform
  has it.
- **Its tier's targets.** At least one target per tier the extension claims
  below T2, built (T0 and T1 extensions: a 32-bit bare-metal target such as
  Cortex-M; T0: a 16-bit-`size_t` target too).
- **Pinned outcomes.** Every test that does not pass somewhere is pinned,
  by target and name, with its reason (M-8.3).
- **Fuzzing** for every function that parses or decodes outside input
  (`CMP.ENC`, `CMP.ZIP`, `ENV.NET` and the like).

## E3 — Analysed

Everything in E2, and:

- **Static analysis.** clang-tidy, including its CERT C checks
  (`cert-*-c`), and Cppcheck, on the extension's code; every finding fixed
  or pinned and argued.
- **MISRA C:2012.** Cppcheck's MISRA addon on the extension's code; every
  finding fixed, or pinned by file and rule with a record that argues it.
  Canon-C's own pinned findings are Canon-C's and are not re-argued.
- **Coverage.** MC/DC of the extension's own code measured in CI, with the
  figure in the entry and each missed outcome either covered or explained.
- **Concurrency (EXE.\* and any extension that restates M-7.1).**
  ThreadSanitizer on the tests that use threads.

## E4 — Verified

Everything in E3, and:

- **Proof.** The extension's own functions carry ACSL contracts, and
  Frama-C/WP proves them in CI, with no run-time error of the kinds
  `-wp-rte` checks.
- **Same toolchain as the core.** The Frama-C, WP, Why3 and prover
  versions Canon-C pins at the extension's Canon-C commit, so the
  extension's proofs and the core's rest on the same tools.
- **Built on proved contracts.** Core reliance is `verified-only`: every
  Canon-C header the proved code reaches is a verification unit or
  included by one.
- **Every unproved goal named.** Each goal the provers leave is pinned by
  name in the proof job and listed in the extension's records with its
  argument. A goal that replays a Canon-C residual cites the Canon-C record
  it replays (its `VERIFY-NNN`), and is not re-argued.
- **Pinned proof state.** A proved goal that becomes unproved, or an
  unproved one that becomes proved, fails CI until a record moves the pin.

E4 does not mean the extension is correct in every sense. It means what
Canon-C's "proved" means, for the extension's own code, in its stated
configuration, with the same tools trusted.

---

## Partial evidence

A label carries one class. Evidence above it that is incomplete (one
module proved, MISRA run but not yet pinned) is listed in the entry's
"beyond its class" line, so it is visible without raising the class.

## What no class covers

- The foreign library behind an adapter. Its own evidence, if any, is its
  maker's; the entry names it and does not adopt it.
- Configurations the extension's CI does not build.
- Concurrency correctness beyond what ThreadSanitizer observes in the
  tests: neither WP nor Canon-C has a concurrency model.
