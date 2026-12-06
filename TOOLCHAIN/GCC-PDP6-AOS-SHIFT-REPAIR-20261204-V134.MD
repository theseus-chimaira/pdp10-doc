# GCC PDP-6 AOS/SOS clamp and shift-mask repair (G2.3, v134)

2026-12-04. Private compiler candidate. Correctness takes precedence
over further emission inventory work.

## AOS/SOS min/max

Four legacy peepholes combine an increment/decrement with a signed
min/max operation. Their constant-range condition used OR instead of
AND and accepted every integer. The output templates support only
-1, 0, 1. Ordinary C preincrement followed by max(value,5) selected
AOSGE/SETO, returning 1 instead of 5 for input 0 while correctly
updating the object to 1. Both PDP-6 models reproduced this failure
with the v133 compiler. Correct all four guards to the supported
closed interval. For other constants use the ordinary compare and
select patterns. Valid two-instruction small-constant fusions and
the existing live-result preincrement and retarget paths remain.

Four sequential update/compare peephole2 rules explicitly reject
volatile memory operands. A separate volatile read cannot be
eliminated merely because the preceding instruction updated the
same object. This is a conservative strengthening, not a separately
reproduced old volatile failure. Nonzero result AC checks remain.
The single-instruction preincrement and dead-result retarget preserve
EA-before-AC-write semantics. The wider optimizer alias/interference
domain still requires review.

## Host shift-mask arithmetic

LSHC_right_71 uses an unsigned right-shift complement mask for the
legal constant interval -18..0 rather than overflowing signed host
left shift. Raw72 ashrdi3 uses unsigned HOST_WIDE_INT for sign-fill
arithmetic, retaining 36 target bits before gen_int_mode conversion.
The target mask semantics remain unchanged in the supported C domain.
The first build exposed use of MEM_P, absent in GCC 3.2; replace it
with GET_CODE != MEM and rebuild. No failed build accepted.

## Qualification

New gcc-pdp6-aos-clamp-v134.c covers 28 clamp functions (increment
and decrement, minimum and maximum, bounds -5,-2,-1,0,1,2,5) at
17 inputs each. It checks the stored update and returned value,
plus volatile reads and a live indexed address. 476 clamp/update
cases and 68 other checks per guest. Reuse the preincrement oracle,
native71 wide shift/rotate oracle and generated raw72 all-count
physical-word oracle. Both integer ABIs, base/native166 and
O0/O1/O2/Os, AAP and SIMH. 48/48 compiler cells, 96/96 guest checks
PASS. All 32 preincrement/shift compiler cells are assembly-identical
to v133. Ten clamp cells change, six are identical. 648 AOS/SOS
occurrences remain across compiled cells. Actual +5 output compares
against 5, -1 fusion remains, and the sampled volatile branch
contains a separate reload. All 20 target archives byte-identical.
No exhaustive optimizer-wide semantic or timing proof claimed.

## Source rebase

Ten MD definitions changed: four traditional clamp peepholes, four
update/compare peephole2 guards, LSHC_right_71 and ashrdi3. Map all
eight changed unnamed stable IDs to their replacements. 560 unchanged
definitions, 565 generated rows and all 64 actual profile states
unchanged. Actual generated C reconciled; 131 unchanged dynamic
output bodies, 121 unchanged lowering bodies. 580/580 output paths
and 103/103 surviving lowering roots mapped. Two rebase generations
byte-identical. Ownership audit: 786 scripts, zero issues.

Tools in pdp10-testkit/tools: rebase-gcc-pdp6-aos-shift-v134.py and
test-gcc-pdp6-aos-shift-v134.py. Manifests in pdp10-testkit/manifests:

* PDP6-GCC-MD-INVENTORY-20261204-V134.json
* PDP6-GCC-AOS-SHIFT-REBASE-20261204-V134.json
* PDP6-GCC-AOS-SHIFT-REPLAY-20261204-V134.json

MD SHA256: 6667e9ddb276ff77133c6bcfa474a8c0d3d9650bc91c6cedfada94b970fae75b.
Rebase SHA256: df7a82c484a2e25a48bb1989fed095d372cc840a4a8a1ff0df7512d56b7123cd.
Replay SHA256: 5a7f50945a5bba03d5c04a6365cb7e0623d8402009aedd2ac52fb58b35477957.
cc1 SHA256: 6ed7444f0320807d58c1aba7fbe9cc201243436d2c8875c16b5e3d0ac345b4c0.
Evidence: HOME/tmp/gcc-task-aos-v134.jdGhohLh.

G2.3 remains open for non-MD writer reconciliation, generic transitive
lowering and prior semantic obligations not closed by the focused
replay. G3-G7 open. No production installation, commit or DAIMOS
source change. source_complete=false, deployment_ready=false.
