# What a label is about: source, package, deployment

A label is always about one identified thing. Today the scheme classifies
one kind of thing, an extension's **source** at a commit. Two more are
foreseen: **packages** built from it, and **deployments** that combine
it with Canon-C and other code. This page fixes how labels name what they
are about now, so that packages and deployments can be added later,
each by its own CLS record, without changing an existing label.

| level | the thing | status |
|-------|-----------|--------|
| **Source** | An extension's sources at a commit (or the owner's version identifier) | Classified now: every rule of this repository |
| **Package** | A built, distributed form of a classified extension: a C/C++ package manager's package (vcpkg, Conan), a distribution package (Debian, Yocto), an RTOS module (Zephyr), a vendor SDK | Foreseen: §3 states what holds now; full rules to come by record |
| **Deployment** | A program or product built for a target from Canon-C, one or more extensions, foreign libraries and application code | Foreseen: §4 states what holds now; full rules to come by record |

---

## 1. Every label names its subject

The classification sheet names exactly what it is about:

| Field | Source (now) | Package (foreseen) | Deployment (foreseen) |
|-------|--------------|--------------------|-----------------------|
| **Subject level** | `source` | `package` | `deployment` |
| **Identifier** | repository and commit, or owner's version | package name, version and distribution channel | product or program name and build identifier |
| **Configuration** | the macros and flags the evidence was produced with | the build flags and target the package was built with | the build of every component |

A label about one subject is never shown as a label about another: a
source label is not a package's label, and neither is a product's.

## 2. Configuration is part of the subject

Canon-C's own proofs hold in a stated configuration: Frama-C's view of
each unit, with the run-time `require`/`ensure` checks compiled out and
the portable fallbacks of `checked.h` and `bits.h` taken
(`CANON_CHECKED_FORCE_FALLBACK`, `CANON_BITS_FORCE_FALLBACK`), at named
machine models (Canon-C's `docs/verification.md`, "The proved
configuration"). An extension's evidence is likewise produced in a
configuration. So:

- The sheet names the configuration in which the evidence was produced:
  each macro the extension or Canon-C reads that changes its code
  (`CANON_NO_GNU_EXTENSIONS`, `CANON_LIFETIME_DEBUG`, `CANON_NO_REQUIRE`,
  the `FORCE_FALLBACK` flags and the extension's own), and for E4 the
  machine model.
- A build in another configuration is a different subject. It does not
  inherit the label; it may be classified in its own right.

## 3. Packages: what holds now

Until a CLS record gives the full rules, a package may refer to the
label of the source it was built from only if:

1. it names that source's label, with its assurance, and its sheet;
2. it was built from exactly the classified commit, with no patch;
3. its build configuration is the sheet's configuration, or it states
   each difference; and
4. it carries provenance a user can check: at least the source commit and
   the build recipe, and preferably a software bill of materials (SPDX or
   CycloneDX) that names Canon-C's commit, every foreign library with its
   version, and the label.

A package that does not meet all four says "built from a classified
source; the package itself is not classified".

## 4. Deployments: what holds now

A deployment is a product, and judging a product is for whoever builds
and places it on the market, under their own process. This scheme will
not give a deployment a label of its own. What it will give is a
**trust summary** (a bill of trust beside the bill of materials), derived
by rule from the components' labels:

- every component: Canon-C (its modules used, at its commit), each
  extension, each foreign library, with its label, assurance, deviation count
  and configuration;
- the weakest value of each field across the components;
- the Canon-C commits in use, and whether they agree; components built
  against different Canon-C commits are named as such;
- the composition rules of `CLASSIFICATION.md`, §4, applied.

Until a CLS record defines it, a deployment may list its components'
labels, each with its assurance, and must not summarize them as one label.

## 5. Why this is fixed now

Three things cannot be added later without breaking labels:

- **A subject on every label.** Without it, a source label is copied onto
  packages and products that were never checked.
- **Configuration in the subject.** Without it, a label proved with the
  run-time checks off is shown on a build with them on, or the reverse.
- **A machine-readable form.** Packages and bills of materials are read
  by tools. `tools/label.schema.json` is the first draft of that form.
