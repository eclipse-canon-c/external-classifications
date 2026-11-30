# Security, status, disputes and revocation

What happens when something is found wrong after a label is given: a
vulnerability, a false label, a disagreement. A label says what was
checked; it does not say that nothing is wrong (`CLASSIFICATION.md`,
§0). This page is how the scheme stays honest when something is.

---

## 1. Reporting

- **A vulnerability in an extension**: report it to the extension's
  security contact (M-8.4), privately, as that extension's security policy
  says. Do not report it in this repository's public issues.
- **A vulnerability in Canon-C**: as Canon-C's own `SECURITY.md` says.
- **A false or out-of-date registered label**, or a vulnerability in a
  registered extension whose owner does not respond: privately, to this
  repository's maintainers, through GitHub's private vulnerability
  reporting for this repository (to be enabled before the registry
  opens).
- **A problem with the scheme itself** (a rule that is wrong, unclear or
  exploitable): a public issue in this repository, unless describing it
  would expose a particular extension's users, in which case privately as
  above.

## 2. Entry status

A registered entry carries a **status**, separate from its label and
shown before it wherever the registry shows the label:

| status | means |
|--------|-------|
| `active` | The label holds at the commit it names, and nothing known says otherwise |
| `advisory` | A known vulnerability or defect affects the classified commit, in the extension or in a foreign library it pins. The advisory is linked. The label still describes what was checked, but a user must read the advisory |
| `suspended` | The label is not to be relied on until it is re-checked: its evidence is unavailable, or a reported problem is being examined |
| `withdrawn` | The label was found not to hold, or was given on false evidence. The entry stays, with the reason, so that the history is visible |
| `unmaintained` | The owner no longer maintains the extension, or does not answer. The label describes the past commit only |

Rules:

- Any known vulnerability in a registered extension, or in a foreign
  library at the version it pins, moves its entry to `advisory` once the
  registry learns of it, without waiting for the owner.
- An entry stays `advisory` until a commit that fixes it is classified,
  or the owner shows that the classified configuration is not affected.
- Labels outside the registry have no registry status. Their owners keep
  the status in their sheets, with the same values, and show it before the
  label (`TRUST.md`, §5).

## 3. What every extension provides

- **A security contact** (M-8.4): a channel for private reports, named
  in the sheet. Optional for a `claimed` label that is never shown to anyone
  else.
- **Its foreign libraries' versions**, machine-readable (`ARTIFACTS.md`,
  §3), so that advisories against them can be matched automatically.

## 4. Disputes

A dispute is a disagreement about a registered label: its owner disputes
a value the reviewers gave, or someone else shows evidence that a label
does not hold.

- A dispute is a record in this repository, `DSP-NNN`, public unless it
  concerns an unfixed vulnerability.
- The owner has 30 days to respond to a dispute about their label.
- It is decided by a reviewer who did not give the label, and the
  decision is recorded with its reasons. One appeal, to the project's
  leads.
- The registry decides disputes about registered labels only. It never
  issues findings about a label it did not replay or examine.

## 5. Revocation

A registered label is withdrawn for one of these reasons, and no other:

1. its evidence was false;
2. its evidence is no longer available to anyone (`TESTING.md`, "What
   counts as evidence");
3. an `advisory` stayed unaddressed beyond a time the registry sets and
   publishes;
4. the extension's terms changed so that its evidence is no longer
   public.

Withdrawal is a record, names the reason, and leaves the entry visible
with status `withdrawn`.
