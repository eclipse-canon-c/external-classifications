# Domains

Where extensions live. The five classes are cut by **what the code touches
outside the memory it is given**, because that, more than the subject, is
what decides how an extension fits Canon-C: which layer it reaches, which
tier it needs, which contact value it can have, and how much of it can be
proved.

| class | page | touches | typical contact | typical tier | nearest to the verified core? |
|-------|------|---------|-----------------|--------------|-------------------------------|
| `CMP` Computation | [CMP.md](CMP.md) | nothing | `pure` | T0, T1 | yes: can reach E4 on `verified-only` |
| `EXE` Execution | [EXE.md](EXE.md) | time, threads, the scheduler | `handle`, `callback`, `global` | T2 + named | changes Canon-C's thread contract (M-7.1) |
| `ENV` Environment | [ENV.md](ENV.md) | files, networks, devices, log sinks | `handle` | T2 + named; T1+device | proofs stop at the system call |
| `INT` Interaction | [INT.md](INT.md) | screens, input, audio | `callback` | T2 + named | the furthest |
| `PLT` Platform | [PLT.md](PLT.md) | the build, not the running program | none at run time | as the target | not applicable |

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
| `device` | the hardware the extension drives, named in its entry |
| `display` | a display, window system or framebuffer |
| `rtos` | the RTOS the extension runs under, named in its entry |

## What every domain page states

For each code:

- **Scope**: what belongs, and what belongs elsewhere.
- **Canon-C already provides**: what the core has at the pinned commit, so
  an extension does not duplicate it, and whether it is proved.
- **An extension must state**: the obligations of that domain, on top of
  `METHODOLOGY.md`.

Domain pages name no third-party library as a recommendation. An
extension's entry names the library it wraps; its fit is assessed there.
