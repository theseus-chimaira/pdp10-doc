# GCC PDP-6 G3c3c2a: relocation-aware PURE check (v157)

## Correctness

Host and resident DLINK previously classified effective-address
fields below 020 as AC addresses even when the RH relocation map
identified them as image offsets. A zero-base relocatable MOVEM
to the first TEXT word was consequently accepted with --pure.
The original PURE-marked image overwrote its first TEXT word on
SIMH after relocation to 01000. Both repaired linkers now consult
the existing RH bitmap for direct writing instructions and reject
a marked target within the TEXT extent. Unmarked AC references,
fixed-base address checking, nonwriting instructions and ordinary
links retain their existing behavior.

No extra persistent relocation table or BSS is required. The
resident DLINK executable grows from 6760 to 6788 image words;
BSS remains 2803 and process footprint grows from 10587 to 10615
words using the existing accounting. DAS size work remains deferred.

## Qualification

- 1728 host image/policy cases, 1608 accepted and 120 rejected.
  All accepted images checked word-for-word, including header and
  bitmap. 20 old missed TEXT writes reproduced.
- All eight selected relocation sites cover the two bitmap halves,
  word boundaries and native streaming-window boundaries. Targets
  include low and high TEXT offsets, DATA, BSS and unmarked ACs.
  Direct reads and indexed/indirect cases preserve the existing
  definite-write heuristic. Ordinary, PURE, RT and mutable flags,
  including supported PURE combinations and incompatible flags,
  are checked in the bounded matrix.
- Resident PDP-6 harness: 208 cases per build, optimized and
  unoptimized, ordinary and short reads. Both candidate builds
  pass (416 cases); the old builds reproduce 32 missed writes
  each. The initial larger unoptimized baseline exhausted its
  simulator step budget; the bounded resident subset retains
  every chosen site and target, with sampled additional controls.
- Previous absolute-map, fold, WORD36, LH18, DOBJ1/2/3, archive,
  XIP, driver and integration replays pass. Native WORD36 harness
  passes both builds. 1398 previous linked images, 72 GCC objects
  and 20 runtime archives unchanged.
- Host and resident binaries independently rebuild byte-identically.
  Two byte-identical source-bound acceptance ledgers.

## Scope

G3c3c2a closes the identified PURE relocation defect in the tested
domain. This is a definite-direct-write check, not a proof of
arbitrary program purity or dynamic/indexed effective addresses.
The existing XIP contract was replayed; further optional-mode and
UUO-relaxation review remains open. Booted-system resident
qualification and G4-G7 remain open. No production installation
or commit. source_complete=false, deployment_ready=false.

Evidence: HOME/tmp/gcc-task-g3-pure-v157.GC9mxoPU.
Ledger: PDP6-GCC-DLINK-PURE-REBASE-20261205-V157.json.
SHA256: 21d9882181cb94748743eceb679a5ee8f3cc09bf9f82093fb0e3fec16c6a8755.
