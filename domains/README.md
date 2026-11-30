# Domains

Where extensions live. The five classes are cut by **what the code touches
outside the memory it is given**, because that, more than the subject, is
what decides how an extension fits Canon-C: which layer it reaches, which
tier it needs, which contact value it can have, and how much of it can be
proved.

| class | page | work happens in | touches | typical contact | typical tier | nearest to the verified core? |
|-------|------|-----------------|---------|-----------------|--------------|-------------------------------|
| `CMP` Computation | [CMP.md](CMP.md) | [`computation`](https://github.com/eclipse-canon-c/computation) | nothing | `pure` | T0, T1 | yes: can reach E4, with E4 footing |
| `EXE` Execution | [EXE.md](EXE.md) | [`concurrency`](https://github.com/eclipse-canon-c/concurrency) | time, threads, the scheduler | `handle`, `callback`, `global` | T2 + named | changes Canon-C's thread contract (M-7.1) |
| `ENV` Environment | [ENV.md](ENV.md) | [`io`](https://github.com/eclipse-canon-c/io) | files, networks, devices, log sinks | `handle` | T2 + named; T1+device | proofs stop at the system call |
| `INT` Interaction | [INT.md](INT.md) | [`interaction`](https://github.com/eclipse-canon-c/interaction) | screens, input, audio | `callback` | T2 + named | the furthest |
| `PLT` Platform | [PLT.md](PLT.md) | [`platform`](https://github.com/eclipse-canon-c/platform) | the build, not the running program | none at run time | as the target | not applicable |

The repositories in "work happens in" are **planned and not yet
created**: until each exists, its link does not resolve. See "Class
repositories" below.

## Class repositories

Each class has one repository in the `eclipse-canon-c` organization,
named by topic, where the extensions of that class are built. This
repository holds the rules and the classification; the class
repositories hold the code.

| class | repository | status |
|-------|------------|--------|
| `CMP` Computation | [`eclipse-canon-c/computation`](https://github.com/eclipse-canon-c/computation) | planned |
| `EXE` Execution | [`eclipse-canon-c/concurrency`](https://github.com/eclipse-canon-c/concurrency) | planned |
| `ENV` Environment | [`eclipse-canon-c/io`](https://github.com/eclipse-canon-c/io) | planned |
| `INT` Interaction | [`eclipse-canon-c/interaction`](https://github.com/eclipse-canon-c/interaction) | planned |
| `PLT` Platform | [`eclipse-canon-c/platform`](https://github.com/eclipse-canon-c/platform) | planned |

What each class repository starts with:

- a README that names its class, links its domain page here, and states
  that it follows this scheme at a named CLS record;
- one directory per extension, each with its classification sheet
  (`templates/classification-sheet.md`) and its own records namespace
  (M-8.1), deviations included (`DEVIATIONS.md`);
- automated runs that produce the evidence its extensions claim
  (`TESTING.md`), and the include check (`tools/`);
- a security policy naming its contact (M-8.4, `SECURITY.md`);
- Canon-C's licence and AI notice, as this repository has them, unless
  the repository's maintainers choose otherwise for a reason they record.

Extensions built by others, elsewhere, are classified in the same way;
the class repositories are where this project's own extensions live, not
the only place extensions may live.

## Codes

| code | domain |
|------|--------|
| `CMP.NUM` | Numerics: fixed-point, linear algebra, signal processing, decimal arithmetic, special functions, statistics |
| `CMP.HASH` | Non-cryptographic hashing and checksums |
| `CMP.CRYPT` | Cryptography, including random numbers for security |
| `CMP.ENC` | Encoding and serialization: text and binary formats |
| `CMP.ZIP` | Compression |
| `EXE.THR` | Threads and synchronization |
| `EXE.LF` | Lock-free structures and memory reclamation |
| `EXE.ASYNC` | Event loops and asynchronous I/O |
| `EXE.SCHED` | Schedulers and real-time operating systems |
| `EXE.TIME` | Clocks, timers, deadlines |
| `ENV.NET` | Network stacks, sockets, protocols |
| `ENV.STORE` | Persistent storage: files beyond `util/file.h`, key-value stores, databases |
| `ENV.OBS` | Logging, tracing and metrics beyond `util/log/` |
| `ENV.HW` | Device access: registers, buses (CAN, SPI, I²C, UART), drivers |
| `INT.GFX` | Graphics, windowing, input, audio |
| `INT.GUI` | User-interface toolkits |
| `PLT.TEST` | Test frameworks and harnesses |
| `PLT.TARGET` | Toolchains, targets and their support files |
| `PLT.STD` | Adapters to industry platform standards |

## Named platform requirements

The tier field's additions (`CLASSIFICATION.md`, §1.4). A new one is
added by record.

| name | the platform must provide |
|------|---------------------------|
| `threads` | a threads implementation (C11 `<threads.h>`, POSIX threads, or an RTOS's) |
| `atomics` | lock-free atomic operations of the widths the extension states |
| `posix` | the POSIX interfaces the extension names |
| `sockets` | a sockets interface (BSD sockets or a stack's equivalent) |
| `fs` | a filesystem beyond C's `<stdio.h>` |
| `clock` | a monotonic clock |
| `device` | the hardware the extension drives, named in its sheet |
| `display` | a display, window system or framebuffer |
| `rtos` | the RTOS the extension runs under, named in its sheet |

## What every domain page states

For each code:

- **Scope**: what belongs, and what belongs elsewhere.
- **Canon-C already provides**: what the core has at the pinned commit, so
  an extension does not duplicate it, and whether it is proved.
- **An extension must state**: the obligations of that domain, on top of
  `METHODOLOGY.md`.

Domain pages name no third-party library as a recommendation. An
extension's classification sheet names the library it wraps; its fit is
assessed there.
