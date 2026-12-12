# DSH native heap and postfix size experiments V299

Private continuation of V298B reserve branch172e54c3, GCC minimal
PDP-6 only. Target <=12288 peak logical VM words, RAM before speed.

## Native heap

Replace the four heap API implementations by a single native71
module dsh_heap_pdp6_v299.s. Keep the existing portable C module
for other profiles and as reference. No representation or algorithm
change: one-word live size header, next link in free payload, address
ordered first-fit upper split, coalescence on release, in-place growth,
metadata publication after successful BRK, no access after shrink.
Keep public full-word unsigned request checks. Shared return paths and
register reuse reduce TEXT235->192, DATA0/BSS unchanged at equal
reserve. Callee-save and call ABI unchanged. The preserved lazy-init
and free-list patterns allow the existing V277/V244 observer to bind
without a new verifier.

V276 independent occupancy model (640 mixed operations and boundary
cases) with original C and native ASM at equal951 reserve passes
SIMH/AAP. Both report230 peak mock BRK words and62 refusals.
AAP whole-fixture steps1849812 (C),1843983 (ASM), not pure allocator
or whole-shell speed. An initial native fixture link placed the
reserve after the mock BRK arena, breaking the model's address-order
assumption and producing a mismatch. Linking native heap before the
model restores the required ordering; both models pass at904 and
matched C/ASM controls pass at951. No guest logic change was needed
for this correction. Testkit56cf63a, daimos-dsh-native-heap-20261210-v299.sh.

| Image | Words | BSS | Initial VM | Reserve |
| --- | ---: | ---: | ---: | ---: |
| V298B reserve |11154|1117|13311|904|
| V299 matched link |11107|1117|13264|904|
| V299 retuned |11107|1164|13311|951|

Raw saving43; fold plan23/53 to25/57, extra4 words; net47 vs V298B,
166 vs V287. Matched independent baseline link byte-identical to
V298B. Normal V299 build uses reserve951, same initial13311/floor13312.
Existing V245 independent distinct/repeated pressure cases both11 PASS;
BRK14173/live861/VM14336/SP13020,879 heap observations per run,
no invalid observer diagnostics. Raw peak46 below V298B and161 below
V287; remaining1885 raw words to12KW. VM page count unchanged.
Fixed stack and admitted resource limits unchanged.

## Postfix helpers, C-only size research

Whole executor exact V298B object6566 TEXT, DATA5/BSS17. Tested
bounded signed child index6563, countdown6565, predecrement6566,
inlined child calculation6571, cached header fields6568, conditional
child shape flag6564, arithmetic child count6567. Size-only; no
native qualification or link gain; no changes integrated. Preserve
all validation and recursive budget checks. Candidate patches and
SQLite tables in daimos-tools/research/p10super-v299/; prior spans
remain V287 attribution. Next prioritize larger reusable packed
traversal/expansion operations and systematic frame/register costs.

## Identity

Private branch experiment/dsh-v299-native-heap-20261210-v1,603ebc8e.
DXR SHA256 9b16f2db74162f99e47137db62e06856c965f02de76de2e5ac07c9cddbc87515.
Evidence HOME/tmp/p10super-dsh-heap-20261210-v299.0vzo46 and
HOME/tmp/dsh-native-heap-v299.jZ6IcK. No production merge/install,
compiler, assembler, kernel or verification scheme change. Full
release/physical/standard/KCC/overlay acceptance not run.
