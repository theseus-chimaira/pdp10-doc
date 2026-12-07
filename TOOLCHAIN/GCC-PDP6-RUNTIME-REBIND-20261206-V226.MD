# PDP-6 GCC runtime and emitted inventory rebind (G5, v226)

## Current subject

Unchanged v225 cc1 with corrected Type 166 narrow unsigned FP
conversion. Use retained V5 host tools and original recipe/header
identities. Rebuild all 20 archives: 16 optional archives, 220
libgcc members and four libgcc archives are byte-identical to the
qualified v221 artifacts (263 member instances total). All 72
G3 compiler objects are identical. Four driver profiles select
the correct private tools and architecture/ABI archives.
No changed archive or G3 object requires a guest rerun.

## Natural and floating grids

Recompile all 924 main and supplementary natural configurations
with their original flags and include profiles. Every source and
assembly matches its v220b identity. Validate retained DOBJ, DXR,
map, extraction and both guest logs against the v221 replay.
Recompile 300 F77/F115 translation units across 126 cells; all
assemblies, retained root objects, images, maps and guest reports
match. All 2100 previous dual-model guest results remain bound;
no new guest execution is needed. No claim of fresh producer traces.
The first natural audit failed before compiling because a snapshot
path was a string rather than Path. The next stopped at the legacy
supplementary manifests without an expected field; use their original
explicit (0,0) oracle, confirmed in the three original harnesses.
The final complete 924-cell replay passes. No compiler defect implied.

## Revised emitted-form ledger

Recompile and independently assemble/trace all 14 eligible v116 hook
objects. All 14 assemblies change. The 56 former opcode 0145
instances are now FADR. Reject the old erroneous immediate forms.
Inspect actual instruction adjacency, register identity and SF
literal RH18 relocation to a zero noninstruction word; DF uses the
cleared low result AC. All 56 occurrences match the v225 sequence
contract. The linked/runtime inventory stays unchanged; the unlinked
hook domain changes. No generic normalized operand price is inferred
for the nonnormalized conversion sequence. The shared FADR AC1/AC
shape has 24 conversion occurrences and 36 linked/runtime occurrences;
only its conversion context is qualified by v225. Ordinary FP join
still pending. Three other forms are exclusively conversion shapes.

| State | Forms |
| --- | ---: |
| Retained v217 bounded policies | 2141 |
| v224 integer bounded policies | 92 |
| v225 conversion-only sequence policies | 3 |
| Pending ordinary FP forms | 18 |
| Total | 2254 |

Two erroneous 145 immediate forms removed, three new FADR forms added.
Two independent assembly/trace and ledger runs give bit-identical
reports. Current 2236/2254 have bounded policies within their respective
finite contexts; this is not full source/architectural acceptance.

## Remaining work

24 synthetic controls, 96 observer cells and current producer traces
need explicit v225 rebind. Additional tool operation for synthetic
controls was not executed (tool rejected request); no partial evidence
promoted. Complete the 18 ordinary FP forms and finite supported
source/policy coverage. G2/G5-G7 remain open. No new compiler changes,
production installation or full cross-CPU sweep. Concurrent DAS and
DSH source changes remain separate: retained exact V5 host snapshots,
not current-source acceptance. No native DAS qualification implied.
source_complete=false, deployment_ready=false.

## Reproduction

Work: HOME/tmp/gcc-runtime-v226.jozRGMB9; prefix:
HOME/tmp/gcc-floating-join-v225.zEfwlFQc/prefix-v225. Original build:
HOME/tmp/gcc-task-pointer-wrap-v142d.cFmaKNjs/build-v142d/gcc.
Candidate build: prefix parent/build-v225/gcc. Registered scripts:
tools/recheck-gcc-pdp6-runtime-v226.py
tools/audit-gcc-pdp6-natural-rebind-v226.py
tools/audit-gcc-pdp6-floating-grid-v226.py
tools/audit-gcc-pdp6-form-rebind-v226.py
Runtime: runtime-v226; natural: natural-r3-v226; floating:
floating-v226; inventory: forms-v226 and forms-repeat-v226.
Final manifest: PDP6-GCC-RUNTIME-REBIND-FINAL-20261206-V226.json.
SHA256: 651eee63167c01659740ec5328489636f93009b8fa61e3aa3af88277f184f032.
