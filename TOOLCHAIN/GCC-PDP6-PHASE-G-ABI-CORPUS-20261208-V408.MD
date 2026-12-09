# PDP-6 GCC private v403 untyped ABI and corpus qualification v408

2026-12-08. Continue from v400/v401. The installed v382 compiler and
all production files remain unchanged.

## Extended ABI evidence

The v402 fixture tests indirect integer and DF returns, GNU untyped
void wrappers, register-returned structures, legacy varargs forwarding,
and nested VLA/alloca scopes. v400 passes indirect integer/DF/void
checks, legacy forwarding and stack-save checks in all 16 profiles.
The three-word aggregate fails in all 16 profiles, on both models.
Ordinary direct calls pass. The ABI permits four return accumulators,
but apply_result_size previously stopped before TImode, allocating only
two words for AC1/AC2.

v403 uses word_mode for each physical result register from AC1 through
pdp10_retregs, preserving arbitrary representation bits, and handles a
BLKmode register result using the integer-mode selection from ordinary
returns. No change to the ABI, no restriction on aggregate calls.
v403 passes the 48-cell v402 matrix. v404 adds four-word register
returns and five-word caller-memory returns with a stack argument.
The original 48-cell and expanded 64-cell matrices both pass, 224
fresh AAP/SIMH runs. The 64-cell matrix also passes with the v405
generator observer, 128 additional model runs. All 48 untyped-call
profiles reach 577 (two, four or one invocation per fixture); the
16 stack-save-only profiles do not invoke it. Observer and plain
assembly identities agree in every cell.

## Rebinding the corpus

Build an observer from the exact v403 backend archive and v400
generated emitter, not from stale instrumented v382 output. Prove the
unmodified link reproduces the v403 cc1 hash. The initial replay
preflight had a Path/string concatenation error and then incorrectly
required the separately rebuilt host driver to have the installed
driver hash. Correct both checks; retain exact target file and tool
identities and verify compiler selection. Replay succeeds.

All 1386 translation units pass. Against installed v382:
1354 assemblies exact, 24 differing assemblies with identical objects,
eight changed objects, all nested VLA profiles. Observer/plain:
1374 exact, 12 debug-only object-identical. All eight changed VLA
objects independently run on both models (16 fresh checks), and the
executed objects match the replay objects byte-for-byte.
All 87 former generator observations remain; repaired 597 now
occurs naturally, yielding 88 nonnull codes in the corpus.
963893 observer events. All unchanged object evidence may be retained
subject to the original link/dependency identities. No blanket
performance equality is claimed for changed VLA objects.

## Directed residual reach

v407 rebuilds the directed RTL observer on the exact v403 archive,
proving its unmodified relink. All positive inputs/outputs recognize
and constrain, the 503 split explicitly addresses word +1, all
targeted negative controls pass, and the 534 optab is invoked.
15 PDP-6-applicable residual codes observed in the host probe;
612 remains native166-speed-only. Four DFSC rejection controls
and two KI10 compile-only positive controls pass.

Union of 88 corpus codes, 577, and 16 residual codes (597 overlaps)
is 104/104, now all bound to the same v403 compiler. 103 apply to
the PDP-6. The synthetic matcher windows have not yet been executed
as generated target programs; host recognition is not guest semantic
qualification. Further operand/context/price joins and G6/G7 open.
The 368 runs above count the final original/expanded/observer and
changed VLA matrices; the earlier 96-run v403 matrix is additional
development evidence, not included in that count.

## Source and build identity

v403 replaces only builtins.o in the v400 clean backend build.
The canonical clean rebuild of the entire v403 source is still pending.
Git-generated source-v408.patch applies to archived 550d35f5 and
reconstructs all five tested source files exactly. No source commit
or system promotion yet.

Candidate cc1 SHA256
6ecc96ef636724c34aed99ef949ac54f8f69dc6fedb89068d438ca075095937e.
Patch HOME/tmp/gcc-phase-g-repair-v403.e2gmCESX/source-v408.patch
SHA256 f9fe7aa8a47b6a3f15a20824c0513cddf8b3e7dcd52002e5ceedb444c07eb076.
Manifest PDP6-GCC-PHASE-G-ABI-CORPUS-20261208-V408.json
SHA256 4d4703abd8874ddd879fcf4892afda4348e3ff84a0ac0b851b7258e29d0d2424.
Evidence HOME/tmp/gcc-phase-g-repair-v403.e2gmCESX.
1437 testkit scripts; zero ownership issues.
