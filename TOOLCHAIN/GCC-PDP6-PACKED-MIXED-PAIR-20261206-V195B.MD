# GCC PDP-6 mixed-stride D-format pair fields (G5a3d5l, v195b)

## Defect and repair

The v193a packed coordinate walker rejected non-word-multiple
dynamic strides for two-word floating values in word-addressed
roots. Generic lowering fails the guard and adjacent-field checks
in gcc-pdp6-packed-mixed-pair-v195.c. The record contains a 72-bit
double and two nine-bit guards, giving a 90-bit or ten-byte stride.
The three old PDP-6 O0/O2/Os control links fail with exit 1 and
fail_id 3 on both models.

An initial v195a experiment removed the pair exclusion and passed
the six focused runs. Restrict the final v195b change to DFmode,
leaving SCmode mixed-stride acceptance unchanged. The existing
byte-coordinate conversion and two-word physical slice helper
handle the D-format bits without numeric conversion. Only expr.c
changes. No new runtime helper, ABI, MD definition or late scratch
fix. Volatile and memory-home pair parameter acceptance is not
broadened by this change.

## Qualification

540 candidate exact independent image/map links and 1080 AAP/SIMH
guest results pass. All 508 historical assembly identities match.
The 32 new configurations cover both architectures and integer
ABIs at O0/O1/O2/Os. Three old control links and six guest results
reproduce the old failure. Test named and indirect enclosing arrays,
two dynamic indices, postincremented subscripts, five finite double
values, eight positions, assignment results and preservation of
neighbors. The additional gcc-pdp6-packed-mixed-pair-words-v195.c
oracle checks sizeof and independently reconstructs all 24 physical
words of the enclosing array using declared bit coordinates and
each value's native two-word representation, with 960 raw-word
comparisons per successful execution. It uses the target's existing
union representation contract. All 16 raw-word configurations and
32 guest executions pass. No exhaustive floating representation
or physical hardware proof is claimed.

The three old traces contain seven field-emitter calls. The 32 new
traces contain 64 such calls. Neither cohort enters the late split
helper, derived address or nested reconstruction branch. The
dynamic pair lowering emits ordinary word operations outside
that helper, so the trace counts are not instruction totals.

All 20 archives and all 263 member instances source-rebuilt
byte-identically. All 72 G3 objects recompiled identically.
Actual MD inventory retains 568 definitions, 563 generated rows,
64 profile states and six unchanged generated tables.
Two retained-evidence audits reproduce semantic and rebase manifests
byte-for-byte; these are not additional guest executions.

## Remaining scope

Natural nested-memory AC0 interference and derived-address
reachability remain open. The mixed-stride SCmode and volatile
or memory-home pair paths are not newly qualified. Remaining
scalar metadata/frame fallback, alias/interference, pair operands,
exceptional RTL and G2/G5-G7 remain open.
No full cross-CPU sweep, measured RAM/speed claim, production
installation or commit. DAS size deferred.
source_complete=false, deployment_ready=false.

Private candidate: HOME/tmp/gcc-task-g5-mixed-pair-v195.ygrXOtFC/prefix-v195b.
Original source: before-v195-expr.c in the same evidence root.
Final manifest: PDP6-GCC-PACKED-MIXED-PAIR-FINAL-20261206-V195B.json.
SHA256: 5de649ba98bc3b7738af310abdfd73ee4e3ee93cfbdca73ca40fb5b8e7da2136.
