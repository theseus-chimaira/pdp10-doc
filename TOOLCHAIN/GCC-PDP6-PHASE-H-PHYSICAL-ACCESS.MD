# PDP-6 GCC Phase H physical and packed memory accesses

The records cover native halfword and byte accesses, packed fields, crossing words, volatile accesses and their exact qualification boundaries. Preserve physical transaction semantics and do not infer direct access coverage from aggregate timing alone.

Current campaign results: [O2](GCC-PDP6-O2-OPTIMIZATION.MD) and [Os](GCC-PDP6-OS-OPTIMIZATION.MD). The following original records retain their historical candidate identities, measurements, commands and scope.

## Hi dispatch

Historical record: PDP-6 GCC Phase H: halfword dispatch and logical store V688.

2026-12-09. Continue the V666 KCC assembly review with addressed-stack-parm.
Its copy_v60l carries a large S=1 fallback despite ordinary native
halfword pointers. Do not infer native provenance from register scans.
V678 tests the selector of register-held pointers before scratch/pointer
saves, avoiding all saves and restores on the native branch. Type 166,
optimized modes only. V679 adds an Os-only compact logical 16-bit store:
shift value to the high 16 bits, install a sentinel just below them,
rotate one bit into DPB source position, clear emitted bit, stop at
sentinel alone in sign bit. Preserve source, scratch restore, 16 DPBs,
15 IBPs and stack depth. Ten inline words replace 62 in the logical
store body, plus shared sign-bit literal. O2 retains the unrolled path.
Keep length queries consistent with the new emitter. No claim that the
logical loop is faster than unrolled code; RAM-first size trade-off.

| Fixture | Level | V677 words | V679 words | Saved |
| --- | --- | ---: | ---: | ---: |
| addressed-stack-parm-v60m | O1 | 702 | 699 | 3 |
| addressed-stack-parm-v60m | O2 | 701 | 698 | 3 |
| addressed-stack-parm-v60m | Os | 701 | 647 | 54 |
| frame-slots-v176a | O1 | 1406 | 1400 | 6 |
| frame-slots-v176a | O2 | 1388 | 1382 | 6 |
| frame-slots-v176a | Os | 1314 | 1205 | 109 |
| scalar-domain-v172 | O1 | 2303 | 2297 | 6 |
| scalar-domain-v172 | O2 | 2246 | 2240 | 6 |
| scalar-domain-v172 | Os | 2120 | 2011 | 109 |

PDP6 ABI71; identical word deltas on both base/native and 71/72.
V679 matrix: 988 exact, 24 reused exact qualified outcomes, 12 new
passes. 36 smaller and faster, 24 lower stack by two words; no size,
time or stack regressions relative to V677. O0 unchanged. Summed
resident delta -1208 words over repeated profiles, not one image.

| Criterion | Strict win | Equal | Deficit |
| --- | ---: | ---: | ---: |
| O1 vs O0 time | 256 | 0 | 0 |
| O2 vs other levels time | 92 | 12 | 152 |
| Os vs other levels resident words | 194 | 32 | 30 |

32 size ties and 50 small wins remain open, none approved trivial.
80/80 KCC candidate comparisons favor GCC O1, KCC smaller 16, lower
stack 19; equivalence review and eight near-miss cells remain open.

V680 720 length checks each at O2 and Os, zero deviations/rejections.
V681 each 46 actual printer sequence cells, 1424 positive checks and
12 negative runs on AAP/SIMH. Reuse V275 and add register overlaps and
logical start positions. First V680 invocation lacked module path,
fixed before qualification. No formal full-context proof claimed.
V682 extra G: 430 exact assembly, 12 exact object, 20 changed objects
(8 addressed-stack-parm lowering, 12 signed residual373). V683 all
20 exact reassembly, independent image/map replay and 40 guest passes.
V684 clean production, all runtime files and 11 generated machine
files exact. V685 all 1024 H objects exact; V686 462 extra G objects
exact to qualified candidate. V687 promotes only cc1 with V677 backup;
12 postinstall target objects exact and freestanding selector PASS.
Original driver, collect2 and tradcpp0 retained. KCC unchanged.
Source commit fba7a727c5f7b5862b124076014f90ad206a72c4, not pushed.

Next examine remaining KCC shorter sequences, especially direct halfword
accesses in indirect-record-index, and packed-record-byte-position.
Do not treat pointer representation differences as proof of alignment.
H remains open. No non-PDP6 CPU qualification in this round.

Manifest PDP6-GCC-PHASE-H-HI-DISPATCH-20261209-V688.json
SHA256 d64074318115259dd48d656644b5b3233749925768a0e4b1e334379b5dc9ea67.

## Hi store timing

Historical record: PDP-6 GCC Phase H: isolated HI store timing V690.

2026-12-09. Close the V688 logical-store measurement gap. Compare actual
production V677 and V688 Os emitters, not a handwritten approximation.
V680 strict printer extraction on both cc1 binaries: 720 length checks
each, zero deviations/rejections. Base and PDP6 selected sequences
byte-identical for each ABI. V689 reuses V681 register/memory/stack
oracle and V169 independent link replay, on 60 paired contexts:
register AC1/AC4, memory pointer slot indexed by AC16, and constant
logical pointer; native S=18/S=16 and logical S=1 positions including
word crossings, complementary dirty data/source patterns, ABI71/72.
Constant symbolic target resolved to the existing oracle DATA address.

Each sequence is run 1, 33 and 65 times. The three linked images for
one variant have identical maps and differ in exactly one immediate
repeat-count word. All 360 images pass AAP and SIMH (720 guest runs),
plus 360 AAP V3 profiler replays. Counts and timings are sums of complete
IT0 intervals, excluding terminal HALT. Difference of full-run times
divided by 32 measures store plus common outer repeat control. It
removes fixed setup and validation overhead; it is not a pure
instruction-local timing or a physically calibrated wall time.
The 1->33 and 33->65 slopes differ by 0.625 ticks per store on both
versions in all cases. Paired time deltas agree exactly. Use the latter
slope below; decimals are model arithmetic, not physical precision.

| Pointer/path | Pairs | V677 ticks | V688 ticks | Change percent | Inline words | Stack peak |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Register native | 16 | 91455.5-92895.5 | 36650.5-38150.5 | -59.93 to -58.93 | 75->20 | 3->1 |
| Register logical | 20 | 645924.5-669924.5 | 880049.5-904049.5 | +34.95 to +36.25 | 75->20 | 3->3 |
| Slot native | 8 | 104720.5-106160.5 | unchanged | 0 | 75->23 | 3->3 |
| Slot logical | 10 | 655069.5-679069.5 | 900719.5-924719.5 | +36.17 to +37.50 | 75->23 | 3->3 |
| Constant logical | 6 | 629704.5-653704.5 | 875349.5-899349.5 | +37.58 to +39.01 | 67->15 | 3->3 |

Inline lengths include the whole emitter, including untaken branches;
resident deltas in this linked harness are -54 words for register and
-51 for slot/constant forms (literal pool included). Body 62->10 inline
words. Each logical iteration retains exactly 16 DPB and 15 IBP.
Executed intervals per store plus repeat control are register-native
12->5, register-logical 73->107, slot-native 12->12, slot-logical
73->109, constant-logical 69->105. The 16 CAMN, TRZ and ROT and extra
JRSTs dominate logical slowdown; memory timing also changes. Native
register dispatch avoids two PUSH, one POP and scratch setup.

For an additive mix of these register-only accesses, native saving
about 54745 ticks and logical extra cost about 234125 ticks imply
break-even at about 19 percent logical stores. This is illustrative,
not a workload frequency estimate or general policy threshold. For
slot/constant logical paths no native dispatch saving offsets the cost.
Os deliberately trades logical-path execution time for resident RAM;
O2 keeps unrolled stores. Keep V688 installed, no compiler change.
Phase H natural workload results remain those in V688. These repeated
same-address measurements do not establish all alias contexts or
application workloads; no non-PDP6 CPU measurement here.

Manifest PDP6-GCC-PHASE-H-HI-STORE-TIMING-20261209-V690.json
SHA256 7087c6f3891b2e11291be4ab1c57a9176da288f7704ba732fc6186e4451eac1f.

## Halfword extension

Historical record: PDP-6 GCC Phase H: halfword extension V708.

2026-12-09. KCC-guided indirect-record-index review. Ordinary GCC record
pointers can retain a subword selector; do not assume the word origin
from record stride alone. Instead use the architectural HRRE to extend
the low 18 bits of a full register. V691 changes sign_extendsi for
Type 166 optimized modes from LSH/ASH or TRNE/ORCMI to HRRE. Exact
length attribute: one word. V692 uses GCC 3.2 symbol_ref syntax, after
an initial rejected match_test attribute expression. No O0 change.

V691: 940 exact, 84 changed, 48 faster and 36 slower. The Packed
named/union-width cases sign-extend a halfword immediately before zero
extension of the same AC. V695 peephole2 removes the redundant sign
extension in O2/Os but is not enabled at O1. V696 puts the proven
same-AC adjacent overwrite case in the existing final extension-elision
pass, not a new global policy. Do not cross label, jump, call, asm,
frame-related successor or intervening instruction. Keep the second
extension for the existing backward zero-extension proof. V697 updates
UNSPEC_SIGN_EXTEND 18 price to the existing PDP6_HALF_LOAD_AC; all 1024
objects exact to V696. No new cost calibration claim.

| Fixture, PDP6 ABI71 O1 | V688 words | V697 words | Time change |
| --- | ---: | ---: | ---: |
| dynamic-scalar-member-v1 | 925 | 923 | -1.0593% |
| indirect-record-index-v1 | 802 | 800 | -1.3510% |
| frame-slots-v176a | 1400 | 1398 | -0.6138% |
| packed-named-v187 | 931 | 922 | -0.9271% |
| packed-union-width-v192 | 925 | 919 | -0.8693% |
| scalar-domain-v172 | 2297 | 2293 | -0.6421% |
| packed-union-identifier-v1 | 648 | 646 | +0.0241% |

V697 complete H: 940 exact, 84 reused exact independently qualified
outcomes, 72 smaller/faster, 12 smaller/slower; -324 resident words
summed over repeated profiles, no resident or stack regression.
The twelve slower cases are the four profiles of packed-union-identifier
at O1/O2/Os. Old positive-value TRNE skip sometimes faster than HRRE;
+202/+242/+142 modeled ticks respectively, -2 words each. RAM-first
trade-off explicitly retained as an open optimization, not a tolerance.
H rank unchanged: O1 256/0/0, O2 92/12/152, Os 194/32/30.
32 ties and 50 small wins open. 80/80 KCC candidate O1 comparisons
still faster under GCC; KCC smaller 16 and lower stack 19. KCC unchanged.

V698 extra G: 446 exact assembly, 12 object identical, four changed
packed-convert-v27 lowering objects. V701 attempted wrong crt startup
and failed duplicate __test_exit link, not compiler failure. V703 uses
crt0.s for its self-defined exit symbol; all four independent links
and eight dual-emulator guest runs pass. V702 original extension-elision
proof, 1344 checks across all opt modes. V704 224 new length/context
checks using V284 detached RTL approach, including different AC, width,
labels, barriers, asm, frame markers, intervening/deleted instruction
and O0 controls. All pass, live seed code unchanged. Bounded proof only.
V694 earlier speculative build not promoted. V700 clean production
runtime files byte-identical; 11 generated files exact to candidate,
three intentionally changed vs earlier generation (insn-attrtab,
insn-extract, insn-output). V705 1024 H and V706 462 extra G exact.
V707 promotes only cc1 with V688 backup, 16 exact postinstall objects
and freestanding selector PASS. Original host tools retained.
Commit 1a5f5ad1f5cc55d4b620ce12447999fccffc5853, not pushed.

Next examine a provably dead sign extension before an equality test
with nonnegative representable constant, using sound liveness and
zero-extension proof; do not rely on stale death notes at final output.
Continue direct halfword access only with valid origin proof, and
packed-record-byte-position and ac0-crossword inventory. H open.
No non-PDP6 CPU qualification in this round.

Manifest PDP6-GCC-PHASE-H-HALFWORD-EXTENSION-20261209-V708.json
SHA256 c61a8ac235add426c76a2ce69ee993c98dc8b111e2571dabbead935e9dad7e99.

## Signed halfword rtl

Historical record: PDP-6 GCC Phase H: signed halfword RTL V716.

2026-12-09. Close V708 timing regressions before further KCC work.
V709 direct signed physical slice improves identifier but regresses
packed-named at all three optimized levels; not installed. V710 retains
physical extraction and expresses native 18-bit extension with existing
extendhisi2 and gen_lowpart rather than an opaque sign UNSPEC. Combine
recognizes HLRE directly, preserving register reuse and memory accesses.
Scope Type166 optimized modes, width exactly 18. O0 unchanged.

V710: 1004 exact, 16 new dual-emulator passes, 4 reused exact passes.
12 smaller/faster, 8 changed with equal words/time/stack. No regression.
Identifier saves 2 words per optimized cell; -9482/-9602/-9602 ticks
vs V708 at O1/O2/Os. Net vs V688 -9280/-9360/-9460 ticks: all 12 old
trade-offs closed. Sum -24 resident words. V712 additional G 446 asm
exact, 16 object exact. V711 clean build all runtime and generated
files exact to qualified state. V713 1024 H and V714 462 G exact.
V715 cc1 promoted with V708 backup, 16 postinstall exact, freestanding
selector PASS. Original host tools and KCC unchanged. Commit 884cde94cc587bf1fd58d94bd43fb946de5ce694, not pushed.

Ranks {'O1_time': {'better': 256}, 'O2_time': {'better': 92, 'worse': 152, 'equal': 12}, 'Os_words': {'better': 194, 'worse': 30, 'equal': 32}}. Weak cases {'small_win_review': 50, 'tie_unresolved': 32}.
Older volatile-grid Os V611 trade-off remains open (-30 words, +154320
ticks). KCC candidate comparison remains 80/80 GCC O1 faster. Phase H
not closed; no non-PDP6 CPU qualification. No new formal proof claimed.

Manifest PDP6-GCC-PHASE-H-SIGNED-HALFWORD-RTL-20261209-V716.json
SHA256 734686eeadb0765cf0d3e01d19a5caae1cb4ac78a72627e2fbd9f5636f7029da.

## Packed word root

Historical record: PDP-6 GCC Phase H: named packed whole-word roots V727.

2026-12-09. Continue after V716 closed all twelve V708 identifier
regressions. V611/V638 volatile-grid Os difference was -30 resident
words, +154320 model ticks. V717 eliminates the unnecessary dynamic
byte coordinate: named continuous packed array allocations start at a
word under target DATA_ALIGNMENT/LOCAL_ALIGNMENT; all variable strides
must be whole words. Use the existing separately accumulated word_delta
and pdp10_native_record_mem plus physical scalar slices. byte_stride=2
marks the named word-origin case; ordinary byte_stride=0/1 unchanged.
Do not infer origin for indirect pointers, register-held aggregates or
non-word variable strides. O0 unchanged. Volatile reads/stores retain
physical slices, no repeated subscript evaluation.

| volatile-grid PDP6 ABI71 | V716 words | V717 words | V716 ticks | V717 ticks | Stack delta |
| --- | ---: | ---: | ---: | ---: | ---: |
| O1 | 1607 | 833 | 864071777 | 208159913 | -6 |
| O2 | 1520 | 825 | 765414102 | 196730766 | -13 |
| Os | 1532 | 822 | 857187522 | 208966397 | -8 |

V717: 1012 exact, 12 smaller/faster/lower stack across 4 profiles and
3 optimized levels; -8706 summed resident words. Zero regressions.
V611 Os 1562 words, 857033202 ticks; all four old timing trade-offs
closed. V718 450 assembly exact, 12 object exact. V720 new named global,
frame, side-effecting subscripts, assignment result, neighbor and
escaped pointer controls, nonword stride. Initial fixture lacked
__test_exit, fixed before V721 (32 guest passes). V719 clean build
runtime and 11 generated files exact. V722 1024 H and V723 462 G exact;
V724 32 further guest passes. V726 installed cc1 only, 16 postinstall
objects exact, freestanding selector PASS. Fixture registered in the
compiler matrix. Commit 039a7b10b7f37e70e2eafe9cdc28aec4d260aa3b, not pushed. KCC unchanged.

H rank O1 256/0/0, O2 92/12/152, Os 198/32/26. 32 ties, 54 small wins
remain; 4 previous Os deficits become small strict wins. 80 candidate
O1 KCC comparisons still favor GCC, KCC smaller 16/lower stack 19.
V725 refreshed V666 inventory against V717 exact objects: 814 matching
label pairs, 110 KCC shorter (was 132), 682 GCC shorter (was 658),
22 ties. This is textual triage, not semantic equivalence or word count.
Next KCC-derived candidates: packed-record-byte-position change
169 vs 83 lines, two native nine-bit slots for packed 16-bit value;
ac0-crossword write_1 37 vs 25, four byte deposits for full36;
packed-param-array update/vupdate 231/168 and 240/179, similar byte
sequences and shared pointer adjustment; mixed-grid put_u 62 vs 44,
partial byte masks with two edge preservation accesses. Compare actual
semantics and measure RAM, time, stack; guard PDP6 local Y rollover and
volatile accesses. No copying KCC pointer representation assumptions.
Main function deltas may be inlining/layout, not direct optimization.
H remains open. No non-PDP6 CPU qualification in this round.

Manifest PDP6-GCC-PHASE-H-PACKED-WORD-ROOT-20261209-V727.json
SHA256 ba2f7604d42639c4b8409a235ddd635d5a124bedc390a46ec01e2c76b9cd4711.

## Packed byte rotate

Historical record: PDP-6 GCC Phase H: KCC-inspired byte rotate V738.

2026-12-09. Start with KCC ac0-crossword write_1: four native byte
stores instead of two dynamically masked word stores. A policy flag
alone cannot expose this alternative lowering. Keep Type166 Os only,
nonvolatile full SI word at an architectural byte boundary in the
existing native packed byte-pointer path. V728 extracts each byte
separately and advances via existing pdp10_expand_addbp_elements.
Do not use raw IDPB at an unknown Y: existing typed pointer adjustment
preserves P/S and I/X when Y wraps. V728 saves 20 images but four
packed-param-array cells are slower and four SF parameter cells use
one more stack word. V729 uses one copy of the value, three ROT by
9 and the original low byte for the fourth deposit. Preserve the
original value for assignment results. Volatile accesses unchanged.

| PDP6 ABI71 Os | V727 words | V729 words | Saved ticks |
| --- | ---: | ---: | ---: |
| ac0-crossword-v186 | 1932 | 1863 | 4225689 |
| packed-mixed-stride-v193 | 1272 | 1265 | 923922 |
| packed-param-array-v189 | 1249 | 1230 | 76480 |
| packed-sf-param-v197 | 1530 | 1497 | 2006473 |
| packed-sf-v197 | 1158 | 1134 | 4425740 |

V729 full H 1004 exact, 20 smaller/faster, 4 lower stack; -608 words
summed over four profiles. No resident, time or stack regressions.
O0/O1/O2 unchanged. O1 vs KCC remains 80/80 faster, 16 smaller KCC
images, 19 lower KCC stack. Os ac0-crossword 1863 vs KCC1819, stride
1265 vs1210, param-array1230 vs1226. Native71 candidate equivalence
review remains open; packed SF KCC incompatibilities excluded.
Rank unchanged O1 256/0/0, O2 92/12/152, Os 198/32/26. 32 ties and
54 small size wins remain open; V725 O1 inventory unchanged.

V730 462 extra G objects exact. V732 new independent byte oracle:
7-byte record stride visits all four byte starts, nine value patterns,
neighbor bytes, returned assignment value, volatile store control.
32 candidate and V735 32 production AAP/SIMH passes. No separate
physical address wraparound guest test; reuse existing safe typed
pointer helper. V731 clean production runtime and 11 generated files
exact; V733 1024 H and V734 462 extra G exact. V736 promotes cc1 only,
20 postinstall objects exact, freestanding selector PASS. V737 fixture
registered and eight regular SIMH passes. Original host tools and KCC
unchanged. Commit 23f6f37465d88586cf41a7bb503a1ea476b64c5d, not pushed.

Next examine packed-record-byte-position 16-bit field in two native
9-bit slots. Establish exact layout and padding preservation before
reusing byte sequence; continue mixed-grid edge masks and shared
pointer arithmetic. H remains open; no non-PDP6 qualification.

Manifest PDP6-GCC-PHASE-H-PACKED-BYTE-ROTATE-20261209-V738.json
SHA256 b6c746945717bf7c7768ff8478940f73b123ae6f5245ca0b98b788a5b6b0e463.

## Packed16 slots

Historical record: PDP-6 GCC Phase H: KCC-inspired packed 16-bit slots V752.

2026-12-09. KCC packed-record-byte-position change uses two native
9-bit byte slots rather than dynamic word masks. The second slot has
seven owned high bits and two unowned low bits. Preserve those two
bits explicitly; KCC's full byte deposit does not preserve them.
Use existing typed pointer adjustment, byte MEM and conversion RTL.
For stores, shift source right seven for first byte; load second byte,
retain low two bits, OR source shifted left two and deposit. For reads,
shift first byte left seven, second right two, OR and sign extend when
required. Restrict to nonvolatile byte-aligned 16-bit fields in the
native packed pointer path. Volatile access contract remains unchanged.

V739 Os only saves 37 words, 458152 ticks and 3 stack words per profile.
It makes Os faster than O2 in four previously strict O2 cases. V743
uses the same lowering for all optimized modes, restores strict ranks.

| PDP6 ABI71 | V738 words | V743 words | V738 ticks | V743 ticks | Stack delta |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| O1 | 914 | 874 | 6711238 | 6294597 | -1 |
| O2 | 887 | 854 | 6175863 | 5823971 | -3 |
| Os | 875 | 838 | 6316704 | 5858552 | -3 |

V743 full H 1012 exact, 8 fresh passes, 4 reused exact passes;
12 smaller/faster/lower stack, -440 words summed across profiles.
O0 unchanged. Zero resident/time/stack regressions. H ranks unchanged
O1 256/0/0, O2 92/12/152, Os 198/32/26. 32 ties and 54 small wins.
KCC 902 words, 18405085 ticks, stack13; GCC smaller in all three
optimized modes for this family. Across 80 native71 candidates GCC O1
still faster in all, KCC smaller 14 (was16), lower stack19. V725 O1
label counts stale for changed family; no updated inventory claim.

V740 independent byte oracle covers all four positions, four low-two-bit
patterns, eight signed and unsigned values, assignment results and
volatile controls. V740/V744/V749 each 32 AAP/SIMH guest passes.
V742/V746 extra 462 objects exact. V741 earlier Os-only build not promoted.
V745 clean runtime and 11 generated files exact. V747 1024 H and V748
462 extra G exact. V750 cc1 promoted with V738 backup, 16 postinstall
objects exact, freestanding selector PASS. V751 test registered and
8 regular SIMH passes. Original host tools and KCC unchanged.
Commit 8d01277522569b0e289a7fcef858d0ad621b5bbf, not pushed. No non-PDP6 qualification or new
physical wraparound test; existing pointer helper retained.

Next examine shared byte-pointer arithmetic and mixed-grid partial byte
masks; refresh KCC section inventory. Phase H remains open.

Manifest PDP6-GCC-PHASE-H-PACKED16-SLOTS-20261209-V752.json
SHA256 fe38b8ef18dfd5b9ec1b5e53ee5549932c2fad4e7cf989cfb4f27909ab0e96bc.

## Packed aggregate address

Historical record: PDP-6 GCC Phase H: packed aggregate address V791.

2026-12-09. V776 independent byte oracle exposes a pre-existing dynamic
ADDR_EXPR bug for &g[i].a[j] of a continuous packed aggregate. Generic
EXPAND_CONST_ADDRESS may materialize a temporary aggregate, losing its
identity and correct stride. V778 minimal reproduction fails write-through
under installed V765 O0 (fail_id 2). V777 extends the existing native
record address walker to continuous packed aggregates in the local
address model. Accept only declared byte-aligned positions and strides;
accumulate actual array extents and use existing typed byte adjustment.
No optimization-level gate for correctness. Ordinary native scalar
address cases retain their previous path. No new pointer ABI.

V777 full H 984 exact, 40 changed smaller/faster, 26 lower stack;
-844 words summed over profiles, no absolute regression. Changed
families packed-element-address, packed-pair-embedded and
packed-pair-parameter v204. V779 462 additional G objects exact.
V778/V780 64 guest passes on candidate. V776 tests even/odd strides,
local/global, volatile/nonvolatile, side effects, assignment and
signed results, independent byte oracle and neighbor guards.
V781 clean runtime and 11 generated files exact. V784 1024 H and
V785 462 G exact. V786/V787 64 production guest passes. V788 installed
cc1 only, 12 postinstall exact, freestanding selector PASS. V790 both
fixtures registered, 16 regular SIMH passes. Commit 93ae8955b1e2b24aa8e8e974fda6dd2d78f6f465, not pushed.

H ranks O1 256/0/0, O2 92/12/152, Os 198/34/24. Two prior Os deficits
now ties. KCC unchanged; all 80 comparable O1 objects exact to V765;
V759 inventory still applicable, KCC smaller14/lower stack19.
No non-PDP6 requalification or new isolated physical rollover test.

Separate coordinate experiments V764/V766-V774: replace full MUL of
bounded residual with shift/OR; for proven even byte strides reuse
constant slices with shared array coordinate. V782 combines V774 with
V777, passes 1024 H and 462 extra G plus 32 byte-oracle guest runs.
52 smaller/faster, 38 lower stack, -5656 summed words vs V765;
coordinate-only -4812 vs V791. No absolute regressions. However Os
rank 194/34/28; four additional deficits. Not installed. Preserve
O2 improvements; seek genuine size lowering instead of weakening O2.
Phase H open.

Manifest PDP6-GCC-PHASE-H-PACKED-AGGREGATE-ADDRESS-20261209-V791.json
SHA256 3b8c22ec40370a6aa2bf67e6e2720445caef8e46a62ae388b3d8cec2de4efe4c.

## Packed even skip

Historical record: PDP-6 GCC Phase H: packed even-slot skip V806.

2026-12-09. V792 diagnostic trials of existing optimization flags did
not resolve the V782 Os rank deficit. No global policy change adopted.
V793 combines the qualified coordinate candidate with a compact native
same-word field access in Os. For a known even byte displacement the
physical residual is either zero or 18 bits. If the entire lower field
fits in a halfword, both possible positions fit in the same word.
Two complementary TRNN/TRNE skips select one LDB or DPB, avoiding
explicit branches. Whole-word MEM input/output preserves conservative
alias and volatile semantics. Load early-clobber prevents overlap with
selector or effective address. Other positions use existing constant
physical slices or dynamic masks. O0 unchanged.

| PDP6 ABI71 mixed grid | V791 words | V793 words | V793 ticks | Stack |
| --- | ---: | ---: | ---: | ---: |
| O1 | 1544 | 1121 | 688687440 | 15 |
| O2 | 1459 | 1043 | 515475948 | 18 |
| Os | 1451 | 1039 | 581997011 | 17 |

V793 1012 exact, 8 fresh passes, 4 reused exact passes. Twelve smaller,
faster and lower-stack programs; -5012 words summed across profiles.
Os restores all four V782 rank deficits; O2 improvements preserved.
V794 332 exact assemblies and 130 object identical. V795 existing
V776 boundary 32 guest passes. V802 additional signed18/signed1/
unsigned17 and neighbor18 fixture, independent byte oracle, index
side effects and both halfword positions: 32 guest passes.
V796 clean build runtime byte-identical; all 11 generated files
candidate-exact (9 changed vs V791). V799 1024 H and V800 462 extra G
exact. V801/V803 64 production guest passes. V804 installed cc1 only,
12 postinstall exact, freestanding selector PASS. V805 new fixture
registered and 8 regular SIMH passes. Commit bf85b5ce637e89b42ef393f5fc56abded7e4c0a6, not pushed.

H ranks O1 256/0/0, O2 92/12/152, Os 198/34/24. 34 ties and 54 small
wins remain. V797 refresh: 814 matched labels, 694 GCC shorter,
22 ties, 98 KCC shorter (was110). GCC O1 faster in all 80 comparable
cases; KCC smaller12 (was14), lower stack19. Text counts for triage,
not proof of layout equivalence. KCC and original host tools unchanged.
No new isolated physical rollover or non-PDP6 qualification.
Next examine ac0-crossword, mixed-stride and addressed-stack-parm.
Phase H open.

Manifest PDP6-GCC-PHASE-H-PACKED-EVEN-SKIP-20261209-V806.json
SHA256 9bb4ea1e4498d701a9955923de9897b8de967d8483f8e72d11a207e3925952d6.

## Indirect fullword

Historical record: PDP-6 GCC Phase H: indirect fullword V894.

2026-12-09. V884 uses the existing two-position physical coordinate
path for a word-addressed indirect integer record, even dynamic byte
stride and fullword field. Evaluate the original pointer once before
the dynamic index. Do not infer word origin from a native byte pointer.
V880 broader indirect scalar route added stack use to eight mixed-grid
cases; V884 retains native narrow-field paths.

PDP6 ABI71 mixed-stride: O1 1058 -> 1008 words; O2 1041 -> 991;
Os 1000 -> 946. V884 1012 exact, 12 reused independently qualified
passes; -630 summed words, all 12 smaller/faster/lower stack. V885
462 G exact; V887 once-only pointer/index, negative row and independent
byte oracle 32 guest passes. V886 clean runtime and 11 generated files
exact; V888 1024 H and V889 462 G exact. V891 32 production guest passes.
V892 installed cc1 only, 12 postinstall exact, freestanding selector PASS.
V893 8 regular SIMH passes. Commit 99225f441e87e65627461c765c8e1c3b31149cd5, not pushed.
H ranks O1 256/0/0, O2 92/12/152, Os 202/34/20. V890 inventory 814
labels, 719 GCC shorter, 22 ties, 73 KCC shorter. KCC smaller5/stack19,
GCC faster all 80 comparable. V814 ties and other KCC candidates open.
No isolated rollover or non-PDP6 requalification. Phase H not exhausted.

Manifest PDP6-GCC-PHASE-H-INDIRECT-FULLWORD-20261209-V894.json
SHA256 3514abf85a164bb435b454cf90119e1fafa5b5c90afa0038749d91aed2aff401.

## Volatile halfword

Historical record: PDP-6 GCC Phase H: volatile packed halfwords V910.

2026-12-09. V898 replaces dynamic word-mask lowering for volatile
18-bit byte-aligned fields in the existing local native packed pointer
path, Type 166 and Os only. The canonical 9-bit selector P=0 denotes
crossing. Otherwise preserve P/Y, subtract 9 from P, set S=18 and use
the existing nativehi LDB/DPB. Crossing uses the existing constant
physical slice helpers at position 27. I/X are discarded as in the
original physical word path. Keep signed extension and assignment value;
no ABI, source workload, runtime or global flag change.

| PDP6 ABI71 mixed-align Os | V894 | V898 | KCC |
| --- | ---: | ---: | ---: |
| Resident words | 1079 | 1032 | 1057 |
| AAP ticks | 3964521 | 3567091 | not remeasured |
| Stack peak words | 11 | 10 | not remeasured |

V898 full H: 1008 exact, 12 fresh independently linked and dual-model
passes, four exact reused passes. All 16 changed cells faster; 12
smaller, four lower stack, no absolute size/time/stack regressions.
Mixed-align -47 words/profile; packed-di and packed-pair-access -16
each/profile; packed-di-roots same size but faster. -316 summed words
across repeated profiles, not one image. H ranks unchanged O1 256/0/0,
O2 92/12/152, Os 202/34/20. All 80 comparable Os images now smaller
than optimized KCC; O1 comparison unchanged 80/80 faster, 75/80 smaller,
KCC lower stack19. V890 O1 label inventory still exact (73 KCC shorter).

V895 initial mode guard never selected the path because the caller uses
SImode. V896 corrected guard but exposed a noncanonical mask CONST_INT
ICE in the trial. V897 normalized target-width constant and saved11
words/profile. V898 tests P directly, avoids physical-coordinate
construction on noncrossing path, saves47. No rejected variant installed.
V899 tests signed/unsigned values, all four unknown native byte positions,
assignment truncation and every neighboring byte. First fixture lacked
__test_exit; corrected before V900. V900/V906 32 AAP/SIMH passes each.
V902/V907 reuse the existing V202 observer and V60A native DPB policy;
1792 marked intervals and 3080 requests each, no extra or reordered
word access. Os uses one combined RMW per owned partial word rather
than separate read and write. No new observer or physical calibration.

V901 462 extra G objects exact. V903 clean runtime and all 11 generated
files exact; V904 1024 H and V905 462 G objects exact to candidate.
V908 promotes only cc1; 16 exact postinstall objects and freestanding
selector PASS. V909 eight registered SIMH cells PASS. Source commit
e48c69921bbae1031a518e3156097b4440c2e0e8, not pushed.
cc1 SHA256 9ebace00855f5e3efd5f0780a2367a7cb1032e8cb8288b996ddd7149a9ae902c.

Remaining: O1 resident deficits in addressed-stack-parm, mixed-align
and base packed-volatile-array; stack differences, strict internal
O2/Os ranks and ties; V814 and other unpromoted candidates. No isolated
physical rollover or new non-PDP6 qualification. Phase H remains open.

Manifest PDP6-GCC-PHASE-H-VOLATILE-HALFWORD-20261209-V910.json.
SHA256 1acb4db524a2fb8b77cd3a76bae4dc6865e78377ece41280cefe11b103c6cf70.

## Clear halfword

Historical record: PDP-6 GCC Phase H: direct physical halfword clears V939.

2026-12-10. V933 isolates native zero stores from the V928 combined
experiment. For local Type166 Os constant-zero stores of a physical
18-bit halfword, emit HRRZS (clear left) or HLLZS (clear right)
without allocating a zero AC. An unaligned 36-bit field at position
18 uses the two corresponding preserving halfword operations. The RTL
remains a partial store, with the original physical MEM and volatility.
No ABI, runtime, workload or policy change.

V933 H matrix: 1000 identical objects, eight fresh dual-model PASS,
16 exact reused PASS. All24 changed cells smaller and faster, no
size/time/stack regression, -40 summed resident words. Six families
per profile: packed-pointer-words -1, frame-slots -2, packed-named
-2, packed-union-width -1, packed-volatile-grid -2, scalar-domain -2.
H ranks unchanged 256/0/0, 92/12/152, 202/34/20. KCC O1 comparison
unchanged and Os still smaller in all80 comparable candidates.

V935 460 extra G objects identical, two changed lowering objects
replayed by existing V169/V818 procedure V936 (four guest PASS).
V930 fixture checks both halfword edges and crossing fullword stores,
all neighboring fields and records. V935/V938 each32 AAP/SIMH PASS;
V934/V935/V938 reuse the V202 observer and V60A physical request
policy. Each report:192 intervals,320 requests, no additional words.
V937 installs only cc1; 24 exact postinstall objects, freestanding
selector PASS. V938 registered8/8 PASS.

V925/V926 failed to remove extra indexed address formation. V927
retains static relocatable indexed EAs; V928 adds native clears.
Combined V928: -1648 summed words,144 smaller,148 faster,16 lower
stack, zero absolute regressions; grid Os 822->816 vs O2 817.
V929 clean isolated indexed+clear: -100 summed words,40 smaller,
44 faster,4 lower stack; 454 G identical,8 requalified (16 guest PASS).
Both remain unpromoted because strict O2 ranks regress when Os becomes
faster; V928 also retains addressed-stack ties. Candidate patches and
reports retained in manifest. No rank policy weakening.

Commit 7bdcf819883905158fa33ab1a7080834914c7591, not pushed.
cc1 SHA256 2e00875b75aab604b218fb49e4c2d407617c255fae47e7c1ae0195c8e8022214.
Manifest PDP6-GCC-PHASE-H-CLEAR-HALFWORD-20261210-V939.json SHA256 c60a83ad440c3ddfe1f22efb826ddc6dc2079a27b15e80309a2db9c4136e13c8.

## Bitstream exec layout

Historical record: PDP-6 GCC Phase H: S=1 store execution and layout diagnosis V1153.

2026-12-10. V1134 reference, V1142 rotate stream, V1143 rotate and
IDPB stream. Strict storehi printer V1147:336 length checks per
compiler, both ABIs and base/PDP6, no deviations or rejects. V1148
uses V681 result oracle:102 cells,3456 positive checks and12 negative
checks on AAP/SIMH. V1152 uses the unchanged V202 observer:60 cells,
912 marked S1 stores; exact16 ordered target RMW requests per store
plus one pointer-slot read where applicable. Marker at DATA+4 fixes
V1151 collision with oracle DATA+2. No observer model change.

V1149 repeat counts1/33/65 in12 paired contexts (register, slot and
constant pointers, starting positions0/35, both ABIs). 108 images,
216 guest executions,108 AAP timing replays. Intra-variant images
have identical maps and differ only in count. V1142 is10.69-11.12%
faster; V1143 is31.45-32.72% faster than V1134. Timings include common
repeat control and are AAP model ticks, not physical wall time.

V1150 isolated H1024 placement effect: each of the32 changed images
(16 per variant) differs in assembly only in the two cold stream
bodies. Restoring original code addresses with unreachable diagnostic
words restores the original map, elapsed ticks and stack in all32.
No changed stream is executed in those natural workloads. Padding
is not an optimization and is not included in the compiler.

H1024 absolute timing gate remains unchanged: V1142 -448 words,
+390880 ticks,8 regressions; V1143 -928 words,+1437136 ticks,12
regressions. Both have zero stack regressions and functional PASS.
V1134 remains private candidate; production unchanged. Local observer
scope excludes interrupt restart, faults and arbitrary pointer layouts.

Manifest PDP6-GCC-PHASE-H-BITSTREAM-EXEC-LAYOUT-20261210-V1153.json
SHA256 442a279de06d99a6d542b0f63187193b63341345dddf00bbb6cd4fe6c269e563.

## Crossword mask reuse

Historical record: PDP-6 GCC Phase H: complementary crossing masks V1158.

2026-12-10. V1154 changes the optimized full-width dynamic store in
pdp10_physical_scalar (expr.c). For residual b in 1..35, a low mask
(~0 >> b) clears the first word through its complement and directly
preserves the second word. The old second mask shift/complement is
redundant. Aligned stores bypass both preserving accesses. Widths
less than36 retain original lowering. No physical access count or
ordering change, including volatile.

H1024 vs private V1134:152 changed objects, fresh AAP/SIMH PASS;
600 exact and272 historical reuses against fixed production control.
-1022 summed resident words, -98763954 ticks, -28 summed stack words;
no absolute regressions. G462 assembly exact to V1134. V1157 uses
unchanged V202 observer:12 changed cells,192 marked accesses,576
ordered physical requests exact. KCC shorter52/814; Os18/256 and
O2 156/256 relative deficits unchanged.

V1154 is private candidate, not installed. Existing absolute policy
and outstanding V1143 layout decision unchanged. Clean production
and legacy DAS qualification not performed in this scope.

Manifest PDP6-GCC-PHASE-H-CROSSWORD-MASK-REUSE-20261210-V1158.json
SHA256 aea26ebeeff93b73543fe580b9748a6eda4cef02db7a1e97e045e1906cbe7537.

## Crossword shift reuse

Historical record: PDP-6 GCC Phase H: shared signed crossword shift count V1167.

2026-12-10. V1159 reuses the negative residual in optimized full-word
crossing stores in pdp10_physical_scalar (expr.c). The complementary
shift count is 36 plus the negative residual, allowing existing LSH
indexed effective-address patterns to encode the addition. V1163
forms that count before the aligned zero test, eliminating the need
to keep the positive residual live across the branch. For the native
byte pointer path combine produces P-27 directly. Aligned stores,
narrower widths and physical access ordering retain their contracts.

V1159 H1024 vs V1154:152 changed objects, -968 words,-76464198 ticks,
0 stack delta; four Os cells +4053 ticks each, rejected under unchanged
absolute policy. V1163 H1024:600 exact/272 historical reused/152 fresh
AAP/SIMH PASS, -1774 resident words,-132950516 ticks,0 stack delta,
zero absolute regressions. Both G462 assembly exact to V1154 and both
V202 observer rebinds12 cells/192 marked accesses/576 requests PASS.
V1163 is the private candidate, 8862 fewer summed resident words than
V1038. KCC shorter48/814 textual label pairs; Os18/256 and O2 156/256
relative losses. Production unchanged; clean and legacy gates open.

Manifest PDP6-GCC-PHASE-H-CROSSWORD-SHIFT-REUSE-20261210-V1167.json
SHA256 4eecd0887ef276f3e3dbeccb579e635dd5589081bbdb0be7b3ecd8b2a20a3d61.

## Indirect partial coordinate

Historical record: PDP-6 GCC Phase H: indirect partial coordinates V1188.

2026-12-10. V1179 cost inspection: portable expansion ADD is priced
at12 cost units, shift1 at4, MUL constant6 at20. Reusing the existing
conservative two-instruction ADD price (8) selects shift/add for six
and removes the extra AC10 save from V1175. Broad price change has
four H1024 regressions in multiply10 contexts, so is not retained.

V1183 retains V1175 direct P-indexed shifts for native partial fields
and extends the existing physical coordinate path for proved indirect
word origins, integer-only records and even byte displacement to
non-byte-aligned partial stores (9..35 bits). Evaluate pointer and
index once; compute physical word and bit residual directly. Retain
explicit preserving reads/writes; aligned byte/halfword paths are
unchanged. No extra cost hook or ABI change. V1182 broad experiment
was only inspected in assembly and superseded before qualification.

H1024 vs V1163:592 exact,420 historical reuses,12 fresh PASS;36 changed
objects including24 hash-identical previously qualified V1175 objects.
-445 summed resident words,-109826286 ticks,unchanged stack,zero
absolute regressions. G462 assembly exact. V1187 V194 value fixture
with existing V202 markers:24 cells,48 guest runs,2688 stores and8064
ordered physical requests exact. Each compiler contributes12 cells,
1344 stores/4032 requests. All marked put_h bodies match the H1024
body modulo local label names. Other partial paths not exhaustively
observed. V1183 put_h PDP6 O1 66 vs81, O2/Os 41 vs58 instructions.
Private candidate only, -9307 summed words vs V1038. KCC shorter46/814;
Os18/256, O2 156/256. Production unchanged; clean/legacy gates open.

Manifest PDP6-GCC-PHASE-H-INDIRECT-PARTIAL-COORDINATE-20261210-V1188.json
SHA256 9a4e2ef7b50e6677992fa6a3555f9c695ed0266f469dbfab79a29a15e9ee36de.

## Bitstream rebase

Historical record: PDP-6 GCC Phase H: bitstream rebase under V1236 V1247.

2026-12-10. V1237 applies exactly the V1143 output and instruction
length changes to V1231. Optimized Type166 unrolled logical S=1 HI
stores rotate a saved scratch AC and use initial DPB followed by
15 ROT/IDPB pairs; source and native bypass unchanged. Size-loop
and O0 unchanged. No production padding.

H1024:548 exact/468 reused/8 fresh PASS;16 changed objects,
-928 summed resident words,+1987760 natural ticks,zero stack delta.
12 natural timing losses. V1244 exact cold-body-only comparison,
matching step/opcode counts and memory-request counters and both
emulator guest results; all16 reference maps/ticks restored by
unreachable diagnostic words. V1236 classifies losses placement-only.
G462:454 assembly exact,8 residual373 changed. V1246 all8 exact
body/layout replays PASS,2 natural losses placement-only. V1245
assertion incorrectly excluded unrelated pre-existing ROT; fixed
by comparison with baseline counts, not by changing emitted code.

V1240 672 printer lengths,0 deviations,all sequences identical to
V1147 references. V1241 68 cells,2304 positive and8 negative model
checks. V1242 12 paired contexts,72 images,144 guest executions,
31.45-32.72% lower AAP ticks per store plus repeat control.
V1243 source/model/adapter-identical V202 observer rebuild (different
executable hash),40 cells,608 marked stores,ordered16 RMW requests
each plus pointer-slot read where applicable. No claim for arbitrary
pointer layouts, fault/interrupt restart, full execution traces,
or physical hardware wall time.

KCC shorter36/814 (was44); write_sh/write_uh/ptr_store_sh/
ptr_store_uh PDP6 O1 73->44 instructions, KCC66. Os22/256,
O2 156/256 relative losses unchanged. Total -10903 summed resident
words vs V1038. V1237 private candidate, production unchanged;
clean/legacy/release qualification remains open.

Manifest PDP6-GCC-PHASE-H-BITSTREAM-REBASE-20261210-V1247.json
SHA256 0f59c6d7519875e71e78a359ba0acb95593d0e422da893096d75b41aed98e03c.

## Packed lowpart

Historical record: PDP-6 GCC Phase H: packed lowpart stores V1282.

2026-12-10. V1273 isolates existing CSE-follow-jumps, rerun-CSE and
regmove options. Combined flags reduce change() O1 from89 to77
instructions; rerun-CSE/regmove alone84. V1274/V1275 all256 O1
profiles pass semantic checks, but56/32 absolute regressions;
no default flag change. V1276 retaining every residual leaves
change() unchanged. V1277 tree-level cast removal adds HRRE.
Both assembly-only, not retained.

V1278 uses an existing SI register below a HI lowpart SUBREG
when a discarded assignment to a nonvolatile byte-aligned 16-bit
indirect packed scalar consumes only the low16 bits. Require
optimized nonextended Type166, integral source precision >=16,
no dynamic displacement and explicit lowpart register origin.
The two native byte deposits (or known-origin slice stores)
consume exactly the field bits. Do not remove tree conversions,
widen memory accesses or change the value of an assignment.

H1024:548 exact/464 reused/12 fresh PASS; -20 summed resident
words,-392188 ticks,unchanged stack,no absolute regression.
G462 exact assembly. V1281 reuses V1261 fixture and V142b runner:
48 guest runs,82 input words per run,328 record calls and902
comparison calls; all24 change bodies match H1024 modulo labels.
Selected boundary controls, not exhaustive of all source types
or field layouts. change() O1 89->86 (KCC83), O2 73->72,
Os77->76. KCC shorter36/814,Os22/256,O2 152/256.
Total -11195 summed resident words vs V1038. V1278 private
candidate; no production installation or policy change.

Manifest PDP6-GCC-PHASE-H-PACKED-LOWPART-20261210-V1282.json
SHA256 41c8c352e4d709e5827101c8f6f39d5ba48db08d483222746209defd7a501d46.

## Packed reconstruct

Historical record: PDP-6 GCC Phase H: reuse normalized packed16 loads V1290.

2026-12-10. V1283 expresses exact16 conversion as AND but does not
eliminate the masks. V1284 preserves the full SI load result in a
conversion, but compare normalization adds another mask. V1285
uses AND in both normalizers, removes one mask in change() but
relocates/adds other masks. Assembly-only trials, not retained.

V1286 shares the established indirect packed scalar load helper for
unsigned 16-bit fields. Require optimized local Type166, actual
unsigned precision16, recognized field width16 and byte-aligned
nonvolatile indirect origin without dynamic displacement. Widening
into a larger integer container can use its normalized SI result.
Comparison operand helper accepts a direct field or one preserving
integer widening; bypass duplicate normalization only on success,
retain comparison mode/sign logic. Otherwise use ordinary expansion.
No change to the byte load algorithm, no memory widening or repeated
operand evaluation.

H1024:548 exact/464 reused/12 fresh PASS; -40 summed resident words,
-750780 ticks,unchanged stack,no absolute regression vs V1278.
G462 exact assembly. V1289 reuses V1261 fixture and V142b runner:
48 guest runs,82 input words per run,328 record calls and902
comparison calls; all24 change bodies match H1024 modulo labels.
Selected controls, not exhaustive arbitrary expression contexts
or field layouts. change() O1 86->83 (KCC83), O2 72->68, Os76->73.
KCC shorter34/814,Os22/256,O2 152/256. Largest remaining KCC gaps
are v186 crossing stores and v59x main, five instructions each.
Total -11235 summed resident words vs V1038. V1286 private
candidate; no production installation or policy change.

Manifest PDP6-GCC-PHASE-H-PACKED-RECONSTRUCT-20261210-V1290.json
SHA256 04919b2ed1c9d944c5623cc2cad5a915c9c859fadb2095722d800114f871aff8.

## Os insert mask

Historical record: PDP-6 GCC Phase H: redundant insert masks V1470.

2026-12-11. V1454 production rank census: KCC shorter26/814
(770 GCC shorter,18 equal); actual Os18/256,O2 156/256;
strict including ties Os46/O2 168, O1 zero. Counts are identical
for both DAS modes; KCC compares matched textual instruction lines.

V1463 postreload size-mode fold: a physical SI/BLK insert consumes
only the low field-width bits of its register source. Delete a
redundant AND whose mask retains those bits, optionally the private
preceding copy. Require the temporary dead after the insert, no
address overlap, no address side effects, ordinary temporary AC and
non-AC0 source. The shared predicate checks mode, position and width.
Retain the exact MEM and field, including volatility. Do not change
logical QI inserts, early RTL costs, ABI, runtime or allocator.

H1024 vs V1454:1016 exact/8 reused no-fold,1016 exact/8 fresh
PASS legacy. Both -136 summed resident words/-5921940 ticks/0
stack, zero absolute losses. Native71 wide-word oracle 3259->3217,
raw72 3185->3165 each architecture. Four additional wide-grid
profiles save2/4 words each. G462:452 exact text,8 text-only
changes,2 changed objects, both paired PASS and cross-mode identical,
-16 words/-451200 ticks/0 stack separately. All residual objects
unchanged in each mode. G volatile and V203 grid substitutions
retain the exact field and effective address; only pure register
operations deleted or source register changed. V1467 reuses the
V60B independent word oracle and V202 observer:8 paired profile
executions,1280 marked stores/3456 identical ordered requests,160
exact setter bodies modulo local labels. No universal hardware or
all-CPU claim.

Actual Os14/256 (strict42), O2 156/256 (strict168), KCC26/814
unchanged (O1 unchanged). Remaining actual Os deficits: packed
union identifier4 x5 words, RH18 2 x3, unaligned complex4 x2,
dynamic scalar member4 x1. V1462 legacy reference binding failed
on the old staged compiler hash; V1465 uses V1454 exact postinstall
object evidence, no gate relaxed. V1463 private incremental
candidate; production V1454 remains installed.

Manifest PDP6-GCC-PHASE-H-OS-INSERT-MASK-20261211-V1470.json
SHA256 ef559d1875d1bb51429422d5f41bb3ab0e057b9f478775c1c7fe8272475ea9f6.

## Os halfword join

Historical record: PDP-6 GCC Phase H: direct halfword reconstruction V1484.

2026-12-11. V1476 retains V1463 insert-mask changes and adds
nonvolatile local Type166 size-mode physical word reconstruction.
For the exact 18-bit crossing of a 36-bit field, use a single
RTL IOR of a left shift by18 and a logical right shift by18, with
both inputs direct constant-address SI MEMs. Output HRLZ then HLR
(two words). Keep the original read order. No volatile input,
side-effecting address, register-source, extended address or other
width admitted. Preserve the existing validated symbolic address
for static declarations with EXPAND_CONST_ADDRESS and reuse the
physical slice helper; all other accesses use the old path.

V1472 broad reg/mem recognition improves identifier by8 words but
causes eight focused absolute losses, rejected. V1474 constant
MEM restriction removes losses but misses the identifier because
flag_force_addr materializes addresses early. V1476 retains legal
direct addresses for the intended crossing, 48 focused PASS.

H1024 vs V1463:12 changed objects, no absolute loss in either DAS
mode. Native71/raw72 base/PDP6: identifier -8 each, union width
-4 each, packed pointer words -1 each. Total -52 words,
-678856/-674856 ticks (no-fold/legacy),0 stack. Cumulative -188
words vs installed V1454. G462:332 exact assembly,128 object
identical with text changes,2 changed packed pointer words
programs paired PASS,-2 words/-9222 ticks/0 stack, identical
objects across assembler modes. Residuals unchanged in each mode.
Existing V60C, V192 and identifier value/layout oracles retained.
No new physical transaction claim; volatile inputs excluded.

Actual Os10/256 from14 (strict38 from42). O2 160/256 from156
(strict172 from168), solely faster Os in four profiles; O2 itself
unchanged. KCC26/814 (O1 unchanged), O1 vs O0 all faster.
Remaining Os: RH18 2x3 words, unaligned complex4x2, dynamic
scalar member4x1. V1291 remains unimplemented. V1476 private
incremental candidate; V1454 production unchanged.

Manifest PDP6-GCC-PHASE-H-OS-HALFWORD-JOIN-20261211-V1484.json
SHA256 5b2dce08ee5545c4431faa53576d8e2f5643a838a78386c9e3980ddd013bcddf.

## Os selector load

Historical record: PDP-6 GCC Phase H: size selector load V1502.

2026-12-11. V1495 retains V1486. Packed Unaligned Complex
kept the constant 27 across possible calls and added a callee-saved
AC and duplicate restore operations. Reuse the V1171 indexed shift
patterns and the V1175 physical scalar helper for nonvolatile local
Type166 Os full-word loads at native byte boundaries.

For canonical P in 0,9,18,27, residual = 27-P. Negate P once.
The first LSH has count 27-P; the second has count -9-P,
corresponding to logical right shift 9+P. The second physical word
is read only for P<27 (exactly residual>0). The original address
construction, access ordering, field width and return bits remain
unchanged. No modification of volatile or extended lowering,
pointer adjustment, ABI, runtime or global register allocation.
The existing V60 packed complex oracle covers every incoming byte
position; V197 checks finite SF and independent physical layout.

48 focused cases pass. Both H1024 DAS modes pass,28 changed vs
V1486, -124 words/-34187768 no-fold or -34208168 legacy ticks,
-4 summed stack, zero absolute loss. Unaligned complex -4 words
and -1 stack each; complex words -3, crossword -4, embedded
and parameter pair -4 each, SF parameter -8, SF -4 each
(four profiles per group). G462 exact assembly; V1501 binds
the retained V1492/V1482 evidence to unchanged assembler identities.
No new physical transaction claim.

Cumulative vs production V1454: -416 words, -42333182 no-fold
/-42349582 legacy ticks, -4 summed stack. Actual Os4/256 from8
(strict32 from36), O2 160/256 (strict172), KCC26/814 unchanged.
Only dynamic scalar member4x1 remains among actual Os deficits.
V1291 stores remain open; the present crossword gains are loads.
V1495 private incremental candidate; clean release gates open.

Manifest PDP6-GCC-PHASE-H-OS-SELECTOR-LOAD-20261211-V1502.json
SHA256 644a300a5a90479b829a901e8d8125b93baf8e56d976df710e76b7ffdf3256d0.

## O2 indexed physical load

Historical record: PDP-6 GCC Phase H: indexed physical load V1939.

Resume O2 rank work from frozen V1923 Os reference. The six largest
packed pair/DI/SF families account for approximately 91 percent of
the accumulated positive model-time rank gap.

V1933 extends the existing local indexed physical load selection to
O2. Retain the prior direct-origin restriction for volatile native18
loads, and leave all store lowering unchanged. V1935/V1936 H1024
both DAS modes PASS; 40 changed O2 objects, all other levels object
exact. Delta against V1923 (resident words/model ticks/peak stack):
nofold -114/-61596874/-2; legacy -114/-61564006/-2. No absolute
losses. V1937 G462 assembly identical.

O2 rank154 -> 150/256 deficits; O1 zero. Four relative Os deficits
(one word each) arise solely because O2 has become smaller; Os
objects unchanged. Under V1809 the nonstrict ranks are phase
completion gates; reconcile Os after O2, without absolute waivers.

V1933 experimental join/clear expansion changes failed recognition
because the corresponding MD guards were not extended. Not integrated.
V1934 separate pair-shift probes retain physical order and use existing
signed indexed LSH counts instead of materializing both complementary
counts. All three O2 matrices pass semantically: load -282/-114799771/-2;
store -297/-35344900/0 but one V202 +967-tick absolute loss; combined
-583/-135862497/-14 with zero absolute losses and O2 rank146/256.
These are independent nofold probes versus V1923, not cumulative
gains. The pair changes require combined qualification before promotion.

V1933 Indexed is a private scoped candidate. Existing physical observer
rebind, independent KCC comparison, relative reconciliation and clean
release remain open. No production installation; V1454 unchanged.
Rebuild using the exact manifest source overlays on V1892 root.

Manifest PDP6-GCC-PHASE-H-O2-INDEXED-PHYSICAL-LOAD-20261211-V1939.json
SHA256 0118273f179689fa7bcb25c7db7933582529b7feb4c4aa566982cec0d2d4055a.

## O2 os pair shift shared

Historical record: PDP-6 GCC Phase H: common O2/Os indexed pair shifts V1953.

V1938 combines V1933 indexed physical loads with the existing signed
indexed LSH forms for dynamic pair residuals. Use bit-36 on loads,
and -bit / 36-bit on stores, instead of materializing both complementary
counts. Retain the aligned path, raw pair semantics and physical
load/store ordering. O0/O1 lowering is unchanged.

O2-only V1940/V1941 H1024 both DAS modes PASS; 52 changed O2 objects
relative to V1933, all other levels exact. Delta resident words/model
ticks/peak stack: nofold -583/-134292671/-14, legacy -583/-134296311/-14.
No absolute losses. G462 V1942 assembly identical. O2 rank144/256,
Os12/256 deficits with 120 excess words.

Shared V1944/V1945 enables the same lowering under Os. H1024 both
DAS modes PASS; 52 additional Os objects changed, all other levels
exact to O2-only. Additional nofold delta -616/-131094746/-12,
legacy -616/-131088940/-12. Zero absolute losses. G462 V1946
assembly identical. Relative to V1923, combined nofold savings are
1313 words/326984291 model ticks/28 summed peak stack words.
Shared O2 rank150/256 (12 ties), Os4/256 (33 ties), six excess words:
Base DI Roots2 and Pair Parameter1 per ABI. O1 zero deficits.

V1943 and V1949 reuse the existing V202/V203 physical observer for
O2 and Os respectively. 32 control/candidate profiles PASS,512 marked
intervals/1584 exact ordered requests. O2 observer evidence applies to
the shared compiler by exact H object identity. Scope remains the
four marked accessor bodies and their physical requests, not all H
objects. No new observer or access policy.

Shared V1938 is the private candidate; the O2-only option remains
recorded for comparison. Absolute gates unchanged; V1809 relative
ranks are phase completion gates. Independent KCC comparison and
consolidated release still open. Production V1454 unchanged. Rebuild
using the manifest overlays on the V1892 source root.

Manifest PDP6-GCC-PHASE-H-O2-OS-PAIR-SHIFT-SHARED-20261211-V1953.json
SHA256 5970f8eca44dcbfd076dde940f1a274900b48110f028e1f990d978159a3c1064.

## Scalar mask native18

Historical record: GCC PDP-6 Phase H: scalar mask and native18 selector V2123.

### Policy

For local Type166 O2/Os full scalar-word loads, omit the first
physical word's suffix mask when the following left shift discards
all unwanted high bits. Preserve word accesses and raw representation.
On O2 extend the existing V1587 native18 scalar-member deferred
selector rule, using the established typed adjustment helper. The
canonical initial left half is installed after the word-coordinate
addition; the existing residual carrier preserves Y wrap semantics.
No new verification scheme or ABI change.

### Experimental boundaries

V2107 mask elision on V2093 passes512 O2/Os profiles,88 changed,
-96 words/-7848570 ticks/0 stack,zero absolute losses. Combining
with V2096 union loads gives four absolute size/time losses.
V2109 known-cross branch omission causes eight timing losses in
each size/shared variant. Neither alternative is adopted. The
initial V2110 nofold reuse path error was corrected by V2114.
V2115 extends deferred native18 selector to O2;256 profiles PASS,
12 changed,-60 words/-8952144 ticks/0 stack relative to V2107.

### Qualification

V2117/V2118 H1024 each PASS,100 changed (56 O2,44 Os). Relative
to V2106: nofold -156 resident words/-16800714 model ticks/0
stack; legacy -156/-16791434/0. No absolute regressions. G458
exact assembly, four changed pointer-word lowering cells replayed
using V169/V588 oracles: V2116 16 PASS,zero metric changes in
both DAS modes. V2119 G462 exact to V2107. V373 eight corrected
passes and eight expected control failures reproduced.

V2121 reuses V1593 defined C fixture:64 PASS, all optimization
levels, both ABIs and architectures, both emulators, control and
candidate. V2122 reuses V1594/V142b synthetic wrap oracle:
64 PASS,30720 checks,zero expected mismatches; four O2 emitted
address bodies changed. V202/V203 transaction objects are exact
in both H modes; retain previous physical observations by identity,
not fresh observation of the changed scalar accesses.

O1 and Os satisfy all256 comparisons. Os42 ties nofold,44 legacy.
O2 has112 remaining violations,20 ties,124 wins. Positive gap
2960072812 ticks nofold,2961584612 legacy. Fresh KCC, scalar-specific
ordered physical observations and consolidated clean release remain
open. V2115 is a private scoped candidate; installed V375 unchanged.

Manifest PDP6-GCC-PHASE-H-SCALAR-MASK-NATIVE18-20261212-V2123.json
SHA256 77f3c208589b89414f0ecd03248e2465903ca362c9184b9e596aafaa38dba60e.

## Even named byte load

Historical record: GCC PDP-6 Phase H: two-position named byte loads V2172.

### Policy

For local Type166 O2, reuse the existing V793 mutually exclusive
skip/LDB sequence when a named allocation has a byte-aligned
9-bit field, proven even dynamic byte displacement and both
possible positions within one physical word. The earlyclobber
destination protects the predicate and effective address until
the second skip. Exactly one LDB executes; preserve existing
signed extension. Keep the original Os admission and all store
predicates unchanged. No new verification scheme.

### Experimental boundaries

V2162 coarse regmove suppression by parameter-frame criteria has
68/44/80 absolute losses (leaf/large/args). V2163 broad even-field
loads save248 words/293204230 ticks, but six absolute stack losses
and two relative size deficits remain. Initial V2164 probe-script
replacement assertion corrected in V2165. The volatile-only and
aligned-byte-only broad variants each have six absolute losses.
Named volatile loads pass absolute gates but open two Os deficits.
V2166 named byte-aligned 9-bit loads pass256 O2 profiles,16 changed,
-154 words/-69559394 ticks/0 stack,zero absolute losses. Unsigned
restriction saves fewer words and ticks; single-stride restriction
is object-neutral. V2167 restricts the MD change to loads and
preserves the original Os predicates; reproduces V2166 metrics.

### Qualification

V2168/V2169 H1024 each PASS,16 changed exclusively O2, both modes
-154 resident words/-69559394 model ticks/0 stack vs V2161.
All462 G assemblies match V2161. V373 eight corrected passes and
eight expected control failures reproduced. V202/V203 transaction
objects remain exact in both modes; previous physical evidence
rebound by identity, not a fresh observation of changed byte loads.

O1 and Os satisfy all256 comparisons. Os48 ties nofold,50 legacy.
O2 has82 remaining violations,20 ties,154 wins. Positive gap
119293844 ticks nofold,120805644 legacy. Nofold gap down32.7
percent from V2161. Parameter Array31063028 and Mixed Stride
30488294 ticks account for51.6 percent of the remaining gap.
Independent KCC compilation, scalar-specific physical observation
and consolidated clean release remain open. V2167 private scoped
candidate; installed V375 unchanged.

Manifest PDP6-GCC-PHASE-H-EVEN-NAMED-BYTE-LOAD-20261212-V2172.json
SHA256 680bfccaf9ff4bd9aa5fc757b94f1fab952de5d0afbc748a21af76b43dc90bf5.

## Even generic load

Historical record: GCC PDP-6 Phase H: generic-cost two-position loads V2184.

### Policy

Extend the local O2 V2167 two-position same-word load rule under
the existing generic PDP-6 cost model. Admit named volatile
fields, and byte-aligned nonvolatile parameter fields of nine
bits. Keep the existing named-byte eligibility on both cost
models, the proven even displacement and same-word requirements,
and the earlyclobber protection of predicate and effective address.
Exactly one load executes. Preserve signed extension, Os admission
and all store predicates. No new verification scheme.

### Experimental boundaries

V2173 named volatile generic loads pass256 O2 profiles, two
changed,-12 words/-80005576 ticks/-4 summed stack peaks. Ordinary
parameter loads on both cost models produce two native size/stack
losses. Generic parameter admission without the volatility guard
produces two base stack losses. Reject both broad alternatives.
V2175 combines the generic named volatile rule and nonvolatile
aligned parameter byte loads;256 O2 PASS, four changed,
-14/-83006716/-4,zero absolute losses.

### Qualification

V2176/V2177 H1024 each PASS, four changed exclusively base O2.
Relative to V2172: nofold -14 resident words/-83006716 model ticks/
-4 summed stack peaks; legacy -12/-82921296/-4. All462 G assemblies
exact. V373 eight corrected passes and eight expected control
failures reproduced. V202/V203 exact objects in both H modes;
previous physical evidence rebound by identity, not a fresh
observation of changed scalar loads.

O1 and Os satisfy all256 comparisons. Os48 ties nofold,50 legacy.
O2 remains82 violations,20 ties,154 wins. Positive gap116292704
ticks nofold,117804504 legacy. Most timing savings occur in
already-winning cells. Independent KCC compilation, scalar-specific
physical observation and consolidated clean release remain open.
V2175 is a private scoped candidate; installed V375 unchanged.

Manifest PDP6-GCC-PHASE-H-EVEN-GENERIC-LOAD-20261212-V2184.json
SHA256 ed8ebb3df8f9878c6093411d2dc7b958eabc2844f37f0f64f0febae3e0946c40.

## Even record byte store

Historical record: GCC PDP-6 Phase H: two-position record byte stores V2189.

### Policy

For local Type166 O2, admit the existing V793 mutually exclusive
skip/DPB store for a named RECORD_TYPE allocation and a byte-aligned
9-bit field. Require proven even dynamic byte displacement and both
possible positions within one physical word. Exactly one DPB executes.
Reuse the existing store pattern, preserving its memory operand,
predicate and source value. Retain the original Os predicate and
the V2175 load rules. No new verification scheme.

### Experimental boundaries

V2180 broad named byte stores and named volatile stores each cause
four stack losses relative to V2175 and reopen relative Os deficits.
Reject both. V2181 record-only aligned byte stores pass256 O2 cells,
12 changed,-212 words/-19025798 ticks/0 stack,zero absolute losses.
Ordinary-only restriction passes but saves less (-128/-8580024/0).
V2183 uses matching source and generated build, extends the original
store MD condition without altering Os eligibility, and reproduces
V2181 focus metrics.

### Qualification

V2185/V2186 H1024 each PASS,12 changed exclusively O2. Both DAS
modes relative to V2184: -212 resident words/-19025798 model ticks/
0 stack. No absolute regressions. All462 G assemblies match V2184.
V373 eight corrected passes and eight expected control failures
reproduced. V202/V203 exact objects in both H modes; retain previous
ordered physical observations by identity, not a fresh observation
of changed scalar stores.

Combined V2184/V2189 improvement over V2172: nofold -226 resident
words/-102032514 ticks/-4 summed stack peaks; legacy -224 words/
-101947094 ticks/-4. O1 and Os satisfy all256 comparisons. Os48
ties nofold,50 legacy. O2 remains82 violations,20 ties,154 wins.
Positive gap97930786 ticks nofold,99442586 legacy. Parameter Array
27684952, SF Parameter13396156, Mixed Stride12503312 and AC0
Crossword11934144 ticks are the largest remaining nofold gaps.
Independent KCC compilation, scalar-specific ordered physical
observation and consolidated clean release remain open. V2183
private scoped candidate; installed V375 unchanged.

Manifest PDP6-GCC-PHASE-H-EVEN-RECORD-BYTE-STORE-20261212-V2189.json
SHA256 1ccda3607a6cb109565b4e6c85065dae9779183906ab4d83e7844d8720930ad4.

## Scalar param native store

Historical record: GCC PDP-6 Phase H: scalar parameter stores V2212.

### Policy

Extend the established V2190 physical word-coordinate path to
nonvolatile full scalar-word stores with the same word-addressed
parameter memory home, byte-aligned field and proven even byte
displacement. Admit stores at Os and under the existing native
PDP-6 O2 speed cost model. Preserve V2190 loads, generic O2 stores
and volatile stores. No new verification scheme.

### Experimental boundaries

V2203 shared-load alternatives leave two nofold Os deficits.
V2204 ordinary and volatile byte-field admission each produces four
absolute one-word losses in Parameter Pair; combined admission
passes absolute gates but leaves two Os deficits and increases the
positive timing gap. V2206 moving the constant frame displacement
past the dynamic index causes four/eight absolute losses. Reject
these alternatives. V2207 Os-only store admission saves60 words
and8544960 ticks but increases the positive timing gap. Native
O2 plus Os admission passes512 focus profiles, six changed,
-86 words/-13377860 ticks/0 stack, zero absolute losses.

Generic O2 shared stores remain unqualified: V2196 leaves two
one-word legacy Os deficits. The new policy does not repair that
generic transformation; it limits store admission to the qualified
cost-model scope without special-casing fixtures or DAS modes.

### Qualification

V2208/V2209 H1024 each PASS, six changed (four Os, two native O2).
Both modes relative to V2202: -86 resident words/-13377860 model
ticks/0 stack. No absolute regressions. All462 G assemblies match
V2202. V373 eight corrected passes and eight expected control
failures reproduced. V202/V203 objects exact in both modes;
previous ordered physical evidence rebound by identity, not a
fresh observation of scalar parameter stores.

O1 and Os satisfy all256 comparisons. Os48 ties in each mode.
O2 remains80 violations,20 ties,156 wins. Positive gap87275178
ticks nofold,88999768 legacy. Independent KCC compilation,
scalar-specific physical observation and consolidated clean release
remain open. V2207 private scoped candidate; installed V375 unchanged.

Manifest PDP6-GCC-PHASE-H-SCALAR-PARAM-NATIVE-STORE-20261212-V2212.json
SHA256 6df42d801553d6b428a00e2eb23b4a120656c9b8a17908b92a070c3cb71515c5.
