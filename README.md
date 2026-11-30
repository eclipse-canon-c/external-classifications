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
classification states what was checked, against which Canon-C commit, and
what was not.

## Read in this order

| # | document | answers |
|---|----------|---------|
| 1 | [`CANON-C-BASELINE.md`](CANON-C-BASELINE.md) | What the verified core is, at the commit this repository is pinned to: the layers, the tiers, which headers are proved and which are not, the one global, the thread-safety contract |
| 2 | [`METHODOLOGY.md`](METHODOLOGY.md) | How to build an extension: anchoring to Canon-C, layering, format, naming, platform requirements, wrapping a foreign library, records |
| 3 | [`TESTING.md`](TESTING.md) | The evidence an extension shows, as a ladder of classes E0 to E4, and the minimum CI for each |
| 4 | [`CLASSIFICATION.md`](CLASSIFICATION.md) | The label every extension carries, each field's values, and how a label is assigned, kept and lost |
| 5 | [`domains/`](domains/README.md) | The domains extensions live in (computation, execution, environment, interaction, platform), each with what Canon-C already provides there and what an extension in it must state |
| 6 | [`REGISTRY.md`](REGISTRY.md) | The extensions classified so far |
| 7 | [`OPEN-QUESTIONS.md`](OPEN-QUESTIONS.md) | Decisions the scheme has not made yet, and the rule that stands until each is made |
| 8 | [`records/`](records/README.md) | Every decision about this scheme, dated (CLS-NNN) |
| 9 | [`templates/`](templates/) | A registry entry and an extension record, to copy |

## A classification at a glance

Every registered extension carries one label:

```
<name> — <domain> · <evidence> · <contact> · <tier> · <core reliance> · Canon-C @ <commit>
```

For example (an invented extension, for the shape only):

```
canon-fixmath — CMP.NUM · E2 · pure · T0 · verified-only · Canon-C @ 64cb151
```

reads: a numerics extension; built, tested and pinned on the required
matrix but not analysed or proved (E2); it touches nothing outside the
buffers it is given (pure); it needs nothing beyond Canon-C's Tier 0; it
includes only headers that are Canon-C verification units or that those
units themselves include; checked against Canon-C at `64cb151`.
`CLASSIFICATION.md` defines each field.

## Status

The scheme is a first draft (CLS-001, 2026-11-30). No extension is
registered yet. What is still undecided is in
[`OPEN-QUESTIONS.md`](OPEN-QUESTIONS.md).

## What this repository is not

- **Not part of Canon-C.** Canon-C never includes an extension, and an
  extension's classification says nothing about Canon-C's own evidence,
  which is in Canon-C's `docs/`.
- **Not a recommendation of third-party libraries.** Which outside library
  an extension wraps, and how well it fits, is assessed when that extension
  is registered, from the extension's code. Canon-C's README has a section
  listing outside libraries by domain; it predates the current library and
  is not a source for this repository.
- **Not a certification.** No label here is a claim under DO-178C,
  ISO 26262, IEC 61508 or any other standard.
