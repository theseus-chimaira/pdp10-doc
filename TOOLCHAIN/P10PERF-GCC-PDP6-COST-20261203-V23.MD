# GCC PDP-6 execution-price adapter v23: variable shifts and rotations

GCC correctness e2690fa6; pricing b4d20c0d; testkit 5c7be3d4.
Follows v22. Existing native arithmetic worktree changes are not
included in these commits.

## Correctness

The original 71-bit logical-right-shift variable-count sequence
packed the two words, shifted them, and unpacked the low word. At
count zero this cleared the copied sign in the low word of a negative
bit pattern. The new sequence restores it using TLNE/TLO, including
the indexed-displacement alternative. Positive logical right counts
have a clear result sign, so the extra TLO is skipped. Constant
positive-count sequences remain unchanged. The length attribute
accounts for the two added instruction words.

Packing the low AC before reading a shift count in that same AC
also produced an incorrect result. For example, a union exposing the
low word of a 71-bit value allowed LSH 2,1; LSHC 1,0(2) for a shift
by the original low word. Earlyclobber constraints prevent that
overlap in the variable paired packing patterns and narrow shifts
that write their destination before reading their count. Additional
copies can be necessary during allocation.

The right-count patterns accepted a memory operand as an indirect
address word even when it held a negative integer, whose I/X fields
can be set. A source expression x >> -*p with a negative integer at
p naturally produced LSH 1,@(2), or the corresponding ASH/LSHC/ASHC.
The right-count constraints now require a nonzero index AC or a
constant. This also applies to the right-rotate patterns. Ordinary
nonnegative left counts retain their indirect alternatives.

Indexed rotation displacement canonicalization was incorrect:
reducing the displacement modulo 36 or 72 is not equivalent to
reducing the complete effective count, which wraps in the hardware
count field. A source rotation by n+512 emitted ROT 1,010(2), even
when n+512 was a valid count. Indexed ROT/ROTC output now preserves
the original displacement. Standalone constant rotation retains
short-direction canonicalization.

## Timing integration

derive-gcc-pdp6-prices-v23.py checks all 24576 existing shift-full
measurements, including six opcodes, every signed effective count
-256..255, two word/pair patterns and four address forms. The
ordinary model is 4650 (word) or 5550 (pair) plus 75*abs(count),
plus effective-address timing. Direct unknown-count maxima are
23850 and 24750 ticks. A register index adds 645, indexed constant
offset uses the existing carry bound, and ordinary direct/indexed
core-indirect count fetch adds 4700 within the single-bank fixture.
The expression estimator accounts for generic right-count negation,
memory materialization, pair copies and packing/sign restoration.
Already-negated right-count RTL does not pay for another negation.
These are conservative scalar estimates, not an allocation or
whole-sequence latency proof. The full hardware count domain avoids
assuming a particular source-language count distribution.

The new estimator is used for ordinary nonconstant SI/DI shifts
and rotations, excluding 71-bit pair rotates and 72-bit arithmetic
right shift expansion. Existing constant prices and size-mode
heuristics remain unchanged. Explicit UNSPEC hardware shift forms,
volatile or unsupported count addresses, narrow RTL and special
count constructions remain outside this extension. Natural debugger
calls confirmed register and indexed-count expressions, encoded
negative-count forms, and both word and pair operations. The focused
debugger run did not independently demonstrate natural consumption
of every supported memory-count estimate.

## Validation

gcc-pdp6-shift-v23.c uses host-integer reference words for all 71
defined wide counts across three bit patterns, and all 36 defined
word counts across three patterns. The patterns include mixed bits,
negative sign and all-ones; this is not exhaustive over operand
values. It checks logical left/right, arithmetic right, memory
counts, displaced counts including unsigned wrap to zero, negative
count memory, count/value alias, and defined scalar rotations,
including the displacement-512 case. Both physical words of the
71-bit result are checked. All eight original focused cells failed
on the zero-count representation defect. The expanded fixture
passes all eight corrected-only and pricing-enabled cells. The
final candidate additionally passes six focused SIMH executions:
PDP-6, KA10, KI10 at O2 and Os, in 71-bit mode.

The corrected-only and pricing-enabled compilers each pass all
888 selected AAP semantic cells. All 888 have identical assembly,
resident and object words, ticks, and instruction intervals in
the pricing-only comparison. The same optimized D-format libgcc
archive, oracle, timing model and schema are used throughout.

| Metric | Corrected only | Corrected and priced |
| --- | ---: | ---: |
| Resident words | 965035 | 965035 |
| Object words | 454963 | 454963 |
| Logical ticks | 29845642732 | 29845642732 |
| Instruction intervals | 4189624 | 4189624 |

The mandatory correctness changes do have a measured cost relative
to the previous compiler, over the previous 880 passing cells:

| Metric | Previous | Corrected |
| --- | ---: | ---: |
| Resident words | 936246 | 936318 |
| Object words | 430374 | 430446 |
| Logical ticks | 24700229595 | 24737695954 |
| Instruction intervals | 3505996 | 3513982 |

Three cells improve, seventeen grow and slow down, and 860 are
unchanged. The net increase is 72 resident words summed across
independent cells and 37466359 ticks. The sign restoration and
correct constraints are required even when an existing test only
exercises nonzero counts. No measured improvement from pricing is
claimed. Further elimination of the sign restoration would require
proof of a nonzero logical-right count, not removal of correctness.

Final coverage: 888 complete cells, 4189624 intervals, 148 opcodes,
zero unpriced intervals. Header generator passes; script ownership
702 scripts, zero issues.

Evidence: HOME/tmp/gcc-pdp6-shift-v23.OHZBF9hI.
Previous cc1 SHA256:
b0a194e16394a17d262bfbf0c165699ad37a1ca5739ac1b89070b11115fea0e8
Corrected-only cc1 SHA256:
72646df86551497ff8c3495dac162ce6de11e9025ed94eec3f46c40a56a735f0
Pricing-enabled cc1 SHA256:
8d782340f15d14601f41a2e9ae1b2c1475ca37c15af5e8deb750ef99bc684847
Shared libgcc SHA256:
afeb6d6357e2065027fe1ca3e975f3f62fa657d31551ad524c72b57f516679c9

Explanatory comments in the MD shift section were added after the
validated build, without changing its executable templates. Further
72-bit ABI execution tests, complete exceptional/UNSPEC pricing,
source/assembler/runtime reachability, and clean-source validation
are still required. No installation or push; DAIMOS source unchanged.
Deployment remains NOT READY.
