# Open questions

Decisions the scheme has not made yet. Until a question is answered, the
rule in its last column stands, as written in the document it cites. A
question is answered by a record in `records/` (CLS-NNN), which moves it
to "Answered" at the end of this file with a link to the record, and
changes the documents it affects.

Questions are grouped by area and numbered within it (G1, B1, …). A new
question takes the next number in its area; numbers are never reused.

| area | about | questions |
|------|-------|-----------|
| [G](#g-governance) | Who decides, who may register, what happens to entries | G4, G5, G8–G10, G13, G14 (G1–G3, G6, G7, G11, G12 answered) |
| [B](#b-the-baseline-and-pinning) | How this repository and extensions track Canon-C | B1–B8 |
| [M](#m-methodology) | The rules for building an extension | M1–M15 |
| [C](#c-the-classification-label) | The label's fields and values | C4–C9, C11 (C1–C3, C10, C12 answered) |
| [E](#e-evidence-and-testing) | The evidence classes E0 to E4 | E1–E6, E8–E19 (E7 answered) |
| [D](#d-domains) | The domain classes and codes | D1–D9 |
| [F](#f-foreign-libraries) | Wrapping outside libraries | F1–F3, F5, F6 (F4 answered) |
| [L](#l-licensing-and-legal) | Licences, disclosure, names | L2–L6 (L1 answered) |
| [V](#v-deviations) | Rule categories and deviations | V1–V5 |
| [P](#p-packages-and-deployments) | Labels on packages and deployments | P1–P5 |
| [T](#t-trust) | The tier of trust, comparison, calibration, profiles | T1–T16 |
| [S](#s-standards-and-certification) | Relation to safety and security standards, and regulation | S2–S6 (S1 answered) |
| [R](#r-the-registry-and-its-presentation) | The registry's format and where it is shown | R1–R6 |

Questions raised by CLS-001 and still open are given in full first; the
rest follow in tables.

---

## Raised by CLS-001

### E1. Minimum targets at E2

**The question.** `TESTING.md` asks, at E2, for one bare-metal target per
tier the extension claims below T2. Should it name the targets, as
Canon-C's CI does (for example Cortex-M4 for T1, MSP430X for T0)?

**Why it matters.** Unnamed, two extensions at E2 may have been checked on
targets that share nothing; named, E2 means the same everywhere but costs
every extension the same set-up.

**Current rule.** Any one target per tier, named in the entry.

### E2. Shared tooling for the include check

**The question.** E1's include check is specified, not written. Should
this repository provide it as a script every extension runs, so that core
reliance is computed the same way for all?

**Why it matters.** Core reliance is meant to be measured, not declared.
One script, pinned here with the baseline, makes it the same measure for
every entry; a script per extension makes it each extension's own reading
of the rules.

**Current rule.** Each extension writes its own check to the
specification in `TESTING.md`, E1.

### M1. Extensions built on extensions

**The question.** `CLASSIFICATION.md`, §4 lets an extension build on
another registered extension. Is that wanted, or should every extension
build on Canon-C alone?

**Why it matters.** Allowing it lets domains compose (a protocol over a
network stack over a thread library) but makes each label depend on
others, which must then be re-checked when they move. Forbidding it keeps
every label about Canon-C and one extension only.

**Current rule.** Allowed: the extension built on counts in footing at its
evidence class, and its assurance is shown beside the dependent's own for
the code it provides (`CLASSIFICATION.md`, §4).

---

## G. Governance

| # | question | why it matters | current rule |
|---|----------|----------------|--------------|
| G4 | Are there first-party extensions, kept in the `eclipse-canon-c` organization, and are they marked apart from others? | Users may read an organization's extensions as endorsed | Not addressed |
| G5 | What happens to an entry whose extension stops being maintained: kept with its last label, marked stale after a time, or removed? | A label holds at its pins only; an old pin silently ages | Kept; nothing marks it stale |
| G8 | Does this repository follow the Eclipse Foundation's project process (committers, IP review) as Canon-C does? | It lives in the same organization; extensions may bring third-party content | Not addressed |
| G9 | Should a change to the scheme that lowers existing labels need notice to their authors before it applies? | A CLS record can move many entries at once (`CLASSIFICATION.md`, §5) | The record names the entries it moves; no notice period |
| G10 | Should `REGISTRY.md` also list extensions whose labels were confirmed privately (for example `examined:assessor·shared`), as a label only, so that they can be found; and should the registry examine as well as replay? | Commercial extensions are otherwise invisible here, though they may be the most checked | Only labels the registry replayed are listed (`METHODOLOGY.md`, §9.3) |
| G13 | How does the registry learn of vulnerabilities in registered extensions and their foreign libraries (monitoring advisories against the machine-readable versions), and how long may an `advisory` stay unaddressed before revocation? | `SECURITY.md` makes both rules but sets no period and names no monitoring | `advisory` on learning; the period is to be set and published |
| G14 | Who are the "project's leads" who hear an appeal (`SECURITY.md`, §4), and how is a conflict of interest among reviewers handled? | A dispute process needs named people, and a reviewer may compete with the extension they review | Not named |

## B. The baseline and pinning

| # | question | why it matters | current rule |
|---|----------|----------------|--------------|
| B1 | How often does this repository move its own Canon-C pin: on each Canon-C release, on a schedule, or when needed? | Core reliance is computed against the baseline; a stale baseline misstates what is proved | When needed, by record |
| B2 | Should extensions pin a Canon-C release tag rather than a commit? | Canon-C freezes modules by release (v1.2.0); commits between releases may change contracts | A commit (M-1.1) |
| B3 | How old may an extension's Canon-C pin be, relative to this repository's, before its label is marked out of date? | Two entries at very different pins are not comparable | No limit |
| B4 | Should `BASELINE.md` be generated by a script from Canon-C's records instead of read by hand? | Hand-read facts drift; Canon-C's records change on most pushes | Read by hand, by record |
| B5 | What does an extension do when Canon-C changes a contract it relies on between pins? | Canon-C's frozen-module rule covers v1.2.0's modules; later ones may change | Re-pin and re-check (`CLASSIFICATION.md`, §3) |
| B6 | Must an extension's label be re-checked at every Canon-C pin this repository moves to, or only at the extension's own pin? | Core reliance can change when Canon-C proves or drops a unit | Core reliance recomputed at each baseline move (`CLASSIFICATION.md`, §3); other fields stay at the extension's pin |
| B7 | Should Canon-C point to this repository, and should its README's outdated "Scope" section be replaced by a pointer here? | Readers of Canon-C find the outdated list first | Not addressed; a change to Canon-C is Canon-C's decision |
| B8 | Should the baseline also record Canon-C's proved configuration flags (`CANON_CHECKED_FORCE_FALLBACK`, `CANON_BITS_FORCE_FALLBACK`, run-time checks off) so that an extension's proofs use the same? | Canon-C's proofs hold in that configuration only | Not recorded; E4 asks for the same toolchain, not the same flags |

## M. Methodology

| # | question | why it matters | current rule |
|---|----------|----------------|--------------|
| M2 | How does an extension consume Canon-C: a git submodule, a build system's fetch, a system install, or a copied tree? | A copied tree is easy to patch, against M-1.2 | Not stated; M-1.2 forbids modifying it |
| M3 | Is a build system required (CMake, as Canon-C uses), or is any allowed? | A shared one lets this repository provide shared CI | Not stated |
| M4 | Must extensions be C99, or may an extension that needs it require C11 (atomics, `<threads.h>`)? | `EXE.LF` and `EXE.THR` are much simpler on C11 | Not stated; E1 builds at C99 with `-Werror` |
| M5 | Must extensions honour `CANON_NO_GNU_EXTENSIONS`, building without GNU C or C23 conveniences? | Canon-C does; CompCert and strict toolchains need it | Yes, at E1 (`TESTING.md`) |
| M6 | Should this repository allocate prefixes (M-4.1), so that two extensions never collide? | Two extensions with one prefix cannot be linked together | Each chooses its own |
| M7 | Should extensions share one way of composing errors across extensions (a common error enum, or a convention for mapping one into another)? | A program using three extensions has three error types | Each extension has its own (M-3.5) |
| M8 | Should `semantics/diag.h`'s context chains be required for errors that cross an extension's boundary? | Canon-C provides it for exactly this; optional use means uneven diagnostics | Not required |
| M9 | Should there be one allocator interface for extensions (arena, pool, or a hook shape) that foreign libraries' allocation is routed through? | M-6.4 asks for caller-supplied allocation but names no shape | Not stated |
| M10 | May an extension set or replace `canon_contract_handler`, Canon-C's one global? | Two extensions that both set it conflict; the program should own it | Not stated |
| M11 | Must an extension build and pass with Canon-C's other configurations: `CANON_LIFETIME_DEBUG`, `CANON_NO_REQUIRE`, the `FORCE_FALLBACK` flags? | Canon-C's tests and proofs run in different configurations; an extension may work in one only | Not stated |
| M12 | Is the five-file layout (M-3.3) required for an extension's generic modules, or one option? | Separate compilation and overridable names depend on it | One of two allowed shapes |
| M13 | Is a `.c` file acceptable for whole domains (networking, storage, devices), where header-only is impractical? | M-3.2 makes each `.c` a justified departure; for some domains every extension departs | Each justified in records |
| M14 | Should an extension's repository have a standard layout (folders, test tree, records, CI file names)? | A standard layout lets one script check every extension | Not stated |
| M15 | From which class must an extension keep records (M-8): E0, E1, or only from E2 where CI evidence begins? | Records are the discipline Canon-C's evidence rests on; requiring them at E0 raises the bar to be listed | Not stated |

## C. The classification label

| # | question | why it matters | current rule |
|---|----------|----------------|--------------|
| C4 | Should contact be given per module, not per extension, so that `pure` parts are visible beside a `callback` part? | The most outward value hides the rest | Per extension, the most outward |
| C5 | Should the label carry the wrapped foreign library and its version? | The foreign library decides much of the behaviour | In the entry, not the label |
| C6 | How is an extension that is truly in two domains classified (TLS is cryptography and networking)? | One code may mislead a reader looking under the other | Its main purpose's code, the others listed |
| C7 | Is the list of named tier requirements (`domains/README.md`) closed, or may an entry name a new one without a record? | An open list fragments the tier field | Added by record |
| C8 | Should the label say which architectures and compilers the extension ran on? | Canon-C's evidence is per target; an E2 on x86-64 only differs from one on Cortex-M | In the entry, not the label |
| C9 | Should the label carry API stability (versioned, frozen, experimental)? | Builders need to know what will change | Not carried |
| C11 | Should the label's short form fit a badge, and what is that form? | Extensions will want to show their label in their README | Not defined; see R3 |

## E. Evidence and testing

| # | question | why it matters | current rule |
|---|----------|----------------|--------------|
| E3 | Is MSVC required at E2, or only where the extension supports Windows? | Many embedded extensions never target Windows | Required unless the tier excludes Windows |
| E4 | What fuzzing is enough at E2: a duration, a corpus, a coverage figure? | "Fuzzed" alone can mean a minute | Not stated |
| E5 | Is there a minimum MC/DC figure at E3, or only a figure with each miss explained? | A threshold is comparable; an explanation is honest | A figure, each miss covered or explained |
| E6 | At E3, which MISRA C:2012 rules must be met, and may an extension cite Canon-C's deviation records (MISRA-DEV-NNN) for the same pattern instead of arguing it again? | Extensions using Canon-C's macros will hit the same rules (20.7, 19.2) | Every finding fixed or argued; citing Canon-C's records for Canon-C's own code only |
| E8 | Can other verifiers count for E4: CBMC, VeriFast, Coq-only proofs, or abstract interpretation (Eva) alone? | Some domains suit other tools better; WP is weakest at the heap and concurrency | WP with Canon-C's pinned toolchain |
| E9 | Should E4 require proofs at more than one machine model, as Canon-C's `core/` has at ten? | A proof at x86-64 says nothing about type sizes on a 32-bit target | One model, named |
| E10 | Should Eva, E-ACSL, Aorai or MetAcsl (which Canon-C runs) be part of a class? | They give evidence WP does not, about call order and cross-cutting rules | Not part of any class; may go under "beyond its class" |
| E11 | Should builds with CompCert count as evidence at some class? | Canon-C runs them, as informational | Not part of any class |
| E12 | What evidence of concurrency correctness beyond ThreadSanitizer is expected for `EXE.*` (model checking, stress tests, a memory-model proof)? | ThreadSanitizer sees only the interleavings the tests run | ThreadSanitizer at E3 |
| E13 | What evidence of constant-time behaviour is expected for `CMP.CRYPT`? | Tests cannot show it; the domain page asks only that the method be named | Named, or said not checked |
| E14 | Should this repository provide reusable CI (GitHub Actions for Frama-C set-up, MISRA, coverage) so that extensions run the same checks the same way? | Canon-C's set-up is in its own repository and is not packaged for reuse | Not provided |
| E15 | Who pays for heavy CI (Frama-C proofs, many targets) for community extensions? | E4 can take hours of runner time per push | The extension's own CI |
| E16 | Should the registry re-run, or re-read, an extension's CI on a schedule to confirm its label still holds? | A label checked once may stop holding unnoticed | Checked at registration and on each update |
| E17 | How is a replacement for a baseline tool judged equivalent (a commercial MISRA checker, coverage tool or compiler in place of the free one)? | `TESTING.md` lets the owner's tools replace the baseline, stating what each checks; nothing says how much difference is acceptable | The sheet states the differences; no rule judges them |
| E18 | How long must evidence be retained, and in what form, for a label kept outside the registry? | Industrial users may keep evidence for a product's lifetime; individuals may keep none | For as long as the label is given (`TESTING.md`, "What counts as evidence") |
| E19 | Must the tools of `tools/` themselves be checked (tests, pinned versions) before their output counts as measured? | A wrong include or footing check gives every label a wrong footing | Not stated |

## D. Domains

| # | question | why it matters | current rule |
|---|----------|----------------|--------------|
| D1 | Are the five classes and nineteen codes the right cut? | The cut by what code touches is CLS-001's choice; a cut by subject is the usual one | Five classes, nineteen codes |
| D2 | Where do domains not yet named go: text and Unicode, regular expressions, dates and calendars, geometry, image and audio codecs, machine-learning inference, configuration formats, command-line parsing, inter-process communication, process management? | A builder with such a library has no code to register under | Not placed; a new code is added by record |
| D3 | Where do extensions that add data structures or algorithms Canon-C lacks (trees, graphs, general-purpose allocators) go, and when should they be proposed to Canon-C instead? | The line between an extension and a missing Canon-C module is Canon-C's scope rule | Partly answered: `METHODOLOGY.md`, §10 gives signs either way, from Canon-C's acceptance criteria; Canon-C decides what it accepts. Open: whether this repository should propose candidates to Canon-C |
| D4 | Is `ENV.HW` too broad (registers, buses, drivers, DMA)? | Drivers for one part and a bus protocol differ in every obligation | One code |
| D5 | Does `PLT` belong in the scheme, since it is not run in the program? | Test frameworks and toolchains are not "built on" Canon-C the way the others are | A class of its own |
| D6 | Should domain pages name candidate foreign libraries once they have been assessed under this scheme? | Builders want a starting point; Canon-C's outdated list is the only one now | None named |
| D7 | Should the domain pages' "Canon-C already provides" be checked by a script against the baseline? | They cite headers and their proof status, which change with the pin | Read by hand |
| D8 | Are the class repositories' names right: `computation`, `concurrency` (for `EXE`, which also holds clocks and schedulers), `io` (for `ENV`), `interaction`, `platform`? | Names are hard to change once repositories and links exist | As `domains/README.md` lists them, planned |
| D9 | Who maintains each class repository, and must their extensions be registered here, or may they keep their labels themselves? | The project's own extensions set the example | Not stated |

## F. Foreign libraries

| # | question | why it matters | current rule |
|---|----------|----------------|--------------|
| F1 | Who assesses a foreign library's fit, and is that assessment kept here, reusable by the next extension that wraps the same library? | Two extensions wrapping one library would repeat the work, and may disagree | Assessed per extension, in its entry |
| F2 | Which licences are acceptable for a wrapped library: copyleft (GPL, LGPL) too, or permissive only? | Canon-C is permissive and states no copyleft obligation; a GPL dependency changes that for users | Named and compatibility stated (M-6.7); none forbidden |
| F3 | May the foreign library's source be copied into the extension's repository, or must it be fetched at a pinned version? | Copied source can drift from upstream and from its security fixes | Pinned (M-6.6); how it is obtained is not stated |
| F5 | Can a foreign library's own evidence (a certified RTOS, a verified crypto library) be cited in the entry, and how is it shown so that it is not read as the extension's? | Some foreign libraries carry more evidence than the extension | Named, not adopted (`TESTING.md`, "What no class covers") |
| F6 | Should a foreign library that keeps global state or owns the main loop be allowed under every class, or capped below some? | `global` and `callback` contact limit what Canon-C's conventions guarantee | No cap; contact is its own field |

## L. Licensing and legal

| # | question | why it matters | current rule |
|---|----------|----------------|--------------|
| L2 | Must extensions disclose AI-generated content as Canon-C does? | Canon-C's licensing (CC0 for AI-generated portions) follows the Eclipse Foundation's guidance; extensions in the organization may need to too | Disclosed "as Canon-C does" (M-3.4) |
| L3 | May an extension use "Canon-C" or "canon-" in its name? | The name belongs to an Eclipse project; a name can read as endorsement | Not addressed |
| L4 | Do contributions to this repository need the Eclipse Contributor Agreement? | Required for Eclipse projects | Not addressed; see G8 |
| L5 | What licence must the templates carry when copied into an extension? | They are copied verbatim | Not addressed; the repository's licence (L1, answered) covers its text as published |
| L6 | May the scheme's own text (rules, domain pages, templates) be copied into a company's internal process documents, and on what terms? | Commercial users will want to adopt it inside their own quality systems | Not addressed; the repository's licence (L1, answered) covers its text as published |

## V. Deviations

| # | question | why it matters | current rule |
|---|----------|----------------|--------------|
| V1 | Is each rule's category right (`DEVIATIONS.md`, §2)? In particular: header-only (M-3.2) is Advisory, though a `.c` file is a real change for users; public headers only (M-1.3) is Required, not Mandatory | Too strict, and every networking extension carries deviations; too loose, and the label hides what users rely on | As `DEVIATIONS.md`, §2 lists them |
| V2 | Should a class not be reached when pins or deviations pass a limit (for example pinned tests over 5% of tests), so that pinning everything cannot buy a class? | Without a limit, a class can be reached by pinning every failure | No limit; counts are shown in the sheet |
| V3 | Should Advisory deviations also be counted in the label? | Some readers want to see all departures at a glance | Required only |
| V4 | How may the owner of a label kept outside the registry share deviations with the index anonymously, so that rules can be tested on private extensions too? | Most deviations may be in private extensions | Allowed, format not defined |
| V5 | What is the process for an extension to ask for a scheme exception, rather than carry a deviation? | One extension's deviation may be the first sign of a wrong rule | A CLS record; three registered deviations open a review (`DEVIATIONS.md`, §5) |

## P. Packages and deployments

| # | question | why it matters | current rule |
|---|----------|----------------|--------------|
| P1 | What are the full rules for a package to carry a classification: which package ecosystems first, and what level of provenance (for example a SLSA level)? | Packages are how most users will get extensions | The four conditions of `ARTIFACTS.md`, §3 |
| P2 | What exactly is a deployment's trust summary: its fields, how the weakest value is taken per field, how components at different Canon-C commits are shown? | Products will want to show what they rest on | Components listed, each with its label and assurance; no summary label (`ARTIFACTS.md`, §4) |
| P3 | Which bill-of-materials format carries labels (SPDX, CycloneDX, both), and how is a label embedded in it? | Tools must read labels to match advisories and build summaries | Either; embedding not defined |
| P4 | May a package built by a third party (a distribution, a vendor SDK) refer to an extension's label, and who checks it was built as classified? | Most packages are not built by the extension's authors | Allowed under `ARTIFACTS.md`, §3's four conditions; no one checks |
| P5 | Should Canon-C itself, packaged, carry a label under this scheme, as the reference point for its extensions' packages? | A deployment's summary starts with Canon-C | Not addressed; to be considered with the trust tiers |

## T. Trust

| # | question | why it matters | current rule |
|---|----------|----------------|--------------|
| T1 | Should short grade words exist as an optional shorthand for common tiers of trust (for example "Proved" for E4 on E4 with replayed assurance)? | Readers like one word; one word hides which component is weak, and made Canon-C's proved core read "Shown" in the analysis | No grade words; the tier of trust is the pair (`TRUST.md`, §1) |
| T2 | How are replay and examination statements signed and kept: which mechanism (for example Sigstore or GPG), whose keys, where stored, how a reader verifies them? | AS-1 binds statements to commits; without signatures, anyone can write one | Named, dated and bound to the commits they cover; no signature required yet |
| T3 | The fact file and the footing tool: generated from which Canon-C records, at what granularity (function × instantiation × machine model × configuration), by whom, and checked how? | Footing by hand is slow and error-prone; the tool makes it the same for everyone | By hand from `CALIBRATION.md` (`tools/README.md`, `footing-check`) |
| T4 | Time limits: how long may an advisory stay unaddressed before withdrawal; after how long without a commit or an answer is an extension `unmaintained`; how old may a replay be before the label is flagged? | Without numbers, the rules cannot be applied the same way twice | Not set (`SECURITY.md` says the registry sets and publishes them) |
| T5 | Should status gain `frozen` (a pin held deliberately, with a support-end date), `stale` (no replay for a time) and `drifted` (the Canon-C functions it runs changed after its pin)? | Safety programmes freeze pins on purpose; others go stale without anyone noticing | The five values of `SECURITY.md`, §2 |
| T6 | The first profiles (`production`, `security-exposed`, `proved`, `core-parity`) and their thresholds | Profiles answer "is it enough for me?"; without published ones, every user invents an incompatible one | Profiles defined (`TRUST.md`, §8); none published |
| T7 | Should this repository replay Canon-C's baseline, so that `CALIBRATION.md`'s rows read `replayed` rather than `shown`; and which of Canon-C's runs can be replayed at all (some need licensed tools or special runners)? | The reference rows carry the core's assurance into every comparison | `shown·public` for every row (`CALIBRATION.md`, CAL-4) |
| T8 | Contact, made exact: is a caller-owned stateful object (Canon-C's `Arena`, `Vec`) `handle`? Is writing a process stream (`stdout`) `global`? Should `none` be added for code that does not run in the product (`PLT`)? Is contact given per configuration (`CANON_LIFETIME_DEBUG` changes `arena_init`)? | The analysis found three designers placing `arena.h` differently: the definition does not decide every case | As `CLASSIFICATION.md`, §1.3 |
| T9 | Which builds are "equivalent to Canon-C's proved configuration" for footing: run-time checks on or off; GCC/Clang builtins or the portable fallbacks; C99 or later (`CANON_DEFAULT_ALIGN` changes); a C library with `memset_s`? | FT-2 credits E4 only in that configuration; shipped builds differ from it in ways Canon-C lists | As Canon-C's `docs/verification.md`, "The proved configuration", read by hand |
| T10 | Comparing two versions of the same extension: what changed, which components fell, which runs must be replayed again (a delta replay)? | Distributions, integrators and auditors need it at every upgrade | Not defined; each version is classified in full |
| T11 | Should proofs in other tools (CBMC, VeriFast, Isabelle, Eva alone) count for something on the evidence scale, as a new value rather than as E4? | Some domains suit other tools better; E4 must keep one meaning to compare with Canon-C | Recorded in the sheet; never E4 |
| T12 | Scheme versions: should the scheme carry a version of its own (major.minor), with a migration note per major version saying which values are unchanged? | Labels under different versions must be comparable where nothing changed | The latest CLS record (`CLASSIFICATION.md`, §1.8) |
| T13 | How is an extension compared with an alternative not built on Canon-C (a standalone library with its own evidence)? | It is the comparison integrators actually face | Not compared; the foreign evidence is shown beside, unranked |
| T14 | Should an integrator be able to record a replay in their own configuration (`replayed-in-use`) without issuing a new label? | Integrators re-check what they use; that work is otherwise lost | Not defined |
| T15 | Should a label name the repository's identity, so that a fork at the same commit cannot show its parent's label under a new name? | Forks are allowed by the licence; labels must not move with them silently | The sheet names the sources; nothing binds the label to them |
| T16 | Should students and teachers have a sandbox form of the label that tools and the registry never show as a real one? | Learning by classifying is useful, and must not be mistaken for the real thing | Not defined |

## S. Standards and certification

| # | question | why it matters | current rule |
|---|----------|----------------|--------------|
| S2 | Should entries say what an extension would need for tool qualification or certification evidence, without claiming it? | Canon-C's README calls its records "reusable as certification evidence"; extensions will want the same | Not addressed |
| S3 | Should security weakness classifications (CWE, CERT C) be tracked per extension beyond clang-tidy's CERT checks at E3? | Canon-C maps its checks to CWE (`docs/cert-cwe.md`) | Only E3's checks |
| S4 | Should coding standards other than MISRA C:2012 be accepted at E3 (MISRA C:2023, CERT C alone, AUTOSAR C guidelines)? | Users in other industries follow other standards | MISRA C:2012 with Cppcheck's addon |
| S5 | How does the EU Cyber Resilience Act bear on the registry and on extensions: is this project an open-source steward, and must the registry stay free of fees to remain one? | Commercial users will rely on labels as due-diligence evidence | The scheme describes evidence and interprets no regulation (`CLASSIFICATION.md`, §0); not otherwise addressed |
| S6 | Does the revised EU Product Liability Directive, or any other regime, make a label or a reviewer's check a source of liability, and what wording must labels and attestations use to avoid it? | A label shown in a product's documentation may be cited after a defect | A label is a statement of what was observed, not a warranty (`CLASSIFICATION.md`, §0); to be reviewed with Eclipse legal (G8) |

## R. The registry and its presentation

| # | question | why it matters | current rule |
|---|----------|----------------|--------------|
| R1 | Should the registry also be machine-readable (YAML or JSON), with `REGISTRY.md` generated from it? | Tools and the website can then read it; a table edited by hand drifts | Markdown only |
| R2 | Should an entry keep the history of its labels, not only the current one? | A lowered class should stay visible | A history table in the entry |
| R3 | Should extensions show a badge of their label, and who keeps it true? | A badge outlives the label it shows | Not defined |
| R4 | Should the registry appear on the project website (`eclipse-canon-c/project-website`)? | That is where most readers start | Not addressed |
| R5 | Should the registry list extensions that are planned or wanted, not only those built? | Builders could see which domains need work | Built extensions only |
| R6 | How are two extensions in the same domain compared, if at all? | Readers will choose between them | Only by their labels |

---

## Answered

| # | question | answer | record |
|---|----------|--------|--------|
| G1 | Who assigns a label: this repository's maintainers, a reviewer other than the extension's author, or the author with review? | By who confirms it, shown as its assurance: the authors alone (`claimed`, `shown`), a non-author who replays it (`replayed`), an examiner outside their organization (`examined`); restated by CLS-005, which replaced basis with assurance | [CLS-002](records/CLS-002.md) |
| G2 | Must an extension be open source, with public CI, to be registered? | To be registered, yes: the registry replays from public sources, runs and records. To be classified, no: evidence need only be available to whoever relies on the label, as its visibility says (restated by CLS-005) | [CLS-002](records/CLS-002.md) |
| G3 | Can a commercial or closed extension be listed at all, for example at E0 only? | Yes, outside the registry: a closed extension's owner keeps its label, confirmed privately if wanted (`replayed` or `examined`, `private` or `shared`). Whether the registry should also list such labels is G10 (restated by CLS-005) | [CLS-002](records/CLS-002.md) |
| L1 | Licence of this repository: should it follow Canon-C (MIT, with AI-generated portions also CC0-1.0)? | Yes: MIT for human-authored content, AI-generated portions also CC0-1.0, as Canon-C, with the same AI notice (`LICENSE`, `AI-USAGE.md`) | [CLS-003](records/CLS-003.md) |
| C10 | Should a label say anything about suitability for safety-related use? | No: a label names no standard and no level under one; a sheet may carry assessor's notes listing artefacts, claiming nothing (`CLASSIFICATION.md`, §0) | [CLS-004](records/CLS-004.md) |
| S1 | Should the scheme map its evidence classes to standards' objectives (DO-178C, ISO 26262, IEC 61508, IEC 62304)? | No mapping in the label or the sheet. The scheme produces and describes evidence; any mapping to a standard lives outside the label, with its own disclaimer (`CLASSIFICATION.md`, §0) | [CLS-004](records/CLS-004.md) |
| F4 | Must an entry track security advisories (CVEs) against the wrapped library's pinned version? | Yes, for registered entries: a known vulnerability in the extension or a pinned foreign library moves the entry to `advisory`; foreign library versions are kept machine-readable for matching (`SECURITY.md`, §2, §3) | [CLS-004](records/CLS-004.md) |
| G6 | Can an entry be refused or removed, for example after a security defect, or a label found false? | Yes: an entry has a status (`active`, `advisory`, `suspended`, `withdrawn`, `unmaintained`), and a label is withdrawn for four listed reasons only, by record, the entry staying visible (`SECURITY.md`, §2, §5) | [CLS-004](records/CLS-004.md) |
| G7 | How is a disputed label settled? | By a dispute record (`DSP-NNN`): 30 days for the owner, a decision by a reviewer who did not give the label, one appeal; the registry rules on `registry` labels only (`SECURITY.md`, §4) | [CLS-004](records/CLS-004.md) |
| C1 | `ownership.h`'s annotations and core reliance: does reaching `ownership.h` for its annotations alone lower it? | No, as a principle rather than an exception: code that expands to nothing does not lower footing; a macro that generates functions counts as the code it generates (`TRUST.md`, FT-4) | [CLS-005](records/CLS-005.md) |
| G11 | What makes a checker independent enough for basis `independent`: not an author, not in the same team, not in the same organization? And is any competence asked of them? | By separation: `peer` (the author's organization, another team), `external` (another organization, named), `assessor` (another organization under a competence regime the sheet names); an examination must be `external` or `assessor`; every `external` or `assessor` statement declares its interests (`TRUST.md`, §4) | [CLS-005](records/CLS-005.md) |
| G12 | How may a `self` or `independent` label be shown publicly (in product documentation, on a website, as a badge) without being read as reviewed by this repository? | With its assurance, always: the assurance says who confirmed it and who can see the evidence, and a replay by this repository is named as the registry's (`TRUST.md`, §4, AS-4). A label shown without its assurance is not a label under the scheme | [CLS-005](records/CLS-005.md) |
| C2 | Should core reliance list the headers that are not units, rather than give one of three values? | Replaced: core reliance gives way to footing, the lowest class of the Canon-C code the extension runs as it uses it, worked out per function (`TRUST.md`, §3) | [CLS-005](records/CLS-005.md) |
| C3 | Is `reviewed` (Canon-C's `queue.h`, `data/convenience/`) worth a value of its own? | No: "reviewed" is a note beside the class the tests support, not a value (`TRUST.md`, FT-5) | [CLS-005](records/CLS-005.md) |
| C12 | Should basis have finer values, for example one for an accredited third-party assessor apart from a customer or another team? | Yes, as a separation beside the assurance: `peer`, `external`, `assessor` (`TRUST.md`, §4) | [CLS-005](records/CLS-005.md) |
| E7 | Can E4 be given to part of an extension (proved modules) while the rest is E3, or must the whole be proved? | Per module: the label shows the floor over the public modules and a subset marker for proved ones (`E2 [P 2/3]`); a proved module below E3 shows `E2+P` (`TRUST.md`, §2) | [CLS-005](records/CLS-005.md) |
