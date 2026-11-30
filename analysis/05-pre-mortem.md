# Pre-mortem: how the external-classifications scheme fails by 2031

This is a red-team review. It assumes the scheme was adopted as drafted on 2026-11-30 (CLS-001..003, baseline Canon-C `64cb151`). Each failure below is a plausible story from five years on. For each one I give:
- likelihood: **H** (expected), **M** (plausible), **L** (rare)
- impact: **H** (wrong decisions in products, or trust in the scheme or Canon-C lost), **M** (confusion or rework), **L** (cosmetic)
- the place in the current draft that lets it happen
- the design choice to make now, with rule text where possible

Failures are ranked by likelihood × impact. Weight goes to the ones that cannot be repaired later, because by then labels will already exist in the wild.

Repository paths are relative to `this repository`. Canon-C paths are relative to `Canon-C`.

---

## Tier 1: structural failures. Fix these before the first label exists.

### 1. The label is not bound to a version of the extension, so labels go stale without anyone noticing
- **Story.** `fixq — CMP.NUM · E3 · pure · T0 · verified-only · Canon-C @ 64cb151 · independent` sits in a README for three years. Over that time fixq gains a thread pool, a global cache and a `.c` file. The label still reads `pure`, `E3`.
- **Likelihood H. Impact H.**
- **Root.** The label pins the Canon-C commit but not the extension's own version. The extension commit appears only in the sheet ("Commit classified", `templates/classification-sheet.md`). `CLASSIFICATION.md` §3 only re-pins when *Canon-C* moves. Nothing says a label lapses when the *extension* changes. This is also how a concurrency contract changes silently (failure 9).
- **Design now.** Make the extension version part of the label, and give every label a date.
  > `<name> <version|commit> — … · Canon-C @ <commit> · <basis> · <scheme> · <date>`
  > Rule: "A label describes exactly one commit of the extension. Any other commit, including a later release, carries no label until its automated runs have passed at that commit and the sheet is re-issued. A label shown without its extension version is not a label under this scheme."
- Add a **freshness rule**: "A label older than 12 months, or whose Canon-C pin is more than one baseline record behind `BASELINE.md`, is shown as `(stale)`." This answers B3 and G5 mechanically.

### 2. "E4" gets marketed as a quality score, and labels get compared as a total order
- **Story.** A vendor's slide says "Canon-C E4 certified". A procurement spreadsheet ranks suppliers by E-number. Two different "E4"s get treated as equal:
  - an E4 crypto extension that proves memory safety but nothing about constant time (E13)
  - an E4 numerics extension whose contracts say almost nothing (failure 3)

  Meanwhile an E2 extension with full proofs but no MSVC run ranks below an E3 with no proofs at all.
- **Likelihood H. Impact H.**
- **Root.**
  - `TESTING.md` makes E0..E4 a *cumulative ladder*, so it reads as a grade.
  - `README.md` puts E in a single position that looks like a score.
  - R6 says domains are compared "only by their labels", which invites ranking across fields.
  - E7 makes partial proofs invisible ("beyond its class"), which pushes people to round up in prose.
- **Design now.**
  - **State that labels are ordered per field only, never as a whole, and never across domains.**
    > Rule: "No field orders extensions against each other except within that field, and E-classes compare only within one domain code. No total, score or ranking may be derived from a label and attributed to this scheme."
  - Make the E-class *visibly scoped*: `E4[proof: 3/5 modules]` or `E3+P` (E3 with proofs beyond the class). The other option is to split the ladder into independent axes: Build/Test/Analyse/Prove, each with its own level. Either way, partial proof shows in the label instead of being hidden or exaggerated.
  - The words "certified", "certification", "approved" and "compliant" are never used with a label (see failure 7).

### 3. Proved, but against vacuous or self-referential contracts (amplified by AI-written specs)
- **Story.** An AI assistant writes ACSL contracts that restate the implementation, such as `ensures \result == a*b+c` for `fma_q`. Or it writes contracts that hold vacuously: `requires` that cannot be satisfied, a missing `assigns`, or a loop invariant that only holds because of an unreachable path. WP proves 100% and the label says E4. The function still overflows in the cases nobody specified.
- **Likelihood H** (AI-generated proofs are the default by 2027). **Impact H.**
- **Root.** `TESTING.md` E4 checks that contracts are *proved*, never that they are *adequate*. AI disclosure (L2, M-3.4) is about licensing, not evidence. Canon-C has the same exposure, but contains it with records and human review (`docs/verification.md`, `docs/traceability.md`). The scheme copies the proof rule without that containment.
- **Design now.** Add to E4:
  > "**Contract adequacy.** (a) WP smoke tests (`-wp-smoke-tests`) run on every proved function and fail on any unreachable precondition or code. (b) Each public function's contract is traced to a stated requirement in the extension's documentation, and the trace is in the sheet. (c) A human named in the sheet, who did not write the contract, has reviewed it against that requirement. (d) Every `axiom`, `admit`, `check`-only assertion, and every specification of a function without a body (foreign-library stubs) is listed in the sheet as the extension's **trusted base**, as Canon-C lists its own (VERIFY-017, VERIFY-031, `docs/verification.md` 'Trusted, not proved')."
- Add a cross-cutting **AI provenance** rule: "Evidence is the output of tools, never of a language model. Text a model wrote (contracts, tests, residual arguments, sheets) is disclosed as such in the sheet and counts only once a human named there has reviewed it."

### 4. Proofs hold in a configuration that is not the one shipped
- **Story.**
  - The extension is proved with `CANON_CHECKED_FORCE_FALLBACK` and `CANON_BITS_FORCE_FALLBACK` set, run-time checks off, at x86_64, because that is what Canon-C proves (`docs/verification.md` §"The proved configuration", lines ~466+, ~650).
  - It ships on Cortex-M with GCC builtins and `CANON_STRICT`.
  - Canon-C's `data/` units are proved at x86_64 only. Only the ten `core/` units are proved at nine further machine models (`BASELINE.md` §3).
  - The label still reads `T0 · verified-only · E4`.
- **Likelihood H. Impact H** (this is exactly the misreading an assessor will catch, after which the whole scheme loses credibility).
- **Root.** B8 (configuration not recorded) and E9 (one machine model) are open. `verified-only` is computed per header, not per configuration or machine model.
- **Design now.**
  - **Core reliance is computed per machine model and configuration.** `verified-only` means "every header reached is proved *at the machine model(s) the extension claims*, in Canon-C's proved configuration". Otherwise the value is `verified-only@x86_64`, or it drops to `mixed`.
  - E4 rule: "The sheet states the proved configuration (flags, machine model, memory model) and every difference from each shipped configuration. A tier claimed below T2 at E4 requires a proof at a machine model of that tier, or the label reads `E4@<model>`."
  - BASELINE.md records Canon-C's proved flags (this answers B8).

### 5. "verified-only" hides the core's own residuals
- **Story.** A reader thinks `verified-only` means "built on 100% proved code". Canon-C has 682 unproved goal instances filed in `docs/deviations.md` (`docs/verification.md` line 17: 76452 of 77134, 99.12%). The draft also counts as verified-only:
  - `lifetime.h`, which is proved at a narrower scope (VERIFY-021)
  - `types.h`, `sizes.h` and `contract.h`, which are not units
  - `ownership.h` annotations (C1)
- **Likelihood M. Impact M–H.**
- **Design now.**
  - Rename the value `proved-units` rather than `verified-only`.
  - Require the sheet to list **inherited residuals**: the VERIFY-NNN records of every Canon-C residual in functions the extension calls. The include check can compute this mechanically once E2 (shared tooling) is answered "yes".
  - Make E2 (one shared include-check script, pinned with the baseline) a hard requirement. A computed field that each extension computes its own way is gameable.

### 6. Self-assessed labels are read as reviewed (basis gets dropped in transit)
- **Story.**
  - Badges and slide decks show `CMP.NUM · E3` without `· self`.
  - Aggregators scrape READMEs.
  - "Classified under eclipse-canon-c/external-classifications" sounds like an Eclipse endorsement.
  - An `independent` label whose checker is "withheld" turns out to have been a colleague one desk over (G11).
- **Likelihood H. Impact H.**
- **Root.** G11 and G12 are open. Basis is the *last* field, so it is the first to get truncated. `CLASSIFICATION.md` §1.7 says a self label "is not lower than a registry one in any field". That contradicts §4, which says "basis no stronger than", and it invites conflating basis with strength.
- **Design now.**
  - **Put basis first**: `[self] fixq 1.4.0 — …`. Rule: "Any shortened form (badge, table cell, slide) keeps the basis and the version. A form without them is not a label."
  - Fix the contradiction. Basis is a separate dimension of *who vouches*, and it is ordered for *reliance by a third party*: `self` < `independent` < `registry` (+ `assessed`; see failure 12). It is not ordered for *what is true of the code*. Say both explicitly.
  - Split `independent` into sub-values with a minimum definition:
    - `independent-team`: same organization, different reporting line
    - `independent-org`: a different legal entity
    - `assessed`: an accredited or contracted third-party assessor, named
    - Rule: "'withheld' is permitted only for `independent-team`. A checker of `independent-org` or `assessed` is named by organization."

### 7. The label is misread as certification, which creates liability
- **Story.** An ISO 26262 or IEC 62304 integrator cites "E4 · registry" in a safety case as tool-independent evidence. A field defect follows, and the registry's reviewers are named in a claim. Canon-C's own README already shows the hazardous pattern:
  - lines 77–83 carry "Production & Certification" badges such as "ISO26262 ASIL C/B — Configurable" and "IEC61508 SIL2 — Configurable"
  - the disclaimer sits below them (lines 96–106)

  Extensions will copy the badges and drop the disclaimer.
- **Likelihood M. Impact H.**
- **Regulatory context (2026–2027).**
  - The EU revised Product Liability Directive ((EU) 2024/2853) treats software as a product, for products placed on the market from 9 Dec 2026.
  - The EU Cyber Resilience Act ((EU) 2024/2847) puts due-diligence duties on manufacturers integrating third-party components. Reporting duties start Sept 2026 and the main obligations Dec 2027.
  - Labels *will* be used as due-diligence evidence. That is fine, as long as they describe observed facts and are not conformity statements. Free software outside commercial activity is largely excluded. A registry that charges fees or is run commercially might not be.
- **Design now.**
  - Rule (answers C10 and S1 in the negative for the label): "No label, badge or sheet names a safety or security standard, integrity level, SIL, ASIL, DAL or class. A sheet may contain an 'Assessor's notes' section that lists, without claiming conformity, which artefacts exist (requirements trace, MC/DC report, MISRA record, proof report, tool versions) for the integrator's own qualification."
  - Registry reviewers attest **what they observed at a commit**, using fixed attestation wording, never fitness. The registry charges no fees, so that it stays a non-commercial steward. Revisit this with Eclipse legal (G8).
  - Ask Canon-C (B7, Canon-C's decision) to retire "Configurable" standard badges, or at least never let the scheme reference them.

### 8. Evidence that cannot be reproduced or no longer exists
- **Story.**
  - The sheet links to CI runs, but GitHub Actions deletes logs and artifacts after a retention window (90 days by default).
  - Container images for Frama-C 29 / Why3 1.7.2 / Alt-Ergo 2.6.3 / Z3 4.15.2 / CVC5 1.2.1 disappear from registries, or opam pins break.
  - Commercial tool licences lapse.
  - Five years on, nobody can re-run the E4 proof, so the label is unverifiable. In-house CI evidence for `independent` labels disappears with a reorganization.
- **Likelihood H. Impact M–H.**
- **Root.** "Retained for as long as the label is given" (`TESTING.md`) has no defined form (E18 is open).
- **Design now.**
  > "Evidence is an **evidence bundle**: a content-addressed archive (hash in the sheet) of tool versions, container image digests, command lines, logs, proof session files, coverage and MISRA reports, made at the labelled commit. For `registry`, it is published to an archival store with a persistent identifier; for others, the owner retains it. A label whose bundle cannot be produced on request is lowered to E0."
  - Prefer signed build provenance (in-toto/SLSA-style attestations) so that a bundle cannot be fabricated after the fact.
  - Pin by **image digest**, not by tag.

### 9. An extension silently changes the concurrency or global-state contract
- **Story.** An `EXE.ASYNC` extension starts handing Canon-C objects across threads without a happens-before edge, or sets `canon_contract_handler` from a worker thread. Canon-C's contract is single-owner and has one global, set before threads start (`docs/thread-safety.md`, `BASELINE.md` §4). The label's `contact` field says `callback` and says nothing about threads. ThreadSanitizer at E3 sees only the interleavings the tests run (E12).
- **Likelihood M. Impact H** (data races in safety-critical code).
- **Design now.**
  - Add a **thread contract value**, either as an eighth field or a contact suffix:
    - `st`: keeps Canon-C's contract unchanged
    - `rs`: restates it, and the sheet contains the M-7.1 paragraph
    - `gh`: sets or replaces the contract handler (M10). Answer M10 as "never, except an extension in class PLT that exists for it".
  - Rule: "A change of contact or thread contract between two versions is a breaking change. The new label cannot be issued as an update of the old one; its History row says so."

### 10. Scheme versions break old labels, and forks of the scheme reuse the vocabulary
- **Story.**
  - CLS-017 redefines E3 (adds MC/DC thresholds). Older E3 labels now mean something different from new ones, and readers cannot tell which is which, because the scheme version lives only in the sheet (`CLASSIFICATION.md` §5).
  - Because the scheme text is MIT/CC0 (CLS-003), a vendor publishes "Canon-C classes v2" with a weaker E4 and the same names.
- **Likelihood H** (the scheme will change). **Impact M.**
- **Design now.**
  - The **scheme version is in the label** (`· S3` = the scheme as of CLS-00N).
  - Rule: "Values are never redefined in place. A change that narrows or widens a value's meaning creates a new value or a new scheme major version; the old value keeps its old meaning for labels that cite the old version." This is the same discipline as Canon-C's frozen modules (`CONTRIBUTING.md` §"Frozen Modules (v1.2.0)").
  - The licence cannot stop forks. The defence is a **name**: ask the Eclipse Foundation (G8, L3) whether the label format and class names may be used under the project's trademark guidelines. At minimum, rule that a conforming label must cite the scheme's canonical repository plus the scheme version.

---

## Tier 2: likely operational failures. Decide these before the registry opens.

### 11. Gaming through narrow claims, pin-everything and over-splitting
- **Narrow claims.**
  - **Story.** E2 requires testing only "every compiler, system and target the extension claims". An author claims GCC on x86-64 Linux, earns E2/E3, and markets the library as "portable".
  - **Likelihood H. Impact M.**
  - **Design now.** Put a claim-scope qualifier in the label: `E3{1c/1t}` (compilers/targets). Alternatively, rule that the README's portability statements must not exceed the sheet's claims, or the label is void.
- **Pin-everything.**
  - **Story.** M-8.3 lets failures be pinned, and an extension pins 40% of its tests or MISRA findings and is "green".
  - **Likelihood M. Impact M.**
  - **Design now.** The sheet shows counts of pinned failures, MISRA deviations, unexplained MC/DC misses and unproved goals as numbers, next to Canon-C's own (e.g. 682 residuals) for comparison. Rule: "A class whose pinned items exceed N% of its checks (proposed: 5% of tests, any un-argued MISRA rule of category Mandatory) is not reached."
- **Over-splitting.**
  - **Story.** The vendor labels the `pure` 10% of the product and markets that label for the product.
  - **Design now.** Rule: "The label of a distributed unit is the meet (worst value per field) of the labels of every module it contains. Per-module labels (C4) are shown only under the unit label."

### 12. The tool-equivalence dispute (commercial checker vs. baseline)
- **Story.**
  - Company A runs a qualified commercial MISRA checker and gets 3 findings. The registry baseline (Cppcheck's addon, which Canon-C itself calls "not a qualified checker", `README.md` ~line 101) gets 40.
  - Company B uses a vendor compiler and no ASan.
  - Both claim E3. A customer sees two E3s that mean different things, and a reviewer cannot judge the equivalence (E17 is open).
- **Likelihood H** (for commercial users). **Impact M.**
- **Design now.**
  - The tool set enters the label as a profile tag:
    - `E3/base`: the free baseline tools, re-runnable by anyone
    - `E3/alt`: replacement tools, with the sheet listing each and its delta
  - Rule: "An `/alt` label states, for each replaced tool, the baseline's result on the same commit where the baseline can run at all." Running the free baseline as well is cheap, and it gives a common floor that every reader can compare against.
  - Keep the E4 prover toolchain fixed (already in `TESTING.md`). Add: "a newer Frama-C may be used only once Canon-C has adopted it at the cited pin."

### 13. Composition across different Canon-C pins
- **Story.** A program links extension A (pinned at Canon-C `64cb151`) with extension B (pinned at a later commit where `Slice`'s layout or a contract changed). Canon-C is header-only with `static inline` functions (e.g. `core/slice.h`), so there is no link error. One Canon-C wins the include path, so one label is false for the composed program, and objects passed across the A/B boundary may disagree in layout.
- **Likelihood M** (grows with the ecosystem). **Impact H.**
- **Root.** `CLASSIFICATION.md` §4 handles nesting but not *side-by-side* composition. B2 (commit vs release tag) is open.
- **Design now.**
  - Rule: "Labels compose only at one Canon-C commit. A product combining extensions with different pins holds none of their labels until each has a label at the common pin."
  - The registry publishes a **pin matrix** showing which entries hold labels at which baseline.
  - Answer B2: pin a Canon-C *release* where one exists, so that ecosystem pins converge.

### 14. A security vulnerability in a high-tier extension
- **Story.** A registry-listed `ENV.NET` E4 TLS wrapper ships, and its wrapped foreign library has a published CVE. Separately, a timing side channel exists that E4 does not cover (E13). The registry row still says E4. Users read the registry as "safe to use".
- **Likelihood H** (over 5 years). **Impact H.**
- **Root.** F4 is open. G6 says there is "no removal mechanism". `TESTING.md` "What no class covers" is correct, but nobody reads it.
- **Design now.** Add an **entry status** separate from the label:
  - `active`
  - `advisory` (a known vulnerability or defect affects the labelled commit; linked)
  - `suspended` (the label is not to be relied on pending re-check)
  - `withdrawn`
  - `unmaintained`

  Rules:
  - "Status is shown in front of the label wherever the registry shows it."
  - "Any known vulnerability in the extension or its pinned foreign library moves the entry to `advisory` within 7 days of the registry learning of it."
  - Require a security contact and the foreign library's version in the sheet (C5) in a machine-readable form (SBOM fragment, e.g. SPDX or CycloneDX), so that CVE matching can be automated. This also directly serves CRA due diligence.

### 15. Disputes and revocation without a process
- **Story.**
  - A registry reviewer lowers an author's evidence class and the author protests publicly.
  - Later, a label is found to have been assigned on fabricated logs and there is no way to strike it.
  - Someone publicly contests a competitor's self label, and the registry is pulled into a commercial fight.
- **Likelihood M. Impact M–H.**
- **Design now.**
  - A **dispute record** type (`DSP-NNN`) with a fixed timeline: author response in 30 days, decision by a reviewer who is not the original one, one appeal to the project leads.
  - Revocation reasons are enumerated: false evidence, evidence unavailable, an unaddressed security advisory, or a change in the extension's terms that makes its evidence non-public.
  - **The registry rules only on `registry` labels.** It never issues findings about `self` or `independent` labels it did not check. This avoids defamation and competitor-warfare exposure. It may publish the *rule* that a label shown without its evidence on request is not a label under this scheme.

### 16. Conflicts of interest among reviewers
- **Story.** The only `CMP.CRYPT` reviewer maintains a competing crypto extension. Alternatively, reviewers are employed by the vendor whose extension they review. The scheme's author is also Canon-C's author, so "registry E4" for a first-party extension looks self-endorsed (G4).
- **Likelihood M. Impact M.**
- **Design now.**
  > "A reviewer declares employer, funding and any extension they maintain in the same domain code, in the entry; recuses from entries where any applies. E3 and E4 registry labels need two reviewers, at least one from a different organization than the author."
  - First-party extensions (G4) carry `first-party` in the entry and are reviewed by someone outside the core maintainers.

### 17. Single-maintainer bus factor, and the registry dying
- **Story.** The scheme author is unavailable for a year. Proposals queue up, entries go stale, and the baseline never moves past `64cb151`. Users who require "registry" labels are stuck.
- **Likelihood M–H** (the project today appears to be one human author, per `AI-USAGE.md`). **Impact H.**
- **Design now.**
  - "The registry does not accept its first entry until it has at least two maintainers with merge rights and a written succession clause."
  - "If no baseline record is made for 12 months, every registry entry shows `registry dormant`; labels remain readable but are not refreshed."
  - The Eclipse project process (G8) supplies an archive and handover path, so answer G8 "yes".
  - Make the registry's machine-readable form (R1) the source of truth, so a fork of the registry is lossless.

### 18. The registry becomes a de facto gatekeeper
- **Story.** Procurement templates say "must be listed in the Canon-C registry". Registration requires open sources (G2), so closed vendors are excluded or pressured to open-source, and complain about Eclipse favouring open competitors. Or the backlog becomes a bottleneck that the market works around with fake "registry pending" claims.
- **Likelihood M. Impact M.**
- **Design now.**
  - Answer G10 "yes, as labels only": `independent-org` and `assessed` labels may be listed with status `evidence private`, under the same row format, so that listing does not depend on licence.
  - Publish review criteria and a target turnaround.
  - Rule: "`pending` is not a label and may not be shown as one."
  - State plainly, as the README already does ("Not a gate"), that the registry is *one* basis, not a prerequisite.

---

## Tier 3: slower-burning failures that are cheap to prevent now

### 19. Domain codes do not fit new kinds of library
- **Story.** Machine-learning inference, GPU compute, Unicode, configuration formats and IPC (D2) all land in the nearest code. `ENV.HW` covers both a register-level driver and a CAN stack (D4). Codes get renamed, and old labels break.
- **Likelihood H. Impact L–M.**
- **Design now.**
  > "Codes are permanent identifiers. A code is never renamed or reused; it may be deprecated with a pointer to its successor. An unplaced library takes `<CLASS>.X-<name>` (provisional) until a record assigns a code; a provisional code is valid in a label."

  The domain is the one field that should *not* be comparable or ordered, so keep it nominal.

### 20. Forks and abandoned extensions
- **Story.** An abandoned extension's fork keeps the name and the label. Two "fixq" packages carry contradictory labels. An abandoned extension's label at an old pin keeps being cited.
- **Likelihood H. Impact M.**
- **Design now.**
  > "A label is bound to the repository identity (URL or owner-declared namespace) and commit. A fork has no label until classified; it may cite its parent's sheet as prior evidence. An extension with no commit or re-check for 24 months is `unmaintained`."

  Answer M6 by having the registry allocate prefixes, so that two forks cannot both claim the original prefix in the registry.

### 21. Trademark and name misuse
- **Story.** "canon-net", "Canon-C Secure", "Eclipse-verified". The name reads as endorsement (L3).
- **Likelihood H. Impact M.**
- **Design now.**
  - Rule: "Extension names do not begin with `canon`, `canon-c` or `eclipse`, and do not contain them as a word."
  - "The only permitted phrasing is '<name> is classified under the Canon-C extension scheme: <full label>'."
  - Check the Eclipse Foundation's trademark guidelines through G8 before the first registry entry.

### 22. Changes in Canon-C itself redefine the baseline
- **Story.**
  - Canon-C adopts Frama-C 30, changes its memory model, drops a unit, renumbers VERIFY records, or moves organization.
  - `BASELINE.md` is hand-read (B4), so it drifts.
  - An E4 label "on the same toolchain as the core" now cites a toolchain Canon-C no longer runs.
- **Likelihood H. Impact M.**
- **Design now.**
  - Answer B4 "generate it": `BASELINE.md` is produced by a script from Canon-C's records at the pin, and the script's output hash is recorded in the baseline record.
  - Rule: "A label cites Canon-C by full commit in its bundle. VERIFY-NNN references are by Canon-C commit too."
  - Keep a mirror of the pinned Canon-C tree in the evidence bundle (failure 8).

### 23. AI-generated volume overwhelms review
- **Story.** In 2029, agents mass-produce extensions with sheets, records, contracts and "pre-registered predictions" that are complete in form but not in substance. Reviewers, also using AI, rubber-stamp them.
- **Likelihood H. Impact M–H.**
- **Design now.**
  - Combine failure 3's rule with: "A registry review is performed and signed by a named human reviewer; the reviewer states which checks they re-ran themselves from the evidence bundle."
  - Require at least one check from the bundle to be **re-executed by the registry** (E16), not just read: at minimum the include check and the proof replay.

### 24. Regional regulation diverges
- **Story.** CRA, product liability, and US or other regimes (SBOM mandates, FDA cybersecurity expectations for medical devices) each want different artefacts. The scheme tries to map them all and drifts into certification.
- **Likelihood M. Impact M.**
- **Design now.** Commit the scheme to **producing evidence and describing it in machine-readable form**, and never to interpreting regulation. A regulation mapping, if anyone writes one, lives outside the label, carries its own disclaimer, and is versioned separately (answers S1 and S2 as "notes, never claims").

---

## What the pre-mortem implies for "tiers of trust" and for comparing extensions

Almost every high-ranked failure comes from one of four conflations. The structural fix is to keep these apart in the label itself.

1. **What is true of the code vs. who vouches for it.**
   - Evidence, contact, tier and core reliance describe the code.
   - Basis is a separate trust axis, ordered for third-party reliance: `self` < `independent-team` < `independent-org` < `assessed` ≈ `registry`. `registry` is unique in that the evidence is public and re-executable by anyone.
   - The fix is to put basis first and never let it be dropped (failure 6).
2. **Claim vs. scope of claim.** Every class needs its scope visible: proved modules, machine model, configuration, targets and compilers, tool profile (failures 2, 4, 11, 12).
3. **Label vs. status.** Truth at a commit (the label) is separate from current standing: `active`/`advisory`/`suspended`/`withdrawn`/`unmaintained`/`stale` (failures 1, 14, 17, 20).
4. **Comparison against the baseline vs. against each other.**
   - Against Canon-C, comparison is legitimate and mechanical: the same toolchain, residual counts beside Canon-C's 682, inherited VERIFY records, the same proved configuration (failures 4, 5).
   - Between extensions, comparison is legitimate only **per field, within a domain code, at the same Canon-C pin and scheme version**, and never as a score (failures 2, 10, 13).

A label that survives all 24 failures looks roughly like this:

```
[independent-org] fixq 1.4.0 — CMP.NUM · E3+P{2c/3t}/base · pure · st · T0 · proved-units@x86_64,cm4 · Canon-C @ 64cb151 · S3 · 2026-11-30   (status: active)
```

It is long. Two forms are needed:
- a **short form** (basis, name, version, E-class, scheme, status) that is the minimum allowed anywhere
- a **full form** for the sheet

The rule is "never shorter than the short form" (C11).

## Open questions this answers or adds

**Answer now:**
- **B2:** pin a release.
- **B3/G5:** freshness rule.
- **B4:** generate the baseline.
- **B8:** record the proved configuration.
- **C1:** keep the annotation exception, but rename the value.
- **C5:** foreign library and version in the sheet, as an SBOM.
- **C10/S1:** no standards in labels.
- **C11:** short form.
- **C12:** finer basis.
- **E2:** shared script.
- **E7:** scoped E4.
- **E9:** per-model core reliance.
- **E16:** registry re-executes.
- **E17:** `/base` vs `/alt`.
- **E18:** evidence bundle.
- **F4:** advisories.
- **G6/G7:** status plus DSP records.
- **G8:** yes.
- **G10:** list as labels only.
- **G11/G12:** basis first, sub-values.
- **L3:** naming rule.
- **M6:** allocated prefixes.
- **M10:** contract handler.
- **R1:** machine-readable source of truth.

**New:**
- Thread-contract field (failure 9).
- Entry status (failure 14).
- Contract adequacy and trusted base at E4 (failure 3).
- AI provenance of evidence (failures 3, 23).
- Pin matrix for composition (failure 13).
- Reviewer conflict-of-interest rule (failure 16).
- Bus-factor precondition (failure 17).
- Field-wise-only comparison rule (failure 2).

**Defect in the current draft:** `CLASSIFICATION.md` §1.7 ("not lower than a registry one in any field") contradicts §4 ("a basis no stronger than"). Resolve it as described above under failure 6.

## Sources
- In `this repository`: `CLASSIFICATION.md`, `TESTING.md`, `BASELINE.md`, `OPEN-QUESTIONS.md`, `METHODOLOGY.md` §8–9, `REGISTRY.md`, `records/CLS-002.md`, `records/CLS-003.md`, `AI-USAGE.md`, `templates/classification-sheet.md`.
- In `Canon-C`:
  - `README.md` lines 77–106 (Configurable standard badges, disclaimer)
  - `docs/verification.md`: lines 15–17 (77134 / 76452 / 682), §"The proved configuration" from line 466 including the trusted base, lines ~650 and 850–858 (FORCE_FALLBACK flags)
  - `docs/thread-safety.md` (via `BASELINE.md` §4)
  - `CONTRIBUTING.md` line 153 (frozen modules v1.2.0)
  - `core/slice.h` (`static inline`)
- I did not modify any repository and made no web requests.
- The EU regulation references (CRA 2024/2847, PLD 2024/2853) and the GitHub Actions retention default come from my own knowledge, not from files in either repository. Check them before citing.