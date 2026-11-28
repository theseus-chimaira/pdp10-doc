# KCC exact scalar floating conversions and shared call lowering (v61v)

Date: 2026-11-28. KCC 7f08e9e; testkit 702d9749 plus the
versioned remaining runtime manifest.

## Implementation

All target CPUs now use the existing compiler-owned exact 36-bit
integer/SF/D-format helpers. The old KA10 FSC/FLTR path could lose
precision and failed signed-minimum and unsigned cases. Later CPU
paths used rounding incompatible with the established target oracle,
lossy unsigned alignment and signed FIX/DFIX on full unsigned values.
The portable helpers already exist in the installed compiler runtime;
no library member, archive, floating representation or ABI changed.

Replace four conversion generators with gfp_intcast_call, retaining
all existing wide helper choices, signed PDP-6 pair helpers and the
71-bit ABI sign-copy convention. Preserve other live expression
registers with vrspillothers. Materialize the operand pair before
moving the high word to AC1 and low word to AC2, in that order. The
pair is consecutive and starts at AC1 or above. Flush these transfers
before the call. Reuse normal result-register allocation and normalize
wide/narrow-pair results as before. Remove the one/two-word temporary
argument copy. The ABI prepass recognizes both integral/FP conversion
kinds as calls independently of CPU. The initial candidate retained
the old stack transfers and passed all 142 focused conversion cells;
the consolidated final candidate also passes all 142.

## Verification

Evidence root: $HOME/tmp/kcc-conversions-v61v.2G4fmY.
The independent kcc-word-float-abi-v61v regression checks 52 signed
and unsigned word inputs against exact Python-generated SF/D-format
words and representable inverse conversions, ties, high-bit boundaries,
wide pair arguments, live pointer/scalar arguments, fractional and
narrow casts. Baseline 10/22 pass, final candidate 22/22 pass.

The 23 sources from the original full-sweep runtime/timeout failure
cohort were freshly replayed over every registered KCC cell:
416 cells, baseline 163 pass / 241 run_fail / 12 timeout, final
215 pass / 189 run_fail / 12 timeout. Exactly 52 failure identities
removed, none added. Nine original conversion sources account for
all recoveries (7 sources x 6, 1 x 8, 1 x 2). The remaining 201
failures are in PDP10-KCC-RUNTIME-REMAINING-20261128-v61v.tsv.
The independent 96-source conversion/bitfield/ABI guard replay has
1528 cells: baseline 1438 pass / 36 compile_only / 52 run_fail /
2 policy_fail; final 1490 pass / 36 compile_only / 2 policy_fail.
Both policy failures are the unchanged abi-first-call-lifetime.c
PDP-6 opt/noopt checks. No new failure identities in either replay.
These replays overlap; do not sum their recovered counts.
The historical 1042-cell compilation-recovery replay is unchanged:
892 pass, 84 compile_fail, 66 run_fail; all 150 exact failure keys
unchanged. This is not a full matrix sweep.

## Size and scope

Both source revisions cross-compiled using the installed v61tu
baseline. Native text (36-bit words) ccgen2 26839 -> 26362 (-477),
ccdecl 14304 -> 14262 (-42). Data and BSS unchanged (3/6 and 1/13).
Twelve-function conversion probe assembled text: PDP-6 173 -> 150,
KA10 234 -> 150, KI10 161 -> 135, KS10 159 -> 133. The initial
shared-helper candidate with stack transfers measured 173, 173,
166, 164 words respectively. Direct argument copies are eliminated;
ordinary live-register spills and preservation remain necessary.
Probe sizes exclude linked helper code. Later CPUs now require the
existing exact scalar helper archives even for conversions previously
inlined. This is a correctness-first choice; timing and total linked
RAM tradeoffs, native compiler self-hosting and peak dynamic RAM are
not established. GCC, DAS, DAIMOS and runtime archives unchanged.

Installed compiler-only install-v61v/local.tar.gz SHA256:
f104b24799646ce4c0f3aaadfe7aea8ecd36b66ff2e39fc32207b3f3f883cbb2.
Installed compiler SHA256:
7d0689556202c9af82cd899e90834ea3edff6c20efefb75fc9c8a87c9109dea5.
Previous compiler retained at install-v61v/previous-kcc-v61tu.
