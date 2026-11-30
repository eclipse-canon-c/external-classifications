# Prior art in trust and assurance tiers: lessons for classifying Canon-C extensions

## How to read this

The schemes surveyed here answer different questions: *how bad is a failure* (DAL, ASIL, SIL), *how sure are we* (EAL, SPARK levels, E0–E4), *who checked* (independence), *where did it come from* (SOUP, SLSA), *how mature is the project* (CNCF, Apache, Eclipse, TRL), and *on what terms is it free* (Debian). Most failures in these schemes happen when one of these answers is read as another. The draft label (`CLASSIFICATION.md`) already keeps several axes apart. The survey suggests it is missing some (what is claimed, how the code came to be, freshness, lifecycle) and that its evidence axis E0–E4 mixes two things SPARK separates.

My confidence in the details varies. I mark recalled figures I am less sure of with **[?]**. They should be checked against the primary source before any record cites them. I did no web searches: everything comes from memory, plus the repository files cited.

Facts about Canon-C used below, with sources:
- "Proved" means Frama-C 29 WP with Alt-Ergo/Z3/CVC5 through Why3, plus Coq for 12 `bits.h` goals. The trusted base is stated explicitly ("Trusted, not proved") in `canon-c/docs/verification.md`, §"The tools, and what is trusted" (around line 477–557). The proved configuration is in the same file at line 466.
- 99.12% of goals are proved automatically (`docs/verification.md`, line 16). Every residual goal has a VERIFY-NNN record in `docs/deviations.md`.
- The `core/` units are proved at nine machine models besides x86_64 (`docs/verification.md`, "Machine models", line 733). The other units are proved at x86_64 only.
- `docs/status.md` uses distinct words for the strength of a fact: Runs / Builds / Proved / Pinned / Informational.
- `docs/misra-campaign.md`, line 215, says plainly "Not MISRA compliance": the cppcheck addon covers roughly 60–70% of the rules and is not a qualified checker.
- `queue.h` and `data/convenience/` are reviewed, not proved; `algo/` and `util/` are unverified (`BASELINE.md`, §3).

---

## 1. The survey

For each scheme: **M** what it measures · **O** how the levels are ordered · **A** who assigns · **C** how levels compose across dependencies · **X** how it ages or expires · **F** known failure modes and criticisms.

### 1.1 SPARK Ada adoption levels (AdaCore/Thales guidance) — the most relevant
- **M:** What has been *proved* about the code, from language conformance up to full functional correctness:
  - **Stone:** the code is in the SPARK subset.
  - **Bronze:** flow analysis — initialisation and data flow correct, no reads of uninitialised data, optional Global/Depends contracts.
  - **Silver:** absence of run-time errors (AoRTE) proved.
  - **Gold:** selected key integrity properties proved.
  - **Platinum:** full functional correctness against a complete specification.
- **O:** Cumulative and totally ordered. The guidance recommends **Silver as the default target** and Gold or Platinum only where it pays.
- **A:** The project itself; it is an engineering adoption guide, not a certificate.
- **C:** Assigned **per unit or subprogram**. One program legitimately mixes Platinum kernels, Silver bulk code and Stone glue. Callers are proved against callee contracts, so a Silver callee gives a Gold caller only what its contracts state.
- **X:** Re-running the proofs keeps the level current; there is no expiry.
- **F:**
  - "Proved" can hide a weak specification. Gold depends on *which* properties were chosen, so the level alone undersells or oversells the claim.
  - Platinum is rare and very expensive.
- **Lesson:** The draft's E4 is roughly **Silver plus "the contracts that exist"**: `-wp-rte` plus whatever ACSL the author wrote (`TESTING.md`, E4). Two E4 extensions can differ by the whole span from Silver to Platinum. SPARK also shows that **per-module levels are normal**, which settles the direction of open question E7.

### 1.2 DO-178C (airborne software), with DO-330, DO-331, DO-332 and DO-333
- **M:** Whether the development and verification **objectives** in Annex A (Tables A-1 to A-10: planning, development, verification of requirements/design/code, testing, structural coverage, configuration management, quality assurance, certification liaison) have been met for a given software level.
- **O:** DAL A (catastrophic) down to E (no safety effect). The number of objectives falls with the level, roughly 71/69/62/26/0 for A–D **[?]**, and so does the number that must be met **"with independence"**. Structural coverage climbs by level: statement (C), decision (B), MC/DC (A).
- **A:** The level comes **from the system safety assessment** (ARP4754A/ARP4761), not from the software. Compliance is accepted by the certification authority (FAA/EASA, via DERs or delegated organisations) *within one aircraft's certification*.
- **C:**
  - A component takes the level of the most severe failure condition it can contribute to, unless partitioning shows it cannot.
  - Previously developed software and COTS must be brought up to the objectives, or use product service history (§12.3.4), which is hard to claim in practice.
  - **AC 20-148 Reusable Software Components:** a library can get an acceptance letter that lists **integrator obligations**. Credit is reusable, but only together with those obligations.
  - **DO-333** lets formal analysis replace some testing objectives *if* the method is shown sound and the property is shown to hold in the object code (property preservation).
  - **DO-330** tool qualification (TQL-1 to TQL-5) covers the tools whose output is trusted.
- **X:** Approval is tied to a configuration. Every change needs a change impact analysis.
- **F:**
  - A checklist and documentation culture.
  - MC/DC treated as a proxy for test adequacy.
  - Very high cost.
  - "DO-178C certified library" is a category error, because only systems are approved.
- **Lessons:**
  - **Required level** (set by the use) and **achieved evidence** (a property of the component) are different things.
  - Reuse credit comes bundled with **integrator obligations**.
  - **Independence** of verification is graded *by level*.
  - Formal proof counts only when its method and its link to the binary are argued.

### 1.3 ISO 26262 (road vehicles)
- **M:** ASIL QM, then A–D, from Severity × Exposure × Controllability. The ASIL assigns which methods are required (Part 6 tables: "++" highly recommended, "+" recommended, by ASIL).
- **O:** Total order, QM < A < B < C < D.
- **A:** The item's hazard analysis (HARA). Confirmation measures (reviews, audits, assessment) apply with **independence levels I0–I3 that depend on ASIL** (Part 2).
- **C:**
  - **ASIL decomposition** (Part 9 cl. 5): a requirement at ASIL D can be split into D(D)+QM(D), C(D)+A(D) or B(D)+B(D), *only* with sufficient independence and **freedom from interference** (memory, timing, communication). The "(D)" suffix keeps the original ASIL for confirmation measures.
  - **Safety Element out of Context (SEooC)** (Part 10): a component is developed against **assumed requirements and assumptions of use**, which the integrator must validate.
  - **Qualification of software components** (Part 8 cl. 12): for reused components not developed under 26262. It requires a specification, evidence that the component meets its requirements in the intended use, and a defined configuration. Whether it is allowed at the highest ASIL, and on what conditions, should be checked **[?]**.
  - **Proven in use** (Part 8 cl. 14): field data with service-hour thresholds per ASIL, invalidated by changes to the component or its environment. The thresholds are of order 10⁸–10⁹ h for ASIL D **[?]**.
  - **Tool confidence** (Part 8 cl. 11): TCL1–3 from tool impact × detection; TCL2/3 tools need qualification.
- **X:** Lost on modification (proven in use) and re-confirmed per release.
- **F:**
  - SEooC assumptions are often not validated by integrators.
  - "ASIL D capable" marketing gets read as "ASIL D for my use".
  - Decomposition is abused without real independence.
- **Lessons:**
  - The SEooC "assumptions of use" are exactly what a Canon-C extension sheet should carry (tier, contact, the global handler, threading rules).
  - Decomposition is a disciplined way to let a composite claim more than its weakest part, and it needs a non-interference argument.
  - In C without memory protection, non-interference is hard to argue *inside one process* — that is the weak spot for any per-module claim.

### 1.4 IEC 61508 (functional safety, generic)
- **M:**
  - SIL 1–4: target failure measures, as PFD or PFH.
  - For components, **systematic capability SC 1–4**: how far the element's development process supports a SIL claim.
- **O:** Total order.
- **A:** The system SIL comes from risk analysis. SC is claimed by the element supplier, and often certified by a certification body (TÜV, exida). Functional safety assessment needs **independence that grows with SIL and consequence** (independent person / department / organisation; Part 1 tables).
- **C:**
  - Part 3, 7.4.2.12 gives three routes for a pre-existing software element:
    - **Route 1S:** developed compliant with 61508.
    - **Route 2S:** proven in use.
    - **Route 3S:** assessed despite non-compliant development, added in Edition 2 for things like open-source and legacy code.
  - Whatever the route, the element must come with a **"safety manual for compliant items"** (Part 2/3 Annex D) giving its constraints, its assumptions and how to integrate it.
  - Combining elements: a combination may claim SC N+1 from elements of SC N when they are sufficiently independent **[?]**. Otherwise the rule is the minimum.
- **X:** Certificates cover versions; changes need impact analysis.
- **F:**
  - "SIL 3 certified RTOS" certificates are used outside the safety manual's constraints.
  - Route 2S claims are weak.
  - 3S is often a paperwork exercise.
- **Lessons:**
  - **Provenance (route) is its own axis**: *native* code (written under the methodology), *assessed-after-the-fact* code, and *field-proven* code differ even at the same evidence.
  - The **safety manual for compliant items** is the right model for the integrator-facing half of a sheet.

### 1.5 IEC 62304 (medical device software) and SOUP
- **M:** Software safety classes A/B/C (no injury possible / non-serious injury / serious injury or death). Since the 2015 amendment the class is assigned after considering external risk controls.
- **O:** Total order. Segregation lets parts of the system carry a lower class.
- **A:** The manufacturer, under ISO 14971 risk management, audited by a notified body or the FDA.
- **C:** **SOUP** (software of unknown provenance) is *any* software not developed under 62304 — including excellent open-source code. The manufacturer must give each SOUP item:
  - functional and performance requirements;
  - hardware and software prerequisites;
  - an evaluation of its **published anomaly list**;
  - configuration management (a pinned version).
- **X:** SOUP anomaly lists must be monitored through maintenance (post-market).
- **F:** "Unknown provenance" is read as "low quality". SOUP evaluation becomes boilerplate.
- **Lessons:**
  - Provenance and quality are separate: a Canon-C extension wrapping a high-quality foreign library is still wrapping SOUP from an integrator's point of view.
  - **Known-anomaly tracking against the pinned version** answers open question F4, with a familiar template.

### 1.6 Common Criteria (ISO/IEC 15408) — EAL1–7 versus Protection Profiles
- **M:** Assurance, i.e. how thoroughly the claims were evaluated: EAL1 functionally tested, 2 structurally tested, 3 methodically tested and checked, 4 methodically designed, tested and reviewed, 5 semiformally designed and tested, 6 semiformally verified design and tested, 7 formally verified design and tested.
- **What is claimed is separate.** The *what* lives in a **Security Target (ST)**, often conforming to a **Protection Profile (PP)**: the Target of Evaluation (TOE), its boundary, the security functional requirements, and the assumptions about the environment.
- **O:**
  - EALs are totally ordered.
  - Packages can be **augmented** (EAL4+ALC_FLR), so the real ordering is over sets of assurance components.
  - Composed assurance packages CAP-A to CAP-C and class ACO exist for composed TOEs **[?]**. Smart-card *composite evaluation* (platform plus application) is well established.
- **A:** Accredited labs, overseen by national certification bodies. Mutual recognition under the CCRA is limited (to around EAL2 or collaborative PPs since the 2014 arrangement **[?]**).
- **C:**
  - Composite evaluation reuses the platform's certificate with stated **assumptions on the platform** and obligations on the application.
  - Otherwise the evaluated configuration is narrow.
- **X:** Certificates cover one version and configuration. Assurance continuity (maintenance reports) covers minor changes. Certificates are **archived after a period** (5 years under CCRA policy **[?]**).
- **F:**
  - "EAL4 certified" is read as "secure" while the ST excluded the relevant functions or configuration. Operating-system certifications held only in hardened, network-restricted configurations are the classic case.
  - Evaluation of documents over code.
  - Cost and slowness.
  - Vendor-written STs scoped to pass.
- **Lessons:**
  - **Separate "what is claimed" (PP/ST: the property set, TOE boundary and assumptions) from "how strongly it is checked" (EAL).** An E-class without its scope is the EAL4 failure mode waiting to happen.
  - Composition needs explicit platform assumptions, as here with Canon-C as the platform.

### 1.7 SLSA (supply-chain levels)
- **M:** Supply-chain integrity, not code quality. v1.0's **Build track**:
  - L0: none.
  - L1: provenance exists.
  - L2: hosted build platform, signed provenance.
  - L3: hardened, isolated builds.
  - Further *tracks* (Source track) were added later, each with its own levels **[?]**.
- **O:** Total order *within a track*. Tracks are independent.
- **A:** The build platform produces provenance; consumers verify it.
- **C:** v0.1's L4 required dependencies to be SLSA-4 recursively. **v1.0 dropped transitive requirements as infeasible.** Each artifact is levelled on its own.
- **X:** Per artifact; nothing ages.
- **F:** Integrity is read as safety. Levels are hard to verify from outside.
- **Lessons:**
  - **Tracks:** independent ordered axes, each with its own ladder, rather than one ladder that mixes everything.
  - **Transitive requirements on every axis do not survive contact with reality.** Keep the min-rule only where it is semantically needed: proofs and core reliance.

### 1.8 OpenSSF Scorecard, the Best Practices Badge and the OSPS Baseline
- **Scorecard:**
  - **M:** Automated heuristics per check, 0–10 (Branch-Protection, Code-Review, Maintained, Fuzzing, SAST, Pinned-Dependencies, Signed-Releases, Vulnerabilities, Dangerous-Workflow, …), combined into a weighted aggregate.
  - **A:** A bot.
  - **X:** Recomputed continuously, so it ages correctly.
  - **F:**
    - Goodhart: a check gets satisfied cosmetically.
    - Forge-specific false negatives.
    - **An aggregate number that hides which checks failed.**
- **Best Practices Badge** (ex-CII):
  - **M:** Process and hygiene criteria.
  - **O:** Passing < Silver < Gold, with MUST/SHOULD/SUGGESTED criteria and a progress percentage.
  - **A:** **Self-certification**, with some automated checks and public answers that others can challenge.
  - **F:** Self-attested inflation. Badges outlive the practices they attest to; whether and how they lapse should be checked **[?]**.
- **OSPS Baseline** (2025): levels 1–3 of security controls **[?]**.
- **Lessons:**
  - Automate what can be automated and recompute it continuously (open questions E2, E16).
  - **Show the per-check profile, never only an aggregate.**
  - A self-certified badge works when the answers are public and challengeable — a model for showing `self` labels publicly (G12).

### 1.9 cargo-vet, cargo-crev and Rust's unsafe audits
- **cargo-vet:**
  - **M:** Whether a crate *version* has been audited against named **criteria**. Built in: `safe-to-run` and `safe-to-deploy`, where the second implies the first. Organisations can define their own criteria with *implies* relations.
  - **A:** Any organisation, recorded in `audits.toml`. Consumers **import the audits of organisations they trust** (Mozilla, Google, Bytecode Alliance, …). Unaudited dependencies sit in an explicit **exemptions** list.
  - **C:** Policy per crate. Every dependency must satisfy the criteria the policy requires. **Delta audits** (version A→B) extend a full audit cheaply.
  - **X:** Audits are tied to versions, so a new version needs a delta audit.
  - **F:** Exemptions lists grow. Trust in an importer is itself unaudited.
- **cargo-crev:** a cryptographically signed web of trust. Reviews carry *thoroughness* (none/low/medium/high), *understanding*, and *rating* (dangerous to strong). Trust between reviewer identities is graded.
- **Unsafe audits:** `cargo-geiger` counts `unsafe` code. Rust separates a small `unsafe` trusted core behind safe interfaces, and the AWS-led effort to verify Rust's standard library **[?]** targets that core.
- **Lessons:**
  - **Named criteria with implies relations.** This is how to let companies add their own criteria without forking the scheme.
  - **Delta re-checks** when a pin moves (open questions B3, B5, B6).
  - **Importing someone else's checks is an explicit, recorded trust decision.** That is basis with provenance.
  - A visible exemptions list.
  - The safe/unsafe boundary mirrors the draft's `contact` field and the trusted-declaration list in Canon-C's own proofs.

### 1.10 CNCF, the Apache Incubator and the Eclipse lifecycle
- **CNCF** (sandbox < incubating < graduated, then archived):
  - **M:** Adoption, governance, contributor diversity, and for graduation a security audit and a best-practices badge.
  - **A:** The Technical Oversight Committee votes.
  - **X:** Periodic reviews; archiving.
  - **F:** Graduation read as a quality guarantee; sandbox read as endorsement, which CNCF explicitly says it is not.
- **Apache Incubator:** podlings must carry an "incubating" disclaimer. Graduation needs a diverse community, an Apache-style release process and IP clearance. Retired projects go to the Attic.
- **Eclipse Development Process:** proposal, incubation (with incubation branding and version rules), mature, archived. Release and graduation reviews; the Eclipse Management Organization does IP due diligence.
- **Lesson:** **Lifecycle maturity is an axis of its own, orthogonal to evidence.** Each of these schemes uses mandatory **disclaimers** to prevent endorsement confusion (open questions G4, L3, G12). Canon-C's home is Eclipse, so its lifecycle words are the natural vocabulary (G8).

### 1.11 Technology Readiness Levels (NASA, later EU and ISO 16290)
- **M:** Maturity from basic principles (TRL 1) to proven in operational use (TRL 9). From TRL 5–6 up, the key words are "**in relevant environment**".
- **A:** The program or project. **F:** Ambiguous for software; inflated; a single number per technology hides which environment was meant.
- **Lesson:** Evidence is specific to an environment. Canon-C already distinguishes **Runs / Builds / Proved / Pinned / Informational** per target (`docs/status.md`). The extension scheme should borrow those exact words, so that a target merely "built" is never read as "tested" (open question C8).

### 1.12 seL4, CompCert and CakeML — what "verified" means
- **seL4:**
  - The proofs, in Isabelle/HOL, cover functional correctness from abstract specification to C, integrity and confidentiality, and translation validation to binary on some architectures.
  - The *proof assumptions* are published: the hardware, boot and assembly code, cache/TLB management, DMA, and the compiler where binary validation is absent.
  - Proofs hold only for listed **verified configurations** per platform.
- **CompCert:** semantic preservation is proved in Coq. Its trusted base includes the Coq kernel, extraction, the OCaml toolchain, the assembler and linker, the formal C semantics itself, and unverified front-end parts. Csmith found bugs in CompCert only in the unverified parts (Yang et al., 2011).
- **CakeML:** a verified compiler, bootstrapped, with an end-to-end theorem down to machine code — the smallest trusted base of the three.
- **Lessons:**
  - **Every "verified" claim states its trusted base and configuration.** Canon-C does this already (`docs/verification.md`, "Trusted, not proved" and "The proved configuration").
  - An extension's E4 inherits all of that and **adds its own trusted declarations** (axioms, `admit`, assumed contracts of foreign functions). The sheet must list them, and the comparison rule should prefer the smaller trusted base.
  - The trusted base also ranks claims: proof plus prover agreement plus Coq-checked goals is stronger than one SMT prover. Canon-C's prover agreement figures (94.5% of prover-needed goals proved by all three provers; `docs/verification.md`) are a calibration point.

### 1.13 Frama-C/ACSL by contract
- **M:** WP proves each function against its contract, assuming the contracts of the functions it calls. Frama-C's consolidated property statuses separate:
  - **valid** (proved, with every hypothesis it relies on proved);
  - **valid under hypotheses** (proved, but some property it relies on is not);
  - **unknown**;
  - **considered valid** (assumed, for external specifications).
- **C:** This is assume-guarantee reasoning. An extension's proof is "valid under the hypothesis" that Canon-C's contracts hold. Canon-C proves those contracts *except* for the named VERIFY-NNN residuals.
- **Lesson:** **Composition of proofs should use exactly these statuses.** An extension proof that reaches a Canon-C function with a residual goal is "valid under hypotheses", and the sheet should say which hypotheses. The draft's "cite the VERIFY-NNN, do not re-argue" (`TESTING.md`, E4) is half of this; the status word is the other half.

### 1.14 MISRA Compliance:2020
- **M:** Compliance with a set of guidelines, against a **Guideline Re-categorisation Plan (GRP)**. Guidelines are Mandatory, Required or Advisory:
  - An organisation may raise any category, and may "disapply" Advisory ones.
  - It may never lower Mandatory guidelines; Required ones can be deviated but not re-categorised downward.
- **O:** The outcome is per project: Compliant, Compliant with deviations, or Not compliant. The evidence is a **Guideline Compliance Summary (GCS)**, one row per guideline.
- **Deviations and permits:**
  - **Deviation records** justify individual violations.
  - **Deviation permits** are pre-approved, reusable rationales for common patterns.
  - **Adopted code** (third-party code) has its own treatment.
- **A:** The project, typically assessed by the customer or an assessor.
- **F:** Unqualified checkers misreported as compliance. Blanket deviations.
- **Lessons:**
  - The **deviation permit** is exactly the mechanism open question E6 asks for: Canon-C's MISRA-DEV-NNN records become permits that extensions cite for the same macro pattern.
  - The **GCS** is the right sheet artefact at E3.
  - The **GRP** lets an industrial user re-categorise to their own context without forking the scheme.
  - Canon-C's own honesty — "not MISRA compliance", because of addon coverage and an unqualified tool (`docs/misra-campaign.md`, line 215) — must carry over: E3 should say "MISRA-checked with tool X, N rules covered", never "MISRA compliant", unless a qualified checker and a GCS exist.

### 1.15 Debian main / contrib / non-free
- **M:** Licence freedom, against the Debian Free Software Guidelines (DFSG).
  - `main`: DFSG-free, with all dependencies in main.
  - `contrib`: DFSG-free but **depends on something outside main**.
  - `non-free` / `non-free-firmware`.
- Maturity is a separate axis: the suites (unstable, testing, stable).
- **A:** The FTP masters. **C:** Dependency closure: `main` may not depend on `contrib`.
- **Lesson:** `contrib` is precisely "good itself, but depends on something lesser". It is the cleanest prior art for the draft's §4 rule that "a `registry` extension built on a `self` one is `self` for what it inherits", and for core reliance. Debian names that state instead of silently lowering the package. That suggests a visible marker (e.g. "inherits `self` from X") over a quietly downgraded field.

### 1.16 Linux kernel staging
- **M:** Drivers not yet up to kernel standards live in `drivers/staging`, each with a `TODO` file listing exit criteria. Loading one sets a **taint flag** (`C`) in the running kernel.
- **X:** Drivers that do not progress are removed.
- **Lessons:**
  - A holding area with **explicit exit criteria and expiry**.
  - A **taint that propagates to the composed system**, so any bug report shows that the lower-trust code was involved. A Canon-C analogue is a compile-time macro an extension defines when it is below some class, which a product can test (`#if` with `CANON_EXT_MIN_CLASS`).

### 1.17 Boost formal review
- **M:** Quality as judged by a community review, run by a review manager: accept, reject or conditional accept.
- **X:** **None.** Once accepted, a library is never reviewed again.
- **F:** Accepted libraries rot or lose their maintainers; quality varies widely across Boost.
- **Lesson:** A **one-time gate does not age**; labels need re-confirmation (open questions G5, E16).

### 1.18 AUTOSAR
- Classic Platform basic-software stacks come from vendors, often with ASIL claims. Conformance is tested by acceptance tests.
- **Implementation Conformance Classes ICC1–3** set *at which interface granularity* conformance is claimed: ICC1 a whole cluster, ICC2 per cluster, ICC3 per module **[?]**.
- The AUTOSAR C++14 guidelines were merged into MISRA C++:2023.
- **Lesson:** **The boundary at which a claim holds** is part of the claim. This bears on open question C4 (contact per module) and E7 (per-module E4). Canon-C's `integrations/autosar/` is checked only against stand-ins for the AUTOSAR headers (`BASELINE.md`, §3), which is exactly an "ICC-like boundary assumption".

### 1.19 Others worth one line each
- **FIPS 140-3 / CMVP:** levels 1–4. A certificate names exact module versions, and certificates **move to "historical" after 5 years** **[?]**. The clearest aging rule in the field.
- **EN 50128/50716 (rail):** SIL 0–4. Tools are in classes **T1/T2/T3** by whether their output can contribute to errors in the executable — a simple, transferable tool classification (E17).
- **ECSS-Q-ST-80C (space):** software criticality categories A–D, with an independent software verification and validation (ISVV) requirement for the higher ones.
- **Rust target tiers:** Tier 1 "guaranteed to work" (tests run), Tier 2 "guaranteed to build", Tier 3 "may build". The same idea as Canon-C's Runs/Builds wording, applied to platform support.
- **Kubernetes alpha/beta/GA and Python "provisional":** an **API stability** axis kept separate from quality (open question C9).
- **Ariane 5 (1996)** and **Therac-25:** the canonical failures of proven-in-use and reuse. Field-proven code (Ariane 4's inertial reference software; the earlier Therac models' software) failed once its environment or assumptions changed. Every "inherited trust" rule needs an **environment-and-assumptions match**.

---

## 2. Cross-cutting patterns

### 2.1 The axes of trust that mature schemes keep apart

| # | axis | examples | in the draft label? |
|---|------|----------|---------------------|
| 1 | **Required integrity** (how bad a failure is *in a use*) | DAL, ASIL, SIL, 62304 class | No, correctly: it belongs to the user (open question S1) |
| 2 | **Claim / scope** (what is asserted, the boundary, the configuration, the assumptions) | CC PP/ST/TOE, SEooC assumptions, 61508 safety manual, seL4 verified configurations | Partly: in the sheet, not the label. The "proved configuration" is missing (B8) |
| 3 | **Rigor of evidence** | EAL, SPARK levels, DO-178C objective sets, E0–E4 | `evidence` |
| 4 | **Depth of proof** (RTE only, key properties, full functional) | SPARK Silver/Gold/Platinum | **Missing**: folded into E4 |
| 5 | **Trusted base** (what the claim rests on, unproved) | seL4/CompCert assumptions, Frama-C "considered valid" | Canon-C has it; the extension sheet does not require it |
| 6 | **Independence of the checker** | DO-178C "with independence", 26262 I0–I3, 61508 person/department/organisation, CC accredited labs | `basis`, but conflated with visibility (open questions G11, C12) |
| 7 | **Visibility of evidence** | Best Practices Badge public answers, CC confidential evaluation reports | Folded into `basis` |
| 8 | **Provenance / route** (native, assessed afterwards, field-proven, foreign SOUP) | 61508 1S/2S/3S, 62304 SOUP, MISRA adopted code | **Missing**: foreign libraries live in the sheet only |
| 9 | **Composition** (what is inherited from dependencies) | Debian contrib, ASIL decomposition, CC composite, SLSA v1.0 dropping transitivity | `core reliance`, plus the min-rule in §4 |
| 10 | **Supply-chain integrity** | SLSA, signed releases | Missing |
| 11 | **Lifecycle / maturity / maintenance** | CNCF, Apache, Eclipse, TRL, staging | **Missing** (G5, R5) |
| 12 | **Freshness** (when last confirmed) | FIPS historical, CC archive, cargo-vet delta audits, Scorecard recomputation | Only the pin; no date or validity window (B3) |
| 13 | **API stability** | Kubernetes GA, Python provisional, Eclipse versioning | Missing (C9) |
| 14 | **Platform evidence by environment** | TRL "relevant environment", Rust target tiers, Canon-C Runs/Builds | `tier` says what is *needed*, not where it *ran* (C8) |
| 15 | **Licence** | Debian | In the sheet (F2) |

### 2.2 Six recurring failure modes, and what prevents each

| failure mode | seen in | guard |
|--------------|---------|-------|
| A level read outside its scope | EAL4 operating systems, "SIL 3 RTOS", "ASIL D capable" | The label carries a **scope id** (configuration plus assumptions); the short form is never shown without it |
| A single scalar hides the profile | Scorecard aggregate, TRL | Show the per-axis profile; compare by dominance, not by sum |
| Self-attestation inflation | Best Practices Badge, vendor-written STs | Basis always shown; public, challengeable answers; random spot re-checks |
| A one-time gate rots | Boost, old CC certificates | Validity window; automated re-confirmation; visible stale state |
| Inherited trust in a new environment | Ariane 5, Therac-25, unvalidated SEooC assumptions | Inherited claims are valid only under stated, matched assumptions |
| "Verified" with weak specs or a big hidden trusted base | weak Gold claims; criticisms of formal-methods marketing | Proof depth axis; mandatory list of trusted base and assumed contracts |

---

## 3. Transferable lessons

| # | lesson | source schemes | what it means here | open questions it bears on |
|---|--------|----------------|--------------------|----------------------------|
| L1 | Separate *required* integrity (set by the use) from *achieved* evidence (a property of the component); never assign the first | DO-178C, ISO 26262, IEC 61508, IEC 62304 | Keep refusing to say "fit for ASIL X". Publish an informative **crosswalk** from E-class evidence to standards' objectives, worded "may contribute to objective …" | S1, S2, C10 |
| L2 | Separate *what is claimed* from *how strongly it is checked* | Common Criteria PP/ST vs EAL; seL4 verified configurations | Each label points to a **claim scope**: proved configuration, flags, machine models, targets, assumptions of use | B8, C8, E9 |
| L3 | Proof has depth, not just presence | SPARK Stone→Platinum | Split E4 into at least RTE-free / key properties / full functional; the sheet lists the proved properties | E7, E8 |
| L4 | Levels are per unit; the product shows a profile | SPARK, AUTOSAR ICC, DO-178C partitioning | The label gives the extension's floor; the sheet gives a per-module profile; "beyond its class" becomes structured | E7, C4 |
| L5 | Reuse credit comes with integrator obligations | AC 20-148, SEooC, 61508 safety manual, CC composite | A mandatory **"assumptions of use"** section (the safety-manual analogue) from E2 up; an integrator checklist | S2, M10, M11 |
| L6 | Provenance is not quality, and it needs its own vocabulary | 61508 1S/2S/3S, 62304 SOUP, MISRA adopted code | A **route** value — native / adapted / wraps-SOUP — and a foreign-evidence slot that is cited, never adopted | F1, F4, F5, F6 |
| L7 | Independence is graded and named | DO-178C, 26262 I0–I3, 61508 assessment, CC labs | Split basis into checker independence (ordered) × evidence visibility | G11, C12, G10 |
| L8 | Composition: minimum by default; more only with an argued independence or an explicit hypothesis | Debian contrib, ASIL decomposition, Frama-C "valid under hypotheses" | Keep the min-rule; add the status "valid under hypotheses" for proofs; allow decomposition only with a stated non-interference argument | M1, C1 |
| L9 | Do not demand transitive levels on every axis | SLSA v1.0 dropped transitive L4 | Apply the min-rule only to core reliance, proof status and basis-for-inherited-code, not to lifecycle, stability or supply chain | M1 |
| L10 | Labels age: version-bound, re-confirmed, visibly expiring | FIPS historical, CC archive, cargo-vet delta audits, Boost as the counterexample | A **confirmed-at date and validity window**; stale labels shown as stale; delta re-checks on pin moves | G5, B3, B6, E16 |
| L11 | Lifecycle and maturity are their own axis, with disclaimers | CNCF, Apache, Eclipse, Linux staging | A status value — incubating / active / maintenance / stale / archived / withdrawn — and required disclaimers for first-party extensions | G4, G5, G6, L3, R5 |
| L12 | Named criteria with implies relations; import checks explicitly | cargo-vet | Let organisations define extra criteria (e.g. `crypto-reviewed`) that imply standard ones; record imported checks as such | C12, E17, L6 |
| L13 | Reusable deviation rationales; a per-rule summary | MISRA Compliance:2020 permits and GCS | Canon-C's MISRA-DEV and VERIFY records act as permits extensions cite; a GCS at E3; never the word "compliant" without a qualified tool | E6, S4 |
| L14 | Every "verified" claim states its trusted base | seL4, CompCert, CakeML, Canon-C itself | The E4 sheet lists Canon-C's trusted base by reference, plus every axiom, `admit` or assumed foreign contract the extension adds | E4, E8, F5 |
| L15 | Automate and recompute; show the profile, not an aggregate | OpenSSF Scorecard (and its Goodhart lesson) | One shared include-check script; scheduled re-runs of registry entries; no single total score | E2, E14, E16, R1 |
| L16 | Evidence is environment-specific: words for Runs vs Builds | TRL, Rust target tiers, Canon-C `docs/status.md` | The sheet lists each target as runs / builds / proved, with Canon-C's exact words | C8, E1 |
| L17 | Taint propagates into the composed system | Linux staging taint flag | Optional compile-time macros carrying each extension's class and route, so a product can `#error` below its threshold | G12, R3 |
| L18 | Tool trust is classified by what the tool can break | DO-330 TQL, 26262 TCL, EN 50128 T1–T3 | Classify replacement tools by impact (does their output carry a claim?) rather than judging them equivalent | E17 |

---

## 4. Eight design decisions these lessons imply

### Decision 1. Trust is a profile over named, independent axes; comparison is by dominance, never by score
- **Axes:**
  - Ordered within each axis: evidence (with proof depth), core reliance, checker independence, freshness, lifecycle.
  - Unordered (a different kind, not better or worse): domain, contact, tier, route, visibility.
- **Comparing two extensions:**
  - Compare only when they are in the **same domain code and claim the same scope** (the same functions, the same configuration).
  - Extension A **dominates** B if A is at least as high on every ordered axis.
  - Otherwise they are **incomparable**, and the registry shows the axis-by-axis difference (open question R6).
  - No total or weighted score: the Scorecard, EAL and TRL lessons all say it will be misread.
- **Against the baseline:** classify Canon-C's own modules with the same scheme, as calibration.
  - The proved units come out at the top: E4, `verified-only`, proved at ten machine models for `core/`, with prover agreement and Coq.
  - `queue.h` and `data/convenience/` come out as reviewed.
  - `algo/` and `util/` come out at whatever E2 or E3 their tests, MC/DC and sanitizers support.
  - This gives every reader a reference row: "this extension is at or above `util/str` on these axes; below `core/slice.h` on these."
  - It also demonstrates honestly that the core is not uniform, which the draft's "verified core" phrasing risks obscuring.
  - Facts: `BASELINE.md`, §3; `docs/status.md`.

### Decision 2. Split E4 by proof depth (SPARK) and allow per-module profiles
Sub-levels of E4:
- **E4.rte:** all functions proved free of run-time errors under `-wp-rte`, with contracts strong enough only for that (SPARK Silver).
- **E4.key:** named key properties proved and listed in the sheet (SPARK Gold).
- **E4.full:** a complete functional specification proved (SPARK Platinum).

How it applies:
- The label carries the extension's floor. The sheet carries a module-by-module table (module → E-class and depth).
- Open question E7 is then answered "both": the label floor, plus a structured per-module profile replacing "beyond its class".
- Canon-C's own contracts can be read against this ladder. Units with full postconditions over contents are nearer `full`.
- The same split might later apply below E4 (a "Bronze"-like flow and initialisation tier from Eva). That is optional.

### Decision 3. Every label points to a claim scope, kept apart from the evidence class (CC PP/ST, SEooC, safety manual)
The sheet gains a mandatory **Scope and assumptions of use** section, from E2 up:
- the proved or tested configuration (flags such as `CANON_*_FORCE_FALLBACK`, `CANON_NO_REQUIRE`, `CANON_LIFETIME_DEBUG` — open questions B8, M11);
- the machine models and targets, each as runs / builds / proved;
- the threading rules restated from `docs/thread-safety.md`;
- who owns `canon_contract_handler` (M10);
- the obligations on the integrator.

The label's short form includes a scope reference, e.g. `scope: cfg-A`, so it cannot be quoted without its boundary. This is the single strongest guard against the "EAL4 Windows" or "SIL 3 RTOS" failure mode.

### Decision 4. Add a provenance axis: route, and foreign evidence cited but never adopted
- `route` takes one of these values:
  - `native` (written under `METHODOLOGY.md` from the start — 61508 Route 1S analogue);
  - `adapted` (pre-existing code brought into conformance and assessed afterwards — Route 3S);
  - `wraps:<lib>@<version>` (an adapter over SOUP).
- **Proven in use should not be accepted as evidence.** Ariane 5 shows why, and the scheme has no way to measure field hours. Field data may at most be cited in the sheet.
- For a wrapped library, the sheet follows the 62304 SOUP template:
  - the requirements placed on it;
  - the pinned version;
  - its known-anomaly or CVE list evaluated at that pin (F4);
  - its own certificates or labels in a **separate foreign-evidence slot**, which never raises the extension's class (F5).
- This answers open questions F1–F6 coherently: a foreign library can carry more evidence than the extension and still be shown honestly.

### Decision 5. Split basis into checker independence (ordered) × evidence visibility
- **Independence ladder**, following DO-178C, 26262 I0–I3 and 61508's person/department/organisation levels:
  - `self` < `peer` (another person on the same team) < `org-internal` (a separate team or department) < `external` (another organisation, e.g. a customer) < `assessor` (an assessor accredited for a named standard).
  - `registry` is then **external plus public**, rather than a third peer value.
- **Visibility:** `private` / `on-request` / `public`.
- CLS-002 says a `self` label is "not lower in any field". That remains true for the *values*. But prior art is unanimous that independence *is* ordered for **how far a third party can rely without re-checking**, and the scheme should say so (open questions G11, C12). It also lets G10 be answered safely: list `external, private` labels in the registry as label-only rows, marked as such.

### Decision 6. Composition: minimum by default, hypotheses explicit, decomposition only when argued; no blanket transitivity
- **Keep** the §4 min-rule for core reliance, proof status and basis-for-inherited-code (Debian contrib), but make it *visible* — "inherits `self` from X" — rather than a silently lowered value.
- **Proof composition uses Frama-C's statuses.** An extension proof that relies on Canon-C contracts with open residuals is **"valid under hypotheses"** and lists the VERIFY-NNN records it inherits. This turns "cite, don't re-argue" (`TESTING.md`, E4) into a checkable status.
- **Decomposition** (ASIL-style), where an extension's E4 core is labelled apart from its E2 adapter, is allowed only with a stated non-interference argument. In single-process C that argument is weak: shared memory, the global handler. So the scheme should allow decomposition *of labels* (per module) but not *raising* a composite above its weakest module.
- **No transitive requirement** on lifecycle, stability, supply chain or licence (the SLSA v1.0 lesson). Answer M1 as "allowed", with the composition graph kept machine-readable (R1).

### Decision 7. Labels age visibly: confirmed-at date, validity window, delta re-check, lifecycle status, withdrawal
- Every label carries `confirmed <date>`. Past a window — for example, older than the registry's baseline by N Canon-C releases, or than a fixed period (B3) — the label is shown as **stale**, as with FIPS "historical" and CC archiving.
- Moving a pin triggers a **delta re-check** (the cargo-vet model): only fields the diff can affect are re-established, and core reliance is recomputed automatically (B6).
- A separate **lifecycle status** — `incubating / active / maintenance / stale / archived / withdrawn` — follows Eclipse's own lifecycle vocabulary (G8). `withdrawn` is the mechanism for false labels or serious defects (G6).
- Registry entries are re-run on a schedule (E16), as Scorecard does. A Boost-style one-time gate is the explicit anti-pattern.

### Decision 8. No integrity levels and no certification words — but give safety users the material they need
- Never use the words "certified", "compliant" (MISRA) or "SIL/ASIL/DAL-capable" in a label (C10).
- Publish a separate, informative **standards crosswalk** (S1, S2). It maps evidence items, not classes, to:
  - DO-178C Annex A objectives (and DO-333 for proofs);
  - ISO 26262-6 method tables and Part 8 cl. 12 qualification inputs;
  - IEC 61508-3 Annex A/B techniques and the Route 3S inputs;
  - IEC 62304 SOUP clauses.

  It must state that the user's assessor decides.
- **Adopt MISRA Compliance:2020 machinery at E3** (E6, S4):
  - a GCS per extension;
  - Canon-C's MISRA-DEV-NNN records citable as *deviation permits* for the same macro pattern;
  - users free to apply their own GRP.
  - Following `docs/misra-campaign.md`'s own honesty, the claim is "MISRA-checked by <tool>, <coverage>", not "compliant", unless a qualified checker produced the GCS.
- **Classify tools by impact** (DO-330 / 26262 TCL / EN 50128 T1–T3) instead of judging equivalence case by case (E17). A replacement tool whose output *carries* a claim — a prover, coverage, MISRA — needs more justification than one that only finds bugs.
- For E4, require the trusted-base list (seL4 and CompCert practice, already Canon-C's in `docs/verification.md`), plus every axiom or assumed contract the extension adds.

---

## 5. What different users want from the label

| user | what they want from a label | which axis serves it |
|------|-----------------------------|----------------------|
| An individual choosing a dependency | "Can I build on this safely, and is anyone maintaining it?" | Evidence floor, lifecycle, freshness, contact |
| An open-source project | A badge that is honest and cheap to keep true | Short form with basis, automated re-confirmation (R3, C11) |
| A company (commercial or in-house) | To reuse its own tools and keep evidence private, yet be credible to customers | Visibility split from independence; named custom criteria (cargo-vet); listing as label only (G10) |
| A safety integrator (automotive, avionics, rail, medical, industrial, space) | Scope and assumptions of use, configuration, trusted base, SOUP data, a crosswalk, change-impact data on re-pin | Decisions 3, 4, 7, 8 |
| An assessor | Traceability, an independence level, a pinned configuration, residuals with arguments, tool impact classes | Decisions 5, 6, 8; VERIFY and MISRA-DEV citations |
| Canon-C itself | No endorsement confusion; feedback on which contracts extensions lean on and which residuals they inherit | Lifecycle disclaimers (G4, L3); "valid under hypotheses" lists act as demand signals for proving more of the core |

---

## 6. Uncertainty

These recalled details should be checked against the primary sources before a record cites them:
- DO-178C objective counts per level, and the number with independence.
- Whether ISO 26262 Part 8 cl. 12 is restricted at ASIL D, and the cl. 14 service-hour thresholds.
- IEC 61508's "SC N+1 from independent elements" rule, and the exact clause numbers for the routes and for the independence of assessment.
- The CCRA archiving period, mutual recognition limits, and the status of CAP/ACO.
- The FIPS 140-3 five-year historical rule.
- Whether Best Practices badges lapse.
- The status of the SLSA Source track and the OSPS Baseline levels.
- The AUTOSAR ICC definitions.
- The scope of the effort to verify Rust's standard library.

The SPARK level definitions, the CC EAL names, SOUP, Debian's archive areas, Linux staging, cargo-vet's criteria and the CompCert/Csmith result I am confident of.

Files read for Canon-C and draft facts:
- Canon-C/docs/verification.md (lines 16, 466–557, 733)
- Canon-C/docs/status.md
- Canon-C/docs/misra-campaign.md (line 215)
- this repository/CLASSIFICATION.md
- this repository/TESTING.md
- this repository/BASELINE.md
- this repository/OPEN-QUESTIONS.md
- this repository/records/CLS-002.md

No repository was modified.