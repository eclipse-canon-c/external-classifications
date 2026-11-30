# CMP — Computation

**Work happens in:** [`eclipse-canon-c/computation`](https://github.com/eclipse-canon-c/computation) (planned, not yet created).

Code that reads and writes only the memory it is given. No handle outlives
a call, no callback reaches the caller's schedule, no global. This is the
class closest to the verified core: an extension here can keep `pure`
contact, Tier 0 or 1, and E4 footing, and so can reach E4.

Obligations common to every `CMP` code:

- Inputs and outputs are caller-supplied buffers (`core/slice.h`'s views,
  or `data/` containers), with capacity checked before writing.
- Arithmetic on sizes and indices uses `core/primitives/checked.h`.
- No allocation, or allocation only from a caller-supplied arena or pool.
- Results are deterministic for the same inputs, or the sheet says why not.

---

## CMP.NUM — Numerics

**Scope.** Fixed-point arithmetic, linear algebra, signal processing,
decimal arithmetic, special functions, statistics. Not random number
generation for security (`CMP.CRYPT`).

**Canon-C already provides.** Overflow-checked integer arithmetic
(`checked.h`, proved); comparators for integers and floating point, proved
total orders (`compare.h`); bit operations (`bits.h`, proved); a
non-cryptographic PCG32 generator (`util/random.h`, not proved).

**An extension must state:**
- its number representation, range and rounding mode;
- how it treats NaN and infinity, and that the treatment agrees with
  `compare.h`'s ordering of them;
- whether it is affected by finite math (`-ffinite-math-only`), which
  Canon-C's `compare.h` and `util/random.h` refuse unless
  `CANON_ALLOW_FINITE_MATH` is defined, or by a 32-bit `double`, which
  `types.h` refuses; an extension that relaxes either says so;
- its error bound, where it computes an approximation.

## CMP.HASH — Non-cryptographic hashing

**Scope.** Hash functions and checksums where an adversary is not assumed.
Hashing against an adversary is `CMP.CRYPT`.

**Canon-C already provides.** The hashmap (`data/hashmap/`, proved), which
takes the caller's hash function.

**An extension must state:**
- whether it is safe against inputs chosen to collide, and if not, that it
  must not hash untrusted keys in a hashmap;
- its output width and its byte order, so that results are the same across
  targets or are said not to be.

## CMP.CRYPT — Cryptography

**Scope.** Ciphers, MACs, signatures, key derivation, and random numbers
for security.

**Canon-C already provides.** Nothing. `util/random.h` is not for
cryptography and says so.

**An extension must state:**
- which operations run in constant time with respect to secret data, and
  how that is checked (tests cannot show it; name the method or say it is
  not checked);
- how secrets are erased, given that a plain `memset` before a free may be
  removed by the compiler;
- its source of entropy, and the tier requirement that brings
  (`T2+posix`, `device`, …).

## CMP.ENC — Encoding and serialization

**Scope.** Reading and writing text and binary formats in memory.
Moving the bytes to a file or a socket is `ENV.*`.

**Canon-C already provides.** String-to-value parsing (`util/parse.h`, not
proved); string views, splitting and joining (`util/str/`, not proved); a
bounded string builder (`data/stringbuf.h`, proved).

**An extension must state:**
- the limits it enforces on untrusted input (depth, length, count), each
  a constant the caller can set;
- that decoding never reads past the input buffer, and how that is shown
  (fuzzing is required at E2, `TESTING.md`);
- what it does with malformed input: an `Error`, never a partial result
  presented as whole.

## CMP.ZIP — Compression

**Scope.** Compressing and decompressing in memory.

**Canon-C already provides.** Nothing beyond buffers and slices.

**An extension must state:**
- the bound on output size for a given input, and that decompression
  refuses to exceed the caller's buffer (decompression bombs);
- its working memory, and that it comes from the caller.
