# GCC PDP-6 volatile and memory-home D-format pairs (G5a3d5m, v196a)

## Defect and repair

The v195b mixed-stride D-format fix did not admit volatile named
or word-addressed indirect pair fields, or memory-home parameter
pairs. Two natural regressions reproduce failures in the original
compiler. gcc-pdp6-packed-volatile-pair-v196.c fails exit 1,
fail_id 3; gcc-pdp6-packed-param-pair-v196.c fails exit 1,
fail_id 2, at O0/O2/Os on both PDP-6 models.

Changes are confined to expr.c. Admit DFmode pairs to the existing
memory-home parameter and volatile continuous/word-addressed root
guards, retaining local-address, actual memory-home, physical
coordinate and stride checks. Preserve volatility on fresh MEM
copies at the static pair store and both static pair load consumers,
not just SCmode. Dynamic lowering already propagates the flag to
its physical slices. Other newly admitted pair modes remain
excluded. No new runtime helper, ABI, MD definition or late
scratch workaround.

An initial source edit assertion found two identical load consumers
rather than one and stopped before writing the source. Both consumers
are handled by the final change.

## Qualification

572 candidate exact independent image/map links and 1144 AAP/SIMH
guest results pass. All 540 historical assembly identities match.
32 new configurations, both architectures/ABIs and O0/O1/O2/Os.
Six old negative control links and twelve guest results reproduce
the original two failure markers.

The volatile fixture uses the existing 24-word representation
oracle with a volatile enclosing array and volatile indirect pointer.
It verifies the complete layout after each update, including adjacent
fields and unselected elements. The parameter fixture checks
nonvolatile and volatile by-value enclosing records, dynamic
indices, postincrement exactly once, five finite double values,
guard fields, assignment results and preservation of the caller.
All 16 volatile raw-word configurations pass.

Twenty static final RTL function checks across the four O2
architecture/ABI profiles bind MEM/v:SI occurrences: put eight,
get four, indirect eight, plain parameter zero, qualified parameter
twelve. These are counts of static RTL references, not dynamic bus
transactions or a proof of minimum memory accesses. The existing
pair helper processes two limbs separately: a crossing pair can
read or update its middle physical word twice. Optimization of this
path and exact volatile physical access semantics remain open.

Six old traces contain 24 field-emitter calls, and 32 new traces
contain 128. Neither cohort enters the late split helper or
derived/nested reconstruction. Normal and traced assembly agree.
The dynamic physical-slice lowering also emits ordinary word
operations outside the traced helper.

All 20 archives and all 263 member instances source-rebuilt
byte-identically; 72 G3 objects recompiled identically. Actual
MD inventory retains 568 definitions, 563 generated rows, 64
profile states and six unchanged generated tables. Two retained
audits reproduce semantic and rebase manifests byte-for-byte.
They do not rerun guest execution.

## Remaining scope

Mixed-stride SCmode, other pair layouts, shared middle-word
access minimization, natural nested-memory AC0 interference and
derived-address reachability remain open. Constant-coordinate
volatile propagation is changed consistently, but the new
fixtures focus on dynamic accesses; no exhaustive qualification
of all static volatile layouts is claimed. Remaining scalar
metadata, frame fallback, alias/interference, exceptional RTL
and G2/G5-G7 open. No full cross-CPU sweep, measured RAM/speed
claim, production install or commit. DAS size deferred.
source_complete=false, deployment_ready=false.

Private candidate: HOME/tmp/gcc-task-g5-volatile-pair-v196.RCR84OqQ/prefix-v196a.
Original source: before-v196-expr.c in the same evidence root.
Final manifest: PDP6-GCC-PACKED-VOLATILE-PAIR-FINAL-20261206-V196A.json.
SHA256: 04f8eb4beb5fc46909ad7fcdbce5437fcc2748104cd652c369f27b89bcce1342.
