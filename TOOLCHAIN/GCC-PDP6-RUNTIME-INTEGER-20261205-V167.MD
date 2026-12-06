# GCC PDP-6 runtime integer semantics (G4c1, v167)

## Exact execution evidence

The v166 dependency and v164 source-build inventories bind the
actual four libgcc archives and two core libc ABI variants.
The test exercises 24 integer exports per architecture/ABI
profile, directly calling the selected member through an
assembly ABI oracle. All four archive variants execute on PDP-6
AAP and SIMH; the base variant is portable code, not a test of
later hardware. Every result word, AC10 through AC16 (octal)
and stack pointer is checked after each call. Every batch uses
the actual archive member, independently reconstructed DOBJ
extraction, section layout, complete image and symbol map.

| Archive | Direct member instances | Links | Guest oracle calls |
|---|---:|---:|---:|
| Base native71 | 21 | 33 | 5168 |
| PDP-6 native71 | 21 | 33 | 5168 |
| Base raw72 | 21 | 62 | 11508 |
| PDP-6 raw72 | 21 | 62 | 11508 |
| Total | 84 | 190 | 33352 |

380 guest executions, 96 helper profiles, 44 distinct directly
exercised object identities. The native71 integer vectors reuse
the established v30 oracles and add deterministic division and
representable checked-arithmetic cases. The raw72 domain reuses
v36 division/remainder and v38 arithmetic/checked/shift vectors.
Checked 36-bit results include boundary and seeded random cases.
All vector sets are split into batches of at most 128, without
dropping vectors. Signed division excludes zero and minimum/-1
where required by the supported domain. The existing raw72
direct-helper zero-divisor cases are retained.

The initial v167 native71 unsigned divider oracle incorrectly
expected the signed low-limb sign copy. The source contract in
libgcc1.s and independent v59m test specify unsigned low35 with
the sign-copy bit clear. Corrected unsigned input/output encoding
and reran the entire matrix. No runtime defect was established
by those initial failures. The passing run is check-r2-v167.

## Current coverage and limitations

A separate audit regenerates every oracle source, checks artifact
hashes, independently replays all 190 complete DXR headers, images,
load bitmaps and symbol maps, and verifies all 380 retained guest
results. Two independent audits produce identical manifests.
This is a repeat audit of the same execution evidence, not a
second complete execution matrix.

The ledger assigns a direct-exercise status to all 263 member
instances, preserving the exact tested exports. 84 instances
(44 byte identities) directly tested; 179 instances (106 other
byte identities) not directly exercised by v167. This is not a
claim that the remaining members lack historical evidence.
Transitive selection does not imply execution of the selected
body. No exhaustive path or all-input proof. Checked-overflow
terminal paths, signed/unsigned floating conversion, floating
arithmetic, local table/data semantics, compatibility/no-op
members, core libc and optional archives remain to reconcile.
G4c2 should qualify floating and conversion helpers next,
including F-phase historical evidence and exact current images.

No compiler/runtime/assembler/linker implementation changes.
DAS size deferred. No production install or commit.
G2 parent and G5-G7 remain open.
source_complete=false, deployment_ready=false.

Replay:
  tools/test-gcc-pdp6-runtime-integer-v167.py
  --git-root HOME/git
  --prefix HOME/tmp/gcc-task-g3-darc-index-v163.cOw3KFE6/prefix-v163
  --work NEW_DIRECTORY --output NEW_MANIFEST

Evidence: HOME/tmp/gcc-task-g4-integer-v167.gE1LCmQ8.
Replay: PDP6-GCC-RUNTIME-INTEGER-REPLAY-20261205-V167.json.
Ledger: PDP6-GCC-RUNTIME-INTEGER-REBASE-20261205-V167.json.
SHA256: 4593fff8bc6493989a4a97ad2c910162ece8772949042cd6125b7758930b8552.
