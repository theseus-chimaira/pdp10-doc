# KCC v62b: target-word double operands and KPCODE3

KCC 83747c9; testkit 4a2ba6c5. Based on v62a.

## Defect and accepted scope

Hosted PCODE previously stored a binary64 double in the first member
of its existing two-word union. sameaddr compared individual host
union words as if they were the two target D-format words. A direct
test of the actual comparator, with values populated as code9 did,
reproduces two errors: identical target high words compare unequal,
and distinct target continuation words compare equal. Both are fixed.
The new C-level static/argument fixture passes the baseline too; it
is a compatibility guard, not a reproducer of a wrong-code program.

Move the existing binary64-to-target encoder from ccout.c to the
shared ccoututil.c. code9 converts at pseudo-code construction, not
during output. Both words occupy existing union storage; split
argument pushes copy the complete pair, and whole/split equality
compares target words. Native code9 continues assigning the native
double union member; no extra copying or persistent fields.
The disabled historic multiply/divide narrowing rule is not revived.

Convert static initializers at the CCGEN-to-output boundary as well.
outflt accepts target-word images rather than host double storage.
Canonical output masks to 36 bits because direct stream records
are sign-extended by the reader. Both static words have explicit
GAS .word directives. A literal pair uses the existing comma form.
Remove redundant numeric conversion/output paths and host-double
comments on double literals and static initializers. Historical
non-DAIMOS native output mapping is retained, not newly verified.

KPCODE3 transports both D-format words in the existing two AUX
fields, and OUTFLT carries target words rather than IEEE binary64
bytes. No record-layout expansion. Reject KPCODE1/2 headers.
Hosted and DAIMOS phase headers declare canonical mapping; compact
native KGEN initializes mapdbl to zero. This avoids applying a
legacy native mapping to an already canonical word pair. Existing
phase filename suffixes and installed bootstrap paths stay stable.
Rebuild KGEN/KOPT as a matched pair when updating native phases.

KIR1, lexer, AST storage, expression evaluation and host numeric
precision are unchanged in this increment. Literal and folded
constants originating in host binary64 still lose the additional
nine significand bits before code9. This is a prerequisite transport
repair, not a claim that 990127-2.c or all 62-bit constants now fold
correctly. Next stage needs exact literal parsing and target
arithmetic in the AST, plus matching KIR transport.

## Verification

- Direct comparator test: baseline reports wrong high/low comparisons,
  candidate passes. Uses actual compiler cccse and encoding functions.
- Extended KPCODE format test: baseline fails new exact wire-word
  assertion (exit 9), candidate passes. All three operand forms,
  four word pairs, old header rejection, prior record tests.
- Independent raw KPCODE3 stream replay through actual KOPT: exact
  high/low words, including 1 in continuation and negative sign-copy
  words outside host binary64 precision, appear in static data and
  complete/split operands. Pass.
- New kcc-df-operand-words-v62b.c: 22/22 on both baseline/candidate.
  Uses only binary64-exact literals to isolate the transport path.
- Host-built integrated/KCPP/KCC1 and KCPP/KPARSE/KGEN/KOPT phase
  identity checks for new fixture and v62a runtime fixture pass
  (strict full-phase identity in noopt). Four resulting programs
  execute successfully on PDP-6. Existing single-word exact
  27-bit transport guard passes opt/noopt. All six generated
  streams have KPCODE3 magic/version and canonical mapping flag.
- Initial split-phase replay exposed sign extension in static
  negative words. Fixed and rerun. Earlier candidate native code9
  used memcpy; final native assignment restores the old storage path.

## Footprint

Before and final source cross-compiled with the same installed v62a
compiler and correct revision-specific headers. Native text words:

| Unit | Before | After | Delta |
|---|---:|---:|---:|
| cccode | 7324 | 7326 | +2 |
| cccse | 2297 | 2293 | -4 |
| ccout | 7278 | 7189 | -89 |
| cckpout (GEN) | 870 | 867 | -3 |
| Total | 17769 | 17675 | -94 |

ccgen 5471, ccoututil 314, cckpwrite 414, cckpread 476,
cckopt 1021, compact cckgen 410 unchanged. Data and BSS unchanged
in all measured units. The sum includes phase-only cckpout, so
integrated text saving is 91 words, not 94. No added persistent
PCODE storage or application runtime helpers. Native phase
executables are not rebuilt or installed; peak RAM, linked native
image size, actual native phase execution and self-hosting unverified.

Evidence: HOME/tmp/kcc-df-transport-v62b.Kp1DZ5.

## Final replays and installation

Final FP guard selection: 884 cells, 860 pass, 18 compile_only,
6 unchanged double-store-forward policy failures. The 22 new
guard cells extend v62a's 862-cell selection. All exact failure
identities unchanged. Runtime 416 cells: 325 pass, 79 run_fail,
12 timeout. Historical 1042 cells: 892 pass, 84 compile_fail,
66 run_fail. All 91 and 150 respective failure identities unchanged.
These are overlapping selected replays, not a full matrix sweep.

Compiler installed using install-v62b/local.tar.gz. Previous
v62a binary preserved in install-v62b/previous-kcc-v62a.
Installed executable verified byte-for-byte against tested v62b.
Runtime libraries unchanged. Native phase executables not installed.
SHA256:
ae58d59ac9e3f83b1a80a6e1e25dbd406893a4c79d27f0ff97d23bdd3cfe1b2c  /home/theseus/cross/bin/kcc
c95d3c9530294607a5ac840c9b567952a956c96a525a1da5a3cb5498bc864373  /home/theseus/tmp/kcc-df-transport-v62b.Kp1DZ5/install-v62b/local.tar.gz
