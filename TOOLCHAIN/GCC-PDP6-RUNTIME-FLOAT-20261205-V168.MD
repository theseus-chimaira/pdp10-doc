# GCC PDP-6 floating runtime semantics (G4c2, v168)

## Exact execution evidence

The four current libgcc archives are bound to the v164 build
inventory and v166 dependency audit. The v168 direct-call harness
qualifies all 23 floating/conversion exports of each libgcc
architecture/integer-ABI profile, plus ten KCC-specific conversion
exports in the three native-only optional member objects. Each
native-only helper runs with both architecture selections. The
physical result words, AC10 through AC16 (octal) and stack pointer
are checked. DOBJ extraction and linked images/maps are independently
replayed, then identical images run on AAP and SIMH PDP-6.

| Archive | Direct member instances | Links | Guest oracle calls |
|---|---:|---:|---:|
| Base native71 | 19 | 23 | 3514 |
| PDP-6 native71 | 19 | 23 | 3514 |
| Base raw72 | 17 | 23 | 4494 |
| PDP-6 raw72 | 17 | 23 | 4494 |
| Native core libc conversion | 1 | 4 | 1024 |
| Native fp36 helpers | 1 | 12 | 2408 |
| Native signed DF helpers | 1 | 4 | 904 |
| Total | 75 | 112 | 20352 |

224 guest executions, 47 distinct directly exercised object
identities. There are 102 distinct archive/export pairs and 112
architecture/ABI/helper cases (the native-only objects are shared).
The comparison oracle is restricted to canonical D-format;
out-of-range unsigned and signed integer conversions are excluded.
The unsigned native71 floating conversion helpers retain the
documented sign-copy convention, unlike unsigned division helpers.

The vectors reuse independent rational/word oracles from v30,
v37, v79, v86, v88 and v104. New canonical conversion witnesses
include word/precision boundaries and fractional truncation.
Each helper has at most 128 deterministic witnesses: evenly spaced
selection from deduplicated historical and extended vector lists,
with 64 canonical and 64 noncanonical witnesses for MUL/DIV before
final deduplication. No claim is made to rerun all prior F-phase
vectors or to test every numerical path.

## Cumulative coverage

A separate audit regenerates every oracle source, replays all 112
complete DXR images/maps, verifies all 224 retained guest results,
and joins exact provider identities to v167. Two audit manifests
are byte-identical; this is repeated evidence validation rather
than a second execution matrix.

Cumulative v167/v168: 302 links, 604 guest executions, 53704
direct oracle calls; 159/263 member instances and 91/150 distinct
object identities directly exercised. The remaining 104 instances
and 59 other identities are not directly tested by these two
checkpoints. Remaining libgcc exports in each profile:
__main, five local and five extended byte-pointer table exports,
__clz_tab, __clear_cache, __CTOR_LIST__, __DTOR_LIST__,
__udiv_w_sdiv, abort, and __gcc_bcmp. Extended and compatibility
objects must be classified according to their actual supported
contracts, not silently promoted to callable arithmetic helpers.
G4c3 includes checked overflow terminal paths, local table/data
checks, compatibility helpers, core libc and optional archives.
Historical evidence is not discarded by the new coverage ledger.

No compiler/runtime/assembler/linker implementation changes.
DAS size deferred. No production install or commit.
G2 parent and G5-G7 remain open.
source_complete=false, deployment_ready=false.

Replay:
  tools/test-gcc-pdp6-runtime-float-v168.py
  --git-root HOME/git
  --prefix HOME/tmp/gcc-task-g3-darc-index-v163.cOw3KFE6/prefix-v163
  --work NEW_DIRECTORY --output NEW_MANIFEST

Evidence: HOME/tmp/gcc-task-g4-float-v168.Zz2Zchke.
Replay: PDP6-GCC-RUNTIME-FLOAT-REPLAY-20261205-V168.json.
Ledger: PDP6-GCC-RUNTIME-FLOAT-REBASE-20261205-V168.json.
SHA256: 94bded49643a5cdce48fec72377b6420824b0e9cd9ece8c49d2cdfe5c61cd343.
