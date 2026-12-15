# P10FOLD LIBGCC

Historical research and qualification from 2026-12-11. Measurements, source identities, and reported qualification scope are preserved; they are not current production claims.

<a id="p10super-p10fold-libgcc-20261211-v61"></a>

## PDP-6 Libgcc archive folding V61

2026-12-11. Research only; production integration deferred. V60
DARC/DLINK/OBJDUMP folded images and maps reproduced byte-identically
without any libgcc archive; no new saving in those three programs.
All V60 recorded input/tool hashes checked. Installed PDP-6 native71
libgcc.a is a DARC archive: 56 members,65 index records,1808 TEXT
words. Extract the exact member payloads by archive framing, preserving
on-disk order and bytes. Reuse V295 DOBJ reader; member definitions
match index, total archive length and member offsets checked. Not a
new archive admission verifier or changed Policy.

V49 P10FOLD and V37 exact selection min1/min2 both find seven folds,
32 words. Potential only when donor and anchor coexist; not an archive
size reduction and not a per-program guarantee. Five words are internal
to the div/mod member; largest cross-member fold18 words shares a suffix
of __divdf3 and __muldf3. P10SUPER global score0, one advisory one-word
peephole, four branch-report directions; not transformed.

### Native paired link fixture

New testkit C fixture compiles with current GCC -std=gnu99 -Os
-fno-builtin -march=pdp6 -mcpu=pdp6. Calls actual __muldf3, __divdf3,
__cmpdf2. Select four PDP-6 archive members (__main, __muldf3,
__cmpdf2, __divdf3) in original extraction order. Explicit member
link reproduces regular PDP-6 archive DXR and map byte-identically.
Link with --integer-abi=71 -b 1000 and regenerated member-only
min1 fold plan. Three DXRCHECK PASS. Decimal image366->348, BSS519
unchanged; no extra JRST. Testkit script substitutes these exact four
members for p10run's default archive inputs (which otherwise select
base libgcc); reference/folded images reproduced byte-identically on
both PDP-6 and KA10, four PASS. Positive, negative, zero arithmetic
cases. No claim of exhaustive floating-point correctness, timing,
production archive-aware plan format or full application qualification.
Archive stored unchanged; no forced extraction into real tools.

Research daimos-tools/research/p10super-p10fold-20261211-v61/:
member manifest, exact and greedy plans/groups, super/branch reports,
link and input hashes, native log, versioned SQLite
 dsh-functions-super-fold-v61.sqlite3 (integrity ok).
Testkit tests/experiments/daimos-p10fold-libgcc-20261211-v61.c/.sh.
No production changes, installation, merge or DSH guest work.

<a id="p10super-p10fold-multilib-20261211-v62"></a>

## Complete Libgcc multilib folding census V62

2026-12-11. Research only; production integration deferred. Enumerate
all four installed GCC multilibs, separate architecture and integer ABI.
Reuse V61 byte-preserving DARC member extraction, V295 reader, V49
P10SUPER/P10FOLD and V37 exact selector. No change in admission Policy.

| Multilib | Members | TEXT | DATA | BSS | Zero-cost fold words | Sites |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Base native71 |56|2322|170|4|29|7|
| PDP-6 native71 |56|1808|170|4|32|7|
| Base raw72 |54|2147|170|4|29|6|
| PDP-6 raw72 |54|1639|170|4|32|6|

All decimal words. 220 member instances,7916 TEXT. ABI tags native71
0/71, raw72 0/72; no mixed tagged ABI links. Eight exact min1/min2
searches complete and match greedy scores. P10SUPER global score0 in
all four archives. Four branch directions per archive, one advisory
peephole word per PDP-6 archive; none transformed. Savings conditional
on coexistence of selected donor and anchor, not archive-size savings.

### Paired arithmetic fixture

Reuse V61 C test (positive, negative, zero double mul/div). Compile
separately with target arch and ABI flags. For each variant four
explicit members in original extraction order reproduce archive-linked
DXR/map byte-identically. Regenerate min1 member-only plan. Base
native71/raw72: common 15-word prefix, image662->647. PDP-6
native71/raw72: common18-word suffix, image366->348. BSS519 each.
No extra JRSTs. Twelve DXRCHECK PASS; initial command-line ordering
error corrected (fold option before inputs). All16 native standalone
reference/folded runs on PDP-6 and KA10 PASS and each DXR exactly
matches paired fixture image. Raw72 fixture has no long-long arithmetic;
this validates selected double helpers, not the complete raw72 ABI.
Remaining14 words per archive not natively qualified. No new archive
resolution machinery, no installed libgcc modification, no timing
or full application qualification. V61 PDP-6 gain reproduced, not new.

Evidence daimos-tools/research/p10super-p10fold-20261211-v62/:
reusable extractor, four manifests and hashes, plans, exact groups,
reports, matrix, links, input hashes, native log, SQLite versioned
snapshot dsh-functions-super-fold-v62.sqlite3 (integrity ok).
Testkit tests/experiments/daimos-p10fold-multilib-20261211-v62.sh
reuses V61 C fixture and checks exact image identity.
No production changes, installation, merge or DSH guest work.

<a id="p10super-p10fold-libgcc-conversions-20261211-v63"></a>

## Libgcc full zero-cost folding witness V63

2026-12-11. Research only; production integration deferred. V62
archive manifests and input hashes reused, no new archive modification.
Extend V61 double arithmetic witness with native71/raw72 signed and
unsigned wide division/remainder and float/double integer conversions.
Volatile operands keep actual helper calls; tests include positive and
negative fractional values, a 40-bit integer magnitude, zero double
arithmetic, positive and negative double arithmetic. No exhaustive
arithmetic or raw72 ABI qualification.

### Paired DXR results (decimal words)

| Multilib | Selected members | DAS -F -C reference | Folded | Runner reference | Folded | BSS |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Base native71 |12|1216|1187|1218|1189|530|
| PDP-6 native71 |12|920|888|922|890|530|
| Base raw72 |10|1089|1060|1091|1062|530|
| PDP-6 raw72 |10|793|761|795|763|530|

Original archive extraction order reconstructed from symbol map and
V62 member definitions. Explicit reference reproduces archive image
and map byte-identically for all four multilibs and both assembler
configurations. Regenerate min1 V49 fold plans for selected members.
All V62 aggregate null-cost potential (29/32 words) realized in this
fixture; do not infer savings for every application or that every
instruction path was executed. No new retained JRSTs or BSS growth.

Initial p10run test passed arithmetic but failed exact image comparison:
runner uses as -c without DAS -F -C. Fixture root TEXT differs by two
words, runtime objects and fold plan unchanged. Preserve both measured
configurations, compare runner tests against matching assembler reference;
no compiler or assembler workaround and no production flag change.
All24 paired DXRCHECK PASS. All16 explicit/folded reference tests
on PDP-6/KA10 PASS and images byte-identical to runner reference.
Additional14 words per multilib demonstrated relative to V62 double-only
fixture's folding gain, not directly comparable absolute image sizes.
No timing/peak RAM or full application qualification. No new verifier
or Policy. Archive-aware production folding remains deferred.

Evidence daimos-tools/research/p10super-p10fold-20261211-v63/:
selected member lists, plans, reports, 24 image measurements, input
hashes, initial and final test logs, SQLite snapshot
 dsh-functions-super-fold-v63.sqlite3 (integrity ok).
Testkit tests/experiments/daimos-p10fold-libgcc-convert-20261211-v63.c
and daimos-p10fold-multilib-20261211-v63.sh (reuses V61 double test).
No production changes, installation, merge or DSH guest work.

<a id="p10super-p10fold-libgcc-peepholes-20261211-v64"></a>

## Libgcc source-bound peepholes V64

2026-12-11. Research only; production integration deferred. V62/V63
archive/input hashes reused. No new verifier or changed Policy.

### Source binding and sizes (decimal words)

Preprocess current compiler libgcc1.s with PDP10_DOBJ, UNDERSCORE=__,
L_166_adddf3/L_floatsisf/L_floatunssisf and selected ABI define, assemble
DAS -F -C. Original objects reproduce installed members byte-identically.
Both SF helpers also identical between Base and PDP-6 within each ABI.

| Helper | Reference TEXT | Candidate TEXT | Gain |
| --- | ---: | ---: | ---: |
| Type 166 adddf3/subdf3 |132|131|1|
| floatsisf |63|61|2|
| floatunssisf |52|50|2|

Type 166 source replaces ADDI 7,1 / JRST round with AOJA 7,round.
AC7 is the normalized exponent counter; not a general flag/overflow
admission claim. Exact advisory located by PEEP-ADDI1-JRST report at
octal075 in add/sub member (not preceding CFG report's member).
SF helpers invert initial JUMPN to JUMPE targeting an existing POPJ
before stack saving and merge AOJ 7, / JRST exponent into AOJA.
Preserve AC5 and the existing signed minimum/rounding paths. No extra
storage or instructions on the modified paths. Five words per PDP-6
ABI; four SF object words applicable to Base, whose distinct full
library links are not tested here. Not additive to every V63 program.

The third distinct branch site, wide integer to double rounding, is
already shortened by DAS -F -C: native71 79->78, raw72 75->74.
Initial source reproduction with -F -C differed from archive; as -c
reproduces both exactly. This is assembler-option behavior, not source
drift or a new V64 source transformation. No new native qualification
of this separate assembler option experiment. Do not double-count.

### Paired links and tests

| Fixture | Reference image | Candidate image | BSS |
| --- | ---: | ---: | ---: |
| Type 166 add/sub, both ABIs |361|360|519|
| Signed/unsigned SF, both ABIs |204|200|516|

Explicit selected members reproduce archive image and map byte-identical.
All12 DXRCHECK PASS. Reference/candidate in each ABI on PDP-6 and KA10
for both fixtures:16/16 PASS, exact linked images compared. Add/sub
positive/negative carry, cancellation, zero, alignment and large
exponents; SF zero, negative, signed min/max, unsigned max, and tie
rounding. Not exhaustive flag or arithmetic boundary qualification.
No automatic P10SUPER rewrite, archive modification, production change,
install, merge or DSH guest work. No timing claims.

Research daimos-tools/research/p10super-p10fold-20261211-v64/:
source patches, reference/candidate hashes, selected member lists,
link sizes, native logs, SQLite dsh-functions-super-fold-v64.sqlite3.
Testkit tests/experiments/daimos-p10super-libgcc-adddf-20261211-v64.c/.sh
and daimos-p10super-libgcc-floatsisf-20261211-v64.c/.sh.

<a id="p10super-p10fold-libgcc-counters-20261211-v65"></a>

## Libgcc branch and conversion compaction V65

2026-12-11. Research only; production integration deferred. V64 input
hashes verified. Preprocess current libgcc1.s and selected raw72 include
for each helper. Both as -c and DAS -F -C reproduce all13 inspected
installed member instances byte-identically. Initial command-line
option spelling error corrected before measurements. No compiler or
assembler code change. V65 references installed members, not V64
candidate sources (the optimized helpers are disjoint).

### Paired TEXT measurements (decimal words)

| Helper | Native71 reference | Native71 candidate | Raw72 reference | Raw72 candidate |
| --- | ---: | ---: | ---: | ---: |
| cmpdf2 |15|14|15|14|
| fixunssfdi |24|22|unchanged|unchanged|
| fixunssfsi |14|13|14|13|
| floatdisf/floatundisf |58|57|53|52|
| floatsidf |52|48|52|48|
| floatunsidf |41|40|41|40|

Native71 fixunssfdi merges equal/negative branches and clears both
result registers with SETZB. Unsigned SF->SI routes nonpositive values
to the existing zero return. Wide->SF inverts the final ties-to-even
bit test so rounding falls through without another JRST. SI->DF clears
AC2 before zero check and shares existing POPJ; the incoming AC2 is
not an input to these helpers. Signed SI->DF additionally removes
redundant clearing of the continuation sign before setting it, and
uses a conditional high-word increment. cmpdf2 compares high and low
words in order, preserving three-way results. fixsfsi inspected but
not transformed. No additional storage. Some changed return/compare
paths may execute different instruction counts; no speed claim.
No general flag/overflow equivalence claim or new Policy/verifier.

### Links and native regression

| Multilib | Reference image | Candidate image | BSS | Gain |
| --- | ---: | ---: | ---: | ---: |
| PDP-6 native71 |493|483|524|10|
| PDP-6 raw72 |493|485|524|8|

Regenerate explicit member lists in original archive extraction order.
Reference image and map reproduce archive link byte-identically.
All6 DXRCHECK PASS. Reference/candidate in each ABI on PDP-6 and KA10:
8/8 PASS, each exact DXR compared. Direct helper calls and volatile
operands exercise unsigned SF truncation, zero, signed SI minimum and
maximum, negative D-format continuation carry/no-carry, wide SF tie
rounding, high/low signed double ordering and equality. Raw72
fixunssfdi is the original shared member, not a V65 change. Tests
are focused regressions, not exhaustive arithmetic or flag proof.
No P10FOLD plan applied to these test images. Combined V64/V65/V63
savings not measured in one image and not a per-program guarantee.
No timing, Base links, automatic P10SUPER rewrite, archive modification,
installation, merge or DSH guest work.

Research daimos-tools/research/p10super-p10fold-20261211-v65/:
13 binding records, preparation script, source patches, 22 object
measurements, six image measurements, lists, hashes, native log,
SQLite dsh-functions-super-fold-v65.sqlite3 (integrity ok).
Testkit tests/experiments/daimos-p10super-libgcc-counters-20261211-v65.c/.sh.

<a id="p10super-p10fold-libgcc-combined-20261211-v66"></a>

## Combined Libgcc compaction and fold-aware comparison V66

2026-12-11. Research only; production integration deferred. Combine
V63 conversion/arithmetic fixture, V64 Type166 and SF fixtures, and
V65 conversion fixture as separate translation units with renamed
entry points. V63 nested include requires renaming its outer main
in a temporary source copy. New test main calls all four tests with
separate failure-code ranges. Compile same source/flags per ABI;
reference and candidate use identical fixture roots and archive
extraction order. V65 recorded inputs unchanged. Reuse V64/V65 exact
replacement members; nine native71/eight raw72 changes. Reference
explicit-member image and map reproduce ordinary archive link exactly.

### Paired DXR results (decimal 36-bit words)

| Variant | Native71 | Raw72 |
| --- | ---: | ---: |
| Reference plain |1904|1773|
| Reference fold |1872|1741|
| V64/V65 plain |1889|1760|
| V64/V65 fold |1859|1730|
| Fold-aware plain |1889|1760|
| Fold-aware fold |1857|1728|

BSS553 for all variants; no added JRST. All20 DXRCHECK PASS
(archive + three variants with plain/greedy/exact links, per ABI).
Six exact selections complete, scores match greedy. P10SUPER
reordering/peephole score zero for all six member sets.

V65 cmpdf2 changed terminal equal-result SETZ/POPJ into a greater
return tail, losing a two-word zero-cost fold. New fold-aware source
keeps the original low-word comparison and result-tail layout;
replace the five-word high comparison with CAMLE/JRST greater,
CAMGE/JRST less. Equal high words fall through to low comparison.
Object remains14 TEXT words, one fewer than installed reference.
Restores full32-word folding potential (previous combined30) with
no new admission rule, plan format or verifier. This is a concrete
case where equal-size local alternatives differ in final link size.
Final paired gain47 native71/45 raw72, exactly the sum of separately
measured changes and restored folding, only for this fixture.
No claim that execution costs of all comparison paths are unchanged.

Native24/24 PASS, reference/V64-V65/fold-aware, plain/folded on
PDP-6 and KA10 for both ABIs; each tested DXR compared byte-exactly
to paired link. Exact-selector images checked structurally, not
separate simulator executions. All previous focused arithmetic
witnesses run; not exhaustive arithmetic/flag or timing qualification.
Base multilib combination not tested. No production changes, archive
installation, automatic P10SUPER transformation, Policy changes,
merge or DSH guest work.

Research daimos-tools/research/p10super-p10fold-20261211-v66/:
fold-aware source patches, member lists, plans, exact groups, super
reports, image/selection/input hashes, native logs, SQLite
 dsh-functions-super-fold-v66.sqlite3 (integrity ok).
Testkit tests/experiments/daimos-p10super-libgcc-combined-20261211-v66.c
and .sh, existing V63/V64/V65 fixtures reused.
