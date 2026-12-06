# GCC PDP-6 scalar domain and named record array repair (G5a1, v172a)

## Defect and repair

A native short member array in a named record begins in the right
half of a word. Old direct dynamic access selects the preceding
member; pointer-derived and constant-index access select the
correct field. Minimal independent witness: observed 01234,
expected 1 on AAP and SIMH. The initial wider native71/base
regression fails at O0/O1/O2/Os. Old assembly starts at
POINT 18,r,17 and adds a word after indexing, losing the initial
right-half selector.

The shared pdp10_native_ref_address walker previously rejects
local non-indexed-record paths. Allow a named word-addressed
record with a dynamic member subscript to use the declared
coordinate walk. Existing ordinary-record, width, packing and
field-alignment guards remain; local constant-only and indirect
single-index paths retain their existing handling. New direct
read uses POINT 18,r+1,35. Only pdp10.c changed; no new MD rule,
assembler change or compensating late store adjustment.

Old cc1: 7997107ae1d4d161a25bcc6c2ec7632a0b9ec13c4f893daf3a52c84c8151cec2.
New cc1: 62b520292fc1c418723901700f0093704da26da89ed5f328763b1434239931f8.
Old backend source: 7c1dfe7af5a3a6f2cd404fb583081095b80dc21adbe573f1fc0948c7adf6eb0f.
New backend source: 64e9c85e6084b732bca45af8e4ed053ea04c84245665b86e0f8c07914802ba07.

## Qualification

104 candidate exact image/map links, 208 AAP/SIMH runs PASS.
New scalar, minimal and v138 fixtures: both architectures,
both ABIs, O0/O1/O2/Os; seven adjacent stack, member, packed
union, narrowing and extraction fixtures at O2/Os.
Independent DOBJ replay; final RTL and assembly hashes retained.
Two audit-only passes reproduce the result manifest. Two old
focused negative and two separate new focused positive checks.
Initial wider v172 harness shared RTL dump paths; final v172a
isolates compilation in each case directory. No initial failed
matrix counted as a pass.

All 220 libgcc and 43 optional members rebuilt from source
using the new compiler and original recipes. All 20 archive
hashes and all 263 member bytes/offsets match v164 exactly.
G4 member-level evidence retained by byte identity, not a claim
that every previous compiler-generated caller is unchanged.
Compiler-wide G1-G3 source, driver and emitted corpus rebase
is pending. General scalar predicate, standalone-store pricing
and other G5 operand domains are not closed by this repair.
No measured speed/RAM comparison. G2 parent and G5-G7 remain
open. DAS size deferred; no production installation or commit.
source_complete=false, deployment_ready=false.

Replay tools:
  test-gcc-pdp6-scalar-domain-v172a.py
  audit-gcc-pdp6-runtime-build-v172a.py

Evidence: HOME/tmp/gcc-task-g5-scalar-v172.hmeqK0bG.
Candidate: prefix-v172a.
Manifests: PDP6-GCC-SCALAR-DOMAIN-20261205-V172A.json,
PDP6-GCC-RUNTIME-BUILD-REBASE-20261205-V172A.json,
PDP6-GCC-SCALAR-DOMAIN-REPAIR-20261205-V172A.json.
Repair manifest SHA256: fe8c547af8712f2a3c3c3ca5aba521cd8a8253390bb68f12c001861e1d7a22d0.
