# PDP-6 signed division and the minimum integer (2026-12-02)

## Primary hardware evidence

DEC F-67 (166), PDP-6 Arithmetic Processor 166 Instruction Manual,
Vol. 2 (September 1965):

- Figure 4-12, printed p. 23 (PDF page 30), FD-D-166-0-DSF,
  Divide Subroutine flow chart.
- Figure 6-25, printed p. 103 (PDF page 110), BS-D-166-0-DS-1,
  Divide Subroutine 1 logic drawing.

Both drawings were rendered and inspected. In the IDIV path DST0
negates a negative AR and sets DSF7/DSF1; DST0A proceeds to DST1,
DST2 clears AR, then DST10B shifts MQ left, discarding its old bit
0. There is no separate magnitude-overflow branch in this setup.
Negating the sign-bit-only 36-bit value 400000000000 octal leaves
that bit pattern unchanged. The setup therefore discards its only
significant bit. This explains the minimum-dividend behavior in
AAP's pulse implementation. The independent newemu implementation
also follows this sequence.

The earlier F-65 PDP-6 Handbook (August 1964), printed p. 30
(PDF page 28), gives the programmer-level DIV/IDIV description
without mentioning the minimum-dividend defect. Its IDIV overflow
description mentions only zero divisors. Do not equate this abstract
description with exhaustive edge behavior of the actual logic.
The historical processor comparison table independently lists
IDIV overflow as a Type 166 peculiarity.

References:
https://bitsavers.trailing-edge.com/pdf/dec/pdp6/F-67_166instrManVol2_Sep65.pdf
https://bitsavers.trailing-edge.com/pdf/dec/pdp6/F-65_PDP-6_Handbook_Aug64.pdf
https://pdp10.nocrew.org/tab.html

Local source PDFs and rendered drawings:
HOME/tmp/pdp6-divide-doc-v1.WleYZZ9o.
Poppler and Tesseract English OCR were installed on the Alpine
development host to inspect these scanned documents.

## Raw instruction verification and scope

AAP raw IDIV returns a zero quotient and remainder for MIN / 2
and MIN / -2. SIMH PDP-6 instead produces the mathematical
quotients for these cases; MIN / +1 leaves its old second
accumulator unchanged in the raw probe. The widened signed DIV
sequence correctly handles MIN / 2, MIN / -2, MIN / 3, and
MIN / MIN on both models. It must not be used for MIN / +1,
because the high dividend magnitude is already one.

The existing AAP special case for MIN / -1 (commit 97a15ac)
was not changed. Its exact physical hardware flag behavior is
not established by this investigation. No real Type 166 hardware
was tested. Raw IDIV modeling differences between SIMH and AAP
are not silently reconciled by changing guest expectations.

Raw probe evidence:
HOME/tmp/p10run-backend-regression-v1.qwblxb8t
HOME/tmp/p10run-backend-regression-v1.99vmhhu8
The permanent pdp6_divide_words regression checks widened DIV on
both models and the documented AAP setup behavior separately:
HOME/tmp/p10run-backend-regression-v1.3ku4f71v.

## GCC correction

KCC already provides a separate portable/native PDP-6 signed IDIV
edge expansion. GCC had been emitting direct IDIV for all signed
36-bit divisions and remainders, including defined C operations
that fail on the original Type 166 setup.

The new pdp10_sdivmodsi4_166 machine pattern is selected for
TARGET_166 (native PDP-6 and portable base), with earlyclobber
on the existing two-accumulator result. It forms the complete
signed dividend with MOVE and ASH -43 (octal 35), then DIV.
For divisor +1 it returns the original dividend and zero
remainder without invoking DIV. Nonconstant divisors are held
in a register and read once; immediate/literal divisors other
than one use three instructions. A variable divisor uses six
instructions. Direct IDIV and IDIVM patterns are disabled for
TARGET_166 so reload/combine cannot reintroduce the defect.
Later native targets retain their IDIV lowering. Undefined C
division by zero and MIN / -1 are not assigned new semantics.

This is target lowering for the actual available instruction
semantics, not a change to the emulator's pulse simulation.
The extra instructions and potential divisor register pressure
are the cost of the general signed C contract; no runtime
helper or additional result pair is introduced.

## Verification

- All 36 remaining original AAP division cells passed.
- GCC SIMH guard matrix: 424/424 across PDP-6 and KA10.
- Portable-base controls: 20/20 across PCjs, PDP10-JS, KLH10,
  KLH10-ITS and TS10.
- Both raw widened DIV regressions passed.

Evidence: HOME/tmp/gcc-pdp6-idiv-v1.TbEM5vKz.
Installed cc1 SHA256:
25cde2d62065e7865cb9ff25330d6299190fee75a3a36dd1db250b62afdb501d
Previous compiler retained in the evidence directory.
The earlier GCC VLA, lexical-scope and subtraction-carry fixes
are retained. The source and test changes have not been committed.
This is targeted replay evidence, not a new complete sweep.

Installed verification: 82/82 backend regression checks passed
(HOME/tmp/p10run-backend-regression-v1.rnjvgbz6). All 36 AAP
cells also passed again using the installed cc1 with COMPILER_PATH
unset (installed-aap-v1-aap-v1/summary.txt in the evidence directory).
The original sweep's 1230 failing cells have now all been recovered
in targeted replays. A fresh complete matrix is still required to
check for regressions in formerly green cells.

## Integration update (2026-12-04)

The previously pending arithmetic corrections and relevant backend tests
are committed and clean-build validated in
GCC-PDP6-NATIVE-INTEGRATION-20261204-V44.MD. The installed-binary hashes
and verification status above describe the original December 2 work.
