# external-classifications

**Extensions, classified.** Canon-C is the verified core: a small,
header-only C99 library whose primitives are proved with Frama-C/WP and
checked in CI on every push. Programs need more than it gives: threads,
networking, numerics, storage, devices. Those are built *outside* Canon-C,
as extensions on top of it. This repository says how.

Libraries built on the base layer are classified against Canon-C's
canonical format: what an extension must provide, which layer it belongs
to, and how it relates to the verified core. Start here if you are building
on Canon-C or want to know what already does.

Nothing here changes Canon-C, and nothing here is a certification. A
classification states what was checked, against which Canon-C commit, by
whom, and what was not.

## Who this is for

The same rules, evidence classes and sheet serve everyone who builds on
Canon-C. What differs is who checks the label and who sees the evidence:

| you are | you classify | assurance | what you share |
|---------|--------------|-----------|----------------|
| one developer, building for yourself | your own code, for your own use | `claimed`, or `shown` | nothing, unless you choose to |
| a company, building a product or in-house code | your code, confirmed by another team, a customer or an assessor | `replayed` or `examined`, `private` or `shared` | the label, and the evidence with whoever relies on it; your sources stay yours |
| an open-source project | your code, replayed by this repository's reviewers | `replayed:external·public` | everything: sources, runs, records, listed in [`REGISTRY.md`](REGISTRY.md) |

Proprietary licences, private repositories, in-house CI and commercial
tools are all allowed. Nothing in the scheme requires publishing code or
registering here. See [`METHODOLOGY.md`](METHODOLOGY.md), §9.

## Read in this order

| # | document | answers |
|---|----------|---------|
| 1 | [`BASELINE.md`](BASELINE.md) | What the verified core is, at the commit this repository is pinned to: the layers, the tiers, which headers are proved and which are not, the one global, the thread-safety contract |
| 2 | [`METHODOLOGY.md`](METHODOLOGY.md) | How to build an extension: anchoring to Canon-C, layering, format, naming, platform requirements, wrapping a foreign library, records; and the three ways to use a classification |
| 3 | [`TESTING.md`](TESTING.md) | The evidence an extension shows, as a ladder of classes E0 to E4, what counts as evidence, and which tools may be used |
| 4 | [`CLASSIFICATION.md`](CLASSIFICATION.md) | What a label is and is not, the label every extension carries, each field's values, and how a label is assigned, kept and lost |
| 5 | [`TRUST.md`](TRUST.md) | The tier of trust (evidence, footing, assurance), status, how two extensions compare, how an extension compares with the verified core, profiles |
| 6 | [`CALIBRATION.md`](CALIBRATION.md) | Canon-C's own modules on the same scale: the reference rows extensions are compared with |
| 7 | [`DEVIATIONS.md`](DEVIATIONS.md) | Each rule's category (Mandatory, Required, Advisory), how an extension deviates from one, and how the label shows it |
| 8 | [`ARTIFACTS.md`](ARTIFACTS.md) | What a label is about: source today; packages and deployments foreseen |
| 9 | [`SECURITY.md`](SECURITY.md) | Reporting, entry status, advisories, disputes and revocation |
| 10 | [`domains/`](domains/README.md) | The domains extensions live in, each with its class repository, what Canon-C already provides there and what an extension in it must state |
| 11 | [`REGISTRY.md`](REGISTRY.md), [`DEVIATION-INDEX.md`](DEVIATION-INDEX.md) | The extensions classified publicly so far, and their deviations counted by rule |
| 12 | [`OPEN-QUESTIONS.md`](OPEN-QUESTIONS.md) | Decisions the scheme has not made yet, and the rule that stands until each is made |
| 13 | [`records/`](records/README.md), [`analysis/`](analysis/README.md) | Every decision about this scheme, dated (CLS-NNN); the analysis behind the trust model, with every option considered (not normative) |
| 14 | [`templates/`](templates/), [`tools/`](tools/README.md) | The classification sheet, extension and deviation records to copy; the checks every extension can run |

## A classification at a glance

Every classified extension carries one label:

```
<status> · <name> <version> — <domain> · E<own> on E<footing> · <assurance>:<separation>·<visibility> · <contact> · <tier> · Canon-C @ <commit> · <scheme>
```

For example (an invented extension, for the shape only):

```
active · fixq 1.4.0 — CMP.NUM · E2 on E4 · replayed:external·shared · pure · T0 · Canon-C @ 64cb151 · CLS-005
```

reads: nothing known says it no longer holds (active); a numerics
extension, release 1.4.0; its own code is built, tested and pinned on the
targets it claims, but not analysed or proved (E2); every Canon-C
function it runs is proved as it uses it (on E4); someone in another
organization re-ran its evidence, which is shared with those who rely on
it (replayed:external·shared); it touches nothing outside the buffers it
is given (pure); it needs nothing beyond Canon-C's Tier 0; checked
against Canon-C at `64cb151`, under the scheme as of CLS-005.

**The tier of trust** is the middle: `E2 on E4 · replayed:external·shared`.
There is no single grade or score; `TRUST.md` says how tiers of trust
compare, and `CLASSIFICATION.md` defines each field.

## Status and roadmap

The scheme is a draft (CLS-001 to CLS-005, 2026-11-30). No extension is
classified yet, so no rule has yet been tested against a real one, and
Canon-C's own rows (`CALIBRATION.md`) are provisional. What
is still undecided is in [`OPEN-QUESTIONS.md`](OPEN-QUESTIONS.md).

Next, in order:

1. **Calibration.** Confirm `CALIBRATION.md`'s rows module by module
   against Canon-C's records, closing CAL-001.
2. **A pilot.** Classify one real thing end to end, on paper, before the
   registry opens: a Canon-C module outside the proved units (for example
   `util/log/`), classified as if it were an extension, without changing
   Canon-C; then the first extension in a class repository. What the pilot
   finds wrong is fixed by record.
3. **Tools.** The include check, the footing check and the label's
   machine-readable form ([`tools/`](tools/README.md)), so that measured
   fields are measured the same way by everyone.
4. **Class repositories.** Created as their first extensions are ready
   (`domains/README.md`, "Class repositories").
5. **The registry opens**, with private vulnerability reporting enabled
   (`SECURITY.md`).

## Authorship and tool use

This repository is a human-directed collaboration with AI assistants,
as Canon-C is. AI assistance was used to produce text across
essentially all of it: the rules, the classification, the domain pages,
the templates, the records and the open questions.

What is human-authored is the judgment exercised throughout: what this
repository is for, how extensions relate to the verified core, the
structure and meaning of the classification, what counts as sufficient
evidence, and decisions about which AI-produced output is kept,
modified, or rejected. AI-produced text is in the repository only
because the author reviewed it, judged it correct, and chose to include
it. The author is accountable for every line regardless of how it was
first produced.

For detailed disclosure, see [`AI-USAGE.md`](AI-USAGE.md). The
repository is licensed under MIT for human-authored content, with
AI-generated portions additionally dedicated to the public domain under
CC0-1.0, as Canon-C is; see [`LICENSE`](LICENSE).

## What this repository is not

- **Not part of Canon-C.** Canon-C never includes an extension, and an
  extension's classification says nothing about Canon-C's own evidence,
  which is in Canon-C's `docs/`.
- **Not a gate.** An extension does not need this repository's approval to
  be built, sold or used. Registering is one of three ways to use a
  classification, for those who want it public.
- **Not a recommendation of third-party libraries.** Which outside library
  an extension wraps, and how well it fits, is assessed when that extension
  is classified, from the extension's code. Canon-C's README has a section
  listing outside libraries by domain; it predates the current library and
  is not a source for this repository.
- **Not a certification, and not a warranty.** No label here is a claim
  under DO-178C, ISO 26262, IEC 61508 or any other standard, whatever its
  assurance, and no label promises more than what was observed
  (`CLASSIFICATION.md`, §0).
