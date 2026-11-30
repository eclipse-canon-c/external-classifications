# Deviations

An extension that does not meet one of this scheme's rules says so,
argues why, and shows it in its label. Nothing is let through silently.
This is the discipline Canon-C keeps for itself: each MISRA deviation a
`MISRA-DEV-NNN` record, each unproved goal argued under a `VERIFY-NNN`
record in its `docs/deviations.md`, each failing test pinned with its
reason.

---

## 1. Four things that are not the same

| | what it is | where it lives | effect on the label |
|---|------------|----------------|---------------------|
| **Deviation** | The extension deliberately does not meet a rule of `METHODOLOGY.md`, and argues why | A deviation record in the extension's records (§3) | Required deviations are counted in the label (§4) |
| **Residual** | A proof goal left unproved, with its argument | The extension's proof records; a residual inherited from Canon-C cites Canon-C's `VERIFY-NNN` and is not re-argued (`TESTING.md`, E4) | None by itself; counted in the sheet |
| **Pin** | A test, analysis finding or goal that does not pass somewhere, named with its reason (M-8.3) | The extension's pins files and records | None by itself; counted in the sheet |
| **Scheme exception** | A rule of this scheme is wrong for a whole kind of extension | A CLS record in this repository (`records/`), which changes the rule | The rule changes for everyone; no extension deviates from it any more |

A deviation never buys an evidence class. A class's requirements
(`TESTING.md`) are met or not met: an extension that does not run its
tests is not E2 with a deviation, it is E1. Deviations are from
`METHODOLOGY.md`'s rules and from the domain obligations, not from the
classes.

## 2. Rule categories

Every rule of `METHODOLOGY.md` has one category, in the manner of MISRA's
own guideline categories:

| category | may an extension deviate? | the principle |
|----------|---------------------------|---------------|
| **Mandatory** | No. An extension that breaks one is not a classified extension of Canon-C, and no label is given | Rules whose breach makes the label false, or makes building on Canon-C unsound |
| **Required** | Yes, with a deviation record that argues it, accepted as §3.3 says; the label shows the count | Conventions a user relies on when building on the extension |
| **Advisory** | Yes, with a deviation record; the label does not change | Style and process that help, but whose absence does not change what a user can rely on |

### The rules, by category

| rule | | category |
|------|---|----------|
| M-1.1 | Pinned | Mandatory |
| M-1.2 | Unmodified | Mandatory |
| M-1.3 | Public headers only | Required |
| M-1.4 | One direction | Mandatory |
| M-2.1 | Above util/ | Mandatory |
| M-2.2 | Own layers, same rule | Required |
| M-2.3 | Extensions on extensions (no cycles) | Mandatory |
| M-2.4 | Least reach | Advisory |
| M-3.1 | Coding rules | Required |
| M-3.2 | Header-only by default | Advisory |
| M-3.3 | Module layout | Advisory |
| M-3.4 | Header comment | Required |
| M-3.5 | Errors are values | Required |
| M-3.6 | Ownership at the boundary | Required |
| M-3.7 | Contracts | Required |
| M-4.1 | Own prefix | Required |
| M-4.2 | Reserved names | Mandatory |
| M-4.3 | Header names | Required |
| M-5.1 | Inherited tiers | Mandatory |
| M-5.2 | New requirements, guarded at origin | Required |
| M-5.3 | No silent narrowing | Mandatory |
| M-6.1 | One adapter | Required |
| M-6.2 | Contact stated | Mandatory |
| M-6.3 | Errors mapped | Required |
| M-6.4 | Allocation explicit | Mandatory |
| M-6.5 | Lifetimes paired | Required |
| M-6.6 | Version pinned | Mandatory |
| M-6.7 | Licence compatible | Mandatory |
| M-7.1 | Contract kept or restated | Mandatory |
| M-7.2 | No new globals by default | Mandatory |
| M-8.1 | Records | Required |
| M-8.2 | Predicted, then scored | Advisory |
| M-8.3 | Pinned, not skipped | Mandatory |
| M-8.4 | Security contact | Required |

**Domain obligations** (each domain page's "an extension must state") are
Mandatory to *state*: "not checked" or "not known" is an allowed answer,
silence is not.

Every Mandatory rule is one that says what is true (M-6.2, M-6.4, M-7.1:
*state* the contact, the allocation, the thread contract) or keeps the
structure sound (M-1.2, M-1.4, M-2.3). None asks for a particular way of
building; those are Required or Advisory.

## 3. A deviation record

### 3.1 Where

In the extension's own records (M-8.1), in its own namespace with a
`DEV` part: for an extension whose prefix is `CNET`, `CNET-DEV-001`,
`CNET-DEV-002`, …, never reused.

### 3.2 What it says

| Field | Value |
|-------|-------|
| **ID** | `<PREFIX>-DEV-NNN` |
| **Rule** | the rule deviated from (`M-x.y`, or a domain obligation by page and item) and its category |
| **Scope** | exactly where: files, functions, macros, configurations; "the whole extension" only when it is |
| **Reason** | why the rule cannot or should not be met here |
| **Consequence** | what a user of the extension can no longer rely on, because of this deviation |
| **Mitigation** | what is done instead, and how it is checked |
| **Accepted by** | as §3.3 |
| **Dates** | raised; accepted; reviewed; closed, if it is |

`templates/deviation-record.md` is a starting point.

### 3.3 Who accepts it

| the label's assurance | a Required deviation is accepted by | an Advisory one |
|-----------------------|-------------------------------------|-----------------|
| `claimed` or `shown` | the author, who records it | the author |
| `replayed` or `examined` | whoever made the replay or examination statement, who names it in that statement; for a registered label, this repository's reviewers | the author |

A deviation not accepted as above is not a deviation: the rule is simply
not met, and if it is Mandatory or Required no label is given until it
is met or accepted.

### 3.4 How long it lasts

A deviation holds for the commit the sheet names. When the extension
moves, each deviation is re-read: still needed, narrowed, or closed. A
deviation whose scope has grown is a new record.

## 4. The label shows it

When an extension has accepted Required deviations, its evidence field
carries their count:

```
active · fixq 1.4.0 — CMP.NUM · E3 [2 dev] on E4 · replayed:external·shared · pure · T0 · Canon-C @ 64cb151 · CLS-005
```

reads: E3, with two accepted deviations from Required rules, listed in
the sheet. Advisory deviations are listed in the sheet and not counted in
the label.

The sheet's **counts** section gives, for the classified commit:
Required and Advisory deviations; pinned tests; pinned analysis
findings; MC/DC outcomes missed and unexplained; unproved goals, own and
inherited. Counts are numbers, so that two extensions can be compared,
and so that a long list of pins cannot hide behind a class.

## 5. Collected across the registry

`DEVIATION-INDEX.md` counts, for each rule, the accepted deviations in
registered entries. It exists to test the rules, not the extensions:

- When three or more registered extensions deviate from the same Required
  or Advisory rule for the same reason, a CLS record reviews the rule.
  The likely outcomes: the rule is right and stays; the rule is wrong
  for a kind of extension and gains a scheme exception (§1); the rule is
  wrong and changes.
- A Mandatory rule is never in the index: there are no deviations from
  it.

Deviations of labels outside the registry are not collected here: they belong
to their owners. An owner may share them with the index, anonymised, to
help the rules improve.
