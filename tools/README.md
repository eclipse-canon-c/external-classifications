# Tools

Automated checks every extension can run the same way, so that a label's
measured fields mean the same for every extension, whoever classifies it.
None is written yet. Each is specified here; each, once written, is pinned
to the CLS record it implements and to the baseline's Canon-C commit.

| tool | status | does | needed for |
|------|--------|------|------------|
| `include-check` | planned | Reads every `#include` an extension reaches; fails on M-1.3, M-1.4, M-2.2, M-2.3 and M-4.3; lists the Canon-C headers and macros reached, the input to footing | E1 (`TESTING.md`); footing (`TRUST.md`, §3) |
| `footing-check` | planned | From the include check's list and a fact file generated from Canon-C's records at the extension's pin, works out each Canon-C function's class as the extension uses it (types, machine model, configuration) | footing (`TRUST.md`, §3, FT-2); `CALIBRATION.md` |
| `label.schema.json` | draft | The machine-readable form of a label and its sheet's key facts | packages and bills of materials (`ARTIFACTS.md`); the registry (`OPEN-QUESTIONS.md`, R1) |
| `sheet-check` | planned | Checks a classification sheet: every field filled, label consistent with its fields, deviations and counts present, links resolve | registration (`METHODOLOGY.md`, §9.3) |
| `deviation-index` | planned | Builds `DEVIATION-INDEX.md` from registered sheets | `DEVIATIONS.md`, §5 |
| `baseline-check` | planned | Re-reads `BASELINE.md`'s facts from Canon-C's records at its pinned commit and reports any that no longer match | moving the baseline (`OPEN-QUESTIONS.md`, B4) |

Until a tool exists, its check is done by hand, and the sheet says so.
