# v62e: full signed accumulator ADJBP in SIMH

KCC remains v62d (4ddae8b). SIMS b3224d6; testkit 961d9e1f.
This supersedes the open KS10 simulator finding in the v62d
full target-word arithmetic fold documentation.

## Cause

The original 960321-1.c optimized KS10 guest uses ADJBP on
a byte pointer whose constant displacement has already been
folded. The linked literal's RH is 516435 octal, the array
address is 001035 octal, and the 2,000,000,000-byte adjustment
is 500,000,000 words. Adding the adjustment modulo 2^18
recovers the exact array address. DAS/DLINK relocation is
correct for this case; no compiler workaround is needed.

SIMH kx10_cpu.c used RSIGN and RMASK, the sign and mask of
an 18-bit halfword, to interpret the ADJBP count. The DEC
Processor Reference Manual (June 1982, 2-89..2-90) defines the
signed accumulator adjustment. KS10 microcode V117, lines
4874..4917, divides the adjustment by bytes per word before
adding the resulting word displacement to Y.
https://bitsavers.trailing-edge.com/pdf/dec/pdp10/1982_ProcRefMan.pdf
https://pdp-10.trailing-edge.com/ks_diag_gs/01/diagnostics/ks10.mcr.html

Use SMASK/FMASK and t_int64 for the full signed 36-bit
count and quotient. Retain the existing byte alignment,
remainder and final address handling. No KCC, DAS, DLINK or
DAIMOS source change in this increment.

## Verification

The installed baseline failed an independent 276-case raw
instruction oracle at positive count 131072, case 5. The
existing minimal v62d reproducer also establishes the loss
of +/- 2^18. Both pass the corrected optimized KS10 build.
The extended registered oracle verifies 625 local-pointer
cases per CPU, including +/- large counts beyond 32 bits,
ordinary and nonzero alignment, local address wrapping,
I/X preservation and zero-size pointers. Both isolated
KS10 and KL10 builds pass (1250 cases). KS10 is built with
the normal production configuration. KL10 is a non-networking
-O0 validation build, not installed. Extended-section/global
pointer modes and exact extreme signed36 boundary behavior
are not verified. The initial isolated build used the wrong
host type spelling; corrected to SIMH's t_int64.

Unchanged v62c original 960321-1.c optimized assembly passes
using the corrected KS10. The paired 144-cell guard on the
same v62d compiler: baseline 131 pass, 12 compile_only,
1 run_fail; candidate 132 pass, 12 compile_only, no failures.
Every guest report confirms the intended simulator binary.

Fresh KS10-only runtime subset: 110 cells, 92 pass, 18 run_fail.
Previous same-compiler KS10 subset had 19 failure identities.
Exactly the original 960321-1.c KS10 optimized identity was
removed; no new identities. Combined with v62d unchanged
non-KS cells, the 416-cell result is 348 pass, 67 run_fail,
1 timeout. This is a subset refresh, not a full new 416-cell
run. The testkit v62e runtime remainder manifest records 68
identities. Historical compilation replay is not rerun
because the compiler and all other tools are unchanged.

## Installation

The production KS10 binary was installed using
install-v62e/local.tar.gz, verified against the isolated build,
and the registered 625-case oracle rerun on the installed binary.
Previous KS10 executable retained in the same directory.
KL10 installation unchanged. No native compiler rebuild,
global pointer verification, full matrix sweep or timing claims.

Evidence: HOME/tmp/kcc-loop-index-v62d.vxVdaf/adjbp.
7319b651d3b471d031aaa31c6965d0e422c36563418b4a6cadf7f5ea7f3edb5d  /home/theseus/cross/bin/pdp10-ks
f23ca7e70190ee7dc2ff06fb49fcc2cf36bdd2fe9c3b0e9bf66df3a2990d1c78  /home/theseus/tmp/kcc-loop-index-v62d.vxVdaf/install-v62e/local.tar.gz
