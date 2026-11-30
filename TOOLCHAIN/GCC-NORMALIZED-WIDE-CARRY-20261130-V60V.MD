# GCC v60v: normalized 71-bit arithmetic carry and constant negation

Compiler `84c7568a`, testkit `df92246f`, parent v60u.

The native 71-bit integer representation uses a full 36-bit high
word and a 35-bit low payload. The remaining low-word sign position
copies the high-word sign. The PDP-6/KA10/KI10 emulation previously
propagated CRY0, the carry out of all 36 physical low-word bits.
CRY1 instead represents carry into the sign position, independent of
its redundant input value. SUB sets CRY1 for no borrow across the
35-bit boundary. This matches the ADD/SUB and DADD/DSUB equations in
sims/PDP10/kx10_cpu.c and the independent execution oracle.

Use JFCL 2 to test CRY1 after the existing flag clear and low-limb
operation. Preserve the v59n early-clobber and overlap constraints.
After high-limb arithmetic, TLZ/TLNE/TLO reconstruct the low sign.
Three extra instructions per emulated sequence; no extra target AC,
stack word, helper, heap or writable static memory. Native DADD/DSUB
and raw72 arithmetic patterns are unchanged. Arithmetic-trap-enabled
execution and exact processor-flag equivalence are not validated.

The first carry-only candidate repaired all 16 original shifted
accumulator cells, but passed only 14/44 new raw-word tests. The
remaining 30 optimized cells failed subtraction of 2^70 as an
unsigned constant. RTL encodes the physical pair before arithmetic;
generic 72-bit NEG wrongly propagated the redundant sign position.
The normalized DImode constant-negation hook in simplify-rtx.c calls
pdp10_negate_wide_constant to negate high36:low35 modulo 2^71 and
restore the sign. This is a host compiler operation, not a runtime
helper. Other generic wide RTL folding operations were not audited
exhaustively by this change.

Independent generated gcc-wide-carry-v60v.c has 257 binary operand
pairs (edge cross-product and deterministic random pairs) and 150
constant cases. The Python generator calculates both expected
physical words using unbounded integers. It checks separate results,
live operand copies, in-place add/sub, and constant additions and
subtractions including wrap and the minimum bit pattern. All 44
candidate cells pass; v60u passed only the four native KS10 cells.
Original shifted-accumulator regression 4/16 -> 16/16.

Guard replay: 1992 exact cells, 1852 PASS / 140 run_fail before;
1932 PASS / 60 run_fail after. Exactly 80 transitions run_fail to
PASS: 40 each in original upstream 950704-1.c and 961122-1.c.
All match the historical failure keys. Together with the twelve
shifted-accumulator cells, 92 historical failures are repaired.
No new regression. The historical signed-overflow fixture exercises
wrap behavior, not a guarantee of ISO C signed overflow semantics.
The independent oracle uses unsigned arithmetic. No original fixture
or acceptance limits changed.

Next group: all 15 historical complex-2.c failures reproduced.
Diagnostic copies show correct raw result AC1:AC4 on PDP-6 O0
(576400000000,400000000000,202600000000,0), but the caller copies
AC3:AC4 to AC4:AC5 in forward order. KI10/KS10 O2 diagnostic
fails the first operand check; generated DFSB inputs overlap AC4
with the reload of a DF constant into AC3:AC4. These are preliminary
findings; do not claim a fix yet.

Evidence $HOME/tmp/gcc-smallest-first-v60g.0NFRhx4h:
wide-add-rtl-v60v, replay-12-before-v60v, wide-carry-stage-v60v,
wide-carry-oracle-{before,stage}-v60v, wide-carry-stage2-v60v,
wide-carry-guards-{before,stage}-v60v, wide-carry-installed-v60v,
replay-15-before-v60w, complex-probe-v60w.
Compiler-only install-v60v/local.tar.gz SHA256:
74daa237575da288ecddc064c2aedd2747515d2fceddd911d4ebae85e272c8ee.
Installed cc1 SHA256:
7ec9fcd290a8c587cd908db7ba63c5826b48abba6339267ee1d7e48556979a82.
Unchanged libgcc.a SHA256:
146472ccdf554efbce5df07aad61cc5f9c6d76c4c51eeaf8197b3020afcf3a77.
No DAIMOS changes, full-matrix sweep, or new extended execution claim.
