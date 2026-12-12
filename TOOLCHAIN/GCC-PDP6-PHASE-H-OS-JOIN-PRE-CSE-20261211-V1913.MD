# PDP-6 GCC Phase H: bounded single PRE deletion and loop-free CSE

V1900 broad lifetime and single-deletion experiments reduce linked
size, but V1901/V1902 show 12/8 absolute losses. Additional CSE
without a loop gate (V1903) has four mixed-byte losses. V1905/V1906
a 24-CUID bound alone retains DI time losses.

V1907/V1909 preserve the existing no-edge-insert restriction and
PRE legality. A single deletion needs a CFG join, zero static call
exposure and a bounded union of relevant RTL intervals (24 CUIDs).
The threshold is empirical, not a register-pressure proof. Existing
multiple-deletion policy remains unchanged. One additional CSE
cleanup after GCSE is allowed for local size optimization only in
functions without loop-begin notes. This gate preserves the input
of the existing loop pass; it is not an acyclicity proof. General
expensive optimization policy is unchanged.

V1908 Os256 PASS. V1910/V1911 H1024 both DAS modes PASS,16 changed
Os objects, all other levels object exact. Delta against V1892 in
both modes: -88 resident words/-2057944 model ticks/-4 summed peak
stack. No absolute regressions. V1912 G462 assembly identical.
Os rank2/256 deficits (29 ties),30 excess words both DAS modes,
all in Base DI Roots (15 per ABI). O2 rank154/256 (12 ties) solely
due to improved Os; O1 zero deficits. Cumulative nofold resident
savings1016 words versus V1828.

V1909 is a private candidate. Rebuild with the exact source overlay
files gcse.c and toplev.c on the manifest-complete V1892 source root.
No new physical observer or independent KCC rerun in this increment.
Absolute gates unchanged; clean release and production promotion
open, V1454 unchanged.

Manifest PDP6-GCC-PHASE-H-OS-JOIN-PRE-CSE-20261211-V1913.json
SHA256 413fc88d6b6f7d3ba88ec989a01ed37484a1d4f81586e1356263b38040633c3d.
