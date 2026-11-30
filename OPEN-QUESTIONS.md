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
| [G](#g-governance) | Who decides, who may register, what happens to entries | G1–G9 |
| [B](#b-the-baseline-and-pinning) | How this repository and extensions track Canon-C | B1–B8 |
| [M](#m-methodology) | The rules for building an extension | M1–M15 |
| [C](#c-the-classification-label) | The label's fields and values | C1–C11 |
| [E](#e-evidence-and-testing) | The evidence classes E0 to E4 | E1–E16 |
| [D](#d-domains) | The domain classes and codes | D1–D7 |
| [F](#f-foreign-libraries) | Wrapping outside libraries | F1–F6 |
| [L](#l-licensing-and-legal) | Licences, disclosure, names | L1–L5 |
| [S](#s-standards-and-certification) | Relation to safety and security standards | S1–S4 |
| [R](#r-the-registry-and-its-presentation) | The registry's format and where it is shown | R1–R6 |

Five questions were raised by CLS-001 and are given in full first; the
rest follow in tables.

---

## Raised by CLS-001

### C1. `ownership.h`'s annotations and core reliance

**The question.** An extension that reaches `core/ownership.h` only for
its annotation macros (`owned()`, `borrowed()`, `moved()`, `dropped()`),
which expand to no code, is counted `verified-only` if it is otherwise.
Should this exception stand, or should `ownership.h` be treated as any
other header that is not a verification unit?

**Why it matters.** M-3.6 requires the annotations at every boundary, so
nearly every extension reaches `ownership.h`. Without the exception, no
extension could be `verified-only`, and none could reach E4.

**Current rule.** The exception stands for the annotations;
`DEFINE_OWNED` and `DEFINE_BORROWED`, which generate functions no Canon-C
proof covers, make an extension `mixed` (`CLASSIFICATION.md`, §1.5).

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

### L1. Licence of this repository

**The question.** Canon-C is MIT, with AI-generated portions also
dedicated to the public domain under CC0-1.0. Should this repository
follow it?

**Why it matters.** The templates are meant to be copied into extensions'
repositories; their licence decides on what terms.

**Current rule.** None: the repository has no licence file yet.

### M1. Extensions built on extensions

**The question.** `CLASSIFICATION.md`, §4 lets an extension build on
another registered extension. Is that wanted, or should every extension
build on Canon-C alone?

**Why it matters.** Allowing it lets domains compose (a protocol over a
network stack over a thread library) but makes each label depend on
others, which must then be re-checked when they move. Forbidding it keeps
every label about Canon-C and one extension only.

**Current rule.** Allowed, with core reliance no higher than the extension
built on, and the lower evidence class stated for the composed code.

---

## G. Governance

| # | question | why it matters | current rule |
|---|----------|----------------|--------------|
| G1 | Who assigns a label: this repository's maintainers, a reviewer other than the extension's author, or the author with review? | A label assigned by its own author is a claim, not a classification | Assigned on review of a pull request (`METHODOLOGY.md`, §9); who reviews is not stated |
| G2 | Must an extension be open source, with public CI, to be registered? | Evidence is "a run anyone can open" (`TESTING.md`); a private extension cannot show it | In effect yes, since evidence must be open; not stated as a rule |
| G3 | Can a commercial or closed extension be listed at all, for example at E0 only? | Industrial users may build on Canon-C without publishing | Not addressed |
| G4 | Are there first-party extensions, kept in the `eclipse-canon-c` organization, and are they marked apart from others? | Users may read an organization's extensions as endorsed | Not addressed |
| G5 | What happens to an entry whose extension stops being maintained: kept with its last label, marked stale after a time, or removed? | A label holds at its pins only; an old pin silently ages | Kept; nothing marks it stale |
| G6 | Can an entry be refused or removed, for example after a security defect, or a label found false? | The registry is read as a list of things fit to build on | Not addressed; a lowered class (`CLASSIFICATION.md`, §3) is the only mechanism |
| G7 | How is a disputed label settled? | Authors will disagree with a lower value | Not addressed |
| G8 | Does this repository follow the Eclipse Foundation's project process (committers, IP review) as Canon-C does? | It lives in the same organization; extensions may bring third-party content | Not addressed |
| G9 | Should a change to the scheme that lowers existing labels need notice to their authors before it applies? | A CLS record can move many entries at once (`CLASSIFICATION.md`, §5) | The record names the entries it moves; no notice period |

## B. The baseline and pinning

| # | question | why it matters | current rule |
|---|----------|----------------|--------------|
| B1 | How often does this repository move its own Canon-C pin: on each Canon-C release, on a schedule, or when needed? | Core reliance is computed against the baseline; a stale baseline misstates what is proved | When needed, by record |
| B2 | Should extensions pin a Canon-C release tag rather than a commit? | Canon-C freezes modules by release (v1.2.0); commits between releases may change contracts | A commit (M-1.1) |
| B3 | How old may an extension's Canon-C pin be, relative to this repository's, before its label is marked out of date? | Two entries at very different pins are not comparable | No limit |
| B4 | Should `CANON-C-BASELINE.md` be generated by a script from Canon-C's records instead of read by hand? | Hand-read facts drift; Canon-C's records change on most pushes | Read by hand, by record |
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
| C2 | Should core reliance list the headers that are not units, rather than give one of three values? | `mixed` covers one `util/` include and fifty alike | Three values; the include check's output is in the entry |
| C3 | Is `reviewed` (Canon-C's `queue.h`, `data/convenience/`) worth a value of its own? | It is a short list; folding it into `mixed` simplifies the label | A value of its own |
| C4 | Should contact be given per module, not per extension, so that `pure` parts are visible beside a `callback` part? | The most outward value hides the rest | Per extension, the most outward |
| C5 | Should the label carry the wrapped foreign library and its version? | The foreign library decides much of the behaviour | In the entry, not the label |
| C6 | How is an extension that is truly in two domains classified (TLS is cryptography and networking)? | One code may mislead a reader looking under the other | Its main purpose's code, the others listed |
| C7 | Is the list of named tier requirements (`domains/README.md`) closed, or may an entry name a new one without a record? | An open list fragments the tier field | Added by record |
| C8 | Should the label say which architectures and compilers the extension ran on? | Canon-C's evidence is per target; an E2 on x86-64 only differs from one on Cortex-M | In the entry, not the label |
| C9 | Should the label carry API stability (versioned, frozen, experimental)? | Builders need to know what will change | Not carried |
| C10 | Should a label say anything about suitability for safety-related use? | Readers will ask; any statement risks reading as certification | Nothing; see S1 |
| C11 | Should the label's short form fit a badge, and what is that form? | Extensions will want to show their label in their README | Not defined; see R3 |

## E. Evidence and testing

| # | question | why it matters | current rule |
|---|----------|----------------|--------------|
| E3 | Is MSVC required at E2, or only where the extension supports Windows? | Many embedded extensions never target Windows | Required unless the tier excludes Windows |
| E4 | What fuzzing is enough at E2: a duration, a corpus, a coverage figure? | "Fuzzed" alone can mean a minute | Not stated |
| E5 | Is there a minimum MC/DC figure at E3, or only a figure with each miss explained? | A threshold is comparable; an explanation is honest | A figure, each miss covered or explained |
| E6 | At E3, which MISRA C:2012 rules must be met, and may an extension cite Canon-C's deviation records (MISRA-DEV-NNN) for the same pattern instead of arguing it again? | Extensions using Canon-C's macros will hit the same rules (20.7, 19.2) | Every finding fixed or argued; citing Canon-C's records for Canon-C's own code only |
| E7 | Can E4 be given to part of an extension (proved modules) while the rest is E3, or must the whole be proved? | Most extensions will prove their core, not their adapters | Whole extension; partial proofs go under "beyond its class" |
| E8 | Can other verifiers count for E4: CBMC, VeriFast, Coq-only proofs, or abstract interpretation (Eva) alone? | Some domains suit other tools better; WP is weakest at the heap and concurrency | WP with Canon-C's pinned toolchain |
| E9 | Should E4 require proofs at more than one machine model, as Canon-C's `core/` has at ten? | A proof at x86-64 says nothing about type sizes on a 32-bit target | One model, named |
| E10 | Should Eva, E-ACSL, Aorai or MetAcsl (which Canon-C runs) be part of a class? | They give evidence WP does not, about call order and cross-cutting rules | Not part of any class; may go under "beyond its class" |
| E11 | Should builds with CompCert count as evidence at some class? | Canon-C runs them, as informational | Not part of any class |
| E12 | What evidence of concurrency correctness beyond ThreadSanitizer is expected for `EXE.*` (model checking, stress tests, a memory-model proof)? | ThreadSanitizer sees only the interleavings the tests run | ThreadSanitizer at E3 |
| E13 | What evidence of constant-time behaviour is expected for `CMP.CRYPT`? | Tests cannot show it; the domain page asks only that the method be named | Named, or said not checked |
| E14 | Should this repository provide reusable CI (GitHub Actions for Frama-C set-up, MISRA, coverage) so that extensions run the same checks the same way? | Canon-C's set-up is in its own repository and is not packaged for reuse | Not provided |
| E15 | Who pays for heavy CI (Frama-C proofs, many targets) for community extensions? | E4 can take hours of runner time per push | The extension's own CI |
| E16 | Should the registry re-run, or re-read, an extension's CI on a schedule to confirm its label still holds? | A label checked once may stop holding unnoticed | Checked at registration and on each update |

## D. Domains

| # | question | why it matters | current rule |
|---|----------|----------------|--------------|
| D1 | Are the five classes and nineteen codes the right cut? | The cut by what code touches is CLS-001's choice; a cut by subject is the usual one | Five classes, nineteen codes |
| D2 | Where do domains not yet named go: text and Unicode, regular expressions, dates and calendars, geometry, image and audio codecs, machine-learning inference, configuration formats, command-line parsing, inter-process communication, process management? | A builder with such a library has no code to register under | Not placed; a new code is added by record |
| D3 | Where do extensions that add data structures or algorithms Canon-C lacks (trees, graphs, general-purpose allocators) go, and when should they be proposed to Canon-C instead? | The line between an extension and a missing Canon-C module is Canon-C's scope rule | Not placed |
| D4 | Is `ENV.HW` too broad (registers, buses, drivers, DMA)? | Drivers for one part and a bus protocol differ in every obligation | One code |
| D5 | Does `PLT` belong in the scheme, since it is not run in the program? | Test frameworks and toolchains are not "built on" Canon-C the way the others are | A class of its own |
| D6 | Should domain pages name candidate foreign libraries once they have been assessed under this scheme? | Builders want a starting point; Canon-C's outdated list is the only one now | None named |
| D7 | Should the domain pages' "Canon-C already provides" be checked by a script against the baseline? | They cite headers and their proof status, which change with the pin | Read by hand |

## F. Foreign libraries

| # | question | why it matters | current rule |
|---|----------|----------------|--------------|
| F1 | Who assesses a foreign library's fit, and is that assessment kept here, reusable by the next extension that wraps the same library? | Two extensions wrapping one library would repeat the work, and may disagree | Assessed per extension, in its entry |
| F2 | Which licences are acceptable for a wrapped library: copyleft (GPL, LGPL) too, or permissive only? | Canon-C is permissive and states no copyleft obligation; a GPL dependency changes that for users | Named and compatibility stated (M-6.7); none forbidden |
| F3 | May the foreign library's source be copied into the extension's repository, or must it be fetched at a pinned version? | Copied source can drift from upstream and from its security fixes | Pinned (M-6.6); how it is obtained is not stated |
| F4 | Must an entry track security advisories (CVEs) against the wrapped library's pinned version? | A label is not a statement of security, but a known flaw should be visible | Not required |
| F5 | Can a foreign library's own evidence (a certified RTOS, a verified crypto library) be cited in the entry, and how is it shown so that it is not read as the extension's? | Some foreign libraries carry more evidence than the extension | Named, not adopted (`TESTING.md`, "What no class covers") |
| F6 | Should a foreign library that keeps global state or owns the main loop be allowed under every class, or capped below some? | `global` and `callback` contact limit what Canon-C's conventions guarantee | No cap; contact is its own field |

## L. Licensing and legal

| # | question | why it matters | current rule |
|---|----------|----------------|--------------|
| L2 | Must extensions disclose AI-generated content as Canon-C does? | Canon-C's licensing (CC0 for AI-generated portions) follows the Eclipse Foundation's guidance; extensions in the organization may need to too | Disclosed "as Canon-C does" (M-3.4) |
| L3 | May an extension use "Canon-C" or "canon-" in its name? | The name belongs to an Eclipse project; a name can read as endorsement | Not addressed |
| L4 | Do contributions to this repository need the Eclipse Contributor Agreement? | Required for Eclipse projects | Not addressed; see G8 |
| L5 | What licence must the templates carry when copied into an extension? | They are copied verbatim | Not addressed; see L1 |

## S. Standards and certification

| # | question | why it matters | current rule |
|---|----------|----------------|--------------|
| S1 | Should the scheme map its evidence classes to standards' objectives (DO-178C, ISO 26262, IEC 61508, IEC 62304)? | Users in those fields will ask what an E-class is worth to them | No mapping; nothing here is a certification |
| S2 | Should entries say what an extension would need for tool qualification or certification evidence, without claiming it? | Canon-C's README calls its records "reusable as certification evidence"; extensions will want the same | Not addressed |
| S3 | Should security weakness classifications (CWE, CERT C) be tracked per extension beyond clang-tidy's CERT checks at E3? | Canon-C maps its checks to CWE (`docs/cert-cwe.md`) | Only E3's checks |
| S4 | Should coding standards other than MISRA C:2012 be accepted at E3 (MISRA C:2023, CERT C alone, AUTOSAR C guidelines)? | Users in other industries follow other standards | MISRA C:2012 with Cppcheck's addon |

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

None yet.
