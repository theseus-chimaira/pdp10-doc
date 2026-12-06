# GCC PDP-6 compiler evidence rebase after named record repair (G5a2, v173)

The v172a repaired compiler is selected in its private prefix.
The v142d, v163, v171a and v172a manifests remain immutable.
No compiler or target runtime implementation change in v173.

## MD and producer identities

Regenerate the v122 MD inventory using the actual corrected cc1
and GDB profile witnesses. All 568 definitions, 563 generated rows,
64 profile states and 77 context atoms match v142d; no unresolved
profile atoms. The only inventory changes are cc1 and pdp10.c
hashes. All six regenerated code/output/recognizer/expander/
peephole/optab tables match their previous bytes. The 577 output
paths and 104 reviewed lowering root identities are preserved,
not an assertion that all C producer semantics are complete.
The exact backend delta is verified against the saved source:
the comment and eligibility guard of pdp10_native_ref_address.
No other backend change accepted.

## G3 corpus rebase

Recompile the exact 72 configurations of the v163 G3 corpus
with the selected v172a compiler. 60 objects unchanged; all 12
changed objects belong to pdp10-byte-pointer-torture-v1.c.
The five other fixtures are byte-identical across their profiles.
All new objects independently parsed, with ABI, imports, export
names/sections and relocation form domain checked. Export offsets
may legitimately change. 48 distinct object identities remain.
Total relocations: 7068 -> 7004; local RH18 6984 -> 6920,
symbol RH18 84 unchanged. No new relocation form; no paired sites.

The 12 changed objects are actually linked at base 01000 with the
appropriate native71/raw72 archive profile and fixture CRT/abort.
Complete DXR images and symbol maps independently reconstructed.
24 guest executions on AAP/SIMH pass with exit and fail_id zero.
Old unchanged object evidence is retained by byte identity.
No fresh execution of every historical G2 or G3 fixture.

Aggregate stored TEXT/DATA/BSS words over the 72 configurations
(old -> new): 31768 -> 30796, 36 -> 36,
6456 -> 6456. These are sums across independent
configurations, not a simultaneous RAM requirement or modeled
speed result.

G3 tool/source identities, actual selected DAS and DLINK, and
all 20 runtime archive hashes verified. The v172a runtime rebuild
binds unchanged member bytes to the new compiler; historical
G4 execution remains member-level evidence. Caller-level coverage
outside the bounded G3 corpus is not silently rebased.
Two audit-only passes reproduce the manifest exactly. Omitted
definition, stale compiler and altered profile controls reject.
Initial ad hoc changed-object replay needed the testkit tools
module search path; the registered standalone runner imports
its helpers from the tools directory. No production defect from
that harness error.

## Status

G1 MD and G3 bounded corpus identities reconciled. Existing
G2 lowering identities retained; parent G2 semantic closure
remains open. General scalar MEM predicate and standalone-store
pricing, alias/interference, pair operands, exceptional RTL
and remaining cost hooks remain open in G5. G6/G7 open.
No full historical guest replay, physical hardware tests, clean
bootstrap, deployment or commit. DAS size deferred.
source_complete=false, deployment_ready=false.

Replay with tools/rebase-gcc-pdp6-scalar-domain-v173.py:
  --git-root HOME/git
  --prefix HOME/tmp/gcc-task-g5-scalar-v172.hmeqK0bG/prefix-v172a
  --build-gcc HOME/tmp/gcc-task-g5-scalar-v172.hmeqK0bG/build-v172a/gcc
  --old-source HOME/tmp/gcc-task-g5-scalar-v172.hmeqK0bG/pdp10-before-v172.c
  --old-g3-work HOME/tmp/gcc-task-g3-darc-index-v163.cOw3KFE6
  --work NEW_DIRECTORY --output NEW_MANIFEST
Use --audit with existing evidence directory for retained validation.

Evidence: HOME/tmp/gcc-task-g5-rebase-v173.0gIYadBB.
Manifests: PDP6-GCC-MD-INVENTORY-20261205-V173.json,
PDP6-GCC-SCALAR-DOMAIN-REBASE-20261205-V173.json.
Rebase SHA256: 116108f693ac36e29cc6525ba95ff5e4dcc8ec6d199a717f8ea7937d596676e0.
