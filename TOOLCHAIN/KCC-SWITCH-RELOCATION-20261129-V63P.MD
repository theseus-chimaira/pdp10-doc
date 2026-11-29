# Native KCC v63p: finalized nonlinear switch dispatch and phase pruning

Compiler d18091f, parent 4d6b7f3. DAIMOS-testkit d0f35ef;
PDP10-testkit a727c0da.

## Boundary

KGEN retains case collection, source label lifetime and physical
register allocation. Switches of at most five cases retain the
existing allocator-visible PCODE and jump folding. Larger switches
reserve a physical scratch pair, finalize the ordinary PCODE buffer,
mark references to all source labels, reserve a disjoint interval
of ncase local label numbers, and emit the nonlinear dispatch record.
The interval is sufficient for all binary nodes and terminal tables.
No VREG or tree pointers cross the boundary.

KPCODED (numeric version 13) adds record 26, with five header
words (selector AC, scratch-pair first AC, first reserved label
number, default symbol ID, case count), followed by two words per
case (signed target value, symbol ID). Symbol metadata precedes
the record. KGEN writes the payload directly from the case vector
without an additional full record allocation.

KOPT validates length, case count, nonoverlapping physical ACs,
label-number bounds and existing internal label references. It
copies the bounded case vector, constructs the dispatch and emits
it with the shared integrated compiler's final emitter. The v63o
linear/dense/hash/split policies are retained; sorted subtrees do
not require repeated sorting. Internal dispatch labels are emitted
synchronously and need no persistent symbol-table entries. KPT7
and KIR2 are unchanged. KGEN and KOPT must be installed together.

The fixed operation is a deliberate peephole boundary. Nonlinear
dispatch does not receive the old generator's local jump folding,
and a pair is reserved even for a nonlinear dense switch. The
small linear path is unchanged. No new parser-to-generator
semantic metadata has been introduced.

## Additional phase pruning

KPARSE has no byte-offset lowering, instruction-width tests,
include-file search or historical SIXBIT/RAD50 mapping. KOPT has
no instruction-width peephole test and no dependency on CCASMB.
The native build inventories select the phase-specific helper
objects and omit CCASMB entirely from KOPT. Full evaluator GEN
and historical integrated/CORE builds retain their required helpers.

## Native static DXR image plus BSS (36-bit words)

| Phase | v63o | v63p | Delta |
| --- | ---: | ---: | ---: |
| KCC | 6300 | 6300 | 0 |
| KCPP | 32207 | 32220 | +13 |
| KPARSE | 64216 | 63842 | -374 |
| KGEN | 71943 | 71533 | -410 |
| KOPT | 29051 | 29257 | +206 |
| Total | 203717 | 203152 | -565 |

The initial relocation alone measured 71513 words for KGEN and
29999 for KOPT. The final build includes the label-bound checks
and helper pruning. KGEN is 7415 words smaller than v62j (78948);
5997 words above 65536. KPARSE has 1694 words of static headroom.
Load base, kernel reservation, heap and stack are excluded.

The native gswitch stack allocation is five words, versus 37 in
v63o and 2056 before v63o. Saved registers, called functions,
allocator metadata and the two-word-per-case vector are additional.
The hash slot map and dispatch recursion now live in KOPT.
KOPT additionally allocates a case vector while reading the bounded
record. Complete native process peak RAM remains unmeasured.

## Validation

- 44 switch comparisons plus four register-pressure comparisons,
  PDP-6 and KI10, optimized/unoptimized. All KPT and KIR streams
  are unchanged. 24 candidate split-generated PDP-6 guest runs
  passed; two additional integrated pressure-program runs passed.
- Dense range 598, maximum 513 cases, signed extremes, unsigned
  selector, both hash variants, binary split, linear and nested
  cases, and seven-argument loop-nested dispatch.
- 12 malformed switch records and two incompatible-version
  streams rejected.
- 76 compiler-source pairs: KPT and KIR identical; 20 assembly
  identities and 56 changed outputs. 400 nonlinear switch records.
  KPCODE bytes 54800572 -> 53167942 (-2.98 percent); assembly
  lines 456751 -> 456895 (+144, approximately 0.03 percent).
  Assembly lines are not linked machine-word counts.
- Final integrated/split compiler gate: 80/80 passed.
- All five native DXRs build and link. Three pre-existing build
  notes remain. Full native compiler guest execution, actual
  compilation time and peak dynamic RAM are not established.

Evidence: HOME/tmp/kcc-switch-relocate-v63p.nlTEP9
(native-pruned.log, phase-final.log, test-final.log,
pressure-split.log, stage.log, local.tar.gz).
Differential evidence: HOME/tmp/kcc-switch-relocate-v63p.ewu59bvb.
Archive SHA256:
07014e896797ba9ea19bb5bf1b324d985cacd6abc5273078c613ce329af79c09.

The bootstrap is staged only; the installed bootstrap and DAIMOS
kernel sources remain unchanged.

## Next candidates

Function-wide semantic summaries (1080 gross words) remain the
next measured candidate, but KPARSE has only 1694 static words
below 64K before dynamic memory. Prefer further parser footprint
reduction before transferring the induction group (854 gross
words). The parser's VLA metadata lifetime warrants a separate
ownership audit: parser node storage is reset between external
definitions, whereas VLA metadata may include parameter-prototype
types. Do not clear the whole list until lifetime and cross-definition
references have been verified. This is an investigated concern,
not a confirmed fix or regression in v63p.
