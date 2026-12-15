# P10FOLD DSH

Historical research and qualification from 2026-12-11. Measurements, source identities, and reported qualification scope are preserved; they are not current production claims.

<a id="p10super-p10fold-dsh-v359-20261211-v69"></a>

## Read-only DSH V359 size census and relinks V69

2026-12-11. User requested current minimal DSH image size. No source
change or DSH guest work. V359 integrated isolated GCC build stamp
minimal-000. Normal Makefile image and reference reproduce identical
SHA256 feb56debdb247383fb59504613d774227d26004580bd79c7bb54aefb7b8b1fd3.
TEXT9272, DXR10343, BSS830, initial logical allocation12213, PS sample
12288, not high water. TEXT already below10KW; DXR103 words above10240.
User's primary peak VM <=12288 remains unchanged. V359 profile56/56
and swap11/11 were previously recorded, not rerun here.

V49 P10FOLD with V37 exact selection, same ordered 34 objects, also
32 retained objects excluding the two objects stripped by V359.
Existing V359 layout condition reused unchanged. Four exact searches
complete, greedy and exact images identical per case. Minimum1
image10341 (two-word parser/heap fold added relative to V359),
minimum2 image10346. Full and retained sets give identical images.
BSS830 unchanged; nine DXRCHECK PASS and all startup adjacency checks
PASS. No native qualification of new candidate. To reach <=10240
needs101 more words, or102 for strictly below. P10SUPER reports 11
schedule matches but zero global score, three advisory ADDI1/JRST
words, no branch candidates. No transformation applied. DB V69
integrity ok; evidence daimos-tools/research/p10super-p10fold-20261211-v69/.
No production changes, integration, or modification of V359 evidence.

<a id="p10super-p10fold-dsh-suffix-20261211-v70"></a>

## DSH-targeted suffix census and source-bound peepholes V70

2026-12-11. User explicitly requests continued P10SUPER/P10FOLD
research with DSH as corpus. Use isolated V359 retained32 objects and
V69 exact min1 reference. No productive DSH changes or system guest
runs. All V69 recorded input hashes verified. Reuse V45 range/shape
adapter and V58 weighted exact selector; no new verifier or Policy.

### Report-only additional suffixes

158 distinct pairs,158 exact; 260 one-JRST directions overall,60
baseline-compatible donor intervals,81-word interval-only upper bound.
Weighted exact conflict selection completes with 24 sites/55 net words
(713 nodes), retaining V69 donor and anchor ranges. Alternatives with
higher synthetic jump penalty:18 sites/49 words,9/31,2/10,1/6. All six
searches complete. Biggest donors: execution layout18, variable code7,
environment encoder6, postfix parser5, s6_join4, others15. No retained
JRST plan emitted. Existing explicit cold-symbol Policy still required;
not all sites classified cold. 10341-55=10286 projected image, not linked
or qualified. Re-evaluate after any source/layout change. No measured
hotness, speed or peak RAM. Not an additive guarantee with peepholes.

### Source-bound peephole witnesses

V69 report identifies three ADDI1/JRST pairs. Two direct assembly
sources reproduce original V359 DOBJ byte-identically under DAS -F -C.
Replace ADDI 2,1 / JRST s6_append_raw_v209 with AOJA in the packed
append wrapper (valid bounded pointer); ADDI 15,1 / JRST s6o_find_v297
with AOJA in bounded option-index loop. The local report admission is
not a general flag/overflow proof. No new automatic rewrite/emitter.
Third candidate dsh_receive_release_v313+074 in synthesized layout
remains unmodified. Keep source patches in research only.

| Variant | Image | BSS | Fold words |
| --- | ---: | ---: | ---: |
| V69 retained exact |10341|830|41|
| Append only |10340|830|41|
| Getopt only |10340|830|41|
| Both |10339|830|41|

Decimal 36-bit words. Four exact selections and DXRCHECK PASS; V69
reference reproduced byte-identically. Startup adjacency checks PASS.
No BSS growth, no additional jumps. Reuse existing testkit V209 packed
append and V127 scanner fixtures, compile against isolated V359 headers.
Reference/candidate standalone SIMH PDP-6/KA10,8/8 PASS. Test runner
assembles sources (not proven byte-identical to DAS -F -C link objects).
No full DSH guest execution, exhaustive flag or peak RAM qualification.
No new testkit C code; existing tests reused. Initial unsupported DAS
-c invocation corrected before measurements. Need99 further image
words to reach <=10240,100 for strictly below. Reference integrated
V359 remains10343, not replaced by this experiment.

Research daimos-tools/research/p10super-p10fold-20261211-v70/:
source patches, exact suffix directions, selected candidates and
tradeoff, four link/plan records, native log, inputs, SQLite snapshot
 dsh-functions-super-fold-v70.sqlite3 (integrity ok).
No installation, merge, production changes, new Policy or system test.

<a id="p10super-p10fold-dsh-literals-20261211-v71"></a>

## DSH literal-pool sharing V71c

2026-12-11. Targeted optimizer research on V70 combined retained32
objects. No productive source or tool changes. V70 input hashes
verified. Reuse V222 unexported end-of-explicit-TEXT marker and V295
DOBJ reader. All32 marker objects reproduce the originals byte-exact.
148 automatic TEXT literal words,127 absolute,21 relocated;23 raw
value duplicate groups,32 duplicate absolute words (22 groups spanning
objects). Counts are accounting, not an arbitrary aliasing permission.

### Explicit frame descriptor pool witness

14 repeated numeric [n,,n] descriptors used by MOVE AC0/AC7 or
ADD/SUB AC17, 143 read operands in13 consumers; append14 constants to
permanent frame helper TEXT after its final JRST, before reclaimable
startup DATA. Keep all other literals, no new instructions or calls.
Initial V71 and V71b generator variants REJECTED: DAS numeric pair
literals [10,,10] and [010,,010] both assemble octal halves, but .word
10,,10 assembles decimal halves. V71 incorrectly emitted bare .word
numbers; V71b incorrectly changed bracket input radix. Targeted DAS
probe establishes actual behavior. V71c retains bracket octal parsing
and emits explicit leading-zero octal .word halves. Invalid variants
and measurements preserved separately; never select them by size.
All143 V71c new symbol operands have same original opcode/AC and
same actual original literal value in DOBJ (125 TEXT and18 executable
DATA locations), zero symbol addends. This is a fixed witness regression,
not a new general aliasing verifier or admission rule.

| Variant | Image | BSS | Fold words |
| --- | ---: | ---: | ---: |
| V70 reference |10339|830|41|
| V71c plain |10358|830|0|
| V71c folded |10317|830|41|

Raw TEXT9309->9287. Exact and greedy plans agree, DXR identical.
Three corrected DXRCHECK PASS, existing V359 startup adjacency
conditions PASS including non-PURE condition. Common constants are
permanent resident before startup DATA. No extra jump instructions.
Existing V127 standalone native getopt fixture with actual V70
reference and V71c shared pool sources, PDP-6/KA10 4/4 PASS.
No claim of full DSH guest, frame/heap pressure, timing or peak RAM
qualification; native test runner assembler settings not proven equal
to the full link's DAS -F -C. Need77 more words to <=10240,78 strictly
below; 18 words to strictly below10300. V359 integrated remains10343.

### Recomputed suffix census after pooling

V49 P10SUPER global score0, one remaining advisory peephole word.
Reuse V45/V58 shape and selection.161 exact pairs,266 one-JRST
directions,63 compatible donor intervals,87-word interval-only bound.
Exact26 sites/59 net words (718 nodes), all six penalty runs complete.
Projected10317-59=10258; not linked. Cold-symbol Policy still applies;
no automatic literal transformation or retained-JRST plan. All other
potential duplicate constants require separate review. Prefer existing
Policy and explicit literal provenance over a new verification scheme.

Research daimos-tools/research/p10super-p10fold-20261211-v71/:
marker census, corrected and rejected source variants, 143 fixed
operand comparisons, link records, suffix reports, hashes, native log,
SQLite dsh-functions-super-fold-v71.sqlite3 (integrity ok).
Testkit tests/experiments/daimos-p10super-dsh-literal-pool-20261211-v71.sh.
No production changes, installation, merge or DSH guest work.

<a id="p10super-p10fold-dsh-literals-20261211-v72"></a>

## Extended DSH literal pool V72

2026-12-11. Research only; V71c retained32 object inputs and recorded
hashes reused. Explicit selected source operands, not an unrestricted
literal aliasing policy. Keep existing permanent frame helper pool.

Eight additional shared constants: -1, -2, negative signed comparison
limit, AND mask and four absolute indexed byte-pointer descriptors.
Derive the exact values using DAS on the original literal spellings,
rather than implementing another assembler expression parser. Emit
explicit octal full-word constants. Only the specific CAM, AND, LDB
and DPB uses are selected. DPB uses a fixed pointer word and writes the
addressed byte, not the descriptor. No ILDB/IDPB, address-valued symbol
literals or arbitrary equal data aliases. No new Policy or verifier.
58 operands (48 TEXT,10 executable DATA) in six consumer objects and
eight constants in existing helper; fixed regression confirms original
instruction LH and exact literal value for all58. All zero addends.

| Variant | Image | BSS | Fold words |
| --- | ---: | ---: | ---: |
| V71c folded |10317|830|41|
| V72 plain |10349|830|0|
| V72 folded |10308|830|41|

Raw TEXT9287->9278. Three DXRCHECK PASS; greedy and exact images
byte-identical. Existing non-PURE startup adjacency conditions PASS.
No extra instructions or calls. Reuse existing P10RUN regression
infrastructure with fixed native ASM fixture reading actual V72 pool:
comparisons, mask, LDB and DPB versus original literals. PDP-6/KA10
2/2 PASS. Not full consumer function or DSH guest execution; the
runner's assembler options are not established identical to DAS -F -C.

Recomputed V45/V58 suffix census unchanged:161 exact pairs,266
one-JRST directions,63 compatible donor intervals;26 sites/59 net
words after conflicts. All six penalty searches complete. P10SUPER
score0, one advisory peephole remains. Projected10249 with suffix
folding, not linked or qualified; cold-symbol Policy unchanged.
Need68 words to <=10240,69 strictly below;9 to strictly below10300.
No peak RAM or timing measurement. Integrated V359 remains10343.

Research daimos-tools/research/p10super-p10fold-20261211-v72/:
source experiment, exact literal probe,58 operand comparisons,
link/suffix records, input hashes, native log, SQLite versioned
snapshot dsh-functions-super-fold-v72.sqlite3 (integrity ok).
Testkit tests/experiments/daimos-p10super-dsh-literals-20261211-v72.s/.sh.
No production edits, installation, merge or DSH system guest work.

<a id="p10super-p10fold-dsh-v363-20261211-v73"></a>

## DSH V363 optimizer rebase V73

2026-12-11. User selects latest V363 source-integrated checkpoint,
commit fcbaf3e33b9f1d952a84c2c82c8baf23625de61d on
checkpoint/dsh-v360-20261211-v363. Reference minimal-000 DXR
10313 TEXT9242 DATA1071 BSS933 initial12286, SHA256
c04085d69ab9da90dcd934c6913ac5b0e01726a0c9e0d6b4576d520fcac964d1.
Two independent checkpoint build images and captured layout reference
identical. See pdp10-doc USER/DSH-CHECKPOINT-20261211-V363.MD at
b0dc585; measured depth/swap VM peaks13312, 12KW goal NOT met.
Do not confuse the initial extent or PS sample with peak.

Capture existing V359 layout script in private V73 workspace by
retaining its temporary directory, recording ordered input list,
and pointing to original checkpoint frame helpers. No production
source modifications. Reference image and map byte-identical.
34 linked objects,32 retained. V70 two ASM reference objects identical
to new checkpoint objects, reuse exact candidate objects. Repeat
V71c marker census (32/32 exact,149 pool words,128 absolute,21 reloc,
33 raw redundant words), then repeat V71c and V72 explicit source
experiments. Initial replay invocation lacked output source directory;
corrected before link measurements. Prior V72 input hashes verified.

| Stage | Image | BSS | Gain vs preceding |
| --- | ---: | ---: | ---: |
| V363 |10313|933|0|
| Exact min1 |10311|933|2|
| V70 peepholes |10309|933|2|
| Frame pool |10286|933|23|
| Extended literals |10277|933|9|

Four exact selections; 41 fold words each, 11 DXRCHECK PASS and
startup adjacency checks PASS. Greedy/exact images identical for
all three replay stages. Fixed operand regression145 frame +58
other constants,203/203 equal original values and instruction LH.
Six native focused V71/V72 fixture runs PASS on PDP-6/KA10.
No full DSH guest or new measured peak qualification. Initial extent
arithmetic12250 (rounded12288); no claim 12KW peak achieved.

Recomputed V45/V58 suffix report:161 exact pairs,266 directions,
63 compatible donor intervals,26 sites/59 net words; six weighted
searches complete. Projected10218 if all selected additional JRST
sites admitted; existing cold-symbol Policy unchanged. P10SUPER
score0 and one remaining advisory ADDI1/JRST. Need37 more realized
words to <=10240,38 strictly below. Projected suffix result not
an image or qualified saving. New research basis V363/V73, not V359.
Research daimos-tools/research/p10super-p10fold-20261211-v73/;
SQLite dsh-functions-super-fold-v73.sqlite3, integrity ok. Existing
V71/V72 testkit scripts reused without changes. No merge, installation,
production edits or DSH guest run.

<a id="p10super-p10fold-dsh-suffix-target-20261211-v75"></a>

## DSH V73 target-directed suffix selection V75

2026-12-11. V73 exact image 10277 words, BSS933; user requests suffix
folding. Prior V73 inputs verified against recorded hashes. Reuse V58
weighted exact selection without admission or verifier changes.
V73 profile 56/56 PASS in V74 diagnostic system test; not peak-qualified.

Strictly below 10KW requires at least38 additional saved words.
With k=3 the exact optimum sum(length-3) is13. For any feasible plan
of s sites, its actual net saving g=sum(length-1) satisfies g-2s<=13.
Thus s<=12 implies g<=37; at least13 sites are required within the
existing reported candidate space. The k=2 optimum has20 sites and53
net words. Keep its13 highest-saving sites (removing donors cannot
invalidate anchor survival), giving39 net words and projected10238.
This meets the lower bound on sites; not a claim of optimal frequency
or maximum saving at exactly13 sites.

Two donors in that witness have no enclosing exported TEXT symbol.
Filter to the248 of266 directions having a named enclosing symbol,
using the same preceding-definition rule as p10fold enclosing_symbol.
Named-only k=1 gives24 sites/54 net words; k=2 gives18/48; k=3 gives8/28.
A subset of13 sites of the named k=2 plan saves38, projected10239.
All these selections are exact for the respective weighted objectives.
Names are range labels, not necessarily actual function boundaries.
No claim that named donors are cold. Some are regularly used library
and shell routines. No approved DSH cold list located.

The existing -C policy requires an explicit cold-symbol list; current
P10FOLD1 accepts FOLD only and cannot represent a retained JRST.
Do not emit or apply an executable plan until the policy decision and
linker support are resolved. Report-only TSV witnesses (octal offsets,
decimal word counts) and SQLite dsh-functions-super-fold-v75.sqlite3,
integrity ok, under daimos-tools/research/p10super-p10fold-20261211-v75/.
No new image, native run, production changes, or new verifier in V75.

<a id="p10super-p10fold-dsh-suffix-profile-20261211-v77"></a>

## DSH V73 suffix profiling V77

2026-12-11. Reuse V74 read-only image-matched observer and V363
kernel/media/test profiles. Map all63 donor PCs from V73 original
object coordinates and existing FOLD plan; exported TEXT addresses
and instruction LH checked against exact V73 DXR. No guest changes.
V73 image SHA256 5c67d86463185608bda4a416b0c5254e3dac0a4b60875166407c27c4f798b8bb.
Three private PDP-6 96KW runs: profile56/56, depth12/12, swap11/11
PASS. 174444 observed suffix hits,46 of63 sites visited. Zero observed
hits at17 sites is workload-specific evidence, not proof of coldness.
VM peaks12288/13312/13312; observed BRK maxima12288/12398/12340.
No observed BRK/heap/stack invalid markers; observer lifecycle records
not complete (26/25 starts/exits in profile,1/0 each depth/swap).
12KW VM target not met. Counts are existing observer fetch-hook events,
not cycle counts or exhaustive execution coverage.

Exact V58 selection with per-site hit limits (report only): zero-hit
all sites7/20 saved words, projected10257; named zero-hit6/17,10260.
Limit100 hits per site: all16/38 words,150 hits,10239; named14/33,
142 hits,10244. Unrestricted26/59,151317 hits,10218. No cold-list
approval or JRST application; named symbol is not cold proof. No
new verification architecture, production edits or installation.
Research daimos-tools/research/p10super-p10fold-20261211-v77/:
observer, mapping and analysis scripts, probe lists, hit logs, all63
counts, exact selections, SQLite snapshot V77 integrity ok.
