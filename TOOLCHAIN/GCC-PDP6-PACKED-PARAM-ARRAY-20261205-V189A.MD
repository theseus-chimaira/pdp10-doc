# GCC PDP-6 dynamic packed parameter subobjects (G5a3d5f, v189a)

## Defect and repair

The v188a packed coordinate walker excluded dynamic subscripts
of memory-home continuous-record parameters. Generic lowering
used a six-byte element stride as a six-word displacement, and
late output split the field using only the field-local position.
The new gcc-pdp6-packed-param-array-v189.c fails with exit 1,
fail_id 3, at PDP-6 O0/O2/Os on both AAP and SIMH.

Remove the constant-subscript restriction from the existing
PARM_DECL acceptance in pdp10_packed_decl_ref (expr.c).
The existing proof still requires local addressing, a memory
home, continuous-record layout and scalar width at most 36 bits.
The existing coordinate walker rejects unsupported dynamic strides;
the indirect packed scalar helper constructs the byte pointer and
applies byte displacement before splitting physical accesses.
No new pair, register aggregate or extended-address support.
No new runtime helper, ABI, MD definition or output workaround.

## Qualification

380 candidate exact independent image/map links and 760 guest
runs pass. 364 historical caller assembly hashes match. The
16 new cells exercise both architectures and integer ABIs at
O0/O1/O2/Os. The new fixture checks dynamic member-array
indices, volatile and nonvolatile by-value parameters, a
postincrement evaluated once, assignment results, neighbor fields
and preservation of the caller's original record.

Three old control links and six guest results reproduce the
original failure marker. The old three traced configurations
contain 38 emitter calls, 12 late split calls and six AC0-source
stores. The 16 new configurations contain 172 emitter calls,
zero late split calls and no reconstructed or derived addresses.
Normal and traced assembly match.

All 20 archives and all 263 member instances source-rebuilt
byte-identically. All 72 G3 objects recompiled identically.
Actual MD inventory retains 568 definitions, 563 generated rows,
64 profile states and six unchanged generated tables.
Two retained-evidence audits reproduce semantic and rebase manifests.
These audits do not rerun guest execution.

Natural nested split-store AC0-source collision and derived address
reachability remain open; the synthetic collision is not globally
repaired by this change. Remaining metadata/fallback, alias,
pair operands, exceptional RTL and G2/G5-G7 open.
No full cross-CPU sweep, measured RAM/speed claim, production
installation or commit. DAS size deferred.
source_complete=false, deployment_ready=false.

Private candidate: HOME/tmp/gcc-task-g5-param-array-v189.cDz1WP8S/prefix-v189a.
Original source: before-v189-expr.c in the same evidence root.
Final manifest: PDP6-GCC-PACKED-PARAM-ARRAY-FINAL-20261205-V189A.json.
SHA256: c60f4b95d118ec20aa730e31fa3a22bb0750a31dd729c8b6e979c358149560b3.
