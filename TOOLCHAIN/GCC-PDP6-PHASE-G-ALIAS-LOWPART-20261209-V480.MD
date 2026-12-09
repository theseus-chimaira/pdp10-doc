# PDP-6 GCC Phase G alias and lowpart repair V480

Phase G V469 work was redirected to a correctness blocker found by
the parallel SIXMD work. V190/V191 repaired the inconsistent word/C
storage-unit metadata in adjust_address_1 and nonoverlapping_memrefs_p.
During this checkpoint V191 was independently promoted:
source ecf953f8b944842a3d1daa2aad1df34f14077d0e, installed cc1
ea61988580308912054b85bfd212d20f90c61d153d762d85f98c5c151a161b4a.
Its 1386-cell comparison against v429 had 16 changed packed O0
objects, all 32 fresh model runs successful, -1124 resident words
and -28564 AAP steps in those changed images.

## Additional defect and repair

V470 directly probes v429 and V190. For a DI MEM at AC4+12,
MEM_OFFSET48, gen_lowpart_if_possible and gen_lowpart_for_combine
return SI MEM at AC4+16, not AC4+13. V190 corrects the metadata
scaling but not this erroneous physical address calculation.
Combine's narrow results additionally use bit positions 54/63
on the unadjusted DI MEM instead of 18/27 on its second word.

V471 private relink confirms the repair. V472 factors the existing
SUBREG memory selection into pdp10_memory_subreg_v472, shared by
simplify_subreg and pdp10_lowpart_memory_v472. All three lowpart
helpers use the same physical word and intra-word calculations.
CSE refuses volatile/mode-dependent changes, validates the actual
underlying MEM address, and does not invent an address for an
already selected narrow MEM. Combine preserves that narrow source
as a SUBREG. Ordinary gen_lowpart retains its existing emitting
fallback for narrow loads and paradoxical memory modes.

V473 checks 800 actual RTL shapes and metadata values across both
integer ABIs and base/PDP6, including direct/indexed addresses,
negative/zero/positive displacement, all aligned subword positions,
and volatile lowpart controls. V190 differs from the expanded
oracle in 160 cases, including omitted CSE simplifications (not
all are correctness defects). V472 and independent V476 both
pass all 800 with exact unchanged seed assembly and input RTL.

V477 invokes the actual helpers in a test-only expansion hook and
uses the normal expansion/optimization/reload/final pipeline.
The independent C oracle puts a decoy at physical offset four.
V190 wrong-address result reproduced on both models in all 12
ABI/CPU/O0/O2/Os configurations (24 expected defect outcomes).
V472 and V476 each pass all 12 configurations (24 model outcomes,
5616 positive result/preservation checks). The original separate-TU
V190 alias regression also passes all 32 model outcomes on V476.

## Build and corpus

V476 independent clean build and private installation:
cc1 SHA256 1a2b05504740b0b2d8fd0d96a11bca632d247a5aac5f7d3aadf6ed101b8ef10c.
All eleven generated instruction files and 44 non-host deployment
files match v429. Only four host executable identities differ.
V478 all 1386 frozen corpus translations completed: 1336 exact
assembly, 34 object-identical, 16 changed relative to v429.
V479 comparison with V191: 1374 exact assembly, 12 assembly
presentation differences with exact target objects, zero target
object changes. All 16 changed packed images independently
relinked from current roots and exact maps/images verified; 32
V191 model outcomes retained, not newly executed.

Patch against ecf953f8: source-v476.patch,
SHA256 773803777d2fc1b5e1349021d4099af6c98f010b409e6eb7ab15a415ef81254c.
Exact reconstruction from git archive and git apply --check PASS.
Private candidate not promoted; no production source commit by
this checkpoint. V191 was concurrently promoted by SIXMD work.
V474 patch generation initially failed on missing final newline;
V475 base was outdated after concurrent commit; V476 exact git
diff against new HEAD resolves both build-harness problems.

Remaining source audit: other generic callers with raw SUBREG_BYTE
or C-unit offsets, notably fixup_memory_subreg in function.c and
eliminate_regs/spill paths in reload1.c. These are suspected
unit-boundary defects, not independently proven failures yet.
Resolve before further G5 acceptance and coordinate promotion.
V469 narrow/width/residual semantic and context timing/request
tasks were deferred due to this correctness work. No new full
PDP-6 guest sweep, G6/G7 acceptance or KA10 integration.

Manifest PDP6-GCC-PHASE-G-ALIAS-LOWPART-20261209-V480.json
SHA256 bfabf1d422c8b2b40a3400470f62506bff276e5809ec488d16809942af2c2d24.
Evidence HOME/tmp/gcc-phase-g-lowpart-v472.CiTM5Tn9.
