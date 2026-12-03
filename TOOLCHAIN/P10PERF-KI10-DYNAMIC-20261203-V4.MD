# p10perf KI10 nominal timing v4 (2026-12-03)

## Shift/rotate semantics

DEC AA-H391A-TK (June 1982), p. 2-40, defines the shift count
using effective-address bit 18 and bits 28--35. The middle nine
bits do not participate. The installed pdp10-js LSH implementation
previously used the full effective address and incorrectly cleared
a nonzero accumulator for positive EA 0400. The shared decoder
now normalizes the sign and eight low bits for all six instructions.

The original KI10 DBKAJ diagnostic image bundled in pdp10-js
provides independent evidence for the signed-count boundary:
instruction addresses 034645, 034755, and 034765 check ROT 0400,
ROT 0400000 and ROTC 0400000. The latter two have the expected
results of right rotations by 256, not zero. The test data and
expected results are at 036650, 036656, 036671, 036702 and 036703.
The published DAKAJ source has corresponding tests 637, 650, 651.

Reference: https://www.pcjs.org/software/dec/pdp10/diag/ka10/dakaj/

The dedicated `tools/test-ki10-shift-count-v1.py` test executes
92,163 actual XCT cases, using an independent BigInt data oracle.
It covers every signed nine-bit count, three middle-bit patterns,
five operand pairs, all six shift/rotate instructions, direct and
indexed address formation, and accumulator-pair wraparound. It checks
result words and zero-count flag preservation, not every overflow flag.
The earlier ASHC word-arithmetic correction was committed separately
as a prerequisite for reproducibility. Other pre-existing ADD/SUB
and floating-point worktree changes are not part of these commits.
The test passes on a clean source snapshot with both shift commits,
on the full staged runtime, and on the installed runtime.

An independent replay of the pending shared ASHC test with a signed
nine-bit oracle passes on the corrected pdp10-js core. Installed
SIMH KA10/KI10 and PCjs KA10 instead leave the operand unchanged
for ASHC -256. The DBKAJ direct evidence is specifically ROT/ROTC;
the corrected ASHC semantics follow the general documented shift
count definition. Reconcile the cross-backend discrepancy with
additional hardware evidence. The existing uncommitted shared
test still assumes magnitude modulo 256, and was not changed in
this milestone. It is not a valid new-KI10 boundary oracle.

## Timing refinement

The model retains the v3 canonical-count eligibility domain
(-35..35 for single-word and -71..71 for combined shifts),
independent of the now broader correct execution semantics.
Zero count retains the 1140 ns nominal execution time.
For other ordinary shifts use the D-7 published endpoints and
D-8/D-9 shift-loop stages: 110 ns per left shift place or per
two right shift places, with odd right counts rounded up.
The table-derived count-conditioned interval anchors the minimum
at the first step and the maximum at the largest admitted count.
The explicit flowchart path estimate uses the zero path base,
110 ns left or 220 ns right nonzero setup, 110 ns per step,
and the 220 ns second-AC store for combined operations. Retain the
envelope of both nominal estimates because the rounded D-7 table
and the D-9 stages do not exactly agree. In particular some right
or combined endpoint upper estimates exceed the published table
endpoint. This is not a calibrated physical timing bound.

For example, direct LSH 18 decimal changes from 1140..5100 ns
to 3010..3230 ns; LSH -18 changes from 1190..3170 ns to
2070..2350 ns. Index and indirect adjustments remain separate.
Noncanonical and large-count timing paths remain unpriced.

D-8 includes shift/rotate in group 2 and register-result MUL,
IMUL, DIV and IDIV in the relevant group 1 or group 2 early fetch
paths. Model their residual fetch with the existing D-8 trigger
calculation. For successful register DIV the entire fetch fits
within even the minimum execution time. Multiply and divide
execution intervals remain unchanged. No general store/branch
fetch overlap or memory contention estimate was introduced.

## Verification

All 320 registered base-family runtime cells (80 fixtures, GCC
O0/O2 and KCC noopt/opt) pass on the corrected staged CPU and
v4 timing model. All instruction and opcode counts agree with v3.

| Metric | v3 | v4 |
| --- | ---: | ---: |
| Semantic cells passed | 320 | 320 |
| Executed and priced instructions | 624894 | 624894 |
| Complete timing profiles | 320 | 320 |
| Sum of execution interval widths (ns) | 187456820 | 44720600 |
| Sum of fetch interval widths (ns) | 283101880 | 235276840 |
| Sum of combined interval widths (ns) | 470558700 | 279997440 |
| GCC conclusive improvements | 68/80 | 74/80 |
| KCC conclusive improvements | 37/80 | 41/80 |
| Inconclusive comparisons | 55 | 45 |
| Conclusive regressions | 0 | 0 |

The aggregate interval width decreases by 40.5 percent. These
figures summarize model discrimination, not physical accuracy.
Each comparison uses matching workloads within one model identity;
v3/v4 elapsed times are not compared as optimization baselines.
All four p10perf KI10 suites and the new semantic count suite pass
against the installed runtime. Five additional v4 report fixtures
check single/combined shift timing, multiply/IDIV and DIV overlap,
and corrected noncanonical execution with explicitly unpriced timing.

## Installation and reproducibility

The installed CPU alias points at `pdp10-js-v1.h_mk7kky`, retaining
the previous snapshot `pdp10-js-v2.KahpH92f`. The installed snapshot
contains the existing uncommitted ADD/SUB and floating-point changes
already present in that previous snapshot; provenance is recorded in
`P10PERF-SHIFT-DECODER-v1.txt`. Source commits are 2c086fe (ASHC
prerequisite) and 6bc3226 (shift decode). The timing-model source
commit is 3bef0c3. The installed shared runner retains its earlier
uncommitted CTY/timer work. Only KI10 selection changed in this task.
Both KI10 and KA10 model identities include the shared runner,
so regenerate comparison baselines when using this installation.

Model identity:

    3d796121e33fc28c95e9acaeea3b6271afffa2beb0482ff2b1951a35d9ab2481

Installed SHA256:

    pdp10.js                 341801f06e298d73f8c0ea9ac9522c7f9c687524740629fba141f04e3924345c
    p10perf-ki10-v4.cjs        8649ade42ad1b816375bb6d38ca9759685c21e48b3299fb029eceac224a50982
    p10run-js-v1              54b4559247568e1b8d53af92e86ccd31f703c6102b65a419250142fac8807ea4

Evidence directories under HOME/tmp:

    ki10-shift-decode-v1.dZaUR4Gd       staged CPU and clean-source check
    ki10-ashc-oracle-v1.96RClYVz        independent shared-oracle replay
    p10run-backend-regression-v1.qoe810tn cross-backend discrepancy reports
    p10perf-ki10-final-v3.CkNXpKyj     v3 baseline
    p10perf-ki10-timing-v4.3enoODk9    v4 compiler sweep and installed tests
    p10perf-ki10-install-v4.ZMYVGm32   previous runner backup

## Remaining work

Residual fetch width (235.28 ms summed over the test cells) is
now the main source of uncertainty. Byte LDB/DPB ranges account
for another 26.90 ms of execution width, ahead of multiply.
Prioritize fetch overlap on store, control and stack paths and
position-dependent byte timing, using D-5--D-9 rather than arbitrary
midpoints. Continue CPU timing milestones before adding stack
profiling. The 45 inconclusive comparisons remain explicit.
