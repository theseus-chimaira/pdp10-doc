# PDP-6 GCC embedded packed element addresses and SCmode (v204c)

## Defect and repair

The existing packed SCmode fixture fails when its continuous packed
record array is placed in a word-addressed enclosing record.
There are two distinct defects. The packed coordinate walker in
expr.c excluded mixed-stride SCmode and memory-home SCmode
parameters. In addition, the dynamic ADDR_EXPR byte-pointer
producer in pdp10.c excluded packed records from element stride
scaling. Address-taking advanced by one byte instead of the
declared record extent.

The initial v204a admission-only change still failed the embedded
fixture (exit 2, fail_id 2). v204b restores stride scaling for
continuous packed records; the fixture passes. A separate
three-byte homogeneous packed record showed the same unscaled
address calculation. v204c uses declared extent for local packed
record elements whenever the existing stride divisibility check
succeeds; the extended-address path is unchanged.

Admit the existing SCmode pair transfer to local mixed-stride
and qualified memory-home parameter roots. Constant real/imaginary
component coordinates of memory-home parameters use physical
MEM slices, as for named roots. No new complex arithmetic
implementation, MD, ABI or runtime change.

## Qualification

The ordinary C regression gcc-pdp6-packed-element-address-v204.c
checks 3-, 7- and 11-byte packed records. Compare addresses with
independent char-pointer arithmetic and raw byte values; cover
named, local, indirect, by-value parameter and post-increment
indices, all four element positions.

The testkit derivation script derive-gcc-pdp6-packed-pair-v204.py
mechanically reuses the existing GNU-extension SCmode fixture.
One variation embeds the array in a word-addressed record.
The second also checks volatile by-value enclosing-record reads
with variable indices and fixed real/imaginary component reads.
The generated source is stored and hashed in each test work
directory; the original fixture and derivation script are bound
in the source ledger. No new manually written complex-type
implementation is added.

48 new configurations (three fixtures, base/PDP-6, native71/raw72,
O0/O1/O2/Os) independently linked and executed on AAP and SIMH:
96 passes. Four old v203a negative-control configurations (both
ABIs, PDP-6 O2, address and embedded SCmode fixtures) reproduce
eight expected guest failures. Ordinary address fixture exits 1,
fail_id 11 decimal; SCmode fixture exits 2, fail_id 2.

All 796 historical C configurations and all 24 prior synthetic
injection configurations recompiled identically; retain 1592 and
48 earlier guest results, respectively. All 512 previously
qualified scalar/DI/partial-wide transaction intervals retained
after exact image, log and observer source checks. This is not a
new SCmode-specific bus qualification.
All 20 archives / 263 members source-rebuilt identically.
All 72 G3 objects and six generated tables remain unchanged.

## Independent userland change

The EDCORE include dependency changed from edcore_packed_v1.inc
to edcore_packed_v3.inc in two Makefile locations. Reversing only
these changes recovers the exact v203a hash. All four actual
Makefile/driver archive selection queries and archive identities
match the qualified ledger. No userland Makefile edit was made
by this task. No complete EDCORE, userland or boot integration
qualification is claimed.

## Boundary

Candidate: HOME/tmp/gcc-packed-ctor-v204.pRbldIFR/prefix-v204c.
Manifest: pdp10-testkit/manifests/PDP6-GCC-PACKED-ELEMENT-FINAL-20261206-V204C.json.
SHA256: 754bf005e362adedef5b57dad9c458f1674ab5a0249b0c13093b3518284662ca.

The specific mixed-stride and parameter regressions are closed.
Additional SCmode-specific volatile whole-pair store provenance
and transaction cases, scalar metadata/frame and derived address
coverage, exact instruction pricing and G2/G5-G7 remain open.
No fair RAM/speed comparison with the incorrect baseline,
production install, commit or full cross-CPU sweep.
source_complete=false, deployment_ready=false.
