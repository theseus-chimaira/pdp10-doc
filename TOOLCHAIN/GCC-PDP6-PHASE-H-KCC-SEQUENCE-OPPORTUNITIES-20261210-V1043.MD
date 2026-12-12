# PDP-6 GCC/KCC code sequence analysis V1043

2026-12-10. Production V1038 (installed V1022, c22505ee) and
optimizer-free DAS evidence V1031; KCC V994 reference, unchanged
archives. No new compiler code or installation in this audit.

## Extent and interpretation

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

## Every positive O1 difference, grouped by source family/function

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

## Transferable mechanisms and constraints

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

## Policy and qualification

Use existing Phase H RAM/time/stack and rank policy, Type166 price
model, existing semantic oracles and physical request observer. No
new verification scheme. Review the live RTL before a peephole;
qualify exact object differences, both emulators, wrap and volatile
boundaries. Counts are potential sites and may overlap. No predicted
savings entered as measured results. V1038 remains production.

Manifest PDP6-GCC-PHASE-H-KCC-SEQUENCE-OPPORTUNITIES-20261210-V1043.json SHA256 e4f17b74e5174a2927bfd454d8904660cd44cbf0457e61be2bbeab92132fa0bd.
