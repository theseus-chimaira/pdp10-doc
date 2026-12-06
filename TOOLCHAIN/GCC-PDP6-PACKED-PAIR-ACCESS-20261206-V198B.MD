# PDP-6 GCC shared-word packed pair accesses (v198b)

## Repair

The previous implementation lowered a crossing 72-bit floating field
as two independent 36-bit slices. A volatile load therefore read its
middle physical word twice, and a store performed two preserving
updates to that word. This also generated unnecessary instructions.

The common expr.c pair helper now reads the first two physical words
once, reads a third only for a nonzero residual position, and assembles
both result limbs from the same middle word. Stores preserve only the
boundary words; they construct and overwrite the complete middle word.
Aligned pairs access exactly two words. Source limbs are captured
before any destination write. The original DFmode and SCmode admission
guards remain unchanged, and no new ABI or runtime helper is added.

## Qualification

The new gcc-pdp6-packed-pair-access-v198.c oracle covers all four byte
positions in a 99-bit record, constant and variable coordinates,
volatile direct and indirect roots, assignment results, postincrement,
self-assignment, neighboring-field copies and exact physical words.
It uses finite D-format values including a nonzero low limb.

- 16 new configurations and 76 changed historical configurations,
  all passing on AAP and SIMH. 544 historical assembly identities
  unchanged; 1088 previous guest results retained with verified
  source, tool, archive, assembly, object, image, map and log hashes.
- Four v197b O2 controls pass ordinary RAM semantics but reproduce
  duplicate fixed middle-word references. 32 old and 32 new fixed
  function checks confirm the exact addresses and volatile final RTL
  references. Crossing accessors now reference three words instead
  of four; aligned accessors still reference two.
- Two existing SCmode regression fixtures: 32 additional configurations,
  64 fresh guest PASS results. The SCmode admission domain is not
  extended and no new complex-type fixture is introduced.
- Total candidate coverage: 668 configurations, 248 fresh guest
  executions and 1088 retained results. Eight old-control guest
  executions additionally pass their expected RAM oracle.
- All 20 runtime archives (263 member instances) rebuilt identically.
  72 G3 objects and six generated tables remain byte-identical.

## Code size

In the same new O2 linked regression image, for both integer ABIs:

| Architecture | Old TEXT words | New TEXT words | Difference |
| --- | ---: | ---: | ---: |
| base | 1302 | 1248 | -54 |
| pdp6 | 1280 | 1219 | -61 |

DATA (12 words) and BSS (542 words) remain unchanged. AAP guest
instruction counts for PDP-6 decrease from 1788821 to 1785233.
These are whole-fixture results, not measured physical timings.
The static fixed-word checks are not a physical bus trace.

## Evidence and boundary

Candidate: HOME/tmp/gcc-packed-pair-v198.FRBL3kd1/prefix-v198b.
Manifest: pdp10-testkit/manifests/PDP6-GCC-PACKED-PAIR-ACCESS-FINAL-20261206-V198B.json.
SHA256: a6fe77351739decf3aa9084091aaf4a3f9462d0eccd9fe35f9b7767ba18f7188.

Mixed-stride SCmode and other unqualified pair layouts, dynamic
volatile bus-level qualification, natural AC0 interference and
derived-address reachability remain open, together with G2/G5-G7.
No production installation, commit, physical timing claim or full
cross-CPU sweep. source_complete=false, deployment_ready=false.
