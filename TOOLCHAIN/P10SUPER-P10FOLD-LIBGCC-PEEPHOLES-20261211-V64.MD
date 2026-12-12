# Libgcc source-bound peepholes V64

2026-12-11. Research only; production integration deferred. V62/V63
archive/input hashes reused. No new verifier or changed Policy.

## Source binding and sizes (decimal words)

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

## Paired links and tests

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
