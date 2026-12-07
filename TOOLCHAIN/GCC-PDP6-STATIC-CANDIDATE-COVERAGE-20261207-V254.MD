# PDP-6 GCC complete static candidate witness coverage (v254)

Private compiler v252 and qualified retained V8 DAS, unchanged from
v253. All historical v253 report, source, generated-code, runtime
archive and tool identities verified. No production source change.

## New witnesses

Integer sequences (15 alternatives): codes 173, 177, 179, 187/0,
187/2, 218/0, 218/2, 219/0, 219/1, 220/0, 220/1, 229, 239, 391,
412. 564 actual recognizer/strict-constraint/printer cases across
base and PDP6, 71 and 72 ABI as applicable. Independently calculated
machine words and literal pool relocations. 9480 positive guest
checks and 156 AAP/SIMH runs, including 36 negative expected-result
controls. Explicitly clobbered scratch ACs are excluded from the
result check; all other ACs, SP and fixture memory checked.

Bounded domains: unsigned 36x36 and native 71-bit modular products
with tied/disjoint input operands, positive unsigned division with
divisors >=2 and <2^35, HI shifts 0..17, 71-bit paired shifts 0..70
with indexed signed effective counts, mask skip conditions, positive
in-range stack adjustments with no halfword carry/overflow.
ADJSP register witness uses a general hard-register destination
and the positive-allocation contract from v133, not arbitrary
signed counts or actual overflowing stack pointers.

Pointer/narrow sequences (six alternatives): codes 7, 9, 362/0,
362/1, 364/0, 364/1. 288 actual recognizer/strict-constraint/printer
cases, 21792 positive checks and 400 AAP/SIMH runs, including 24
negative expected-result controls. Independently calculated words,
relative-branch relocations and POINT literal payloads. QI signed
and unsigned extensions use a flagged scalar memory word, direct
and indexed, with n=27. The pointer oracle uses valid local P/S
positions at selected sizes and addresses including wrap, signed
counts -19..19 as sampled, register, memory and literal sources.
Check all ACs, SP and fixture memory; pointers are not dereferenced.
Positive raw IBP uses the historical Type166 wrap semantics.
No claim of all P/S values, all UNSPEC metadata, arbitrary
addressing modes, all signed counts, flags, or full timing closure.

Total: 21 new static witnesses, 852 strict printer cases,
31272 positive guest checks, 556 simulator runs (60 intentional
negative expected-result controls). No new compiler/assembler defect.

## Complete source-bound ledger

Reconstruct the 382 historical v241 path classifications, six
v242-v247 extensions, three v248 carry definitions, v252 XOR,
five v253 pair paths and the 21 new witnesses. Independently enumerate
all static output-format 1/2 candidate alternatives in the current
v252 MD inventory. Require exact identity, definition SHA256,
constraints, code and alternative for every path. Attach the
appropriate current or historically rebound evidence report and
SHA256; preserve the distinction between historical natural
classification and the narrower 924 annotated output grid.

384 dispositions: 379 nonempty static candidate witnesses, four
zero-output, one split-only. No unwitnessed candidates. All 379
current for v252. Five ledger negatives reject omitted/duplicate
paths, wrong definition hash, wrong evidence hash and wrong
alternative. Consolidated audit twice byte-identical.

## Test development notes

Initial test attempts corrected GDB macro vs function constructors,
hard-register scratch vector field access, literal immediate-range
selection, earlyclobber source overlap (rejected by actual strict
constraints), independent TLNE skip semantics, AOSGE opcode
transcription, and implicit alternative ID parsing. The erroneous
mask oracle was not a compiler defect. No failed test run is counted
as a passing result.

## Remaining scope

Static candidate coverage is not semantic or timing closure.
283 semantic/context obligations, 121 dynamic and 104 lowering
roots, sequence timing, live DAS/KCC reconciliation and G6/G7
remain. The v253 bounded 2262 observed-form ledger remains current;
new synthetic sequence contexts are separate from that ledger.
No source-complete or deployment-ready claim, installation or commit.

Private work: /home/theseus/tmp/gcc-static-v254.CYmpMoYF.
Manifest: PDP6-GCC-STATIC-COVERAGE-FINAL-20261207-V254.json.
SHA256: d78c251257b2682f1376a9cd92b37df8489cdf0d7f53acafe3185633a1db8f47.
Three tools registered; three reports/manifests.
source_complete=false, deployment_ready=false.
