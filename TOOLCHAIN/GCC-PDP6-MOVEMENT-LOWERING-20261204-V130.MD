# GCC PDP-6 movement and packed-field lowering (G2.3, v130)

2026-12-04. Bounded source-constructor review on the retained v128
compiler. G2.3 remains open.

## Inventory

Twenty additional lowering roots are mapped: ten expanders, one split
and nine peephole2 rules. The ledger contains 39 branch descriptions,
18 supporting C function bodies, 59 candidate downstream output
families, 13 typed/raw pointer output families, and 15 generic expr.c
pointer-construction call sites. These source-level family links do
not assert exhaustive recognition or semantic equivalence.

QI/HI expansion distinguishes low register subregs, partial field
insertion and word-promoted scalar stores. SI packed by-value formal
parameter extraction carries the actual position into RTL before CSE;
signed and unsigned loads remain distinct. The containing-word access
preserves volatility. The DI low-nine-bit split adjusts the memory
operand to the second word and maps bit position 63 to 27. The DI/DF
pair expansion preserves low-first order when the high destination
register overlaps the source address. Native71 truncation reconstructs
bit 35 from the high word's low bit. Partial insertion is not replaced
by a whole-word store merely because its width is 32 bits.

Pointer adjustment distinguishes constant S=1 exact16/exact32 logical
pointers (constant folding or raw signed ADJBP), runtime representation
selection, and native typed byte pointers. The typed pre-KL10 path
uses explicit RTL arithmetic/IBP loops; two/four bytes per word allow
floor quotient and remainder. Short16 scaling normalizes certain
C-storage-unit counts without dividing already element-scaled short18
counts. Constant symbolic address adjustments preserve the P/S fields.
The v128 raw fallback remains unchanged.

## Execution replay

Five existing regression sources were replayed at O0/O2/Os with
base/native166, native71 and AAP/SIMH. All 30 compiler configurations
and 60 guest checks pass. Each fixture contributes 12 guest checks:

* gcc-pdp6-packed-convert-v27.c
* pdp10-packed-byvalue-field-extract-v26.c
* gcc-indexed-bitfield-words-v59z.c
* gcc-packed-pointer-words-v60c.c
* pdp10-short16-pointer-scaling-v18.c

The preliminary harness used an incompatible startup for a fixture
defining __test_exit and omitted testkit header directories. These
were harness errors, not reproduced compiler failures. The accepted
replay uses the matching startup and both support include directories.
The fixture sources and compiler are unchanged. Raw72 and O1 were not
included in this bounded replay; earlier evidence remains historical
where not replayed.

## Outstanding semantic obligations

The ledger preserves six specific questions rather than treating
constructor mappings as correctness proofs. The POP combine rules
547/548 have no explicit temporary-death, address-alias or left-half
observability guards. Verify these first and repair any established
defect before advancing. Also check whole-word scalar-slot store
invariants, other combined-assignment alias/liveness conditions,
metadata/volatility of split nonoffsettable pair accesses, typed
full-word pointer ADD at raw wrap, and constant ADJBP count narrowing.
The current replay does not establish a new compiler failure or
resolve these questions.

## Reproducibility

Actual genemit regeneration matches the retained output byte-for-byte;
two inventory generations match. Negative controls reject omitted or
duplicate roots and an unknown output family. Ownership audit: 775
scripts, zero issues.

Tools in pdp10-testkit/tools:

* inventory-gcc-pdp6-movement-lowering-v130.py
* test-gcc-pdp6-movement-lowering-v130.py

Manifests in pdp10-testkit/manifests:

* PDP6-GCC-MOVEMENT-LOWERING-20261204-V130.json
* PDP6-GCC-MOVEMENT-LOWERING-REPLAY-20261204-V130.json

Inventory SHA256:
1064ca2c6be31b08ffc9699a409c130989ed5d005153985d37ac8dfbd678d03c.
Replay SHA256:
534f637145dc30e7ea83cadf7a800a1c99ca9c6992a51801892180356eab8bce.
Evidence: HOME/tmp/gcc-task-g23-v130.Q6SmizGi.

Cumulative 49/106 lowering roots reviewed at the source-family level;
57 remain, plus the overlapping non-MD writer inventory. No compiler
implementation change, installation or DAIMOS source change.
source_complete=false, deployment_ready=false. G2.3 and G3-G7 open.
