# PDP-6 GCC Phase H GCC and KCC comparison

The records preserve comparisons with matched KCC code sequences and the resulting GCC changes or experiments. Missing or incompatible KCC cases are not accepted as passes.

Current campaign results: [O2](GCC-PDP6-O2-OPTIMIZATION.MD) and [Os](GCC-PDP6-OS-OPTIMIZATION.MD). The following original records retain their historical candidate identities, measurements, commands and scope.

## Kcc comparison

Historical record: Phase H: optimized KCC comparison V644.

The user restored the optimized KCC comparison. O1 must be faster than
O0 and comparable optimized KCC; the existing O2 and Os criteria remain.
Use the same frozen source, native71 ABI, CPU profile, startup and AAP V3
observation interval. KCC has all normal optimizations enabled by default.
The 128 raw72 groups are not comparable without an independent ABI proof.

V642 screened all 128 native71 groups. 68 passed both emulators, all faster
under GCC O1 (1.20 to 76.68 percent less model time, median 44.31 percent).
GCC O1 was smaller in 50 and larger in 18 of those comparisons. 44 compile
gaps and 16 guest failures are excluded from timing acceptance. V643 confirms
all 16 failing AAP results on SIMH. Distinguish unsupported GNU extensions,
layout incompatibility and compiler defects. Repair confirmed compiler bugs
directly. Successful self-checks alone do not prove all semantic equivalence.
Weak wins <=15 percent are diagnostic only. No H completion claim.

Manifest: PDP6-GCC-PHASE-H-KCC-POLICY-20261209-V644.json
SHA256 cdb099014e88f189a9cd5659133c3abff707c9c79051b6261a18eb9115a4fb27.

## Kcc guided native18

Historical record: PDP-6 GCC Phase H: KCC-guided native halfword access V677.

2026-12-09. KCC remains a frozen optimized comparison compiler. V666
matches assembler labels in all 80 non-disqualified native71 cases.
814 matching label spans, 132 KCC shorter, 658 GCC shorter, 24 equal
by textual instruction lines, not object size or execution time.
Review unmatched, cloned and inlined code separately. The highest
positive deltas include scalar-domain local_uh/local_sh (99/96),
packed-record-byte-position change (86), addressed-stack-parm copy_v60l
(71), scalar-domain index_store_sh/uh (68), scalar-store h_address (67).

V667 extends the existing native subword MEM path to dynamic indices
of declared one-dimensional native18 arrays, under Type 166 optimize.
An architectural selector is known, so generic S=1 load/store dispatch
is unnecessary. No pointer conversion ABI change, no global flag
change, no arbitrary pointer inference. Keep constants and other
representations on prior paths. V639 narrow HI Combine candidate
(V645) included, separately qualified and committed.

| Fixture | Level | V638 words | V667 words | Saved |
| --- | --- | ---: | ---: | ---: |
| scalar-domain-v172 | O1 | 2846 | 2303 | 543 |
| scalar-domain-v172 | O2 | 2785 | 2246 | 539 |
| scalar-domain-v172 | Os | 2661 | 2120 | 541 |
| scalar-store-v138 | O1 | 1044 | 880 | 164 |
| scalar-store-v138 | O2 | 1031 | 867 | 164 |
| scalar-store-v138 | Os | 1003 | 839 | 164 |

PDP6 ABI71, repeated base and raw72 profiles show the same word deltas.
All 24 native18 and four Combine cells smaller and faster; 996 exact.
O0 unchanged. Across 1024 repeated cells resident delta -8468 words,
not a single-program savings. Stack 1008 equal, 12 lower, four higher.
The latter scalar-domain Os cases cost one more stack word while
saving 541 resident words and 215088188 model ticks each. Explicit
RAM-first trade-off, no size/time regression vs V638. O2 still not
universally fastest, and all 36 size ties remain open. No tolerance.

| Criterion | Strict win | Equal | Deficit |
| --- | ---: | ---: | ---: |
| O1 vs O0 time | 256 | 0 | 0 |
| O2 vs other levels time | 88 | 16 | 152 |
| Os vs other levels resident words | 190 | 36 | 30 |

KCC O1 comparison: 80/80 remaining candidates faster under GCC;
KCC smaller in 16 instead of 18, KCC lower stack in 19. Scalar-domain
KCC 2620 words vs GCC 2303 (previously 2846); scalar-store KCC 1046
vs GCC 880. GCC modeled time savings increase from 70.30 to 72.57
percent and 57.23 to 60.03 percent respectively. Eight near-miss
cells unchanged, no final equivalence claim. 36 size ties and 50
small wins (<=5 words OR <=1 percent) tracked, none trivial approved.

V668 additional 462 G objects exact. V669 clean full production build;
all runtime files and 11 generated machine files exact. V672 all
1024 H objects exact; V673 462 extra G objects exact. New alias
fixture V670 tests signed/unsigned dynamic indices, odd array lengths,
neighbor preservation, assignment results, escaped pointers, volatile
and stack arrays. First harness link lacked __test_exit, fixed before
V671 and V674: each 16 profiles x two emulators passes. V675 promotes
only cc1 with saved V638, 16 exact postinstall objects and freestanding
selector audit pass. V676 fixture registered; eight regular SIMH
postinstall cells pass. Original host driver/collect2/tradcpp0 retained.
KCC unchanged. Source commits 0a1372556ba42b545219965aee26846136506619 and a8f0672097095a8465d5df2d326e001428d1d1e1, not pushed.

Next examine addressed-stack-parm copy_v60l, scalar-domain local
functions and indirect-record-index direct halfword access. GCC
record pointers may themselves carry selectors; KCC word-coordinate
sequences cannot simply be substituted without representation proof.
Continue the inventory, including weak wins and ties. H remains open.

Manifest PDP6-GCC-PHASE-H-KCC-GUIDED-NATIVE18-20261209-V677.json
SHA256 9d08f337ea9b435add52ed0f163cb7a0c6c9904acfe0099833c381dab9f6c891.

## Kcc sequence opportunities

Historical record: PDP-6 GCC/KCC code sequence analysis V1043.

2026-12-10. Production V1038 (installed V1022, c22505ee) and
optimizer-free DAS evidence V1031; KCC V994 reference, unchanged
archives. No new compiler code or installation in this audit.

### Extent and interpretation

80 native71 same-source workload/profile pairs, base and pdp6. Each
compared at GCC O1/O2/Os and experimental V1023 O1. 814 matching
label spans per level, 3256 total. 687084 KCC mnemonic windows of
length 1..6 per level, including spans where GCC is shorter overall.
Internal labels and directives terminate a window; skips retained.
All 1024 GCC Phase H cells separately searched for byte-stream and
short exact-operand templates. Object/assembly hashes checked against
retained reports. The analysis is static, not a proof of semantic
identity, encoded function size, or achievable savings. KCC helper
bodies and differing object layouts are not accounted for by text
line counts. KCC compatibility gaps remain outside the matched set.

| GCC level | GCC shorter | Equal | KCC shorter | KCC lower stack |
|---|---:|---:|---:|---:|
| O1 | 731 | 18 | 65 | 19 |
| O2 | 754 | 10 | 50 | 17 |
| Os | 764 | 10 | 40 | 12 |
| V1023-O1 | 738 | 18 | 58 | 19 |

KCC shorter at all three production levels in 40 spans (20 distinct
function/family combinations); any level in 65. At O1, 33 distinct
function/family combinations in 13 families, 617 positive mnemonic
line differences summed across profiles. These are not word savings.

### Every positive O1 difference, grouped by source family/function

Deltas are GCC minus KCC instruction lines. Base/pdp6 are separate
profiles; `V1023` is not production. Categories identify investigation
areas, not verified changes.

| Workload | Function | Profile: O1/O2/Os/V1023-O1 | Category |
|---|---|---|---|
| gcc-packed-record-byte-position-v48d | change | base: 42/36/34/42; pdp6: 42/36/34/42 | native_pointer_progression_and_reuse |
| gcc-pdp6-packed-volatile-array-v188 | main | base: 42/-47/-69/-52 | even_named_array_coordinates_v1023 |
| gcc-pdp6-packed-volatile-array-v188 | post | base: 27/25/21/-10; pdp6: 25/24/21/-10 | even_named_array_coordinates_v1023 |
| gcc-pdp6-packed-volatile-array-v188 | put | base: 24/22/18/-10; pdp6: 22/21/18/-11 | even_named_array_coordinates_v1023 |
| gcc-packed-mixed-align-v1 | fill | base: 13/11/9/13; pdp6: 13/11/9/13 | mixed_layout_pointer_and_control_flow |
| gcc-pdp6-ac0-crossword-v186 | vwrite_1 | base: 13/13/13/13; pdp6: 13/13/13/13 | crossword_layout_and_physical_transactions |
| gcc-pdp6-ac0-crossword-v186 | vwrite_2 | base: 13/13/13/13; pdp6: 13/13/13/13 | crossword_layout_and_physical_transactions |
| gcc-pdp6-ac0-crossword-v186 | vwrite_3 | base: 13/13/13/13; pdp6: 13/13/13/13 | crossword_layout_and_physical_transactions |
| gcc-pdp6-ac0-crossword-v186 | check_3 | base: 12/-4/-23/12; pdp6: 12/-4/-23/12 | crossword_checks_and_control_flow |
| gcc-pdp6-ac0-crossword-v186 | write_1 | base: 12/11/4/12; pdp6: 12/11/4/12 | crossword_layout_and_physical_transactions |
| gcc-pdp6-ac0-crossword-v186 | write_2 | base: 12/11/4/12; pdp6: 12/11/4/12 | crossword_layout_and_physical_transactions |
| gcc-pdp6-ac0-crossword-v186 | write_3 | base: 12/11/4/12; pdp6: 12/11/4/12 | crossword_layout_and_physical_transactions |
| gcc-pdp6-packed-mixed-grid-v194 | put_h | base: 12/-13/-15/12; pdp6: 9/-15/-15/9 | mixed_grid_halfword_origin |
| gcc-dynamic-scalar-member-v1 | bupdate | base: 11/14/12/11; pdp6: 11/14/12/11 | repeated_dynamic_pointer_construction |
| gcc-stack-narrow-array-v1 | at_char7 | base: 10/10/7/10; pdp6: 10/10/7/10 | non_power_of_two_pointer_adjustment_helper_tradeoff |
| gcc-stack-narrow-array-v1 | at_uchar6 | base: 9/8/6/9; pdp6: 9/8/6/9 | non_power_of_two_pointer_adjustment_helper_tradeoff |
| gcc-pdp6-frame-slots-v176a | write_sh | base: 7/7/-45/7; pdp6: 7/7/-45/7 | logical_s1_stream_idpb |
| gcc-pdp6-frame-slots-v176a | write_uh | base: 7/7/-45/7; pdp6: 7/7/-45/7 | logical_s1_stream_idpb |
| gcc-pdp6-scalar-domain-v172 | ptr_store_sh | base: 7/7/-45/7; pdp6: 7/7/-45/7 | logical_s1_stream_idpb |
| gcc-pdp6-scalar-domain-v172 | ptr_store_uh | base: 7/7/-45/7; pdp6: 7/7/-45/7 | logical_s1_stream_idpb |
| gcc-pdp6-packed-volatile-array-v188 | get | base: 6/4/0/-8; pdp6: 4/3/0/-9 | even_named_array_coordinates_v1023 |
| gcc-bitfield-word-displacement-v59x | main | base: 5/3/1/5; pdp6: 5/3/1/5 | loop_and_compare_fold |
| gcc-indirect-record-index-v1 | mixed_read | base: 3/3/3/3; pdp6: 3/3/3/3 | word_origin_native_halfword_byte_layout |
| gcc-indirect-record-index-v1 | half_right | base: 2/2/2/2; pdp6: 2/2/2/2 | word_origin_native_halfword_byte_layout |
| gcc-indirect-record-index-v1 | half_write | base: 2/1/1/2; pdp6: 2/1/1/2 | word_origin_native_halfword_byte_layout |
| gcc-indirect-record-index-v1 | mixed_write | base: 2/2/2/2; pdp6: 2/2/2/2 | word_origin_native_halfword_byte_layout |
| gcc-packed-mixed-align-v1 | main | base: 2/1/1/2; pdp6: 2/1/1/2 | mixed_layout_pointer_and_control_flow |
| gcc-stack-narrow-array-v1 | at_char8 | base: 2/1/2/2; pdp6: 2/1/2/2 | non_power_of_two_pointer_adjustment_helper_tradeoff |
| gcc-addressed-stack-parm-v60m | poison_v60l | base: 1/-3/-3/1; pdp6: 1/-3/-3/1 | stack_address_loop_and_compare_fold |
| gcc-dynamic-scalar-member-v1 | bwrite | base: 1/-2/-2/1; pdp6: 1/-2/-2/1 | repeated_dynamic_pointer_construction |
| gcc-pdp6-ac0-crossword-v186 | main | base: 1/0/-2/1; pdp6: 1/0/-2/1 | crossword_checks_and_control_flow |
| gcc-pdp6-scalar-domain-v172 | local_uc | base: 1/-4/-9/1; pdp6: 1/-4/-9/1 | local_byte_origin_and_control_flow |
| gcc-scalar-extract-v60l | poison_v60l | base: 1/-3/-3/1; pdp6: 1/-3/-3/1 | stack_address_loop_and_compare_fold |

### Transferable mechanisms and constraints

1. Native pointer progression and reuse: packed-record-byte-position
   `change` 125 vs 83 instructions, +34 even at Os. GCC repeatedly
   HLLZ/IBP/ADD/HLL; KCC uses a retained pointer, IBP and ILDB/IDPB.
   Reuse V613/V923 proof and V1002 canonical slot-set proof, do not
   remove the Type166 Y-wrap protection or assume arbitrary I/X=0.
   V996 had 17472 summed word savings but 20 stack regressions.
   Prefer CSE of full pointer coordinates, destructive reuse when dead,
   and fusion only for proven pointer state. The V1041 scan records
   1500 O1,1396 O2,1452 Os syntactic carrier sequences; these are leads.
   `bupdate` repeats the address construction before load and store;
   KCC uses one helper result. Prove provenance and avoid extra live AC.
2. Logical S=1 store: pdp10_output_maybe_bitptr_hi in pdp10.c emits
   16 DPB plus15 IBP in unrolled path. KCC first DPB then15 IDPB.
   Move/shift the next bit before IDPB, leaving final pointer state
   unchanged. Up to15 inline instruction words/site, before cost/length
   and transaction qualification. V1041 counts240 candidate fusions
   each at O1/O2 across8 cells per level,780 at O0 across16 cells;
   no such Os templates (already compact loop). Preserve scratch
   pointer slot, AC0 aliasing, skip boundaries, saved source and target
   access ordering. Signed load may have analogous opportunity but
   exact V1041 detector finds zero; unsigned loop already uses ILDB.
3. Named even array coordinates: V1023 resolves remaining KCC overall
   size deficit and get/put/post/main positive spans in volatile-array.
   H1024 no absolute regression but two new O2 rank losses. Reuse
   existing V793/V872 proofs; no broad skip enablement. V1024 had12
   stack regressions; V1027 had4 time regressions.
4. Physical crossing stores: ac0-crossword write/vwrite uses four
   byte deposits in KCC vs GCC physical-word RMW. Cannot treat four
   byte transactions as equivalent to two physical word transactions
   for volatile. Nonvolatile may admit alternative size lowering only
   after alias/layout and actual Type166 timing proof. Retain AC0
   coverage. Indirect-record-index and mixed-grid/align need native
   physical origin proof before applying HRRM/HLRZ or direct literals.
5. SOJ/AOJ: existing decrement_and_branch_until_zero and *AOJ in MD
   already express combined operation. V1042 sees1620 O1 adjacent
   same-AC ADDI/SUBI 1 + JUMPcc candidates, no O2/Os hits. Example
   SUBI 4,1; JUMPN 4,%L13 -> SOJN 4,%L13 if skip/flags/liveness
   equivalent. Investigate pass reachability and late RTL combination
   rather than duplicating target instructions. Most O1 hits arise
   from byte-pointer residual loops. V1042 also sees 224 MOVE/ADDI 1/
   MOVEM same EA per level, often volatile fail_id; existing AOS
   parallel and peepholes need policy/EA proof before combining.
6. Compare folds: KCC foldskip flattens MOVE to compare and adjusts
   immediate after addition. V1042 O1:244 MOVE + CAI,28 MOVEI literal
   + CAM,1268 ADDI/SUBI + CAI. Example MOVEI 6,0123; CAMN 4,6 ->
   CAIN 4,0123 only if AC6 is dead and EA semantics unchanged. An
   immediate offset may be absorbed only with no signed wrap and
   preserved live counter. Many copies load memory: a CAI cannot
   compare memory directly; distinguish CAM literal versus extra
   literal word/fetch. Existing compare/skip machinery should be reused.
7. Register/stack: bitfield-cast-promotion GCC18/KCC4 words (both
   profiles), packed-mixed-stride49/36, packed-mixed-byte63/53.
   In cast test GCC prologue reserves16 words, initializes saved and
   spilled slots; full division pairs survive too long. Audit RTL
   liveness, stack-slot reuse, call boundaries and div result death.
   KCC IDIV guard and helper are useful design leads but raw IDIV
   loses INT_MIN low bit on Type166; GCC DIV path preserves it. Use
   range proof from zero/sign extension, positive divisor, or known
   bounds before considering cheaper IDIV/IMUL. IMUL disabled for
   modular overflow for a reason. Do not copy unproved KCC arithmetic.
8. Narrow 6/7/8-bit byte pointer adjustments: KCC uses %ADJBPH call,
   GCC inline floor quotient/residual. Caller spans are not full code
   costs; include linked helper and stack usage, and compare pointer
   layout before considering sharing or smaller arithmetic. Current
   memory-first policy prefers inline if linked image is smaller.
9. Small KCC folds source inventory: ccopt.c foldbp/foldbyte/foldadjbp,
   optlsh/foldinc/foldplus/foldboth/foldstack; cccode.c foldshiftmask,
   foldhalfstore, optjrst; cccse.c foldmove/foldidx/folddivpair;
   ccjskp.c foldskip/foldjump/optlab. GCC already has halfword shifts,
   SETZB, ADDB/IORB, MOVNI, MOVM, AOS/SOS, AOJ/SOJ, and tested skip
   folds. KCC disabled unsafe cascade-skip fold must not be copied.
   Focus on missing recognition, dead destination and address proofs.
   No residual exact optimized move+half shift or redundant mask hits
   in V1042 selected syntax; do not reimplement these covered folds.

### Policy and qualification

Use existing Phase H RAM/time/stack and rank policy, Type166 price
model, existing semantic oracles and physical request observer. No
new verification scheme. Review the live RTL before a peephole;
qualify exact object differences, both emulators, wrap and volatile
boundaries. Counts are potential sites and may overlap. No predicted
savings entered as measured results. V1038 remains production.

Manifest PDP6-GCC-PHASE-H-KCC-SEQUENCE-OPPORTUNITIES-20261210-V1043.json SHA256 e4f17b74e5174a2927bfd454d8904660cd44cbf0457e61be2bbeab92132fa0bd.

## Kcc native record lvalue

Historical record: PDP-6 GCC Phase H: native record lvalue V1527.

2026-12-11. V1516 retains V1495. KCC26/814 grouped into
12 crossword stores,8 indirect record member loads/stores,2 mixed
align main,2 bitfield displacement main,2 at_uchar6. KCC's
crossword byte deposits do not preserve the same volatile word
transaction contract. Do not copy that sequence merely for rank.

V1504/V1506 tried physical halfword access based on nominal
36-bit type alignment. Although H/G passed, an explicit packed
embedding can supply a nonzero native byte origin. Reject these
candidates; retain layout probes V1503/V1511 and V1513 failure.
V1512 instead uses the existing record address walk, computes
the selected record's word displacement before the residual IBP,
and keeps actual P/S. Only valid local Type166 nonvolatile native18
lvalues with whole-word strides use this shortened path. Existing
V1236 object-bound policy applies: selected record and field must
fit local Y; do not extend to address-taking, raw/synthetic wrap,
explicit native constructors or generic V142D typed adjustments.

V1513 also exposes an inherited direct member bug: p[i].r from
an embedded record used a fixed physical half instead of the
actual selector. V1516 handles native direct members through
the shared typed address builder, with existing bounded path for
volatile and O0, shortened valid-access path for optimized
nonvolatile. No presumed word origin, no ABI/runtime change.
V1517 and expanded V1522 each: V1495 32 FAIL (fail_id6), V1516
32 PASS, AAP/SIMH, all four levels, both ABI/arch profiles.
V1522 checks volatile direct members, neighbor words and both
halfword origins; V1526 existing record-domain64 PASS (32 per
compiler) with valid negative indices and one-past. No new
ordered physical transaction measurement or general raw proof.

H1024 both DAS modes pass,12 changed vs V1495, -144 words/
-1055176 ticks/0 stack, zero absolute loss. G462 exact assembly,
V1524 rebinds unchanged DAS identities. Cumulative vs V1454:
-560 words,-43388358 no-fold/-43404758 legacy ticks,-4 stack.
KCC18/814 from26: half_right4 vs5,half_write6 vs8,mixed_read5
vs5,mixed_write5 vs6 in both arch profiles. GCC776 shorter/20
equal. Os4/256(strict32),O2 160/256(strict172),O1 zero. Remaining
12 crossword stores,2 mixed align,2 bitfield displacement,
2 at_uchar6 (KCC includes library call but not shared body).
V1516 private incremental candidate; clean release gates open.

Manifest PDP6-GCC-PHASE-H-KCC-NATIVE-RECORD-LVALUE-20261211-V1527.json
SHA256 91fd8b3b184c7a0e116aba1e0e78377353e576ef4f0717983ebdbe3d47f08c6a.

## Kcc crossword common store

Historical record: PDP-6 GCC Phase H: crossword common store V1544.

2026-12-11. V1535 retains V1516 and recovers all twelve
KCC crossword store deficits. For a constant 9/18/27-bit field
offset in a live native9 continuous indirect record, direct IBP
preserves the actual byte origin under the V1236 valid-object
bounds contract. General typed pointer arithmetic, raw wrap and
address-taking are unchanged. Existing known-origin constant
slices and nonvolatile Os byte-deposit paths remain available.

V1529 removed three instructions per accessor. V1531 kept P-27
as the negative residual and reused the final data pseudo but
allocation alone gave no further improvement. V1533 LSHC raw
pair produced extra callee saves and absolute losses; rejected.
V1535 joins the aligned store and final crossing store, using
one address and value. The crossing path reads/writes first
word, reads second word, updates value and address, and falls
through to the common MOVEM. The aligned path writes once.
No extra memory request, no split of a volatile word access.

144 focused pass, -456 words/-26042680 ticks/0 stack. Full
H1024 both DAS modes pass,36 changed vs V1516: -496 words,
-28701060 no-fold/-28692860 legacy ticks,0 stack,zero losses.
Crossword -36/-34/-32 per O1/O2/Os profile; mixed align -4
per profile; SF param -3/-3/-4. G462 332 text exact,130
text-only changes, all objects exact in both DAS modes (V1541).
V1540 reuses the unchanged V202 observer with independent raw
word oracle: 24 model runs (12 paired),5184 marked stores,
17496 ordered requests. All 144 accessor bodies match H corpus
modulo local label names. All four byte origins, three offsets,
nine data values, both volatile modes. Exact paired traces,
including nonvolatile Os deposits. Aligned volatile one write,
crossing volatile R/W/R/W. AAP and SIMH value oracle PASS.

V1542 KCC6/814 from18 (778 GCC shorter,30 equal). All 12
crossword bodies now equal KCC25/26/27 words in O1 text counts;
the original V1291 experiment was not adopted. Remaining
mixed align main +2,bitfield displacement main +1,at_uchar6 +1
(each base and PDP6). Os4/256(strict32),O2 160/256(strict172),
O1 zero. Cumulative -1056 words/-72089418 no-fold or
-72097618 legacy ticks/-4 stack vs installed V1454.
V1535 private incremental candidate; clean release gates open.

Manifest PDP6-GCC-PHASE-H-KCC-CROSSWORD-COMMON-STORE-20261211-V1544.json
SHA256 249fcc1cd9f3f2c29a57fff47c44305e4ebe884fb0bfd968044a7b4f80b4d808.

## Kcc typed residual cse

Historical record: PDP-6 GCC Phase H: typed residual CSE V1558.

2026-12-11. V1549 retains V1535 and recovers both remaining
Packed Mixed Align KCC deficits. The V1134 pure typed residual
REG_EQUAL note already describes the complete pointer adjustment.
V1546 folds it with the existing CSE table's current constant,
only for canonical symbolic native9 P/S, zero I/X and residual
1..3. Reuse existing symbolic ADJBP folding; no raw wrap waiver.
V1546 saves17 resident words per O2/Os mixed-align profile,
while O1 has no global CSE and remains unchanged.

V1549 supplies the same note fold before initial O1 CSE using
the intact CFG, existing immediate dominators and reg_set_p.
REG_N_SETS is only a prefilter: scan actual SETs, clobbers, call
usage and auto-updates. Require exactly one actual constant
SET, proper same-block order or dominance across blocks. Cache
queried definitions; use a linear-sized idom array. Exclude
setjmp and nonlocal label/goto functions. No general GCSE
enablement, no new pointer ABI, no memory access rewriting.
V1554 reuses V142b guest runner; 64 PASS (32 per compiler),
all four origins, residuals1..3, branches/calls, multiple
definitions and loop updates, pointer bits and raw values.
No new ordered physical transaction claim.

144 focused PASS,-208 words/-1035164 ticks/0 stack. Full
H1024 both DAS modes PASS,36 changed,-442 words/-2137424 ticks
vs V1535,0 stack,zero absolute loss. Mixed align12:-208,
packed QI12:-192,complex words4:-14,embedded pair4:-14,
parameter pair4:-14. G462 332 text exact,130 text-only,
all objects exact in both DAS modes (V1555).
V1556 KCC4/814 from6,780 GCC shorter,30 equal. Mixed align
main265->245 vs KCC263 in both O1 architecture profiles.
Remaining bitfield displacement main +1 and at_uchar6 +1
(each base and PDP6). Os4/256(strict32),O2 160/256(strict172),
O1 zero. Cumulative -1498 words/-74226842 no-fold or
-74235042 legacy ticks/-4 stack vs installed V1454.
V1549 private incremental candidate; clean release gates open.

Manifest PDP6-GCC-PHASE-H-KCC-TYPED-RESIDUAL-CSE-20261211-V1558.json
SHA256 4ca7179e220da0a3d0536e366e636e5b93cab55192f1e05a239092293a215b99.

## Kcc modular call compare

Historical record: PDP-6 GCC Phase H: modular call comparison V1570.

2026-12-11. V1560 retains V1549. In optimized nonextended Type166
EQ/NE branch expansion, a disposable full unsigned word call
result X can compare against an immediate C after modular
addition/subtraction: X == C-Y iff X+Y == C; X == Y+C iff
X-Y == C. All operands must share the same full unsigned word
type. Y is a nonvolatile, nonaddressable automatic variable
or parameter of the current function. C is a positive 18-bit
constant. No signed overflow or ordering transform; no change
to call evaluation or pointer/ABI semantics.

V1562 uses the existing V142b guest runner. 64 model runs PASS
(32 per compiler), 14 boundary Y values and three adjacent X
values for each expression, EQ/NE, unsigned ordering and call
counts. No new ordered physical transaction measurement.
H1024 both DAS modes PASS,12 changed vs V1549, -24 resident
words/-354244 ticks/0 stack,zero absolute loss. G462 exact
assembly, V1569 rebinds previous dual-DAS evidence.
V1567 KCC2/814 from4, GCC782 shorter,30 equal. Bitfield
displacement main63->61 vs KCC62 in both O1 profiles.
Only at_uchar6 +1 remains (base and PDP6). Os4/256(strict32),
O2 160/256(strict172),O1 zero. Cumulative -1522 words/
-74581086 no-fold or -74589286 legacy ticks/-4 stack vs
production V1454. V1560 private incremental candidate;
clean release gates open.

Manifest PDP6-GCC-PHASE-H-KCC-MODULAR-CALL-COMPARE-20261211-V1570.json
SHA256 f9eaf4ab645a2db6c87fc4c21aa484cea3f06c53f43ac0d428f564d8e62b2cd3.

## Kcc narrow remainder

Historical record: PDP-6 GCC Phase H: narrow remainder V1585.

2026-12-11. V1576 retains V1560 and closes the last two
KCC local instruction deficits. V1572 tried compact floor
DIV at O1 but added resident words and stack. V1574 removed
the redundant coordinate mask algebraically, but allocation
reintroduced selector installation and increased words/time.
Both rejected. V1576 keeps only the DIV remainder SI subreg
in the original pair when the narrow coordinate is proved
at O1. Quotient copy and visible normalization CFG remain.
No general pair-allocation or O2/Os change; no ABI, runtime,
pointer-wrap or policy change. Direct JUMPGE replaces SKIPL
and JRST in at_uchar6. V1581 reuses V1213/V142b, 16 exact
H source profiles,32 PASS,23040 checks including signed extremes
and Y wrap. Synthetic arithmetic controls, not arbitrary C
out-of-object accesses.

H1024 both DAS modes PASS,4 changed vs V1560,-28 words/
-715400 ticks/0 stack,zero absolute loss. G462 exact assembly,
V1582 rebinds previous dual-DAS evidence. V1583 KCC0/814,
GCC784 shorter,30 equal. All 26 original deficits resolved.
Local at_uchar6 16->15 equals KCC15, whose shared ADJBPH
body is excluded. Not a whole-program or execution comparison.
Os4/256(strict32),O2 160/256(strict172),O1 zero. Cumulative
-1550 words/-75296486 no-fold or -75304686 legacy ticks/
-4 stack vs installed V1454. V1576 private incremental
candidate; clean release gates open.

Manifest PDP6-GCC-PHASE-H-KCC-NARROW-REMAINDER-20261211-V1585.json
SHA256 9f21c28bd55d59eda784762055fa0204c91a45a7308b4da52cb20fdb9beb8be8.
