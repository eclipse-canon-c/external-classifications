COMPLETENESS CRITIQUE of the trust model proposal. I checked it against Canon-C @64cb151 (Canon-C) and the draft at this repository (HEAD b7d1860, CLS-001..004). Nothing was written to either repository.

## (1) Factual errors, with corrections

F1. **The smoke tests are not clean, which is the most important error.** E-4 condition 2 says "WP smoke tests are clean", and the anchor check §3.3.1 says "met". Canon-C's `docs/verification.md` lines 1036–1045 say: "The pins are 234 failures in 19 units". These are the nine `memcmp`-calling functions (at the call and in the code after it) and branches that no execution reaches. The job fails only on *unpinned* smoke failures. As worded, Canon-C fails the scheme's own E4 entry condition.
- Fix: "Smoke tests run on every proof unit. Every failure is pinned by name and typed (unreachable branch / tool model limitation), each with an argument. Any unpinned failure fails the run." In the anchor table, read "met, with 234 pinned failures in 19 units (VERIFY-088)".

F2. **arena.h residuals (§7.1) are misattributed.** The proposal sends readers to VERIFY-009 for the residual names and calls 33 "the goal-instance difference". Per `verification.md` lines ~2640–2650 and 5745, arena's 33 unproved goals are memory.h's 31 inherited plus 2 of its own: the zero-content `ensures` of `arena_alloc_zero` and `arena_alloc_aligned_zero`. Those 2 are filed under **VERIFY-017's byte-view block**. VERIFY-009's own categories were retired (VERIFY-023/036/039).
- Fix: `r: own 2 (VERIFY-017 byte-view, memory-model type); inherited 31 instances of memory.h residuals (distinct origins counted by CAL)`.
- Also add `mm: Typed+Cast` (it is known: arena summary, line ~2634) and MC/DC 59/66 with MCDC-003. These are facts, not *CAL*.

F3. **The bundle sanction is not in SECURITY.md.** "Bundle not produced on request → suspended; withdrawn after 30 days (`SECURITY.md` §5.2)" is unsupported. §5.2 says only "its evidence is no longer available to anyone". The 30 days in SECURITY.md is the dispute response time (§4). Mark it as a new proposal and add it to T4. "90 days (§5.3)" is also not in SECURITY.md: §5.3 says "a time the registry sets and publishes". The proposal does mark it "proposed", but it then lists G13 as *answered*.

F4. **README badges (§6.9).** There are six "Configurable" standards badges, not five. They are on lines 79–84, and ECSS-E-ST-40C (line 84) was omitted. More "Configurable" badges (ASan+UBSan, Valgrind, Fuzzing, WCET, aiT) sit at lines 31–33, 56 and 75.

F5. **P (§6.2) is incomplete and partly not settable by flags.** `verification.md` lines 647–680 say:
- `CANON_DEFAULT_ALIGN`=16 holds only in a **C99** build. A C11+ build uses `_Alignof(max_align_t)`. So P must say "C99 standard", not "C99 value".
- `mem_secure_zero` takes `memset_s` when `__STDC_LIB_EXT1__`. P must exclude that path.
- Frama-C preprocesses as GCC at C11+ with `__GNUC__` defined. Branches not gated on `__FRAMAC__` take their C11/GCC arm under proof (compile-time only, per Canon-C).
- MSVC takes bits.h intrinsics unless `CANON_BITS_FORCE_FALLBACK` is set.

Also, the proof jobs do not set the `FORCE_FALLBACK` flags: `__FRAMAC__` selects the fallbacks. Only the coverage and CompCert jobs set them (line ~849). So P is "the shipped configuration equivalent to the proof view", not "the proof jobs' flags".

F6. **The contract.h citation is incomplete.** For "the shipped default handler body is not the proved one", cite lines ~659–661 (the `__FRAMAC__` no-exit loop), not only 640–645.

F7. **lifetime.h has a weak specification.** The proposal's lifetime row is correct (VERIFY-021, deviations.md 5065+). It omits two things that bear on `s` and on contact/thread:
- The spec is only `ensures \result != REGION_ID_STATIC`, and there is "No `assigns` clause: it cannot be written" (verification.md line 5736).
- "the verified path is the only one that is NOT race-free" (same line).

So the row is `s:key` at best, and it is the only E4 entry whose proved configuration is the race-prone one.

F8. **Wrong line for algo Shape A.** The cite for "Shape A bodies already appear in the MC/DC table" is `docs/vmacros.md` line 271 ("The nine Shape-A modules already surface…"), not ~108–110. The `fold`/Shape B row is at ~760, which is correct.

F9. **The -CC workflow gap is missing from FT-2 and the data/ row.** The -CC workflow "is the only proof of deque's, the borrowed slice's and the struct instantiations'". It "runs on pushes to master… not on pull requests" (lines ~689–692). So deque's macro-body contracts and vec at the 16-byte struct have proof freshness at master pushes, not on PRs.

F10. **util/* as a block is not verifiable as "E2".** E2 (`TESTING.md`) needs a test per public function, and fuzzing for parsers (`util/parse.h`). `util/stopwatch.h` has its own MISRA deviations (MISRA-DEV-011). CAL must place each util module separately.

Verified correct (no change needed):
- verification.md lines 15–17, 67–74, 466, 477, 622, 713–730, 733–760, 849/859, 1092–1095.
- status.md lines 14–37, including x86 32-bit `core/arena.h` at line 35.
- thread-safety.md lines 248, 261, 269.
- misra-campaign.md line 215.
- core/arena.h lines 58–61.
- util/log/log.h lines 8, 20–26, 39–48, ~90, 106, ~216, ~231.
- CONTRIBUTING.md line 153.
- AI-USAGE.md ~15–25.
- The VERIFY IDs cited all exist with the stated subjects: 001, 004, 008, 009, 017, 020, 021, 023, 031, 051, 053, 055, 056, 059, 060, 061, 064, 087, 088.
- CLS-004 content, SECURITY.md §2/§4/§5, ARTIFACTS.md §2–4, DEVIATIONS.md §4, schema patterns, and README line 10 "which layer".

## (2) Gaps

**Tiers of trust are not fully answered.**

G1. **Footing does not enter the grade, except for Proved.** §1.2 says "Evidence ≥ E2/E3" without saying own or effective (min(own, footing)).
- tpool (E3 on E2) is graded Examined, and fixq's later Examined (E3 on E2) also passes. If the effective value were meant, both would fail.
- Fix: decide explicitly. Recommended: grade criteria use **own** evidence. The footing floor is always printed beside the grade, and no grade word is ever shown without "on E<footing>".

G2. **SOUP share does not affect the grade and is missing from the short form.** cnet-lwip, about 90% SOUP, gets the same grade word as native code, which is the "foreign-code eclipse" failure. FT-6 says `soup:` is "always shown", but the §1.3 short form has no `soup:` slot, only `tcb+N`.
- Fix: the short form must carry `soup:<lib>(<share>)` whenever it is non-empty.

G3. **The grade word "Proved" carries no specification depth.** A `s:rte` proof with weak contracts, or AI-written contracts reviewed only by their author (E-4 condition 7 lets the reviewer be the author), is graded "Proved". This is pre-mortem failures 3 and 23. `s` is also a *judgement* (rte/key/full), yet §3.2 calls the E4 qualifiers "tool output", and dominance uses `s` mechanically.
- Fix: show `Proved{s}` in the short form, e.g. `Proved{rte}`.
- Make `s` above `rte` an examination item, or self-declared and marked `s:key(claimed)` until examined.
- Require the condition-7 reviewer to be a non-author named human.

G4. **Separation is missing from the short form for Replayed.** `Replayed·private` by a same-company peer looks the same as a registry replay. Fix: `[Replayed:peer·private]`.

G5. **There is no tier or grade for "re-checked as used".** An integrator who replays a label in their own configuration has no statement type for it. Add a `replayed-in-use` statement (signed, U-scoped), so that B5/B11 relying parties can record their own replay without minting a new label.

**Comparison is not fully answered.**

G6. **There is no comparison of two versions of the same extension**, i.e. a delta or regression report: what changed, which axes fell, which modules need re-replay. This is needed by distros (B11), OEM contract enforcement (B5) and auditors (C2). No delta replay exists either (the cargo-vet delta audit, research L10): every new commit needs a full replay. Add a "same-extension delta" outcome and a delta-replay rule that re-runs only items whose inputs changed. The rule is computable from the fact file and the bundle manifest.

G7. **The baseline reference row is undefined when footing is empty** (the extension executes no Canon-C code, e.g. pure fixq_core using only types or macros). Define it: the reference row is `n/a`, and the view falls back to the CAL row of the layer the extension most resembles, *labelled as illustrative and never as a comparison*.

G8. **CAL is per module, but footing is per function and instantiation.** §4.6 takes the "meet of the CAL rows of the Canon-C functions and instantiations". CAL-001 rows (§3.3.2) are per module, and lifetime alone is per function. CAL must be emitted at fact-file granularity (function × instantiation × model × configuration), with module rows as summaries.

G9. **Comparison with a non-Canon-C alternative**, such as a standalone certified library, is what integrators actually face. The proposal never says this is out of scope or what to show instead. Add one sentence: no comparison is made; the foreign library's foreign-evidence row and SOUP facts are shown side by side, unranked.

G10. **Comparison output ignores advisories.** The gate requires only "standing shows a grade", and `advisory` shows a grade. A clean A and an advisory-affected B can come out `equivalent`. Rule: any non-`active`/`frozen` standing is printed as a row in the comparison table, and `equivalent` is never returned when the standings differ.

**Unserved stakeholders.**

G11. Students and educators (A2): a sandbox or test namespace that cannot be mistaken for the registry. One sentence would do it, e.g. labels with `sch1.0-sandbox`.

G12. Medical (B7, IEC 62304 SOUP): functional/performance requirements and HW/SW prerequisites are needed at *any* level shown to others, not only at E3/Examined. Require the assumptions-of-use section in the `production` profile, or at least a minimal SOUP block.

G13. Avionics (B6): MC/DC is on source only. State in the technique table whether coverage is source or object, and add a facet or TCB note (`TCB.COMP` already covers the compiler).

G14. Tool vendors (C3) as examiners, and buyer-chosen "friendly" assessors (B5): conflict-of-interest declarations are required only for registry examinations (AS-2). Extend the COI declaration to every `external`/`assessor` statement: employer, payer, tool vendor relationship.

G15. Canon-C as a stakeholder (D1): the proposal gives Canon-C no demand signal. Add a fact-file-derived report of which functions and instantiations extensions use outside the proof or re-prove (FT-2/FT-3 output aggregated). This is Canon-C's "where to prove next".

G16. Competitors (D5): §3.1.4 lets "a dispute" put a label in `suspended`. That is a weaponisation path. Suspension on a dispute should require a reviewer's prima facie finding, recorded in the DSP, not just a filing.

G17. Auditors after an incident (C2): grades are "computed on read, never stored", and standing is "computed". An auditor cannot reproduce "what was shown on 2028-03-01" unless the tool version, the fact-file version and the standing transitions are logged.
- Fix: every computed standing transition is written to the append-only store with a timestamp.
- Grade evaluation is reproducible "as of" a date, pinned to the scheme, tool and fact-file versions.

G18. AI agents (A10): require consumers to verify signatures. A label whose AS-1 signatures do not verify displays as `claimed` in machine output as well.

**Unmitigated or partly mitigated failure modes.**

G19. Failure 11, narrow claims: the headline, grade and badge carry no scope. "Proved" on one x86_64 target is badge-identical to multi-target. Add a scope count to the short form, e.g. `{2t×2c}`.

G20. Failure 20, forks: a label is bound to the commit, but no rule binds it to repository identity or namespace. A renamed fork at the same commit can show the parent's label under a new name. Add: the label names the repository identity; a fork re-issues under its own name, citing the parent sheet.

G21. **Canon-C is unlikely to clear its own grade preconditions.**
- §6.8 defines a content-addressed bundle. Canon-C's evidence is GitHub CI artifacts with retention limits. Without a bundle, Canon-C's rows are `claimed` (→ Listed), not even `shown`. CAL-001 must create and archive a Canon-C bundle per baseline.
- `replayed` requires re-running **every automated item**. Canon-C's items include dsPIC XC-DSC fetched from Microchip, macOS/Cygwin/FreeBSD runners and CompCert under licence terms (`docs/compcert-licensing.md`). Full replay is infeasible.
- Fix: replay scope is **the items that support claimed values**. Informational jobs are excluded, and proprietary-tool items are marked `not replayable: <reason>`.

G22. Frozen safety programmes against advisories (X7): with "unaddressed 90 days → withdrawn", a frozen programme that mitigates a pinned-lwIP CVE operationally is withdrawn. SECURITY.md §2 already allows "the owner shows that the classified configuration is not affected". Carry that over, and also accept a documented mitigation in assumptions of use, as "addressed".

G23. `production` profile: "E2 on ≥ 2 compilers on every target in U" fails single-vendor targets (e.g. dsPIC XC-DSC, `verification.md` dspic row). Allow "≥2 compilers where ≥2 exist for the target; otherwise one, named".

G24. `stale` for `claimed`/`shown` labels: "no replay or confirmation for 12 months" never defines *confirmation* or who gives it. If the owner self-confirms, the rule is empty. Define it as "the owner re-runs the bundle recipe at the same commit and re-signs", or say that `stale` cannot apply below `replayed`.

G25. The E1 conditions do not apply to Canon-C. The include check (M-1.3/1.4), the METHODOLOGY conformance and the prefix rules are extension-shaped, and the cumulative E-scale requires E1 before E2..E4. CAL needs an explicit "E1 equivalence for the baseline" clause, or Canon-C rows cannot be placed by "the same rules" (CAL-1).

**OPEN-QUESTIONS coverage.** Every open ID (G4–G14, B1–B8, M1–M15, C1–C9/C11/C12, E1–E19, D1–D9, F1–F3/F5/F6, L2–L6, V1–V5, P1–P5, S2–S6, R1–R6) is placed somewhere in §9.1. Missing:

G26. **The answered questions G1, G2 and G3 (CLS-002) are superseded but not listed.** G1 (who assigns, by basis) and G2 ("registry needs open sources, runs and records") conflict with Assurance replacing basis, with registry examinations of `shared` evidence (AS-2) and with label-only rows (G10). L1, C10, S1, F4, G6 and G7 also need a "kept / amended" line. In particular, G6's "four listed reasons only" is extended by the upstream-void suspension and the 30-day rule.

G27. Some questions are mis-filed.
- S3 is effectively answered by the `security-exposed` profile (CWE classes listed), but is listed open.
- S4 is partly answered (the "MISRA-checked by <tool>" wording).
- D2 is partly answered (the provisional `X-<name>` code), and so is D7 ("generated from the fact file", in §10).
- G13, B3 and T4 conflict: G13 and B3 are listed as answered with numeric windows, while T4 keeps those windows open. List G13 and B3 as "changed, values pending T4".

## (3) Inconsistencies

I1. **Grades conflict with `CLASSIFICATION.md` §0 (CLS-004).** §0 says "Two labels are compared field by field. One field being higher says nothing about another." A grade derived jointly from evidence and assurance contradicts this literally, even though it is not a sum. §0 must be amended by the CLS that introduces grades, and the proposal's claim to "keep all of" CLS-004 corrected.

I2. **The crosswalk conflicts with §0 and the S1 answer.** The standards crosswalk (§4.9, S7) and the `safety-input` profile cut against §0 ("not an interpretation of regulation") and the S1 answer ("No mapping in the label or the sheet… lives outside the label"). If this repository writes and versions the crosswalk, the scheme is interpreting standards. Either the crosswalk is published by a third party or in a separate repository with its own disclaimer, or §0 is amended. As written, the claim of "consistent with CLS-004" does not hold.

I3. **Standing is "one axis", but its values co-occur.** A label can be `frozen` and `advisory` and `drifted` at once, and the proposal shows no precedence. Fix: standing is a *set* of flags with a display order (withdrawn > suspended > advisory > stale > drifted > frozen/active > unchecked).

I4. **Standing placement differs between examples.** "Shown in front of the label" holds for cnet-lwip (`advisory:<CVE> · [Replayed…]`). fixq (§1.3, §7.3), arena and tpool end with `· active`. Put standing first everywhere.

I5. **fixq's contact breaks CON-1.** fixq is labelled `pure`, but `fixq_fmt` formats into caller-owned `stringbuf` state. CON-1 makes that `handle` (the analogue of "a caller-supplied FILE* written to is handle"). The label shows the most outward value, so fixq should be `handle`, with `pure` per module in the sheet.

I6. **"Proved" contradicts Canon-C's own wording.** The scheme's "Proved" means E4 plus a replay, so Canon-C `core/` reads "Shown" today, while Canon-C's own documents say "Verified/Fully verified". CAL-1 says Canon-C's documents win on evidence, and readers will take "Canon-C core is not Proved" as a contradiction (X10). Either rename the grade, e.g. "Proved·replayed", or state in CAL-001 in one sentence that the grade is about third-party replay, not about the proofs.

I7. **X5 overclaims.** It says "Proved is reachable by a solo author through free replay", but free replay is for public repositories only. A private solo author cannot reach Proved without paying a replayer. Qualify the sentence.

I8. **Residual type "argued-false".** E-3 lists it, but a goal argued to be false is a defect (VERIFY-055/056 precedent), not a residual. It should force `advisory`, not sit in `r`.

I9. **The short form contradicts §1.4/§4.5.** The short form drops domain, yet §4.5 forbids cross-domain ranking. Badges without a domain invite exactly that. Add the domain code to the short form.

I10. **The COMP-7 bill of evidence takes "the intersection of scopes and configurations"**, while COMP-1 says a dependency at another pin is re-run and "that part's assurance becomes the dependent's own". Say which separation and signer that part then gets (the dependent's replayer), or AS-3's inherited-assurance display is ambiguous.

I11. **§1.2 vs §3.1.3, on `peer` examination.** `peer` examination "does not reach examined", but a peer *replay* reaches `replayed`. State the asymmetry explicitly and show it in the short form (see G4).

## (4) Concrete text fixes

1. **E-4.2:** replace "WP smoke tests are clean" with "WP smoke tests run on every proof unit; every failure is pinned by name, typed (unreachable / tool-model) and argued; an unpinned failure fails the run (as Canon-C since VERIFY-088: 234 pinned in 19 units, `docs/verification.md` 1036–1045)."
2. **§3.3.1, smoke-tests row:** "met; 234 pinned failures in 19 units".
3. **§7.1, residuals:** "r: own 2 (arena_alloc_zero, arena_alloc_aligned_zero zero-content ensures; VERIFY-017 byte-view, type memory-model); inherited 31 (memory.h). mm: Typed+Cast. MC/DC 59/66, MCDC-003."
4. **§6.2, P bullets:** add "C99 standard (C11+ changes `CANON_DEFAULT_ALIGN` via `_Alignof`)"; "no `__STDC_LIB_EXT1__` `memset_s` path for `mem_secure_zero`"; "note: Frama-C preprocesses as GCC at C11+, so branches not gated on `__FRAMAC__` take their C11/GCC arm (lines 674–680)". Reword the FORCE_FALLBACK bullet: "equivalent to the `__FRAMAC__` fallback selection; set explicitly by the coverage and CompCert jobs".
5. **§6.7:** "Bundle not produced on request → `suspended`; `withdrawn` after a period the registry publishes (new: proposed 30 days; T4)". Drop the "§5.2" attribution of the 30 days.
6. **§6.9:** "six 'Configurable' standards badges (DO-178C, ISO 26262, IEC 62304, EN 50128, IEC 61508 SIL2, ECSS-E-ST-40C; `README.md` lines 79–84), plus tool badges at lines 31–33, 56, 75".
7. **§1.2:** add "Evidence in grade criteria is the module's own evidence; the footing floor is printed with every grade and never omitted." Rename or annotate the grade as `Proved{s}`.
8. **§1.3, short form:** `<standing> · [<grade>{s}:<separation>·<visibility>] <name> <version> · <domain> · E<own>[P k/n] on E<footing> · soup:<lib>(<share>)? · {<n>t×<m>c} · tcb+N · sch1.0`.
9. **§3.1.4:** "Standing is a set of flags; display precedence withdrawn > suspended > advisory > stale > drifted > frozen > active > unchecked. Every computed transition is recorded, timestamped, in the append-only store."
10. **§3.1.4, `stale`:** define confirmation as "the owner or a replayer re-runs the bundle recipe at the same commit and signs".
11. **§6.7, advisory:** "addressed = fixed commit classified, OR signed not-affected statement for the classified configuration (`SECURITY.md` §2), OR documented mitigation in assumptions of use".
12. **§3.1.3 AS-x (new):** "Replay scope is the items that support the label's claimed values; informational items and items requiring proprietary or unavailable tools are listed `not replayable: <reason>` and do not block `replayed`."
13. **CAL-3 (new):** "Canon-C rows apply E1 by equivalence: the include and methodology checks are replaced by Canon-C's own layering and MISRA gates (named); CAL-001 creates and archives a content-addressed bundle per baseline."
14. **§3.1.2 FT-2:** add "for macro-body contracts proved only by a job that does not run on every change (Canon-C's -CC workflow, `verification.md` ~689–692), the fact file records the last proving commit; footing is E4 only if that commit equals the pin."
15. **§4 (new §4.10), same-extension delta:** outcome per axis between two versions; breaking changes (contact, thread contract, scope narrowed) listed first; delta replay re-runs only items whose inputs changed.
16. **§4.1 gate:** "differing standing flags are printed as the first comparison row; `equivalent` is not returned when standings differ."
17. **§4.6:** "If footing is empty, the reference row is `n/a`; no baseline comparison is shown."
18. **§3.1.3 AS-2:** extend the conflict-of-interest declaration (employer, payer, tool or vendor relationship, competing extension in the same domain) to every `external`/`assessor` statement, not only registry ones.
19. **§3.1.4, `suspended`:** "on a dispute only after a reviewer records a prima facie finding in the DSP".
20. **E-4.7:** "reviewed by a named human who is not the author of that contract or argument".
21. **§9.1:** add "Superseded: G1, G2, G3 (basis → assurance; registry need not require public evidence for label-only rows)". Move G13 and B3 to "changed, values in T4". Move S3, D2 and D7 to "partly answered".
22. **§2 / §4.9:** either move the crosswalk to a separate repository or publication with its own disclaimer (keeping S1), or state that CLS-005 amends `CLASSIFICATION.md` §0. Also amend §0's "compared field by field" sentence to admit computed grades.
23. **§7.3:** change fixq's contact to `handle` (`fixq_fmt` writes caller-owned stringbuf), with per-module `pure` for core and trig. Note that the "assurance =" baseline row holds only after Decision 10.
24. **§3.3.2, lifetime row:** add `s:key at most ("ensures \result != REGION_ID_STATIC"; no assigns clause, verification.md 5736); the proved level-4 path is the only non-race-free one`.
25. **§3.3.2, util row:** "per module (log, parse, file, time, random, stopwatch, str); parse.h needs fuzzing for E2; stopwatch carries MISRA-DEV-011".
26. **§6.4:** add a sixth binding, the repository identity or namespace, so that a fork at the same commit cannot carry the parent's name.
27. **`production` profile:** "≥2 compilers per target where two exist; otherwise the one available, named". Add "assumptions of use (SOUP block: requirements, prerequisites, known anomalies) present".
28. **E-3 `r` types:** remove "argued-false". A goal shown false is a defect: it raises an `advisory` and is never a residual.
29. **New statement type:** `replayed-in-use:<U>`, signed by the relying party, scoped to their configuration. It does not change the label.
30. **Short addendum for students:** a `sandbox` scheme suffix that registries and tools never display as a label.