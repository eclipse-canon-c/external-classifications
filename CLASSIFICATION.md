# The classification label

Every classified extension carries one label, whoever classifies it and
whether or not it is ever published:

```
<status> · <name> <version> — <domain> · E<own>[ [P k/n]][ [n dev]] on E<footing> · <assurance>[:<separation>]·<visibility> · <contact> · <tier> · Canon-C @ <commit> · <scheme>
```

For example (an invented extension, for the shape only):

```
active · fixq 1.4.0 — CMP.NUM · E3 [P 2/3] on E4 · replayed:external·public · pure · T0 · Canon-C @ 64cb151 · CLS-005
```

The **short form**, the least that may be shown anywhere (a badge, a
table, a README, a bill of materials), keeps the status, the name and
version, the domain and the tier of trust:

```
active · fixq 1.4.0 — CMP.NUM · E3 [P 2/3] on E4 · replayed:external·public
```

Each field answers one question:

| field | question | kind |
|-------|----------|------|
| status | Does the label still hold today? | gate (`SECURITY.md`, §2; `TRUST.md`, §5) |
| name and version | Which extension, and which release of it? | identity |
| domain | What does it do? | facet |
| evidence | What was shown about its own code? | trust (`TRUST.md`, §2) |
| footing | What does it stand on, as it uses it? | trust (`TRUST.md`, §3) |
| assurance | Who confirmed it, how independent are they, who can see the evidence? | trust (`TRUST.md`, §4) |
| contact | How does it touch the world outside the memory it is given? | facet |
| tier | What must the platform provide? | facet |
| Canon-C pin | Against which core was all of this checked? | identity |
| scheme | Which version of this scheme does the label follow? | identity |

**The tier of trust** is evidence, footing and assurance together, as
`E3 on E4 · replayed:external·public`. How tiers of trust compare, with
each other and with Canon-C's own, is [`TRUST.md`](TRUST.md).

A label is about one subject: today, an extension's sources at a
commit, in a stated configuration (`ARTIFACTS.md`). Accepted deviations
from Required rules are counted beside its evidence, as `E3 [2 dev]`
(`DEVIATIONS.md`, §4).

---

## 0. What a label is, and is not

A label is a **statement of what was observed**: which checks ran, with
which tools, on which subject, against which Canon-C commit, by whom. It
is true or false as a matter of record, and anyone with access to the
evidence can check it.

It is not:

- **a warranty.** It promises nothing about behaviour beyond what the
  evidence shows, and no one who gives or checks a label accepts
  liability through it. The repository's licence disclaims warranty for
  the scheme; the same applies to every label given under it.
- **a judgment of fitness** for any product, use or market. That is for
  whoever builds the product, under their own process.
- **a conformity statement or a certification.** No label, badge or
  classification sheet names a safety or security standard, or a level
  under one: no SIL, ASIL, DAL, software safety class or similar. A sheet
  may carry an **assessor's notes** section listing which artefacts exist
  (requirements trace, coverage report, MISRA record, proof report, tool
  versions) for an integrator's own qualification work, without claiming
  conformity to anything.
- **an interpretation of regulation.** The scheme produces evidence and
  describes it, in human- and machine-readable form. Whether that evidence
  serves an obligation under any law (product liability, cyber-resilience,
  medical or automotive regulation) is for whoever bears the obligation.
- **a score.** Two labels are compared component by component
  (`TRUST.md`, §6). One component being higher says nothing about
  another, and none is summed with another.

---

## 1. The fields

### 1.1 Domain

One code from [`domains/`](domains/README.md): a class and a subclass,
for example `CMP.NUM`. An extension spanning two domains is two modules,
each with its own code; an extension is classified under the code of its
main purpose and lists the others.

| class | the code touches | subclasses |
|-------|------------------|------------|
| `CMP` Computation | nothing: buffers in, buffers out | `NUM`, `HASH`, `CRYPT`, `ENC`, `ZIP` |
| `EXE` Execution | time, threads, the scheduler | `THR`, `LF`, `ASYNC`, `SCHED`, `TIME` |
| `ENV` Environment | files, networks, devices, log sinks | `NET`, `STORE`, `OBS`, `HW` |
| `INT` Interaction | screens, input, audio | `GFX`, `GUI` |
| `PLT` Platform | the build and its targets, not the running program | `TEST`, `TARGET`, `STD` |

### 1.2 Evidence

`E0` to `E4`, as [`TESTING.md`](TESTING.md) defines them: Listed,
Conformant, Tested, Analysed, Verified. Given per module: the label shows
the floor over the modules of the public API, and a subset marker for
proved ones, `[P k/n]`; a proved module below E3 shows `E2+P`; an E4
module states its scope (`TRUST.md`, §2).

### 1.3 Contact

How the extension, or the foreign library it wraps, reaches outside the
memory the caller gives it. Its value follows from the code, and it
predicts how cleanly the extension can keep Canon-C's conventions:

| value | means | fit with Canon-C's conventions |
|-------|-------|-------------------------------|
| `pure` | Reads and writes only caller-supplied memory; no handle, no callback into the caller, no global | Full: buffers as slices, failures as `Result`, nothing to own |
| `handle` | Keeps state behind an object the caller owns and releases | Full at the boundary: the handle is `owned()`, its release `dropped()`; foreign error codes mapped |
| `callback` | Calls back into the caller, or runs the caller's code on its own schedule (event loops, RTOS tasks, GUI frames) | Contained: Canon-C conventions hold on each side of the callback, not across it; the boundary is stated (M-6.2) |
| `global` | Needs process-wide state: an init call, a registry, a global configuration | Contained: each global named, who writes it and when (M-7.2) |

The most outward value applies: `global` over `callback` over `handle`
over `pure`.

### 1.4 Tier

`T0`, `T1` or `T2` (`BASELINE.md`, §2), at least the highest tier
of the Canon-C headers included, followed by every requirement the
extension adds, each named (M-5.2):

```
T1            needs only what Canon-C's Tier 1 needs
T2+threads    hosted libc, and a threads implementation
T2+posix      hosted libc, and POSIX
T1+device     32-bit size_t, and a device the extension drives
```

Named requirements in use are listed in `domains/README.md`; a new one is
added by record.

### 1.5 Footing

The lowest evidence class of the code the extension runs but did not
write (Canon-C, and any extension it builds on), counting a Canon-C
function at E4 only where it is proved **as the extension uses it**:
its instantiation types, the target's machine model and the configuration
all among those Canon-C proves. Otherwise it counts at the class its
tests support, as [`CALIBRATION.md`](CALIBRATION.md) gives it. Code that
expands to nothing (types, declarations, `ownership.h`'s annotations)
does not lower footing; a macro that generates functions counts as the
code it generates. Foreign libraries are not on this scale; they are
shown as `soup:<library>@<version> (<share>)` in the sheet.

The full rules are `TRUST.md`, §3. `E4` evidence requires E4 footing on
every path its proof reaches.

### 1.6 Canon-C pin

A Canon-C commit, short form in the label, full form in the sheet. Every
other field is true at this commit, and footing is worked out against it,
never against this repository's baseline. A foreign library's version,
when there is one, is in the sheet, not the label.

### 1.7 Assurance

Who, other than the extension's authors, confirmed the label, and so how
much a reader who did not check the evidence must take on trust:

| value | means |
|-------|-------|
| `claimed` | a sheet exists; its evidence has not been made available outside the authors' team |
| `shown` | the evidence has been made available to at least one party outside the authors' team |
| `replayed` | a named non-author re-ran the runs that support the label, from source at its commit, and got its results |
| `examined` | replayed, and a named examiner outside the authors' organization reviewed its judgement items |

With a **separation** (`peer`: the author's organization, another team;
`external`: another organization; `assessor`: another organization under
a named competence regime) and a **visibility** (`private`, `shared`,
`public`). The rules, the same for every assurance, are `TRUST.md`, §4.
The scheme is the same whoever classifies: the same rules, evidence
classes and sheet; only who confirmed, and who can see, differ.

### 1.8 Scheme

The latest CLS record the label follows (`records/`), for example
`CLS-005`. Labels following different versions are compared only where
the later version's record says a value is unchanged.

---

## 2. Assigning a label

- A label is assigned from the extension's sources at the commit its
  sheet names: its code, its automated runs, its records. Claims in prose
  count for nothing, whatever the assurance.
- Each field is assigned on its own. A high evidence class does not
  imply a narrow contact, nor the reverse.
- When a field cannot be decided, the lower value is given and the
  question is written in the sheet.

## 3. Keeping a label

- **Re-pinning.** When an extension moves to a new Canon-C commit, its
  label holds only once its automated runs have passed at that commit.
  Until then the sheet shows the old pin.
- **Baseline moves.** When this repository moves its own Canon-C pin
  (`BASELINE.md`), `CALIBRATION.md` is re-read at the new commit. An
  extension's footing stays as worked out at its own pin; a registered
  extension whose Canon-C functions changed between its pin and the new
  baseline is flagged, so that its owner can re-pin.
- **Lost evidence.** A requirement that stops holding (a job removed, a
  pin left stale) lowers the class to the highest that still holds. The
  sheet says when and why.

## 4. Extensions built on extensions

An extension that includes another classified extension:

- names it, and its label, in its sheet;
- counts it in its footing, at its evidence class (`TRUST.md`, FT-1);
- shows the assurance it inherits beside its own, for the composed code:
  an extension `replayed:external` built on one `claimed` says so, and
  never shows its own assurance alone for code it did not have confirmed.

## 5. Changing this scheme

A change to a field, a value or a rule here is a record in `records/`
(CLS-NNN). The record names every registered entry it moves. Those who
keep labels outside the registry apply it when they move to the version
of the scheme that contains it; the label's scheme field names that
version.
