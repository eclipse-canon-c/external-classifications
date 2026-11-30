# EXE — Execution

**Work happens in:** [`eclipse-canon-c/concurrency`](https://github.com/eclipse-canon-c/concurrency) (planned, not yet created).

Code that deals in time, threads and scheduling. Every `EXE` extension
meets Canon-C's single-threaded contract (`BASELINE.md`, §4) head
on, so M-7.1 is its first obligation: keep the contract and say so, or
state in one place exactly how the extension changes it.

Obligations common to every `EXE` code:

- The thread-safety statement (M-7.1), naming each object that may be
  shared, under which synchronization.
- What the extension requires of Canon-C's `canon_contract_handler`: set
  before any thread starts, and thread-safe if checks can fire on more than
  one thread.
- Whether it is used with `CANON_LIFETIME_DEBUG`, and if so, that the
  target has the 64-bit atomics the token counter needs, or that
  `CANON_LIFETIME_NO_ATOMICS` is set and only one thread runs.
- ThreadSanitizer on its threaded tests from E3 (`TESTING.md`).

---

## EXE.THR — Threads and synchronization

**Scope.** Creating and joining threads; mutexes, condition variables,
semaphores, once-flags; handing a Canon-C object from one thread to
another.

**Canon-C already provides.** Nothing. Canon-C owns no threads and has no
locks.

**An extension must state:**
- how ownership of a Canon-C object moves between threads, and where the
  happens-before edge comes from;
- that every wait on a condition is in a loop (spurious wake-ups);
- which tier requirement it adds (`threads`, `posix`, `rtos`).

## EXE.LF — Lock-free structures

**Scope.** Queues, stacks and maps shared between threads without locks;
memory reclamation (epochs, hazard pointers).

**Canon-C already provides.** Single-owner containers (`data/`, proved for
one thread). None is safe to share.

**An extension must state:**
- the memory orderings it uses, and for each, why it suffices;
- the producer and consumer counts it supports (SPSC, MPSC, MPMC);
- its progress guarantee (lock-free, wait-free, obstruction-free);
- the `atomics` widths it needs, and its behaviour on a target without them
  (refused at compile time, M-5.3).

## EXE.ASYNC — Event loops and asynchronous I/O

**Scope.** Event loops, readiness and completion notification, futures.

**Canon-C already provides.** Nothing.

**An extension must state:**
- the callback boundary (contact `callback`): which Canon-C objects a
  callback may touch, and which it must not;
- who owns each buffer while an operation is in flight, and when ownership
  returns (`borrowed()` across a suspension is a lifetime the caller must
  keep);
- that no callback runs after its owner has been released.

## EXE.SCHED — Schedulers and RTOS

**Scope.** Task schedulers; integrating Canon-C code into an RTOS's tasks,
queues and interrupts.

**Canon-C already provides.** Platform tiers and their guards; a contract
handler that can be replaced at start-up (for example to report and enter a
safe state); `integrations/autosar/` as an example of an adapter at this
level.

**An extension must state:**
- which Canon-C calls are allowed from interrupt context (none by default:
  Canon-C makes no promise there);
- the RTOS and its version (`rtos` requirement);
- stack use, where it can be bounded.

## EXE.TIME — Clocks, timers, deadlines

**Scope.** Wall and monotonic clocks, timers, deadlines and timeouts.

**Canon-C already provides.** A monotonic stopwatch (`util/stopwatch.h`,
not proved; needs an OS clock, Tier 2).

**An extension must state:**
- which clock it reads, monotonic or wall, and its resolution;
- the overflow or wrap-around point of its time type, and what happens
  there;
- the `clock` or `device` requirement it adds.
