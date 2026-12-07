# KCC TLZ target halfword emission

2026-12-06. KCC e10e46fb plus ccout.c correction. Hosted
realcode P_AND optimization converts AND x,,777777 into
TLZ with the complement of the left half. The old code
complements a host INT (64 bits on this host), then shifts
right 18, retaining bits above the 18-bit target operand.
For unsigned long x & 0777777777777UL it emits
TLZ 1,01777777777000000 instead of TLZ 1,0.

Mask the extracted complement with 0777777L. This is target
width normalization, not a DAS source workaround. Do not
drop TLZ 0 at output time because instruction positioning
and skips may matter. The old DAS accepts/truncates the
oversized operand; no incorrect machine word was established.
The fix ensures legal target operands independent of host
integer width. Other transformations are outside this patch.

Testkit tools/test-kcc-left-mask-20261206-v1.py generates
39 left-half masks with all right-half bits set, verifies each
actual TLZ operand against the independent 18-bit complement,
and calls each function with six independent input patterns.
39 immediate checks and 234 actual PDP-6 SIMH results pass.
Original installed compiler fails the immediate negative
control. First test harness link failed because __test_exit
was not defined; fixed harness declares it, reran from fresh
directory. No AAP. V19 DAS rebuilt with corrected compiler,
both DXR and DOVL02 byte-identical to qualified original.
Adopted source; no broad compiler suite, self-host qualification,
commit or shared install. No new runtime requirement.

Evidence: /home/theseus/tmp/das-key-share-20261206-v1.Mw15N8
kcc-left-mask-v1.patch, kcc-mask-v1.c/.s,
kcc-mask-fixed-v1.s, kcc-build-v1, kcc-mask-tests-v1.log,
kcc-mask-tests-v2.log, kcc-mask-negative-v1.log,
build-fixed-kcc-v1, final-native-v19.
