# GCC PDP-6 execution-price adapter v14: wide negation and constants

GCC correctness commit 7c8bbd6e; pricing commit d8cc7ea6;
testkit commit bd6db24c. Follows v13.

## Doubleword load correctness

The new wide-negation fixture initially failed at O1 and Os on both
native PDP-6 and portable base. The failure occurred with both the
v13 baseline and the pricing-only v14 compiler. It was not caused
by the new prices. The RTL/reload dumps show a tied DI reload into
AC1/AC2 from memory at 2(AC1). The old split expansion emitted
MOVE 1,2(1) followed by MOVE 2,3(1), destroying the index before
the second read. The correction tests the address dependency while
the operation still represents a single doubleword load. If the
high destination AC is needed by the address, it loads the low word
first and then the high word. The same predicate is used in the
unsplit DI and DF output paths without changing DMOVE targets.
It does not reorder unrelated scalar instructions, introduce an
extra scratch register, or increase the instruction count. The
repaired O1/Os output is MOVE 2,3(1); MOVE 1,2(1).

## Prices

Normalized 71-bit negation is now costed before the generic binary
RTL operand check. Its untied register sequence includes SETCM,
MOVE, two TLZ, SKIPN, ADDI, MOVN, TLNE and TLO. The conservative
sequence estimate is 45119 ticks; a tied destination can be shorter.
Ordinary memory sources include the two word-fetch/address costs.
Small negative constant materialization includes two MOVEI and the
normalized negation estimate (53061 ticks), rather than using a
generic literal-load estimate. Final output can select the shorter
negative constant sequence. Zero pair materialization uses the
model-derived SETZB price of 5096 ticks. Small positive and negative
ADD constants include the conditional carry/borrow path. The native
166 negative immediate sequence uses SUBI; the portable base has a
different carry identity. Runtime division/remainder estimates now
use the pair materialization estimate for constant arguments.
The estimates remain conservative and do not predict reload copies,
dead-limb elimination or every constant-folding decision.

## Validation

The registered gcc-pdp6-wide-neg-v14.c fixture tests register,
memory, indexed and static negation, unsigned wraparound, small
negative arithmetic constants, signed division/remainder, low-limb
carry and neighboring-word preservation. The original 812-cell
selection was extended by eight cells. Baseline and pricing-only
candidate each passed 816/820; the final compiler passes 820/820.
All four recovered cells are from the new fixture: native PDP-6
and portable base, O1 and Os. On the 816 cells that pass in both
baseline and final candidate, every assembly output and measured
metric is identical. Failed executions are excluded from the
performance comparison, not interpreted as faster runs.

| Metric (816 paired successful cells) | Baseline v13 | Final v14 |
| --- | ---: | ---: |
| Resident words | 891707 | 891707 |
| Object words | 415519 | 415519 |
| Logical ticks | 27985005288 | 27985005288 |
| Instruction intervals | 3998847 | 3998847 |

The pricing-only focused cross-profile O2/Os assembly comparison
was identical in all twelve pairs. Debugger observations record 47
natural register NEG cost calls, 18 constant-pair materialization
calls, and 32 constant PLUS cost calls. The memory NEG estimator
was not observed naturally in that focused debugger run. Generated
SETZB price verification and script ownership pass (693 scripts,
zero issues). The final dynamic timing audit records 820 complete
cells, 4001075 intervals, 140 opcodes and zero unpriced intervals.
No additional direct calibration samples or measured optimization
gains are claimed. The DF output correction shares the dependency
predicate; a dedicated DF overlap fixture remains desirable.

Evidence: HOME/tmp/gcc-pdp6-neg-v14.Fpl3puye.
Baseline cc1 SHA256:
9854ac85e6ac75ed7b10337c243166ab8bb060ba48d9878cbe7acb73ee8585d8
Final candidate cc1 SHA256:
bf466cbaa501b0a7c12a9bfcb0a378592a938255bb6b44f625c9fd1f98fc4a66

Both private builds share the preexisting native arithmetic fixes,
excluded from the two new commits. The installed compiler and
emulators remain unchanged. Remaining domains include arbitrary
byte-pointer/address corrections, general BLT callers, exceptional
instruction paths, natural consumption of remaining estimates and
source/assembler/runtime reachability. Clean-only validation and
deployment remain open. Continue PDP-6 before KA10.
