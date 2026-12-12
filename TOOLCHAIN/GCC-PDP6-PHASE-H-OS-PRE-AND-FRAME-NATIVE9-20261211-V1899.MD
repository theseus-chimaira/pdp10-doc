# PDP-6 GCC Phase H: bounded-call PRE and frame native9 V1899

V1887 extends the V1854 supplemental PRE profitability policy. Keep
classic GCSE, hoisting, existing PRE legality, the no-new-edge
restriction and at least two redundant computations. Count calls
in the existing predecessor traversal, including endpoint intervals
and transit blocks. At most one static call instruction is allowed;
this is a conservative exposure estimate, not a dynamic frequency
bound. The one-, two- and three-call limits produced identical focused
sizes (23 cases each, -48 words), so retain the smallest bound.

V1888 Os256 PASS. V1889/V1890 H1024 both DAS modes PASS, four
changed Os DI Roots objects, each -24 words/-1 peak stack. Relative
to V1879, nofold -96/-2354733/-4 and legacy -96/-2351650/-4
resident words/model ticks/peak stack. No absolute regressions.
V1891 G462 assembly identical. Os rank11/256,71 excess words
nofold/69 legacy. V1893 records the exact source paths.

V1892 generalizes V1870 postreload selection to the existing
frame-relative native9 pointer. The five-word destructive variant
consumes the original frame origin before destroying the dead index.
The nonzero hard index must not be fixed, the result must be distinct
from it and must not overlap the origin address. Existing peep2
liveness is reused; no new pseudos, liveness matrix or verifier.
Original frame proof and immutable selector table remain unchanged.
All 15 parent source hashes were reconciled, with only the intended
MD change in the new source snapshot.

V1894/V1895 H1024 both DAS modes PASS. 28 changed Os objects,
all other optimization levels object-identical. Relative to V1887,
nofold -136/-14235097/0, legacy -128/-14076630/0. Zero absolute
size, model-time or stack losses. V1896/V1898 G462 exact objects
in both DAS modes; 332 assembly exact and 130 debug-comment
differences independently assembled. V1897 frame oracle32 PASS,
two new destructive sequences in each candidate Os profile.
Prior V1884 physical observer evidence is retained for the exact
V202/V203 objects only; no new physical observation of changed
H objects. No independent KCC rerun in this increment.

Os rank10/256,60 excess words in both modes. Remaining families:
DI Roots30, Pair Parameter10, Pair Embedded8, Complex Words8,
Record Byte Position4. Wide Grid rank resolved. O2 rank150/256
solely due to faster Os, O2 objects unchanged. O1 zero deficits.
Cumulative nofold resident savings928 words vs V1828. Absolute
policy gates unchanged. Private V1892 candidate, consolidated
clean release and production promotion open; V1454 unchanged.

Manifests:
PDP6-GCC-PHASE-H-OS-PRE-BOUNDED-CALL-20261211-V1893.json
SHA256 8b2fd9db2244b8c3b45f632998970127509d1ca6a84603639e87ae95db6b7bdf.
PDP6-GCC-PHASE-H-OS-POSTRELOAD-FRAME-NATIVE9-20261211-V1899.json
SHA256 c5b0ee942d9337dd965d4939e5151cebc8438c56bf18db23034c11676466f916.
