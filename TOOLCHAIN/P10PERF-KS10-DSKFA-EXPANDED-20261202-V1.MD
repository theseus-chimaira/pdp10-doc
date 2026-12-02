# KS10 DSKFA expanded finite-loop measurements

## Scope and reproducibility

The private V130R1 CPU prepared by
p10perf-ks10-rtl-prepare-v5.py is unchanged. The new results
extend the finite-loop experiments, not the original
one-second timer measurement. The nominal T clock remains
150 ns. No per-instruction fitted timing offsets are used.

P10PERF-KS10-DSKFA-RESULTS-20261202-V1.TSV records all 123
reference rows, 114 simulated results and nine pending
rows. The stage column identifies the fixture revisions.
The merged evidence is not a single uniform full diagnostic
run. The first nine results and early arithmetic sweep used
a simplified initial AC0; later runs reproduce TIMEX AC0
and the arithmetic-overflow trap instruction. Do not mark
the aggregate as calibrated.

## Arithmetic and control flow

Original DSKFAA0 listing TIMEX lines 806--807 initialize
AC0 with JSP LOCUUO (265000035054) and store it at 41.
The DSQDA diagnostic subroutine listing, $SMI lines
2332--2333 and $MEPAG lines 2501--2502, initializes
executive trap instruction 421 to JFCL (255000000000).
The v2 paged fixture includes both initializations and
retains trap handling. It removes only the specifically
observed JFCL at 421 from the expected loop instruction
stream, not its execution time. Case 40 ADDM with the
simplified initialization gave 2407 ns instead of 4150 ns.
Restoring the original operand and trap instruction gives
4108 ns, including 157 actual overflow traps in 444 groups.
The original AC0 initialization without the trap instruction
was observed to fail; that failing run is not included.

The v2 fixture also raises the elapsed watchdog from 20 ms
to 100 ms and the microinstruction watchdog to 500000:
two double-precision multiply loops require more than
20 ms even at the reference rate. DFMP and DFDV pass,
at 63007 and 52507 ns respectively. DFMP reference text
is 63350 ns, while its printed comparison column says
65350 ns; both are retained, and the error uses the
printed diagnostic text.

The v3 paged fixture checks explicitly expected taken
skip, indirect JRSTF and JSR streams, omitting only the
original literal relocation/return-storage words from
the expected executed sequence. It saves a checkpoint
after each validated loop. All 42 selected runs pass
(40 printed cases including the MOVE baseline, two hidden
baselines). The v4 fixture additionally checks nested
XCT JFCL and both one-word BLT variants. All eleven
selected runs pass, including the two hidden baselines.

## Source extraction correction

The original DSKFA listing uses a separate two-digit
P,S,I,X,Y byte-pointer format for literals 035014--035017
and 035020--035025. The earlier decoder incorrectly
treated the two leading six-bit fields as opcode/AC.
For example, listing 26 07 0 00 035051 must be assembled
as 260700035051, not 026340035051. All ten corrected
words were independently checked. No other operand,
instruction group, correction or layout changes.

Installed p10perf-source-v3 emits p10perf-dskfaa0-v3.
Installed p10perf-dskfa-v2 requires this schema, rejecting
old extraction files. The original source SHA256 remains
unchanged. Regenerate:

    p10perf-source-v3 dskfa dskfa.seq > dskfa-fixtures-v3.json
    p10perf-dskfa-v2 dskfa-fixtures-v3.json loop 033026 --layout cache_allowed

The v4 paged fixture uses the new calculator and extraction:

    python3 ../pdp10-testkit/tools/test-p10perf-dskfa-rtl-paged-v4.py \
        --rtl NEW_RTL --extraction dskfa-fixtures-v3.json \
        --cases 8,9,73,74,75,76,77,78,79,80,81,82,83,84,85,86,87,88,89,90,91,92,93,94

The corrected-byte run passes all 26 loops (24 printed
cases including MOVE/MOVEM, two hidden baselines).
All five seven-bit LDB positions give 4654 ns versus
4700 ns; all five DPB positions 5707 versus 5760 ns.
The six-bit cases still differ by approximately 3--5
percent. Do not use any earlier incorrect-pointer
results for cases 74--77,79--94. The aggregate uses the
corrected extraction for every case 73--94.

## Current coverage and limitations

Of the 114 measured printed cases, 97 are within 1.5
percent of the original reference, and 113 within 5
percent. The 17 exceptions to the 1.5-percent bound:
DMOVEM (case 52, +11.629 percent), single-word LSH
(cases 64--65), six-bit ILDB/IDPB (71--72), and six-bit
LDB/DPB (83--94). DMOVEM gives 3907 ns versus 3500 ns.
The actual trace has two writes eight T clocks apart.
The provisional six-clock post-write recovery and
command/data boundary are suspected contributors;
no recovery parameter is fitted to this result.

The original 1978 technical manual EK-0KS10-TM-001,
sections 5.2.6 and 5.6.1.3, separates write command,
data strobe and subsequent memory busy release. It does
not give a verified integer write-recovery constant in
the accessible text. The timing diagram screenshots
could not be retrieved. The exact write recovery remains
unverified, as does refresh, arbitration and full timer
initialization.

Pending printed cases:
35 MUUO, 36 LUUO, 57--61 internal PI/pager operations,
62 WRIO and 63 RDIO (RH11 address). The user/monitor
trap context and actual internal/external I/O timing
must be reproduced. Full original DSKFA initialization,
cache-inhibited long layout, one-second measurement,
consistent v4 reexecution, and broader fault/interrupt
validation remain open. No KA10, KI10 or KL10 model
development in this stage.

## Evidence

Local HOME/tmp evidence directories, all uncalibrated:
A: p10perf-dskfa-paged-v1.lq8fLMIu and
   p10perf-dskfa-paged-v2.YLRVucWK
B: p10perf-dskfa-arithmetic-v1.zAnlo45y
   (validated and renamed completed traces before DFMP
   watchdog abort; rejected incomplete DFMP not included)
C: p10perf-dskfa-double-v2.jSMpsQKn
D: p10perf-dskfa-trap-v1.02Tdk1EQ
E: p10perf-dskfa-byte-shift-v1.KrRFBxf7
   (only cases 64--72 used; incorrect pointer cases excluded)
F: p10perf-dskfa-control-v1.MqZILvK5
G: p10perf-dskfa-corrected-byte-v1.jojjj53U
H: p10perf-dskfa-xct-blt-v1.ezxHIjwb

Corrected extraction SHA256:
c01e2ee5014db91b6af53151d50af62ff25f1492bea04b6df5001ff59cadf29a

Installed tools SHA256:
p10perf-source-v3:
6ab4ef8d8b85a456c06aef08f1adac47f229640b2fd04f99a50e9b43873e6dbd
p10perf-dskfa-v2:
c93934ac78e26f7cb3a0ffd68269ada792d439669503e90fec2578513708505b

Source and calculation tests pass on the installed tools,
including 250 loop layouts and original listing checks.
Script ownership audit: 621 scripts, zero issues.
The production analyzer and emulators are unchanged.
