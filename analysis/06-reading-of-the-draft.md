# Critical reading of the external-classifications draft

All files under `this repository` were read in full. Every Canon-C fact below was checked against `Canon-C` at `64cb151a` (the BASELINE.md pin, which is HEAD of the local checkout).

## 0. Verdict in one paragraph

The draft is careful about provenance (pins, records, "claims in prose count for nothing"), but its label mixes four kinds of statement in one flat string: **what the code is** (domain, contact, tier), **what was shown about it** (E-class, core reliance), **who vouches and who can see the proof** (basis), and **what it was measured against** (pin). Two of those are presented as orderings that the text then contradicts. `core reliance` is computed at the wrong granularity (headers, not functions, instantiations, configurations and machine models), so `verified-only` claims more than Canon-C's own record supports. `basis` is not a trust tier. It is three axes squeezed into three values (independence, visibility, re-execution), and under it the verified baseline itself would score lowest. Nothing in the draft lets two labels be compared, because the label leaves out the things that make labels comparable: extension version, scheme version, targets, configuration and date.

---

## 1. Internal inconsistencies (each with location)

1. **Basis is "not an order", and then it is ordered.** `CLASSIFICATION.md` §1.7 says "A `self` or `independent` label is not lower than a `registry` one in any field". §4 then says the composite has "a basis no stronger than the extension it includes: a `registry` extension built on a `self` one is `self`". `METHODOLOGY.md` §9.3 ("can move to `registry` later") and `OPEN-QUESTIONS.md` C12 ("weigh an assessor's check far above a colleague's") also assume an order. The draft needs to choose: either basis is an ordered trust tier, or it is unordered provenance metadata.
2. **"The lower value" is defined for only two of seven fields.** §2 says: "When a field cannot be decided, the lower value is given". Only evidence (E0..E4) and core reliance have a stated order. Contact has a "most outward" order, but it is unclear whether `pure` or `global` counts as "lower" (more conservative). Tier is the same problem: is T0 (fewest requirements) lower, or T2? Domain and basis have no order at all.
3. **Core reliance is measured against the wrong pin.** §1.6 says "Every other field is true at this commit" (the extension's own Canon-C pin). §1.5 says reliance is computed "against `BASELINE.md`, §3", which describes this repository's pin only. §3 "Baseline moves" then recomputes registered entries' reliance at *this repository's* new pin, while their other fields stay at the extension's pin (`OPEN-QUESTIONS.md` B6). An extension pinned at Canon-C commit Y has no baseline table for Y, so the label silently mixes two Canon-C states.
4. **"A header the units include" means three different things in three places.**
   - `README.md` lines 64–66 reads `verified-only` as "headers that are Canon-C verification units or that those units themselves include".
   - `CLASSIFICATION.md` §1.5 limits that to `(types.h, sizes.h, contract.h)` and puts `ownership.h` under `mixed`.
   - Canon-C's units include more than those three. `ownership.h` is included by `semantics/borrow.h:23`, `data/stringbuf.h:32`, `data/bitset.h:25` and `data/deque/deque_impl.h:22`. `lifetime.h` is included by arena, pool, region, borrow, stringbuf, bitset and deque_impl.
   - Under the README reading, `ownership.h` (including its `DEFINE_OWNED`) is `verified-only` by construction. Under the §1.5 reading, *any* extension using `stringbuf.h`, `bitset.h`, deque or `borrow.h` is `mixed` without C1's exception.
   - C1's stated premise ("without the exception … none could reach E4") understates this. The exception is needed just to use proved data structures, not only for M-3.6's annotations.
5. **`lifetime.h` and `hashmap_range.h` / `hashmap_fmt.h` are not placed in the §1.5 table.** BASELINE §3 lists them, but the reliance table names neither. `lifetime.h` is a unit "of narrower scope", which raises the question of which reliance value it gives.
6. **OPEN-QUESTIONS E3's "current rule" is not in TESTING.md.** E3 says MSVC is "Required unless the tier excludes Windows", but `TESTING.md` E2 never mentions MSVC, and no tier excludes Windows (tiers are T0/T1/T2 plus named requirements).
7. **M15 says "Not stated", but E1 already requires records.** E1 requires "It meets `METHODOLOGY.md`, every departure named", which includes M-8.1–M-8.3. Records are therefore already required from E1 unless a departure is named. Either M15 is answered, or E1 needs to exclude §8.
8. **E4 partial vs whole.** `OPEN-QUESTIONS.md` E7's current rule is "whole extension". `TESTING.md` E4 and `CLASSIFICATION.md` §1.5 speak of "the code it proves" and "the proved code", which implies proof of only part of the extension can count.
9. **E4's "automatically" excludes Canon-C's own method.** `TESTING.md` E4 says "Frama-C/WP proves them automatically" and the prover toolchain "must be Canon-C's own". Canon-C's toolchain includes Coq for 12 `bits.h` goals (`docs/verification.md`, "The tools, and what is trusted", VERIFY-061). Under the draft, an extension doing exactly what Canon-C does would have those goals counted as unproved residuals.
10. **Domain obligations are prose, and §2 discards prose.** `CLASSIFICATION.md` §2 says "Claims in prose count for nothing, whatever the basis". Every domain page's "An extension must state" list is prose claims, for example constant time in `CMP.md` and durability in `ENV.md`. The draft never says whether stated obligations are *declared* (unchecked) or *evidenced*, or at which E-class each one must be evidenced.
11. **`CMP` claims `pure`, but `CMP.CRYPT` needs entropy.** `domains/CMP.md` says CMP has "no handle … no global" and "can keep `pure` contact", yet `CMP.CRYPT` must name "its source of entropy, and the tier requirement that brings (`T2+posix`, `device`)". An entropy source is a handle or a global. Domain and contact contradict each other here, and `domains/README.md` admits the domain cut *is* the contact cut, so the two fields are partly redundant.
12. **The contact field has no value for `PLT`.** `domains/README.md` gives PLT "none at run time", but §1.3 has no `none`. `PLT.TEST` "may replace" `canon_contract_handler` (`domains/PLT.md`), which is `global` contact *and* the subject of open M10.
13. **The README calls domains layers.** README line 10 says "which layer it belongs to", but `METHODOLOGY.md` M-2.1 puts every extension in the single layer above `util/`.
14. **Small factual slips.**
    - CLS-001 cites "M-1.1 to M-9", but §9 has no rules.
    - CLS-001 says "six fields". That is correct for its date, but nothing marks it superseded, although `records/README.md` requires "a dated note pointing to" the correcting record. CLS-002 added the seventh field without adding that note to CLS-001.
    - BASELINE "Read from" omits `docs/deviations.md` and `docs/architectures.md`, which it and `PLT.md` cite.
15. **Question IDs collide with class names.** `OPEN-QUESTIONS.md` numbers evidence questions E1–E18 while the classes are E0–E4. CLS-001 says "E1 (minimum targets at E2), E2 (shared tooling …)" and question "E4" is about fuzzing, not Verified. Likewise question "M1" vs rule "M-1.1", and question "C1" vs the "contact" field. IDs need a prefix that cannot be confused (e.g. `Q-EV-4`).

## 2. Is `core reliance` sound against Canon-C's record? No.

`verified-only` is computed from *headers reached* (§1.5, `TESTING.md` E1). In `docs/verification.md`, "proved" is narrower in at least eight ways that header reach cannot see:

| Canon-C fact | where | consequence for `verified-only` |
|---|---|---|
| Generic code is proved only at the instantiations its drivers use (vec/deque/stack at `int`; hashmap at `u64`→`int`; slice at `i32`, …). "An instantiation at another type is not proved separately." | verification.md, "Generic code: the instantiations proved" | An extension instantiating `vec` at its own struct is labelled `verified-only` on code no proof covers. |
| Caller-supplied hash/equality functions and priority-queue comparators are "outside the proof". | same section; "What the preprocessor gives Frama-C" (priority_queue) | Every hashmap/pq user brings unproved code into the "proved" path. |
| Proofs run with `-DCANON_NO_REQUIRE -DNDEBUG`. A replaced contract handler that returns runs the function "outside the proof". | "What the preprocessor gives Frama-C" | Reliance depends on build configuration and on the handler (M10). |
| `__FRAMAC__` selects code shipped builds do not use: checked.h/bits.h fallbacks vs GCC/Clang builtins unless `CANON_*_FORCE_FALLBACK`; `mem_secure_zero` vs `memset_s`; `CANON_DEFAULT_ALIGN` under C11. | same | A default GCC build of a `verified-only` extension does not run the proved arithmetic. B8 is a soundness question, not a pinning detail. |
| Only the ten `core/` units (and compare's order) are proved at nine extra machine models. `semantics/` and `data/` are proved at x86_64 only. | "Machine models"; `docs/status.md` "proved at its type sizes" column | A T0/T1 extension on Cortex-M using `data/vec` is `verified-only` with no proof at its type sizes. Reliance needs a target dimension. |
| 682 unproved goals remain, each named in `docs/deviations.md`. Some filed residuals were later found *false* (hashmap `remove`, VERIFY-055 correction, repaired by VERIFY-056). | Overview card and dated notes | Header-level reliance hides per-function residuals. A function with an open residual counts the same as one fully proved. |
| `lifetime.h` is proved at level 4 / `NO_ATOMICS` only. Levels 1–3 are unproved, and lifetime-debug builds' `lt` fields are outside the proofs. | "Lifetime"; VERIFY-021 | Any extension built with `CANON_LIFETIME_DEBUG` (which `domains/EXE.md` discusses) leaves the proved configuration. |
| Trusted axioms: `snprintf`/`fprintf` in diag.h, `vsnprintf` in stringbuf.h, Frama-C's libc specs. Pointer validity outside an object, uninitialised reads and unsequenced effects are not checked. | "The tools, and what is trusted"; "What 'no run-time error' covers" | `verified-only` via `diag.h`/`stringbuf.h` rests on stated axioms. E4's "means what Canon-C's proved means" needs these stated, not implied. |

Also:
- The -CC workflow is "the only proof of deque's" macro-body contracts and "runs on pushes to master … not on pull requests". The freshness of a proof is itself a property of the baseline.
- `reviewed` is Canon-C's "Reviewed (light), not WP-verified" (verification.md line ~5827). Its evidence (tests, fuzzing, sanitizers, Valgrind, VERIFY-053) is close to `util/`'s "tested, not proved". The gap between `reviewed` and `mixed` is smaller than the gap between `verified-only` and `reviewed`, so the three values are not evenly spaced (C3).

**Conclusion.** Reliance must be computed over *the Canon-C functions and macro instantiations the extension actually uses*. Each one needs a status of proved / proved-with-named-residuals / reviewed / tested, qualified by instantiation type, configuration and machine model. A single `verified-only` should be a summary that can be derived from that list (C2), not the measurement itself. An include scan (E1) cannot produce this. Open question E2 (shared tooling) therefore decides whether reliance is measured at all.

## 3. Where the E0..E4 ladder conflates different things

The ladder folds at least seven independent dimensions into one number:

1. **Method**: build, test, sanitizer, fuzz, static analysis, MISRA, MC/DC, race detection, deductive proof. Each is a different *kind* of evidence.
2. **Strength within a method**: fuzz duration (E4 question), MC/DC figure vs threshold (E5; Canon-C's own coverage job *has* a threshold, `.github/workflows/README.md` row 3), MISRA rule set (E6, S4), one model vs ten (E9).
3. **Breadth**: compilers, targets, standards, configurations (E2 bullets; C8; M11). Canon-C reports these as a *matrix per target* (runs / builds / proved at its type sizes / pinned / informational, `docs/status.md` "The words used"), not as a ladder.
4. **Scope**: whole extension vs modules (E7). Adapters vs core logic. The foreign library is excluded, but nothing marks that in the label.
5. **Process**: records, pre-registration, pinning (M-8, E1/E2 "pinned outcomes", E4 "pinned proof state"). This is Canon-C's distinctive discipline, yet it is a side condition, not something the label reports.
6. **Conformance vs correctness**: E1 "Conformant" checks *structure* (includes, naming, strict build). It is evidence of fitting Canon-C's shape, not of correctness, and should not sit on the same scale as "Tested".
7. **Tool substitution**: replacing a baseline tool is allowed with differences stated (E17), so two E3s can rest on different checkers with no rule about equivalence.

Effects of cumulativity:
- A crypto library with machine-checked proofs in another tool (E8), but no MISRA run, is capped at E2.
- An E4 extension on one x86_64 model sits above an E3 extension run on twenty targets.
- Canon-C itself, judged as a whole, could not be E4 under E7's whole-extension rule (`algo/` and `util/` are unproved; BASELINE §3), and its Coq goals would not count (inconsistency 9). The baseline is not expressible on the scale it is supposed to anchor.

**Recommendation for the synthesis.** Keep a coarse E-class as a *summary*. The authoritative content should be a per-property evidence profile (method × strength × breadth × scope), with E-class derived from it by a published rule. That makes the summary comparable and lets readers in different industries weight the dimensions they care about (S1, S4).

## 4. Is `basis` a trust tier? No: it is three axes, and it mis-ranks the baseline

`basis` (§1.7, CLS-002) packs together:

- **(a) Independence of the checker**: author / same team / same organization / customer / accredited assessor (G11, C12).
- **(b) Visibility of evidence**: private / shared under agreement / public.
- **(c) Depth of the check**: read the sheet; read CI logs; **re-ran** the automated runs from sources; re-derived the label with shared tooling. `TESTING.md` asks that runs be *repeatable* but nobody is required to repeat them. `METHODOLOGY.md` §9.3 says "checked … from what is found there" without saying whether "found" means inspected or reproduced.

Plus two attributes that are missing entirely:
- **(d) Accountability**: `independent` may name the checker as "withheld" (§1.7, template), which gives a third party nothing to rely on.
- **(e) Recency**: "Checked on" appears in the sheet, not the label. E16, G5 and R3 (badges outliving labels) all follow from this.

Consequences:
- **Canon-C itself would be `self`.** It is checked by its own maintainers, with public, pre-registered, pinned, reproducible evidence. That is the lowest basis, although its trust comes from public reproducibility plus pre-registration, not from third-party review. A scheme whose top trust anchor scores lowest on its own trust field has the wrong axis.
- An open-source project that publishes everything but does not register is `self`, with no way to say "evidence public". `README.md`'s audience table equates "open source" with `registry`.
- A colleague down the corridor and an accredited ISO 26262 assessor both give `independent` (G11, C12).
- `registry` is not obviously independent. G4 (first-party extensions in the same organization) and the absence of any reviewer conflict-of-interest rule mean registry reviewers could be the authors.
- §4's composition rule cannot work across axes. A `registry` extension built on an `independent` one has inherited evidence that is not public, which contradicts G2's answer that `registry` needs public evidence.

**Recommendation.** Split basis into independence (an ordered scale with a stated minimum separation), visibility, check depth (inspected / re-executed / re-derived with shared tooling) and named accountability. Then derive "trust tiers" as published *combinations* of those values (e.g. a public reproducible tier, which Canon-C itself would meet, vs an assessed-private tier), rather than declaring three values and hoping they order.

## 5. What the draft cannot express that the owner's question needs

**Classifying extensions against each other.** R6's current rule is "Only by their labels", but two labels are only comparable if all of the following match or are stated:

- the same scheme version (missing from the label; in the sheet only);
- the same or a declared-compatible Canon-C pin (B3 has "No limit");
- the same reliance measurement (E2: each extension writes its own include check);
- the same targets and configurations (C8, M11; not in the label);
- equivalent tools (E17).

The label has no extension version or commit at all (§1.6 pins Canon-C only; "Commit classified" is in the sheet and may be "the owner's version identifier"). A label shown in product documentation therefore does not identify what it labels. At best, comparison is a *partial order per dimension*. The draft should state the comparability preconditions explicitly, and define "dominates" (A ≥ B on every dimension at comparable pins) instead of implying a ranking.

**Against the verified baseline.** There is no way to put Canon-C's own headers on the same scale:
- `core/` would be proved at 10 models, `data/` at 1 model, `queue.h` and `convenience/` reviewed, `util/` tested, `algo/` planned.
- An extension's position "relative to the baseline" should be a statement like "uses N proved functions at its targets' models, M at x86_64 only, K reviewed, J tested, plus its own evidence profile". The draft only offers the three-valued `core reliance`.

**Trust tiers.** Covered in §4. In addition, there is no tier for:
- foreign-library evidence (F5: "named, not adopted");
- assumptions an E4 proof makes about foreign code or MMIO (`domains/ENV.md` HW says "named as trusted", but neither the label nor E4 requires those assumptions to be listed).

**Reader needs the label cannot answer today**, with the open question that blocks each:

| reader need | blocked by |
|---|---|
| stability of the API | C9 |
| required C standard (C99 vs C11) | M4; this is a platform requirement missing from `tier` |
| security posture of a wrapped library | F4 |
| whether a label is current | G5, E16 |
| what "E3" is worth to an assessor | S1, S2 |
| per-module contact | C4 |
| per-module evidence | E7 |
| licence and copyleft at a glance | F2; licence is in the sheet only |

## 6. OPEN-QUESTIONS items that are really the trust model, and must be decided together

These items are not independent. Deciding them one at a time will reproduce the contradictions in §1.

- **Who vouches (basis):** G1 (reopen), G4, G7, G10, G11, G12, C12, R3, E16, E18. Together they define independence, visibility, re-execution, accountability, freshness and display.
- **What "verified" relies on (core reliance):** C1, C2, C3, B8, E2, E9, M10, M11. Together they decide whether reliance is header-, function- or instantiation-level, and in which configuration and model.
- **What the evidence scale is:** E5, E6, E7, E8, E10, E11, E12, E13, E17, S4. Together they decide whether the scale is a cumulative ladder or a profile plus a summary, and what counts as equivalent.
- **Comparability across labels:** B1, B3, B6, C8, E1, R1, R6. Together they decide what must match for two labels to be compared, and how labels age.
- **Composition and borrowed trust:** M1 (and CLASSIFICATION §4), F1, F5, F6. These decide how evidence, reliance and basis propagate through extensions and foreign libraries; under §4, basis is a minimum over the stack, which assumes an order.
- **External standards:** S1, S2, C10. These depend on everything above: no mapping is possible until the dimensions are separated.

Also renumber the question IDs (inconsistency 15) before more questions are added.

## 7. What must be versioned (and where it currently lives)

| item | today | needed |
|---|---|---|
| Scheme version | "latest CLS record it follows" (sheet only) | Its own version, in the label. CLS records also change BASELINE pins and individual registry entries (`records/README.md`), so "latest CLS" moves for reasons unrelated to the rules. |
| Extension version/commit | sheet only; may be a non-hash | in the label; a reproducible identifier |
| Canon-C pin | label (short) | keep; plus the reliance table *at that pin* (fixes inconsistency 3) |
| Baseline table (proved functions × instantiations × models × configuration) | hand-read prose, BASELINE §3 | generated and versioned (B4, D7) |
| Reliance/include-check tool | none (each extension's own, E2) | one tool, versioned with the scheme |
| Evidence class definitions | TESTING.md, no version | versioned with the scheme; a label cites the definitions it was judged under |
| Domain codes, named requirements | added "by record" | versioned list; codes never reused |
| Toolchain and substitute tools | sheet "Tools" table | keep; plus pinned Frama-C config flags (B8) |
| Foreign library versions | sheet (M-6.6) | keep; consider label (C5) |
| Date checked and checker identity | sheet | label or attached signature; needed for freshness and accountability |
| Label history | sheet "History"; R2 | append-only, as Canon-C's records |

## 8. Smaller points worth fixing in passing

- `TESTING.md` E2 asks for T0/T1 targets to be *built* but tests to *run* "on claimed targets". Canon-C distinguishes runs from builds (`docs/status.md`), so the label should say which.
- `REGISTRY.md` has no extension version or scheme version column.
- `README.md`'s example reading ("who holds its evidence") is ambiguous about whether the checker or the owner holds the evidence.
- `domains/README.md`'s "nearest to the verified core" column implies that only CMP can reach E4. Nothing in TESTING.md says so.
- §3 "Lost evidence" lowers a class, but for `self` and `independent` labels nobody is responsible for noticing the loss (E16, G5).