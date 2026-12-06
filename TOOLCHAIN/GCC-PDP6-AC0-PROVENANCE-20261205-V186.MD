# GCC PDP-6 AC0 field reconstruction provenance (G5a3d5c, v186)

## Source review and actual output

AC0 is fixed in pdp10.h and conditional register usage is empty.
That excludes normal allocation, not explicit scratch operands.
The static packed SI fragment loader can pass AC0 as a destination,
but its base comes from pdp10_decompose_symbolic_constant, which
admits only a symbol/label and constant offsets, not nested MEM.
The packed cross-word SI store in pdp10_output_movsi alternative
10 explicitly shifts a fragment into AC0 and calls
output_bitfield_move. If that first MEM were nested and the
field width admitted reconstruction, HRRZ/TLO would overwrite
the store source. The second fragment may form PLUS(MEM,Y).
The source path therefore needs actual producer qualification;
fixed register status alone is not sufficient.

Trace the actual final output_bitfield_move calls in v185a:
200 distinct previous caller configurations (v185a and v176a)
recompiled with all assembly hashes identical; 2392 calls,
544 nested operands, 1848 ordinary operands. Of the 544,
44 take the reconstruction branch: 36 loads and eight stores,
all from gcc-bitfield-cast-promotion-v1.c, through a pointer
stored at 1(16) (register 14 decimal). All data registers are
AC3 or AC4. All calls are post-reload. Neither derived address
nor an AC0-source reconstruction observed.

## Additional packed-field execution

Six existing fixtures and new gcc-pdp6-ac0-crossword-v186.c,
both integer ABIs, base/PDP-6, O0/O2/Os. 84 independently
reconstructed DXR/map links, 168 AAP/SIMH runs PASS. Normal
and GDB-traced assembly identical in all cells. The new
fixture checks 9, 18 and 27-bit leading fields, volatile
stack-held pointers, nine word values, both record-array
elements, and neighboring fields. 1116 output calls,
four nested operands and no reconstruction branch. Across
284 distinct configurations: 3508 calls, 548 nested,
44 actual reconstructions; no derived addresses. Neither
of the two explicit AC0 split callers was observed.

## Synthetic operand interference controls

Invoke the actual v185a output routine for low-nine-bit
nested-memory reconstruction with operand registers 0, 2,
and 3 for loads and stores. The exact emitted sequences
are HRRZ 0,(3), TLO 0,01100, DPB/LDB R,0. Execute the
six fragments in an independently reconstructed image.
Five valid controls pass, including loading into AC0 and
sharing AC3 as data operand and address index. The AC0
store control verifies the expected erroneous low-nine-bit
address value in the destination rather than the original
source value 0567. Both guest models confirm the collision;
the pointer and neighboring words remain unchanged.
This is a synthetic negative control, not a reproduced
natural C compiler failure. Initial harness omitted target
from the exported map; corrected by exporting it, without
changing the test expectation or compiler.

Two retained-evidence audits match each of the three
reports. Current candidate source, selected compiler,
tools and runtime archive inputs verified; no compiler
change or runtime rebuild. No production install, commit,
speed/RAM measurement or full cross-CPU sweep.

G5a3d5c bounded trace and interference checkpoint complete.
Natural split-store/AC0 producer reachability, derived
PLUS(MEM,Y) reachability, remaining scalar metadata,
pair operands, other alias/interference and G2/G5-G7
remain open. Do not remove the fixed-register guard or
claim the synthetic collision impossible. DAS size deferred.
source_complete=false, deployment_ready=false.

Candidate: HOME/tmp/gcc-task-g5-selector-v185.hubMx1VS/prefix-v185a.
Evidence: HOME/tmp/gcc-task-g5-ac0-v186.rWwOb7L0.
Final manifest: PDP6-GCC-AC0-FINAL-20261205-V186.json.
SHA256: 542d8ad93a379d3adaaf79cc1c2759e662fca53a77cc5850b0e8053e9f43dfed.
