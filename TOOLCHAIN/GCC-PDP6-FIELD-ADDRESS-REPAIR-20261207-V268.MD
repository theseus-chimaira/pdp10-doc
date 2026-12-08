## 2026-12-07: PDP-6 GCC bounded field address repair v268

Fix offset_address in emit-rtl.c: a canonical memory-field
SUBREG wraps ZERO_EXTRACT, not a memory address. Offset the
underlying SI address, retain field width and bit position.
Use physical word mode for field-address validation and
underlying MEM attribute mode. Update temporary-slot address
using actual MEM address in offset_address and replace_equiv_address.
Four late synthetic offset profiles previously ICE in
change_address_1; 192 other helper shape controls pass.
Early injected offset_address: 16 complete baseline cells fail
at first result on both models; generated LDB of field value
then ADDI/ADD used that value as address. Final correct direct
or indexed word address, no spurious field read. All 240 shape
cases and 768 injections / 9216 positive checks pass.
112 natural C cells pass, including seven fixtures; all 96
previous v267 C images identical and reused, 16 word-stride
cells fresh. Final slice 64 fresh and 192 retained model
outcomes. 625 compiled rows, 64 profiles and generated
instruction files identical. Two final audits identical;
21 manifests, 4 manual tools registered. No full historical
test restart, install or commit. v261 remains last integrated
qualified compiler; v268 bounded candidate. No natural C
reachability proof for the failing injected address shape.
Remaining expmed nested bitfield consumers and reload/final
cleanup review, temporary-slot/attribute semantics outside
tested shape domain, and affected producer/cost rebind open.
Manifest: pdp10-testkit/manifests/PDP6-GCC-FIELD-ADDRESS-BOUNDED-20261207-V268.json.
SHA256: 9d2c46d87b2a295d52f0fd19b9864322699d00a1e91fe95119b0e58c6b26403a.
source_complete=false, deployment_ready=false.

### Mechanism and limits

offset_address formerly treated XEXP(memref,0) as an address
even when MEMREF was a canonical SUBREG of ZERO_EXTRACT.
The old injected output included LDB of field_words followed
by addition of the displacement and LDB through the resulting
numeric field value. The repaired code obtains the containing
MEM and adds the word displacement to its address. Constant
and dynamic displacements produce field_words+1 and indexed
field_words respectively, with original field position.
The related validation checks the physical SI address, not a
native QI/HI byte-pointer address; temporary-address updates
likewise use the underlying address. No new MD patterns.

The shape matrix covers change_address, adjust_address_1,
replace_equiv_address_nv, offset_address and
adjust_automodify_address_1, six canonical QI/HI fields with
volatile/nonvolatile flags, four target/ABI profiles. The
first four failed offset profiles aborted before completing
their cases; they are not counted as 48 distinct old failures.
The other 192 baseline shapes passed. The late synthetic ICE
does not by itself establish natural C reachability. The early
fixture independently demonstrates actual wrong output in
all 16 baseline cells. All 48 injections in each cell were
compiled, but the old guest stops at its first failing check.
The final fixture checks all 48 operations per cell, six
input pairs each, including reads, signed extensions, register
and constant stores, constant and register word offsets.
Both words and the separate input variables are checked.

The final audit reconstructs linked images, checks both model
logs including all original wrong-result cells, binds compiler
and source hashes, and verifies all previous reused C images.
It does not establish a general proof for every memory attribute,
mode-changing address helper, temporary-slot or highpart
wrapper. No request timing qualification or full historical
producer rebind is claimed. Next review the expmed nested-field
paths, remaining reload address and final cleanup paths.

Private work: HOME/tmp/gcc-field-address-v268.LXYILqhM.
Compiler SHA256: 347122f583de8ac55c4765caac3c3c469dafc4387b2b489fe06a8cb0fa596ae8.
