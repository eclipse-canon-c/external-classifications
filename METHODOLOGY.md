# Building an extension

How a library is built on Canon-C so that it can be classified. Each rule
is numbered (M-x.y) so that a registry entry or a record can cite the rule
an extension meets or departs from. A departure is allowed only when it is
named and argued in the extension's records.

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
  registered extension. Its label then names that extension and the
  lower of the two evidence classes applies to what it inherits
  (`CLASSIFICATION.md`, §4). Cycles between extensions are forbidden.
- **M-2.4 Least reach.** Include the lowest Canon-C layer that does the
  job. Prefer a verification unit to an unverified header of the same
  purpose (`CANON-C-BASELINE.md`, §3): it raises the extension's core
  reliance and lets its own proofs start from proved contracts.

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
  includes and why, its memory and failure guarantees, and its licence
  (SPDX line). AI-produced content is disclosed as Canon-C does.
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
  tier of the Canon-C headers it includes (`CANON-C-BASELINE.md`, §2).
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
  and its compatibility with the extension's licence stated.

## 7. Threads

Canon-C is single-threaded with one global (`CANON-C-BASELINE.md`, §4).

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
  proof) is a record in the extension's repository, with an ID in the
  extension's own namespace (for example `CNET-012`).
- **M-8.2 Predicted, then scored.** A record states what CI is predicted to
  show, with what would prove each prediction wrong, before it runs; after,
  each prediction is scored as it fell, a miss as a miss.
- **M-8.3 Pinned, not skipped.** A test, finding or goal that does not pass
  is pinned, by name, with its reason. An outcome other than the pin fails
  the job, including a pinned failure that starts passing.

`templates/extension-record.md` is a starting point.

## 9. Registering

1. Meet the rules above, or name each departure.
2. Fill `templates/registry-entry.md`.
3. Open a pull request to this repository adding the entry to
   `REGISTRY.md` and the filled sheet under `registry/`.
4. The entry is checked against the extension at the commit it names. The
   label is assigned from what is found there, not from what is claimed.
