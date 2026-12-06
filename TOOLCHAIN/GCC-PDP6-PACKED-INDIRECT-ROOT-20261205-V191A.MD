# GCC PDP-6 packed subobjects of indirect and parameter roots (G5a3d5h, v191a)

## Defect and repair

V190a accepted named word-addressed enclosing aggregates, but
the packed coordinate walker still excluded scalar subobjects
of word-addressed indirect roots and ordinary memory-home record
parameters. The dynamic stride guard likewise excluded non-pair
indirect and parameter roots. Generic lowering could reach the
late split-store helper and reread the containing word instead
of returning the value of a volatile assignment.

Two natural regressions reproduce the problem on both PDP-6
models. gcc-pdp6-packed-indirect-root-v191.c fails with exit 1,
fail_id 1 at O0/O2/Os. gcc-pdp6-packed-word-stride-v191.c fails
with exit 1, fail_id 3 at O2. These failure markers respectively
identify the indirect assignment/readback and volatile by-value
parameter assignment checks.

Changes are confined to expr.c. Admit word-addressed record and
union indirect roots and scalar memory-home parameter roots in
pdp10_packed_decl_ref; retain the packed path, physical layout,
local-address and parameter memory-home checks. For noncontinuous
word-addressed roots, require word-multiple dynamic strides and
use word displacement rather than byte displacement. Admit the
corresponding scalar volatile access shapes in
pdp10_packed_access_ref. pdp10_indirect_packed_scalar now uses
physical word slices for word-addressed indirect roots and for
dynamic word-addressed parameter roots as well as named roots.
The indirect pointer is evaluated once per access. The existing
continuous-record byte-coordinate path remains distinct.
No new ABI, runtime helper, MD definition or late scratch fix.

## Qualification

428 candidate independently reconstructed exact image/map links,
856 AAP/SIMH guest executions pass. All 396 prior caller assembly
hashes match. The 32 new configurations cover both architectures
and integer ABIs, O0/O1/O2/Os. The two fixtures exercise a
stack-held enclosing pointer, indexed enclosing records, dynamic
member arrays, volatile and nonvolatile by-value parameters,
postincrement evaluated once, assignment results, boundary word
values, neighboring fields and preservation of the caller's
original record. Four old control links and eight guest results
reproduce the expected failure markers.

The four old traced configurations contain 51 field-emitter
calls, 22 late split-store calls and 11 AC0-source stores.
The 32 new traced configurations contain 368 field-emitter calls,
no late split-store calls and no derived or reconstructed field
addresses. Normal and traced assembly agree. These counts do not
establish that other legal RTL producers cannot reach the late
helper or collide with AC0.

All 20 archives and all 263 member instances source-rebuilt
byte-identically; all 72 G3 objects recompiled identically.
Actual MD inventory retains 568 definitions, 563 generated rows,
64 profile states and six unchanged generated tables.
Two retained-evidence audits reproduce each semantic and rebase
manifest byte-for-byte; these are not additional guest executions.

The original synthetic nested-memory AC0-source collision and
derived-address reachability remain open, as do remaining
metadata/fallback, general alias/interference, pair operands,
exceptional RTL and G2/G5-G7. New union-root acceptance has not
been independently exercised across every indirect/parameter
union layout; no blanket completeness claim. No full cross-CPU
sweep, measured RAM/speed claim, production install or commit.
DAS size deferred.
source_complete=false, deployment_ready=false.

Private candidate: HOME/tmp/gcc-task-g5-indirect-root-v191.xJho5gAd/prefix-v191a.
Original source: before-v191-expr.c in the same evidence root.
Final manifest: PDP6-GCC-PACKED-INDIRECT-ROOT-FINAL-20261205-V191A.json.
SHA256: 0c8a9b71af336ef7cd0b0ba7e58e3150759442a00d67b6b38cc6a78ec8ec18e6.
