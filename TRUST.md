# Trust: what a label lets you rely on, and how labels compare

How much a reader can rely on a classified extension, how two extensions
compare, and how an extension compares with the verified core it is built
on. Decided by CLS-005; the analysis behind it, with every option
considered, is in [`analysis/`](analysis/README.md).

---

## 1. The model in brief

A label holds two kinds of fact:

- **Facets** say what the extension *is*: its domain, its contact with the
  world, its thread contract, its platform tier, its scope, the foreign
  code it wraps. They are used to choose and filter. They are never
  ranked: `CMP` is not safer than `ENV`, and T0 is not more trusted than
  T2.
- **Trust components** say how far a reader can rely on it. There are
  four, and each is ordered on its own:

| component | question | values, lowest first |
|-----------|----------|----------------------|
| **Evidence** | What was shown about the extension's own code? | `E0` … `E4` (`TESTING.md`), per module |
| **Footing** | What does it stand on, and how well is that shown for the way it is used? | `E0` … `E4`, of the Canon-C code it runs (§3) |
| **Assurance** | Who, other than its authors, confirmed it, how independent are they, and who can see the evidence? | `claimed` < `shown` < `replayed` < `examined`, with a separation and a visibility (§4) |
| **Status** | Does the label still hold today? | a gate, not an order (§5) |

**The tier of trust** shown on every label is the first three, together:

```
E3 on E4 · replayed:external·public
```

reads: the extension's own code is at E3; the Canon-C code it runs is
proved as it is used (E4); someone outside the author's organization
re-ran its evidence, which anyone can see. The status is shown before
it, wherever it is shown.

There is no single grade, score or rank. Two extensions are compared
component by component (§6), and against Canon-C row by row (§7).

---

## 2. Evidence: the extension's own code

The classes E0 to E4 are as `TESTING.md` defines them, and stay
cumulative. Three additions:

- **TR-1. Per module.** A module is a header, or a group of headers with
  its own public API. The label shows the **floor** over the modules
  reachable from the public API, and a **subset marker** for modules
  above it: `E2 [P 2/3]` reads "every module is at least E2; two of the
  three are proved (E4)". The floor is never left out.
- **TR-2. Proofs below E3 are visible.** A module proved with WP but
  lacking E3's analysis stays at E2 and shows `E2+P`. It is not E4, since
  the classes are cumulative, but the proof is not hidden.
- **TR-3. An E4 module states its scope**, as Canon-C's own proofs do
  (Canon-C `docs/verification.md`, "The proved configuration", "Generic
  code: the instantiations proved", "Machine models"):

  | qualifier | says |
  |-----------|------|
  | `m` | the machine models of the proofs |
  | `c` | the configuration of the proofs (`ARTIFACTS.md`, §2) |
  | `i` | for generic code, the instantiations proved |
  | `s` | the depth of the specification: `rte` (no run-time error), `key` (named properties, listed), `full` (functional behaviour). Above `rte` it is a judgement: shown as claimed (`s:key?`) until an examiner confirms it (§4) |

  Outside its qualifiers, an E4 module counts at the class its other
  evidence supports.

`TESTING.md`, E4, adds its entry conditions. Two are worth repeating
here, as Canon-C meets them:

- **Smoke tests.** WP's smoke tests run on every proof unit; every failure
  is pinned by name and typed (a branch no execution reaches, or a limit
  of the tool's model) with its argument; an unpinned failure fails the
  run. Canon-C runs them so since VERIFY-088, with 234 pinned failures in
  19 units (Canon-C `docs/verification.md`, "WP's smoke tests, on each
  push").
- **Residuals named, own or inherited.** An unproved goal is counted by
  name, not by instance (Canon-C's totals count goal instances,
  `docs/verification.md`, "Overview"). An inherited one cites its Canon-C
  record. A goal shown to be false is a defect, not a residual: it raises
  an advisory (§5).

## 3. Footing: what it stands on, as it is used

Footing replaces "core reliance". Counting the Canon-C *headers* an
extension includes claims proofs Canon-C does not have: Canon-C's generic
code is proved only at its proved instantiations; its `semantics/` and
`data/` units at one machine model; and a GCC or Clang build runs
`checked.h`'s and `bits.h`'s builtins, not the proved fallbacks (Canon-C
`docs/verification.md`, "The proved configuration", "Machine models").

| rule | |
|------|---|
| **FT-1. The lowest class of what it runs.** | Footing is the lowest evidence class of the code the extension runs but did not write: Canon-C, and any extension it builds on. Foreign libraries are not on this scale (FT-6). |
| **FT-2. Proved as used.** | A Canon-C function counts at E4 for the extension only if, for this use: its instantiation types are among those Canon-C proves; the target's type sizes are among the machine models it is proved at; the configuration is equivalent to Canon-C's proved one (`ARTIFACTS.md`, §2); and any callback is within what its proof covers. Otherwise it counts at the class its tests and analysis support, as `CALIBRATION.md` gives it. There is no "proved elsewhere" credit. |
| **FT-3. Re-proved.** | An extension that proves a Canon-C instantiation itself, with Canon-C's prover toolchain at its own Canon-C pin, counts it at E4 (shown as re-proved in the sheet). |
| **FT-4. Code that runs, not headers reached.** | A header reached only for types, declarations, or annotations that expand to no code (`types.h`; `ownership.h`'s `owned()`, `borrowed()`, `moved()`, `dropped()`) does not lower footing. A macro that generates functions counts as the code it generates (`DEFINE_OWNED`, `DEFINE_BORROWED`, every `DEFINE_*` instantiation). |
| **FT-5. "Reviewed" is a note.** | Canon-C's `queue.h` and `data/convenience/` count at the class their tests support; "reviewed (light)" is noted beside it. |
| **FT-6. Foreign code is off the scale.** | A wrapped library is shown as `soup:<library>@<version> (<share>)`, its share being its lines compiled into the extension over all lines compiled. It is never above or below any class; it is in the trusted base. Its maker's own evidence may be cited in the sheet, attributed, and raises nothing. |
| **FT-7. At the extension's own pin.** | Footing is worked out against the Canon-C commit the extension pins, never this repository's baseline. When the baseline moves, an extension whose Canon-C functions changed between the two commits is flagged, not re-scored. |

The label shows both: `E3 on E2`. What a reader can rely on for a path is
the lower of the two, but the scheme never prints that minimum alone,
since it would hide which side is weak.

Until the footing tool exists (`tools/README.md`), footing is worked out
by hand from `CALIBRATION.md`, and the sheet says so.

## 4. Assurance: who confirmed it

Assurance replaces "basis". It is ordered by how much a reader who did
not check the evidence themselves must take on trust.

| value | means | made by |
|-------|-------|---------|
| `claimed` | A classification sheet exists. Its evidence has not been made available to anyone outside the authors' team | the author |
| `shown` | The evidence (the retained results of the automated runs, at the classified commit and configuration) has been made available to at least one party outside the authors' team | the author |
| `replayed` | A named person who is not an author re-ran, from source at the classified commit, the automated runs that support the label's values, got the recorded results, and made a dated statement saying so | the replayer |
| `examined` | Replayed, and a named examiner outside the authors' organization reviewed every judgement item and made a dated statement: the scope claimed, each contract against its stated purpose, the residual and deviation arguments, the assumptions of use, the trusted base, the domain | the examiner |

**Separation**, on every statement by someone other than the author:

| value | the confirming party is |
|-------|-------------------------|
| `peer` | in the author's organization, outside the authors' team. May be named only as a role |
| `external` | another organization, named |
| `assessor` | another organization, acting under a competence regime the sheet names (the label never names it) |

A `peer` replay is `replayed:peer`. An examination must be `external` or
`assessor`: a peer's review is recorded in the sheet but does not reach
`examined`.

**Visibility**, always shown: `private` (the owner and those who
confirmed it), `shared` (relying parties, under agreement), `public`
(anyone).

Rules:

- **AS-1. Bound to what it confirms.** Every replay and examination
  statement names the extension commit, configuration, Canon-C commit,
  scheme version and date it covers, and who made it. A statement that
  does not is not counted, and the label reads `claimed`. (How statements
  are signed is `OPEN-QUESTIONS.md`, T2.)
- **AS-2. Replay scope.** A replay covers the runs that support the
  label's values. A run that needs a tool or machine the replayer cannot
  have (a commercial compiler, a licensed tool, special hardware) is listed
  as "not replayable: reason", and does not block `replayed`.
- **AS-3. Declared interests.** Every `external` or `assessor` statement
  declares the maker's relation to the author: employer, payer, tool or
  vendor relation, a competing extension in the same domain.
- **AS-4. The registry is one confirmer among many.** A replay by this
  repository's reviewers is `replayed:external` like any other, and named
  as theirs. Registration is a listing, not a level.
- **AS-5. Age does not change it.** A statement stays as made. When it is
  old, the status says so (§5), not the assurance.

Commercial and non-commercial are not an axis. What differs between them
that matters is visibility and separation: a closed vendor can reach
`examined:assessor·shared` without publishing anything.

## 5. Status: does it still hold?

The status of `SECURITY.md`, §2 (`active`, `advisory`, `suspended`,
`withdrawn`, `unmaintained`) is shown **before** the label wherever the
label is shown. It is a gate, not an order:

- a `suspended` or `withdrawn` label shows no tier of trust at all;
- an `advisory` label shows its tier with the advisory first;
- when several apply, the most severe is shown first: `withdrawn`,
  `suspended`, `advisory`, `unmaintained`, `active`.

An advisory never changes the evidence class: it says something is known
to be wrong, which the evidence did not find. Further values (`frozen`,
`stale`, `drifted`) are `OPEN-QUESTIONS.md`, T5.

## 6. Comparing two extensions

### 6.1 Only like with like

Two extensions are compared for a use only if: they are in the same domain
code, or both are acceptable for the use; their platform tiers, contact
and thread contracts fit the use; they follow the same scheme version;
both show a tier of trust (§5); and they pin the same Canon-C commit, or
the Canon-C functions they run did not change between their pins.
Otherwise the result is **not comparable**, with the reason.

### 6.2 On the common scope

Every value that depends on scope (evidence per module, footing, models,
targets) is compared only on what both extensions claim and the use
needs. Evidence on targets the use does not have counts for nothing.

### 6.3 Component by component

A **dominates** B when A is at least as good as B on every trust component
the use cares about (all of them, by default), and better on at least one:

1. evidence, per module the use needs;
2. footing;
3. assurance: the ladder, the separation and the visibility, each on its
   own;
4. the counts of `DEVIATIONS.md`, §4: fewer accepted Required deviations,
   fewer unproved goals of each kind, fewer pinned failures;
5. the trusted base, by inclusion: A trusts nothing that B does not.

Status is not compared: a difference in status is shown first, and two
extensions whose statuses differ are never "equivalent".

### 6.4 The result

Exactly one of: **A dominates B**; **B dominates A**; **equivalent**;
**incomparable**, naming the components where each is ahead; **not
comparable**, naming why.

### 6.5 What may be said

Allowed, with scope, pins and scheme version: "On Cortex-M4 with GCC, at
Canon-C 64cb151, A's footing is E4 and B's is E2." "A dominates B for this
use." "A and B are incomparable: A is ahead on evidence, B on assurance."

Not allowed, in anything that cites this scheme: "more trustworthy"
without the comparison behind it; a higher E or a higher assurance as
better in general, or across domains; listing in the registry as a mark
of quality; any total, average, star rating, weighted sum or chart that
reads as one; "Canon-C grade", "Canon-C equivalent" or "Canon-C
verified" for an extension.

## 7. Comparing an extension with the verified core

`CALIBRATION.md` places each Canon-C module on the same scale, by the same
rules. An extension is compared with the Canon-C code **it actually
runs**, not with the best of Canon-C:

- Its **reference row** is the lowest, component by component, of the
  calibration rows of the Canon-C code it runs (from its footing).
- For each component, the comparison marks `=`, `<` or `>`, with the
  difference (for example "models: 1 of 10").
- `>` is allowed and is shown: an extension may have a deeper
  specification, more machine models, or more independent assurance than
  the Canon-C rows it rests on.
- Below the row: everything it trusts that Canon-C does not (its trusted
  base beyond Canon-C's "trusted, not proved" list).
- An extension that runs no Canon-C code has no reference row; none is
  shown.

There is never a single distance from the core.

## 8. Profiles: "is it enough for me?"

A **profile** is a named, versioned set of minimum values over the trust
components, the status and the facets, for a kind of use. A label meets
it or not; when not, the requirements it misses are listed. Never a
percentage.

- Anyone may write a profile for their own use, in the same form, and
  build on another (`acme-production` requires everything
  `production` requires, and more).
- Profiles published here are CLS records. Their names describe a use, and
  never a standard or a level under one. Each carries: "Meeting a profile
  is not a claim under any standard."
- The first profiles, and their thresholds, are `OPEN-QUESTIONS.md`, T6.
  Proposed: `production`, `security-exposed`, `proved`, `core-parity` (as
  close to Canon-C's own evidence as the scheme can express, shown only
  with its full qualifiers).

## 9. What the model does not do

- It gives no score, total, rank or league table.
- It names no standard and no level under one (`CLASSIFICATION.md`, §0),
  and publishes no mapping to one.
- It grades no foreign library.
- It does not say an extension is fit for any use. Profiles say whether
  stated minimums are met; whether those minimums are enough is the
  user's judgement.
