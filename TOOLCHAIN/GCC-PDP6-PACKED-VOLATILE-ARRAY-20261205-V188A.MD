# GCC PDP-6 volatile packed array and parameter lowering (G5a3d5e, v188a)

## Defect and repair

The v187c volatile continuous-record guard recognized a named record
but not a named array of continuous records, nor the already proven
memory-home PARM_DECL. Thus scalar fields could return to generic
storage-unit lowering and the late split-store helper. For a 54-bit
record, a[1].word needs a 9/27-bit split rather than the 27/9-bit
split of a[0].word. The old compiler used the same split for both,
and reread the destination to return the assignment value.

Change only pdp10_packed_access_ref in expr.c: inspect the record
element type of a named array root, and admit local scalar VAR_DECL
and PARM_DECL roots already accepted by the coordinate walker.
Preserve existing indirect continuous-record and SCmode exceptions.
The coordinate walker supplies the constant bit origin, dynamic
byte strides and the parameter memory-home proof. No new volatile
pair, register aggregate or extended-address support.

## Qualification

Three new fixtures: gcc-pdp6-packed-volatile-array-v188.c,
gcc-pdp6-packed-volatile-param-v188.c and
gcc-pdp6-packed-volatile-grid-v188.c. Cover constant/dynamic array
indices, a postincremented index evaluated once, volatile by-value
parameters, two-dimensional automatic and static arrays, member-only
volatility, boundary values, assignment results and neighbor guards.
Five old control links reproduce failure markers 2 (array O0/O2/Os),
1 (parameter O2) and 2 (grid O2) on both models.

364 candidate exact independent image/map links and 728 AAP/SIMH
guest results pass. All 316 historical caller assembly hashes match.
48 new cells, both architectures/ABIs and O0/O1/O2/Os.
Actual old emitter traces: 74 calls in five profiles, 36 late split
calls including 18 AC0-source stores. Final new fixture traces:
416 calls in 48 profiles, no late split or reconstructed field
calls. Normal and traced assembly agree.
All 32 constant-index assignment functions use exactly two
expected DPBs and no destination reread. This verifies the actual
physical selector, not merely a guest read-after-write agreement.

All 20 archives and all 263 member instances source-rebuilt
byte-identically. All 72 G3 objects recompiled identically.
Actual MD inventory retains 568 definitions, 563 generated rows,
64 profile states and six unchanged generated tables.
Two retained-evidence audits reproduce semantic and rebase manifests.
The audits revalidate existing execution records, not another full
guest run.

Natural nested split-store AC0-source collision and derived address
reachability still need qualification. Other metadata/fallback,
alias/interference, pair operands, exceptional RTL and G2/G5-G7
remain open. No full cross-CPU sweep, measured RAM/speed claim,
production install or commit. DAS size deferred.
source_complete=false, deployment_ready=false.

Private candidate: HOME/tmp/gcc-task-g5-volatile-array-v188.nLJBW3G3/prefix-v188a.
Original source: before-v188-expr.c in the same evidence root.
Final manifest: PDP6-GCC-PACKED-VOLATILE-ARRAY-FINAL-20261205-V188A.json.
SHA256: eb1e17d9a49d821844ac8576ae18f08fdbef7f8b77111a2664e30795a1e95e4e.
