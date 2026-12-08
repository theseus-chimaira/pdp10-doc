# DSH shared glob scratch and streaming alias masks (V99)

Private V98-derived compact minimal shell. C-only changes, exact V98
executor object reproduced before replacement. Existing native helpers
unchanged. No kernel ABI, language limits, stack reserve or production
source integration change.

## Lifetime and representation

The existing 48-word transient input/RUN union gains a typed glob view:
path/dirent union, then stat/name-next union. These fields fit the same
allocation. Compile-time checks verify union extent, DIRREAD extent,
name offset zero and contiguous native counted name layout. The
private linker generates the extended header and recompiles the main
TU with it; the defining object is byte-identical to the previous main.

Glob walking cannot execute another shell command. The only data that
must survive recursive calls are the copied directory prefix, original
pattern and quote mask, positions and open descriptor. Copy the passed
prefix into the local directory object before touching shared scratch.
Path, STAT output, DIRREAD output, decoded name and joined next prefix
are consumed before recursion or the next iteration. Parent resumes
with a fresh DIRREAD. STAT path and output remain disjoint. The
synchronous native syscalls and existing heap/argv helpers do not call
back into evaluation. No new static allocation or heap staging.

Alias expansion returns its inserted-word count (zero for no alias,
negative on failure). Do not shift the original mask array. Glob walks
inserted alias words with a null mask, then streams original masks,
skipping only the original command's mask. The native mask-test entry
already accepts null. Preserve expansion ordering, quote semantics,
unmatched patterns, nonrecursive aliases, argument bounds and
substitution evaluated exactly once. Fixed 48 mask words remain; this
is not sparse mask storage or removal of the expansion frame.

RUN path and argv are canonical bounded plain counted records. Reuse
the common append-record routine after checking the path length <=64,
which all DSH path callers already require. Preserve the 192-word RUN
limit, 48-word short scratch and exact wide allocation. No new copy
of argv staging or claim that wide RUN and argv storage are merged.

| Private minimal | V98 | V99 |
|---|---:|---:|
| Executor TEXT | 4969 | 4895 |
| Executor DATA/BSS | 7/7 | 7/7 |
| Resident image octal | 016752 | 016640 |
| Resident BSS octal | 003403 | 003403 |
| Parser window | 1578 | 1578 |
| Local glob-walk frame (GCC) | 79 | 22 |
| Local expand-node-argv frame (GCC) | 67 | 67 |
| Initial VM words | 10493 | 10419 |

Net -74 initial, deficit179 to10240. Glob walker local frame -57 per
active recursion, measured from compiler prologue. Not a complete
stack high-water or rounded VM measurement. Standard profile and full
native KCC compact shell still require qualification.

## Qualification

Actual V98/V99 alias and glob routines plus existing native argv and
SIXBIT helpers, mock independent finite VFS, three wildcard levels,
multiple recursive siblings, invalid dirent length, terminal STAT
failure, literal quoted wildcard, unmatched suffix, alias prefix and
nonalias case, exact output order and fd/arena release. GCC/KCC
SIMH/AAP old/new 8/8 PASS. Whole-fixture AAP instruction counts:
GCC57845->56255 (-2.75%), KCC66365->64726 (-2.47%). These include
oracle and mocked syscall work, not whole-shell elapsed time.

Actual old/new RUN encoders differential fixture GCC/KCC SIMH PASS,
all tested partial capacities and guards, full 192-word admission
and overflow rejection. Initial extraction had duplicate typedef;
rename only reference typedef to fix fixture, no compiler defect.
Matched independent GCC AAP fixture1412005->1415611 (+0.255%).
Small measured cost accepted for code and glob frame savings. Native
RUN count/layout semantics unchanged; full-shell speed parity remains
an open qualification gate.

Full170/170 each on V91 GCC/KCC kernels, 340/340 total, CLEAN. Separate
real nested D6FS directory tests first12/13 each: fixture passed an
oversized DSH -C argument (>64 chars), yielding expected syntax error.
Corrected v99b uses separate simple commands on the same logical line;
no source/limit change. 13/13 each corrected, real three wildcard
levels, multiple alias words with quoted/unquoted suffix operands,
quote positions >31, cleanup, orderly HALT/CLEAN. All four final
candidate sessions observed PS12288 words (not peak). Both complete
overlay manifest pairs and all four original hashes reproduced.

Normal DXR 864db3025049a241319f0d907dc8a047e1c81ee46d7034b1768e9aa7631ae1bc
Normal bundle 0391901e0184ed9c1369bddf3e89f459af4bc7bf3e1aec4435cb3b19aa2684b5
STRIP DXR 28134e578313f41fe1f31a12eca65460902e8eae4ff54a20ff24d01d9419fdd9
STRIP bundle ce6fb809f97706540c875ee67fa4a3e415014cb427777455380f026498560a51

Testkit tests/experiments/daimos-dsh-executor-20261208-v99.c,
daimos-dsh-glob-scratch-20261208-v99.h/.c/.sh,
daimos-dsh-run-c-test-20261208-v99.sh,
daimos-dsh-scratch-link-20261208-v99.py,dsh-v99-replay-20261208,
probes/daimos-dsh-glob-scratch-20261208-v99b.txt. Evidence
HOME/tmp/dsh-scratch-v99.TXmJyG,dsh-scratch-link-v99.vz1h0ie5,
dlink-strip-dsh-v76.56q9u6it,dsh-glob-scratch-v99.TgQxs5,
dsh-run-c-test-v99.6Mw11T,dsh-v99-replay.z61t2zi2,
dlink-strip-dsh-v76.8r3csxsa,edcore-dsh-live-v4-gcc-off.2c0kUB,
kcc-off.zwk5OW (full),gcc-off.qmtVTK,kcc-off.lrWzvI (focused).
Unchanged production source; integrate the typed union consistently
across TUs. No installation or commit. Wider standard/tape/pressure,
maximum runtime RAM and compact native KCC shell still open.
