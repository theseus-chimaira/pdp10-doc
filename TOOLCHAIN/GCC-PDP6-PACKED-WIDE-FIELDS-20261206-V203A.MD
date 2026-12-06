# PDP-6 GCC dynamic packed wide bitfields (v203a)

## Defect and repair

The packed coordinate walker rejected DImode bitfields narrower
than 72 bits. Generic lowering lost the physical byte stride in
a word-addressed enclosing record. The 45-bit fixture on v202a
reproduces corrupted surrounding words (exit 1, fail_id 3).

Admit the existing supported 37..71-bit partial DImode field
domain on local-address targets. Represent the payload as two
left-aligned raw 36-bit words during physical access, independently
of native71's redundant low-word sign bit. Convert the extracted
payload to the appropriate signed/unsigned native71 or raw72
arithmetic pair; truncate assignment results to the field width
without rereading volatile storage. Handle constant coordinates,
dynamic byte strides, indirect roots, memory-home parameters
and unaligned constructor leaves. Full-width pairs retain their
existing path; no runtime, ABI or MD change.

A partial store preserves the two boundary words only where bits
outside the field must survive. Fully owned words are written
without first reading them. The third word is accessed only when
the actual interval crosses the second boundary.

## Qualification

Three new fixtures: focused 45-bit failure, independent generated
grid, and marked volatile transactions. The grid exercises signed
and unsigned 37, 45, 52, 53, 70 and 71-bit widths, including
non-byte origins, four residuals, truncation, canonical sign
replication, constructors, fixed/dynamic/indirect accesses and
volatile by-value parameters. Python computes physical payload
and arithmetic input/result words independently. No arbitrary
exhaustive numerical enumeration claimed.

80 newly qualified configurations across base/PDP-6, native71/
raw72 and O0/O1/O2/Os: 48 for the three new fixtures and 32 for
the existing v60b physical and static wide-field tests.
160 fresh AAP/SIMH guest passes. Two old 45-bit O2 controls
(71/72), four expected guest failures at fail_id 3.

The v202 AAP request observer is reused with identical CPU,
adapter, and model inputs. Sixteen new trace runs, 256 marked
intervals for unsigned 45-bit and signed 70-bit fields; exact
physical read/write sequence matches the independent extent oracle.
Includes partial and full middle words, a third word only when
needed, and boundary-preserving writes. The earlier 256 scalar/DI
intervals remain bound to identical images and verified logs.

All 716 historical C configurations and all 24 prior synthetic
injection configurations recompiled identically; retain 1432 and
48 earlier guest results respectively. All 20 archives / 263
members source-rebuilt identically. All 72 G3 objects identical
to the v202a ledger, six generated tables unchanged.

## Independent DAIMOS source drift

The ongoing EDCORE work changed userland/Makefile during this
qualification. Inverting only its five EDCORE additions recovers
the exact previous SHA256. The actual current Makefile and driver
select the four expected libgcc archives; hashes match the
qualified runtime ledger. New Makefile identity is recorded,
not substituted silently. No userland Makefile edit was made
by this task. No complete EDCORE, userland or boot integration
qualification is claimed.

## Boundary

Candidate: HOME/tmp/gcc-packed-width-v203.iNo9d35x/prefix-v203a.
Manifest: pdp10-testkit/manifests/PDP6-GCC-PACKED-WIDE-FINAL-20261206-V203A.json.
SHA256: c5af8a69228bc14e45ca91e004e659257f82fbb628ff37b251a143d4e1e8d478.

Remaining mixed-stride SCmode and other unqualified pair layouts,
additional volatile families, scalar metadata/frame and derived
address provenance, exact cost joining and G2/G5-G7 remain open.
No fair speed/RAM comparison with incorrect baseline, physical
hardware timing claim, production install, commit or full
cross-CPU sweep. DAS size deferred.
source_complete=false, deployment_ready=false.
