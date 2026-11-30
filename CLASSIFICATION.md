# The classification label

Every registered extension carries one label of six fields:

```
<name> — <domain> · <evidence> · <contact> · <tier> · <core reliance> · Canon-C @ <commit>
```

Each field answers one question:

| field | question |
|-------|----------|
| domain | What does it do? |
| evidence | How strongly is it checked? |
| contact | How does it touch the world outside the memory it is given? |
| tier | What must the platform provide? |
| core reliance | How much of what it builds on is proved? |
| Canon-C pin | Against which core was all of this checked? |

---

## 1. The fields

### 1.1 Domain

One code from [`domains/`](domains/README.md): a class and a subclass,
for example `CMP.NUM`. An extension spanning two domains is two modules,
each with its own code; an extension is registered under the code of its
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
Conformant, Tested, Analysed, Verified.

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

`T0`, `T1` or `T2` (`CANON-C-BASELINE.md`, §2), at least the highest tier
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

### 1.5 Core reliance

How much of the Canon-C code the extension reaches is proved. Computed by
the include check (`TESTING.md`, E1) from every Canon-C header the
extension's headers reach, against `CANON-C-BASELINE.md`, §3:

| value | every Canon-C header reached is |
|-------|---------------------------------|
| `verified-only` | a verification unit, or a header the units include (`types.h`, `sizes.h`, `contract.h`) |
| `reviewed` | as above, or reviewed but not proved (`queue.h`, `data/convenience/`) |
| `mixed` | anything else, including `algo/`, `util/`, `scope.h`, `ownership.h` |

`ownership.h`'s annotations (`owned()`, `borrowed()`, `moved()`,
`dropped()`) expand to no code; an extension that reaches `ownership.h`
only for them, and is otherwise `verified-only`, is `verified-only`. One
that instantiates `DEFINE_OWNED` or `DEFINE_BORROWED`, which generate
functions no Canon-C proof covers, is `mixed`. (This exception is
open: `OPEN-QUESTIONS.md`, C1.)

`E4` requires `verified-only` for the code it proves.

### 1.6 Canon-C pin

A Canon-C commit, short form in the label, full form in the entry. Every
other field is true at this commit. A foreign library's version, when
there is one, is in the entry, not the label.

---

## 2. Assigning a label

- A label is assigned from the extension's repository at the commit its
  entry names: its code, its CI's runs, its records. Claims in prose count
  for nothing.
- Each field is assigned on its own. A high evidence class does not
  imply a narrow contact, nor the reverse.
- When a field cannot be decided, the lower value is given and the
  question is written in the entry.

## 3. Keeping a label

- **Re-pinning.** When an extension moves to a new Canon-C commit, its
  label holds only once its CI has passed at that commit. Until then the
  entry shows the old pin.
- **Baseline moves.** When this repository moves its own Canon-C pin
  (`CANON-C-BASELINE.md`), core reliance is recomputed for every entry:
  a header that becomes a verification unit can raise it; one that loses
  its unit can lower it.
- **Lost evidence.** A requirement that stops holding (a job removed, a
  pin left stale) lowers the class to the highest that still holds. The
  entry says when and why.

## 4. Extensions built on extensions

An extension that includes another registered extension:

- names it, and its label, in its entry;
- has core reliance no higher than the extension it includes;
- carries its own evidence class, and the entry states the lower of the
  two for the composed code.

## 5. Changing this scheme

A change to a field, a value or a rule here is a record in `records/`
(CLS-NNN). The record names every registered entry it moves.
