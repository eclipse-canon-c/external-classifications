# Stakeholders of a Canon-C extension classification, and what each one needs

Lens: stakeholders. Sources: the draft scheme in `this repository` (README.md, BASELINE.md, METHODOLOGY.md, TESTING.md, CLASSIFICATION.md, OPEN-QUESTIONS.md, records/CLS-002.md, templates/classification-sheet.md) and Canon-C at `Canon-C`. Canon-C facts below are cited by file. References to clauses in outside standards are approximate pointers, not quotations.

---

## 0. Three findings that shape the rest

1. **The `basis` field mixes two things that stakeholders keep apart.** It says *who vouched* for the label and also *who can see the evidence* (CLASSIFICATION.md §1.7). Many real cases fall between its values:
   - An open-source project that checks its own label with public CI is `self` but can be reproduced by anyone.
   - An open-source project reviewed by an accredited assessor is `independent`, yet its evidence is public.
   - A supplier's label is checked by the OEM's audit team under NDA.

   Almost every stakeholder below asks "who says so?" and "can I check it myself?" as separate questions. A tier-of-trust scheme needs both, and a third axis as well: **"is it still true?"** (freshness).

2. **"Compared against the verified baseline" has a trap.** Canon-C's own "proved" covers more than the scheme's E4 asks of an extension:
   - Canon-C proves `core/` at ten machine models (BASELINE.md §3; Canon-C `docs/verification.md`, "Machine models"). E4 asks for one model (OPEN-QUESTIONS E9).
   - Canon-C proves in a stated flag configuration (`CANON_*_FORCE_FALLBACK`, run-time checks off). E4 does not require the same flags (B8).
   - Canon-C also runs MetAcsl, Eva and CompCert (VERIFY-086; `docs/architectures.md`). E4 does not ask for these (E10, E11).

   Every stakeholder who reads "E4 · verified-only" will assume "as verified as Canon-C". The scheme should publish **Canon-C's own reference labels, one per layer**, measured with the same yardstick, so extensions are read as a *difference from the baseline*, not as an absolute.

3. **Canon-C's own README already shows what can go wrong with badges.** It carries "Configurable" badges for DO-178C, ISO 26262, IEC 62304, EN 50128, IEC 61508 SIL2 and ECSS (Canon-C `README.md` lines 78–84). The README says outright that they are "not CI results and not certifications" (lines 96–106). Badges get copied without their caveat, and an extension's label badge (R3, C11, G12) will spread further than Canon-C's. Most stakeholders below either want badges or can be misled by them.

---

## 1. Stakeholders

Each entry gives five things:

- **Q**: the question they bring to a label.
- **D**: the decision it feeds.
- **T**: the trust they need, and from whom.
- **M**: what makes them distrust or misuse a label.
- **N**: what they will never accept.

### A. People who make extensions

**A1. Hobbyist / individual developer**
- **Q:** "Is my thing good enough to share, and what should I do next?"
- **D:** Whether to publish; which check to add next.
- **T:** Their own judgment. They want the scheme's rules to be clear, not a reviewer's approval.
- **M:** A low class (E0/E1) read as "bad" rather than "early". Unpaid E2–E4 tooling is a wall (Frama-C setup, bare-metal targets, MSVC under E3).
- **N:** Paying for review. Mandatory records at E0 (M15). Being publicly downgraded without notice (G9).

**A2. Student / educator**
- **Q:** "What does each rung teach me?"
- **D:** Course projects, theses, portfolio.
- **T:** The scheme's definitions themselves.
- **M:** Students over-claim ("E4" for one proved function; E7 partial proof). Educators may want a sandbox registry that does not pollute the real one.
- **N:** A label that cannot be reached without commercial tools.

**A3. Verification researcher / academic**
- **Q:**
  - "Does my proof count?" They may use another prover (CBMC, VeriFast, Coq-only, Eva; E8).
  - "Can I use the registry as a benchmark corpus?"
- **D:** Which tool to use; where to publish; whether to contribute proofs to an extension.
- **T:** Exactness about what "proved" means: tool versions, the trusted computing base, the configuration.
- **M:** E4 tied to one toolchain looks like gatekeeping. Proofs in other tools disappear into "beyond its class".
- **N:** A scheme that calls a WP proof with unnamed residuals equal to a fully discharged one. A label that hides the trusted base (Canon-C says "The tools are trusted, not proved", BASELINE.md §3).

**A4. Open-source maintainer**
- **Q:** "What does a registry label cost me, and what does it get me (users, credibility, funding)?"
- **D:** Whether to register, and at which class.
- **T:** Registry reviewers who are fair, on time and consistent.
- **M:**
  - Inconsistent reviews between reviewers (G7).
  - A competitor's label checked on easier targets (E1).
  - The label going stale through no change of theirs when the baseline moves (B6).
- **N:**
  - Removal without due process (G6).
  - Unpaid CI cost for E4 forced on them (E15).
  - A demand to add copyleft or remove it (F2).

**A5. Startup / small vendor**
- **Q:** "What is the cheapest credible signal I can sell with?"
- **D:** Sales collateral; which class to invest in before the first customer.
- **T:** Something a buyer will believe without an expensive assessor.
- **M:** Strong temptation to badge `self` labels prominently. To drop the basis from marketing copy. To call E3 "MISRA compliant" (Cppcheck's addon is not qualified; TESTING.md E3).
- **N:** Publishing source. Paying an accredited assessor before revenue.

**A6. Large company, in-house team**
- **Q:** "Can we adopt this as our internal quality gate for C libraries?"
- **D:** Their internal software-component policy and their QMS procedures.
- **T:** Their own quality department. The scheme's text must be legally reusable (L6, L1).
- **M:** They will **fork the scheme**: rename classes, add their own E2.5, map to their ASIL or SIL. Labels from forked schemes then look like the real ones. Their pins lag Canon-C by years.
- **N:** Publishing anything. A scheme that changes under them with no versioning (CLASSIFICATION.md §5 versioning is essential). Anything that forbids patching (M-1.2) without a sanctioned "local patch, declared" path. Large companies patch.

**A7. Tier-1 / tier-2 automotive supplier**
- **Q:** "Can this label go into the evidence package for my OEM, e.g. ISO 26262-8 qualification of software components, or a Development Interface Agreement (DIA)?"
- **D:** Make, buy or reuse; how much extra verification to budget.
- **T:** Evidence their safety assessor accepts, plus tool-confidence arguments for the tools used (ISO 26262-8 tool classification).
- **M:**
  - Reading E-classes as ASIL suitability (C10, S1).
  - Treating "Cppcheck MISRA" as a qualified MISRA result.
  - Ignoring that the ThreadSanitizer check under E3 is not concurrency evidence (TESTING.md "What no class covers").
- **N:**
  - Showing source to a competitor-facing public registry.
  - Accepting another supplier's `self` label without audit rights.
  - A label that cannot be tied to the exact configuration they ship (flags, compiler, target).

**A8. Hardware / RTOS / SDK vendor** (wrapping their HAL or RTOS as `ENV.HW` or `EXE.SCHED`)
- **Q:** "Will our vendor layer be classified fairly next to our own certified RTOS evidence?"
- **D:** Whether to ship a Canon-C adapter.
- **T:** A way to cite their certificate without it being taken as the extension's evidence (F5).
- **M:** Their certified kernel lifting the extension's apparent trust. Contact `global`/`callback` read as a defect rather than a description (F6).
- **N:** A label that implies a judgment on their certified product. A requirement to publish their BSP.

**A9. AI-assisted developer**
- **Q:** "Can the AI generate an extension and its sheet?"
- **D:** How fast to produce; what to check by hand.
- **T:** The scheme's automation: the include check script (E2), reusable CI (E14).
- **M:**
  - Sheets written by an AI with no runs behind them.
  - Records "predicted then scored" written after the fact.
  - AI-content disclosure skipped (L2, M-3.4).
- **N:** Doing tooling setup by hand.

**A10. AI coding agent** (a consumer that picks libraries)
- **Q:** "Which extension should I use for X?"
- **D:** Dependency choice inside generated code. Increasingly made with no human looking.
- **T:** Machine-readable, verifiable labels (R1). Ideally signed.
- **M:**
  - Collapses the vector into "highest E wins".
  - Drops the basis.
  - Hallucinates labels for libraries that have none.
  - Copies a label from a README badge that is stale (R3).
- **N:** Nothing; agents accept anything. That is exactly the risk. The scheme must make the safe reading the default reading for machines.

### B. People who consume or integrate extensions

**B1. Integrator choosing between two extensions**
- **Q:** "A or B for my product?"
- **D:** Dependency selection.
- **T:** That the two labels were measured the same way: same scheme version, same baseline epoch, comparable targets and tools.
- **M:**
  - E2 on x86-64 compared with E2 on Cortex-M (E1, C8).
  - Different Canon-C pins (B3).
  - Different tool substitutes (E17).
  - `mixed` hiding one `util/` include versus fifty (C2).
  - Contact "most outward" hiding a pure core (C4).
- **N:** A single score that hides which field differs. A ranking produced by the registry itself (R6), which would make the registry a judge.

**B2. Product integrator composing many extensions**
- **Q:** "Do three extensions co-exist?"
- **D:** Architecture.
- **T:** Explicit statements of shared resources.
- **M:**
  - Two extensions both set `canon_contract_handler` (M10; Canon-C's one global, BASELINE.md §4).
  - Prefix collision (M6).
  - Three error types with no composition (M7).
  - Conflicting threading restatements (M-7.1).
  - One extension needs `CANON_LIFETIME_DEBUG` and another breaks under it (M11).
- **N:** Discovering these at link time after selection.

**B3. Security product team**
- **Q:**
  - "Has the parser been fuzzed, for how long?" (E4)
  - "Is the crypto constant-time?" (E13)
  - "Are there open CVEs in the wrapped library?" (F4)
  - "Is the artefact I downloaded the one labelled?"
- **D:** Adoption; threat model; patch cadence.
- **T:** Provenance (signed tags, hashes, reproducible build), a vulnerability-handling contact, CWE coverage (Canon-C maps checks to CWE in `docs/cert-cwe.md`; S3).
- **M:** Reading E4 as "secure". WP's `-wp-rte` covers run-time errors, not side channels or protocol logic.
- **N:** A label with no vulnerability-disclosure route. A registry that keeps listing an entry with a known exploitable flaw unflagged (G6).

**B4. Regulated product manufacturer under the EU Cyber Resilience Act**, and similar supply-chain regimes
- **Q:** "Does this label help my due diligence on integrated components, my SBOM, and vulnerability handling?"
- **D:** Component acceptance; documentation file.
- **T:** A maintainer's vulnerability process, SBOM identity, support period.
- **M:** Treating a registry listing as the due-diligence result.
- **N:** Unclear "steward" or ownership of registry-listed components.

**B5. OEM** (automotive, or any buyer of supplier software)
- **Q:** "Do suppliers' labels mean the same thing across suppliers, and can I compare and enforce them in contracts?"
- **D:** Supplier selection; contract clauses ("deliver at E3, independent, pin no older than N").
- **T:** An independent check by someone the OEM accepts, and audit rights.
- **M:** Suppliers choosing friendly "independent" checkers (G11). Suppliers' private tool substitutes (E17).
- **N:**
  - A `self` label as delivery evidence.
  - A basis that does not identify the checker to the OEM, even if it is "withheld" publicly.
  - Labels without a scheme version.

**B6. Avionics (DO-178C)**
- **Q:** "What does this contribute toward previously developed software, and do its tools need qualification (DO-330)?"
- **D:** Reuse versus redevelopment; tool-qualification plan.
- **T:** Their DER/certification authority's acceptance, *not* the scheme's.
- **M:** "Configurable" badges or E-class read as Level A/B credit. Canon-C's README itself puts DO-178C A/B next to "verification-grade composition" (README.md lines 336–343).
- **N:**
  - Any implied certification.
  - Unqualified tools presented as credit.
  - Missing configuration identity (requirements, structural coverage at the object or source level they need, the configuration index).

**B7. Medical (IEC 62304)**
- **Q:** "As SOUP, what are its functional and performance requirements, its hardware/software prerequisites, and its *published anomaly list*?"
- **D:** SOUP acceptance; risk analysis.
- **T:** A maintained known-anomalies list, from the maintainer.
- **M:** The scheme has no "known anomalies" field today. Pinned failures, unproved goals and "Not checked" are scattered across the sheet.
- **N:** A component with no anomaly list and no maintenance statement.

**B8. Rail (EN 50128)**
- **Q:** "Pre-existing software acceptance; which tool class (T1/T2/T3) applies to each tool used?"
- **D:** SIL allocation; tool validation effort.
- **T:** Their independent safety assessor, with an independence level set by the standard, not by the vendor.
- **M:** The scheme's "independent" read as the standard's independence.
- **N:** Independence defined by the producer (G11 as it stands).

**B9. Industrial (IEC 61508)**
- **Q:** "Which route for pre-existing software applies? Is there proven-in-use data?"
- **D:** Compliant-item argument.
- **T:** Assessor; field-use data.
- **M:** E2 tests read as proven-in-use.
- **N:** A label with no configuration and version control evidence.

**B10. Space (ECSS)**
- **Q:** "Can this feed a software reuse file: what was qualified, under which environment, and what are the gaps?"
- **D:** Reuse decision on a mission.
- **T:** Prime contractor and agency.
- **M:** Missing target or radiation-hardened toolchain coverage.
- **N:** A label that cannot be frozen for a mission lifetime (15+ years), or that is marked "stale" just for being frozen.

**B11. Distro / package maintainer** (Debian, Yocto, vcpkg, Conan, Zephyr modules, PlatformIO)
- **Q:** "Does my rebuild (my compiler, my flags, my patches) keep the label?"
- **D:** Packaging; which version to ship; whether to show the label in metadata.
- **T:** A machine-readable label tied to a source hash, with a stated envelope.
- **M:** Distros routinely patch, against M-1.2. A distro rebuild of an E4 extension with other flags is outside the proved configuration (B8), but the package will still advertise E4.
- **N:** A label they must re-derive for every rebuild. Labels with no stable identifier.

**B12. Procurement and legal**
- **Q:** "Licence obligations? Any certification claim we could be liable for? Trademark use? Who is liable if it is wrong?"
- **D:** Contract approval; open-source policy compliance.
- **T:** Precise licence data (SPDX expressions, M-6.7, F2), AI-content disclosure (L2; Canon-C's CC0 for AI-generated portions), trademark rules (L3).
- **M:** Reading a registry listing as a warranty. Name confusion ("canon-x" read as Eclipse-endorsed).
- **N:** Undisclosed copyleft in a wrapped library. Any word like "certified", "approved" or "endorsed".

**B13. Insurer / risk officer / due-diligence analyst** (M&A, funding)
- **Q:** "How much tested and verified code does this product stand on? How is it maintained?"
- **D:** Risk pricing; investment.
- **T:** Aggregate, honest, historical data.
- **M:** Aggregating labels into a single score.
- **N:** Unverifiable self-claims.

### C. People who assess or rely after the fact

**C1. Certification body / independent assessor**
- **Q:**
  - "Exactly what was checked, with which tool versions, in which configuration, by whom?"
  - "What was not checked?"
  - "Can I reproduce it?"
- **D:** Acceptance or rejection of evidence within *their* standard.
- **T:** Raw evidence and reproducibility. The label is only an index into it.
- **M:**
  - "independent" without competence criteria (G11, C12).
  - Tool substitutes without an equivalence argument (E17).
  - Residuals not named. (Canon-C names every unproved goal; `docs/deviations.md` carries 2,648 `VERIFY-` mentions.)
- **N:**
  - Being cited in a label without their consent.
  - A label that claims their standard.
  - Evidence that cannot be retained for the product's lifetime (E18).

**C2. Auditor after an incident** (accident investigation, product liability, security post-mortem)
- **Q:** "What was the label *at the time of deployment*, at which commit, was it valid then, and who said so?"
- **D:** Attribution of fault; corrective action.
- **T:** An immutable history (R2), timestamps, signed attestations, scheme version.
- **M:** Labels that were edited in place. Badges that showed a class later lowered (R3).
- **N:** A registry that rewrites history. An unidentifiable checker.

**C3. Tool vendor** (static analysers, provers, compilers, coverage tools)
- **Q:** "Will my tool be accepted as equivalent at E2/E3, or count at E4 (E8, E17)? Can I sell 'E3-in-a-box'?"
- **D:** Product integration; marketing.
- **T:** Clear equivalence criteria.
- **M:** Conflict of interest: a vendor-run "independent" check using its own tool. Lobbying for its tool to be the baseline.
- **N:** A free-tool-only scheme that excludes qualified tools. A scheme that names a competitor's tool as normative.

**C4. Registry reviewer** (this repository's)
- **Q:** "Is this sheet true at this commit? Can I decide without judgment calls?"
- **D:** Accept, lower or reject.
- **T:** Mechanical checks (E2 include script, E14 CI), clear rules, a dispute path (G7).
- **M:** Workload; flooding by AI-generated entries. Liability exposure.
- **N:** Being held responsible for a product's fitness (TESTING.md "What no class covers").

### D. People who depend on the ecosystem

**D1. Canon-C maintainers**
- **Q:**
  - "Does any of this imply we endorse an extension? Does it create a support burden?"
  - "Which units do extensions rely on, so we know where to prove next (`algo/` is 'longer term', BASELINE.md §3)?"
  - "Are Canon-C bugs routed upstream (M-1.2)?"
- **D:** Roadmap; scope (D3: when should an extension become a Canon-C module?); whether to point the outdated README "Scope" section here (B7).
- **T:** That this repository reads BASELINE.md facts from Canon-C correctly ("Where this page and those files differ, they are right").
- **M:** First-party extensions read as part of Canon-C (G4). Extensions marketing "Canon-C verified".
- **N:**
  - Being bound to freeze contracts for extensions' sake beyond their own frozen-module rule (Canon-C `CONTRIBUTING.md` line 153, "Frozen Modules (v1.2.0)").
  - Any extension label that rewrites what Canon-C claims.

**D2. Eclipse Foundation / governance and IP**
- **Q:** "Is IP clean? Is the project process followed (G8, L4)? Is the trademark protected (L3)?"
- **D:** Project approval; trademark enforcement.
- **N:** Third-party content without IP review in the organization's repositories.

**D3. Upstream maintainers of wrapped foreign libraries**
- **Q:** "Is my library being judged by proxy?"
- **D:** Whether to cooperate; whether to share their own evidence.
- **M:** "Fit" assessments of their library repeated and contradictory across extensions (F1).
- **N:** A public negative judgment of their library made without them.

**D4. Funders** (foundations, public open-source funds, corporate open-source program offices)
- **Q:** "Which extensions are critical and under-evidenced, so we know where money moves the most trust?"
- **D:** Grants.
- **T:** Registry-wide, machine-readable data, including a dependency graph (M1, extension-on-extension).

**D5. Competitors in the same domain**
- **Q:** "Is my competitor's label honest?"
- **D:** Challenging labels.
- **M:** Weaponised disputes; gaming target choice.
- **N:** A dispute process that is either absent (G7) or open to abuse.

**D6. End users / the public** (indirect)
- They never read labels. They are harmed if a label is misread upstream. Their interest is represented by the anti-misuse rules (basis always shown, no certification claims, history kept).

---

## 2. The trust questions a scheme must answer (deduplicated)

Each question is listed with who asks it and whether the current draft answers it.

| # | trust question | asked by | current draft |
|---|---------------|----------|---------------|
| TQ1 | **What is it?** Domain and purpose | all | `domain` field (adequate; D2 gaps) |
| TQ2 | **What was checked, how deeply, per part?** | A3, A7, B1, C1, B6–B10 | `evidence` E0–E4, one per extension (E7, C4: no per-module view) |
| TQ3 | **Under which envelope does it hold?** Targets, compilers, C standard, flags, configurations, tier | B1, B11, C1, B6, A7 | Tier in label; targets and configurations only in sheet (C8, B8, M11) |
| TQ4 | **How much of what lies beneath is proved?** Canon-C layers, foreign libraries, other extensions (weakest link) | B1, A3, C1, B5 | `core reliance` (Canon-C only). Foreign library and extension-on-extension only in sheet (F5, M1) |
| TQ5 | **Who vouches, and how independent and competent are they?** | B5, B8, C1, A7, B12 | `basis`. Three values, no competence notion (G11, C12) |
| TQ6 | **Can I, or my assessor, see and reproduce the evidence?** | C1, C2, B11, A3 | Folded into `basis`; not separable |
| TQ7 | **Is it still true?** Pin age, scheme version, last run, CVEs, maintenance | B3, B4, B11, C2, A4 | Sheet only; no staleness state (G5, B3, E16, F4) |
| TQ8 | **What is known wrong or not covered?** Anomalies, pinned failures, residual goals, not checked | B7, C1, B3, A3 | Scattered across the sheet; no single "known anomalies" list |
| TQ9 | **Is the producer honest over time?** Prediction track record, lowered labels, disputes | C1, B5, A3, D5 | Records exist (M-8.2), but not surfaced; no history in the label (R2) |
| TQ10 | **Can I legally use and ship it?** Licence, distribution, AI content, name | B12, A6, B11, D2 | Sheet (M-6.7); L1–L6 open |
| TQ11 | **Will it last?** Maintenance, API stability, ownership continuity, support period | B4, B5, B10, B11 | Not carried (C9, G5) |
| TQ12 | **What does it do to the rest of my system?** Contact, globals, threads, allocation, contract handler, prefix, error composition | B2, A7 | `contact` field plus M-6/M-7; conflicts across extensions unaddressed (M6, M7, M10) |
| TQ13 | **Is this artefact the one that was labelled?** Identity and provenance | B3, B4, B11, C2 | Commit hash only; no signing or attestation format |
| TQ14 | **How does it compare with alternative X, and with Canon-C itself?** | B1, B5, A10, D4 | Only "by their labels" (R6); no Canon-C reference labels |
| TQ15 | **What does it buy me in my regime (ISO 26262, DO-178C, …)?** | A7, B6–B10 | Deliberately nothing (S1, C10). Users will ask anyway |
| TQ16 | **Who is accountable if it is wrong, and how is it corrected?** | B12, C2, D5, A4 | Lowering only (G6, G7 open) |

---

## 3. Tensions between stakeholders

| # | tension | sides | why both are legitimate |
|---|---------|-------|-------------------------|
| X1 | **Confidentiality ↔ reproducibility** | A5, A6, A7 never publish source; C1, B11 and the public want to re-run | Commercial work is most of the safety market, yet trust without reproduction rests on whoever vouched |
| X2 | **One score ↔ full vector** | Procurement, AI agents, insurers and hobbyists want "is it good?"; assessors, integrators and researchers want every field | A single score hides the field that matters (contact `global` in a "high-scoring" extension) |
| X3 | **Comparability ↔ openness** | B1, B5 want fixed targets and tools (E1, E17); A6, A7, C3 want their own tools and targets | Fixed sets cost everyone the same set-up; free choice makes E2 mean different things |
| X4 | **Low entry bar ↔ registry as a quality signal** | A1, A2, A9 want E0 listed; B1, A10, D4 read the registry as "fit to build on" (G6) | Discovery needs listing; listing reads as endorsement |
| X5 | **Strong independence ↔ cost** | B5, B8, C1 want accredited, standard-defined independence; A1, A4, A5 cannot pay for it | Making independence finer (C12) helps the first group and prices out the second |
| X6 | **Standards mapping ↔ certification-claim risk** | A7, B6–B10 want "what is this worth to me" (S1, S2); B12, D1, D2 want no claim | Silence makes users invent a mapping; any mapping reads as credit |
| X7 | **Freshness ↔ deliberate freeze** | B3, B4, B11 want current pins and patches; B6, B10, A7 freeze pins for 10–20 years | "Stale" and "frozen under maintenance" look the same if only pin age is shown (B3) |
| X8 | **Unmodified core ↔ real-world patching** | M-1.2 and D1 want Canon-C used as published; A6 and B11 patch | Forbidding patches pushes patchers out of the scheme. Allowing them silently breaks "verified-only" |
| X9 | **Short label ↔ per-module truth** | Badges and AI want a short label (C11); A3, B1 want per-module evidence and contact (C4, E7) | Most extensions will be E4 in the core and E2 in the adapter |
| X10 | **Canon-C neutrality ↔ Canon-C as a trust anchor** | D1, D2 want no endorsement (G4); B1, A10 want "the Canon-C-blessed one" | First-party extensions will be read as endorsed whatever the label says |
| X11 | **Open scheme text ↔ control of meaning** | A6 wants to copy and adapt the scheme into its QMS (L6); D1, B5, C2 need "E3" to mean one thing | Forks of the scheme produce labels that look canonical |
| X12 | **Canon-C's record discipline ↔ cost** | C1, A3 value pre-registered, scored records (M-8.2); A1, A2, A9 find them heavy (M15) | The discipline is what makes Canon-C's evidence credible (`docs/decision-families.md`), but it is the costliest habit to ask of newcomers |
| X13 | **Openness to AI-produced extensions ↔ reviewer capacity and honesty** | A9, A10 want volume; C4, D5 face floods and sheets with no runs behind them | Automation helps both, if the label requires machine-checked fields |

---

## 4. What the stakeholder view implies for "tiers of trust" and comparison

These are options for the scheme's authors, derived from the needs above. They are not decisions.

### 4.1 Split trust into independent axes instead of one `basis`

Every stakeholder group separately asks *who vouches* (TQ5), *can it be reproduced* (TQ6) and *is it current* (TQ7). One field cannot carry all three.

**Option A: three label axes.**

- **Attestation**, an ordinal scale:
  - `self`
  - `peer` (another team, same organization)
  - `third-party` (another organization, e.g. customer or contractor)
  - `assessed` (a third party acting under a named standard's competence or independence rules, without the scheme claiming the standard)
  - `registry`
  - optionally `registry+rerun` (the registry re-executes CI on a schedule; E16)

  This answers G11 and C12. Independence is defined by organizational separation, which A7, B5 and B8 all need.
- **Evidence access**:
  - `private` (holder only)
  - `on-request` (to relying parties under agreement)
  - `public` (runs and records readable)
  - `reproducible` (anyone can re-run from public sources and get the same result)

  This makes an open-source `self` label with public CI distinct from a closed `self` label, which matters to B11, C1 and A10.
- **Currency**, a state computed from dates:
  - `current`
  - `frozen` (pin deliberately held, with a maintenance statement: the needs of B6, B10, A7)
  - `stale` (pin older than the threshold, unmaintained)
  - `lapsed` (a requirement stopped holding)
  - `withdrawn` (revoked; G6)

  This resolves X7 without punishing frozen certified products.

**Option B: keep `basis`, add `access` and `status` to the sheet only.** Simpler, but keeps G10, G11 and C12 open and leaves AI agents and badges without the distinction.

### 4.2 Anchor every comparison to the baseline

What B1, B5, A10 and D4 need is a ruler, not a ranking.

- **Publish Canon-C's own labels, one per layer**, measured by this scheme at the pinned commit. Examples:
  - `core/` at E4 (+ 10 machine models, MetAcsl)
  - `data/queue.h` reviewed
  - `util/` at E2-equivalent
  - `algo/` unproved

  An extension label then reads as a *difference from the baseline*. This also stops "E4 = as verified as Canon-C" (finding 0.2). The cost is that re-reading BASELINE.md becomes a scripted job (B4).
- **Give the evidence classes Canon-C-relative markers** where Canon-C goes beyond the class:
  - machine models proved (E9)
  - same proof configuration as Canon-C (B8)
  - MetAcsl or Eva run (E10)

  These are suffixes or sheet fields, not new classes.

### 4.3 Comparison rules that serve integrators without making the registry a judge

- **Comparable only within one epoch.** Two labels may be compared only at the same scheme version and the same baseline epoch. Otherwise, state the difference. This answers B3 and R6.
- **Know which fields can be ranked.**
  - *Ordinal* (rankable): evidence, core reliance, attestation, access.
  - *Nominal* (filters, never "better"): domain, contact, tier.

  Comparison tools must never rank nominal fields. Contact `pure` is not "better" than `callback` for a GUI.
- **No aggregate score**, anywhere the scheme controls. Instead, offer **named profiles**: published filter bundles for an audience. Examples:
  - `profile:embedded-safety-candidate` = ≥E3, ≥third-party, T0/T1 with named bare-metal targets, known-anomaly list present, current or frozen.
  - `profile:security-parser` = E2+ with fuzzing at a stated duration, a vulnerability contact, CVE tracking on.

  Profiles meet the "one answer" demand of X2 and X6 without certification language. Each profile says it is a filter, not a fitness judgment.
- **Weakest-link composition** for extension-on-extension and foreign libraries, extending CLASSIFICATION.md §4. Show the composed label (min evidence, min attestation, union of contact and tier needs) beside the own label.

### 4.4 Fields stakeholders need that the draft lacks

| missing item | for | links |
|---|---|---|
| **Known anomalies**: one list joining pinned failures, unproved goals, pinned analysis findings and open CVEs | B7 (IEC 62304 SOUP), C1, B3 | E7, F4 |
| **Envelope identity**: targets, compilers, C standards, Canon-C configuration flags, the extension's own flags, as a hash-able set | B11, C1, B6 | C8, B8, M11 |
| **Provenance**: signed label statements tied to the source hash and scheme version, machine-readable | A10, B3, B4, C2 | R1, R3 |
| **Maintenance and stability**: support period, API stability (C9), vulnerability contact | B4, B10, B11 | G5 |
| **Track record**: prediction calibration and label history surfaced from records | C1, B5 | M-8.2, R2 |
| **Declared local modifications**: a sanctioned way to state "Canon-C patched locally, these units affected", which lowers core reliance for the affected units instead of excluding the user | A6, B11 | X8, M-1.2 |
| **Cross-extension resources**: contract-handler use, prefix, error mapping, so integrators can check that extensions co-exist | B2 | M6, M7, M10 |

### 4.5 Rules against misuse, by stakeholder

- **Badges and AI** (A5, A10, G12, R3): the short form must keep the attestation axis and the currency state. A badge is generated from the machine-readable record, never hand-drawn, and points to the history.
- **Certification** (S1, C10): a standards appendix that maps *each E-requirement to the kind of objective it can support*, written as "can contribute to … subject to assessor acceptance; never credit". Plus an explicit list of what each regime will additionally require (tool qualification, coverage depth, independence). This answers TQ15 without making a claim, and is more honest than silence.
- **Scheme forks** (L6, X11): a licence that allows internal adoption, plus a rule that labels from modified schemes may not use the E0–E4 notation or must carry the fork's name.
- **Disputes and revocation** (G6, G7, D5): a published process with notice to the author. Every change is kept in an immutable history (needed by C2).
- **First-party extensions** (G4, X10): marked as such, held to the same label rules, with no different presentation.

---

## 5. Which open questions each stakeholder group presses hardest

- **Safety industries** (A7, B5–B10, C1): G11, C12, S1, S2, E17, E18, E9, B8, B3, C8; plus the known-anomalies field (new).
- **Commercial and in-house** (A5, A6): G10, G12, L6, E17, M-1.2 patch path (new), B2.
- **Open source and individuals** (A1, A2, A4): M15, E14, E15, E2, G7, G9.
- **Integrators and agents** (B1, B2, A10): R1, R6, C2, C4, E7, M6, M7, M10, R3.
- **Security and supply chain** (B3, B4, B11): F4, E4, E13, S3; provenance and signing (new).
- **Canon-C and the Eclipse Foundation** (D1, D2): G4, G8, L3, L4, B7, D3.
- **After-the-fact auditors** (C2): R2, G6, scheme versioning (CLASSIFICATION.md §5), signed history (new).
