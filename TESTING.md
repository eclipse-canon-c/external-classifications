# Evidence: the classes E0 to E4

What an extension shows, and how much. The classes are cumulative: each
includes every requirement below it. They are modelled on what Canon-C
itself runs (`BASELINE.md`; Canon-C's `.github/workflows/README.md`),
scaled to what an extension can reasonably carry.

An extension's class is the highest whose every requirement holds at the
commits its sheet names.

## What counts as evidence

- **Automated, repeatable runs.** Evidence is the output of automated
  runs (continuous integration, on any system: a hosted service, an
  in-house server, a build farm) that can be repeated from the extension's
  sources at the named commit. A one-off local result is not evidence.
- **Retained.** The runs' results are kept, with the commit they ran on,
  for as long as the label is given.
- **Available to whoever relies on the label.** As the label's assurance
  and visibility say: the authors' team for `claimed`; those it was shown
  to, or who replayed or examined it, for `private` and `shared`; anyone
  for `public` (`TRUST.md`, §4). Evidence
  need not be public unless the label is registered here.

## Tools

Each class names *what* is checked, not which product checks it. Where a
requirement names a tool, that tool is the free baseline anyone can run;
an equivalent the owner already uses (a vendor compiler, a commercial
static analyser or coverage tool) may take its place. The sheet names
every tool and version used, and, where one replaces the baseline, what
it checks that the baseline does and does not.

The exception is E4's prover toolchain, which must be Canon-C's own:
that is what lets an extension's proofs rest on the core's.

---

## E0 — Listed

- It builds on Canon-C at a named commit.
- Its sheet is complete (`templates/classification-sheet.md`).

No other claim. E0 exists so that work in progress can be found and
classified further.

## E1 — Conformant

Everything in E0, and:

- **Methodology.** It meets `METHODOLOGY.md`: every Mandatory rule, and
  every Required and Advisory rule or an accepted deviation from it
  (`DEVIATIONS.md`).
- **Include check.** An automated check reads every `#include` of the
  extension and fails on: a Canon-C fragment included directly (M-1.3), an
  include from Canon-C into the extension (M-1.4), a cycle (M-2.2, M-2.3),
  a header name in the forbidden list (M-4.3). The same pass lists the
  Canon-C headers and the macros the extension instantiates, from which
  its footing is worked out (`TRUST.md`, §3), so that footing is measured,
  not declared.
- **Strict build.** Every header compiles on its own, in C99 with all
  warnings treated as errors (with GCC or Clang:
  `-std=c99 -Wall -Wextra -Wpedantic -Werror`), with every compiler the
  extension supports, and again with `CANON_NO_GNU_EXTENSIONS` defined.

## E2 — Tested

Everything in E1, and:

- **Tests.** A test for each public function, run automatically.
- **Compilers, systems and targets.** Every compiler, system and target
  the extension claims to support, each named in the sheet. An extension
  that claims to be portable is tested with at least two independent
  compilers.
- **Standards.** Built and tested at C99, and at each later C standard the
  extension claims (C11, C17, C23).
- **Run-time checks.** A build under AddressSanitizer and
  UndefinedBehaviorSanitizer, or the owner's equivalent, wherever a
  toolchain that has them can build the extension (usually GCC or Clang
  on a hosted system); and a run under Valgrind, or an equivalent memory
  checker, where the platform has one. An extension that only builds for
  targets without them says so, and says what checks run-time errors
  instead.
- **Its tier's targets.** At least one target per tier the extension claims
  below T2, built (T0 and T1 extensions: a 32-bit bare-metal target such as
  Cortex-M; T0: a 16-bit-`size_t` target too).
- **Pinned outcomes.** Every test that does not pass somewhere is pinned,
  by target and name, with its reason (M-8.3).
- **Fuzzing** for every function that parses or decodes outside input
  (`CMP.ENC`, `CMP.ZIP`, `ENV.NET` and the like).

## E3 — Analysed

Everything in E2, and:

- **Static analysis.** A general static analyser and the CERT C rules,
  on the extension's code; every finding fixed or pinned and argued.
  Baseline: clang-tidy, with its CERT C checks (`cert-*-c`), and Cppcheck.
- **MISRA C:2012.** A MISRA C:2012 checker on the extension's code; every
  finding fixed, or pinned by file and rule with a record that argues it.
  Baseline: Cppcheck's MISRA addon, which is not a qualified checker; a
  qualified one may replace it. Canon-C's own pinned findings are
  Canon-C's and are not re-argued.
- **Coverage.** MC/DC of the extension's own code, measured
  automatically, with the figure in the sheet and each missed outcome
  either covered or explained. Baseline: GCC's condition coverage, as
  Canon-C uses.
- **Concurrency (EXE.\* and any extension that restates M-7.1).**
  ThreadSanitizer, or an equivalent race detector, on the tests that use
  threads.

## E4 — Verified

Everything in E3, and:

- **Proof.** The extension's own functions carry ACSL contracts, and
  Frama-C/WP proves them in its automated runs, with no run-time error of
  the kinds `-wp-rte` checks. Goals may be closed in Coq, as Canon-C closes
  twelve of `bits.h`'s, with the proof scripts replayed in the runs.
- **Scope stated.** Each proved module states its machine models,
  configuration, instantiations (for generic code) and specification depth
  (`TRUST.md`, §2, TR-3).
- **Same toolchain as the core.** The Frama-C, WP, Why3 and prover
  versions Canon-C pins at the extension's Canon-C commit, so the
  extension's proofs and the core's rest on the same tools.
- **Built on proved contracts.** Footing is E4 on every path the proof
  reaches: every Canon-C function it calls is proved as it is used
  (`TRUST.md`, §3, FT-2), or re-proved by the extension (FT-3).
- **Every unproved goal named.** Each goal the provers leave is pinned by
  name in the proof run and listed in the extension's records with its
  argument, counted by name, not by instance. A goal that replays a
  Canon-C residual cites the Canon-C record it replays (its
  `VERIFY-NNN`), and is not re-argued. A goal shown to be false is a
  defect, not a residual: it is fixed, and until then the label carries an
  advisory (`SECURITY.md`, §2).
- **Smoke tests.** WP's smoke tests run on every proof unit; every
  failure is pinned by name and typed (a branch no execution reaches, or a
  limit of the tool's model) with its argument, and an unpinned failure
  fails the run. This is how Canon-C runs them (since VERIFY-088).
- **Every trusted assumption listed.** Each axiom, admitted goal, and
  specification of a function without a body (a foreign or library
  function) is listed in the sheet's trusted base.
- **Contracts written with tools, reviewed by a person.** A contract or
  argument produced by an AI tool is disclosed, and counts only once a
  named person has reviewed it and accepted it, and is accountable for
  it, as Canon-C's authorship model has it. Review by someone independent
  of the authors is what `examined` assurance adds (`TRUST.md`, §4).
- **Pinned proof state.** A proved goal that becomes unproved, or an
  unproved one that becomes proved, fails the run until a record moves
  the pin.

E4 does not mean the extension is correct in every sense. It means what
Canon-C's "proved" means, for the extension's own code, in its stated
configuration, with the same tools trusted.

---

## Partial evidence

A label carries the floor over its modules, with a subset marker for
proved modules (`[P 2/3]`), and `E2+P` for a module proved but not
analysed (`TRUST.md`, §2). Other evidence above the floor that is
incomplete (MISRA run but not yet pinned, fuzzing on some entry points)
is listed in the sheet's "beyond its class" section, so it is visible
without raising the class.

## What no class covers

- The foreign library behind an adapter. Its own evidence, if any, is its
  maker's; the sheet names it and does not adopt it.
- Configurations the extension's automated runs do not build.
- Concurrency correctness beyond what the race detector observes in the
  tests: neither WP nor Canon-C has a concurrency model.
- Fitness for a particular product or use. That is for whoever builds the
  product to judge, with the evidence the label points to.
