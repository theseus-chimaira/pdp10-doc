# GCC PDP-6 execution-price adapter v7

Date: 2026-12-03. GCC commit 648e7594; testkit commits
e6c5eb8d and 6f13e689.

## Cost integration

The Type 166 speed-only adapter now includes pdp6-prices-v7.h
and pdp6-cost-model-v7.h. The existing hook entry point and
target-selection policy are retained. The model runs in the
host compiler; it adds no guest-side code or timing tables.
The compiler build does not depend on testkit or an emulator.

For a known unsigned 18-bit Y or immediate operand, the
maximum carry length with an unknown 36-bit input is zero
if Y is zero, otherwise 36 minus the number of trailing zero
bits in Y. The extra ticks are max(0,20*length-15).
Register-only indexing has Y=0, so its address stage is 645
ticks. Symbolic displacements retain the full carry allowance.
ADDI/SUBI use the operand-specific bound instead of the full
705-tick allowance for every immediate. The ordinary compare
and negation estimates also use the verified word model.

The word-memory estimator retains the core-bank availability
at FT0. Initial instruction fetch makes the bank ready at
4950; FT0 starts at 3150 plus the index interval. A single
AC-held indirect word adds 580 ticks; a core-held indirect
word is a separate read occupying the bank for 4700 ticks.
MOVE, ordinary binary E reads, and MOVEM issue the final
request at FT0+0, +480, and +781 respectively. The extra price
is the difference between the resulting core acceptance time
and the direct core acceptance time. This accounts for hidden
EA latency rather than adding the full index cost to every
memory instruction. Division expanders that first load the
divisor use the MOVE path. Word memory arithmetic and register
result SF use the binary path. The address assumptions remain
ordinary aligned local words, nonaliasing, plain one-level
indirect pointers; not arbitrary runtime instruction words.
The byte pointer fetch retains a separate additive outer EA
estimate rather than borrowing a word access schedule.

The wide division expansion now uses upper estimates for the
direct ordinary stack operations in libgcc1.s. The model
allows 37 paired-increment carry wave iterations including
the outgoing carry, and both core/fast stack residence. It
does not price arbitrary stack aliasing, wrap or indirect calls.

| Component | v6 | v7 |
| --- | ---: | ---: |
| PUSHJ | 10870 | 6670 |
| POPJ | 14440 | 10240 |
| PUSH AC | 11250 | 7050 |
| POP AC | 14860 | 10660 |
| FADR AC | 10012 | 12947 |
| FADR core | 13652 | 16587 |
| FSBR AC | 10651 | 13816 |
| FSBR core | 14291 | 17456 |

The floating estimates use the maxima of the expanded,
formula-validated finite domain. They are not certified bounds
for all floating inputs. No floating semantics or target ABI
changes are made. The existing nine-bit byte estimates agree
exactly with the complete fixed-address P/S model envelopes;
v7 generates them from that model with unchanged numeric values.

## Validation

The generated header check and ownership audit pass (686
scripts, zero issues). The standalone C cost model validates
all 262144 possible 18-bit Y values against carry-chain witnesses,
1048576 additional deterministic carry checks, and 12159
memory schedule cases against the independently validated
Python memory reference. The tests are registered manual in
SPECIAL_TESTS.tsv; no new guest instruction samples are claimed.

Private baseline and candidate builds use identical preexisting
native subtraction/signed-division correctness changes, which
are excluded from the GCC pricing commit. The previous v6
private build was reused after verifying matching source files
and baseline binary. This is not a clean-only build. No
installed tool or production emulator was changed.

Both compilers pass 740/740 semantic cells and a second 740/740
profiled sweep, all on AAP. The paired semantic oracle digests,
runtime archive digests, assembly, opcode counts and timing
model identities match. The focused cross-CPU O2/Os compile
comparison passes all 12 pairs (base, PDP-6, KA10, KI10, KS10,
KL10). Debugger breakpoints on the focused PDP-6 O2 probe
observe 18 word-memory helper calls, 68 carry helper calls,
16 SF helper calls, seven wide division helper calls and 14
byte helper calls. This establishes that the new components
are reached, not that every possible pattern consumes them.

| Metric | Baseline v6 | Candidate v7 |
| --- | ---: | ---: |
| Semantic cells | 740 | 740 |
| Summed resident words | 825311 | 825311 |
| Logical ticks | 27648258327 | 27648258327 |
| Summed object words | 391483 | 391483 |
| Instruction intervals | 3950958 | 3950958 |

No additional optimization gain or regression is demonstrated.
The observed timing audit has 740 complete cells, 126 opcodes,
zero unpriced intervals. The cumulative direct measurement
dataset remains 643935; instruction intervals in workloads
are not counted as new direct calibration samples.

During comparison, two existing archive-auditor defects were
fixed separately in testkit commit 6f13e689. The checkpoint's
report field can be a guest report rather than the command log;
the auditor now reads the authoritative cell.log. The p10run
batch protocol returns expectations first, then diagnostic
examine records. The auditor validates the entire ordered
record set but hashes only expected values. Tests check mixed
option ordering, different diagnostic values, missing records,
duplicate indices, malformed records and both checkpoint report
forms. The corrected auditor accepts all 740 profiled pairs.

Evidence: HOME/tmp/gcc-pdp6-price-v7.uNcjQpIb.
Baseline cc1 SHA256:
fe8704cb4549081d24d87405d15bc3e3bfb5f17d883a543a8c52da86e03d1427
Candidate cc1 SHA256:
96f279568ec00189cff228c2b3b2ab42cf194f1548cea42388d1c45142fb6ef5

## Remaining

The strict deployment gate has not been closed. The new scalar
estimates are not full instruction-pattern costs. Still required:
actual pattern-aware both-result and store costs, remaining
nonregister multiword/byte/extract forms and BLT length pricing,
source/assembler and linked-runtime reachability, exceptional
reachable cases, clean-only builds and full deployment testing.
Do not treat identical assembly as an optimization improvement.
Continue PDP-6 before KA10; KCC and AAP remain unchanged.
