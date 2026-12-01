# Native KCC relocation opportunities (v63q baseline)

Persistent design roadmap, not a patch handoff. Baseline c0ed08c,
KPT7/KIR3/KPCODED. See KCC-FUNCTION-SUMMARIES-20261129-V63Q.MD.

Static DXR image plus BSS: KCPP 32220, KPARSE 64890, KGEN 70450,
KOPT 29257 words. These historical figures exclude stack and other
runtime allocations. The current memory policy below supersedes
earlier size milestones. Measure net savings and dynamic RAM
separately. Preserve integrated builds, modes, ABI and target
semantics. Correct defects first.

## Current memory and relocation policy (2026-11-29)

Applies to every native compiler phase, including KCC:

- Preferred static image plus BSS limit: 57344 (56K) 36-bit words,
  leaving 8192 words within the total 64K budget.
- Hard static image plus BSS limit: 61440 (60K) 36-bit words,
  leaving at least 4096 words within the total 64K budget.
- The combined static image, BSS and stack must not exceed
  65536 (64K) 36-bit words. This overall budget is unchanged.
  The 56K and 60K limits are static footprint targets, not
  replacements for the 64K combined limit.
- Account separately for heap, load base, kernel reservation
  and peak process RAM; static compliance does not demonstrate
  that the full runtime working set fits in the available memory.
- Existing larger phases are outstanding violations to resolve,
  not exceptions to the final hard limit. Temporary development
  builds may be measured above the limit.
- The KPARSE-to-KCPP capacity pass is complete (v64g).
  Current priority is KGEN-to-KOPT A-E. KPARSE semantic relocation
  is deferred while its static headroom remains small.
  The 56K/60K static targets and overall 64K combined budget
  remain unchanged.
- Prioritize cheap relocations and dead-code elimination. Measure
  added KCPP words divided by removed KPARSE words. Request user
  approval before committing a relocation approaching or exceeding
  0.5. Do not revert previously accepted relocations merely because
  they exceed this new threshold.

At v63t (9e0c37d), KPARSE is 64519 words and KGEN is 70450.
KPARSE must lose at least 3079 words for the hard limit, or
7175 for the soft limit. KGEN must lose 9010 or 13106 words
respectively. These are historical figures from before the parser capacity pass.

## Explicit text budget (2026-12-01, v67a)

Each phase must also remain within 57344 words of linked text.
Continue to account for the original static and overall RAM budgets
above. See KCC-PHASE-BALANCE-20261201-V66V.MD for the v66u baseline
and first relocation; KCC-FRAME-RELOCATION-20261201-V66W.MD for
fixed-frame transfers; KCC-INACTIVE-PCODE-OPERANDS-20261201-V66X.MD
for the addressing-mode-aware optimizer correction; and
KCC-GENERATOR-COMPACTION-20261201-V66Y.MD for the KGEN milestone.

Latest candidate text: KCC/KCPP 32843, KPARSE 60510 (3166 excess),
KGEN 55974 (1370 headroom), KOPT 25653. KGEN static 58293, KPARSE
static 63868. See KCC-GENERATOR-HEADROOM-20261201-V66Z.MD for
the internal compaction and KCC-FINALIZED-ARITHMETIC-20261201-V67A.MD
for the arithmetic relocation and corrected wide subtraction fold.
Native peak runtime memory and timing remain unmeasured.

## KGEN to KOPT: A-E

Measured gross function spans, not predicted net savings.
The v63q survey reassembled temporary label aliases and verified
text/data identity. CCCODE did not pass this alias comparison,
so its function sizes are not quoted.

### A. Pointer operations (2236 words)

| Routine | Words |
| --- | ---: |
| gcastptr | 1026 |
| gmaybitsub | 322 |
| gmaybitadjust | 291 |
| gmaybitstoredepth | 233 |
| gptrcanoncmp | 188 |
| gmaybitloaddepth | 176 |

Extend existing P_PTRCNV/P_SUBBP/P_ADJBP and packed scalar
emitters. Keep classification, evaluation and physical AC
allocation in KGEN. Move finalized representation branches,
arithmetic and accesses. Investigate eliminating operand
stack anchoring across internal joins. Preserve S=1, native
byte pointers, null, void-pointer round trips, volatility and
AC16 clobber contracts. Medium-high difficulty.

v64k completed the representation-dependent cast and comparison
canonicalization relocation (612 net KGEN words, 224 additional
KOPT words). See KCC-POINTER-CAST-RELOCATION-20261129-V64K.MD.
v64l completed representation-dependent pointer addition and
subtraction (473 net KGEN words, 348 additional KOPT words).
See KCC-POINTER-ARITHMETIC-RELOCATION-20261129-V64L.MD.
v64m completed polymorphic scalar loads/stores (298 net KGEN
words, 75 additional KOPT words) and corrected AC16 preservation
in the parser summary. See
KCC-PACKED-ACCESS-RELOCATION-20261129-V64M.MD.
Group A is complete for the surveyed routines.
v64n relocated fixed incoming/outgoing ABI stack expansion,
removing another 212 KGEN words and the 256-entry generator
array. KGEN is now 68235 words, 6795 above the hard static limit.
See KCC-ABI-RESTACK-RELOCATION-20261129-V64N.MD.
v64p shares the incoming ABI map and relocates tail reloads,
saving 83 further KGEN words. KGEN is now 68152 words.
See KCC-ABI-TAIL-RELOCATION-20261129-V64P.MD. The parallel-copy
experiment increased native code size substantially; preserve
allocator-visible copies for now. v64q transferred initializer layout
state while keeping tree traversal and literal ownership in KGEN.
KGEN is now 67856 words, 6416 above 60K. See
KCC-INIT-LAYOUT-RELOCATION-20261129-V64Q.MD. Constant address
interpretation and aggregate traversal remain open.
v64r reused streaming diagnostics and eliminated unused backend
token tables. KGEN is 66176 words, 4736 above the hard 60K limit;
KOPT is 29353 words. See KCC-BACKEND-DIAGNOSTICS-20261129-V64R.MD
for the refreshed native function-size survey. Prioritize KPCODE
symbol-map lifetime and cheaper shared arithmetic dispatch.
v64s scoped KPCODE symbol identities to external definitions
and removed the unused non-debug KGEN mnemonic table. KGEN
is 65946 words, 4506 above 60K; KOPT is 29416. See
KCC-SYMBOL-SCOPES-20261129-V64S.MD.
v64t consolidated arithmetic dispatch, scalar normalization and
packed update paths: KGEN 65642 words, 4202 above 60K. See
KCC-SCALAR-ARITHMETIC-20261129-V64T.MD.
v64u removed redundant KIR reconstruction storage and unused
node constructors. KGEN 65423 words, 3983 above 60K; static
image below 64K but runtime budget not satisfied. See
KCC-KIR-NODE-ARENA-20261129-V64U.MD.
v64v specialized native backend I/O and argument storage.
KGEN 64417 words, 2977 above 60K; KOPT 28410. See
KCC-BACKEND-RUNTIME-20261129-V64V.MD.
v64w finalized pointer/scalar initializer emission in KOPT and
pruned native-only dead helpers. KGEN 64104 words, 2664 above
60K; KOPT 28547. See KCC-STATIC-EMISSION-20261129-V64W.MD.
v64x specializes synthesized VLA integer conversions; KGEN
62841 words, 1401 above 60K. A pre-existing wide-bound VLA
execution defect was reproduced; fix it before further sizing.
See KCC-VLA-INTEGER-CONVERSIONS-20261129-V64X.MD.
V64y fixes wide VLA allocation/stride, normalizes bound words, and
removes CCTYPE from native KGEN entirely. KGEN 62387 words,
947 above 60K. KPARSE 60993. Fix the independently reproduced
local pointer-to-VLA declaration capture bug before further sizing.
See KCC-VLA-ADDRESS-WORDS-20261129-V64Y.MD.
v64z corrects declaration-time capture for automatic and static
variably modified pointers. v65a eliminates both native KGEN hash
tables and composite-type construction. All phases below 60K:
KPARSE 61056, KGEN 61172. Static milestone met; actual runtime
RAM and native compilation remain open. See
KCC-VLA-CAPTURE-AND-GENERATOR-TABLES-20261129-V65A.MD.

### B. Static initializer interpretation (2838 words)

| Routine/group | Words |
| --- | ---: |
| gizptr | 730 |
| gizlist | 533 |
| gizconst | 383 |
| gizpacked | 372 |
| gizbytes | 214 |
| gizpackedscalar | 148 |
| gizfieldbits_v61i | 127 |
| Remaining related functions (survey grouping) | 331 |

Final output and bit runs already relocated. Transfer resolved
sizes, offsets, values and symbol references without a second
general type system or full KIR graph. Include local statics,
compiler-generated literals, relocations, symbol differences,
nested aggregates, padding and bit fragments. Prefer streaming.
Constant address resolution may instead move to KPARSE; do not
count it twice. High difficulty.

### C. ABI expansion (1626 words)

| Routine | Words |
| --- | ---: |
| gccabi_direct_reg_args | 740 |
| gfp_intcast_call | 332 |
| gccabi_load_args | 278 |
| gccabi_arg_prologue | 212 |
| gccabi_normalize_dimode_regs | 64 |

Start with fixed physical prologue rearrangement, pair normalization
and parallel register copies. Keep evaluation, spills, register
allocation, calls and tail eligibility in KGEN. Preserve hidden
result pointers, overlapping registers, split pairs and stack
argument order. Medium-high difficulty.

### D. Arithmetic/conversions (3368 words)

| Routine | Words |
| --- | ---: |
| gincdec | 1366 |
| garithop | 584 |
| gcastr | 546 |
| gdimodedivmod | 311 |
| gdimodezero | 252 |
| grotate | 191 |
| gintwiden | 118 |

Mixed allocator/type/evaluation/emission code: move only fixed
operand sequences. Preserve skip slots, carry, exact widths,
volatile accesses and pre/post values. Investigate increment/
decrement and integer conversions first. Medium-high difficulty.

v67a consolidates the finalized signed/unsigned power-of-two
division/remainder dispatch and pair stores (249 net KGEN text words
including a wide subtraction correctness fix, +198 KOPT words).
The constant-exponent recognition, allocation, and negative-divisor
negation materialization remain in KGEN. Further candidates require
fresh measurement; do not infer savings from the historical gross table.

### E. Remaining optimizer

CCOPT (arithmetic/stack), CCJSKP (jump/skip), CCCSE (CSE),
CCCREG (register renaming) and remaining CCCODE logic.
Do not transfer whole modules: allocator-dependent transformations
modify live AC identities, stack state and label references.
Extend finalized-block optimization only with explicit liveness,
alias, skip and label contracts. Very high difficulty.

Suggested order: A conversion/canonicalization, pointer arithmetic,
pointer load/store; C fixed ABI; B static initializers; D remaining
arithmetic/conversions; E finalized peepholes. Re-measure after each
change. Gross sizes must not be added as expected net savings.

## KGEN to KPARSE: semantic annotations

Compute facts on the final optimized tree before KIR serialization;
preserve integrated/split behavior and optgen. Backend-generated
or mutated trees must not consume stale annotations. Prefer
opcode-specific flags or bounded IDs over host pointers.

| Candidate | Gross words | Notes |
| --- | ---: | --- |
| Loop entry proof | 374 | istrue 16, value 261, lookup 97 |
| Label presence and termination | 172 | labchk 128, stmtends_v32 44 |
| Conditional merge validation | 141 | gternary_normal_expr 103, gternary_normal_ok 38 |
| Induction recognition | 836 | indref 121, indfindref 75, indbodywrites 141, indbodyhazards 162, indloopmatch 225, indscan 97, fn_has_indloop 15 |
| Pure expression equivalence/absolute value | 345 | gsamepureexpr 149, gsamepure 27, gabszero 11, gabsquery_id 158 |
| Direct tail eligibility | 81 | gccabi_direct_tail_ok |
| Aggregate initializer runtime classification | 55 | izruntime |

Loop entry and conditional shape validation are completed in
v64h (see KCC-PARSER-LOOP-PROOFS-20261129-V64H.MD). The old
loop-entry evaluator was in CCEVALGEN, not the parser build.
It is replaced by a bounded target-width-aware parser proof
and a Q_FOR flag in KIR4. The duplicate conditional shape
recursion is removed from KGEN. Label presence and statement termination completed in v64i:
KIR5 flags, linear suffix scans, corrected alternate-entry
termination and function-local parser ownership. See
KCC-STATEMENT-FACTS-20261129-V64I.MD. Induction remains a deferred semantic candidate.

Induction matching requires more than a function-wide flag:
identify the selected loop and base expression and IV symbol.
Reuse existing tree traversal, reject hazardous and address-taken
cases, retain physical AC selection in KGEN. Gross size updated
from v63n (854) to v63q (836). Absolute-value recognition needs
both branch orientation and proof of equal side-effect-free lvalues.
gsamepure also serves assignment and arithmetic lowering; only
remove it after all consumers are covered. Tail eligibility depends
on current function ABI and NF_RETEXPR timing; keep late checks
where necessary. Runtime aggregate classification can move before
initializer lowering but synthesized initializers need fallback.

## KPARSE to KCPP: capacity for semantic analysis

Integer and float conversion, alignment prefixes are already
upstream. Character/string event and fixed-width wire experiments
were rejected (see KCC-KPT7-COMPACT-INTEGER-20261128-V63M.MD).
Do not repeat without improved memory evidence.

Next examine GNU attribute name recognition and reserved-word
classification. Keep parser context, symbol/type attachment,
size conflicts and misplaced-attribute diagnostics in KPARSE.
Preserve raw tokens inside ignored attributes, deferred diagnostics,
source positions, macros, quoted identifiers and language modes.
Keyword transfer must avoid breaking SC_RW users and must preserve
spelling where raw PP consumers need it. Assess removal of eager
keyword SYMBOL allocation as a separate lifetime/ownership change.
Further candidates: context-independent attribute syntax scanning
and literal decoding using bounded producer records. No claimed
net savings until native measurements.

Priority now: KGEN-to-KOPT A-E and restoration of phase size limits.
Resume KGEN-to-KPARSE semantic analyses only with parser capacity.

KCC/KCPP executable merger completed in v64j: 35106-word
merged frontend, no first RUN/WAIT, KCPP compatibility copy,
retained KPT boundary. See
KCC-MERGED-FRONTEND-20261129-V64J.MD. The current backend
relocation priority supersedes the earlier induction plan.

Final backend consolidation v67b: KGEN TEXT 55502, static 57821;
KOPT TEXT 25421, static 29991. Both meet the TEXT budget. Under
DAIMOS loader alignment their initial allocations are 58K and
31K, leaving 6K and 33K heap in a hypothetical 64K user process.
Dynamic memory, stack depth and physical OS residency remain
separate constraints. See KCC-FINAL-CONSOLIDATION-20261201-V67B.MD.

v67c reaches the revised KGEN total-static target: 56303 words,
1041 below 56K. The 1K-granularity DAIMOS initial extent is now
56K, leaving 8K heap at a 64K process budget. Existing synthesis
node storage is shared with small imported KIR graphs without
new BSS or a new graph limit. See KCC-STATIC-POOL-20261201-V67C.MD.

## 2026-12-01 v67d parser consolidation

KPARSE total static now 60,520 words (-3,048), TEXT 57,162;
4,200 more words required for the 55K total-static objective.
KCC/KCPP and both backend sizes unchanged. No wire relocation
in this pass. See KCC-PARSER-CONSOLIDATION-20261201-V67D.MD for
measurements, native evaluator defects corrected and the proposed
native option/launch and UCN relocation boundaries.

## 2026-12-01 v67e host compatibility cleanup

DOS/Windows host branches removed; native DAIMOS and Unix host
personalities are mutually exclusive. Removed unused native RAD50
helpers; KCC/KCPP static 36,610 (-152), other native images
byte-identical to v67d. KPARSE remains 60,520 static (4,200 over
55K). See KCC-HOST-COMPATIBILITY-20261201-V67E.MD. The next
substantial parser reduction still requires consolidation or
relocation of live code, not deleting disabled host branches.

## 2026-12-01 v67f parser 55K target

KPARSE is now 56,286 total static words (34 below 55K), down
4,234 from v67e; KCC/KCPP is 37,307 (+697), KGEN/KOPT unchanged.
Driver and launch configuration ownership moved into KCC/KCPP;
KPARSE receives a private normalized manifest, and standalone
arguments are relayed through EXEC. Compact caches, node blocks,
operator tables and the binary-only runtime finish the reduction.
No KPT/KIR/KPCODE format change. The experimental UCN transport
was not retained. See KCC-PARSER-RELOCATION-20261201-V67F.MD.
