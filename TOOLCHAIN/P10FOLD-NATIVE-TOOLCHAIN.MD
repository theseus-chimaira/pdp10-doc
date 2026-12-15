# P10FOLD NATIVE TOOLCHAIN

Historical research and qualification from 2026-12-11. Measurements, source identities, and reported qualification scope are preserved; they are not current production claims.

<a id="p10super-p10fold-zero-library-reuse-20261211-v50"></a>

## Redundant zero writes and output-loop reuse V50

2026-12-11. Object-size research; integration deferred at user request.
No production changes or DSH guest activity.

Report-only census of V36 hash-bound object inputs: 44 rows, 39 JUMPN
fallthrough zero writes and five PUSHJ/POPJ tail-call motifs. After V37
min1 fold conflicts, 36 zero and five tail-call rows remain. Overlapping
corpora and duplicated libraries mean only 24 distinct object-hash,
offset,kind triples in the full 44 rows. Twenty rows refer to libc/u;
three to native toolchain/dobj. No automatic admission: computed entry,
skip-return and other Policy restrictions remain. Two system-boot zero
writes overlap existing V48 source experiments and must not be counted
again. Tail-call motifs are advisory only.

DAS reassembles historical command libc/u and DARC toolchain/dobj
byte-identically. Remove the redundant MOVEI 4,0 after JUMPN 4 in
u_puts and nd_put_name: TEXT602->601 (DATA1 BSS45 unchanged) and
1310->1309 (DATA/BSS0). The historical DARC/DLINK/OBJDUMP inputs use
identical u and dobj objects. Source-level reuse in native/dobj_native.c
replaces the duplicate nd_put_name loop with
return u_puts(fd, name) != 0 ? -1 : 0;
Preserve defined valid-name success/error behavior; null nd_put_name
is outside original contract. Current installed GCC paired build
TEXT976->937, DATA/BSS0. The installed compiler/current source does not
reproduce historical dobj TEXT1310; only compare paired builds. Do not
add the historical dobj zero saving to the 39-word reuse saving.

Native71 source-slice fixture uses actual historical or current emitted
u_puts/nd_put_name and a stub u_putc. Four variants (historical, zero,
reuse-reference, reuse), PDP-6 and KA10, 8/8 PASS. Four byte offsets,
lengths0,1,3,4,5,15,16,63, ASCII and sampled 9-bit nonzero characters,
first-error behavior, null u_puts. No full tool link or native tool
execution qualification. No production source changes. The compiler
missed a local redundant assignment, not a demonstrated correctness bug.

Research daimos-tools/research/p10super-p10fold-20261211-v50/:
census, source patches, paired assembly measurements, native logs and
versioned SQLite DB integrity ok. Tests in daimos-testkit/tests/experiments/
daimos-p10super-zero-reuse-20261211-v50.c and .sh.

<a id="p10super-p10fold-native-strings-20261211-v51"></a>

## Native DOBJ string and name decoding reuse V51

2026-12-11. Object-code size research; integration deferred. No DSH or
production changes. Paired current GCC native71 builds, -std=gnu99 -Os
-fno-builtin -fno-common -march=pdp6 -mcpu=pdp6; DAS -F -C.
The V51 reference reproduces the V50 reuse object byte-identically.

### Transformations

Replace nd_strlen, nd_streq and nd_strcpy with wrappers for the existing
PDP-6 libc strlen-v1.s, strcmp-v1.s and strcpy-v2.s. Preserve the defined
valid-string contracts; strcmp==0 maps to the original boolean. The
three external library objects consume 7+12+8=27 TEXT words. DOBJ
TEXT937->811, net99 words. No new string implementation.

In nd_read_name replace the four-word unpack array and repeated indexing
with an unsigned local word shifted left nine bits per emitted byte.
Keep the 7-bit mask, one read per packed word, 63-character maximum,
partial-output behavior on I/O failure and final NUL on success.
DOBJ TEXT811->769, additional42 words. Emitted local frame 012->004
(octal), six fewer stack words per invocation. DATA/BSS unchanged.
No claim about whole-program peak stack or execution speed.

### Linked images (decimal words)

| Program | V50 reference | Strings | Strings+unpack | Gain | BSS |
| --- | ---: | ---: | ---: | ---: | ---: |
| DARC |2057|1958|1916|141|541|
| DLINK |3887|3788|3746|141|8483|
| OBJDUMP |2621|2522|2480|141|45|

Current native program sources, common historical startup/syscall
objects, V50 u-v50.dobj, same libgcc, DLINK --daimos-uuo-relax -b 020.
The three library objects are charged to the candidate link. With
--strip-unused all variants discard the same three-word syscall_helpers
object: reference/candidate2054/1913,3884/3743,2618/2477; gain141 each.
All18 DXRCHECK runs pass. No folding plan applied. Separate executable
sizes are not additive resident RAM savings. V50 historical compiler
mismatch remains; do not compare these images with historical DOBJ1310.

### Tests

Native71 test links full DOBJ implementation against in-memory read
and seek stubs and unused output stubs. Reference, strings and unpack
on PDP-6 and KA10:6/6 PASS. Four pointer alignments, lengths
0,1,2,3,4,5,7,8,15,16,31,32,62,63, high packed bits ignored, NUL and
adjacent sentinels, short input, invalid64 length, unequal/equal and
nine-bit strings. Existing runner; no new verifier or Policy admission.
No integrated native DARC/DLINK/OBJDUMP execution, performance or
peak RAM qualification. Production tools remain unchanged.

Research daimos-tools/research/p10super-p10fold-20261211-v51/:
source patches, assembly and link hashes, native logs, input hashes,
versioned DB dsh-functions-super-fold-v51.sqlite3 (integrity ok).
Testkit tests/experiments/daimos-p10super-native-names-20261211-v51.c
and .sh. No install or merge.

<a id="p10super-p10fold-native-pack-20261211-v52"></a>

## Native DOBJ packing and halfword expressions V52

2026-12-11. Object-size research; integration deferred. No production
source changes or DSH guest activity. V51 combined object and all
three V51 stripped reference images reproduced byte-identically.
Same installed GCC native71 options and DAS/link inputs as V51.

### Independent variants (decimal TEXT words)

| Variant | TEXT | Gain vs V51 |
| --- | ---: | ---: |
| V51 reference |769|0|
| Pack partial word then shift padding |764|5|
| Pack four slots with remaining length |744|25|
| Shared symbol-field decoder helper |771|-2|
| Local halfword expressions |727|42|
| Combined remaining length + halfwords |702|67|

Keep the original strlen/63-character limit and one-word write/error
semantics. The selected packing loop uses a remaining-length counter
and increments the source pointer only for actual characters. Each
word contains four 9-bit slots masked to 7-bit character values, with
zero padding. No shift by 36. No additional buffer. For the native
36-bit unsigned kword_t domain, local halfword expressions replace
calls to nd_lh/nd_rh after their definitions; exported ABI retained.
This is target-specific, not a generic host-width macro contract.
The shared symbol decoder is rejected on size grounds, not a failure
of the underlying reuse idea. No new Policy or equivalence verifier.

### Linked images with strip-unused (decimal words)

| Program | V50 | V51 | V52 | BSS |
| --- | ---: | ---: | ---: | ---: |
| DARC |2054|1913|1846|541|
| DLINK |3884|3743|3676|8483|
| OBJDUMP |2618|2477|2410|45|

Additional67 words per executable, 208 since V50 reference; separate
images are not additive resident RAM savings. All6 DXRCHECK runs pass.
No change in DATA/BSS of DOBJ object. No fold plan applied.

### Focused regression

Native71 full DOBJ implementation linked against in-memory word I/O
stubs and existing libc string routines. Reference/combined PDP-6 and
KA10 4/4 PASS. Reuses V51 string/name cases and adds packing lengths,
byte alignments, high-bit masking, zero padding, failure on last word,
64-character refusal, nonzero-base DOBJ header, indexed and callback
symbol access (callback changes file position), relocation fields,
positive/negative addend boundaries, invalid relocation type and short
relocation record. Not an exhaustive malformed-file test or native
whole-tool execution. No measured runtime speed or peak RAM claim.

Evidence daimos-tools/research/p10super-p10fold-20261211-v52/:
source patches, six object and six image hashes, native logs, versioned
SQLite DB dsh-functions-super-fold-v52.sqlite3 (integrity ok).
Testkit tests/experiments/daimos-p10super-native-pack-20261211-v52.c
and .sh. No integration, install or merge.

<a id="p10super-p10fold-active-toolchain-20261211-v53"></a>

## Active native toolchain object-size research V53

2026-12-11. Research only; production integration deferred. Distinguish
legacy daimos-tools/native from current DAIMOS/userland/toolchain.
Current DAIMOS HEAD at measurement 3073b121; relevant sources clean.

### Historical comparison, not a current saving

The V52 legacy linker reference reproduces byte-identically. Remove
unused local-cache section/value fields, reuse nd_strcpy, pack bounded
global and local metadata, then reuse nd_obj_each_symbol for linear
local loading. Best legacy experiment: TEXT2179->2150, BSS8438->7382;
stripped DXR image3676->3647, BSS8483->7427, combined12159->11074.
All seven legacy linked variants pass DXRCHECK, no native qualification.
The current DAIMOS linker already has dynamic tables, packed local
metadata and streaming local traversal. Do NOT count the legacy
1056-word BSS or 29-word TEXT gain as a new DAIMOS saving.

### Current sources

Transfer only the V50-V52 string reuse, name unpack/pack and native
halfword expression changes into current toolchain/dobj.c; retain all
current DOBJ1/DOBJ3 parsing, relocation and archive validation logic.
Current paired installed GCC native71 -std=gnu99 -Os -fno-builtin
-fno-common -march=pdp6 -mcpu=pdp6 and DAS -F -C: DOBJ TEXT1307->992,
DATA/BSS0. Existing libc strlen/strcmp/strcpy cost27 words.

Current dlink.c: reuse nd_strcpy in bounded store_name; pack the
15-bit global name offset and three-bit section in one word. 512
logical definitions, at most64 characters each including NUL, ensure
all name starts fit. Full object index and 36-bit value remain separate;
no new object limit, no truncation of absolute values or invalid section
codes. Struct nl_def four->three words, saving one word per allocated
entry (not a measured heap peak). At512 live entries the records occupy
512 fewer words; allocation capacity and allocator overhead are separate.
DLINK TEXT3039->3033, BSS2757 unchanged.

### Current paired stripped links (decimal 36-bit words)

| Program | Reference image | Candidate image | Gain | BSS |
| --- | ---: | ---: | ---: | ---: |
| DARC |2542|2254|288|557|
| DLINK |5934|5640|294|2803|
| OBJDUMP |3015|2727|288|45|

Current tool sources with identical historical shared startup/syscall/u
and (for DLINK) stdlib/memcpy/memset inputs, same installed libgcc,
DLINK --strip-unused --daimos-uuo-relax -b 020. New string objects
charged to candidate only. All six DXRCHECK PASS. Not a byte-identical
reproduction of the deployed historical full build; valid paired current
source measurements. No fold plan, no additive counting with legacy
V50-V52 experiments, no runtime timing or measured peak RAM.

### Regression evidence

Adapt V52 focused native DOBJ fixture to current streaming callback
contract (callback must not move input position). Add DOBJ3 full-word
relocation and invalid symbol index; preserve names, I/O errors, DOBJ1
and relocation field cases. Reference/reuse PDP-6 and KA10 4/4 PASS.
Initial test link had an omitted u_putc stub, which pulled conflicting
library definitions; add the missing stub, not a production workaround.
Separate focused actual-source metadata fixture: reference/packed
PDP-6 and KA10 4/4 PASS. Verify native sizeof, high name offset,
object index64, all eight section codes, duplicate/capacity refusal,
36-bit ABS WORD36 wrap. Preallocated test arrays, no allocator or whole
native tool execution qualification. No new Policy or verifier.

Research daimos-tools/research/p10super-p10fold-20261211-v53/:
legacy/current patches and sizes, source/input hashes, logs, versioned
SQLite dsh-functions-super-fold-v53.sqlite3 (integrity ok). Tests in
daimos-testkit/tests/experiments/daimos-p10super-active-native-20261211-v53
and daimos-p10super-active-meta-20261211-v53 (.c and .sh).
No production edits, installation, merge, or DSH guest work.

<a id="p10super-p10fold-dlink-bitmap-20261211-v54"></a>

## Native DLINK bitmap and local expressions V54

2026-12-11. Research only; production integration deferred. Uses the
current DAIMOS linker V53 packed-source candidate, not the legacy
native implementation. The V54 source reference is byte-identical to
V53, but its newly compiled object is 59 TEXT words shorter (3033 to
2974). Assembly differences are confirmed; the exact compiler/toolchain
change responsible is not isolated. Compare V54 paired builds only;
do not count the 59 words as a V54 transformation gain. Installed GCC
native71 -std=gnu99 -Os -fno-builtin -fno-common -march=pdp6 -mcpu=pdp6;
DAS -F -C. Tool and source hashes recorded.

### Variants (decimal words)

| Variant | TEXT | BSS | DXR image | DXR BSS |
| --- | ---: | ---: | ---: | ---: |
| Reference |2974|2757|5581|2803|
| Dynamic bitmap |2982|27|5589|73|
| SIXBIT octal scan |2955|2757|5562|2803|
| Local halfword expressions |2932|2757|5539|2803|
| Combined |2921|27|5528|73|

The 2731-word maximum relocation map becomes a one-word pointer and
an exact ceil(output_image_words/36) word calloc allocation. Existing
maximum and bitmap layout retained; zero-size write does not dereference
NULL (u_write_words_all contract). Allocation failure precedes output
open/truncation. Existing native command emits a single image and exits;
no general reusable multi-image lifetime contract. At 4096 output
words the bitmap needs114 heap words rather than2731 static words.
Actual net RAM savings depend on output size, allocator overhead,
other heap allocations and VM rounding; at maximum output size no
bitmap payload savings. Static image+BSS8384->5601, -2783 words;
53 fewer image words, 2730 fewer static BSS words. No measured heap
peak or timing claim. SIXBIT scanner reads the single validated
payload word, shifts six bits per digit, checks 020..027; six digits
fit 18 bits. Halfword expressions retain target 36-bit semantics.
No change to Policy or relocation admission logic.

All five stripped links pass DXRCHECK, same V53 DOBJ candidate and
historical shared libraries, --strip-unused --daimos-uuo-relax -b 020.
No fold plan. Native test uses actual linker source writer with
in-memory DOBJ/DXR I/O and an allocation stub. Reference/combined on
PDP-6/KA10 4/4 PASS. Exercises SIXBIT numbers lengths1..6, max value,
invalid digit and lengths0/7, relative and fixed-base output, TEXT/DATA
relocations crossing bitmap word boundary, exact two-word allocation
for38-word image and allocation failure before output open. Not a
real allocator/whole-tool guest test. No production edits or DSH work.

Research daimos-tools/research/p10super-p10fold-20261211-v54/:
patches, object/image measurements, input/tool hashes, native logs and
SQLite dsh-functions-super-fold-v54.sqlite3 (integrity ok).
Testkit tests/experiments/daimos-p10super-dlink-bitmap-20261211-v54.c
and .sh. No integration, install or merge.

<a id="p10super-p10fold-dlink-fixed-20261211-v55"></a>

## Native DLINK fixed-base bitmap and opcode compaction V55

2026-12-11. Research only; production integration deferred. User
confirmed a new compiler was installed before V54. V55 reproduces
V54 combined object and stripped image byte-identically; all V54
input and tool hashes checked unchanged. Same native71 GCC and DAS
options as V54. No compiler-reference difference counted here.

### Paired measurements (decimal 36-bit words)

| Variant | TEXT | DXR image | DXR BSS |
| --- | ---: | ---: | ---: |
| V54 reference |2921|5528|73|
| Fixed-base zero map |2964|5571|73|
| Grouped opcode predicate |2875|5482|73|
| Local halfword construction |2918|5525|73|
| Compact (opcode + halves) |2872|5479|73|
| Combined (compact + fixed) |2915|5522|73|

Grouped opcode test preserves the original classification of all 512
nine-bit opcodes: memory destination bit 1 in 0200..0237,
0270..0277 and 0400..0577 plus original isolated exceptions and
0350..0357/0370..0377 groups. No relaxation of existing checks or
new Policy. Local nd_halves expression uses unsigned native 36-bit
truncation and explicit RH mask; exported DOBJ ABI unchanged.

Fixed-base linking does not set relocation bits. Skip calloc for
nonzero base and emit exactly ceil(image_words/36) zero words using
a bounded 64-word stack buffer (67-word local frame in emitted code).
Relative images retain the V54 allocation and failure path. The
writer still emits the full DXR map; no format or limit change.
Allocation-free fixed linking costs43 TEXT words over compact.
For a 4096-word output it avoids114 heap payload words; compact
remains smaller for relative-only usage or very small outputs.
No measured actual peak RAM or execution timing. No default chosen.
The native command emits one output and exits, not a reusable writer.

All six paired stripped links pass DXRCHECK. Reference, compact and
combined on PDP-6 and KA10 6/6 PASS using the existing V54 in-memory
writer fixture extended with all512 opcode comparisons against the
original predicate, halfword truncation boundaries, fixed-base output
with allocator refusal, relative allocation refusal before output
open, 130-word zero map across three chunks and later-chunk write
failure. Real allocator, full guest tool invocation and measured
performance remain unqualified. No production changes or DSH work.

Research daimos-tools/research/p10super-p10fold-20261211-v55/:
source patches, six object and image hashes, input/tool hashes,
native logs and SQLite dsh-functions-super-fold-v55.sqlite3
(integrity ok). Testkit tests/experiments/
daimos-p10super-dlink-fixed-20261211-v55.c and .sh.

<a id="p10super-p10fold-dlink-relocation-20261211-v56"></a>

## Native DLINK relocation compaction V56

2026-12-11. Research only; production integration deferred. Reference
is the V55 compact variant, not the fixed-base zero-map variant.
Object and stripped image reproduced byte-identically; prior tool
and input hashes verified. Same installed native71 GCC and DAS options.

### Paired sizes (decimal 36-bit words)

| Variant | TEXT | DXR image | DXR BSS |
| --- | ---: | ---: | ---: |
| V55 compact reference |2872|5479|73|
| Reuse signed sum |2869|5476|73|
| Sum and relocation type encoding |2864|5471|73|
| Indexed section bases |2856|5463|73|
| Exact instruction and I/X comparison |2851|5458|73|
| Sum, types, comparisons |2843|5450|73|
| All selected changes |2827|5434|73|

Cache the signed relocation sum and type. Validate halfword relocation
types 1..4 before using the odd/even local/symbol bit and LH/RH range.
Retain negative RH18 displacement exception, overflow refusal,
relative LH refusal, full-word relocation handling and all existing
relocation ownership checks. Replace three named section bases with
a three-word array, retaining the existing invalid-section fallback.
Use equivalent full instruction equality for the existing direct-call
predicate and combine the indirect/index fields into one mask. All
preconditions and relocation conflict checks remain unchanged; no
new Policy or admission rules. No increased DATA/BSS or per-object
record size. No new fixed-base bitmap experiment in this version.

All seven paired stripped images pass DXRCHECK. Reference and selected
actual-source regression PDP-6/KA10 4/4 PASS. Reuses V54/V55 I/O,
bitmap, octal and 512-opcode witnesses. Adds 672 halfword relocation
cases (2 bases, 8 sections, 7 types, 6 addends), WORD36 absolute wrap
and fixed/relative local cases, invalid symbol indices, direct-call
positive and all 36 single-bit differences, and existing guard
conditions. Tests use in-memory I/O and allocation stub; not exhaustive
relocation validation, real allocator, full guest tool invocation or
runtime measurement. Combined image+BSS5552->5507, gain45 words
versus V55 compact; no additional heap payload changes. No fold plan
applied. Previous fixed-base variant remains available separately.

Research daimos-tools/research/p10super-p10fold-20261211-v56/:
source patches, seven object and seven image hashes, input/tool hashes,
native logs and SQLite dsh-functions-super-fold-v56.sqlite3 (integrity
ok). Testkit tests/experiments/daimos-p10super-dlink-reloc-20261211-v56.c
and .sh. No integration, install, merge or DSH guest activity.

<a id="p10super-p10fold-refold-native-20261211-v57"></a>

## Refold current optimized native toolchain V57

2026-12-11. Research only; production integration deferred. Use V53
active DOBJ/DARC/OBJDUMP and V56 selected DLINK objects and the same
shared explicit library inputs. No-fold stripped DXRs reproduce V53
and V56 byte-identically. Prior V56 input/tool hashes verified.
P10FOLD/P10SUPER V49 and exact component selector V37 reused unchanged.
The archive libgcc is a link input but not enumerated for folding.

### Paired DXR image sizes (decimal words)

| Program | No fold | min1 | min2 | BSS |
| --- | ---: | ---: | ---: | ---: |
| DARC |2254|2246|2247|557|
| DLINK |5434|5423|5424|73|
| OBJDUMP |2727|2719|2720|45|

V37 exact selection completes for all six groups and matches greedy
savings; some anchor directions differ. All15 DXRCHECK runs pass.
The four DLINK min1 folds remove 5-word duplicated nd_read_at/write_at
error tails, 3-word heap_data_words suffix onto nd_name_words, 2-word
u_text_sink_flush inactive return onto attach return, 1-word strcmp
return onto __main. DARC and OBJDUMP share all but the heap fold.
No extra JRST in these zero-cost plans. BSS unchanged. All three
P10SUPER global scores zero, no new branch-report candidate. No
automatic transformation, changed admission Policy or new verifier.

Native standalone fixture links the exact original shared DOBJ objects
using original DLINK greedy/exact min1 plans (excluding production main,
CRT and syscall veneers). Reference/greedy/exact on PDP-6 and KA10:
6/6 PASS. Exercise both seek-error tails and successful/failed I/O,
attach/flush/detach, strcmp equal/unequal/empty, name-word rounding,
malloc/calloc/realloc/free with a bounded in-memory BRK stub. Actual
allocator code, but not real guest syscalls or full native tools.
No timing or peak RAM qualification.

### Remaining suffix potential

Reuse V45 exact range/shape census with V57 P10SUPER reports and
exact min1 baseline plans. DARC68, DLINK212, OBJDUMP49 reported pairs;
all exact by existing range comparison. Additional one-JRST projected
upper bounds (weighted nonoverlapping donor intervals ignoring anchor
conflicts/hotness): DARC35, DLINK103, OBJDUMP31 words. Report-only,
not additive, not a qualified plan or new executable saving. No
one-JRST transformations applied. Scope remains explicit objects.

Research daimos-tools/research/p10super-p10fold-20261211-v57/:
input lists/hashes, plans, raw super reports, exact candidate groups,
link sizes, suffix census, native logs and versioned SQLite
snapshot dsh-functions-super-fold-v57.sqlite3 (integrity ok).
Native fixture daimos-testkit/tests/experiments/
daimos-p10fold-native-reuse-20261211-v57.c and .sh.
No production install/merge or DSH guest work.

<a id="p10super-p10fold-compiler-magic-20261211-v59"></a>

## Compiler matrix and native constant signatures V59

2026-12-11. Research only; production integration deferred. V58
one-JRST candidates remain report-only. No approved cold list or new
plan format. GCC3.2 generic crossjumping is intrafunction; target
prologue/epilogue expansion does not provide a shared epilogue outliner.
No compiler changes. Existing -Os enables crossjumping. 17 configurations
on each of V56 selected DLINK and V53 active DOBJ reuse, 34 builds OK.
DLINK reference2827, without crossjumping2879; DOBJ reference987,
without crossjumping1038, without GCSE981. All other tested DLINK
options are no smaller than -Os. Do not select no-GCSE as a production
workaround; its six-word saving is an unqualified local finding.
Reference DLINK object matches V56; DOBJ current compiler reference
987 vs historical V53 992; current DARC/OBJDUMP also rebuilt. Count
only paired current-build differences. No new compiler installation.

### Source changes

Common experimental nd-magic-v59.h macro encodes six fixed ASCII
characters into SIXBIT at compile time. Replace only known valid
DOBJ1/DOBJ3/DARC1/DXR2/TX2 string constants in current candidates.
Keep generic nd_magic and public ABI. DOBJ constant signatures987->972;
nd_read_exact remaining-count/pointer loop987->982, combined967.
Preserve zero-length and valid positive partial-read contract, error
return for nonpositive reads. A positive read at least the remaining
count finishes the loop. No new I/O bounds or malformed record rules.
DLINK2827->2798; DARC456->453. No DATA/BSS growth. Macro header shared.

### Paired DXR results (decimal 36-bit words)

| Program | Reference no fold | Candidate no fold | Reference min1 | Candidate min1 | BSS |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| DARC |2239|2216|2231|2208|557|
| DLINK |5429|5380|5418|5369|73|
| OBJDUMP |2718|2698|2710|2690|45|

All12 DXRCHECK PASS. Same library inputs and V49 zero-cost folding;
new plans generated for new object offsets. No additional retained
JRSTs, gains23/49/20 attributable to source changes, not compiler or
fold count changes. No full guest tool invocation or timing claim.

### Qualification

Existing testkit V53 DOBJ1/3/name fixture recompiled and linked against
actual V59 reference/combined DOBJ assembly, PDP-6/KA10 4/4 PASS.
Existing V56 linker relocation/writer fixture reused unchanged,
reference/selected current sources with V59 combined DOBJ, 4/4 PASS.
Includes DXR output header, 672 halfword cases, WORD36, 512 opcode
classification comparisons and name/error cases from those fixtures.
New targeted partial-read/archive fixture creation was blocked by the
execution environment; those additional cases were not run. DARC
writer full native execution not qualified. No new testkit files.

Research daimos-tools/research/p10super-p10fold-20261211-v59/:
flags, source patches/shared header, object and image hashes, input
lists and fold plans, regression log and SQLite versioned snapshot
(dsh-functions-super-fold-v59.sqlite3, integrity ok). No production
changes, install, merge or DSH guest work.

<a id="p10super-p10fold-dobj-frame-20261211-v60"></a>

## DOBJ name decoding and frame experiments V60

2026-12-11. Research only; production integration deferred. V59
combined DOBJ object and all three folded reference images reproduced
byte-identically. All V59 recorded source/input/tool hashes match.
Same installed GCC native71 options, DAS and V49 min1 folding.

### Variants (decimal TEXT words)

| Variant | TEXT | Gain |
| --- | ---: | ---: |
| Reference |967|0|
| Reuse header buffer |969|-2|
| Local halves/name-word expressions |969|-2|
| Native signed addend expression |967|0|
| Remaining-length name decoder |953|14|
| Name decoder and header reuse |955|12|
| All changes |957|10|

The selected size variant (read) decrements the remaining name length
per emitted character, breaking the four-slot loop at zero. Retain the
same 7-bit mask, 63-character bound, one read per packed word, failure
behavior and success NUL. No additional buffer or checks removed.
The separately tested buffer variant reuses the already consumed
five-word header for the two-word symbol header. Actual nd_obj_parse
frame decreases from octal043 to042 (decimal35 to34); TEXT increases
by two. Keep this alternative separate; no claim of peak RAM saving.
Local-expression and addend variants not selected: no size benefit.
The addend experiment additionally depends on native signed conversion
semantics and has no separate native qualification. No compiler edits,
new verifier, shared epilogue transformation or Policy changes.

### Folded DXR image sizes (decimal words)

| Program | V59 | Read | Read+buffer | BSS |
| --- | ---: | ---: | ---: | ---: |
| DARC |2208|2194|2196|557|
| DLINK |5369|5355|5357|73|
| OBJDUMP |2690|2676|2678|45|

Nine DXRCHECK PASS. All fold plans regenerated; gains reflect linked
images with V49 zero-cost folding. No additional retained JRSTs.
Existing V53 testkit native DOBJ fixture, compiled in V59, replayed
against actual V60 reference/read/read+buffer assembly on PDP-6 and
KA10:6/6 PASS. No new testkit code. V59 partial-read/archive-specific
qualification still open. Full guest tool execution, timing and
peak stack measurements remain unqualified. No DSH work.

Research daimos-tools/research/p10super-p10fold-20261211-v60/:
source patches, seven object hashes, nine image hashes, input lists,
fold plans, native log, versioned SQLite snapshot
 dsh-functions-super-fold-v60.sqlite3 (integrity ok).
No production changes, installation or merge.

<a id="p10super-p10fold-native-alternatives-20261211-v68"></a>

## Native tool alternative scoring and DOBJ parser frames V68

2026-12-11. Research only; production integration deferred. V60 and
V67 recorded inputs verified. Reuse V49 admission and V37 exact
selector; no new verifier or Policy. Seven prior V60 DOBJ alternatives
and seven new parser alternatives, two DARC apps, eight DLINK apps
(V59 magic and V56 variants), one OBJDUMP app. Same explicit library
inputs and --strip-unused --daimos-uuo-relax -b 020 with libgcc.
Earlier unqualified variants remain report-only. No flag changes.

### Exact selection and actual links

| Program | Combinations | Best image | BSS | Offset variant image |
| --- | ---: | ---: | ---: | ---: |
| DARC |28|2194|557|2200|
| DLINK |112|5355|73|5361|
| OBJDUMP |14|2676|45|2682|

All154 searches complete and all154 DXRCHECK PASS. Unique minimum
per program, V60 read with V59 apps. Score TEXT+DATA+BSS-fold_words
exceeds actual image+BSS by3 in every measured combination; exact
ranking matches for these input sets, not a universal linker model.
No extra image reduction. Best image sizes match V60; exact selector
reverses the common five-word read_at/write_at error-tail donor
relative to V60 greedy, so byte identity with V60 is not claimed.
No new full native tool runs or new native qualification of exact
folded images. Keep known V60 greedy reference distinct.

### Parser frame experiments

| DOBJ variant | TEXT | Local frame |
| --- | ---: | ---: |
| V60 read reference |953|35|
| discard |958|20|
| reuse |960|17|
| chunk |970|18|
| offset |959|17|
| remaining |962|17|
| countdown |965|17|
| shared |960|19|

nd_obj_parse needs readable symbol framing but discards decoded names.
Read every packed word using existing nd_read_exact and nd_name_words;
retain all name length, symbol, relocation and failure checks. Offset
variant reuses five-word header buffer for symbol header and one packed
word, increments off after successful reads. No seek-over-unread-data
shortcut. Public name decode ABI unchanged in selected candidates.
No extra DATA/BSS. Reference/discard/offset form static-size/frame
tradeoffs; offset reduces frame35->17 with six extra TEXT/image words.
Frame includes saved register area as emitted by GCC; no measured
peak RAM or speed. Other new variants not natively qualified.

New testkit fixture extends V53: all64 name lengths at five partial
read limits (320 valid and2640 truncated name cases per run), arbitrary
packed padding, existing DOBJ1/3/name/relocation tests; exact partial
reads at chunk sizes1..8, zero request, read failure/EOF, DARC header,
valid/missing symbol, wrong magic, truncated member, invalid member
offset and too-short payload. Reference/discard/offset actual-source
assembly on PDP-6 and KA10 6/6 PASS. Closes V59 focused partial-read
and archive regression gap, not full filesystem/guest qualification.

Research daimos-tools/research/p10super-p10fold-20261211-v68/:
source patches, score script,154 link/score rows,14 object/frame rows,
input hashes, best plans, native log and SQLite
 dsh-functions-super-fold-v68.sqlite3 (integrity ok).
Testkit tests/experiments/daimos-p10super-dobj-parse-20261211-v68.c/.sh.
No production changes, installation, merge or DSH guest work.
