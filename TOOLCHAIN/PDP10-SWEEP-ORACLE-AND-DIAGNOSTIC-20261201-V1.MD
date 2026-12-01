# Current sweep oracle correction and separate diagnostic execution

Testkit 210e6bfa corrects the native halfword offsets in
gcc-null-member-offset-v61d.c for the declared naturally aligned
record layout introduced by GCC 40b3b1f1. An 18-bit field following
a 9-bit character starts at C byte 2, not byte 1. Two independent
raw-word read/write checks verify the actual placement, including
the untouched padding. All 112 admitted cells failed before and
passed after the oracle correction on seven emulator backends.
No compiler or ABI change is introduced by this test edit.

Testkit 2a5dedf4 moves the three source-located diagnostic fixtures
out of COMPILER_MATRIX.tsv. Their existing registered special suite,
test-diagnostic-oracles-v1, now executes all five compiler probes
as well as the host oracle mutation/checkpoint checks. Expected
warning/error class, source line, regexp, compiler flags and
optimization modes are retained. The inventory assigns the three
sources to the special suite. Ordinary negative tests remain active.
All five probes passed via the real special dispatcher. The matrix
dry run contains 251105 cells, including 138196 SIMH cells, with no
diagnostic cells. Runner accounting, inventory, script ownership
and raw p10run audits pass.

## Remaining sweep findings

The four historical original tests 980526-2.c, 991118-1.c,
bf-sign-2.c and bf64-1.c reproduced 448 run_fail cells.
Their eight native GCC/KCC counterparts passed 672/672 cells.
Historical and unused-source removal is still an audit, not a
completed repository cleanup. The original matrix rows remain.

The codegen 20020210-1.c reproduced 44 GCC ICE cells; GDB located
the size_diffop type invariant failure in assign_parms. The
unrelated five-argument runtime test with the same basename
passed 16/16 cells. The compiler repair remains open.
kcc-scope-sibling-prototype-v61y.c passed both KCC cells;
16 GCC cells diagnosed too many arguments to f. Prototype scope
and GCC applicability require further review; no cells disabled.

Evidence under HOME/tmp:
p10-corrected-oracles-v1.eTXD9uY9,
p10-diagnostic-special-v1.f4gsEXme,
p10-four-originals-v1.skMHBLoW,
p10-20020210-v1.NwDn9R4i,
p10-sibling-prototype-v1.YyMKolnd.
No full matrix execution performed.
