# <extension name>

> The classification sheet. Fill every field: write "none", "not checked"
> or "withheld", never leave one blank. Keep it with the extension
> (`METHODOLOGY.md`, §9.1, §9.2); to register it, add it under
> `registry/<name>.md` in this repository and a row to `REGISTRY.md`
> (§9.3).

## Label

```
<status> · <name> <version> — <DOMAIN.CODE> · E<own>[ [P k/n]][ [n dev]] on E<footing> · <assurance>[:<separation>]·<visibility> · <contact> · <tier> · Canon-C @ <short commit> · <CLS-NNN>
```

The same label, machine-readable (`tools/label.schema.json`), may be kept
beside this sheet as `label.json`.

## Status

| Field | Value |
|-------|-------|
| **Status** | `active`, `advisory`, `suspended`, `withdrawn` or `unmaintained` (`SECURITY.md`, §2) |
| **Advisories** | links, or none |
| **Security contact** | a channel for private reports (M-8.4); optional for a `self` label shown to no one else |

## Subject

| Field | Value |
|-------|-------|
| **Level** | `source` (`ARTIFACTS.md`; `package` and `deployment` are foreseen) |
| **Identifier** | repository and full commit, or the owner's version identifier |
| **Configuration** | every macro and flag in force when the evidence was produced, the extension's and Canon-C's (`CANON_NO_GNU_EXTENSIONS`, `CANON_LIFETIME_DEBUG`, `CANON_NO_REQUIRE`, the `FORCE_FALLBACK` flags, …) |
| **Machine model** | for E4: the Frama-C machine model of the proofs |

## Identity

| Field | Value |
|-------|-------|
| **Sources** | a repository URL, or "private" (the commit is in Subject) |
| **Canon-C commit** | full hash |
| **Scheme version** | the latest CLS record this sheet follows |
| **Licence** | SPDX expression, or "proprietary" |
| **Distribution** | source, binary, inside a product, or not distributed |
| **Owner** | a person, a team or an organization, as the owner chooses to name it |
| **Contact** | an issue tracker or other channel; optional for a `claimed` label |
| **Purpose** | one sentence |
| **Other domain codes** | codes of secondary modules, or none |

## Assurance

| Field | Value |
|-------|-------|
| **Assurance** | `claimed`, `shown`, `replayed` or `examined` (`TRUST.md`, §4) |
| **Separation** | for `replayed` and `examined`: `peer`, `external` or `assessor` |
| **Visibility** | `private`, `shared` or `public` |
| **Statements** | each replay and examination statement: who made it (a role for `peer`, an organization for `external` and `assessor`), its date, the commits and configuration it covers, where it is kept |
| **Declared interests** | for `external` and `assessor`: their relation to the author (employer, payer, tool or vendor relation, competing extension) |
| **Not replayable** | runs the replay could not repeat, each with its reason (`TRUST.md`, AS-2) |
| **Inherited** | for an extension built on another: that extension's assurance, for the code it provides |

## Foreign libraries wrapped

| library | version pinned | licence | contact | adapter file | allocation (M-6.4) |
|---------|----------------|---------|---------|--------------|--------------------|
| | | | | | |

## Fields, with their evidence

| field | value | how it was found |
|-------|-------|------------------|
| domain | | |
| evidence | | the automated runs that show each requirement of the class |
| contact | | the code that sets it (M-6.2) |
| tier | | the guards, and each named requirement (M-5.2) |
| footing | | the Canon-C code the extension runs, each function at its class as used, from `CALIBRATION.md` (by hand until the footing tool exists) |
| foreign code | | `soup:<library>@<version> (<share>)` for each wrapped library, or none |
| evidence scope | | for each proved module: machine models, configuration, instantiations, specification depth (`TRUST.md`, TR-3) |

## Trusted base

Everything the label's evidence takes on trust beyond Canon-C's own
"trusted, not proved" list (Canon-C `docs/verification.md`): axioms,
admitted goals, specifications of functions without a body, foreign
libraries, the compiler and the target, the contract handler the
application installs.

## Tools

Every tool used for the evidence, with its version, and for each that
replaces a baseline tool (`TESTING.md`, "Tools"), what it checks that the
baseline does and does not.

| purpose | tool | version | replaces |
|---------|------|---------|----------|
| | | | |

## Deviations

Each accepted deviation (`DEVIATIONS.md`), Required first:

| record | rule | category | scope | accepted by |
|--------|------|----------|-------|-------------|
| | | | | |

## Counts

At the classified commit (`DEVIATIONS.md`, §4):

| | count |
|---|---|
| Required deviations | |
| Advisory deviations | |
| pinned tests | |
| pinned analysis findings | |
| MC/DC outcomes missed and unexplained | |
| unproved goals, own | |
| unproved goals, inherited from Canon-C (cited) | |

## Domain obligations

Each "an extension must state" item of its domain page, answered, or
pointed to where the extension's documentation answers it.

## Threads (M-7.1)

Keeps Canon-C's contract, or the restated contract in one paragraph.

## Beyond its class

Evidence above the label's class that is not complete (`TESTING.md`,
"Partial evidence").

## Assessor's notes (optional)

Which artefacts exist for an integrator's own qualification work
(requirements trace, coverage report, MISRA record, proof report, tool
versions), and where. This section names no standard and no level under
one, and claims conformity to nothing (`CLASSIFICATION.md`, §0).

## Not checked

What no class covers here: the foreign library's own correctness,
configurations not built, anything else.

## History

| date | change | assurance | record |
|------|--------|-------|--------|
| | classified | | |
