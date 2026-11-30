# PLT — Platform

**Work happens in:** [`eclipse-canon-c/platform`](https://github.com/eclipse-canon-c/platform) (planned, not yet created).

Code that serves the build rather than the running program: test
harnesses, target support, adapters to platform standards. Contact at run
time is either none (`TEST`, most of `TARGET`) or that of the standard
adapted (`STD`).

---

## PLT.TEST — Test frameworks and harnesses

**Scope.** Test runners, assertion libraries, fuzzing and property-testing
harnesses that drive Canon-C code or extensions.

**Canon-C already provides.** Its own tests are plain C with their own
small harness; nothing is exported for extensions.

**An extension must state:**
- that it is never linked into the program under test's shipped build;
- how a Canon-C contract failure inside a test is reported (it reaches
  `canon_contract_handler`, which the harness may replace).

## PLT.TARGET — Toolchains and targets

**Scope.** Support for a target Canon-C does not run on: start-up files,
linker scripts, toolchain files, simulator set-ups, CompCert or other
compiler set-ups.

**Canon-C already provides.** The targets in its CI (Canon-C's
`docs/status.md` and `docs/architectures.md`), with their pinned
exceptions.

**An extension must state:**
- the target, toolchain and version, and which of Canon-C's tests pass
  there, with the others pinned and their reasons;
- whether Canon-C's proofs hold at that target's type sizes (they are made
  at the machine models Canon-C names, and at no other);
- each change to compiler flags Canon-C's headers need there.

## PLT.STD — Adapters to platform standards

**Scope.** Making Canon-C fit a platform standard's types, error
reporting and conventions (for example an automotive basic-software
standard).

**Canon-C already provides.** `integrations/autosar/canon_autosar.h`: an
opt-in adapter for AUTOSAR Classic, checked against stand-ins for its
headers, never against a real stack. It is part of Canon-C; an extension
for another standard follows its shape.

**An extension must state:**
- the standard and its release;
- what it checks of the platform's types against Canon-C's, and that a
  mismatch fails the build;
- how Canon-C's `Error` and `bool` map to the standard's types, and how a
  contract failure reaches the standard's error reporting;
- what it was checked against: the real platform, or stand-ins.
