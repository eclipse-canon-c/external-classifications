# Composition, and the verified baseline as reference point

Lens: how trust is built up and passed along. The question is what Canon-C's own evidence structure says about how extensions should be placed on a scale against each other and against the core. Every Canon-C fact below is cited to its file at `Canon-C` (pin `64cb151`).

---

## 0. Main findings (read these first)

1. **Today's label assumes evidence is uniform across a whole extension. Canon-C's own evidence is not, and the core is the best-evidenced code in the system.** Canon-C's "proved" always comes with scope qualifiers: which function, which configuration, which machine model, which generic instantiation, which callbacks, and which residuals. If Canon-C cannot be described as "E4" without those qualifiers, an extension cannot either. The scale has to be defined so that **Canon-C itself is placed on it, per module, by the same rules**. That placement is the calibration record.
2. **Core reliance is currently computed per header reached. It should be computed per function and instantiation, as used.** Reaching `data/vec/` does not mean relying on proved code:
   - vec is proved only at `int` and at one 16-byte struct (`docs/verification.md`, "Generic code: the instantiations proved").
   - `priority_queue.h` and `hashmap/` are proved only for the driver's comparators and hash functions. "A comparator of the caller's own is outside the proof."
   - `data/` and `semantics/` units are proved only at x86_64 ("Machine models").
   - `contract.h` is "included by every unit", but its shipped default handler (`fprintf`/`abort`) is not the body Frama-C proves, which is a no-exit loop under `__FRAMAC__` ("What the preprocessor gives Frama-C").

   Under the current rule (`CLASSIFICATION.md` §1.5), an extension that instantiates `vec` at its own struct on Cortex-M is `verified-only`. It relies on no proved code at all.
3. **Composition should work like this:** a conservative weakest-link headline, a per-path evidence map in the sheet, and assume-guarantee only along named, listed edges. Residuals are cited across boundaries by namespaced ID and never re-argued. This mirrors what Canon-C already does: inherited residuals are "re-emitted", matched by name, and cited to their origin (`docs/deviations.md`, VERIFY-008 and VERIFY-009, "propagation without amplification").
4. **Every label needs a trust-boundary (TCB) statement in the form of Canon-C's "Trusted, not proved" list** (`docs/verification.md`, "The tools, and what is trusted"). Extensions are then compared by their **TCB delta over Canon-C's**, not just by E-class.
5. **The configuration must be part of the evidence, not a footnote.** Answer B8 "yes": the baseline records Canon-C's proved configuration. Every evidence item states its configuration relative to Canon-C's proved configuration. The scheme also defines a shippable "proved-configuration-aligned" build.
6. **A label is an immutable fact about its pins, plus a mutable status.** Canon-C fixes and new proofs move a label only when it is re-pinned. Advisories (defects) and soundness revocations (vacuous or false proofs) change its status at the old pin. Canon-C has already had both kinds of event (VERIFY-055/056, VERIFY-087, VERIFY-059).

---

## 1. Canon-C on the same scale, as the reference

### 1.1 Why Canon-C must be placed on the scale

- **Calibration.** If "E4" for an extension means "what Canon-C's 'proved' means" (`TESTING.md`, E4), the only way to check that is to classify Canon-C with the scheme and see whether its modules land where its own docs say they are. A mismatch means the scheme is wrong, not Canon-C.
- **Comparability.** "Against our verified baseline" only has meaning if the baseline is a row in the same table.
- **Guarding against inflation.** Without a reference row, an extension proved at one instantiation, one model and with run-time checks off could look equal to `compare.h`, which has no residuals, is proved at 10 models, and is proved directly with no instantiation step.

**Rule R1.1 (calibration record).** At every baseline move, a record `CAL-NNN` classifies each Canon-C module with the extension rules (per-module evidence, scope qualifiers, TCB). The resulting table replaces `BASELINE.md` §3's three lists. Canon-C itself is not modified: the record is this repository's reading of Canon-C.

### 1.2 Where Canon-C's modules sit

The table uses the per-module evidence notation proposed in §1.3: `E<n>` plus scope qualifiers. Columns: model (m), configuration (c), instantiation (i), callbacks (cb), residuals (r).

| Canon-C module | placement | qualifiers that matter | source |
|---|---|---|---|
| `core/primitives/compare.h` (and its comparators' total order) | **E4, the top reference** | m: x86_64 + 9 models; r: 0 ("Fully verified") | `docs/verification.md`, "Reading a status", "compare.h's comparators as total orders" |
| other `core/` and `core/primitives/` units (`checked`, `bits`, `ptr`, `slice`, `memory`, `arena`, `pool`, `region`) | **E4** | m: 10 models (VERIFY-060). c: proved configuration (checked/bits on the fallback path, not GCC builtins: VERIFY-001). r: named, e.g. memory.h 43 (23 inherited), arena.h 89 (43 inherited). bits.h's 12 are closed in Coq, a different TCB (VERIFY-061) | `docs/verification.md` "Machine models"; `docs/deviations.md` VERIFY-008/009 |
| `semantics/` units (`error`, `option/`, `result/`, `borrow`, `diag`) | **E4 at x86_64 only; E2 elsewhere** | i: option at `int`/`usize`/`isize`/aggregate; result at `int`, `bool`. diag.h rests on trusted `snprintf`/`fprintf` axioms (VERIFY-017) | "Generic code…", "Machine models: Tested, not proved" |
| `data/` units (`vec/`, `deque/`, `bitset`, `priority_queue`, `range`, `stringbuf`, `stack`, `array`, `hashmap/`) | **E4 at x86_64 and the named instantiations only; E2 elsewhere** | i: vec/deque/stack at `int`; array at `int`,8; hashmap at `u64→int`. cb: pq proved only for compare.h's 24 comparators (`calls` clause); hashmap only for the driver's `hash_u64`/`eq_u64`. deque's macro-body contracts are proved only by the -CC workflow, which runs on master pushes, not PRs. stringbuf rests on a trusted `vsnprintf` axiom (VERIFY-031) | "Generic code…", "What the preprocessor gives Frama-C" (-CC) |
| `core/primitives/lifetime.h` | **E4 for configuration `CANON_LIFETIME_DEBUG` + `NO_ATOMICS` (level 4) only.** Levels 1–2 are E2+TSan; level 3 is untested | "must never be shortened to 'verified'" | `docs/deviations.md` VERIFY-021; `docs/thread-safety.md` §3 |
| `types.h`, `sizes.h` | **part of the proof context**, not a unit | sizes.h's `CANON_DEFAULT_ALIGN` is proved at 16, the C99 value. C11+ uses `_Alignof(max_align_t)`, which is 8 on Cortex-M4 and is not proved | "What the preprocessor gives Frama-C", "Machine models" |
| `contract.h` | **"Annotated", with the shipped body not proved** | the proved default handler is a no-exit loop. The shipped one calls `fprintf`/`abort`. A user handler is required not to return, and nothing enforces that | same section; `docs/thread-safety.md` §2 |
| `data/queue.h` | **reviewed (light treatment)** over proved deque functions; no unit of its own | VERIFY-051 found a missing aliasing precondition in queue *and* deque | `docs/deviations.md` VERIFY-051 |
| `data/convenience/` | **E2/E3, not proved by design** (heap) | tests, fuzzing, sanitizers, Valgrind (VERIFY-053) | `BASELINE.md` §3 |
| `core/scope.h`, `core/ownership.h` | **zero-code or macro-only**; E3 by the library's MISRA/tests | annotations expand to nothing. `DEFINE_OWNED`/`DEFINE_BORROWED` generate code that no unit proves | `CLASSIFICATION.md` §1.5 |
| `algo/` | **E2/E3, proof planned** (Shape A/B rows "Not started") | Shape A bodies already appear in MC/DC. Shape B (`fold`) has no analysable lines until instantiated | `docs/vmacros.md` "Shape A vs Shape B" and the roadmap table |
| `util/` | **E2/E3, tested not proved** | `stopwatch.h` has its own MISRA deviations (MISRA-DEV-011/026) | `BASELINE.md` §3; `docs/deviations.md` |
| `integrations/autosar/` | **E1/E2 against a model of the foreign API** (stand-ins built from the specifications) | the same shape as an extension that wraps foreign code (SOUP) and is tested against stubs | `docs/autosar-classic.md` |

**What this table shows.** Canon-C is not one point on the scale. It spans E2 to E4, and even its E4 rows differ by model coverage, instantiation and callback scope. Any extension label that cannot express those differences cannot be compared with the core.

### 1.3 Consequence: evidence is per module and scoped

**Rule R1.2.** Evidence is assigned **per module** (this answers E7 and generalises C4). The headline label shows the extension's **minimum over its public modules** (§2). The sheet shows the module map.

**Rule R1.3 (E4 scope qualifiers are mandatory).** An E4 module states:
- `m`: the machine models proved;
- `c`: the configuration, as a delta from Canon-C's proved configuration (§4);
- `i`: the instantiations proved, for generic code;
- `cb`: the callbacks proved (`calls` clauses), or "caller's callbacks outside";
- `r`: residual counts, own and inherited.

Notation in the sheet: `E4[m=x86_64,ilp32; c=P; i=int; cb=closed; r=12/43]`. Anything outside the qualifiers falls back to the module's next-highest class.

### 1.4 Redefining core reliance: "as used", not "as reached"

The current three values (`verified-only` / `reviewed` / `mixed`) are computed from headers reached. Replace them with **reliance as used**, computed per (Canon-C function or instantiation, target model, configuration):

| value | every Canon-C code path the extension executes is | example |
|---|---|---|
| `proved-as-used` | a function proved within its qualifiers: same instantiation types, a target in the proved model set, a compatible configuration, callbacks inside the proof's `calls` set | using `slice.h` and `arena.h` on Cortex-M4 with the fallback flags |
| `re-proved` | Canon-C code outside Canon-C's qualifiers, but proved in the **extension's own E4 run** with Canon-C's toolchain: a driver instantiating `vec` at the extension's struct, `DEFINE_OWNED` expanded and proved in the extension's translation unit, a pq driver whose `calls` clause names the extension's comparator | the honest route to E4 for generic code |
| `proved-elsewhere` | a Canon-C unit used **outside** its qualifiers, with no re-proof: another type, another model, the caller's own callback, a configuration not proved | `vec` of `my_struct`; `hashmap` with a custom hash; `data/` on RV32 |
| `reviewed` | `queue.h`, `data/convenience/` | as today |
| `tested` | `algo/`, `util/`, integrations | as today's `mixed` |

- **Zero-code rule (this resolves C1 by principle, not by exception).** A header reached only for declarations, types, or macros that expand to no executable code (ownership annotations, `types.h` typedefs) is neutral. A macro that generates functions (`DEFINE_OWNED`, Shape B bodies) counts as the code it generates, wherever it is instantiated. If that code is in the extension's E4 run, it is `re-proved`.
- **Rule R1.4.** E4 requires `proved-as-used` or `re-proved` for every Canon-C path the proved code reaches. `proved-elsewhere` is not enough.
- **Rule R1.5.** Reliance is computed by one shared tool (this answers E2 "yes"). The tool reads a machine-readable fact file generated per Canon-C commit (this answers B4 "yes"). The file lists units, functions, proved instantiations, `calls` sets, models, configuration flags, and residual goal names mapped to their records.

---

## 2. How trust composes

### 2.1 Composition models compared

| model | what it says | strength | weakness |
|---|---|---|---|
| **Weakest link** | composed = minimum over everything linked | cannot be gamed; one number | an E4 core plus one E2 logging module reads as E2 everywhere; hides precision |
| **Per path** | evidence is the minimum along each call path from a public API function | precise; matches how users actually call code | needs a call graph; expensive; changes with every refactor |
| **Assume-guarantee** | each component proves its code assuming callees' contracts; the composition is sound if every assumption is discharged by a callee proof | how deductive verification is meant to scale | only as sound as the weakest assumption; WP's re-emission (below) shows how hard it is in practice |

**What Canon-C actually does.** Its units are whole translation units. WP re-proves substrate code at each new call site, and inherited residuals "re-emerge… because memory.h includes those headers transitively" and are matched by name to their origin record (`docs/deviations.md`, VERIFY-008, "Inherited residuals (23)"). That is **whole-translation-unit re-verification with cited residuals**, not modular assume-guarantee. Canon-C's headline card counts "goal-instances, not distinct obligations" (`docs/verification.md`, Overview).

### 2.2 Recommended rules

**Rule R2.1 (headline = weakest link over the public surface).** The label's evidence class is the minimum over the modules reachable from the extension's public API, including inherited reliance (§1.4) and dependency extensions.

**Rule R2.2 (sheet = per-module and per-path map).** The sheet gives each module's class with its qualifiers, and marks which public functions reach which lower-evidence code. A reader who uses only the E4 subset can see that. A headline E2 with an E4 subset is shown as `E2 (E4: 14/20 public functions)`.

**Rule R2.3 (assume-guarantee only on listed edges).** An E4 module may assume a callee's contract without re-proving it only when that edge is listed in the TCB statement (§3) as an **assumed edge** with one of these justifications:
- **(a)** the callee is `proved-as-used` Canon-C code, proved in the same translation-unit shape;
- **(b)** a foreign function with a written ACSL specification, listed as a trusted axiom (like VERIFY-017's `snprintf`);
- **(c)** another extension's E4 function at the same Canon-C pin and the same toolchain.

Unlisted edges are not allowed.

### 2.3 Each composition case

**(a) Extension on Canon-C.**
- Reliance is computed as used (§1.4).
- Inherited residuals: R2.5.
- Configuration and model qualifiers are intersected: the extension's E4 at Cortex-M holds only for Canon-C functions proved at Cortex-M, which today means `core/` only.

**(b) Extension B on extension A.**
- **One Canon-C (R2.4).** A composed build contains exactly one Canon-C commit. A's label counts in B's sheet only if A's Canon-C pin equals B's. Otherwise B either waits for A to re-pin, or re-runs A's evidence at B's pin. In the second case that part is basis `self` for B, whatever A's basis was.
- **Evidence.** B's headline is ≤ A's class for every path through A. A's qualifiers (models, configuration, instantiations) intersect B's.
- **Basis.** B's basis is no stronger than A's for inherited code (already `CLASSIFICATION.md` §4).
- **Diamond dependencies.** C uses A@v1 via B and A@v2 directly. This is forbidden in one build. An application composition (d) must name exactly one version of each extension.
- **Cycles** are forbidden (already M-2.3).

**(c) Extension wrapping foreign code (SOUP).**
- The foreign library is **never on the scale**. It sits **outside the trust boundary**: listed in the TCB with its version and hash, and what is assumed of each function used.
- Its own evidence (a certified RTOS, a verified crypto library) goes in a separate, clearly attributed field, `foreign evidence: <claim> — <issuer> — <scope>`. It is cited, not adopted (this answers F5 the way `TESTING.md` "What no class covers" intends).
- An E4 adapter must write an ACSL specification for every foreign function its proved code calls. Each is a numbered **trusted axiom**, exactly as Canon-C trusts Frama-C's specifications of `memcpy`, `memmove`, `memset`, `memcmp`, `strlen`, `malloc` and `free`, plus its own three added declarations.
- **`callback` contact limits E4 the same way pq's `calls` clause does.** Code the foreign library calls back into is proved only for the callbacks named.
- **Rule R2.6.** An adapter's foreign axioms are counted in the label (`axioms: n`). They are the extension's largest TCB delta.

**(d) An application using several extensions: the bill of evidence.** This is not a label but a generated composition report with:
- the single Canon-C pin, and each extension's version and label;
- the per-path minimum evidence for the functions the application calls;
- the **union of TCBs** (§3), deduplicated;
- the **union of residuals** by namespaced ID;
- the **union of tier requirements** (`T2+threads+posix`);
- the **union of globals**. A conflict over `canon_contract_handler` is an error (M10: the application owns the handler; an extension may not set it);
- the **strictest thread contract**;
- the **intersection of configurations and models** across all labels. An empty intersection is a composition error: one extension proved with `CANON_NO_REQUIRE`, another tested only with `CANON_LIFETIME_DEBUG`, and nothing in common.

This is what a company or an assessor actually needs. The rules above make it computable from sheets.

### 2.4 Residual propagation and citation

**Rule R2.5 (residuals).**
1. **Namespaced IDs.** `canon:VERIFY-008`, `cnet:CNET-012`. An inherited residual cites its origin's ID and goal name. The extension's proof pins check the name, as Canon-C's `tools/machdeps/check_pins.py` checks a model's unproved goals against x86_64's (`docs/verification.md`, "Machine models").
2. **Propagation without amplification is checked, not assumed.** An unproved goal in the extension's run that does not match an origin name is **own**, whatever its shape. Canon-C found 24 residuals "misattributed" in five modules (VERIFY-023), so attribution has to be mechanical.
3. **Counts are given as distinct residuals plus instances.** The label shows `r = own/inherited` as distinct names. Instances go in the sheet. Canon-C's card mixes the two by design, and extensions must not.
4. **Residuals are typed.** Weight differs by type:
   - timeout;
   - memory-model limitation;
   - libc or foreign boundary;
   - trusted axiom;
   - **weakened specification** (VERIFY-004 weakens bits.h's CLZ/CTZ/popcount specs; VERIFY-020 records "specification-strength inheritance");
   - **argued-false goal**. VERIFY-055 argued residuals that turned out to be false goals hiding a real defect in `remove`, repaired in VERIFY-056.

   An extension whose proof depends on a weakened Canon-C postcondition names it. Downstream code inherits the weaker guarantee, not just a goal.
5. **Not re-argued.** An inherited residual is not re-argued (as `TESTING.md` E4 already says). The extension must state **why the origin argument still holds at its call sites**. The argument was written for Canon-C's own callers, and a new call site can falsify it.

---

## 3. The trust boundary statement every label carries

The model is `docs/verification.md`, "The tools, and what is trusted". Each sheet gets a **TCB section**: rows of *item · version/hash · what is assumed · what mitigates it · inherited from Canon-C (yes/no)*. Categories:

| code | trusted item | Canon-C's own entry, for reference |
|---|---|---|
| `TCB.TOOL` | prover stack: Frama-C kernel, RTE, WP and its memory models, Why3, provers, Coq | Frama-C 29.0, Why3 1.7.2, Alt-Ergo 2.6.3, Z3 4.15.2, CVC5 1.2.1, Coq 8.18.0. Plus a prover-agreement measure: 145 goals rest on one prover alone (VERIFY-064) |
| `TCB.PRE` | preprocessor, flags, `__FRAMAC__` branches, `-CC` | `gcc -E -nostdinc`; `-DCANON_NO_REQUIRE -DNDEBUG` |
| `TCB.LIBC` | C library specifications the proofs use | Frama-C's `memcpy` … `free` |
| `TCB.AXIOM` | project-written specifications of uncheckable functions | VERIFY-017 (`snprintf`, `fprintf`), VERIFY-031 (`vsnprintf`) |
| `TCB.MODEL` | machine-model files | `tools/machdeps/`, regenerated and compared in CI; byte order not modelled |
| `TCB.COMP` | the compiler that builds the shipped binary | **not covered**. CompCert runs are informational only |
| `TCB.CORE` | Canon-C at the pin: reliance profile and inherited residuals | — (Canon-C's own row is empty) |
| `TCB.EXT` | each dependency extension, its label and basis | — |
| `TCB.SOUP` | each foreign library: version, hash, per-function assumptions | `integrations/autosar` against stand-ins |
| `TCB.HW` | hardware, memory-mapped I/O, `volatile`, DMA, interrupts, FPU behaviour | Canon-C: none beyond type sizes |
| `TCB.OS` | scheduler, threads, syscalls, libc runtime behaviour | T2's `malloc`, stdio, clocks |
| `TCB.CONC` | concurrency, which no prover here models | `docs/thread-safety.md` §5: "No proof covers any statement in this document" |
| `TCB.HANDLER` | the contract handler does not return | stated, not enforced |
| `TCB.CB` | callbacks supplied by the extension's caller | pq comparators, hashmap hash/eq outside the proof |
| `TCB.BUILD` | build and fetch integrity: how Canon-C and foreign sources are obtained, with hashes | dsPIC's XC-DSC SHA-256 pinned (`docs/verification.md`) |
| `TCB.ARG` | human arguments for each residual and deviation | `docs/deviations.md` |

**Rule R3.1.** The sheet states the **TCB delta**: the rows not inherited from Canon-C at the pin. The delta is how extensions are compared on the trust they add. Two E4 extensions can have the same class and very different deltas, for example zero foreign axioms against forty-one. The label carries a short form, e.g. `tcb+: 3 axioms, SOUP×1, HW`.

**Rule R3.2.** "Not covered" is a valid row value and is preferred to silence. The compiler and concurrency rows can never be empty.

---

## 4. Configuration and version skew

### 4.1 Configuration

Canon-C's proofs hold in one configuration, called **P** here (`docs/verification.md`, "What the preprocessor gives Frama-C"):
- `CANON_NO_REQUIRE` + `NDEBUG`;
- the fallback paths for checked.h and bits.h, equivalent to `CANON_CHECKED_FORCE_FALLBACK` + `CANON_BITS_FORCE_FALLBACK`;
- `CANON_DEFAULT_ALIGN` = 16;
- the volatile loop in `mem_secure_zero`;
- no `CANON_LIFETIME_DEBUG`, except in the lifetime job;
- tuning bounds at their defaults;
- `CANON_STRICT`, `CANON_ARENA_DEBUG`, `CANON_NO_REGION_PARENT` and `CANON_RESULT_ANON_UNION` unset.

Shipped builds differ: GCC/Clang use builtins (VERIFY-001), MSVC uses intrinsics, C11+ uses `_Alignof`, and checks are on.

- **Rule R4.1 (this answers B8).** `BASELINE.md` records P as a flag vector, generated from the proof jobs.
- **Rule R4.2.** Every evidence item (test run, analysis, proof) records its configuration as a delta from P. E4 must be obtained in P, or in P plus named extension flags.
- **Rule R4.3 (aligned build; this partly answers M11).** The scheme defines **P-aligned**: P's code-selecting flags (both `FORCE_FALLBACK` flags, `CANON_NO_GNU_EXTENSIONS` where the proof assumes C99 semantics, C99 standard, default bounds), with `require` **on**. Turning checks on is sound relative to the proof: a passing check runs proved code, and a failing one calls the handler (subject to `TCB.HANDLER`).

  An E2+ extension must test both its default build and a P-aligned build. The label shows `cfg:P` when the shipped recommendation is P-aligned, and `cfg:Δ` otherwise, with the delta in the sheet. Without this, an extension's binary runs the GCC builtin path, which no proof covers, while its label says E4.
- **Rule R4.4.** Configurations no evidence item covers are listed as "not covered", as Canon-C lists the macros no proof job sets.

### 4.2 Machine models and targets

- **Rule R4.5.** E4's `m` qualifier is mandatory (this answers E9 by disclosure, not by requiring more models).
- **Rule R4.6.** The tier field's claimed targets are checked against `m`. For a target outside `m`, the module's evidence there is its next class (tested or built).
- **Rule R4.7.** The extension inherits Canon-C's per-target reality. For example, `data/` is proved at x86_64 only, and the `aarch64` bare-metal row is "planned" (`docs/status.md`). So an extension claiming E4 on Cortex-M while using `vec` is `proved-elsewhere` for that path.

### 4.3 Pins

There are five pins, and each is recorded separately:
- **E**: the extension's Canon-C commit;
- **B**: this repository's baseline commit;
- **D_i**: each dependency extension's version and its Canon-C pin;
- **F_j**: each foreign library's version and hash;
- **S**: the scheme version.

The toolchain pin follows from E: Canon-C's `.github/actions/framac-setup` at E.

- **Rule R4.8 (fixes a defect in `CLASSIFICATION.md` §3).** Every field, core reliance included, is computed against facts **at E, never at B**. Today's rule recomputes core reliance when B moves. That would credit an extension pinned at an old E with a proof that exists only at the newer B, which is code the extension does not have.
- **Rule R4.9.** B is used only for **currency**, which goes in the status field (§5): the Canon-C records between E and B that affect the extension's reliance profile ("relevant drift"), computed from the fact file. Drift in modules the extension never uses does not count (this answers B3 with a relevance test rather than an age limit).
- **Rule R4.10.** Composition (§2.3 b and d) requires E to be identical across components. "Compatible" pins are not defined.
- **Rule R4.11 (this answers B2).** Pin a commit. A release tag may be cited alongside. v1.2.0's frozen modules (`CONTRIBUTING.md` "Frozen Modules") lower the risk of contract change, but do not replace the commit.

---

## 5. What happens downstream when Canon-C changes

Split the label into an **immutable evidence part** (true of E forever) and a **mutable status**: `current` · `drifted` · `advisory:<ID>` · `revoked:<ID>` · `stale`. Impact is computed as the extension's reliance profile intersected with the set of functions the Canon-C record affects, using the fact file (R1.5).

| Canon-C event | precedent | effect at the old pin E | effect on re-pin |
|---|---|---|---|
| **Residual retired** (a goal becomes proved) | VERIFY-079, VERIFY-087 | none; status `drifted` if it touches reached code | the inherited residual disappears. The extension's pinned proof state then fails its run (E4: "an unproved one that becomes proved fails"), which forces a record. The class can only rise through re-pinning |
| **Unit added / model added / instantiation added** | VERIFY-060 (models), new units | none | reliance can rise from `proved-elsewhere` to `proved-as-used` |
| **Proof regression** (a unit loses goals, a job is dropped) | — | none for what was proved at E. Status `drifted`, and a warning that the next pin is lower | reliance and class fall to what holds (`CLASSIFICATION.md` §3 "Lost evidence") |
| **Defect fixed in shipped code** | VERIFY-056 (hashmap `remove` at capacities 1–2) | status **`advisory:CANON-ADV-n`** for every label whose profile reaches the function, **without changing the E-class**: the evidence was what it was, but the code is known to be wrong | the advisory clears |
| **Soundness revocation**: a "proved" claim at E was vacuous or false | VERIFY-087 (false `memset` preconditions taken as hypotheses "made what WP proved there of nothing"); VERIFY-059 (contracts admitted undefined pointer comparisons); VERIFY-055 (false goals argued as residuals) | the one case where the immutable part is overridden. Affected functions drop from `proved-as-used` to `proof-voided`. Labels reaching them become **`revoked:<ID>`** for E4, and any downstream E4 resting on them is revoked transitively | re-proof at the fixed pin |
| **Contract change** (stronger precondition, weaker postcondition) | VERIFY-059, VERIFY-062 | none | the extension's proofs can break. Weakened postconditions propagate as weaker guarantees (R2.5.4) |
| **Toolchain bump** | — | none (E keeps its toolchain) | residual names can change. Matching by name is redone |
| **Tool soundness bug** (prover, WP) | — | status `advisory` for all E4, Canon-C included. Goals resting on one prover are listed first. Extensions should publish their single-prover set as VERIFY-064 does | re-run |

**Rule R5.1.** Canon-C advisories and revocations are recorded here as `ADV-NNN` records citing the Canon-C record. Each carries the affected commit range and function set. Canon-C's records are the source, and this repository only maps them.

**Rule R5.2.** For the `registry` basis, statuses are updated by the repository within a stated period. For `self` and `independent`, the keeper must check advisories before the label is shown. A label shown without a status check is shown as `status: unchecked`.

**Rule R5.3.** Statuses propagate transitively along composition edges (§2.3 b and d). A revocation in A revokes the E4 paths of B through A.

**Rule R5.4.** A label that is not re-pinned within N Canon-C advisory cycles after an `advisory` that touches it becomes `stale` (this answers G5 and G6 by mechanism rather than judgement).

---

## 6. Comparing extensions with each other and with the baseline

Trust here has several dimensions. **Do not collapse them into one score.**

| dimension | read from | ordering |
|---|---|---|
| evidence strength | E0–E4 per module | ordered |
| evidence scope | qualifiers m/c/i/cb; share of public surface at the headline class | set inclusion |
| reliance | the §1.4 profile | ordered |
| TCB delta | §3 | set inclusion, fewer is better |
| residuals | own/inherited, by type | partial |
| label assurance | basis `self`/`independent`/`registry` (and C12's finer values) | ordered |
| currency | status (§5) | ordered |

- **Rule R6.1.** Two labels are **comparable** only at the same E, or when there is no relevant drift between their pins.
- **Rule R6.2.** A **dominates** B only if A is at least as good on every dimension. Otherwise they are **incomparable**, and the registry says so instead of ranking them. This answers R6 and keeps the scheme from producing a league table that hides a TCB difference.
- **Rule R6.3.** The Canon-C calibration rows (§1.2) are shown alongside, so every extension is read against "the module of Canon-C it most resembles". An extension reaching `compare.h`'s row (E4 at 10 models, no residuals, empty TCB delta) is as strong as the core. One at E4[x86_64, int] is as strong as `vec`.

**What different users take from this (my lens only):**
- **Individuals:** the headline and status.
- **Open-source projects:** headline, module map and drift.
- **Companies:** the bill of evidence for their exact combination (§2.3 d), and the P-aligned build.
- **Safety assessors:** the TCB delta, the configuration match between proof and shipped build, typed residuals, and revocation history.
- **Canon-C itself:** the calibration record, and the fact file as the interface it maintains.

---

## 7. Changes to existing open questions

| question | proposed answer |
|---|---|
| B3 | relevant drift, not age (R4.9) |
| B4 | generated fact file (R1.5) |
| B5, B6 | compute at E only; re-pin to change (R4.8) |
| B8 | yes, flag vector P, plus the P-aligned build (R4.1–R4.3) |
| C1 | replace the exception with the zero-code principle (§1.4) |
| C2, C3 | replace the three reliance values with the profile (§1.4) |
| C4, E7 | per-module evidence, weakest-link headline (R1.2, R2.1) |
| C5, F5 | foreign library goes in TCB.SOUP plus an attributed foreign-evidence field (§2.3 c) |
| E2 | one shared reliance tool (R1.5) |
| E9 | mandatory `m` qualifier (R4.5) |
| F6 | no cap; `callback` limits E4's `cb` scope (§2.3 c) |
| G5, G6 | status field and advisories (§5) |
| M1 | allowed, under R2.4 (one Canon-C) and transitive status |
| M10 | the application owns the handler; conflicts are composition errors (§2.3 d) |
| M11 | default build plus P-aligned build required (R4.3) |
| R6 | dominance only (R6.2) |

**New questions this raises:**
- Who maintains the fact file when Canon-C's records change on most pushes?
- Should Canon-C publish advisories itself? That is Canon-C's decision (B7).
- Should the `re-proved` reliance value require the extension to use Canon-C's own driver pattern (`*_verify.h`)?
- What is N in R5.4?
- Is a P-aligned build with `require` on acceptable for hard real-time users, given the handler's cost?

**Files read:**
- `Canon-C/docs/verification.md` (Overview; "The proved configuration"; "Generic code"; "Machine models"; "The other builds"; "Tools that are themselves verified")
- `Canon-C/docs/deviations.md` (VERIFY-001, 006, 008, 009, 021, 023, 051, 055/056, 059, 087)
- `Canon-C/docs/vmacros.md` (Shape A/B; roadmap table)
- `Canon-C/docs/status.md`
- `Canon-C/docs/thread-safety.md` (§1, §5)
- `Canon-C/CONTRIBUTING.md` (Frozen Modules)
- `this repository/{BASELINE,CLASSIFICATION,METHODOLOGY,TESTING,OPEN-QUESTIONS}.md`
- `this repository/records/CLS-00{1,2}.md`

No repository was modified.