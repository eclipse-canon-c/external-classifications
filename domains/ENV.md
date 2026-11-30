# ENV — Environment

**Work happens in:** [`eclipse-canon-c/io`](https://github.com/eclipse-canon-c/io) (planned, not yet created).

Code that moves data between the program and something outside it: files,
networks, devices, log sinks. Typical contact is `handle`: an open file,
socket, connection or device the caller owns and releases. Proofs, where an
extension has them, stop at the system or driver call; what lies past it
is trusted and named.

Obligations common to every `ENV` code:

- Each handle is `owned()` by the caller and released by one function
  annotated `dropped()` (M-6.5), including on every error path.
- Every error the outside world can return is mapped to the extension's
  error type, in one table (M-6.3). Partial reads and writes are results,
  not errors hidden by a retry the caller cannot see.
- Buffers come from the caller, or from an arena or pool the caller gives.
- Timeouts, where an operation can block, are parameters, not constants.

---

## ENV.NET — Networking

**Scope.** Sockets, network stacks, and protocols on top of them. Encoding
a message is `CMP.ENC`; scheduling many connections is `EXE.ASYNC`.

**Canon-C already provides.** Nothing.

**An extension must state:**
- the limits it enforces on what a peer sends (sizes, counts, rates), each
  settable by the caller;
- whether it blocks, and if so where the timeout is;
- the `sockets` or `device` requirement, and for an embedded stack, the
  stack and its version;
- that untrusted input is fuzzed (required at E2).

## ENV.STORE — Persistent storage

**Scope.** Files beyond what `util/file.h` covers, key-value stores,
databases.

**Canon-C already provides.** File reading and writing with `Result` and
arena support (`util/file.h`, not proved; Tier 2).

**An extension must state:**
- its durability guarantee: when data is on stable storage, and what a
  crash at each step leaves;
- whether it is safe for more than one process or thread (M-7.1);
- the `fs` requirement, or the storage device it drives.

## ENV.OBS — Logging, tracing, metrics

**Scope.** Logging to more sinks or in more forms than `util/log/` has;
tracing; metrics.

**Canon-C already provides.** Zero-allocation logging whose failures are
observable (`util/log/`, not proved); diagnostics chains rendered into a
caller's buffer with no `FILE*` (`semantics/diag.h`'s `diag_render`,
proved).

**An extension must state:**
- what happens when the sink is full or failing: dropped with a count,
  blocked, or an error, never silently lost;
- whether logging can allocate, and when;
- whether it may be called from more than one thread, or from interrupt
  context.

## ENV.HW — Device access

**Scope.** Registers, buses (CAN, SPI, I²C, UART), DMA, drivers.

**Canon-C already provides.** Fixed-width types and bit operations
(`types.h`, `bits.h`, proved); `diag_render` for sending diagnostics over a
bus.

**An extension must state:**
- the device, and the part numbers or IP blocks it was checked on
  (`device` requirement);
- each register access's width and ordering, and how `volatile` is used;
- which functions may run in interrupt context;
- what WP's proofs (if any) assume about the device: memory-mapped I/O is
  outside WP's model and must be named as trusted.
