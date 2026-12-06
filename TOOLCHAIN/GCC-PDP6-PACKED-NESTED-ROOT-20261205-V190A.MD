# GCC PDP-6 packed subobjects of named enclosing aggregates (G5a3d5g, v190a)

## Defect and repair

The v189a volatile packed access guard accepted continuous record
roots but excluded ordinary word-addressed enclosing records and
unions. The existing physical-coordinate walker can describe their
packed scalar subobjects, including word-stride array indices.
Generic lowering instead used inconsistent index coordinates for
the enclosing array, assigned a whole word for zero initialization,
and reread the containing word for a volatile assignment result.
The new gcc-pdp6-packed-nested-root-v190.c fails with exit 1,
fail_id 2, at PDP-6 O0/O2/Os on both AAP and SIMH. This failure
occurs in the enclosing-record checks before the union checks.

Extend pdp10_packed_access_ref (expr.c) to accept local named
VAR_DECL scalar roots of word-addressed record or union type
after the existing coordinate walk succeeds. The existing checks
for physical positions and dynamic word strides remain. Exclude
already register-resident declarations, widths above 36 bits and
extended addressing. This uses the existing physical slice paths;
no new runtime helper, ABI, MD definition or late scratch fix.
The candidate passes the enclosing record and union checks.

## Qualification

396 candidate exact independent image/map links and 792 guest
runs pass. All 380 historical caller assembly hashes match.
The 16 new configurations cover both architectures and ABIs
at O0/O1/O2/Os. Three old control links and six guest results
reproduce the old enclosing-record failure. The new fixture
checks both selected and unselected array elements, nine boundary
word values, outer and inner neighbors, and union assignment and
readback. Old traces: 33 emitter calls, 12 late split calls,
six AC0-source stores. New traces: 224 emitter calls, no late
split calls or derived/reconstructed addresses.
All 32 focused assignment functions contain two deposits with
the expected 27/9-bit selectors. The union symbol access check
also rejects a destination reread. Indexed targets may use either
a materialized base or an indexed POINT literal. An initial
supplementary inspection encountered an assembly file still being
generated; the completed static check and repeated audits pass.

All 20 archives and all 263 member instances source-rebuilt
byte-identically. All 72 G3 objects recompiled identically.
Actual MD inventory retains 568 definitions, 563 generated rows,
64 profile states and six unchanged generated tables.
Two retained-evidence audits reproduce semantic and rebase manifests.
These audits do not rerun guest execution.

Natural nested split-store AC0-source collision and derived address
reachability remain open; the synthetic collision is not globally
repaired. Remaining metadata/fallback, alias, pair operands,
exceptional RTL and G2/G5-G7 open. No full cross-CPU sweep,
measured RAM/speed claim, production installation or commit.
DAS size deferred.
source_complete=false, deployment_ready=false.

Private candidate: HOME/tmp/gcc-task-g5-nested-root-v190.89o7BPl1/prefix-v190a.
Original source: before-v190-expr.c in the same evidence root.
Final manifest: PDP6-GCC-PACKED-NESTED-ROOT-FINAL-20261205-V190A.json.
SHA256: 11ed037e17e9f8a7d22918fe66faea2699e250cac79e2184488746b2c2cf792f.
