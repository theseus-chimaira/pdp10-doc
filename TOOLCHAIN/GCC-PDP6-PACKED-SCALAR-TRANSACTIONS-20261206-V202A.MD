# PDP-6 GCC dynamic packed scalar transactions (v202a)

## Defect and repair

The dynamic physical scalar store in expr.c always loaded the first
word for a preserving read-modify-write, even for a full 36-bit
field at residual zero. A volatile whole-word assignment therefore
issued an unnecessary read request. The aligned path now branches
before the preserving operations and emits a plain word store.
Nonzero residual full-word stores always cross; narrower fields
retain their existing preserving path. No new runtime or ABI change.

## Transaction evidence

The testkit fixture gcc-pdp6-packed-transactions-v202.c exercises
dynamic scalar and DI accesses through word-addressed enclosing
volatile unions with 63-bit and 99-bit record strides. Four
indices yield all four nine-bit residuals. An independent bit
insertion oracle checks the written value and all guard words.

The isolated testkit AAP observer logs core request pulses at
mc_rq_1 using the relocated word address and read/write signals.
It does not modify the CPU or memory state. Marker writes delimit
one source access at a time. The first observer attempt incorrectly
required a write-only marker request; SETZM can request a combined
read/write cycle. The final observer accepts writing marker cycles
but requires the exact target-word sequence within each interval.

- 16 configurations, native71/raw72, base/PDP-6, O0/O1/O2/Os.
- 256 marked intervals matched the exact request sequence.
- Aligned scalar: one write, no preceding read. Crossing scalar:
  two boundary reads and two writes.
- Aligned DI: two writes, no reads; crossing DI: read/write
  at each boundary, one middle write without a middle read.
  Loads read only the required physical words in order.
- v201a negative control passes the ordinary value oracle on
  both models but fails the new transaction contract (extra read).
- 16 candidate observer runs and one old observer run.
  This is modeled request-pulse evidence, not physical hardware
  timing or a proof for every volatile form.

## Regression and cost

716 natural configurations: 548 identical retained assemblies,
152 changed assemblies and 16 new configurations. 336 fresh
AAP/SIMH guest passes; 1096 earlier guest results retained.
All 24 prior split/symbol injection configurations recompiled
identically; 48 additional guest results retained.
20 runtime archives / 263 members source-rebuilt identically.
Of 72 G3 objects, 60 identical and 12 changed (continuous packed
pointer fixture); every changed object decoded against G3 ABI,
import/export and relocation domain, independently replayed and
executed on both models (24 passes). All six generated tables
unchanged.

Focused native71/PDP-6 O2 transaction fixture, v201a -> v202a:
TEXT 395 -> 398 words, DATA 3 -> 3, BSS 538 -> 538;
AAP executed instructions 12764 -> 12760. The three-word code
increase is accepted for correct volatile access; no general
RAM improvement, calibrated timing or whole-system speed claim.

## Boundary

Candidate: HOME/tmp/gcc-packed-scalar-v202.KLHQL5us/prefix-v202a.
Manifest: pdp10-testkit/manifests/PDP6-GCC-PACKED-SCALAR-FINAL-20261206-V202A.json.
SHA256: 804aaa1838997321530a790d43a262f7e1d36d1fd4a64d2ec0efaa09fdb9ace3.

Remaining mixed-stride SCmode and other pair layouts, additional
volatile access families, natural late split/derived reachability,
exact cost joining and G2/G5-G7 remain open. No production install,
commit or full cross-CPU sweep. DAS size deferred.
source_complete=false, deployment_ready=false.
