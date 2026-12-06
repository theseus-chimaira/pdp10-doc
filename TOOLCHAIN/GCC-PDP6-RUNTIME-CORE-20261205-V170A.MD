# GCC PDP-6 core runtime semantics (G4c3b1, v170a)

## Scope and evidence

All remaining core libc members in native71 and raw72 and the
native-only C-locale member have direct caller evidence from
the exact v164/v166 runtime inventory. The v169 cumulative
coverage ledger is extended, not replaced. Each claimed export
has an actual caller relocation and its exact archive provider
is selected. The independent DOBJ oracle reconstructs complete
DXR headers, images, load bitmaps and symbol maps. Every image
passes on AAP and SIMH PDP-6. Fixture abort is failure support,
not substituted library functionality.

| Test family | Linked configurations |
|---|---:|
| Memory alignment/overlap/guards (v58) | 12 |
| Large BLT transfers and guards | 12 |
| String copy, concatenation and tokenization (v31) | 12 |
| Extended memory/string copy regression | 12 |
| Packed-byte C API | 12 |
| Packed-byte assembly widths | 4 |
| Independent string search/comparison (v170a) | 4 |
| Exhaustive C-locale classification | 6 |
| Total | 74 |

148 guest results. Base and PDP-6 caller profiles and both
integer ABIs, except ctype native71 only. O0/O2/Os C callers
except new search at O2, and assembly byte-width tests once
per profile. Ctype uses the KCC freestanding prototype header,
since the selected GCC include directory has no ctype.h;
actual provider remains the GCC-owned native ctype archive.
Header hashes are bound.

The new string fixture independently checks strlen, strstr,
strspn, strcspn, strpbrk, strchr, strrchr, strcmp and strncmp.
Five haystack lengths (0,1,4,7,17), four needle lengths
(0,1,4,7), three pattern variants and all 16 alignment pairs
give 960 combinations per profile, 7680 guest combinations.
Nine-bit high character values, empty strings, absent matches,
first/last occurrences and comparison limits are covered.

The initial v170 full Cartesian search sweep was stopped due
to simulator wall-time cost; it was not a completed passing
matrix and is not included in the qualification. v170a uses
the bounded witness selection above. 42 completed non-search
cells were retained from the initial run and independently
validated; 32 final cells were newly executed. No incomplete
cell or oversized search result is counted.

All 74 final images/maps and 148 guest result logs are checked
again in two audit-only passes. Both manifests are identical to
the final execution manifest. This is not a second full guest
execution matrix.

## Cumulative status

25 additional member instances (13 distinct object identities)
accounted for; all exports of native/raw core libc and native
ctype are covered. Cumulative 248/263 member instances and
135/150 distinct identities have dispositions (execution,
structural validation or explicit compatibility exclusion).
Remaining 15 instances (15 distinct objects): native/raw heap,
math and errno, stdio v1/v2/v3 and native DAIMOS console adapter.
G4 remains open until these contracts are reconciled. G2 parent,
G5-G7 remain open.

No implementation changes, clean bootstrap, production install
or commit. Bounded execution evidence, not all-input or timing
proof. DAS size optimization deferred.
source_complete=false, deployment_ready=false.

Replay:
  tools/test-gcc-pdp6-runtime-core-v170a.py
  --git-root HOME/git
  --prefix HOME/tmp/gcc-task-g3-darc-index-v163.cOw3KFE6/prefix-v163
  --work NEW_DIRECTORY --output NEW_MANIFEST
Audit existing work with --audit and new output path.

Evidence: HOME/tmp/gcc-task-g4-core-v170.bkryrf6v.
Manifest: PDP6-GCC-RUNTIME-CORE-20261205-V170A.json.
SHA256: a59614196234308a1e0698e6cc9565c0888f7e3b9f4bc9eb8cdf0ea19f0f7cad.
