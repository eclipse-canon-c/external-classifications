# Analysis behind the trust model

**Not normative.** These documents are the analysis that led to
`TRUST.md` and `CALIBRATION.md` (CLS-005). They are kept so that every
option considered, and why it was taken or left, stays on record. Where
anything here differs from the scheme's documents, the scheme's documents
are right.

They were produced on 2026-11-30 by AI agents working independently, each
from one angle, under the author's direction (`AI-USAGE.md`), reading
Canon-C at `64cb151` and this repository as it then stood (CLS-001 to
CLS-004). Three competing designs were then judged, and a synthesis was
written and critiqued.

| file | what it is |
|------|------------|
| [`01-stakeholders.md`](01-stakeholders.md) | Who produces, uses, assesses or depends on a classification, what each asks of it, and the trust questions a scheme must answer |
| [`02-prior-art.md`](02-prior-art.md) | Trust and assurance tiers elsewhere (SPARK's adoption levels, DO-178C, ISO 26262, IEC 61508, IEC 62304, Common Criteria, SLSA, OpenSSF, cargo-vet, CNCF, Eclipse, TRL, MISRA Compliance and others), and the lessons for this scheme |
| [`03-dimensions-and-comparison.md`](03-dimensions-and-comparison.md) | Every axis along which an extension could be classified, and every way of comparing extensions: total order, vector, profiles, scores, distance from the core |
| [`04-composition-and-baseline.md`](04-composition-and-baseline.md) | How trust composes (extension on Canon-C, on another extension, wrapping a foreign library), trusted bases, configurations, and Canon-C as a reference point |
| [`05-pre-mortem.md`](05-pre-mortem.md) | How the scheme could fail by 2031, ranked, with what prevents each failure |
| [`06-reading-of-the-draft.md`](06-reading-of-the-draft.md) | A critical reading of this repository as it stood before CLS-005 |
| [`10-synthesis.md`](10-synthesis.md) | The recommended model, synthesized from the research and from three competing designs (one each for simplicity, rigour and adoption) after three judges scored them |
| [`11-critique-of-the-synthesis.md`](11-critique-of-the-synthesis.md) | A completeness critique of the synthesis, checked against Canon-C: factual errors with corrections, gaps, inconsistencies |

## How the decisions differ from the synthesis

The synthesis is a proposal; CLS-005 records what the author decided.
The main differences:

- **No single grade.** The synthesis proposed grade words (Listed, Shown,
  Replayed, Examined, Proved) computed from evidence and assurance
  together. The critique found that this made Canon-C's proved core read
  "Shown", against its own records. The tier of trust is instead the pair
  evidence · assurance (`TRUST.md`, §1). Grade words are
  `OPEN-QUESTIONS.md`, T1.
- **Facts corrected** as the critique found them, among them: Canon-C's
  smoke tests are pinned (234 failures in 19 units), not clean;
  `arena.h`'s unproved goals are 31 inherited from `memory.h` and 2 of its
  own.
- **No standards crosswalk.** The synthesis proposed an informative
  mapping to standards' objectives; it would contradict
  `CLASSIFICATION.md`, §0, and was left out.
- **Machinery deferred, not adopted.** Signed statements, the generated
  fact file, computed status windows and the first profiles are open
  questions (`OPEN-QUESTIONS.md`, T2 to T7), not rules.
