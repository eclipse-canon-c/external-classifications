# A trust and classification model for Canon-C extensions

**Status:** synthesized proposal for the owner to decide on. Nothing has been written to either repository.
**Pins:** Canon-C `64cb151` (the checkout at `Canon-C`). The draft is `this repository` as of CLS-004.

**Sources.** Every Canon-C fact cites a file, and a line where I checked one. Facts cited only by a record ID (VERIFY-NNN, MISRA-DEV-NNN) come from the research briefs and are checkable in `docs/deviations.md`.

**This document starts from the current draft, not CLS-001.** CLS-004 already added several pieces:
- an entry status: `active`, `advisory`, `suspended`, `withdrawn`, `unmaintained` (`SECURITY.md` §2);
- DSP dispute records and four revocation reasons (`SECURITY.md` §4–5);
- "configuration is part of the subject" (`ARTIFACTS.md` §2);
- deviation counts in the label (`DEVIATIONS.md` §4);
- a draft JSON schema (`tools/label.schema.json`);
- answers to C10, S1, F4, G6 and G7.

The model below keeps all of that and builds on it.

---

## 1. Summary

### 1.1 The model in brief

1. **Trust is not one number, so the scheme never stores one.** A label is a set of facts about one extension commit, one configuration, one Canon-C commit and one scheme version. The facts are of three kinds:
   - **Facets** describe what the code *is*: domain, contact, thread contract, platform tier, scope, route, share of foreign code, resources, licence, AI share, API stability. Facets are used to filter. They are never ranked.
   - **Trust components** are ordered. There are four:
     - **Evidence**: what was shown about the extension's own code, per module, E0–E4 as `TESTING.md` defines them.
     - **Footing**: what the extension stands on, and how well that is shown *for the way it is used*. It is computed per Canon-C function × instantiation × machine model × configuration.
     - **Assurance**: what a non-author has to take on faith. The ladder is `claimed < shown < replayed < examined`, plus a separation qualifier and a visibility qualifier.
     - **Standing**: whether the label still holds today. Standing is a **gate**, not something ranked.
   - **Derived results** are computed on read and never stored: the trust grade, profile results, comparisons, and the per-axis row against the Canon-C baseline.
2. **The "tiers of trust" are six computed trust grades.** They form a *lattice*, not a chain. Proof and independent examination are incomparable branches, because different buyers want different ones. No person assigns a grade: the shared tool computes it from signed statements.
3. **Comparison works by dominance on the trust components, after a comparability gate and on common scope.** The result is one of five outcomes, never a score. The baseline comparison is per axis (`=`, `<`, `>`) against the *meet* of the Canon-C rows the extension actually uses, plus a list of what it adds to the trusted base.
4. **Canon-C is placed on the same scale by the same rules, in a calibration record `CAL-001`.**
   - Its `core/` units become the reference rows.
   - `util/log` lands at E2.
   - `lifetime.h` is placed one function at a time.
   - No Canon-C row reaches the examined branch, because its judgement calls are reviewed by its own maintainers.
   - Extensions may exceed Canon-C units on some axes, and the scheme says so.
5. **"Is it good enough for me?" is answered by profiles.** A profile is a named, versioned conjunction of minimum values, and it answers pass, or fail with the failed requirements named. There are five official profiles, and companies can write their own without forking the scheme.

### 1.2 The trust grades

The word is "grade", not "tier", because "tier" already means platform tier T0–T2. The names describe what *happened*; none of them describes quality. No grade is shown while standing is `suspended` or `withdrawn`.

| grade | criteria (all must hold for the module; the headline is the floor over public modules) | what it means | what it does **not** mean |
|---|---|---|---|
| **Listed** | A valid label: every field, the extension commit, the configuration, the scheme version and the date; a sheet exists | It exists and says what it is | That anything was checked |
| **Shown** | Evidence ≥ E1. Assurance ≥ `shown`: an evidence bundle exists and has been made available to at least one party outside the author's team | You, or someone acting for you, can check it yourself | That anyone has checked it |
| **Replayed** | Evidence ≥ E2. Assurance ≥ `replayed`: a named non-author re-ran every automated item in the bundle from source at the labelled commit and signed a replay statement | Someone other than the author got the same results | That the judgement calls (scope, contract adequacy, residual arguments) are right |
| **Examined** | Evidence ≥ E3. Assurance = `examined`: replayed, plus a named examiner from a different legal entity (`external` or `assessor`) reviewed every judgement item and signed | An independent person checked the judgement calls | That the code is proved, or fit for any use |
| **Proved** | Evidence E4 with every E4 entry condition (§3.1.1). Footing E4 on every path the proof reaches. Assurance ≥ `replayed` | A machine-checked proof that someone else replayed, under a named trusted base | That the contracts say what you need (that is Examined), that it is secure, or anything about concurrency |
| **Proved·Examined** | Proved and Examined | Both | Certification of any kind |

```
            Proved·Examined
             /           \
       Examined         Proved        (incomparable)
             \           /
              Replayed
                 |
               Shown
                 |
               Listed
```

The headline is the **floor** over modules reachable from the public API, followed by a subset marker. For example, `Replayed [Proved 2/3]` means the floor is Replayed and 2 of 3 modules are Proved. A subset marker never appears without the floor.

### 1.3 What the label looks like

Short form. This is the minimum allowed anywhere: badges, tables, README files, slides, SBOMs, AI output.

```
[Replayed·public] fixq 1.4.0 · E3[P 2/3] on E2 · tcb+1 · sch1.0 · active
```

Long form, as it appears in the sheet and in JSON:

```
[Replayed·public] fixq 1.4.0 (a1b2c3d) — CMP.NUM · E3[P 2/3]{m:x86_64,arm32; cfg:P; s:full/key} on E2 (fmt@arm32)
 · pure · thr:keeps · T0+c99 · scope{x86-64,cortex-m4 × gcc,clang} · tcb+{axiom 1} · Canon-C@64cb151
 · replayed:external by registry · sch1.0 · 2026-11-30 · active
```

### 1.4 Three things the scheme never does

- It never produces a score, a total, a ranking or a league table.
- It never names a standard or an integrity level in a label. This is already `CLASSIFICATION.md` §0.
- It never grades a foreign library.

---

## 2. What people want, and which part of the model answers it

The 16 trust questions come from the stakeholder research (individuals, OSS, startups, in-house, tier-1/OEM, avionics, medical, rail, industrial, space, security/CRA, distros, legal, insurers, assessors, auditors, tool vendors, AI agents, funders, Canon-C, upstreams).

| # | trust question | asked hardest by | answered by |
|---|---|---|---|
| TQ1 | What is it? | everyone | Facets: domain, route, scope (§5) |
| TQ2 | What was checked, how deeply, per part? | assessors, researchers, integrators | Evidence per module with E4 qualifiers; technique table with denominators; subset marker (§3.1.1) |
| TQ3 | Under which envelope does it hold? | integrators, distros, safety | Configuration is part of the subject (`ARTIFACTS.md` §2), `cfg:P` or `cfg:Δ`; scope words *runs / builds / proved* (`docs/status.md` "The words used", lines 14–26) |
| TQ4 | How much of what it stands on is proved? | integrators, researchers, OEMs | **Footing**, computed as used (§3.1.2); baseline row (§4.6) |
| TQ5 | Who vouches, how independent, how competent? | OEMs, rail, assessors, legal | Assurance ladder + separation (`peer/external/assessor`) + signatures (§3.1.3) |
| TQ6 | Can I or my assessor see and reproduce it? | assessors, auditors, distros | Visibility (`private/shared/public`); `replayed` |
| TQ7 | Is it still true? | security, CRA, distros, auditors | Standing (§3.1.4); relevant drift computed from the fact file; `frozen` |
| TQ8 | What is known to be wrong or uncovered? | medical (IEC 62304 SOUP), assessors | A known-anomalies list in the sheet (pinned failures, typed residuals, open advisories, foreign CVEs at the pin); TCB rows "not covered" |
| TQ9 | Is the producer honest over time? | assessors, OEMs | Append-only history of signed statements; prediction records (M-8) shown in the technique table |
| TQ10 | Can I legally use and ship it? | legal, distros | Facets: licence (SPDX), AI share; naming rule (§6.9) |
| TQ11 | Will it last? | CRA, space, distros | API-stability facet; `frozen` with a support-end date; `unmaintained` |
| TQ12 | What does it do to the rest of my system? | integrators, automotive | Contact (per module, per configuration), thread contract, handler use, resources; composition errors in the bill of evidence (§6.3) |
| TQ13 | Is this artefact the one labelled? | security, distros, auditors | Signed statements over (extension commit, configuration, Canon-C commit, scheme, bundle hash); `ARTIFACTS.md` §3 conditions |
| TQ14 | How does it compare with X, and with Canon-C? | integrators, OEMs, AI agents, funders | Dominance procedure (§4); baseline row (§4.6) |
| TQ15 | What is it worth in my regime? | all safety industries | The `safety-input` profile and a separately versioned, informative crosswalk; never credit (§4.9) |
| TQ16 | Who answers if it is wrong, and how is it corrected? | legal, auditors, competitors | A named answerable party in every statement; standing transitions; DSP records (`SECURITY.md` §4); one sanction table (§6.7) |

**How the stakeholder tensions are resolved:**

| tension | resolution |
|---|---|
| X1 confidentiality vs reproducibility | Visibility and separation are separate qualifiers. A closed vendor can reach `Examined·shared` through a named assessor's signed replay and examination, without publishing source. |
| X2 one score vs full vector | A coarse computed grade, which never compensates for a weak axis, plus the full vector underneath. "Enough for me" comes from profiles. |
| X3 comparability vs openness of tools | One meaning of E4 (Canon-C's toolchain). Replacement tools are classed by impact (§6.8), and the baseline tool's result is required alongside a TI-1 replacement. |
| X4 low entry bar vs registry as a signal | Listed and Shown cost nothing. Free registry replay for public repositories. The low grades are worded as "early", not "bad". |
| X5 strong independence vs cost | Independence lives only on the examined branch. Proved is reachable by a solo author through free replay. |
| X6 standards mapping vs claim risk | Profiles and a separate crosswalk; never in the label (CLS-004). |
| X7 freshness vs freeze | `frozen` standing with an owner, a support-end date and a retained bundle, which still receives advisories. |
| X8 unmodified core vs patching | A patched Canon-C is a different subject. Patched functions drop to their tested class in Footing. |
| X9 short label vs per-module truth | Floor plus subset marker in the short form; a module map in the sheet. |
| X10 Canon-C neutrality vs anchor | Canon-C rows are classified like any other and shown not to be uniform. First-party extensions are marked `first-party` and examined only by non-core reviewers. |
| X11 open scheme text vs control of meaning | Values are never redefined. A conforming label cites the canonical repository and scheme version. Forks must carry their own name. |
| X12 record discipline vs cost | Records are not required for Listed or Shown. Prediction records are required only for the `core-parity` profile and shown in the technique table otherwise. |
| X13 AI volume vs reviewer capacity | Grades are computed and replay is mechanical. Human time is spent only on Examined. AI-written contracts and arguments count only after review by a named human. |

**"Commercial vs non-commercial" is not an axis.** The owner asked about this directly. Every difference that matters between commercial and open work is captured by two qualifiers:
- **visibility**: who can see the evidence;
- **separation**: who checked it.

A commercial `Examined·shared` label and an open `Proved·public` label are incomparable, and the scheme says so instead of choosing between them.

---

## 3. The trust components and the grades

### 3.1 The four trust components

#### 3.1.1 Evidence: what was shown about the extension's own code

The E0–E4 meanings stay as in `TESTING.md`, and stay cumulative. The changes:

- **E-1. Per module.** A module is a header, or a header group with its own public API. The label shows the floor over modules reachable from the public API, plus a subset marker `[P k/n]` for modules at E4. `[2 dev]`, the Required-deviation count from `DEVIATIONS.md` §4, stays beside the floor. This replaces `TESTING.md` "Partial evidence" and answers E7.
- **E-2. Proofs below the E3 package are visible.** A module that is WP-proved but lacks MISRA or MC/DC stays at E2 and shows `E2+P`. Such a module is **not** Proved: E4 is cumulative. The proof still appears in the technique table and in the `proved` profile evaluation. This is the accepted cost of a cumulative headline.
- **E-3. E4 qualifiers are mandatory:** `{m, c, mm, i, cb, r, s}`. They mirror Canon-C's own scoping in `docs/verification.md`: "Generic code: the instantiations proved" (lines 713–730), "Machine models" (line 733), "What the preprocessor gives Frama-C" (line 622).
  - `m`: the machine models proved.
  - `c`: the configuration, as `P`, `P+<named flags>`, or `Δ` with the delta listed (§6.2).
  - `mm`: the WP memory model of each proof unit. It matters because the same goal can be proved in one unit and not in another. bits.h's twelve goals are proved in Coq for bits.h, but "the twelve's copies in other units stay among the 692: `frama-c-bitset` and `frama-c-hashmap` pin them under WP's Typed+Cast model, which these proofs do not cover" (`docs/verification.md` lines 67–74).
  - `i`: the instantiations proved, for generic code.
  - `cb`: `closed` (every callback is inside a `calls` set) or `open`.
  - `r`: residuals, as **distinct names**, own/inherited, typed. They are never goal instances. Canon-C's totals "count goal-instances, not distinct obligations" (`docs/verification.md` line 15). The types are: timeout, memory-model limitation, foreign boundary, axiom, weakened specification, argued-false.
  - `s`: specification depth, `rte`, `key` (named properties listed) or `full`, following SPARK Silver/Gold/Platinum.

  Outside its qualifiers, a module holds at the class its other evidence supports there.
- **E-4. E4 entry conditions.** All are mechanical, so that Canon-C can be checked against them (§3.3.1):
  1. Canon-C's prover toolchain at the extension's pin. That includes Coq, used as Canon-C uses it: "Coq proves bits.h's twelve residual goals" (`docs/verification.md` lines 67–74). The draft's word "automatically" in `TESTING.md` E4 is removed.
  2. WP smoke tests are clean. Canon-C runs them on each push since VERIFY-088 (`docs/verification.md` "WP's smoke tests, on each push", line ~1036).
  3. Every residual is named and typed. Inherited residuals are cited by namespaced ID (`canon:VERIFY-009`), with a statement of why the origin argument still holds at the new call sites. Attribution is mechanical: an unproved goal that matches no origin name is **own**. VERIFY-023 found misattributed residuals in Canon-C itself.
  4. Every `axiom`, `admit`, and specification of a body-less (foreign) function is listed in the trusted base (§6.1).
  5. Footing is E4 on every Canon-C path the proof reaches (§3.1.2).
  6. Assume-guarantee only on listed edges (§6.3, COMP-3). A proof resting on Canon-C functions with open residuals is "valid under hypotheses" (Frama-C's term) and lists them.
  7. A model-written contract or argument is disclosed, and counts only after a named human has reviewed it.

  **Contract adequacy is deliberately not an E4 entry condition.** That covers the trace to requirements and review by a non-author. It is an *examination* item (§3.1.3), so a solo author can reach Proved and the anchor is not held to a condition Canon-C has not shown it meets.
- **E-5. One meaning of E4.** Proofs in other tools (CBMC, VeriFast, Isabelle, Eva alone, TLA+ models) go in the technique table and never raise the class. Admitting another prover later means adding a **new value** in a scheme minor version. "E4" is never reused for it (new question E20).
- **E-6. Technique table.** This replaces the prose "beyond its class". It has one row per technique: figure with denominator, targets, date. Examples: `MC/DC 412/474 (62 dispositioned)`, `goals 3537/3570`, `fuzz 72 CPU-h, corpus sha…`, `TSan 3 targets`, `prediction records: predicted-and-scored`. Figures are never combined.

#### 3.1.2 Footing: what it stands on, computed as used

Footing replaces `core reliance` (`CLASSIFICATION.md` §1.5). The draft computes reliance from *headers reached*. That claims more than Canon-C's record supports:
- generic code is proved only at its drivers' instantiations;
- "a hash or equality function of the caller's own is outside the proof" (`docs/verification.md` lines 713–730);
- only the ten `core/` units are proved at nine more machine models, while `semantics/` and `data/` are proved at x86_64 (`docs/verification.md` "Machine models", line 733; `docs/status.md` table, lines 32–37);
- shipped GCC/Clang builds run checked.h's and bits.h's builtins, "not the proved paths" (`docs/verification.md` line 859).

| rule | text |
|---|---|
| **FT-1** | Footing is the **lowest evidence class of code the extension executes but did not write**: Canon-C and dependency extensions. It is computed per (function or instantiation × target model × configuration) and written on the E-scale. |
| **FT-2** | A Canon-C function counts at **E4** for a path only if it is **proved as used**: the instantiation types are among those proved; the target is among its proved models; the configuration is P or P-aligned (§6.2); callbacks are inside its `calls` set; and its goals are proved **in the unit and memory model the fact file records for that use**. Otherwise the path counts at the function's next real class (E2 or E3, from Canon-C's tests and analysis). There is **no "proved-elsewhere" rung**: code outside the proof is credited only with the evidence it has. |
| **FT-3** | **Re-proved.** The single way back to E4 outside Canon-C's qualifiers is for the extension to prove the instantiation itself, in its own E4 run, with Canon-C's toolchain at its own pin. Examples: a `deque` driver at the extension's struct; `DEFINE_OWNED` expanded and proved. Shown as `E4(re-proved)` in the module map. |
| **FT-4** | **Zero-code is neutral.** A header reached only for types, declarations, or annotations that expand to nothing does not lower Footing: `types.h`, and `ownership.h`'s `owned()`/`borrowed()`. A macro that generates functions counts as the code it generates, wherever it is instantiated. This replaces C1's exception with a principle, and removes the conflict with the README's reading. |
| **FT-5** | **`reviewed` is a note, not a rung.** `queue.h` and `data/convenience/` count at the class their tests and analysis support. The sheet notes "reviewed (light)". |
| **FT-6** | **Foreign code is off the scale.** A wrapped library appears as `soup:<lib>@<ver> (<share>)`. The share is measured as foreign lines compiled into the subject over total lines compiled, plus the number of foreign functions called. Foreign code is never above or below any E-class; it is in the trusted base (`TCB.SOUP`). Its own evidence goes in an attributed **foreign-evidence** row (`<claim> — <issuer> — <scope>`) that never raises anything. |
| **FT-7** | **Computed by one shared, versioned tool, from a generated Canon-C fact file, at the extension's own Canon-C pin.** Never at this repository's baseline. The draft's §3 "Baseline moves" would credit proofs the pinned Canon-C does not contain. The baseline is used only for Standing (`drifted`). |
| **FT-8** | **A locally patched Canon-C** (declared, as distros and in-house teams do) is a different subject. Patched functions count at their tested class in Footing. |

The label shows `E<own floor> on E<footing floor>`. The *effective* evidence of a path is the minimum of the two. SOUP does not enter the minimum, but `soup:` and its share are always shown.

#### 3.1.3 Assurance: what a non-author must take on faith

Assurance replaces `basis`. The draft's `basis` packs independence, visibility and depth of check into three values. It puts Canon-C (checked by its maintainers, with public and reproducible evidence) at the bottom. It merges a colleague with an assessor (G11, C12). And `CLASSIFICATION.md` §1.7 ("not lower … in any field") contradicts §4 ("no stronger than").

**Ladder.** It is ordered by what someone other than the author must take on faith.

| value | criterion | who signs |
|---|---|---|
| `claimed` | A sheet exists. No evidence bundle has been made available to anyone outside the author's team. | author |
| `shown` | A content-addressed evidence bundle exists at the labelled commit and configuration, and has been made available to at least one party outside the author's team. | author |
| `replayed` | A named non-author re-executed **every automated item** in the bundle from source with the scheme's replay recipe, got the pinned results, and signed a replay statement that includes the replay log hash. | the replayer |
| `examined` | `replayed`, plus a named examiner reviewed every **judgement item** and signed. The examiner is from a different legal entity (`external`), or is an `assessor` acting under a competence regime named in the sheet, which the label never names. Judgement items are: claimed scope; contract adequacy (each public contract traced to a stated requirement); residual and deviation arguments; assumptions of use; the trusted-base list; the domain. | the examiner |

**Separation qualifier** on every non-author statement:
- `peer`: same legal entity, different reporting line. It may be "withheld" publicly.
- `external`: a different legal entity, named by organisation.
- `assessor`: external and accredited, named.

A `peer` examination is recorded in the sheet but does not reach `examined`.

**Visibility qualifier.** It is always shown, ordered by third-party re-checkability:
- `private`: holder and its checkers;
- `shared`: relying parties under agreement;
- `public`: anyone, archived.

**Rules:**
- **AS-1. Signed or invalid.** Every non-author statement (replay, examination) is signed by the party over (extension commit, configuration, Canon-C commit, scheme version, bundle hash), using the fixed wording "observed at <commit>, <depth>". Without the signature, the label reads `claimed`. The mechanism is new question T2.
- **AS-2. The registry is one replayer and examiner among many.** It is not a level. `replayed:external by registry` is just another statement. At Examined, the registry needs two examiners, at least one from a different organisation than the author, with conflicts of interest declared (G14).
- **AS-3. Inherited assurance is shown, never silently lowered.** For example: `inherits shown·public from tpool 2.0.0`. This is the Debian-`contrib` style of marker.
- **AS-4. Ordering.** Assurance is ordered for **reliance by a third party without re-checking**. It says nothing about the code. The scheme text states both halves, which removes the §1.7/§4 contradiction. Comparison is component-wise on ladder, separation and visibility.
- **AS-5. Age never changes the displayed value.** A replay older than the standing window turns standing to `stale` (§3.1.4). The statement itself stays as issued.

#### 3.1.4 Standing: does it still hold?

This extends `SECURITY.md` §2. It is **one** axis: there is no separate lifecycle axis. It is shown **in front of** the label wherever a label is shown.

| standing | meaning | entered by | grade shown? |
|---|---|---|---|
| `active` | within the window; no relevant drift; no open advisory | computed | yes |
| `frozen` | the owner holds the pin deliberately. Requires a named maintenance owner, a support-end date, and a retained, replayable bundle. Advisories still apply. Never staled for age before the support end. | owner declaration | yes, "frozen until <date>" |
| `drifted` | Canon-C records between the extension's pin and the baseline touch a function in its Footing set (computed from the fact file) | computed | yes, with a notice |
| `stale` | not frozen, and no replay or confirmation for 12 months, or drift unaddressed for 2 baseline records | computed | yes, greyed, "stale" first |
| `advisory:<ADV/CVE>` | known defect or vulnerability in the extension, a pinned foreign library, or a reached Canon-C function. **The E-class is unchanged.** | registry/keeper; automatic for SBOM matches | yes, warning first |
| `suspended:<ID>` | do not rely on it pending a re-check: bundle not produced on request; a dispute; an upstream soundness void (§6.7) | record | no |
| `withdrawn:<ID>` | the label's own statement is false (§6.7, the single sanction) | record | no; entry stays visible |
| `unmaintained` | 24 months without commit or answer | computed / owner | yes, greyed |
| `unchecked` | a non-registry label shown without a standing check (display state) | computed | yes, "unchecked" first |

**ST-1. Standing is a gate, never a dominance axis.** There is no order between, say, `frozen` and `drifted`.

### 3.2 Who may assign what

| item | assigned by | how |
|---|---|---|
| Facets (contact, platform tier, scope, SOUP share, includes, prefix) | the shared tool where measurable; the author declares the rest | **Measured beats prose.** `util/log/log.h` says "No global state" (line 90) but writes `stdout`/`stderr` (lines 216, 231). |
| Evidence per module, technique table | tool output in the bundle | prose counts for nothing (`CLASSIFICATION.md` §2) |
| Footing, `TCB.CORE` rows, inherited residuals | the shared tool, from the fact file at the extension's pin | never by hand |
| Assurance statements | each signer, for their own statement | AS-1 |
| Grade, profile results, comparisons, baseline row | the shared tool, on read | never stored, never assigned |
| Standing | computed; advisories by the registry or keeper; suspension and withdrawal by record | §6.7 |
| CAL rows | this repository, at each baseline move | generated from Canon-C's documents, then reviewed |
| Official profiles | CLS/PRF records | user profiles by anyone |
| Disputes | `DSP-NNN` (`SECURITY.md` §4) | the registry rules only on statements it signed |

### 3.3 Canon-C on the same scale: `CAL-001`

**CAL-1.** At every baseline move, this repository classifies each Canon-C module by these rules and publishes the fact file. Canon-C is not modified. The **evidence and footing values** must match Canon-C's own documents. Where they differ, Canon-C's documents are right and the scheme is fixed. The **assurance values** are this repository's own facts.

**CAL-2.** Every row cites the record or CI job that supports it. Nothing is guessed.

#### 3.3.1 Anchor check: does Canon-C meet the scheme's own conditions?

| condition | Canon-C fact | result |
|---|---|---|
| prover toolchain at the pin, Coq allowed | `docs/verification.md` "The tools, and what is trusted" (line 477); Coq for bits.h (lines 67–74) | met |
| smoke tests clean | VERIFY-088; `docs/verification.md` line ~1036 | met, as of the record |
| residuals named | `docs/deviations.md` (VERIFY-NNN) | met. Distinct own/inherited counts per unit are to be **read by CAL-001**, not the goal-instance difference |
| TCB listed | "Trusted, not proved" list in `docs/verification.md` (from line 477) | met |
| proved configuration stated | `docs/verification.md` "The proved configuration" (line 466), lines 622–645, 704–710 | met. P is generated from it (§6.2) |
| assurance ≥ `replayed` for Proved | Canon-C is checked by its own maintainers | **not met until the registry replays the baseline.** Until then core rows read `Shown·public` with `E4` modules, not Proved |
| examination (contract adequacy, non-author) | not established by Canon-C's documents (`AI-USAGE.md` line ~20 describes the author's own review of AI output) | **not met.** No Canon-C row is Examined. This is stated openly |
| prediction records | `docs/decision-families.md`; pre-registered records | met; used by the `core-parity` profile |

#### 3.3.2 Expected reference rows (shape; values fixed by CAL-001)

"Grade after replay" assumes the registry replays the baseline (Decision 10).

| Canon-C module | evidence (scope) | footing | contact / thread | grade after replay | sources |
|---|---|---|---|---|---|
| `core/primitives/compare.h` | E4{m: x86_64 + 9; cfg P; r 0} | E4 | pure / keeps | Proved | "Fully verified" (`docs/verification.md` lines ~1092, ~1434); VERIFY-060 |
| other `core/` units (`checked`, `bits`, `ptr`, `slice`, `memory`, `arena`, `pool`, `region`) | E4{m: x86_64 + 9 models; cfg P; r named per unit}. bits.h's twelve goals closed in Coq. Outside P (GCC/Clang builtins), the tested class | E4 | per module (arena: `handle`, §5.2) | Proved | `docs/verification.md` lines 67–78, 733, 859; VERIFY-001, -008, -009, -060, -061 |
| `semantics/`, `data/` units | E4{m: x86_64 only; i: driver types; cb: driver callbacks only}; E2 elsewhere | E4 on `core/` paths | per module | Proved within scope, `[P]` subset | `docs/verification.md` lines 713–730; `docs/status.md` table |
| `core/primitives/lifetime.h` | **per function.** `canon_lifetime_next_id_` is E4 under `CANON_LIFETIME_DEBUG` + `CANON_LIFETIME_NO_ATOMICS`: 4 obligations, "an instrument-integrity entry, not a module arc, and it must not be read as one". Every other function is at its tested class. | — | — | no module-level Proved | `docs/deviations.md` VERIFY-021 (lines ~5065–5080) |
| `contract.h` | proof context. The shipped default handler body is not the proved one; a caller's handler must not return, and nothing enforces it | — | global (the handler) | n/a; a `TCB.HANDLER` row for every user | `docs/verification.md` lines 640–645 |
| `data/queue.h`, `data/convenience/` | E2 or E3 from tests, fuzzing, sanitizers, Valgrind; note "reviewed (light)" | — | — | Replayed | `BASELINE.md` §3; VERIFY-051, VERIFY-053 |
| `util/*` | **E2**: tests run; MISRA-checked with recorded deviations; not in MC/DC, because the coverage job is "MC/DC of the proved paths" (`docs/verification.md` line 850) | per module | per module | Replayed | `docs/verification.md` line 850; `docs/thread-safety.md` line 261 ("not verified, and not audited for thread safety") |
| `algo/*` | E2. E3 possible for Shape A modules whose bodies "already appear in the MC/DC table" if every miss is dispositioned. Shape B (`fold`) is absent from the MC/DC table | per module | per module | Replayed | `docs/vmacros.md` lines ~108–110, ~760 |
| `integrations/autosar/` | E1/E2 against stand-ins | — | — | Shown/Replayed | `docs/autosar-classic.md` |

**What this shows readers.** The "verified core" spans E2 to E4. Its E4 rows differ by model, instantiation and callback scope. The Canon-C name lifts no module above what that module's own evidence supports.

---

## 4. Comparison

### 4.1 Gate

A and B are compared for a use U only if all of the following hold. Otherwise the outcome is **not comparable**, and no trust comparison is shown.

- same domain code, or both in U's accepted set;
- platform-tier requirements satisfiable on U's platform;
- contact and thread contract within U's ceilings;
- licence acceptable to U;
- **same scheme major version** (§6.5);
- standing shows a grade for both;
- same Canon-C commit, **or no relevant drift** between the two pins, computed from the fact file.

### 4.2 Common scope

Every scope-dependent value (evidence per module, footing, technique figures, models) is restricted to the overlap of A's scope, B's scope and U's targets and configurations. Evidence on targets U does not use does not count.

### 4.3 Dominance

A ⪰ B when A ≥ B on every trust axis U selects (all of them by default), on the common scope:

1. evidence per module used by U;
2. footing;
3. specification depth `s`;
4. technique bands. These are coarse: MC/DC 0 / <80% / 80–<100% with every miss dispositioned / 100%; fuzzing 0 / <24 / 24–<168 / ≥168 CPU-hours; prediction records none / records / predicted-and-scored;
5. residuals: distinct names, fewer is better, compared within the same residual type only;
6. Required deviation count: fewer is better;
7. **TCB delta, by pure set inclusion**: A's ⊆ B's. There is no "argued at least as strongly" clause; comparison is fully mechanical;
8. assurance ladder, separation and visibility, component-wise.

Strict dominance needs at least one strictly better axis. Standing is not an axis (ST-1).

### 4.4 Outcome

Exactly one of:
- `A dominates B`
- `B dominates A`
- `equivalent`
- `incomparable`, listing the axes where each one leads
- `not comparable`, naming the gate condition that failed

### 4.5 What may and may not be said

**Allowed**, per axis, with scope, pins and scheme version:
- "On {cortex-m4, gcc}, at Canon-C 64cb151 under sch1, A's footing is E4 and B's is E2."
- "A dominates B for profile X."
- "A and B are incomparable: A leads on proof depth, B on separation."

**Not allowed** in anything attributed to the scheme:
- "more trustworthy" without the full dominance result;
- higher grade, or higher E, as better *in general* or across domains;
- "registry-listed" as quality;
- popularity;
- "nearer to Canon-C" across domains;
- "Canon-C grade", "Canon-C equivalent", "Canon-C verified" or any similar phrase;
- any total, weighted sum, average, star rating or radar chart.

Every badge and comparison view carries the line: *"Grades form a lattice; an equal or higher grade does not mean better across domains or uses."*

### 4.6 Against the baseline

- The **reference row** of an extension is the **meet** (minimum) of the CAL rows of the Canon-C functions and instantiations it actually uses, from the footing tool. It is not the best row in Canon-C.
- For each trust axis, the view marks `=`, `<` (with magnitude, e.g. "models 2 of 10"), `>`, or `n/a`.
- `>` is legitimate. Examples: `full` depth where Canon-C states `key`; an Examined statement; more models than a `data/` unit.
- Under the row comes the **TCB delta**: everything trusted beyond Canon-C's "Trusted, not proved" list.
- There is never a scalar "distance".
- Any reference value that depends on Canon-C's techniques is read from the **fact file at the extension's pin**, so that its meaning does not drift as Canon-C adds jobs. Examples: "models of the reference row", "the techniques Canon-C runs on those units".

### 4.7 Presentation

- A table: one row per axis. Figures are shown with denominators and dates.
- A dominance symbol per row. No totals row and no charts.
- Standing and "as of" dates in the header. A warning when the two dates are more than 12 months apart.
- TCB deltas side by side as the last rows.
- Default registry sort is by name or recency. There is no "top extensions" page and no "critical and under-evidenced" ranking view. The registry is machine-readable, so funders compute such views themselves, under their own name.

### 4.8 Labels under different scheme versions

- Different major version: not comparable.
- Every major version ships a **migration note** mapping each old value to a new one, or marking it "no mapping". Values marked "unchanged" compare across the major version; all others do not.

### 4.9 Profiles

A profile is a CLS/PRF record of minimum values over the trust components, standing and facet filters. Facets enter only as fit conditions.
- The result is pass, or fail with the failed requirements listed. Never a percentage.
- Every profile carries the line: *"Meeting a profile is not a claim under any standard."*
- User profiles use the same syntax. A cargo-vet-style `implies` lets `acme-asil-b` extend `safety-input` without forking.
- Profiles check that **U's** scope is covered, not just the label's own scope.

The thresholds below are **provisional** until PRF records ratify them (new question T6).

| profile | requirements |
|---|---|
| `production` | Grade ≥ Replayed; E2 on ≥ 2 compilers on every target in U as *runs*; standing ∈ {active, frozen}; API ≥ `versioned`; security contact; machine-readable foreign versions (`SECURITY.md` §3); pinned tests ≤ 5% (V2); each parser fuzzed ≥ 1 CPU-hour per entry point, corpus in the bundle |
| `security-exposed` | `production` + fuzzing ≥ 72 CPU-hours per entry point with coverage reported; CWE classes listed (Canon-C maps its checks in `docs/cert-cwe.md`); constant-time method named for `CMP.CRYPT`, or "not checked"; signed provenance; SBOM |
| `safety-input` (not credit) | Grade ≥ Examined; E3 floor; MISRA as "MISRA-checked by <tool>, <rules covered>", with every finding fixed or argued (never "compliant"; Canon-C's own wording is "Not MISRA compliance", `docs/misra-campaign.md` line 215); MC/DC 100% or every miss dispositioned; visibility ≥ `shared`; scope ⊇ the product configuration; resources stated with stack bounded; timing ≥ bounded-documented; assumptions-of-use section; known-anomalies list; TCB with COMP and CONC filled; tool impact classes; bundle retention ≥ a stated product lifetime |
| `proved` | Proved on the modules U uses; `s ≥ key` where the domain page names properties; residuals typed; no SOUP on proved paths except through listed axioms |
| `core-parity` | `proved` + `s = full` + footing E4 at every claimed model + models ⊇ the reference row's (from the fact file at the pin) + the techniques Canon-C runs on the reference units at that pin + cfg P + TCB delta empty except numbered axioms + predicted-and-scored records + `public` visibility. **It may be shown only with its full qualifier set, never as "Canon-C equivalent".** |

**Standards crosswalk.** Informative, versioned separately, never referenced by any label or profile name. It maps *evidence items* (not grades) to the kinds of objective they *may* contribute to "subject to the assessor's acceptance". Examples: DO-178C Annex A and DO-333; ISO 26262-6 tables and Part 8 qualification inputs; IEC 61508-3 Route 3S; IEC 62304 SOUP; EN 50128 tool classes; ECSS reuse file. It also lists what each regime requires in addition. This is consistent with CLS-004's answer to S1: "any mapping … lives outside the label, with its own disclaimer".

---

## 5. Descriptive facets, and what happens to each draft field

### 5.1 The draft's seven fields

| draft field | decision | reason |
|---|---|---|
| **domain** (CMP/EXE/ENV/INT/PLT codes) | **Kept** as a facet. Codes are permanent and never renamed or reused. A provisional `X-<name>` is valid in a label (D2). | Decides substitutability; must never rank (CMP is not "safer" than ENV) |
| **evidence** E0–E4 | **Kept**, same meanings. Now per module, with floor + `[P k/n]`, `+P`, E4 qualifiers, entry conditions, `[n dev]` | The lower bound "at least this package" is useful. Per-module and qualifier changes stop E4 being quoted out of scope |
| **contact** (pure/handle/callback/global) | **Kept** as a facet, with **definitions fixed** (§5.2): `none` added; per module and per configuration; measured by tool | The three designs disagreed on arena.h, so the definition was not decision-complete |
| **tier** (T0..T2 + named reqs) | **Kept** as a facet. Named requirements gain `c99`/`c11` (M4). Renamed in prose to "platform tier" | T0 means portable, not trusted |
| **core reliance** (verified-only/reviewed/mixed) | **Replaced** by **Footing** (§3.1.2) | Header reach claims proofs Canon-C does not have |
| **Canon-C pin** | **Kept**, plus four more pins (§6.4). The label also carries the extension version and the configuration | A label that does not name its extension commit labels nothing (pre-mortem failure 1) |
| **basis** (self/independent/registry) | **Replaced** by **Assurance**: ladder + separation + visibility, signed (§3.1.3) | Three axes in three values; mis-ranks Canon-C; self-contradictory |

### 5.2 Contact, made decision-complete (rule CON-1)

| value | definition | tie-breakers |
|---|---|---|
| `none` | no code that runs in the product (PLT tools) | |
| `pure` | each call reads and writes only memory passed to that call. No object is designed to carry the API's state from one call to the next | `fixq_add(a, b)`, `mem_copy(dst, src, n)` |
| `handle` | keeps state between calls in an object the caller owns: init/use/reset/release over a caller-owned struct, whether or not it owns heap. The draft's "and releases" is dropped | **Arena, Pool, Region, Vec are `handle`** (state kept in `Arena`, `core/arena.h`). A caller-supplied `FILE*` written to is `handle` |
| `callback` | calls the caller's code, or runs it on its own schedule | a comparator passed per call is `callback` |
| `global` | uses or creates process-wide state: statics, `extern` variables, `errno`, locale, process streams `stdout`/`stderr`, per-translation-unit counters, setting `canon_contract_handler`, foreign-library global state | `util/log`'s `log_fmt`/`log_msg` |

- Creating OS threads is a platform-tier requirement (`+threads`), not contact.
- **Per configuration.** Under `CANON_LIFETIME_DEBUG`, `arena_init` derives an ID from "a per-TU counter XOR'd with &arena" (`core/arena.h` lines 58–61), so arena is `global` in that configuration. That configuration is also outside P (§6.2).
- The label shows the most outward value **for the labelled configuration**. The sheet shows the value per module.
- `domains/CMP.md`'s "CMP keeps pure" is corrected: `CMP.CRYPT` with an entropy source is `global` or `handle`.

### 5.3 New facets

All of these are fit conditions, never trust:

- **Thread contract**:
  - `keeps`: Canon-C's single-owner contract (`docs/thread-safety.md`).
  - `restates`: the M-7.1 paragraph is in the sheet.
  - `sync`: internally synchronised; happens-before edges stated.
  - `sets-handler`: only `PLT.TEST` test builds; this answers M10.
  - A change of contact or thread contract between versions is a breaking change: a new label, never an update.
- **Scope**: claimed targets × compilers × C standards × configuration, each target marked *runs / builds / proved* using `docs/status.md`'s words.
- **Route**: `native`, `adapted`, or `wraps:<lib>@<ver>#<hash>`.
- **SOUP share** (FT-6).
- **Resources**:
  - allocation: none / caller / init-only / dynamic;
  - stack: bounded-stated / unbounded;
  - recursion;
  - timing: unbounded / bounded-documented / WCET-analysed@hw.
- **Licence** (SPDX).
- **AI share**, with the named human reviewer (L2).
- **API stability**: experimental / versioned / frozen (C9).
- **Assumptions of use**: the safety-manual / SEooC analogue. Required at E3 and for Examined.
- **Known-anomalies list.**

---

## 6. Composition, trusted base, configuration, versioning, expiry, revocation

### 6.1 Trusted-base statement

Every sheet from E3 up carries this table, modelled on Canon-C's "Trusted, not proved" (`docs/verification.md` from line 477). Each row gives: item · version or hash · what is assumed · mitigation · inherited from Canon-C (y/n).

| code | content | note |
|---|---|---|
| `TCB.TOOL` | prover stack, pinned by image digest; the list of goals that rest on a single prover | Canon-C measures prover agreement (VERIFY-064) |
| `TCB.PRE` | preprocessor, flags, `__FRAMAC__` branches | |
| `TCB.LIBC` | libc specifications the proofs use | |
| `TCB.AXIOM` | numbered project axioms | Canon-C's are VERIFY-017 and VERIFY-031 |
| `TCB.MODEL` | machine-model files | |
| `TCB.COMP` | the compiler of the shipped binary | **never empty**; "not covered" is a valid value |
| `TCB.CORE` | footing profile and inherited residuals | from the tool |
| `TCB.EXT` | dependency extensions, with their labels and assurance | |
| `TCB.SOUP` | each foreign library, per function used | |
| `TCB.HW` | MMIO, `volatile`, DMA, interrupts, FPU | |
| `TCB.OS` | scheduler, threads, syscalls, stdio runtime | |
| `TCB.CONC` | concurrency | **never empty**. "No proof covers any statement in this document" (`docs/thread-safety.md` line 269) |
| `TCB.HANDLER` | the handler does not return | "nothing enforces it" (`docs/verification.md` lines 640–645) |
| `TCB.CB` | callbacks the caller supplies | |
| `TCB.BUILD` | fetch and build integrity | |
| `TCB.ARG` | human arguments for residuals, deviations, and the P-aligned credit (§6.2) | |

The **TCB delta** is the set of rows not inherited from Canon-C. The long label shows it as counts, e.g. `tcb+{axiom 14, soup 1, hw}`. The short form shows the total, e.g. `tcb+16`.

### 6.2 Configuration P

**P is generated from Canon-C's proof jobs and recorded in `BASELINE.md` as a flag vector.** This answers B8. From `docs/verification.md` lines 622–645 and 704–710, P contains:

- `-DCANON_NO_REQUIRE -DNDEBUG` in every job;
- the checked.h and bits.h fallback paths, i.e. `CANON_CHECKED_FORCE_FALLBACK` and `CANON_BITS_FORCE_FALLBACK`, as the coverage job sets them (line 850);
- `CANON_DEFAULT_ALIGN` at its C99 value;
- overridable bounds at their defaults;
- the set of macros **no proof job sets**: `CANON_STRICT`, `CANON_ARENA_DEBUG`, `CANON_NO_REGION_PARENT`, `CANON_RESULT_ANON_UNION`, `CANON_NO_GNU_EXTENSIONS` (lines 706–710);
- `CANON_LIFETIME_DEBUG` off, except for the lifetime job.

**P-aligned** keeps P's code-selecting flags with `require` **on**. Canon-C proves only with checks off. It *argues*, in prose, that "a check that holds lets the proved code run after it. A check that fails calls the contract handler", and notes that "no job proves that a check's condition follows from its function's precondition" (lines 640–645). So:

- Footing E4 for a P-aligned build is credited **with a mandatory `TCB.ARG` row** citing that argument, plus `TCB.HANDLER`.
- A build with GCC/Clang builtins is `cfg:Δ`. Its checked.h and bits.h paths fall to their tested class, because those builds run "the builtins, not the proved paths" (line 859). Under `ARTIFACTS.md` §2 it is a different subject.
- At E2 and above, both the default build and the P-aligned build are tested (this answers M11).

### 6.3 Composition

| rule | text |
|---|---|
| **COMP-1 One Canon-C** | A composed build has exactly one Canon-C commit. A dependency's label counts only at the same pin; otherwise the dependent re-runs it, and that part's assurance becomes the dependent's own. Diamond versions and cycles are errors. Canon-C is header-only with `static inline` code, so mismatched pins do not fail at link time. |
| **COMP-2 Extension on extension** | Per path through D: own evidence ≤ D's; footing ≤ D's effective evidence; D's qualifiers intersect; inherited assurance shown (AS-3); D's standing propagates (a suspension in D suspends B's Proved paths through D). |
| **COMP-3 Assume-guarantee only on listed edges** | An E4 proof may assume a callee's contract only if the edge is in the TCB as (a) a Canon-C callee proved as used, (b) a numbered foreign axiom, or (c) another extension's E4 function at the same pin and toolchain. |
| **COMP-4 Foreign code** | FT-6. An E4 adapter writes ACSL for every foreign function its proved code calls, each counted as an axiom. `callback` contact limits `cb` as `priority_queue`'s `calls` clause does. |
| **COMP-5 No blanket transitivity** | The minimum rule applies to evidence, footing, residuals, TCB, and inherited assurance. It does **not** apply to licence, API stability, supply chain or maintenance, which are reported per part (the SLSA v1.0 lesson). |
| **COMP-6 Decomposition reports, never raises** | Per-module values are reported; the headline is the floor over every module shipped. In single-process C, freedom from interference cannot be argued cheaply. |
| **COMP-7 Bill of evidence for deployments** | This defines `ARTIFACTS.md` §4's "trust summary" (answers P2). It is never a label. It contains: the single pin; each component's label and standing; the per-function effective evidence for the functions the product calls; the union of TCB rows, residuals (by namespaced ID), platform requirements and globals; the strictest thread contract; the **intersection** of scopes and configurations. **Composition errors:** empty intersection; two components setting `canon_contract_handler`; prefix collision (the registry allocates prefixes, M6); a `keeps` component receiving objects across threads from a `sync` component with no stated happens-before edge; mixed Canon-C pins. |
| **COMP-8 Build-time gate (optional)** | Each extension may define `CANON_EXT_<PREFIX>_GRADE` and `_EVIDENCE` macros so that a product can `#error` below its threshold. |

### 6.4 Pins

Five pins are recorded separately:
- the extension commit (with its configuration);
- its Canon-C commit, which every field is computed at;
- this repository's baseline, used only for drift and standing;
- each dependency extension's version and pin;
- each foreign library's version and hash.

The toolchain follows from the Canon-C pin. Commits are pinned; a release tag may be cited alongside, and the registry's pin matrix pushes the ecosystem toward release commits (B2).

### 6.5 Versioning of the scheme

- The scheme version is `sch<major>.<minor>`, carried in every label. It is decoupled from CLS numbering: `tools/label.schema.json`'s `^CLS-[0-9]{3}$` changes.
- A minor version only adds values, profiles or codes.
- **A value is never redefined in place.** This is the same discipline as Canon-C's frozen modules (`CONTRIBUTING.md` "Frozen Modules (v1.2.0)").
- Every major version ships a migration note (§4.8). This model is `sch1.0`. Labels issued under CLS-001..004 have no registered entries (CLS-004: "No extension is registered"), so no migration of issued labels is needed.
- A conforming label cites the canonical repository. Labels under modified schemes must carry the fork's name and may not use the grade words unqualified.

### 6.6 Expiry

There is no date stamped on the label. Expiry is a standing transition:
- `active` → `stale` after 12 months without replay or confirmation, unless `frozen`;
- `drifted` on relevant drift; `stale` if the drift is unaddressed for 2 baseline records;
- `unmaintained` after 24 months;
- registry entries are re-replayed on a schedule (E16);
- `registry dormant` is shown on every entry if no baseline record has been made for 12 months.

### 6.7 Revocation: one sanction per cause

| cause | outcome |
|---|---|
| Defect or vulnerability (own, foreign at the pin, or a reached Canon-C function, e.g. VERIFY-056's hashmap `remove`) | `advisory:<ID>`. The grade is unchanged and the warning is shown first. Unaddressed beyond the published window (proposed 90 days) → `withdrawn` (`SECURITY.md` §5.3) |
| Bundle not produced on request | `suspended`; `withdrawn` after 30 days (`SECURITY.md` §5.2) |
| Own evidence false: fabricated, or an own proof found vacuous | `withdrawn:<DSP>`. A corrected label may be re-issued at the same commit with the lower value, in the history |
| Upstream soundness void: a Canon-C "proved" claim at the pin found vacuous or false (precedents VERIFY-087, -059, -055) | `ADV-NNN` mapping the Canon-C record; the fact file is re-issued with those functions marked void; affected labels are `suspended` until re-derived; **propagates transitively** along composition edges |
| Terms changed so that evidence is no longer available at the stated visibility | `withdrawn` (`SECURITY.md` §5.4) |

Lowering a label to E0 or Listed is never used as a sanction.

### 6.8 Evidence bundle, statements, tools

- **Bundle.** Content-addressed. It holds: tool versions and **image digests**, command lines, logs, proof sessions, coverage, the MISRA summary, the fact-file hash, the footing-tool output, and a mirror of the pinned Canon-C tree. Its hash is in every statement. Retention lasts as long as the label is shown, and until the support end for `frozen` (E18).
- **Statements** (label, replay, examination) are signed. The machine-readable store is append-only and is the source of truth (R1).
- **Tool impact classes** (E17):
  - **TI-1**: the tool's output carries a claim (prover, coverage, MISRA summary). A replacement needs an equivalence statement **and** the baseline tool's result on the same commit, where the baseline tool can run (`/alt`).
  - **TI-2**: the tool only finds defects (sanitizer, fuzzer). A replacement is listed.
  - **TI-3**: cannot affect any claim. Listed.

### 6.9 Preconditions and governance

- **Before the first registry entry**, the following must exist:
  - the **fact-file generator** and the **footing tool**, versioned with the scheme (E2, E19);
  - the **replay recipe** and a **free replay service for public repositories**;
  - **two maintainers with merge rights** and a succession clause.

  Without the fact file and footing tool, Footing and drift fall back to hand work and the model degrades to the draft.
- **Naming.** Extension names may not begin with `canon`, `canon-c` or `eclipse`. The only permitted endorsement phrase is "classified under the Canon-C extension scheme: <label>" (L3, pending Eclipse's trademark answer through G8).
- **Badges.** Canon-C's README already shows the risk badges carry. It displays "Configurable" badges for DO-178C, ISO 26262, IEC 62304, EN 50128 and IEC 61508 (`README.md` lines 79–83). Extension badges are therefore generated from the signed record, carry the short form and the lattice line, and are never drawn by hand.

---

## 7. Worked examples

Canon-C rows are calibration rows: the domain position shows the layer. Values marked *CAL* are fixed by CAL-001, not by this document. The three extensions are hypothetical.

### 7.1 Canon-C `core/arena.h`

- **Evidence.** E4 at x86_64 and the nine VERIFY-060 models (`docs/verification.md` lines 76–78, "Machine models", line 733). It is also listed as proved at x86 32-bit type sizes (`docs/status.md` line 35), in cfg P. The checked.h path is the fallback; the GCC builtins are outside P (VERIFY-001; `docs/verification.md` line 859).
- **Residuals.** Distinct own/inherited names, read by CAL from VERIFY-009, where residuals inherited through memory.h "propagate without amplification". This is **not** "33", the goal-instance difference 3570−3537. `mm` is per the unit's job (*CAL*).
- **Depth** `s`: *CAL*.
- **Footing.** E4: memory.h, ptr.h, slice.h and checked.h are `core/` units at the same models. contract.h gives a `TCB.HANDLER` row.
- **Contact.** `handle` in P: the state is in the caller-owned `Arena`. `global` under `CANON_LIFETIME_DEBUG` (per-TU counter, `core/arena.h` lines 58–61), and that configuration is outside P.
- **Thread contract.** `keeps`: "no internal state beyond the caller's" object (`docs/thread-safety.md` line 248).
- **Assurance.** `shown·public` (self) today. `replayed:external by registry` after the baseline replay.
- **Grade.** Shown today; **Proved** after replay. It is **never Proved·Examined**, because the judgement calls are self-reviewed.

```
[Proved·public] canon-c core/arena.h 64cb151 — core · E4{m:x86_64+9,x86_32; cfg:P; r:own/inh=CAL; s:CAL} on E4
 · handle (global under CANON_LIFETIME_DEBUG, outside P) · thr:keeps · T0 · scope{docs/status.md rows}
 · tcb+{} · replayed:external by registry · sch1.0 · 2026-11-30 · active
```

**Trap this exposes.** An extension that ships a default GCC build relies on arena with `cfg:Δ`. Its footing through checked.h drops to the tested class unless it ships P-aligned.

### 7.2 Canon-C `util/log`

- **Evidence.**
  - E2: tests run. MISRA-checked with recorded deviations: the `stdio.h` include carries `MISRA-DEV-016` (`util/log/log.h` line 20).
  - **Not E3.** It is outside the MC/DC job, which covers "the proved paths" (`docs/verification.md` line 850).
  - No proof.
- **Footing.**
  - log.h instantiates `CANON_RESULT(_Bool, Error)` itself (lines 39–48), and includes `result.h`, `error.h` and `ownership.h` (lines 23–26).
  - Result "at `bool` with `Error`" is a proved instantiation at x86_64 (`docs/verification.md` lines 713–730). So that path is E4 only at x86_64, in cfg P, and only if the fact file confirms the expansion is identical.
  - Otherwise, and on every other target, it is E2.
  - `ownership.h` is neutral (FT-4).
  - Footing floor over the claimed scope: **E2**.
- **Contact.**
  - **`global`** for `log_fmt`/`log_msg`, which pick `stderr` or `stdout` (lines 216, 231), despite the comment "No global state" (line 90). Measured beats prose.
  - `handle` for the `*_to(stream)` functions.
- **Thread contract.** `keeps`, with the obligation "Reentrant but not thread-safe on the same FILE* stream" (line 106). Canon-C marks util/ "not verified, and not audited for thread safety" (`docs/thread-safety.md` line 261).
- **TCB delta.** LIBC (stdio), OS (streams), CONC not covered.
- **AI share.** "largely AI-generated" (line 8).
- **Grade.** Shown today; **Replayed** after replay.

```
[Replayed·public] canon-c util/log 64cb151 — util · E2 on E2 (E4@x86_64 cfg:P for result<_Bool,Error>) · global (log_fmt, log_msg)
 · thr:keeps · T2 · scope{docs/status.md hosted rows; cfg:Δ default} · tcb+{libc, os, conc} · ai:largely
 · replayed:external by registry · sch1.0 · 2026-11-30 · active
```

**Lesson.** The Canon-C name does not lift it. A hypothetical `ENV.OBS` logger at E3, with per-handle sinks, TSan evidence and an external examination, **dominates** `util/log` for a hosted user on the common scope, and the registry may say so. An extension that calls `util/log` gets footing E2 on those paths.

### 7.3 `fixq`: pure fixed-point math with WP proofs (hypothetical)

- **Modules:**
  - `fixq_core`: Q15/Q31 saturating arithmetic.
  - `fixq_trig`: CORDIC.
  - `fixq_fmt`: formatting via `data/stringbuf.h`.
- **Claimed scope.** {x86-64, cortex-m4} × {gcc, clang}. Ships P-aligned (both `FORCE_FALLBACK` flags).
- **Evidence:**
  - `core`: E4{m: x86_64 plus one 32-bit ARM model from VERIFY-060's set; cfg P; s `full`; r: 2 own (timeout, nonlinear) + inherited checked.h residuals by name}.
  - `trig`: E4{s `key`: error ≤ 2 LSB, monotonic}.
  - `fmt`: E3 (MISRA, MC/DC 100%).
  - Headline: **E3[P 2/3]**.
- **Footing:**
  - `core`, `trig`: E4 through checked.h, bits.h, compare.h, which are `core/` units at both models.
  - `fmt`: stringbuf.h is a `data/` unit proved at x86_64 only, so E4@x86_64 and **E2 at cortex-m4**. The footing floor is **E2**, named `(fmt@arm32)`. It inherits the `vsnprintf` axiom (VERIFY-031).
- **TCB delta.** One project axiom (a rounding lemma). No SOUP.
- **Assurance.** Public repository, registry replay: `replayed:external·public`.
- **Grade.** **Replayed [Proved 2/3]**. If a tier-1 customer later pays an outside firm to examine it: `Examined [Proved·Examined 2/3]`.
- **Profiles:**
  - `proved`: pass for U using only `core` + `trig`; fail for U using `fmt` (fails: footing E2 at cortex-m4).
  - `core-parity`: fail (models 2 of 10; `trig` depth `key`).
- **Baseline row** (meet of checked.h, bits.h, compare.h, stringbuf.h):
  - toolchain `=`, configuration `=`;
  - models `<` (2 of 10 for the core paths);
  - depth `>` where Canon-C states less;
  - TCB `<` (+1 axiom);
  - assurance `=` (both replayed).
- **Against a rival `qmath`** (E3 floor, no proofs, `examined:assessor·shared`, 6 targets), for U = {cortex-m4, gcc}:
  - the gate passes;
  - **incomparable**: fixq leads on evidence for 2 modules, depth and visibility; qmath leads on assurance (examined) and has an empty TCB delta;
  - qmath's other 5 targets do not count, because U does not use them.

```
[Replayed·public] fixq 1.4.0 (a1b2c3d) — CMP.NUM · E3[P 2/3]{m:x86_64,arm32; cfg:P; s:full/key} on E2 (fmt@arm32)
 · pure · thr:keeps · T0+c99 · scope{x86-64,cortex-m4 × gcc,clang} · tcb+{axiom 1} · Canon-C@64cb151
 · replayed:external by registry · sch1.0 · 2026-11-30 · active
```

### 7.4 `cnet-lwip`: lwIP adapter (hypothetical; version and share are illustrative)

- **Configuration.** `NO_SYS=1` raw-API mode. The tcpip-thread mode is a **separate subject** (`ARTIFACTS.md` §2), with `thr:restates` and `T2+threads`.
- **Modules:**
  - `pbuf_slice` (pbuf ↔ `Slice`): E4{m: x86_64; cfg P; cb `closed`; 14 lwIP functions specified in ACSL, so 14 axioms}.
  - `glue`: E2 (lwIP unit harness, ASan/UBSan, 24 CPU-h fuzzing of frame→pbuf).
  - `netif`: E2.
  - Headline: **E2[P 1/3]**.
- **Footing:**
  - slice.h: E4 (`core/`, all models).
  - The connection table uses `hashmap` with the adapter's own hash. That is outside the proof ("a hash or equality function of the caller's own is outside the proof", `docs/verification.md` lines 724–727), so **E2**.
  - Footing floor: **E2**.
- **SOUP.** `soup:lwip@2.2.x (≈90% of compiled lines, measured)`. Foreign evidence: "lwIP unit tests — upstream — not evaluated". Known anomalies: the lwIP CVE list at the pin, matched automatically from the SBOM.
- **Contact.** `global` (lwIP's internal state and timers) and `callback` (receive callbacks). **Thread contract:** `keeps`, single context. **Platform tier:** T0+device.
- **TCB delta.** soup 1, axiom 14, hw (netif DMA), cb.
- **Grade.** **Replayed [Proved 1/3]**, `advisory:<CVE>` the moment a CVE matches the pin. The grade stays, with the warning first.
- **Profiles:**
  - `production`: pass possible.
  - `security-exposed`: fails until fuzzing reaches ≥ 72 CPU-h.
  - `proved` and `core-parity`: never for the whole extension.

  That is an honest result, not a penalty.
- **Against a picoTCP adapter.** The gate passes (`ENV.NET`). The two are compared on the adapters' own axes. The SOUP shares and TCB deltas are shown side by side, and neither foreign stack is ranked.

```
advisory:<CVE> · [Replayed·public] cnet-lwip 0.9.0 (f00ba12) — ENV.NET · E2[P 1/3]{m:x86_64; cfg:P; cb:closed} on E2
 · soup:lwip@2.2.x(≈90%) · global · thr:keeps · T0+device · scope{cortex-m4,x86-64 runs; cfg:NO_SYS=1}
 · tcb+{soup 1, axiom 14, hw, cb} · Canon-C@64cb151 · replayed:external by registry · sch1.0 · 2026-11-30
```

### 7.5 `tpool`: thread pool (hypothetical)

- **Design.** Fixed workers created at init; a bounded queue with mutex + condvar; jobs carry Canon-C objects across threads. The prefix is `tpool_`: the registry allocates it, because Canon-C's `core/pool.h` is a memory pool.
- **Contact.** `callback` (it runs user jobs). The pool object is `handle`, and the outermost value is shown. There are no statics. OS threads are a platform requirement: T2+threads (+c11 or posix).
- **Thread contract.** `sync`. The stated happens-before edge is enqueue → dequeue under the mutex, which transfers ownership of the job's objects. The handler must be set before the pool starts, and must be thread-safe if checks can fire on workers (`BASELINE.md` §4). tpool never sets the handler.
- **Evidence.** E3 floor: MISRA, MC/DC.
  - The `ring` module (index arithmetic) is E4{m: x86_64; s `key`; sequential semantics only}.
  - The technique table lists TSan on 2 targets, 72 h stress, and a TLA+ model of the queue protocol ("design model-checked, not code"). None of these raises E.
- **Footing.**
  - `ring` instantiates `deque` at the `Task` struct. deque is proved at `int` only (`docs/verification.md` line ~716), so this path is **E2**. tpool adds a driver re-proving `deque<Task>` in its own E4 run, so it is **E4(re-proved)@x86_64**.
  - It stays **E2 on aarch64**, because `data/` is proved at x86_64 only.
  - Footing floor over the claimed scope: E2.
- **TCB.** CONC: "protocol model-checked in TLA+; C correspondence argued, not proved". Plus OS. No property that depends on interleaving is under E4.
- **Assurance.** A commercial vendor, examined by its customer's assessor: `examined:assessor·shared`.
- **Grade.** **Examined [Proved·Examined 1/4]**. Listable in the registry as a label-only row (G10).
- **Composition with `cnet-lwip`.** If tpool workers call the lwIP raw API, cnet-lwip's `keeps` single-context contract is violated. The bill of evidence reports a **composition error** unless the product routes those calls through lwIP's context.
- **Against a `keeps`-only work queue.** Not comparable: the thread-contract gate fails.

```
[Examined·shared] tpool 2.0.0 (9e8d7c6) — EXE.THR · E3[P 1/4]{m:x86_64; cfg:P; s:key} on E2 (ring@aarch64)
 · callback · thr:sync · T2+threads+c11 · scope{x86_64-linux, aarch64-linux runs; cfg:Δ default}
 · tcb+{conc, os} · Canon-C@64cb151 · examined:assessor by <AssessorOrg> · sch1.0 · 2026-11-30 · active
```

---

## 8. Options considered and rejected

| area | option | why rejected |
|---|---|---|
| headline | One total-order trust tier (Gold/Silver/Bronze, or TR-0…TR-5) | Forces weights between incommensurable axes. It hides which axis carried the rank. A fully proved library without MISRA would sit below an unproved MISRA'd one. It would be quoted as a score in procurement (pre-mortem failure 2). The numbered chain also collides with T0–T2 and E0–E4 |
| headline | Numeric score or weighted sum (Scorecard style) | Compensation, Goodhart effects, false precision, invisible decay, liability. CLS-004 already says a label is "not a score" |
| headline | Lexicographic order | Imposes one reader's priorities; a tiny gain on the first key outweighs everything after it |
| headline | No headline at all; vector only (SLSA-style tracks) | Readers and AI agents would invent one, most likely the first E-number. A computed, non-compensating lattice is safer than an invented one |
| headline | E4 sub-levels as new classes (E5, E6) | Redefines a familiar ladder. Depth is the `s` qualifier instead |
| headline | Grades assigned by people | Invites favouritism and disputes. Grades are computed; people sign only replay and examination statements |
| headline | Grade names "Assured", "Confirmed", "Proved≡core", "Core-grade" | Read as certification and as Canon-C equivalence. Replaced by words describing what happened, and parity moved into a profile |
| headline | "Reviewed" as a grade name | Collides with Canon-C's "Reviewed (light)" for queue.h; replaced by "Examined" |
| assurance | Keep `basis` (three values) | Three axes in three values; ranks Canon-C lowest; contradicts itself (§1.7 vs §4) |
| assurance | One fused assurance ladder A0–A3 | Public self-checked and private assessed evidence are genuinely incomparable routes |
| assurance | Registry as the top level | Gatekeeping; excludes closed vendors (pre-mortem failure 18) |
| assurance | Accredited assessor as a strict top level | Its value depends on the regime. It is the `assessor` separation inside `examined` |
| assurance | "Withheld" checker identity at external or assessor level | Gives a third party nothing to rely on. Allowed only for `peer` |
| assurance | Unsigned declarations of independence | Unverifiable. AS-1 makes them `claimed` |
| assurance | Displaying aged assurance one level lower | Changes a displayed fact without any change in facts. Staleness is shown as standing |
| assurance | Commercial vs non-commercial as an axis | Not a property of evidence. Captured by visibility and separation |
| assurance | Open source required for trust | Excludes most of the safety market; `examined·shared` serves it |
| evidence | E4 only for whole extensions | Hides proved cores. Replaced by floor + subset marker |
| evidence | Other provers counting as E4 now | Two E4s with different soundness and trusted bases would be incomparable with the baseline. Recorded in the technique table; a future new value instead |
| evidence | Contract adequacy (non-author review) as an E4 entry condition | Prices solo authors out of proof, and Canon-C does not demonstrably meet it. It is an examination item |
| evidence | Proven-in-use or field data as evidence | Not measurable here; Ariane 5 and Therac-25 show the failure. It may be cited in the sheet only |
| evidence | Popularity, downloads, stars | Not evidence |
| evidence | Residuals as goal instances | Canon-C's totals re-emit substrate goals (`docs/verification.md` line 15) |
| evidence | Requiring all ten machine models for E4 | Disproportionate. Models are disclosed (`m`) and required only by `core-parity` |
| footing | Header-level reliance (the draft) | Credits proofs Canon-C does not have |
| footing | A `proved-elsewhere` rung above tested | Puts "proved" in a value that means "not proved for this use" and ranks it above reviewed or tested code |
| footing | A list of non-unit headers only (C2) | Still header-level; footing gives the per-function truth |
| footing | Computing at the repository baseline | Credits proofs the extension's pinned Canon-C lacks |
| footing | Exceptions for annotations (C1 as written) | Replaced by the zero-code principle |
| comparison | Radar charts, distance scalar | Area and scalars read as scores |
| comparison | Pairwise expert comparison as a field | Not reproducible. It may be a signed note, never a value |
| comparison | Ranking pages, including a funders' "critical and under-evidenced" view | A ranking in practice; the machine-readable data lets funders compute their own views under their own name |
| comparison | "Argued at least as strongly" for TCB rows in dominance | Brings judgement into a mechanical comparison |
| comparison | Status as a dominance axis | No order exists among its values; it is a gate |
| standing | Age-only expiry, or a hard expiry date | Punishes deliberately frozen safety programmes; replaced by `frozen` and relevant drift |
| standing | A separate lifecycle axis (incubating/graduated, CNCF style) | About community, not code; and it doubles the time axes. API stability and standing cover it |
| standing | Separate `revoked` and `withdrawn` values; lowering to E0 as a sanction | Several sanctions for one cause. One table instead (§6.7) |
| composition | Transitive minimum on every axis | Infeasible (SLSA v1.0 dropped it) |
| composition | ASIL-style decomposition raising a composite | No cheap non-interference argument in single-process C |
| composition | "Compatible" Canon-C pins | Header-only `static inline` code gives no link-time check |
| composition | A label for deployments | `ARTIFACTS.md` §4 already refuses it; a bill of evidence instead |
| standards | Mapping inside labels, profile names after standards, "MISRA compliant" | Reads as credit. Already refused by CLS-004 for labels |
| standards | Per-industry classification schemes | Fragments the vocabulary; one scheme plus user profiles serves every industry |
| governance | Registry as a gate, mandatory independence for listing, fees | Prices out individuals; conflicts with being a free steward (S5 still open) |
| governance | Registry findings on labels it did not sign | Defamation and competitor-warfare exposure (`SECURITY.md` §4) |
| governance | Preventing forks by licence | Impossible under MIT/CC0 (CLS-003). Naming and the canonical-repository citation instead |
| other | Mandatory compile-time taint macros | Optional (COMP-8). Useful, but not every build system can carry them |
| other | Hand-drawn badges | They outlive the label (R3) |

---

## 9. Decisions the owner must make

1. **Trust structure.** *Recommended:* four trust components + facets + computed grade lattice + profiles. *Alternatives:* a numbered cumulative chain (rigor design); vector with no headline.
2. **Grade words.** *Recommended:* Listed / Shown / Replayed / Examined / Proved / Proved·Examined. *Alternatives:* Listed / Shown / Confirmed / Assured / Proved (ecosystem design); TR-n codes.
3. **Assurance replaces basis, with signatures required.** *Recommended:* the `claimed < shown < replayed < examined` ladder, `peer/external/assessor` separation, `private/shared/public` visibility, and AS-1 signatures. *Alternatives:* `[checker/access]` pairs without replay; keep `basis` with finer values (C12 only).
4. **Footing replaces core reliance; fact file and footing tool are preconditions of opening.** *Recommended:* yes, computed at the extension's pin, with no proved-elsewhere rung. *Alternative:* keep header reliance plus a list of non-unit headers (C2).
5. **Contact definitions.** *Recommended:* CON-1. Caller-owned stateful objects are `handle`; `none` is added; values are per configuration and tool-measured. *Alternative:* keep the definition and add arena.h as a worked case.
6. **Configuration P.** *Recommended:* generated from the proof jobs; P-aligned (require on) credited at E4 footing with a mandatory `TCB.ARG` row citing `docs/verification.md` lines 640–645. *Alternatives:* credit only require-off builds; credit no shipped build.
7. **One meaning of E4.** *Recommended:* Canon-C's toolchain at the pin, Coq included. Other provers in the technique table now, and a new value later (E20). *Alternative:* admit other deductive tools for the extension's own code now (ecosystem design).
8. **Per-module evidence.** *Recommended:* floor + `[P k/n]` + `E2+P`. *Alternative:* whole-extension E4 (the current E7 rule).
9. **Standing.** *Recommended:* extend `SECURITY.md` §2 with `frozen`, `drifted`, `stale`, `unchecked`, `suspended` for upstream voids, and the windows 12 months / 2 records / 90-day advisory / 24 months unmaintained. *Alternative:* keep the five CLS-004 values and add only `stale`.
10. **Calibrate the anchor honestly.** *Recommended:* the registry replays Canon-C's baseline before CAL-001 is published. Canon-C rows read Shown until then, and no row is Examined. *Alternative:* an explicit reference-row exception to the replay requirement, stated in CAL-001.
11. **Profiles.** *Recommended:* five official, with the provisional thresholds in §4.9, plus user profiles with `implies`. *Alternative:* profiles as sketches only. Not recommended: users would invent incompatible ones.
12. **No ranking views anywhere.** *Recommended:* none, including the funders' view. *Alternative:* an unranked "filter" view published by the registry.
13. **Scheme versioning.** *Recommended:* `sch<major>.<minor>` in every label, values never redefined, migration notes per major version. *Alternative:* keep "latest CLS record".
14. **Registry operations.** *Recommended:* two maintainers + a succession clause before opening; a free replay service for public repositories (this answers E15 for replay; heavy own CI remains the extension's); two examiners from different organisations for registry examinations. *Alternative:* open now with one maintainer and replay on request.
15. **Question IDs.** *Recommended:* display question IDs with a `Q-` prefix (`Q-E4`, `Q-C1`, `Q-T1`) so they never collide with E-classes, fields or platform tiers. Numbers stay unchanged. *Alternative:* full renumbering.

### 9.1 What happens to `OPEN-QUESTIONS.md`, by ID

**Answered by this model** (by the CLS records in §10):

| ID | answer |
|---|---|
| B2 | Commit pinned; release tag cited; pin matrix |
| B3 | Relevant drift + windows, not age |
| B4 | Generated fact file and `BASELINE.md` |
| B5 | Re-pin; contract changes surface as drift |
| B6 | Compute at the extension's pin only |
| B8 | P recorded and generated |
| C1 | Zero-code principle (FT-4) |
| C2, C3 | Footing replaces the three values; `reviewed` becomes a note |
| C4 | Contact per module and per configuration |
| C5 | `soup:` with version and share in the label |
| C8 | Scope in the long label, with runs/builds/proved |
| C9 | API-stability facet (sheet; profiles) |
| C11 | Short form (§1.3) |
| C12 | Separation qualifier |
| E2 | Shared footing tool |
| E7 | Floor + subset |
| E8 | No for now; technique table; E20 opened |
| E9 | `m` qualifier mandatory; more models only for `core-parity` |
| E10, E11 | Technique table; required only by `core-parity` |
| E16 | Scheduled registry replay |
| E17 | Tool impact classes |
| E18 | Evidence bundle |
| E19 | Tools versioned with the scheme and replayed |
| F1 | Off the scale; foreign assessments are SOUP rows, reusable through `TCB.SOUP` |
| F5 | Foreign-evidence row |
| F6 | No cap; `cb` scoping |
| G5 | Standing (`stale`, `unmaintained`, `frozen`) |
| G10 | Label-only rows for `shared`/`private` with signed statements |
| G11 | Separation definitions |
| G12 | Grade and visibility first; generated badges |
| G13 | SBOM matching; 90-day window |
| L3 | Naming rule (pending G8) |
| M1 | Allowed under COMP-1..6 |
| M4 | `c99`/`c11` named requirements |
| M6 | Registry-allocated prefixes |
| M10 | Only `PLT.TEST` test builds |
| M11 | Default + P-aligned tested |
| P2 | Bill of evidence (COMP-7) |
| R1 | Machine-readable, append-only store |
| R2 | History of signed statements |
| R3 | Generated badges |
| R6 | Dominance (§4) |
| S2 | Assessor's notes + separate crosswalk |
| P5 | Canon-C rows via CAL |

**Changed, not closed:**

| ID | change |
|---|---|
| E1 | Named targets become a profile requirement (`production`: every target in U as *runs*), not an E2 rule |
| E3 | Remove the stated "current rule": `TESTING.md` E2 never mentions MSVC. MSVC is required only where the scope claims Windows |
| E4 | Fuzz duration moves into profile thresholds |
| E5 | MC/DC bands for comparison; profiles set 100%-or-dispositioned |
| E12 | Concurrency techniques go in the technique table; `TCB.CONC` never empty |
| E13 | Constant-time is a `security-exposed` requirement |
| M15 | Records are not required for Listed or Shown. Fix the conflict with E1's "meets METHODOLOGY" by excluding M-8 from E1 |
| V2 | The 5% pin limit enters `production`, not the class |
| V3 | Advisory deviations stay in the sheet |
| P1 | The four `ARTIFACTS.md` §3 conditions plus signed statements |
| P4 | A third-party build of a different configuration is a different subject |

**Still open:**

| area | IDs |
|---|---|
| governance | G4 (first-party marking proposed, not decided), G8, G9, G14 (names of leads) |
| baseline | B1, B7 (Canon-C's decision) |
| methodology | M2, M3, M5, M7, M8, M9, M12, M13, M14 |
| label | C6, C7 |
| evidence | E6, E14, E15 (beyond replay) |
| domains | D1–D9 |
| foreign libraries | F2, F3 |
| legal | L2, L4, L5, L6 (internal reuse; forks carry their own name) |
| deviations | V1, V4, V5 |
| packages | P3 |
| standards | S3, S4, S5, S6 |
| registry | R4, R5 |

### 9.2 New questions, with proposed IDs

Display them with the `Q-` prefix so that `T` never reads as a platform tier.

| ID | question |
|---|---|
| **T1** | Who generates and maintains the Canon-C fact file per commit, and what happens to labels when it lags (proposed: drift computation pauses; standing shows "fact file behind")? |
| **T2** | Which signature mechanism for statements (in-toto/Sigstore attestations, signed tags, or both), and how are signer identities verified? |
| **T3** | The replay recipe for non-deterministic items (fuzzing: corpus replay vs fixed duration; stress tests). |
| **T4** | Values of the windows: 12-month stale, 2-record drift, 90-day advisory, 24-month unmaintained, 30-day bundle production. |
| **T5** | Must `re-proved` use Canon-C's `*_verify.h` driver pattern? |
| **T6** | Ratifying the provisional profile thresholds (§4.9). |
| **T7** | Accept P-aligned (require on) credit with a `TCB.ARG` row (Decision 6), and is it acceptable to hard real-time users given the handler's cost? |
| **T8** | Who examines first-party extensions (non-core reviewers), and is `first-party` shown in the short form? |
| **E20** | A path for other deductive tools to become a new evidence value in a minor scheme version: criteria and value name. |
| **C13** | Should the contact tool's measured value be binding when it contradicts the author (proposed: yes; disputes via DSP)? |
| **F7** | The SOUP-share metric: compiled lines vs reached functions, and how it is measured for binary-only foreign code. |
| **M16** | The declared local-patch path: format of the patch declaration and its hash in the subject. |
| **M17** | Standard names for the optional build-time gate macros (COMP-8). |
| **B9** | Should Canon-C publish advisories itself, so that `ADV-NNN` mapping is automatic? Canon-C's decision. |
| **R7** | Format of the per-major-version migration note, and how registries display mixed-version entries. |
| **S7** | Who writes and maintains the informative standards crosswalk, and under what disclaimer? |

---

## 10. Migration from the current draft

None of these files has been written. They are proposed for CLS-005..CLS-009, CAL-001 and PRF-001..005.

| file | change |
|---|---|
| `CLASSIFICATION.md` | Keep §0. Rewrite §1:<br>• the four trust components and the facets;<br>• §1.3 contact per CON-1 (add `none`; drop "and releases"; per configuration; measured);<br>• §1.5 replaced by Footing;<br>• §1.6 five pins plus extension version and configuration;<br>• §1.7 replaced by Assurance (resolving the §1.7/§4 contradiction).<br>§2: replace "the lower value" with the per-component rules. §3: compute at the extension's pin; the baseline is used only for standing. §4: COMP-1..6. New sections for grades, comparison (§4 of this document), label forms, and versioning. |
| `TESTING.md` | E4: entry conditions E-4 (Coq allowed; remove "automatically"); qualifiers `{m, c, mm, i, cb, r, s}`; one meaning (E-5). Replace "Partial evidence" with floor + `[P k/n]` + `E2+P`. Technique table replaces "beyond its class". E2: scope words runs/builds; default + P-aligned builds. "What no class covers": add the TCB rows that can never be empty. |
| `BASELINE.md` | §3 replaced by the generated CAL-001 table with sources (§3.3.2). Add the P flag vector and the fact-file hash. State that the baseline drives standing only. Add `docs/deviations.md` and `docs/architectures.md` to "Read from". |
| `METHODOLOGY.md` | §9: registration becomes signed replay and examination statements. M-7: thread-contract values; handler rule (M10). M-8: records not required below Shown (M15). Add the naming rule. |
| `SECURITY.md` | §2: add `frozen`, `drifted`, `stale`, `unchecked`; `suspended` for upstream soundness voids; transitive propagation; windows (T4). §5: the single-sanction table (§6.7). ADV-NNN mapping of Canon-C records. |
| `ARTIFACTS.md` | §2: configuration P and P-aligned; a patched Canon-C is a different subject. §3: add signed statements. §4: becomes the bill of evidence with composition errors (COMP-7). |
| `DEVIATIONS.md` | §4: update the label example to the new format (`[2 dev]` kept beside the evidence floor). |
| `REGISTRY.md` | Columns: standing, grade·visibility, name, version, evidence floor/subset, footing, SOUP, scheme, signer. Label-only rows. Sort by name or recency; no ranking. `registry dormant` rule. |
| `README.md` | Audience table: replace basis with grade and assurance; the lattice sentence; roadmap. Fix "which layer it belongs to" (line 10) to "which domain". |
| `OPEN-QUESTIONS.md` | Apply §9.1. Add §9.2. Display IDs with `Q-`. Fix the E3 "current rule". |
| `domains/*.md` | Contact per CON-1 (CMP.CRYPT entropy; PLT `none`). Mark "Canon-C already provides" as generated from the fact file (D7). Drop "nearest to the verified core" as an implied ranking. |
| `templates/classification-sheet.md` | New sections: subject and configuration; module map (evidence, qualifiers, footing, contact, resources per module); footing table from the tool; technique table; TCB table and delta; known anomalies; assumptions of use; assurance statements (signed, with separation and visibility); standing and history; profile results (generated). |
| `tools/label.schema.json` | Replace `core_reliance`, `basis` and `status` with `footing`, `assurance{ladder, separation, signer, signature}`, `visibility`, `standing`. Add `grade` (derived, read-only), `modules[]`, `e4_qualifiers`, `soup_share`, `tcb_delta`, `thread_contract`, `scope`. `scheme_version` pattern becomes `^sch[0-9]+\.[0-9]+$`. Contact enum gains `none`. |
| `tools/README.md` | Specify the fact-file generator, the footing tool, the replay recipe, the profile evaluator, and the comparison tool (dominance and the five outcomes). |
| `records/` | CLS-005 (components and grades), CLS-006 (footing, fact file, P), CLS-007 (assurance and signatures), CLS-008 (standing and sanctions), CLS-009 (comparison, profiles, versioning); CAL-001; PRF-001..005. `records/README.md` gains the CAL, PRF and ADV record types. Add the missing dated note in CLS-001 pointing to CLS-002 (its "six fields" was superseded). |

**Files consulted.**
- Canon-C:
  - `docs/verification.md` (lines 15, 67–78, 466, 477, 622–645, 704–730, 733, 850, 859, ~1036, ~1092, ~1434)
  - `docs/deviations.md` (VERIFY-021 at ~5065–5080; other records by ID)
  - `docs/status.md` (lines 14–37)
  - `docs/thread-safety.md` (lines 248, 261, 269)
  - `docs/vmacros.md` (~108–110, ~760)
  - `docs/misra-campaign.md` (line 215)
  - `core/arena.h` (lines 58–61)
  - `util/log/log.h` (lines 8, 20–26, 39–48, 90, 106, 216, 231)
  - `README.md` (lines 79–83)
  - `AI-USAGE.md`
- external-classifications: `CLASSIFICATION.md`, `TESTING.md`, `SECURITY.md`, `ARTIFACTS.md`, `DEVIATIONS.md`, `OPEN-QUESTIONS.md`, `records/CLS-004.md`, `tools/label.schema.json`.