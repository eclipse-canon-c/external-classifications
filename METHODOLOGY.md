# Building an extension

How a library is built on Canon-C so that it can be classified. The rules
are the same for an open-source project, a company's product or in-house
code, and one person's own work: none of them needs the extension to be
public, to use a particular hosting service, or to be registered here.

Each rule is numbered (M-x.y) so that a classification sheet or a record
can cite the rule an extension meets or departs from. Each rule has a
category, Mandatory, Required or Advisory, which says whether an
extension may deviate from it and what a deviation does to its label:
see [`DEVIATIONS.md`](DEVIATIONS.md). A deviation is allowed only from a
Required or Advisory rule, and only with a deviation record that argues
it.

---

## 1. Anchoring

- **M-1.1 Pinned.** An extension names the exact Canon-C commit it is built
  and checked against. Its classification holds at that commit only.
- **M-1.2 Unmodified.** An extension uses Canon-C as published. It does not
  patch, fork or copy Canon-C headers. A change Canon-C needs is proposed to
  Canon-C.
- **M-1.3 Public headers only.** An extension includes Canon-C's entry
  points (`x.h`, or `x_decl.h` / `x_defn.h` for separate compilation),
  never an `x_impl.h` or `x_mangle.h` fragment directly, and never anything
  under Canon-C's `vmacros/`, `test/` or `tools/`.
- **M-1.4 One direction.** Canon-C never includes an extension. Nothing an
  extension does may be needed for a Canon-C header to compile.

## 2. Layering

- **M-2.1 Above util/.** An extension is a layer above Canon-C's `util/`.
  It may include any Canon-C layer; Canon-C's own layer rule still binds
  inside Canon-C.
- **M-2.2 Own layers, same rule.** If an extension has internal layers,
  they follow Canon-C's rule: lower to higher only, no cycles, each module
  usable on its own.
- **M-2.3 Extensions on extensions.** An extension may build on another
  classified extension. Its label then names that extension, which counts
  in its footing (`CLASSIFICATION.md`, §4; `TRUST.md`, FT-1). Cycles
  between extensions are forbidden.
- **M-2.4 Least reach.** Include the lowest Canon-C layer that does the
  job. Prefer a verification unit to an unverified header of the same
  purpose (`CALIBRATION.md`): it raises the extension's footing and lets
  its own proofs start from proved contracts.

## 3. Format

The same shape as Canon-C, so that a reader of one reads the other:

- **M-3.1 Coding rules.** Canon-C's, unchanged: no hidden allocation, no
  global state, no implicit ownership, behaviour explicit in headers, no
  clever macros that hide intent.
- **M-3.2 Header-only by default.** A `.c` file is justified in the
  extension's records (for example: a foreign library that must be
  compiled, or a platform call that cannot be inline).
- **M-3.3 Module layout.** A single header, or Canon-C's five-file layout
  for generic modules: `x.h` (header-only entry), `x_decl.h` (declarations),
  `x_defn.h` (definitions, in exactly one `.c`), `x_impl.h` (logic, never
  included directly), `x_mangle.h` (overridable names).
- **M-3.4 Header comment.** Each header states its purpose, what it
  includes and why, its memory and failure guarantees, and its licence:
  an SPDX line for an open licence, or the owner's proprietary notice.
  Where AI tools produced content, the header says so, as Canon-C's do.
- **M-3.5 Errors are values.** A failure returns `Result` with Canon-C's
  `Error`, or a `CANON_RESULT` instantiated with the extension's own error
  enum. Nothing fails silently; nothing aborts except through Canon-C's
  contract handler.
- **M-3.6 Ownership at the boundary.** Every function that takes or
  returns a resource marks it with `core/ownership.h`'s annotations
  (`owned()`, `borrowed()`, `moved()`, `dropped()`).
- **M-3.7 Contracts.** Preconditions are checked with Canon-C's
  `require` / `require_msg`, and so reach the one contract handler.

## 4. Naming

- **M-4.1 Own prefix.** An extension chooses one prefix for its functions,
  types and macros (for example `cnet_`, `CNET_`) and uses it everywhere.
- **M-4.2 Reserved names.** The prefix `CANON_` and the names of Canon-C's
  modules (`arena_`, `vec_`, `option_`, …) are Canon-C's. An extension
  defines none of them, and overrides a `CANON_*` tuning macro only as
  Canon-C documents.
- **M-4.3 Header names.** No header takes the name of a C, POSIX or common
  platform header, nor of a Canon-C header, when found under `-I` by its
  bare name.

## 5. Platform requirements

- **M-5.1 Inherited tiers.** An extension's tier is at least the highest
  tier of the Canon-C headers it includes (`BASELINE.md`, §2).
- **M-5.2 New requirements, guarded at origin.** A requirement Canon-C does
  not have (threads, sockets, an OS clock, a filesystem, a device) is
  guarded once, in the extension header that introduces it: an `#error`
  where the preprocessor can test it, documentation at origin where it
  cannot. It is named in the label's tier field (`CLASSIFICATION.md`).
- **M-5.3 No silent narrowing.** A target the extension does not support
  fails to compile or to link, with a message; it does not build and
  misbehave.

## 6. Wrapping a foreign library

Many extensions adapt an outside library to Canon-C's conventions.

- **M-6.1 One adapter.** The foreign library is reached through one
  adapter file per library. Everything above the adapter is Canon-C
  conventions only.
- **M-6.2 Contact stated.** The adapter states how the foreign library
  touches the program, as the label's contact field (`pure`, `handle`,
  `callback`, `global`), with the reason.
- **M-6.3 Errors mapped.** Every foreign error code is mapped to the
  extension's error type, in one table, with no code left unmapped.
- **M-6.4 Allocation explicit.** If the foreign library allocates, the
  adapter says where, and either routes it through a caller-supplied
  allocator (an arena, a pool) or names the allocation in the extension's
  guarantees. Hidden allocation in a foreign library is still hidden
  allocation.
- **M-6.5 Lifetimes paired.** Each foreign handle has one acquire and one
  release, annotated `owned()` / `dropped()`. Cleanup on error paths uses
  `goto cleanup;`; Canon-C's `DEFER` does not run on `return`.
- **M-6.6 Version pinned.** The foreign library's version is pinned like
  Canon-C's commit, and moving it is a record.
- **M-6.7 Licence compatible.** The foreign library's licence is named,
  and its compatibility stated with the extension's licence and with how
  the extension is distributed: as source, as a binary, inside a product,
  or not at all. Canon-C itself is MIT, with AI-generated portions also
  CC0-1.0, and places no copyleft obligation on an extension; a foreign
  library may.

## 7. Threads

Canon-C is single-threaded with one global (`BASELINE.md`, §4).

- **M-7.1 Contract kept or restated.** An extension either keeps Canon-C's
  thread-safety contract, and says so, or states in one place exactly how
  it changes it: which of its objects may be shared, under which
  synchronization, and what it requires of the contract handler.
- **M-7.2 No new globals by default.** An extension that needs global state
  (a foreign library's init, a registry) names each object, who writes it,
  and when, as Canon-C does for `canon_contract_handler`.

## 8. Records

Canon-C's evidence is kept in dated, numbered records, written before CI
runs and scored after. An extension keeps the same discipline:

- **M-8.1 Records.** Each change that can move the extension's evidence (a
  new module, a re-pin of Canon-C or of a foreign library, a new target, a
  proof) is a record, with an ID in the extension's own namespace (for
  example `CNET-012`). Records are kept wherever the owner keeps the
  extension: beside its sources, in a document system, in a change
  tracker. They need to be dated, numbered and never rewritten, not to be
  public.
- **M-8.2 Predicted, then scored.** A record states what CI is predicted to
  show, with what would prove each prediction wrong, before it runs; after,
  each prediction is scored as it fell, a miss as a miss.
- **M-8.3 Pinned, not skipped.** A test, finding or goal that does not pass
  is pinned, by name, with its reason. An outcome other than the pin fails
  the job, including a pinned failure that starts passing.
- **M-8.4 Security contact.** An extension whose label is shown to anyone
  but its authors names a channel for private security reports, and keeps
  a status for its label (`active`, `advisory`, `suspended`, `withdrawn`,
  `unmaintained`; `SECURITY.md`, §2).

`templates/extension-record.md` and `templates/deviation-record.md` are
starting points.

## 9. Using a classification

A classification can be used in three ways. The rules above, the evidence
classes and the sheet are the same for all three; they differ in who
confirms the label and who sees the evidence, which the label's
assurance says (`CLASSIFICATION.md`, §1.7; `TRUST.md`, §4).

### 9.1 For yourself: `claimed` or `shown`

For one developer's own work, or a company's in-house code, classified by
its authors: to know what they have, to decide what to check next, or to
prepare for review.

1. Meet the rules above, or record each deviation from a Required or
   Advisory rule (`DEVIATIONS.md`); Mandatory rules allow none.
2. Fill `templates/classification-sheet.md` and keep it with the
   extension.
3. Give the label with assurance `claimed`, or `shown` once its evidence
   has been made available outside your team, with its visibility.

Nothing is sent anywhere.

### 9.2 Confirmed privately: `replayed` or `examined`, `private` or `shared`

For commercial extensions, or any whose sources or automated runs are not
public, when a customer, an assessor or another team needs to rely on the
label.

1. As 9.1, steps 1 and 2.
2. Someone who is not an author replays the evidence (`replayed`), and if
   wanted an examiner outside your organization also reviews its judgement
   items (`examined`), as `TRUST.md`, §4 says. Each makes a dated statement
   bound to the commits it covers, declaring their interests if external.
3. Give the label with that assurance, its separation and its visibility:
   for example `replayed:peer·private`, `examined:assessor·shared`. The
   evidence stays with the owner and is shared as the owner and those who
   confirm it agree.

This repository is not involved, and the extension's code is never shown
to it.

### 9.3 Publicly, through the registry

For extensions whose sources, automated runs and records anyone can
read.

1. As 9.1, steps 1 and 2.
2. Propose the sheet to this repository, adding it under `registry/` and
   a row to `REGISTRY.md`.
3. This repository's reviewers replay it at the commit it names. The label
   is assigned from what is found there, not from what is claimed, and
   given assurance `replayed:external·public`, the replay named as the
   registry's. Examination by the registry is `OPEN-QUESTIONS.md`, G10.

A label confirmed privately can be registered later, when the extension is
published; nothing in it needs to be redone but the registry's replay.

## 10. Extension, or Canon-C module?

Some work built on Canon-C may belong in Canon-C itself. Canon-C decides
what it accepts; its `CONTRIBUTING.md` ("Module Acceptance Criteria")
says a module may be accepted if it is **foundational** (needed in most
non-trivial C programs, reducing boilerplate, composing cleanly) or
**optional but isolated** (no hidden dependencies or side effects, within
the dependency hierarchy), and that it must follow Canon-C's coding,
dependency and platform rules.

Signs that work belongs in Canon-C rather than in an extension:

- it needs nothing outside Canon-C's tiers: no threads, sockets, devices,
  files or foreign library;
- it is a data structure, algorithm or semantic type of the kind Canon-C's
  own layers hold, which many extensions would otherwise each re-create;
- it could live in one of Canon-C's layers without any upward dependency.

Signs that it belongs in an extension:

- it adds a platform requirement Canon-C does not have (M-5.2), or a
  contact other than `pure`;
- it wraps a foreign library;
- it changes Canon-C's thread-safety contract (M-7.1);
- it serves one domain rather than C programs in general.

Proposing work to Canon-C is Canon-C's process, not this repository's.
An extension may be classified here meanwhile; if Canon-C later accepts
the same work, the extension's sheet says so, and its registry entry,
if any, points to Canon-C's module.

