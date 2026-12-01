# GCC target-width preprocessing integers

Date: 2026-12-01. Compiler 85f08b37; testkit 0ce8dbe0.

## Defect and implementation

The GCC 3.2 cpplib expression evaluator formerly stored each operand
in one HOST_WIDEST_INT. The current cross-compiler host has 64-bit
integers, but PDP-10 intmax/uintmax arithmetic requires 71 bits in
native mode or 72 bits in explicit raw mode. Valid limits macros
and large literals consequently overflowed or lost their upper bits
before the C front end saw them.

The evaluator now represents values modulo the selected precision
in two unsigned host words. Carry, borrow, signed comparison,
two-word multiplication and division, shifts and sign extension
use explicit unsigned operations. Signed overflow is checked without
executing overflowing signed host arithmetic. The normal small-value
paths retain host arithmetic where it suffices; no host 128-bit
extension or target runtime helper is required.

Literal conversion checks the exact target range, including
decimal, hexadecimal and octal forms. Logical negation produces
a signed value. Short-circuit and conditional expressions retain
the signedness of unevaluated operands without evaluating division
by zero or issuing arithmetic overflow diagnostics for skipped
operations. Existing lexical and dialect diagnostics are retained.

The C front end sets cpplib precision after resolving the target
integer mode. The driver also forwards the raw-72-bit option to
preprocessing-only invocations; previously that path passed the
mode macro but not the actual option. The selected precision is
not inferred from a potentially user-redefined macro.

## Verification

- Original c99-float-limits-v1.c: 44 compile_fail -> 44 pass.
- New gcc-cpp-wide-limits-v1.c: 44 compile_fail -> 44 pass.
  All 88 targeted cells pass staged and installed; emitted assembly
  artifacts are identical between those builds.
- Independent registered Python oracle: 66436 exact truth values
  and 56 diagnostic probes pass staged and installed. Includes
  both integer modes, explicit mode switches, both drivers,
  literal bases, host-word crossings, signed and unsigned arithmetic,
  multiplication, quotient/remainder, shifts, comparisons,
  short-circuit evaluation, nested expressions and character
  constants. Plain char defaults to unsigned; explicit signed-char
  probes verify the alternative.
- Two integrated/separate preprocessing assembly parity pairs pass
  in 71-bit and 72-bit modes. Baseline oracle fails.
- All 528 adjacent guards pass both before and after, with
  byte-identical assembly and unchanged measured linked image/BSS
  sizes. Previous pragma round-trip checker passes.
- Test inventory and script ownership audits pass. No full sweep.

No target runtime or ABI change. Raw-72-bit guest execution,
compiler-host memory consumption, execution speed, and complete
C99 conformance are not established by this replay.

Installed cc1 SHA256:
0101a6a6680120686125dade39dc457d291d0bdc3e31a39509f878b531e23cf9.

Installed gcc driver SHA256:
1235e903b4b9e4b520c98d8ed41c9433ebccac5bc0e0953d1ee89e36da2b944b.

Installed cpp driver SHA256:
389755c75952f4329d942b7ab9035d5329565c3f9da7904e0a824b6dc751ebcd.

All three installed binaries match the accepted staged binaries.

Original 679-outcome failure baseline: 547 recovered, 132 queued
(44 each _Bool bitfield constraints, stdint.h and UCN identifiers).
The 44 additional regression recoveries are outside that baseline.

Evidence: pdp10-testkit/manifests/PDP10-GCC-CPP-INTEGER-20261201-v1.tsv.
Raw evidence and pre-installation backup:
$HOME/tmp/gcc-cpp-integer-v1.FocFjU.
