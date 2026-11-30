# <PREFIX>-NNN: <Title>

> A record in an extension's own repository (`METHODOLOGY.md`, §8),
> shaped as Canon-C's records are. Commit it with, or before, the change
> it describes, before CI runs it.

| Field          | Value |
|----------------|-------|
| **ID**         | <PREFIX>-NNN |
| **Date**       | YYYY-MM-DD |
| **Status**     | PREDICTED. Committed before its change has run in CI. |
| **Status update** | (after the run) Scored: P1 MATCH, P2 MISS, … CLOSED. |
| **Baseline**   | The commit and CI run this change starts from, and their result. |
| **Canon-C**    | The Canon-C commit, and whether this record moves it. |
| **Scope**      | Every file the change touches. |

## What was decided

Why this change, in a few sentences. Cite the methodology rules
(M-x.y) and domain obligations it serves.

## What changes

Each change, one bullet each.

## Measured here

What was run before committing, locally or in a probe, and what it gave.

## Predictions

| # | prediction | falsified if | confidence |
|---|------------|--------------|------------|
| P1 | | | |

## Scored

(after the run) Each prediction as it fell, with the run that shows it.
A miss is written as a miss, with what it teaches.

## Pins

Any test, finding or goal pinned or unpinned by this record, by name,
with its reason.

## What follows

The next record this one makes necessary, if any.
