# GCC PDP-6 execution-price adapter v15: byte correction sequences

GCC commit 01ce031e; testkit commit c98a075b. Follows v14.

## Shared selector decisions

Three existing output decisions are factored into shared helpers:
pdp10_qi_load_fixup_v15 selects the unsigned register-addressed
MOVE/IBP/LDB path; pdp10_qi_store_fixup_v15 computes the fallback
register DPB in-word correction; pdp10_qi_preinc_store_fixup_v15
selects IDPB or an explicit sequence of IBPs followed by DPB.
The original metadata rules and output precedence are retained.
The fallback store helper no longer computes unused word offsets.

The speed cost adapter admits the unsigned register load correction,
metadata-bearing PRE_INC stores, and register stores with an array
COMPONENT_REF and a known logical offset. The latter bypass the
history-dependent literal selection. Other history-dependent store
forms remain on the existing fallback. The existing scalar component
reconstruction and native signed extension estimates retain priority.
No new guest lowering is introduced. Size mode and other CPU profiles
do not use these estimates, although their output uses the same helpers.

The generated v15 header replays the existing 266400 byte samples
and derives the maximum AC-pointer IBP cost (5311 ticks) and
full-width finite-domain LDB/DPB/IDPB envelopes (15863, 15958,
17488 ticks respectively). A MOVE/IBP sequence is priced with its
actual correction count and the maximum per-IBP price. The maxima
over widths 1..36 happen to agree with the prior nine-bit maxima.
These are conservative estimates within the measured address classes,
not certified bounds for arbitrary indirect chains or invalid P/S.

## Validation

The previous 820-cell selection was extended by four existing packed
aggregate and array tests (28 cells). Both private compilers pass
848/848 profiled AAP semantic cells. All pairs have matching oracle,
runtime archive and timing model identities and identical assembly.

| Metric | Baseline v14 | Candidate v15 |
| --- | ---: | ---: |
| Semantic passes | 848 | 848 |
| Resident words | 917777 | 917777 |
| Object words | 424141 | 424141 |
| Logical ticks | 28128852811 | 28128852811 |
| Instruction intervals | 4016178 | 4016178 |

The timing audit observes 142 numeric opcodes and zero unpriced
intervals. Generated header verification passes. Script ownership:
694 scripts, zero issues. No new direct calibration samples, measured
optimization gains or regressions are claimed.

Focused O2 debugger observations on existing packed QI array and
argument-copy fixtures record 772 natural load-selector calls from
the cost helper, all returning the no-correction result. Final output
calls include 15 no-correction unsigned loads, four zero-offset
fallback stores and two ordinary IDPB decisions. These observations
verify shared helper use, not natural consumption of a positive
correction price. A positive correction sequence and its selection
still need targeted validation. The supplemental packed-record
debugger sweep did not reach these helpers. The registered semantic
fixture passes in every selected cell. This is not a complete
source-reachability audit.

Evidence: HOME/tmp/gcc-pdp6-byte-fixup-v15.4VUvRajD.
Baseline cc1 SHA256:
bf466cbaa501b0a7c12a9bfcb0a378592a938255bb6b44f625c9fd1f98fc4a66
Candidate cc1 SHA256:
4a000128fd4142f6f25a3383b71a4920fe2fd2341d6925b75a68d3c817a66e12

Both private builds share the preexisting native arithmetic fixes,
excluded from the v15 commit. Installed compiler and emulators are
unchanged. Remaining work includes the post-reload history-dependent
byte paths, targeted positive correction and natural cost consumption
tests, general BLT callers, exceptional instruction paths, complete
compiler/assembler/runtime reachability, clean-only validation and
deployment. Strict deployment gate remains open.
