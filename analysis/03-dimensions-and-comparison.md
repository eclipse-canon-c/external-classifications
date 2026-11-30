# The dimension space and comparison: how extensions are compared with each other and with the verified baseline

Sources read: `this repository/{README,BASELINE,METHODOLOGY,TESTING,CLASSIFICATION,OPEN-QUESTIONS,REGISTRY}.md`, `domains/README.md`, `records/CLS-001.md`, `records/CLS-002.md`, `templates/classification-sheet.md`. Canon-C facts come from `Canon-C/docs/verification.md`, `docs/status.md` and `docs/decision-families.md`, as cited inline. Nothing was written to either repository.

---

## 0. The short answer

1. **"Trust" is not a single quantity.** It is a set of separate questions:
   - How deep is the checking?
   - How much of the code does it cover?
   - Who did the checking, and can I see the evidence?
   - What must I assume on top of what Canon-C already asks me to assume?
   - Is the evidence still current?

   A single tier would mix these together. Some of the current draft already does this: `basis` combines who checked with who can see the evidence, and `E0..E4` combines technique strength, scope and a cumulative package.
2. **Keep the field types apart.** There are three kinds of field, and the scheme should say which is which:
   - **Descriptive (nominal) fields** say what the extension *is*: domain, contact, tier, concurrency model, licence, claimed targets. They have no "better" value. They decide whether two extensions are substitutes at all.
   - **Trust (ordinal) axes** say how much can be *relied on*: evidence technique and depth, scope of evidence, checker independence, evidence visibility, assumptions beyond the baseline, freshness. Each has a direction.
   - **Fitness** is *derived*, not stored. It comes from comparing the trust axes with what a particular use needs, through named **profiles**.
3. **Compare by dominance, never by score.** "A is more trustworthy than B" should mean something only when three conditions hold:
   - A and B are substitutes: same domain code, and compatible tier and contact for the reader's use.
   - The comparison is made on the overlap of what both claim (targets, configurations).
   - A is at least as good as B on every trust axis, and strictly better on at least one.

   Otherwise the honest result is **incomparable**, with a list of the axes where each one leads. Treat that as a normal, frequent result.
4. **Canon-C is a reference ruler, not the top of the scale.** Express Canon-C's own headers in the same vector. Its proved units are not uniform either:
   - `core/` is proved at ten machine models; the other units only at x86_64 (`docs/verification.md`, "Machine models"; `docs/status.md`, "Targets").
   - `queue.h` and `data/convenience/` are reviewed, not proved.
   - `algo/` and `util/` are unverified.

   "Distance from core" then becomes a precise statement: per axis, an extension is *at*, *below* or *above* the core units it relies on, plus a **list of extra assumptions** (an assumption delta). It does not become a scalar.
5. **Answer "tiers of trust" with profiles.** These are named bundles of minimum values for a use, in the style of Common Criteria protection profiles. There should be a small official set, and anyone (a company, an assessor) can define their own. A profile gives pass or fail, with the failing requirements named. It never produces a number.

---

## 1. Who wants what: the questions the scheme must answer

The axes are only worth having if they answer real questions. Inferred from the users named in the README table and the brief:

| reader | what they actually ask | axes it hits |
|---|---|---|
| Individual developer | Does it build on my target? Is it alive? Can I read it? | tier, claimed targets, freshness, licence, visibility |
| Open-source project choosing a dependency | Licence compatible? Maintained? API stable? Pulls in globals or a main loop? | licence, liveness, API stability, contact, foreign code |
| Company, commercial product | Can we ship it in a binary? Who supports it? CVE response? Supply chain? | licence and distribution, support, security response, provenance, foreign-library pin |
| Company, in-house | Fits our compilers, analysers and CI? Could we raise it ourselves? | tool equivalence (E17), configuration coverage, evidence portability |
| Safety-critical (ISO 26262, DO-178C, IEC 61508/62304, EN 50128/50716, ECSS) | Evidence depth, independence of checker, MC/DC, MISRA, configuration control, change impact, bounded resources, tool confidence, retention | evidence vector, independence, configuration, determinism and resources, traceability, records discipline, retention |
| Security-exposed (parsers, network, crypto) | Fuzzed how long? Sanitizers? CWE classes? Constant time? CVE tracking on the foreign library? | fuzzing depth, CWE coverage, side channels, advisory tracking |
| Assessor or auditor | Can I reproduce it? Can I see everything? Were predictions recorded before runs? What is trusted? | reproducibility, visibility, records discipline, assumption delta |
| Procurement comparing vendors | Which of A and B is better for *our* use? | the whole vector, read through *their* profile |
| Canon-C itself | Which extensions break if a contract changes? Which patterns should move upstream? Which residuals are replayed downstream? | pin, core reliance, replayed VERIFY-NNN residuals, reverse dependencies |
| Registry maintainers | Can the label be gamed? Does it decay visibly? | claimed scope, freshness, re-check (E16) |

What follows from this table: no single ordering serves both the safety reader and the open-source reader. The safety reader weighs independence and MC/DC; the open-source reader weighs liveness and licence. The scheme should therefore **store the vector and let profiles rank by use**.

---

## 2. The axes, enumerated and then pruned

Key to the "kind" column: **N** = nominal, **O** = ordinal, **#** = numeric, **L** = list or set. "Trust or Desc" says whether a higher value means more reliance (Trust) or the field only describes the extension (Desc).

### 2.1 What the code is (descriptive)

| # | axis | definition | measured or judged | kind | trust or desc | if omitted | if included (risk) |
|---|---|---|---|---|---|---|---|
| D1 | Domain | code from `domains/README.md` | judged (main purpose) | N | Desc | readers cannot find substitutes | read as a quality ranking between domains (CMP looks "safer" than INT) |
| D2 | Contact | pure, handle, callback, global (`CLASSIFICATION.md` §1.3) | measured from the code | N, with a *default preference* | Desc, but with consequences for trust (proof reach) | globals and callbacks hidden | the most outward value hides the pure parts (C4) |
| D3 | Platform tier and named requirements | T0..T2 plus `threads`, `posix`, … | measured (guards) | partly ordered: T0 ⊂ T1 ⊂ T2 by requirement, named requirements as a set | Desc (a match, not "better") | link failures discovered late | "T0" read as "more trustworthy"; it only means more portable |
| D4 | Claimed scope | the targets, compilers, C standards and configurations the extension *claims* to support | measured (the sheet) | L | Desc, but it **sets the denominator of every trust axis** | evidence looks equal when claims differ; easy to game (claim one target, get E2 cheaply) | none; this is essential |
| D5 | Concurrency model | keeps Canon-C's single-owner contract / restated / internally synchronised / lock-free (M-7.1) | judged from the code and the M-7.1 paragraph | N | Desc | threading changes go unnoticed | none |
| D6 | Resource behaviour | allocation: none / caller-supplied / init-only / dynamic; stack: bounded and stated / unbounded; recursion present or absent | mostly measured | N or O | Desc, a requirement for safety and real-time use | safety readers cannot filter; "no hidden allocation" alone is not enough for MISRA Dir 4.12 or ISO 26262 freedom-from-interference arguments | none if stated per module |
| D7 | Timing | unbounded / bounded and documented / WCET analysed | judged or measured | O | Trust for real-time use | RTOS and automotive readers get nothing | false precision if WCET is quoted without hardware |
| D8 | Foreign code share | the foreign libraries, their versions, their share of lines or functions, and whether each is behind one adapter (M-6.1) | measured | L and # | Desc, decisive for trust | a 50-line adapter over 200k lines of an unverified library looks like a "small extension" | none |
| D9 | Licence and distribution terms | SPDX expression or proprietary; copyleft reach (M-6.7, F2) | measured | N | Desc, a hard gate for companies | legal blockers found after integration | read as a quality signal |
| D10 | AI-generated share | disclosed per M-3.4 and L2 | declared | N | Desc | disclosure obligations missed | read as lower quality without evidence |

### 2.2 How strongly it is checked (trust)

| # | axis | definition | measured or judged | kind | if omitted | if included (risk) |
|---|---|---|---|---|---|---|
| T1 | Evidence class | E0..E4, cumulative (`TESTING.md`) | measured | O (a chain) | no headline | **mixes three things** (see §3.1); a proved library without MISRA reads E2 |
| T2 | Technique vector | for each technique, done and at what strength: tests; sanitizers; fuzzing (duration and corpus); static analysis; CERT C; MISRA; MC/DC figure; Eva (abstract interpretation, no run-time errors); WP absence of run-time errors; WP functional contracts; Coq; model checking (CBMC, TLA+); TSan or stress; CompCert build; MetAcsl or Aorai rules | measured | vector of O/# | "beyond its class" stays prose, so it cannot be compared | a long vector; readers need the headline (T1) as well |
| T3 | Specification strength (what is proved) | none / no run-time errors only / partial functional / full functional against a stated model; were the contracts reviewed and the WP smoke tests clean? | judged, with mechanical help (smoke tests, vacuity checks) | O | **E4 with vacuous contracts (`ensures \true`) equals E4 with full specifications.** Canon-C itself found hypotheses that made proofs prove nothing (VERIFY-087 run 1, WP smoke tests, `docs/verification.md`) | judgment creeps in; mitigate with required smoke tests and a contract review by the checker |
| T4 | Evidence scope or fraction | share of modules, functions and goals that each technique covers: goals proved / total (Canon-C publishes 76452 / 77134, 99.12%, `docs/verification.md` table 1), MC/DC %, functions tested | measured | # per technique | E4 at 60% proved with 40% "named" looks the same as 99%; E7 (partial E4) has no expression | numbers invite averaging and scoring; show them as figures, never combined |
| T5 | Target coverage of evidence | for each technique, the targets, machine models and compilers it ran on, against the claimed scope (D4) | measured | coverage matrix | E2 on x86-64 and E2 on Cortex-M0+ look the same (C8); one-model E4 versus `core/`'s ten (E9) | a big matrix; summarise as "n of m claimed targets" per technique |
| T6 | Configuration coverage | the macro configurations built, tested and proved (`CANON_NO_GNU_EXTENSIONS`, `FORCE_FALLBACK`, `CANON_LIFETIME_DEBUG`, `CANON_NO_REQUIRE`; the extension's own) | measured | L | a proof holds in a configuration the product does not use (B8, M11) | none |
| T7 | Concurrency evidence | none / TSan on tests / stress / model checked / memory-model proof (E12) | measured | O | `EXE.*` compared only on tests | none |
| T8 | Security evidence | fuzzing hours, corpus and coverage; CWE classes checked; constant-time method (E4, E13, S3) | mixed | vector | security-exposed readers get "fuzzed" with no meaning | none |
| T9 | Records discipline | records kept; predictions written before runs; outcomes pinned (M-8) | measured (dates, git order) | O: none / records / predicted and scored / predicted, scored and audited | the strongest anti-self-deception feature in Canon-C does not transfer | none |
| T10 | Traceability | requirement to test, test to proof, gap to disposition (Canon-C's MCDC-NNN, `docs/decision-families.md`) | measured | O | safety readers must rebuild it themselves | none |

### 2.3 Who checked, and can I see it (trust)

| # | axis | definition | kind | if omitted | if included (risk) |
|---|---|---|---|---|---|
| A1 | Checker independence | `self` (author) < `peer` (same organisation, not an author) < `external` (another organisation: customer, contractor, this registry) < `accredited` (an assessor working under a recognised scheme). The relation to standards: ISO 26262-2 confirmation measures use I0..I3, DO-178C tables carry "with independence" | O | **G11 and C12**: a colleague down the corridor and a TÜV or exida assessor both read `independent` | readers equate `accredited` with certification; say explicitly that it is not |
| A2 | Evidence visibility | private / shared on request / shared under agreement / public | O (for the reader's ability to re-check) | `registry` combines A1 and A2: public evidence *and* this repository's check | none; it lets a public but self-checked label be stated honestly. Canon-C itself is exactly that: checked by its own maintainers, with public records |
| A3 | Checker competence | none stated / stated experience / accredited | O, judged | safety readers cannot weigh it | difficult to verify; keep it in the sheet only |
| A4 | Reproducibility | can a third party re-run the runs from the sources: no / with the owner's infrastructure / with public tools / bit-for-bit | O | "automated" CI on a private farm cannot be re-checked | none |

### 2.4 Relation to the verified core (trust)

| # | axis | definition | kind | if omitted | if included (risk) |
|---|---|---|---|---|---|
| R1 | Core reliance | verified-only / reviewed / mixed (`CLASSIFICATION.md` §1.5) | O | the defining link to Canon-C disappears | `mixed` covers one `util/` include and fifty alike (C2). Recommend: keep the value, and add the **list of non-unit headers reached** to the sheet |
| R2 | Inherited residuals | the Canon-C VERIFY-NNN residuals the extension's proofs replay or depend on | L | an E4 extension silently relies on a goal Canon-C left unproved | none |
| R3 | **Assumption delta (TCB delta)** | everything a reader must trust *beyond* what Canon-C already trusts. Canon-C's trusted base is listed in `docs/verification.md`, "Trusted, not proved": the Frama-C kernel, WP, Why3, provers, `gcc -E`, Frama-C's libc specifications, and three project axioms (VERIFY-017, VERIFY-031). The extension adds: new axioms and trusted function specifications; foreign code (D8); new globals (M-7.2); concurrency assumptions; replacement tools (E17); hardware behaviour | L (+ count) | no honest "distance from core"; F5's "named, not adopted" has no home | none; this is the core of baseline comparison |
| R4 | Composition depth | the extensions built on, and the weakest label in the chain (M1, `CLASSIFICATION.md` §4) | L | weakest-link inheritance is invisible | none |

### 2.5 Over time (trust)

| # | axis | definition | kind | if omitted | if included (risk) |
|---|---|---|---|---|---|
| F1 | Evidence freshness | date of the last passing run of each technique; the label's "as of" date | # (date) | labels age silently (G5, E16) | none |
| F2 | Pin distance | how far the extension's Canon-C pin is behind this repository's baseline (commits or releases), and whether contracts it uses changed in between (B3, B5) | # and a flag | two entries at different pins compared as equals | none |
| F3 | Foreign-library currency | pinned version against the latest release; known advisories against the pin (F4) | # and L | a known CVE behind a clean label | requires tracking; mark "not tracked" if absent |
| F4 | Maintenance liveness | last commit, response to issues, number of maintainers (bus factor) | # | open-source readers' first question goes unanswered | gameable, noisy; keep it in the sheet and out of trust profiles except "production" |
| F5 | API stability | experimental / versioned (semver) / frozen (C9). Canon-C freezes modules by release (B2) | O | builders cannot plan | none |
| F6 | Operational history | deployment and field defect record (IEC 61508 "proven in use", route 2S) | judged | a legitimate route for safety arguments goes missing | unverifiable claims; allow it only with evidence and at A1 ≥ external |
| F7 | Supply chain and provenance | sources pinned by hash, signed releases, SBOM, reproducible build (SLSA-like) | O | commercial and security readers lack it | none |

### 2.6 Conformance (trust, narrow)

| # | axis | definition | kind | note |
|---|---|---|---|---|
| C1 | Methodology conformance | the M-rules met and the departures named | measured count plus list | already E1; the departure list matters more than the count |
| C2 | Coding standard | MISRA C:2012 / 2023 / CERT C / AUTOSAR C (S4) | N plus O (findings open or argued) | which standard is nominal; compliance is ordinal |

### 2.7 Pruning: what goes where

The test for promoting an axis to the **label**: it is measured, it is short, and comparing two extensions is wrong without it.

- **Label (headline):** domain (D1), evidence class (T1, with a scope marker), contact (D2), tier (D3), core reliance (R1), pin (F2), checker independence (A1), evidence visibility (A2), "as of" date (F1).
- **Sheet (full vector, structured, comparable):** T2–T10, D4–D10, A3–A4, R2–R4, F3–F7, C1–C2. Turn "beyond its class" and "not checked" from prose into **tables with fixed columns** so that tools and readers can compare them.
- **Derived (never stored as a field):** profiles met; comparison results; distance from the core.
- **Dropped as axes, kept as notes:** "popularity" and download counts (not evidence); "quality" in general (not an axis). Safety suitability (C10) is not a field; it is a profile, and every profile carries the disclaimer that it is not a certification.

---

## 3. What is wrong with the current fields, for comparison purposes

### 3.1 `E0..E4` combines three things

E-class is a **chain of cumulative packages**: E4 requires all of E3, including MISRA and MC/DC. That is useful as a *lower bound* (EAL-style: "at least this whole package"). It causes three problems:

1. **Technique strength is lost.** A `CMP.CRYPT` library with full WP functional proofs but no MISRA run is E2. A MISRA-clean, MC/DC-covered but unproved one is E3. A reader of the labels alone ranks the second above the first. For a security reader that is the wrong order.
2. **Scope is lost.** E4 requires the *whole* extension (E7), so a typical extension with a proved core and unproved adapters is E3. Nothing in the label shows that its core is proved.
3. **Depth within a class is lost.** "Fuzzed" means a minute or a month (E4); "MC/DC figure" means 40% or 100% (E5); "E4" means 60% or 99% of goals proved (T4).

**Recommendation.** Keep E-class as the headline lower bound; it answers "how much of the standard package". Add three things:

- **A scope marker in the label**: `E3[E4:2/5]` means the whole extension holds at E3 and 2 of its 5 modules hold at E4. This answers E7 without inflating the headline.
- **The technique vector (T2) with figures (T4) in the sheet**, replacing the prose "beyond its class".
- **Specification strength (T3)** as a required E4 sub-field: `rte-only`, `partial`, or `functional`. Require WP smoke tests (vacuity checks) at E4. Canon-C's own experience is that unchecked hypotheses can make proofs empty (`docs/verification.md`, VERIFY-087 run 1).

A tracks model (SLSA v1 style: one ladder per track, such as a testing track, an analysis track and a proof track) was considered as an alternative to the single chain. It reads more honestly but loses the simple headline. A vector in the sheet with a chain in the label keeps both.

### 3.2 `basis` combines independence with visibility

`self / independent / registry` covers two orders at once:

- **who checked**: author → other team → other organisation → accredited assessor;
- **who can see the evidence**: private → shared → public.

`registry` is "external checker and public evidence". The combinations the current values cannot express all occur in practice:

| combination | example |
|---|---|
| checked by the authors, evidence public | Canon-C itself; most open-source projects not registered here |
| accredited assessor, evidence private | a commercial RTOS adapter assessed by an external assessor |
| another team in the same company, evidence shared under NDA | an in-house library used by a sister division |

`CLASSIFICATION.md` §1.7 says "a self or independent label is not lower than a registry one in any field". That is true of the *evidence* fields. It is not true of reliance: who checked *is* a trust axis, and the scheme should say so plainly rather than imply that basis has no order.

**Recommendation.** Split `basis` into two fields:

- `checked: self | peer | external | accredited`
- `evidence: private | shared | public`

Keep `registry` as a *flag* meaning "checked by this repository's reviewers": that is `external` + `public` + listed. This answers C12 and G11 and makes G10 easy: list any label with `evidence: shared` or `public`, marked by its checker.

### 3.3 Contact and tier are not trust orders

`global` over `callback` over `handle` over `pure` is an *outwardness* order used to pick the label's value. It is not "less trustworthy". A `global` extension that names its globals per M-7.2 may be perfectly reliable. These fields decide **substitutability and fit**, and profiles may require a ceiling (for example "contact ≤ handle"). The scheme should say that contact and tier never count towards "more trustworthy".

### 3.4 Evidence is relative to claims, and that is the main gaming route

Every E-class requirement is stated relative to "every compiler, system and target the extension claims" (`TESTING.md`, E2). An extension that claims one compiler on x86-64 Linux reaches E2 far more cheaply than one that claims twenty targets. Two labels at E2 are then not comparable.

**Recommendation.** The claimed scope (D4) must be in the sheet in a fixed shape. **Comparisons are made only on the overlap of the two claimed scopes with the reader's needs.** A short claimed-scope summary may deserve a place in the label, for example `{x86-64, cortex-m4}`; this is C8, and I would accept it in the long form of the label.

---

## 4. The baseline in the same vector

Canon-C is not uniform, so "as good as the core" needs per-axis meaning. Canon-C's own headers, in the proposed vector (facts from `BASELINE.md` §3 and `docs/status.md`):

| axis | `core/` units | other proved units (`semantics/`, `data/`) | `queue.h`, `data/convenience/` | `algo/`, `util/` |
|---|---|---|---|---|
| technique strength | WP functional + no run-time errors; Eva; MetAcsl; MC/DC; MISRA; CERT | same, without MetAcsl everywhere | review; tests, fuzzing, sanitizers (VERIFY-053) | tests |
| spec strength | functional (reviewed in VERIFY records) | functional | — | — |
| proof scope | about 99% of goals, every residual named (`docs/verification.md`) | same | 0 | 0 |
| proof machine models | 10 | 1 (x86_64) | — | — |
| test targets | the full table in `docs/status.md` | same | same | same |
| checked | self (Canon-C maintainers) | self | self | self |
| evidence | public | public | public | public |
| records discipline | predicted and scored | predicted and scored | predicted and scored | predicted and scored |
| assumption base | the "Trusted, not proved" list in `docs/verification.md` | same | plus the heap and libc | plus libc and the OS |

This makes three things possible.

**"Distance from core" defined honestly.** Take the Canon-C units an extension reaches (from the include check) as its **reference row**. That is the minimum the extension inherits, not the best row in Canon-C. For each trust axis, mark the extension:

- **=** at the reference;
- **<** below it, with by how much (for example "proved at 1 of the 10 models its `core/` dependencies are proved at");
- **>** above it, which is possible: proofs at more models than a `data/` unit, a qualified MISRA checker, a CompCert-built product, functional specifications where Canon-C has only absence of run-time errors;
- **n/a**.

Then list the **assumption delta (R3)**: every new axiom, trusted function specification, foreign library, global, concurrency assumption and replacement tool. Report the **count and the list**, never a weighted distance.

**"At core level" becomes a precise named profile** (see §6, `core-equivalent`): E4 with `functional` specifications, the same toolchain and configuration flags as Canon-C (B8), proofs at least at the reference row's machine models, every residual named, Canon-C VERIFY-NNN residuals cited, an empty or fully argued assumption delta, records predicted and scored, and `evidence: public` or `shared` with `checked ≥ self`. The same independence as Canon-C has today is self.

**Canon-C changes become visible.** When Canon-C proves a new unit or drops one, every extension's reference row moves. B6's "recompute core reliance" generalises to "recompute the baseline row".

---

## 5. Comparing extensions with each other

### 5.1 Options considered

| option | what it is | why it is tempting | why it fails or succeeds |
|---|---|---|---|
| **A. One total-order tier** (Gold, Silver, Bronze, or T-levels) | collapse everything into one rank | easy to read and to show as a badge | Forces weights between incommensurable axes (is MC/DC worth more than an external checker?). Hides which axis carried the rank. Different readers need different orders (§1). **Reject** as the comparison mechanism. E-class already is such a chain *for evidence only*, which is acceptable because it is a lower bound of one kind of thing. |
| **B. Numeric score** (0–100, or OpenSSF-Scorecard style 0–10) | weighted sum | sortable; marketing-friendly | **Compensation**: lots of tests "buy back" no proof. Arbitrary weights become policy without a record. Goodhart's law: authors optimise the weights. **False precision**: 73 against 71 means nothing. Averaging across domains is meaningless. It decays invisibly. A number reads like a certification and creates liability exposure for the registry. Scorecard's aggregate is widely criticised for these exact reasons, while its individual checks remain useful. **Reject absolutely**, including "internal" scores in `REGISTRY.md`. |
| **C. Vector of independent ordinal axes, compared by dominance** (a product partial order) | A ⪰ B iff A ≥ B on every trust axis | honest; no weights; mathematically clean | Many pairs come out incomparable. That is the truth, not a defect. Needs good presentation (§5.3). **Adopt** as the definition of "more trustworthy". |
| **D. Per-module labels** | each module classified, and the extension label derived | reflects reality: proved core, tested adapters | More labels, more maintenance. **Adopt in the sheet**; keep one extension label as the *minimum* (weakest link), plus the scope marker `E3[E4:2/5]`. Resolves C4 (contact per module) and E7. |
| **E. Profiles** | a named set of minimum values per axis for a use | answers "is it good enough *for me*"; no weights; the reader's own priorities | Profile sprawl; a profile read as a certification. **Adopt**: a small official set by record, user-defined profiles allowed, results always pass or fail with the failed requirements listed. |
| **F. Distance from core** | a scalar measure of how far from Canon-C | intuitive | As a scalar, it is a score in disguise. **Adopt only as §4's per-axis =/</> row plus the assumption-delta list.** |
| **G. Lexicographic order** (first by evidence, then independence, …) | a total order without weights | sortable | Still imposes one reader's priorities; a tiny gain on the first key outweighs anything later. Acceptable only *inside* a profile as a tie-break the profile names. |
| **H. Pairwise expert judgment** | an assessor compares A and B for a use | captures context | Not reproducible. Allow it as an `accredited` or `external` statement in a comparison record. It is never a field. |

### 5.2 What "A is more trustworthy than B" may legitimately mean

Define it in four steps.

**Step 1, comparability gate.** A and B are *substitutes for use U*:
- same domain code, or both in U's acceptable set;
- tier requirements each satisfiable on U's platform;
- contact within U's ceiling;
- licence acceptable to U.

If this fails: **not comparable**. Do not show a trust comparison.

**Step 2, common scope.** Restrict every coverage axis (T4, T5, T6) to the overlap of A's claims, B's claims and U's targets and configurations. A's evidence on targets U does not use does not count.

**Step 3, dominance.** On the trust axes U cares about (all of them by default; a profile may narrow the set):
- A ⪰ B if A ≥ B on each axis **and** A's assumption delta ⊆ B's (or each of A's extra assumptions is argued at least as strongly);
- strict if, in addition, at least one axis is strictly better.

**Step 4, outcome.** Exactly one of:
- **A dominates B**;
- **B dominates A**;
- **equivalent**;
- **incomparable**, listing the axes where A leads and the axes where B leads, for example "A: proved, functional specs; B: external checker, 6 more targets, fresher";
- **not comparable** (failed Step 1).

Under this definition the following are *not* legitimate meanings, and the scheme should say so:

- "more popular";
- "higher E-class" alone, because of the claimed-scope problem in §3.4;
- "reviewed by the registry" alone, because that is a fact about the checker and visibility, not the evidence;
- "nearer to Canon-C" across domains, because a CMP library will always be "nearer" than an INT one and that says nothing about either's quality.

Comparing *across* domains is allowed only for descriptive purposes ("these are the proved extensions"), never as a ranking.

### 5.3 Presenting comparisons without false precision

- **A table, not a chart.** One row per axis, one column per extension. Each cell holds the value (an ordinal word or the actual figure with its denominator, such as `MC/DC 87% (412/474)`). A last column holds the dominance symbol: `>`, `<`, `=`, `≠` (incomparable) or `—` (n/a). No totals row.
- **No radar or spider charts.** Their area reads as a score and depends on the order of the axes.
- **Show the denominator** on every figure: proved goals out of total, targets out of claimed, the date of the run.
- **Show the basis on every cell where it differs**: a value checked by the authors and a value checked externally are not the same claim.
- **Coarse bands for figures when ranking.** For example, MC/DC in bands of 0, <80%, 80–<100% with misses explained, and 100%. Inside a band, report "equal".
- **Always end with the assumption-delta lists, side by side.** This is the part readers forget, and it is often where the real difference lies (a foreign library, a new global, a trusted axiom).
- **The "as of" date for each extension in the header.** A comparison of a label from 2026-11 with one from 2025-02 carries a staleness warning.
- **Profile results as checklists** ("passes `safety-candidate` except: MC/DC 87% < 100% required"), never as percentages of the profile met.

---

## 6. Tiers of trust: profiles

Trust is relative to a use, so "tiers of trust" should be **profiles**: named, versioned (by CLS record) sets of minimum values. Each one is evaluated as pass or fail, with the failed requirements named. They are cumulative only where that is stated.

A proposed official set. The names are illustrative; each would be a CLS record.

| profile | for | minimum requirements (sketch) |
|---|---|---|
| `listed` | discovery, work in progress | E0 |
| `conformant` | build on it at your own risk | E1; no unnamed methodology departures; core reliance measured |
| `production` | general software, OSS and commercial | E2 on ≥ 2 compilers; claimed scope stated; sanitizers; fuzzing on every parser (with a stated duration); API `versioned`; evidence fresh within N months; pin distance within one Canon-C release; foreign library pinned, with advisories tracked; licence and distribution stated |
| `security-exposed` | parsers, network, crypto | `production` + fuzzing ≥ stated hours with coverage reported; CERT C and CWE classes listed; constant-time method named for `CMP.CRYPT`; supply chain at least sources pinned by hash and an SBOM |
| `safety-candidate` | input to an ISO 26262 / IEC 61508 / DO-178C argument, explicitly **not a certification** | E3; MISRA with every finding argued; MC/DC 100% or each miss explained; `checked ≥ external`; `evidence ≥ shared`; records predicted and scored; resource behaviour stated (D6); timing at least bounded and documented; configuration coverage includes the product configuration; contact ≤ `handle` or the boundary stated; retention stated (E18); tool replacements documented (E17) |
| `proved` | formally verified code | E4 (or E3 with E4 modules, stated by scope); specification strength ≥ `partial`; smoke tests clean; every residual named; Canon-C residuals cited |
| `core-equivalent` | as Canon-C's own proved units | `proved` + specifications `functional` + Canon-C's toolchain *and* configuration flags (B8) + machine models ≥ the reference row + empty or fully argued assumption delta + records predicted and scored + `evidence: public` |

Properties of profiles:

- **They do not form a single chain.** `security-exposed` and `safety-candidate` are incomparable, and `proved` does not imply `production` (a proved library may be experimental). A label may meet several.
- **User-defined profiles are encouraged.** A company writes `acme-asil-b` in its own quality system with the same syntax. This answers L6 and what people want: each reader supplies their own priorities. The registry can evaluate any published profile against any listed label.
- **The disclaimer is part of every profile** ("meeting a profile is not a claim under any standard"). This keeps S1 and C10 safe while still giving safety readers what they need.
- **Mapping to standards (S1) is done as non-normative profile notes**, for example "this profile's MC/DC requirement corresponds to the DO-178C Level A objective". The profile does not claim the objective is met.

---

## 7. Failure modes the design must withstand

| failure | how it arises | defence |
|---|---|---|
| Claim narrowing | claim one target to reach E2 cheaply | claimed scope in a fixed shape; comparisons on the overlap; profiles require minimum claims |
| Module splitting | split the proved part into its own "extension" to show E4 | allowed and honest, provided the composition rule (§4 of `CLASSIFICATION.md`) carries the weakest link upward and the user-facing package shows the scope marker |
| Vacuous proofs | weak contracts proved | specification strength (T3); smoke tests at E4; contract review by the checker |
| Stale labels | evidence ages | "as of" date in the label; freshness requirements in profiles; G5's stale marker |
| Basis laundering | a self label shown next to registry ones | basis split into `checked` and `evidence`, always shown (G12) |
| Score creep | someone builds a ranking site from the vector | publish dominance and profile tooling first, so the honest comparison is also the easiest one to use |
| Cross-domain ranking | "CMP is safer than ENV" | the comparability gate in §5.2 |
| Foreign-code eclipse | a thin adapter over a large unverified library | foreign code share (D8) and the assumption delta (R3) are shown in every comparison |
| Baseline drift | Canon-C proves or unproves a unit | baseline row recomputed per §4 at every move of the pin |

---

## 8. Recommendations, mapped to open questions

1. **Adopt the three-kind model** (descriptive / trust / derived) explicitly in `CLASSIFICATION.md`. State that contact, tier, domain and licence never count towards "more trustworthy". (C10, D1)
2. **Split `basis`** into `checked: self | peer | external | accredited` and `evidence: private | shared | public`, with `registry` as a flag. (C12, G10, G11, G12)
3. **Keep E0..E4 as the headline lower bound.** Add a module scope marker `E3[E4:k/n]`, a required specification-strength sub-field and smoke tests at E4, and replace the prose "beyond its class" with a fixed technique vector that carries figures and denominators. (E5, E7, E8 as vector entries without raising E4, E9, E10, E11, E12, E13)
4. **Make claimed scope a fixed-shape sheet section**, compare only on overlaps, and consider a short target set in the long form of the label. (C8, E1, E3)
5. **Express Canon-C itself in the vector** as the baseline rows (§4), computed from the include check. Define "distance from core" as the per-axis =/</> row plus the assumption-delta list. Add a "Trusted beyond Canon-C" section to the sheet. (C2: list the non-unit headers; B6, B8, F5)
6. **Define "more trustworthy" as dominance after the comparability gate** (§5.2). Publish the four outcomes (dominates, equivalent, incomparable with leads listed, not comparable) and the table format of §5.3. **Forbid numeric scores** by record. (R6)
7. **Answer "tiers of trust" with profiles**: a small official set by CLS record, user-defined profiles allowed, pass or fail with reasons, each carrying the not-a-certification statement, and standards mapping as non-normative notes. (S1, S2, C10)
8. **Add freshness to the label** (an "as of" date) and pin distance to the sheet. Let profiles, not the label, decide what counts as stale. (B3, G5, E16)
9. **Make per-module rows mandatory in the sheet** (evidence, contact, resource behaviour), with the extension label as the weakest-link summary. (C4, E7)
10. **Add descriptive axes for safety and real-time readers** in the sheet: resource behaviour (allocation, stack, recursion), timing, configuration coverage, traceability, records discipline, reproducibility, supply chain, API stability, operational history. Keep them out of the label. (C9, M11, E18, F4)

A possible long form of the label after these changes, for shape only (an invented extension):

```
fixq — CMP.NUM · E3[E4:2/5, spec:functional] · pure · T0 · verified-only · Canon-C @ 64cb151 · checked:external · evidence:shared · as of 2026-11-30
```

The short form, for badges, drops the bracket and the date only if a link to the sheet goes with it.

**The scheme's one-line answer to "how do we classify things against each other":** store a vector, read it through a profile, compare by dominance on what both claim, and show the extra assumptions beside every comparison. Never add the axes up.