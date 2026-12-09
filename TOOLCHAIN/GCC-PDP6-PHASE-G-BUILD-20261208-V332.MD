# PDP-6 GCC Phase G runtime build provenance v332

2026-12-08. Installed v322/release v325 unchanged. All 20 actual
installed archives reproduce byte-for-byte, with identified build
inputs for all 263 member instances. Current-source deployment is
not yet reconciled; do not confuse installed provenance with current
compiler output identity for every optional library.

## libgcc

Replay the 220 recorded member recipes against the current sources,
installed compiler and retained generated headers of the v322 build.
Independently assemble every member and archive the complete sets
in original order. All four archive hashes match the installation:
56 base/native71, 56 PDP-6/native71, 54 base/raw72 and 54 PDP-6/raw72
members. The retained old build directory's native71 archive copies
were stale (162-word divider instead of repaired 166-word divider).
Fresh replay includes the actual current repair and exactly reproduces
the installed archive. No target defect or make dependency defect
inferred merely from the stale retained build artifacts.

## Optional archives

Build all 16 freestanding archives with the canonical current GCC/KCC
recipes. Six are already byte-identical to their installed versions.
Reproduce the two older common libc archives with the pre-D/E memory
sources from KCC a4d8d2b29e1b434aad79fd960d6cb2b57329bd02 and current
unchanged members. Reproduce the two installed heap and six stdio
archives with the saved pre-v325 compiler (cc1 SHA256
58d7d66b6c749b31f87ebd2453e8f2d4f1c0f4735a30b360d3817fb8d21dd8e0).
Recover the historical v1/v2/v3 formatter sources from Git; all eight
C archive replays are byte-identical to the installed archives. The
current source/build inputs are hash-bound, as are historical sources
and the preserved compiler/driver. This accounts for every installed
archive without replacing the installation.

| Current candidate | Installed TEXT words | Rebuilt TEXT words |
| --- | ---: | ---: |
| Native71 libc | 886 | 857 |
| Raw72 libc | 770 | 741 |
| Native71 heap | 285 | 301 |
| Raw72 heap | 283 | 301 |
| STDIO v1 (each ABI) | 894 | 962 |
| STDIO v2 (each ABI) | 928 | 996 |
| STDIO v3 (each ABI) | 1786 | 1972 |

The 29-word libc improvement is the previously qualified D/E source
optimization, not a new compiler optimization. The installed GCC
and KCC common native libc archives are identical and still use the
older source. The current heap and stdio candidates grow; retain the
smaller installed archives pending G5 quality work.

## Current common libc candidate qualification

Relink all 74 v330 GCC core configurations using the same verified
caller objects, actual candidate native/raw72 archives and installed
other archives. Independently reconstruct both baseline and candidate
images/maps and verify providers. Run all 52 changed images on both
models; retain 22 identical-image results with verified baseline logs.
All pass. Linked resident words aggregate 87220 -> 86392; AAP steps
67417342 -> 67025746. In 36 cells both measures decrease; no cell grows
or needs more AAP steps. These aggregates are test-population totals,
not single-program RAM consumption or calibrated hardware timing.

Additionally compile the existing pdp6-libc-memory-v58.c test with
installed KCC, -S -v=nostats -x=pdp6 -m=gas and the installed KCC
include path, once with optimization and once with -n. Assemble with
DAS -F -C, link the historical verified CRT and current native libc
candidate with native71 libgcc available; independent link replay
confirms all four memory routines extracted from the candidate.
Both callers pass on both models. This is a focused ad hoc execution
of the existing testkit fixture, not a new full KCC sweep. Total new
model executions 108, retained outcomes 44.

Three versioned manual audit/test scripts registered, ownership
1359 scripts with zero issues. Manifest:
pdp10-testkit/manifests/PDP6-GCC-PHASE-G-BUILD-20261208-V332.json
SHA256 b5a22ca2654e30b120f2d209672e84f1a4de78f4c1a309bd7bf1347e7723ce9d.
Raw evidence HOME/tmp/gcc-phase-g-build-v332.ZVtKOxPq.

Next: reconcile deployment of the smaller shared libc across both
compiler views and raw72, update the installed identity ledger, then
continue G2/G5 instruction, operand, cost and size-quality work.
G6/G7 and KA10 remain gated. No target source, installed files, commit
or push in this increment.
