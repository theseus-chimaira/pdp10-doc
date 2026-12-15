# PDP-6 GCC Phase H addressing and selector optimization

The records cover symbolic origins, native byte and halfword selectors, record coordinates, frame addresses and index reuse. Preserve representation, wrapping, address validity and access semantics.

Current campaign results: [O2](GCC-PDP6-O2-OPTIMIZATION.MD) and [Os](GCC-PDP6-OS-OPTIMIZATION.MD). The following original records retain their historical candidate identities, measurements, commands and scope.

## Selector mask

Historical record: PDP-6 GCC Phase H: selector mask V832.

2026-12-09. V808 identified a missing proof case in the existing
bounded local selector walk: an AND with a constant whose left half
is zero proves the old selector was cleared. Later constant ORs are
already accumulated. V819 isolates this proof improvement, retaining
all existing control-flow, register-definition and I/X guards.

| PDP6 ABI71 Os | V806 words | V819 words | Saved ticks |
| --- | ---: | ---: | ---: |
| packed-qi-array-v1 | 1076 | 1070 | 29606 |
| packed-param-array-v189 | 1230 | 1182 | 4142746 |
| scalar-domain-v172 | 2007 | 1977 | 34636088 |

V819 full H 1012 exact and 12 reused exact passes; all 12 smaller and
faster, stack unchanged, -336 summed words. No regression. Ranks
O1 256/0/0, O2 92/12/152, Os 198/34/24 unchanged. V822 462 extra G
exact. V821 extends V617 selector test with four masked positive and
negative checks; 4098/4098. V812 tests native/logical exact16 and
native18 pointers including merged and reloaded cases. V823/V829
32 guest passes each. V820 clean runtime and 11 generated files exact;
V824 1024 H, V825 462 G exact. V830 installed cc1 only, 12 postinstall
exact and freestanding selector PASS. V831 8 registered passes.
Commit 177dc9eb5c0931a2011f6dc29b5f5a8275e7121d, not pushed. V826 814 labels, 98 KCC shorter,
22 ties, 694 GCC shorter. O1 all 80 faster, KCC smaller12/stack19.

Separate V809 examines known native halfword stores before generated
movhi's private RTL sequence. V814 instead emits constant physical
slice from proven P/S and masked Y. Conservative whole-word MEM,
volatile preserved. V809 and V814 respectively -996 and -1020 words
vs V806 over 24 smaller/faster cells, no absolute regression. Each
8 changed additional objects independently requalified, 32 boundary
guest passes. copy_v60l 104 -> 33 -> 32 mnemonic lines vs KCC36.
V814 PDP6 ABI71 O1 625 words/3092854 ticks, O2 and Os both 624 words/
2846240 ticks, same exact objects. KCC650 words. Four new O2/Os rank
ties; no policy relaxation or artificial degradation. V817 removes
redundant stack address mask where proven zero, focused only; ties
remain. Store variants not promoted. Continue genuine size/speed
improvements and ac0-crossword/mixed-stride. No isolated physical
rollover or non-PDP6 requalification. Phase H open.

Manifest PDP6-GCC-PHASE-H-SELECTOR-MASK-20261209-V832.json
SHA256 f673ba297d5f0aaa0294dc48fb16dca7388a81fad68b9cbac98da487fc6dfa3b.

## Known packed origin

Historical record: PDP-6 GCC Phase H: known packed origin V849.

2026-12-09. V833 obtains the native S=9 selector from the existing
bounded local pointer proof. Only P=0/9/18/27 and I/X=0 are accepted.
Constant field offsets, widths 10..36, use the existing physical
constant slice load/store implementation. Fresh word MEM preserves
volatility and avoids stale narrow attributes. Dynamic or unproven
origins retain existing lowering. No ABI or policy change.

| PDP6 ABI71 ac0-crossword | V832 words | V833 words | V833 ticks |
| --- | ---: | ---: | ---: |
| O1 | 2000 | 1925 | 137024423 |
| O2 | 1956 | 1883 | 136376119 |
| Os | 1863 | 1802 | 132126177 |

V833 1012 exact and 12 reused independently qualified passes, all
smaller/faster; -836 summed words, two lower-stack cells. No regression.
V834 450 exact assemblies, 12 object identical. V837 fixture tests all
four byte origins, constant positive/negative advances, unknown pointer,
neighbor preservation and independent byte oracle. Initial AAP O0 1M
step limit insufficient; V839 uses 4M, same fixture/assertions. 32 passes.
V840 clean runtime and 11 generated files exact. V841 1024 H and V842
462 G exact. V843 32 guest passes. V845 installed cc1 only, 12 postinstall
exact and freestanding selector PASS. V846 8 regular SIMH passes.
Commit 6684256da992dd6b2ac8d3ac5bf1cf4da5629b22, not pushed.

H ranks unchanged 256/0/0, 92/12/152, 198/34/24. V847 inventory 814
labels, 695 GCC shorter, 22 ties, 97 KCC shorter. check_2 383 vs KCC326.
All 80 comparable O1 cases faster in GCC; KCC smaller12/stack19.
V835/V838/V844 constant pointer advances are still experimental; one
extra saved AC in packed-qi-array, despite resident savings. V814 ties
still open. No isolated rollover or non-PDP6 requalification. Phase H open.

Manifest PDP6-GCC-PHASE-H-KNOWN-PACKED-ORIGIN-20261209-V849.json
SHA256 0d01f1e39ec299f04f567bf612a096f9e2646e1862db4fd058e3e7253192b8e9.

## Symbolic byte advance

Historical record: PDP-6 GCC Phase H: symbolic byte advance V862.

2026-12-09. V851 extends the existing bounded selector walk with an
optional symbolic origin and encoded addend result. Copies and upper-half
constant ORs preserve symbolic identity. A relocatable native pointer
literal or MOVEI of a symbolic word origin can be reconstructed when
P/S and constant displacement are known and I/X=0. Reject low-half OR,
unknown masked origins, control-flow boundaries, partial definitions,
and computed bases for literal reconstruction. Reuse existing typed
advance for other bases. No new instruction pattern or ABI change.

V838/V844/V848 could materialize an additional computed stack pointer
across calls, adding one saved AC in eight packed-qi-array cases. V851
limits literal folding to genuinely symbolic origins, retaining the
full ac0 savings without the additional live register. No global policy
change or test-specific gate.

| PDP6 ABI71 ac0-crossword | V849 words | V851 words | V851 ticks | Stack |
| --- | ---: | ---: | ---: | ---: |
| O1 | 1925 | 1756 | 121624150 | 9 |
| O2 | 1883 | 1716 | 121135025 | 12 |
| Os | 1802 | 1675 | 119235272 | 12 |

V851 1012 exact and 12 reused independently qualified passes, all
smaller/faster; -1856 summed words, four lower-stack cells, no regression.
V852 462 extra G objects exact. V853 existing V837 byte oracle 32 guest
passes. V856 extends V821 proof, 4123/4123 checks. Initial V855 GDB
convenience-variable collision with host $sp fixed in test only.
V854 clean runtime and all 11 generated files exact. V857 1024 H and
V858 462 G exact; V859 32 production guest passes. V861 installed cc1
only, 12 postinstall exact, freestanding selector PASS. Commit 8c067c840aa9196629ba4b7dbca871a4f749e038,
not pushed. Existing V837 registered fixture unchanged.

H ranks unchanged 256/0/0, 92/12/152, 198/34/24. V860 inventory 814
labels, 698 GCC shorter, 22 ties, 94 KCC shorter. check_2 265 vs KCC326.
GCC O1 faster in all 80 comparable cases; KCC smaller10, lower stack19.
No isolated physical rollover or new non-PDP6 qualification. V814 ties
still open. Continue mixed-stride, packed-param-array, mixed-align.
Phase H open.

Manifest PDP6-GCC-PHASE-H-SYMBOLIC-BYTE-ADVANCE-20261209-V862.json
SHA256 7d9eb24e7b8096711fc7ef817953c63df0d0e30d71736e5b745eb3a317331cec.

## Integer record coordinate

Historical record: PDP-6 GCC Phase H: integer record coordinates V883.

2026-12-09. V872 recognizes word-origin single record allocations and
by-value parameter memory homes with even non-word byte displacement.
Reuse the two-position physical scalar path for integer-only records;
exclude mixed pointer, floating, pair and union representations.
V863 broad coordinate route grows packed-record-byte-position. V864
retains even strides but has 24 absolute regressions in full matrix;
V869 and V870 narrower trials retain stack regressions. V872 avoids
these by sharing homogeneous integer field coordinates.

| PDP6 ABI71 | O1 words | O2 words | Os words |
| --- | ---: | ---: | ---: |
| mixed-byte | 1103 | 1007 | 992 |
| mixed-stride | 1058 | 1041 | 1000 |
| param-array | 978 | 962 | 927 |

V872 988 exact, 36 reused independently qualified passes, all smaller,
faster and lower-stack; -9658 summed words. V873 462 extra G exact.
V874/V879 V867 byte oracle 32 guest passes each. V875 clean runtime and
11 generated files exact. V876 1024 H and V877 462 G exact. V881 installed
cc1 only, 12 postinstall exact, freestanding selector PASS. V882 8
registered passes. Commit c4baee45938bb1f473396da6944ae0205188210d, not pushed.
H ranks O1 256/0/0, O2 92/12/152, Os 202/34/20. V878 inventory 814
labels, 717 GCC shorter, 22 ties, 75 KCC shorter. GCC O1 faster in all
80 comparable cases, KCC smaller5/stack19. V814 ties and indirect
word origins remain open. No isolated rollover/non-PDP6 requalification.
Phase H open.

Manifest PDP6-GCC-PHASE-H-INTEGER-RECORD-COORDINATE-20261209-V883.json
SHA256 daf1618b2d0209ecb1cd7748ebf9bf4e2b968dda3200090e557320c7ffa54be5.

## Indexed speed

Historical record: PDP-6 GCC Phase H: indexed physical slices and induction costs V952.

2026-12-10. V945 retains V943 local symbol+index physical effective
addresses in Os or when expensive optimization is available. The
address is validated, and physical MEM attributes are preserved.
The loop cost hook prices the otherwise omitted tied-subtraction
copy of an invariant minuend. An immediately negated, short-lived
subtraction is excluded from that extra copy price: combine can
fold it into opposite subtraction or addition. This avoids a new
long-lived induction AC in scalar transaction helpers. V943 had
ten one-word stack regressions; V945 removes all ten. No workload,
ABI, runtime or rank-policy change.

V945 H matrix: 954 identical, 24 reused, 46 freshly qualified
changed cells, all1024 PASS. 50 smaller,56 faster,6 lower stack;
-112 summed resident words, no size/time/stack regression.
Strict rank counts O1 256/0/0, O2 94/12/150, Os 208/30/18.
Eight improvements, no worsening; indexed-bitfield O2 beats
Os by6300 ticks on PDP6 both ABIs. Packed nested root Os improves
from three words larger to one word smaller in both PDP6 profiles;
packed word stride Os resolves four ties. Wide transactions improve
O2 rank in two PDP6 profiles. O1 objects and KCC O1 comparison
unchanged; GCC Os remains smaller in all80 compared cells.

V946 clean build reproduced all1024 V945 target objects, ticks and
stack measurements. V947 434 extra G assemblies exact,14 further
objects identical,14 changed; V948 replays all14 (28 guest PASS).
V949 uses existing V60A static validators and V202/V203/V206
physical observers on changed profiles: 8 static and12 dynamic
profiles,192 intervals PASS. V947 prior clear fixture32 guest PASS,
192 intervals/320 requests. V950 installs only cc1, all70 changed
objects exact postinstall, freestanding selector PASS. V951 three
prior fixtures96 guest PASS and24 registered SIMH PASS; four actual
O2 stack counters retained. Clear and volatile-halfword observers
1984 intervals/3400 requests total PASS. No new observer or policy.

Commit 0f2b9122706cfec039c6ab8f723c7cf689600973, not pushed.
cc1 SHA256 bb45b8aed9f345bba6c3510aabbb984de5324749c133af8959858d46d2b85af7.
Manifest PDP6-GCC-PHASE-H-INDEXED-SPEED-20261210-V952.json SHA256 218d54ce366bced3b26a96d6cafcef017da575f14d1c7ee80bd62783396769f5.

## Stack slices

Historical record: PDP-6 GCC Phase H: proven native stack slices V965.

2026-12-10. V957 rebases V923 on V952. Bounded local RTL proof
recovers native HI (16/18) and QI (9, stable frame only) stores;
fixed virtual frame addresses avoid reconstructing byte pointers.
Fresh physical MEM retains volatility and conservative aliasing.
The bounded unsigned comparison recovery feeds existing loop
reversal, not an additional counter. Os postreload zero-extending
frame-to-word copies use LDB and share the existing literal. V955
did not match the pre-reload memory destination; V956 general
extraction saved 16 additional summed words but increased time in
12 Os cells. V957 scopes the lowering to complete memory copies.

V957 H: 912 exact,18 reused,94 fresh PASS;112 smaller and faster,
12 lower stack, -1580 summed resident words, no absolute regression
or new relative deficits. Ranks O1 256/0/0, O2 94/12/150,
Os 208/30/18 unchanged. Addressed-stack 699->622 O1,698->617 O2,
647->615 Os; O2 2867063->2138143 ticks, Os 2138835 ticks,
stack unchanged67. All80 native71 GCC O1 faster than KCC,77 smaller;
Os smaller80/80. KCC remains unchanged.

V958 clean build1024/1024 exact V957 objects. V960 324 G assemblies
exact,118 more object-identical,20 changed; V961 40 guest PASS.
V962 14 physical request profiles,224 intervals PASS with existing
V202/V206 oracles. V959 new signed/unsigned stack, neighbor and
loop-boundary fixture:32 candidate and32 clean-build guest PASS.
Prior three fixtures96 clean-build guest PASS;1984 observed
intervals/3400 requests PASS;4 actual counter spills retained.
V963 installs only cc1,112 changed objects exact postinstall,
freestanding selector PASS. V964 new fixture32 installed guest PASS
and8 registered SIMH PASS. Runtime and ABI unchanged.

Commit a37871430324b19b42e652fc1ae46c6df16eece3, not pushed.
cc1 SHA256 b81d8cde4e7f3f8df40d44ee026416ab8cb4fd0dbf0981eb56c6d53324a3fcd9.
Manifest PDP6-GCC-PHASE-H-STACK-SLICES-20261210-V965.json SHA256 450a61125b76d942b4a38351f2a28306d3fa220bed11fc388ac6a6360fcec93f.

## Short folds

Historical record: PDP-6 GCC Phase H: native loads and single residual steps V979.

2026-12-10. V967 extends the existing physical accumulator
extension proof to the explicit UNSPEC_NATIVE_BYTE load/forwarding
contract. LDB clears all bits above the native byte width, so the
existing pre-shortening elision pass can remove a redundant extension.
V969 enables the already qualified single residual IBP for two-slot
pointers in every optimized Type166 mode. After the zero-remainder
test, no countdown or back branch is needed. Unknown selectors keep
carry protection; no record pointer is assumed to have word origin.
V968 generalized symbolic folding and V970 proposed a tied HRLI
combine pattern; neither adds focused savings. Excluded from V971.

V967: H1024, -248 resident words, no absolute/rank regressions.
V969: 908 exact,48 reused,68 fresh PASS;116 smaller/faster,4 lower
stack,-964 summed words, no absolute regression. O2 rank improves
4 dynamic-scalar-member profiles, O1/Os ranks unchanged.
V971 clean build reproduces all1024 V969 objects. Runtime/ABI unchanged.
V973 448 extra G assemblies exact,12 more objects exact,2 changed
short16 pointer scaling. V974 first replay used wrong startup;
V975 correct existing crt0.s and semantic_fail_id,4 guest PASS.
V972 native9/16/18 load and signed displacement fixture:32 candidate,
32 clean-build,32 installed guest PASS. V974 four prior fixtures128
guest PASS,1984 observed intervals/3400 requests,4 actual spills.
V976 only cc1 installed;116 postinstall exact,freestanding PASS.
V978 new registered8/8 PASS.

V966/V977 KCC label inventory: 814 spans, GCC shorter721->729,
KCC shorter71->65, equal22->20. Counts are textual instructions
not actual encoded words. All80 native71 GCC O1 faster,77 smaller;
Os smaller80/80. Short-window exploratory scan finds 222 adjacent
HRRZ-self/TLO windows in repeated optimized profiles; V970 does not
cover their actual RTL forms. Continue general 2--5 instruction
folds, preserving flags, memory accesses, skip boundaries and liveness.

Commit d959effe9b51967822b41dd5981340a3caa67d2c, not pushed.
cc1 SHA256 28d140aa2dc31ca4be15a69cc1a7c4abe1c4915752b0996639436687ed2803f4.
Manifest PDP6-GCC-PHASE-H-SHORT-FOLDS-20261210-V979.json SHA256 81cbc2d5a2eeb0586cd75ad4c1e221c283a7b2b99f22b8523c48494be5bd1beb.

## Narrow slot wrap

Historical record: PDP-6 GCC Phase H: narrow slot construction V1198.

2026-12-10. In pdp10_dynamic_addr_expr_byte_pointer, the local
register/memory origin path used HRRZ, full-word ADDI, TLO. Carry out
of 18-bit Y can leak into I/X before installing P/S. V1190 uses
MOVEI of the indexed address, which prevents this, but generic
address materialization caused28 absolute performance regressions.
V1193 names and directly emits the existing masked indexed MOVEI
pattern (sum AND RIGHT_HALF) for nonextended local origins. It
also extends the existing V613 bounded no-carry proof to optimized
native6..8-bit residual runs, only where the actual P/S/I/X proof
succeeds. The at_uchar6 slot3 still requires the guarded carrier.

V1192 reuses V142b divmod oracle with exact emitted narrow functions
and raw synthetic pointer words, not out-of-object C accesses.
V1183 expected mismatches1728/12960; V1190 12960 exact checks.
V1193 V1195/V1197 17280 exact checks on AAP/SIMH across16 profiles;
all emitted bodies match H1024. H1024 548 exact/380 reused/96 fresh
changed PASS; -504 summed words,-35513106 ticks,unchanged stack,
zero absolute regressions. G462 exact assembly. at_char7 O1 24->18,
at_char8 16->12,at_uchar6 unchanged22. KCC shorter44/814; Os26/256
(8 additional relative losses), O2 156/256. Total -9811 summed
resident words vs V1038. Private candidate, production unchanged;
clean/legacy and remaining release gates open.

Manifest PDP6-GCC-PHASE-H-NARROW-SLOT-WRAP-20261210-V1198.json
SHA256 a5398ae68f9fdce050cbe37740813a831b6afef18146ca054be0f500040360b5.

## Narrow residual carry

Historical record: PDP-6 GCC Phase H: narrow residual carry repair V1204.

2026-12-10. V1199 normalizes a known start slot by adding it to
signed division remainder rather than the full count (avoiding
signed overflow). The two-sided correction adds branches; only
assembly inspected. V1200 instead retains the established signed
floor quotient and remainder. For optimized local native 6..8-bit
pointers with exact canonical P/S and I/X zero from V613, the
bounded residual IBP sequence crosses at most one word. If Y wraps,
only the low X bit is set. Reuse V1002 repair AND -262145 (TLZ AC,1)
after the sequence; no extra zero-Y carrier. The proven no-carry
path and unknown pointer guard remain unchanged. No cost or ABI
change. Zero remainder skips both the loop and the repair.

H1024 vs V1193:548 exact/464 reused/12 fresh changed PASS; -92 summed
resident words,-1687332 ticks,unchanged stack,zero absolute
regressions. G462 assembly exact. V1202 reuses V142b oracle for
exact emitted at_char7/at_char8/at_uchar6 across16 profiles and both
emulators, 23040 checks, five Y values, two incoming LH values,
24 signed counts incl. MIN/MAX; all bodies match H1024. Synthetic
pointer arithmetic only, not out-of-object C memory accesses.
at_uchar6 PDP6 O1 22->19,O2 23->20,Os21->19. KCC shorter44/814;
Os26/256,O2 156/256 relative losses unchanged. Total -9903 summed
resident words vs V1038. Private candidate, production unchanged;
clean/legacy and remaining release gates open.

Manifest PDP6-GCC-PHASE-H-NARROW-RESIDUAL-CARRY-20261210-V1204.json
SHA256 17fb72d8fd6b26c38e779afaccd30a11d2b7d39669e1a2def5f4bf087d9864f1.

## Record word selector

Historical record: PDP-6 GCC Phase H: record word selector diagnostics V1230.

2026-12-10. GCC indirect halfword records use a native byte
pointer ABI; KCC uses a word address in the comparison fixture.
Do not replace an arbitrary incoming POINT 18 by a physical
halfword EA based on the source type. The actual dynamic member
address walker uses a plain word ADD after installing/restoring
LH. Its source comment assumes valid C array elements cannot
wrap the 18-bit Y address. V142b raw pointer oracle demonstrates
4512 expected mismatches in8640 synthetic mixed_address checks
in V1211. This is a machine-level contract discrepancy, not an
observed valid C memory-access failure.

V1216 targeted another walker (assembly-only). V1217 performs
whole-word displacement before restoring bounded IBP carrier LH,
and reuses V142 for remaining word displacements. V1221 changes
operand order to reduce O1 return transfer. V1225 installs the
known new selector once after the word sum with HRLI; unknown
incoming LH still needs preservation. All three corrected forms
pass8640 raw pointer checks across16 profiles, two emulators,
exact emitted mixed_address bodies. The independently compiled
V1228 replay replaces V1227's pre-execution read of incomplete
matrix assembly. H1024 all PASS and G462 assembly exact for all.
Compared with V1211: V1217 +80 words/+727748 ticks/16 absolute
losses; V1221 +76/+712788/16; V1225 +36/+284212/12. Stack unchanged.
V1225 per profile O1 0 words/-347 ticks, O2 +1/+4323,
Os +1/+4163, O0 +7/+62914. No corrected form retained under
current absolute gates. Need cheaper unknown-LH handling and
clarification whether modulo-Y record-member arithmetic is
required outside valid C objects. No policy waiver, no ABI change,
no install. V1211 remains private candidate.

Manifest PDP6-GCC-PHASE-H-RECORD-WORD-SELECTOR-20261210-V1230.json
SHA256 7c4a372daa4abf58b6e6dc255632e1758459149511500f84bcf6f386acc8b71e.

## Known record selector

Historical record: PDP-6 GCC Phase H: known record selector deferral V1235.

2026-12-10. V1231 isolates V1225's known-selector construction
from its broader unknown-LH rollover changes. For optimized
nonextended Type166 paths that already construct a new selector
and have an integral word stride, defer TLO and install the new
P/S/I/X with HRLI after adding the word index. This discards any
carry into LH. All other paths retain V1211. No ABI or Policy
change. In byte_read, MOVEI/TLO/ADD becomes indexed ADDI/HRLI;
byte_write is the same instruction count after allocation.

H1024:548 exact/464 reused/12 fresh changed PASS. All changes
are in indirect-record-index-v1 at O1/O2/Os. -12 summed resident
words,-178940 ticks,unchanged stack,no absolute regression.
G462 exact assembly. V1234 reuses the V142b raw pointer oracle
on the exact compiled address prefixes of byte_read/byte_write,
returning the address operand instead of executing LDB/DPB.
8640 checks on AAP/SIMH in12 profiles; all24 prefixes match H1024.
This tests address formation, not data-memory transactions;
H1024 checks full valid C operations. The V1230 unknown-LH
mixed_address synthetic rollover discrepancy remains open.
No observed valid in-object C failure for that discrepancy.
KCC shorter44/814, Os22/256, O2 156/256. Total -9975 summed
resident words vs V1038. V1231 private candidate only; production
unchanged, clean/legacy/release gates remain open.

Manifest PDP6-GCC-PHASE-H-KNOWN-RECORD-SELECTOR-20261210-V1235.json
SHA256 962bfe8601f053ff2d0131f76e1ee4ca789bcfe63290dc0cb6b04ae673821427.

## Carrier hrr

Historical record: PDP-6 GCC Phase H: carrier reuse with HRR V1253.

2026-12-10. V1249 extends V1119's bounded zero-Y carrier algebra
for the postreload allocation where the second result occupies
the first carrier. The second scratch is distinct from the original
base, first result and carrier, and dead after the sequence. Keep
the first five operations. Advance its carrier once, add original
base to the carrier in the second scratch, and restore only Y to
the carrier with HRR. This preserves the new LH and accumulates
both word increments modulo 18 bits; no type-derived I/X assumption,
new pseudo, extra scratch or stack slot. The original source and
first result are unchanged. V1248 was inspection only.

H1024:548 exact/472 reused/4 fresh PASS; -4 resident words,
-76296 ticks,unchanged stack,no absolute regression vs V1237.
All changes are O1 packed-record-byte-position-v48d. G462 exact
assembly. V1252 reuses V142b for 3540 checks on AAP/SIMH; both
results, canonical native widths 1/6/7/8/9/16/18, five Y values,
three X values. Exact emitted sequence matches all4 H1024 cells.
Not exhaustive of arbitrary encoded P/S or I=1. KCC change()
PDP6 O1 107->106 vs83; KCC shorter36/814,Os22/256,O2 156/256.
Total -10907 summed resident words vs V1038. V1249 private
candidate; production unchanged, no new policy exception needed.
Clean/legacy/release qualification remains open.

Manifest PDP6-GCC-PHASE-H-CARRIER-HRR-20261210-V1253.json
SHA256 e0adcd8d8d89d52c9a91d939284bc2c75d629538ac4bdc4bc11a57bc9da54750.

## Narrow coordinate

Historical record: PDP-6 GCC Phase H: preserve native narrow coordinate V1308.

2026-12-11. V1304 captures the already proved LH of a native
6..8-bit pointer before the floor DIV expansion emits control
flow. Extract Y with the existing address mask, keep the word
coordinate through division, add the word quotient, restore LH
with HRLI. This removes redundant initial selector construction
without weakening the V613 no-carry or V1200 bounded carry-repair
proof. Other paths, DIV expansion and residual IBP are unchanged.
No runtime helper, memory access, ABI or policy change.

H1024:320 exact/692 reused/12 fresh PASS, all changed objects
from stack-narrow-array-v1; -100 summed resident words,
-1311236 ticks,unchanged stack,no absolute regression vs V1292.
G462 exact assembly. V1307 reuses V1213/V142b:16 exact emitted
function groups match H1024,32 model runs,23040 pointer checks
including signed count extremes and Y wrap PASS. Synthetic
arithmetic controls, not arbitrary out-of-object C accesses.

O1 at_char7 18->17,at_char8 12->10,at_uchar6 19->18.
KCC has15 instructions for each, including an ADJBPH library call
but excluding its shared body; this is a static local comparison,
not full resident or execution cost. V1304 does not reintroduce
V1207 all-level floor-pair change. General DIV allocation remains
open. KCC shorter28/814,Os22/256,O2 152/256. Total -20519
summed words vs V1038. V1291 remains blocked. V1304 private
candidate; production unchanged, clean/legacy/release gates open.

Manifest PDP6-GCC-PHASE-H-NARROW-COORDINATE-20261211-V1308.json
SHA256 1d59546c4d612a132f2c0b9659e62b042455df50e8046879fe864c8570b361d9.

## Os scalar selector

Historical record: PDP-6 GCC Phase H: Os scalar selector V1598.

2026-12-11. V1587 retains V1576 and closes all four remaining
actual Os size rank deficits. Extend V1231 deferred selector
construction to native18 scalar member indices in local Type166
size mode. The shared typed adjustment helper accepts the actual
word coordinate and canonical initial LH when supplied by the
address walker. The quotient sum is modulo Y, HRLI restores
P/S/I/X once, existing residual carrier retains crossing-slot
wrap semantics. First-slot residual cannot carry. No guessed
selector from a pointer type, no general ABI or policy change.

V1593 defined C controls64 PASS, both compilers, both native
halfword origins, compound volatile updates, raw neighbor words,
legal one-past. V1592 initial test used decimal17 where15 was
expected; both compilers failed, corrected before qualification.
V1594 reuses V142b arithmetic oracle on exact V1593 address
bodies:64 PASS,30720 synthetic pointer checks (15360 per compiler),
all four optimization levels/ABI/arch, both models. No fabricated
pointer dereference or new ordered physical measurement.

H1024 both DAS modes PASS,12 changed vs V1576,-64 words/
-7098980 ticks/0 stack,zero absolute loss. Dynamic Scalar Member
4x-8,Halfword Member Array4x-4,Scalar Domain4x-4. Dynamic Scalar
Member Os870->862 vs O2 869,all four profiles. G462 exact assembly,
V1596 rebinds previous dual-DAS evidence. KCC0/814 unchanged,
784 GCC shorter,30 equal. Actual Os0/256(strict28),O2 164/256
(strict176),O1 zero. Four relative O2 deficits arise from faster
Os, not slower O2. Cumulative -1614 words/-82395466 no-fold or
-82403666 legacy ticks/-4 stack vs installed V1454. V1587 private
candidate; clean release gates open.

Manifest PDP6-GCC-PHASE-H-OS-SCALAR-SELECTOR-20261211-V1598.json
SHA256 c4abbafb3a96d4eb3e3e947cb952d48a947809b73745f80557f61e159ec7f061.

## O2 symbolic native9

Historical record: PDP-6 GCC Phase H: O2 symbolic native9 V1620.

2026-12-11. V1609 retains V1587. First O2 investigation of
packed pair/DI showed proved native9 residual no-carry is
disabled at O2, despite existing V613 proof. V1601 enables it
for O2; V1603 also uses symbolic word coordinates. V1605
replaces the bounded IBP loop with P-field subtraction, V1607
uses a four-word selector table and HLL. All116 focused cases
pass semantically for each, but individual stack losses block
all four. Aggregate deltas vs V1587 (words/ticks/stack):
V1601 -2584/-650766308/+8 (8 losses), V1603
-2628/-778157064/+8 (8), V1605 -2914/-925440092/-78 (24),
V1607 -7318/-2822794331/-82 (22). Do not waive V1236.
V1601/V1603 extra stack comes from main register allocation;
V1605/V1607 also raise accessor stack. Investigate lifetime
and spill allocation rather than weaken bounds or select
fixture-specific heuristics. The table idea remains experimental.

V1609 isolates the existing Os symbolic word-coordinate sum
for exact first native9 symbolic P/S at O2. Replace ADD POINT
with indexed MOVEI, retain HRLI and original residual carry
path. No ABI or physical access rewrite. V1614 caller used
invalid octal .block 8; V1615 corrected to 010. V1615 V142b
relocated-symbol controls32 PASS,2112 pointer checks, both
compiler versions, ABI/arch, O2/Os. No synthetic dereference.
V202 base71 O2 fixture assembly exact; no new bus observer run.

Full H1024 both DAS modes PASS,32 changed exclusively O2,
-52 resident words/-124863926 ticks/0 stack,zero absolute loss.
G462 exact assembly, dual-DAS identities rebound V1617.
Os0/256 actual (28 ties), KCC0/814, O2 164/256 actual
(12 ties), aggregate no-fold gap4705375814->4580742534.
Cumulative -1666 words/-207259392 no-fold or -207267592
legacy ticks/-4 stack vs installed V1454. V1609 private
qualified incremental candidate; clean release still open.

Manifest PDP6-GCC-PHASE-H-O2-SYMBOLIC-NATIVE9-20261211-V1620.json
SHA256 46b4dc5935953a003f4e07591ab91359037a6243a8630fce2c53a1c1bb4da89d.

## Symbolic selector

Historical record: PDP-6 GCC Phase H: symbolic selector V1639.

V1622 isolates the complete first-slot symbolic native9 pointer
construction in one pure RTL UNSPEC with an earlyclobber scratch.
The quotient and remainder do not remain separately live across
calls. Both index ACs exclude AC0. The emitted five/six instructions
mask the remainder, arithmetic-shift the index, MOVEI the relocated
word coordinate and HLL the final selector from four immutable words
per referencing unit. Exact canonical P/S/I/X proof is mandatory.
V1622 H1024 both modes PASS,32 O2 changes,-424 words/-256021216
ticks/0 stack; O2 actual144,Os actual2 due to smaller O2. V1631
allows the same operation at Os,32 additional changes,-116 words/
-29214144 ticks/0 stack. V1627 and V1635 each32 guest PASS,2112
relocated pointer arithmetic checks without synthetic dereference.
No new ordered physical transaction measurement (table reads added).
V1629 G462 both DAS objects exact,130 debug-comment changes;
V1631 exact G assembly to V1622. First audit V1628 started before
the G corpus was complete; V1629 completed successfully.

V1631 H1024 both modes PASS,64 changed vs V1609,-540 words/
-285235360 ticks/0 stack,zero absolute loss. Os0/256 actual
(28 ties),O2 156/256 (12 ties),O1 zero,KCC0/814. O2 nofold
gap4423285046 vs4580742534; relative count rises from V1622
because Os improves. Cumulative -2206 words/-492494752 nofold
or -492502952 legacy ticks/-4 stack vs installed V1454.
Private candidate; clean release/promotion open.

Manifest PDP6-GCC-PHASE-H-SYMBOLIC-SELECTOR-20261211-V1639.json
SHA256 f5a6fd71410ff34d0821571c973a1ae6608309808576dc84b8527329fee0c771.

## Frame native9

Historical record: PDP-6 GCC Phase H: frame native9 V1679.

V1666 adds an atomic frame-native9 instruction to experimental
V1658, reusing the existing V923 proof of a first native9 slot
with an exact virtual frame/argument origin. The index quotient
adds the eliminated effective address via ADDI; HLL installs the
selector from the shared four-word table. The separate pointer
base is no longer loop-live. V1666 focused116 PASS, -7990 words/
-2760962125 ticks/-108 summed stack vs V1631, eight individual
stack losses (previously ten). Not qualified.

V1668 isolates the frame lowering and canonical table reference
on V1631, excluding the broader register-origin, CSE scratch, GIV
and reload experiments. All256 O2 PASS,36 changed,-2816 words/
-811474684 ticks/-14 stack,zero absolute loss. V1670 also enables
the same frame rule at Os,256 PASS,36 changed,-1690 words/
-699147382 ticks/-14 stack vs V1631. V1675 defined frame object
fixture32 guest PASS,local and by-value parameter arrays, n=-4..19,
raw pointer and byte guards across calls, nine actual new frame
sequences per candidate assembly. One-past and ordered physical
transaction checks not part of this fixture.

H1024 both modes PASS,72 changed,-4506 words/-1510622066 nofold
or -1514385216 legacy ticks/-28 stack,zero absolute loss. G462
objects exact both modes,130 comment-only changes. KCC0/814.
O2 actual154/256 (12 ties),Os actual4/256 (28 ties), DI roots
+13 and element address +8 words in native PDP6 both ABIs.
Os itself improves absolutely. Cumulative -6712 words/
-2003116818 nofold or -2006888168 legacy ticks/-32 stack vs V1454.
Private candidate; relative Os deficits, ordered access evidence
and clean release remain open. No policy waiver.

Manifest PDP6-GCC-PHASE-H-FRAME-NATIVE9-20261211-V1679.json
SHA256 f258b4a1961e92674863716e6e96f30acb45a83d55552ad009f15d68cc49dbc7.

## Os symbol scale

Historical record: PDP-6 GCC Phase H: Os symbolic origin and modular scale V1709.

V1693 combines V923 symbolic-origin recovery, V1658 reload frame
address rematerialization, V1132 CSE lifetime expiry, and atomic
modular MULT RTL with V1434-derived shift/add/sub output. V1680
early expansion lost affine GIV recognition; V1689 alone had eight
absolute losses. V1693 has none vs V1670 or V1454 in either H1024
mode. 96 changed Os objects; other levels object exact.

H1024 nofold -4320 words/-1723085008 ticks/-272 stack vs V1670;
legacy -4328/-1723239246/-272. Cumulative vs V1454 nofold
-11032/-3726201826/-304; legacy -11040/-3730127414/-304.
G462: 460 objects exact both modes, two short16 scaling profiles
replayed on AAP/SIMH in both modes, each -16 words/-83895 ticks/
-4 stack. No absolute regressions.

V1699 modular arithmetic32 PASS,612 host-computed products/run,
16 coefficients reach new RTL in every candidate Os profile.
V1700 symbolic wrap32 PASS,66 raw pointer checks/run. V1708
dynamic one-past frame32 PASS,11 frame sequences per assembly;
V1701 constant-foldable one-past test also passed but superseded
for dynamic coverage. V1705 existing V202/V203 physical observer
16 PASS,256 intervals,792 requests,64 bound accessor bodies.
Scope is watched target objects, not all accesses/selector reads.

V1709 user policy accepts equal relative ranks. Os0/256 deficits
(28 ties), O1 0/256, O2 168/256 (12 ties), KCC0/814 (30 ties).
Ties retained as diagnostics, not outstanding requirements.
Absolute and semantic/physical gates unchanged.

V1693 compared with unqualified V1687: -248 words/-69830166 ticks/
-32 stack in aggregate,12 individual size/time losses recorded.
Private development candidate; clean release still pending.
Production V1454 unchanged. V1666 broad branch eight stack losses
remain open separately.

Manifest PDP6-GCC-PHASE-H-OS-SYMBOL-SCALE-20261211-V1709.json
SHA256 9797703361de15658c040a9f3788d528a65b71110f8953e52f82c5a8bfdc4e02.

### Rank-policy clarification V2264 (2026-12-13)

The operator explicitly clarified that relative optimization ranks are
optimization diagnostics, not candidate rejection gates. If O2 becomes
smaller than Os, retain the independently qualified O2 improvement and
investigate Os separately. If Os becomes faster than O2, retain the
independently qualified Os improvement and investigate O2 separately.
Do not inflate or slow either level to restore its relative rank, nor
require simultaneous relative rank closure before accepting a real gain.

The established absolute per-profile size, execution-time and peak-stack
checks, semantic checks and applicable physical transaction checks remain
unchanged. RAM remains the primary optimization objective. The new
clarification supersedes any contrary interpretation of V1709/V1809 or
later phase-H rank-closure notes. Re-examine previously withheld changes
whose only rejection reason was a relative rank deficit against another
optimization level; requalify them against the current baseline rather
than using old aggregate measurements as evidence of current behavior.

### Equal-size speed tie-break (2026-12-14)

For both Os and O2, when two independently qualified code-generation
alternatives have the same linked resident word count, prefer the one
with fewer measured execution ticks. Apply this in both directions:
Os should use the faster O2 alternative at equal size, and O2 should use
the faster Os alternative at equal size. The rule also applies to other
qualified alternatives within either optimization level. Preserve the
primary RAM objective, independent peak-stack and absolute regression
checks, semantics, ABI and applicable physical transaction constraints.
For Os, prefer a smaller peak AC17 stack as part of the RAM objective.
At equal resident image size, do not trade a higher stack peak for speed.
If a smaller stack is available without a timing regression, prefer it,
including at equal execution time. Conflicts with the independent
absolute timing or memory limits require a better implementation, not
an automatic trade-off. Equal resident size, stack and time need no
change. Compare matching target, ABI,
workload, library, timing model and assembler mode; do not select code
by fixture identity or inflate the other level. The faster equal-size
alternative is a required optimization preference when admissible, not
a new blanket relative-rank rejection gate. Record unresolved cases and
qualify general compiler rules using the existing measurements.

### RAM-first timing acceptance (2026-12-15)

The operator withdrew the timing concession for O2. O2 has a strict
per-profile execution-time gate: no increase in measured model ticks,
even when RAM decreases. O0 and O1 retain their existing strict gates.
Only Os may accept a bounded timing concession for actual RAM savings.
Neither linked resident image words nor peak AC17 stack words may
increase in any matched profile at any level. At Os, when at least one
RAM measure strictly decreases and the other does not increase, accept
at most one percent additional model ticks per profile (100 * positive
tick delta <= reference ticks). With unchanged RAM, timing may not
increase. The one percent bound is a conservative initial policy
parameter, not a measured hardware limit. No averaging across profiles.
All correctness, semantic, ABI and applicable physical transaction gates
remain strict.

For Os exceptions compare the qualified predecessor, installed baseline
and fixed hash-bound pre-exception reference
(`gcc-volatile-integer-pair.kJSx8xDD`, manifest SHA256
`9dd77edddf5e667094d1feab7063b035fe704bd859536fc1a8cca637ca00bd29`)
for matching profiles and both DAS modes. Do not reset the anchor to
admit another slowdown. Record positive timing deltas, RAM savings and
accepted Os exceptions separately from rejected regressions. For O2
and other levels the original strict gate remains in force. Relative
ranks remain diagnostic; do not inflate or slow another optimization
level to restore a rank. The existing runner and evidence checks remain
unchanged. This clarification applies to the current PDP-6 GCC campaign;
independent production qualification remains required.

The previous O2 inner-initializer carrier candidate is rejected despite
its RAM savings: four O2 profiles increase by 118576 ticks each. Its
historical qualification record under the withdrawn policy is not valid
for promotion. Restore the pre-exception candidate above.


## O2 destructive native9

Historical record: PDP-6 GCC Phase H: destructive symbolic native9 index V1760.

V1747 broad frame expansion:256 O2 PASS, -5626 words/
-2015157469 ticks/-72 stack vs V1718; 14 absolute losses, six
more than V1744. Reject; retain existing frame selector.

V1749 isolates V1744 symbolic index construction on qualified
V1718, preserving original origin admission. The private index
copy is a read/write nonzero AC, explicitly clobbered. Separate
earlyclobber output cannot overlap; quotient/address computed
before destructive remainder. Dead original can coalesce.
Native PDP6 O2 only. No new GIV or origin admission changes.

H1024 both modes PASS,16 O2 objects change (six improve, ten
metric ties). -14 words/-3392848 ticks/0 stack vs V1718 in both
modes; zero absolute losses vs V1718 and V1454. Cumulative
nofold -11326/-3777122073/-340; legacy -11334/-3781047911/-340.
G462:332 text exact,130 comment-only,462 object exact both modes.

V1755 reuses V142b arithmetic:32 guest PASS,132 raw pointer
checks/run,66 preserve a live index; four reached selector
patterns in each native candidate O2 ABI. Lowering-level wrap
controls are not defined C arithmetic outside an object. V1757
reuses V202 observer on five exact extracted H scalar access
bodies:4 PASS,160 intervals/160 physical target-word requests,
including all byte slots in two words and neighbor-bit checks.
Not a full-image or selector-table trace.

Policy V1709 unchanged. Os0/256 (28 ties), O1 0/256, O2 166/256
(12 ties), KCC0/814 (30 ties). Next: broader V1744 eight stack
losses, and restore Os rank before qualification. V1749 private
qualified reference; clean release still pending; V1454 unchanged.

Manifest PDP6-GCC-PHASE-H-O2-DESTRUCTIVE-NATIVE9-20261211-V1760.json
SHA256 f329208cd270ae350a5c87fc68fb99bfa2cc690614260706584077e283aa99fe.

## O2 generic origin giv

Historical record: PDP-6 GCC Phase H: generic origin and GIV grouping V1776.

V1761 global allocation priority for call-preserved pairs, on the
broad V1744 branch:256 O2 PASS, -5796 words/-1834102501 ticks/
-74 stack vs V1749;12 absolute losses. Rejected.

V1763 applies proved symbolic origin recovery, selector CSE expiry,
frame rematerialization and profitable identical constant-scale GIV
grouping in generic timing/size selection. Native PDP6 speed
selection retains V1749. GIV pass examines remaining groups after
ordinary combine_givs, reuses combine_givs_p and the existing
reduction benefit/lifetime test. No global allocator change.

H1024 both modes PASS,44 Base O2 and16 Os objects changed. Native
PDP6 O2 and O0/O1 object exact. Nofold -3334 words/-1472748677
ticks/-112 stack vs V1749; legacy -3336/-1473889030/-112. Zero
absolute losses vs V1749 or V1454. Cumulative nofold
-14660/-5249870750/-452; legacy -14670/-5254936941/-452.
G462:462 text and object exact in both DAS modes.

V1768 symbolic wrap/live-index32 PASS,132 raw cases/run. V1769
dynamic frame one-past32 PASS. V1771 V202/V203 observer8 PASS,
128 intervals/396 physical requests; V1772 exact SC parameter
V206 observer4 PASS,64 intervals/192 requests. V1773 dump audit
52 hash-bound natural H sources, normalized emitted assembly
identity,52 GIV admissions in20 cells. Scope is finite measured
fixtures, not all possible programs or physical accesses.

Policy V1099/V1709 unchanged. O2 deficits166->148,12 ties;
aggregate remaining nofold4929265318 ticks (legacy4929574870).
Os17/256,183 words in sum,33 ties; absolute Os -124 words/
-221338020 ticks/-36 stack in nofold. New relative size losses
are recorded, not used to suppress absolute O2 improvements.
O1 0/256,KCC0/814 (30 ties). Native PDP6 O2 remaining gap
2927094712 ticks; broad V1744 eight stack losses unresolved.
Private candidate, clean release pending; V1454 unchanged.

Manifest PDP6-GCC-PHASE-H-O2-GENERIC-ORIGIN-GIV-20261211-V1776.json
SHA256 23af6d80606adc8dc16e60f4b2e81a93d80913acf2f98e7deaa10659a1dc654a.

## Os postreload native9

Historical record: PDP-6 GCC Phase H: Os postreload native9 V1886.

V1879 retains V1854 supplemental PRE. The V1870 peephole operates
after register allocation, only on the existing untied six-word
symbolic native9 sequence at Os. Both hard ACs must be nonzero and
distinct; the index must not be fixed and existing peep2 liveness
must prove it dead after the insn. Reuse the existing five-word
V1744 destructive pattern without new pseudos or allocation changes.

Early destructive emission loses PRE gains (+122 words in the
27-cell probe). Late preallocation splitting passes Os256 but
introduces ten absolute time/stack regressions. Additional matching
scratch constraints are ineffective, including reversed priority.
Postreload selection avoids these allocation regressions.

V1871/V1872 identified a reproducibility defect: the V1800 source
directory did not include the separate manifest-bound local-alloc.c
V1811, loop.c V1813 and reload1.c V1828 snapshots. A control rebuild
without the peephole reproduced the first ten unexpected O2 deltas.
Restoring the three exact files gave 12/12 affected O2 assemblies
identical to V1854. V1879 is rebuilt on that complete source state.

V1880/V1881 H1024 both DAS modes PASS; 60 changed Os objects,
all other optimization levels object-identical. All Os objects
exact to the prior V1870 results, enabling hash-bound reuse.
Delta against V1854 (resident words/model ticks/peak stack):
nofold -268/-69740168/0, legacy -268/-69770208/0. No absolute
losses. G462 exact objects in both modes; 454 assembly exact,
eight BLT comments differ only in MD source line numbers.

V1883 symbolic controls32 PASS,132 raw pointer cases/run,
four destructive sequences reached in each candidate Os profile.
V1884 existing V202/V203 physical observer16 PASS,256 intervals,
792 requests, accessor bodies rebound to exact H assembly.
The physical scope is the marked fixture intervals, not a proof
of all accesses or selector table reads.

Os rank15 -> 11/256 deficits (29 ties), excess119 nofold/117
legacy words. O2 rank147 -> 148/256 (12 ties) solely due to the
faster Os result. O1 zero deficits. No independent KCC rerun.
Cumulative resident savings696 words vs V1828. Absolute gates
unchanged. Private candidate; consolidated clean release and
production promotion remain open, V1454 unchanged.

Manifest PDP6-GCC-PHASE-H-OS-POSTRELOAD-NATIVE9-20261211-V1886.json
SHA256 bc30fa0752345a375994779ca1b0730d95d43e5c39f31c85a884b01ed84de80f.

## Os pre and frame native9

Historical record: PDP-6 GCC Phase H: bounded-call PRE and frame native9 V1899.

V1887 extends the V1854 supplemental PRE profitability policy. Keep
classic GCSE, hoisting, existing PRE legality, the no-new-edge
restriction and at least two redundant computations. Count calls
in the existing predecessor traversal, including endpoint intervals
and transit blocks. At most one static call instruction is allowed;
this is a conservative exposure estimate, not a dynamic frequency
bound. The one-, two- and three-call limits produced identical focused
sizes (23 cases each, -48 words), so retain the smallest bound.

V1888 Os256 PASS. V1889/V1890 H1024 both DAS modes PASS, four
changed Os DI Roots objects, each -24 words/-1 peak stack. Relative
to V1879, nofold -96/-2354733/-4 and legacy -96/-2351650/-4
resident words/model ticks/peak stack. No absolute regressions.
V1891 G462 assembly identical. Os rank11/256,71 excess words
nofold/69 legacy. V1893 records the exact source paths.

V1892 generalizes V1870 postreload selection to the existing
frame-relative native9 pointer. The five-word destructive variant
consumes the original frame origin before destroying the dead index.
The nonzero hard index must not be fixed, the result must be distinct
from it and must not overlap the origin address. Existing peep2
liveness is reused; no new pseudos, liveness matrix or verifier.
Original frame proof and immutable selector table remain unchanged.
All 15 parent source hashes were reconciled, with only the intended
MD change in the new source snapshot.

V1894/V1895 H1024 both DAS modes PASS. 28 changed Os objects,
all other optimization levels object-identical. Relative to V1887,
nofold -136/-14235097/0, legacy -128/-14076630/0. Zero absolute
size, model-time or stack losses. V1896/V1898 G462 exact objects
in both DAS modes; 332 assembly exact and 130 debug-comment
differences independently assembled. V1897 frame oracle32 PASS,
two new destructive sequences in each candidate Os profile.
Prior V1884 physical observer evidence is retained for the exact
V202/V203 objects only; no new physical observation of changed
H objects. No independent KCC rerun in this increment.

Os rank10/256,60 excess words in both modes. Remaining families:
DI Roots30, Pair Parameter10, Pair Embedded8, Complex Words8,
Record Byte Position4. Wide Grid rank resolved. O2 rank150/256
solely due to faster Os, O2 objects unchanged. O1 zero deficits.
Cumulative nofold resident savings928 words vs V1828. Absolute
policy gates unchanged. Private V1892 candidate, consolidated
clean release and production promotion open; V1454 unchanged.

Manifests:
PDP6-GCC-PHASE-H-OS-PRE-BOUNDED-CALL-20261211-V1893.json
SHA256 8b2fd9db2244b8c3b45f632998970127509d1ca6a84603639e87ae95db6b7bdf.
PDP6-GCC-PHASE-H-OS-POSTRELOAD-FRAME-NATIVE9-20261211-V1899.json
SHA256 c5b0ee942d9337dd965d4939e5151cebc8438c56bf18db23034c11676466f916.

## Native9 wide index

Historical record: GCC PDP-6 Phase H: shared Native9 and wide-field index shifts V2022.

### Lowering policy

V2012 extends the existing postreload dead-register Native9 symbolic
and frame rules to O2 as well as Os. Legality continues to use existing
peephole liveness, register exclusions, and effective-address overlap
checks. No preallocation or raw-wrap semantics are changed. O2/256
passes,60 changed objects,-288 words/-52,028,720 ticks/0 stack,zero
absolute losses, but four relative Os deficits (38 excess words).

V2013/V2014 apply the established signed-index LSH lowering to dynamic
packed wide fields. The residual is 0..35. A load uses bit-36 for the
complementary right shift, and a store shares -bit and 36-bit through
the indexed effective address. The existing constant-field paths,
physical access count and ordering, partial-word masks, and volatile
semantics are unchanged. A shared shift helper is used in both levels.
Os256 saves628 words/114,082,650 ticks/2 aggregate peak-stack words;
O2/256 saves498 words/119,196,958 ticks/0 stack relative to V2012.
No absolute losses. Wide-grid size ranks reclose.

### Qualification

V2015/V2016 H1024 each PASS,76 changed objects relative to V2005.
Nofold -1414 resident words/-285,308,328 modeled ticks/-2 stack;
legacy -1414/-283,217,698/-2. G462 exact assembly identity to V2005.
V2018 reuses the established V202/V203 physical observer for both
compilers, both ABIs and architectures, O2 and Os:32 profiles PASS,
512 marked intervals and1584 ordered requests. All16 candidate whole
objects match measured H objects exactly. Existing Native9 frame and
symbolic controls (V2019/V2020) each pass32 guest checks. V373 passes
all eight corrected cases and reproduces all eight expected control
failures.

### Remaining relative ranks

O1 satisfies all256 comparisons. O2 has132 remaining violations and16
ties per mode. Os has two violations and34 ties per mode, each two
words in base DI Roots (71/72). The approved V1809 phase policy allows
these relative deficits during development, not absolute regressions.
Retain V2011 as the exact zero-Os-rank reference. Reconcile DI Roots
and continue the O2 control-flow and MOVE investigation. Independent
KCC comparison and consolidated release qualification remain open.
Installed V375 unchanged; V2014 is a private scoped candidate.

Manifest PDP6-GCC-PHASE-H-NATIVE9-WIDE-INDEX-20261212-V2022.json
SHA256 ed53d062e5ac4013c6dcf5155cf934de4d23ab27df6d8a560578bd9408643003.

## Parameter coordinate

Historical record: GCC PDP-6 Phase H: direct parameter pair coordinates V2038.

### Lowering and PRE policy

The V2032 direct physical-coordinate path applies to dynamically indexed,
byte-aligned full-word pairs in word-addressed by-value parameters whose
existing declaration RTL is a memory home. Reuse the existing word
quotient and physical bit residual; no architectural byte pointer is
needed. Use the existing pair transfer, retaining the zero-residual
branch and physical access order. The even-residue scalar special case
remains limited to scalar width. Os applies this to loads and stores;
O2 applies it to loads. The unrestricted O2 transfer of both paths
reopened the two Base DI Roots size ranks despite absolute improvements.
The load-only speed selection retains size-rank closure and removes two
speed deficits relative to the Os-only candidate.

V2023 increases the existing bounded single-deletion PRE span from56
to72 compact RTL instruction positions. The 96 variant is object
identical; use the smaller bound. Existing CFG join, no-call and no-edge
insertion requirements are unchanged. Four parameter-array profiles
save16 words and6,292,248 ticks in total.

### Qualification

V2033/V2034 H1024 each PASS,36 changed objects (20 Os,16 O2).
Relative to V2022, nofold -344 resident words/-39,277,324 model ticks/0
stack; legacy -344/-39,230,695/0. No absolute regressions. All462 G
assemblies are exact to V2022. V373 passes all eight corrected cases
and reproduces the eight expected control failures. V202/V203 transaction
objects remain identical in both DAS modes; the previous observation
is retained by identity, not a fresh parameter-specific observation.

O1 and Os satisfy all256 comparisons. O2 has132 remaining violations
and16 ties per mode. The positive O2 gap increases as Os improves;
the count of violations is unchanged relative to V2022. Do not equate
absolute improvements with completion of the relative phase policy.

Late global dead-code refresh was neutral (V2025, after correcting
the initial incomplete link). Register-slice bypass caused32 absolute
losses. Broad signed pair-store counts caused8 timing losses. The
initial loop-invariant immediate probe was neutral. None of these
experiments is included. V2032 is a private scoped candidate; installed
V375 unchanged. Independent KCC, broader physical observations and
consolidated release remain open.

Manifest PDP6-GCC-PHASE-H-PARAMETER-COORDINATE-20261212-V2038.json
SHA256 e98cd81425752944181d46c7fe22cde559cf9431e8ad40d55431b8dcecf99762.

## Wide signed residual

Historical record: GCC PDP-6 Phase H: signed wide-field residual V2054.

### Lowering policy

For dynamic partial wide-field stores at Os on local Type166,
form the signed residual P-(27+intra-byte bit offset) directly.
Reuse the existing signed-index shifts. Reverse the middle-word
threshold comparison; the aligned case, equality test and physical
access count and ordering remain unchanged. The nonnegative-residual
interface remains a wrapper for existing callers. No new verification
scheme is introduced.

### Qualification

V2048/V2049 H1024 each PASS,12 changed exclusively Os. Both DAS
modes save504 resident words,81,816,492 model ticks and8 summed
peak-stack words relative to V2046. No absolute regressions.
All462 G assemblies match V2046. Existing V202/V203 physical
observer V2051 passes32 profiles,512 marked intervals and1584
ordered requests; all16 candidate whole objects match H exactly.
V373 reproduces eight expected control failures and eight corrected
passes. No fresh parameter-specific physical observation.

O1 and Os satisfy all256 comparisons. Os has34 ties. O2 has132
remaining violations and16 ties. Positive nofold gap3,283,179,400
ticks, legacy3,284,718,788 ticks. V2053 extending signed residual
lowering to O2 passes256,12 changed, saving504 words/69,412,456
ticks/8 summed stack words without absolute losses, but reopens
two one-word Wide Transactions71 size ranks. Retain V2047 as
the qualified closed-size reference; V2053 remains a diagnostic.

Fresh independent KCC comparison and consolidated clean release
qualification remain open. No production installation; V375 unchanged.

Manifest PDP6-GCC-PHASE-H-WIDE-SIGNED-RESIDUAL-20261212-V2054.json
SHA256 6b25131c93fdb86b559524cee86e0edf849ef389a103dd6ea67b24ff1ffde75b.

## Named pair coordinate

Historical record: GCC PDP-6 Phase H: named physical pair coordinates V2086.

### Policy

For local Type166 O2, a named word-addressed allocation with dynamic
byte stride, byte-aligned full pair and existing memory RTL (or RTL
not yet set) can use the established physical word quotient and bit
residual directly for loads. Avoid constructing and decoding a
byte pointer. Reuse the existing pair transfer, preserving the
aligned branch, raw limb representation and physical access order.
At Os admit only volatile loads whose dynamic byte displacement is
not proved even (highest_pow2_factor <2). Retain the existing path
for other Os loads and all stores. V2079 additionally admitting SCmode
produced identical objects; retain the simpler V2077 rule.

### Experimental boundaries

V2068 O2 loads save656 words/438892875 ticks/0 stack,36 changed
profiles,zero absolute losses, but open16 relative Os ranks (135
excess words). Direct stores cause18 absolute losses. Broad shared
Os loads V2071 cause20 losses; V2078 forcing a shared EA register
does not change objects. V2077 Os guard saves264 words/87462988
ticks/0 stack,16 changed profiles,zero absolute losses and closes
all16 relative ranks. Signed pair-store experiments V2067/V2069
are not adopted: volatile O2 has four timing losses; ordinary O2
has no absolute losses but opens six Os ranks; shared Os has four
timing losses. Initial probe-script formatting and helper-name
link errors were corrected before measurements.

### Qualification

V2080/V2081 H1024 each PASS,52 changed (36 O2,16 Os). Relative
to V2064: nofold -920 resident words/-526355863 model ticks/0
stack; legacy -920/-526360231/0. No absolute regressions. All462 G
assemblies match V2064. V2083 reuses V202/V203 physical observer,
32 PASS,512 marked intervals,1584 ordered memory requests; all16
candidate whole objects match H exactly. V373 eight corrected
passes and eight expected control failures reproduced.

O1 and Os satisfy all256 comparisons; Os38 ties. O2 has116 remaining
violations,20 ties and120 wins. Positive gap2965523650 ticks nofold,
2967059030 legacy. Preserve absolute gates. Independent KCC comparison,
parameter-specific physical observations and consolidated clean release
remain open. V2077 is a private scoped candidate; installed V375 unchanged.

Manifest PDP6-GCC-PHASE-H-NAMED-PAIR-COORDINATE-20261212-V2086.json
SHA256 af32a176e22cadc225e40c2bb5ad55cba368ac26d9ac7e7191335206d6c6aaf6.

## Named scalar store

Historical record: GCC PDP-6 Phase H: named scalar store coordinates V2106.

### Policy

For local Type166 O2 and Os, admit full scalar-word stores from
named word-addressed allocations with memory RTL (or RTL not yet
set), byte-aligned fields, dynamic byte stride and a proven even
byte displacement. Reuse the established two-position physical
coordinate and store helpers. Do not construct and decode a byte
pointer. Preserve raw word representation and physical store order.
Existing legality and target guards remain in force.

### Experimental boundaries

V2087 regmove weighted reference bound2 is object-neutral; bound4
retains four native timing losses. V2088 constant-position loads
save98 words/171658300 ticks but have two one-word absolute losses.
Stores save274 words/68331412 ticks with no losses. Dynamic V2090
loads and stores save150/110926260 and116/21399366 respectively,
without absolute losses but with relative size deficits. V2091
proven-cross branch omission causes20 absolute losses; V2095 broad
Os dynamic loads12 losses. Neither is adopted. V2092 combined
constant stores and union loads at O2 saves362 words/228197192 ticks;
V2096 extends to Os, saves208 words/50149348 ticks. Both focus
matrices have zero absolute losses but combined size rank has eight
deficits totaling14 words. V2094 separate full-word first-slice mask
elision saves96 words/7865230 ticks across512 O2/Os profiles with
no absolute losses; its interaction with V2096 is not qualified.
V2093 retains only the shared store rule.

### Qualification

V2102/V2103 H1024 each PASS,24 changed (12 O2,12 Os), relative
to V2086 nofold -498 resident words/-131442760 model ticks/0 stack;
legacy -498/-131463780/0. No absolute regressions. All462 G assemblies
match V2086. V373 reproduces eight expected control failures and
eight corrected passes. V202/V203 transaction objects are exact in
both H modes; retain previous physical observations by identity,
not fresh observation of the changed scalar stores. Initial
qualification argv error corrected in V2101 before testing.

O1 and Os satisfy all256 comparisons. Os38 ties nofold,40 legacy.
O2 remains116 violations,20 ties,120 wins. Positive gap2960303586
ticks nofold,2961817946 legacy. Independent KCC, scalar-specific
physical observation and consolidated clean release remain open.
V2093 is a private scoped candidate; installed V375 unchanged.

Manifest PDP6-GCC-PHASE-H-NAMED-SCALAR-STORE-20261212-V2106.json
SHA256 bd9fc8e675c9f6da22ebd8211292ade993b6f1ded7297e50133d0c79c623ce18.

## Scalar param load coordinate

Historical record: GCC PDP-6 Phase H: scalar parameter load coordinates V2202.

### Policy

For local Type166 O2, a full scalar-word load from a word-addressed
parameter memory home with a byte-aligned field and proven even
dynamic byte displacement can use the existing physical word
coordinate path. Require PARM_DECL with established memory RTL.
Reuse the two-position physical load, avoiding construction and
decoding of an architectural byte pointer. Preserve raw scalar
representation, volatility, physical access order, all stores
and the Os load policy. No new verification scheme.

### Experimental boundaries

V2190 load-only passes256 O2 profiles, four changed SF Parameter
cells (both cost models and ABIs), 0 words/-16944240 ticks/0 stack.
O2 store-only saves108 words/15348960 ticks but opens four size
ranks totaling58 words. Ordinary-only combined loads/stores opens
two size ranks totaling28 words. Retain the load-only rule.

V2196 shared stores without the nonvolatile restriction leave two
size ranks totaling six words. Restricting to nonvolatile stores
passes512 O2/Os cells, eight changed,-118/-18237010/0 vs V2190.
Full V2198/V2199 H1024 each pass the absolute gates, G462 exact,
V373 PASS. Nofold size rank closes, but legacy has two one-word
size deficits for generic SF Parameter at both ABIs. The then-current
combined manifest assertion rejected that candidate on relative rank
alone. This historical admission criterion is superseded by the
rank-policy clarification above. The current shared full-word parameter
coordinate admits both loads and stores, including volatile accesses;
its absolute qualification is independent of relative ranks.

### Qualification

V2192/V2193 H1024 each PASS, four O2 changes. Relative to V2189:
nofold 0 resident words/-16944240 model ticks/0 stack; legacy
0/-16940640/0. No absolute regressions. All462 G assemblies match
V2189. V373 eight corrected passes and eight expected control
failures reproduced. V202/V203 transaction objects remain exact
in both modes; previous physical evidence rebound by identity,
not fresh observation of changed scalar loads.

O1 and Os satisfy all256 comparisons. Os48 ties nofold,50 legacy.
O2 has80 violations,20 ties,156 wins. Positive gap87835598 ticks
nofold and89560188 legacy. Independent KCC compilation,
scalar-specific physical observation and consolidated clean release
remain open. V2190 private scoped candidate; installed V375 unchanged.

Manifest PDP6-GCC-PHASE-H-SCALAR-PARAM-LOAD-COORDINATE-20261212-V2202.json
SHA256 5fa8a28bc60d3f3c1b18d33b800bec2d40e6cfccee65fe7801b16004468553c1.

## Shared native residual byte advancement for size and speed

The existing local Type166 O2 native residual IBP sequence also
benefits Os on defined nonvolatile static arrays with a continuous
byte origin. The same width and positive aligned residual tests,
whole-word coordinate adjustment, and live-object restriction apply
to both levels. General raw-pointer adjustment and the subsequent
physical accesses are unchanged. No additional pointer proof or
verification mechanism is required by this admission.

The qualified private increment changes sixteen Os profiles: Complex
Words, Record Byte Position, DI Roots and SF Parameter. It saves 214
resident words in each H1024 mode, 6402536 model ticks in nofold and
6410806 in legacy, with no stack or absolute timing losses. G462
remains identical to the predecessor. O0, O1 and O2 objects are
unchanged; all 256 relative O2 timing comparisons still pass. Relative
Os size deficits fall from 32 to 19, with 60 excess words remaining.
The existing physical observer is retained for its scoped coverage;
broader direct access, local-Y, KCC and production qualification
remain separate.

## Shared even-stride parameter and floating coordinates

Use the existing low-half native9 guard load coordinate for
word-addressed by-value parameters at both Os and O2. Keep the
memory-home, even-stride, byte alignment and field-width tests.
Also admit the existing Os two-position scalar SF coordinate at O2
for named continuous-record arrays. Preserve the static word-origin
proof, nonvolatile restriction and exact floating bit transfer.

The isolated Os improvement introduced four relative O2 timing
deficits in SF Parameter. Sharing the named SF coordinate removes
all four without an absolute loss. The combined private increment
saves 102 resident words, 54884586 model ticks and two summed peak
stack words across twelve changed profiles in each H1024 mode.
All 462 frozen assemblies remain unchanged. The existing observer
passes at both levels, 32 profiles, 512 intervals and 1584 requests.
All 256 O2 timing comparisons pass; Os retains 17 relative size
deficits totaling 47 words. This does not constitute production
promotion or additional physical-path coverage.

## Shared bounded native byte index reduction

The existing local Type166 bounded native9 coordinate reduction is
also profitable at Os. An exact in-place mask of 7 before the
destructive symbolic native9 pattern bounds the word quotient to
zero or one. Reuse the conditional increment and the original
immutable selector-table HLL after masking the index to 3. Preserve
the distinct nonfixed accumulator, death and unused note, control
flow boundary and recognizer guards. Physical accesses are unchanged.

Four Scalar Store Os profiles each save one resident word and 65740
model ticks, with unchanged peak stack. Both H1024 modes pass with
no absolute losses, G462 is identical to the predecessor, and O0,
O1 and O2 objects remain identical. All O2 timing comparisons pass.
Relative Os size deficits total 43 words in 17 profiles. Direct
physical-path and production qualification remain separate.

## Shared multiword parameter home address

For local word-addressed by-value parameters, materialize a legal
register-plus-constant effective address directly with MOVEI when
the byte coordinate is a single constant-multiplied stride of at
least two words. The common helper serves Os low-half native9 guard
loads and O2 full-pair coordinates. Ordinary CSE shares the base;
the existing bit-transfer, volatile and memory access rules remain
unchanged. Keep smaller or combined coordinate expressions on their
existing path: unrestricted base materialization and destructive
quotient reuse both caused absolute cost losses.

The scoped private increment changes four Os and fourteen O2 objects.
It saves 40 resident words and 6809675 model ticks in nofold, or
6812338 ticks in legacy, with unchanged peak stack. Both H1024 modes
pass without absolute losses, G462 is identical to the predecessor,
and the existing observer passes 32 profiles at both optimization
levels. All O2 timing comparisons pass. Relative Os size deficits
total 39 words in 17 profiles. Broader physical-path and production
qualification remain separate.

## Shared pair-home address and native halfword advancement at Os

Reuse the multiword parameter-home helper for Os full-pair addresses
before adding the word quotient. The existing native byte-pointer
advancement path can also serve Os loads of halfword-width fields
from established word-addressed parameter memory homes. Preserve
the existing live-origin, alignment, residual, access and volatility
conditions; neither change adds a new physical pointer proof.

The combined private increment changes twelve Os objects and saves
44 resident words, 2261864 model ticks in nofold (2261604 legacy),
with unchanged peak stack. Both H1024 modes, G462 exact462, canonical
DAS12, directed72, eight negative and eight corrected field-offset
checks, 36 sibling pairs and the existing observer16 pass. The first
observer invocation used an incorrect matrix directory; rerunning
against the completed matrix passed with the original accessor-body
binding and physical checks intact. O0/O1/O2 objects are unchanged.
Os relative size deficits fall to 16 profiles/29 words. Three new O2
relative timing deficits are diagnostic only. This candidate replaces
the earlier base-only trial; do not sum overlapping improvements.
