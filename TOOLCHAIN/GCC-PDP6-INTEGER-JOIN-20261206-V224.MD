# PDP-6 GCC remaining integer form joins (G5, v224)

## Exact current inventory

From the v221 ledger of 2253 forms, 112 had no applicable joined
policy. The 92 integer entries are now covered by existing model
and independent result/PC harnesses in their stated finite scope.
No change to the compiler, AAP model or assembler. Verify all v217
historical source and sample hashes and the v223->v217 lineage.

| Family | Forms | Decoded shapes | New intervals |
| --- | ---: | ---: | ---: |
| Indexed word | 33 | 32 | 1130 |
| Direct word | 5 | 5 | 750 |
| Control | 52 | 51 | 7404 |
| Byte | 2 | 2 | 5040 |
| Total | 92 | 90 | 14324 |

Use v209, v216, v210 and v212a harnesses without modification.
The direct MOVE/AND core cases use five selected addresses and
three pairings of ten boundary/data words. Indexed word cases use
full-width index patterns and physical aliases. Control cases use
existing compare/skip/mask/jump oracles and extend the three indexed
indirect JRST shapes across eight full-width index patterns, two
core targets and both fast/core nonaliasing pointer classes.
3262 control transfers and 4142 nontransfers. Byte LDB/DPB cases
use widths 1..36, selected positions and prior bounded inner paths.
Revalidate the historical 266400 byte samples and 400 components.
The unlinked DPB AC4 RH18 relocation in four hook instances has
only a conditional policy after resolution to a disjoint AC or
core pointer. No resolved address or absolute pre-link price
claimed. All 13 negative controls reject. Two independent complete
runs give byte-identical reports, vectors and samples. Per-form
sample selectors distinguish exact original relocation labels and
share intervals only for identical decoded shapes.

## Scope and source freeze

Executive mode, core code, one 16K core bank, fast ACs, no interrupts.
Finite operand/address/path fixture; no exact static hook or general
whole-program timing guarantee. See the per-family scopes and
out-of-fixture policy in PDP6-GCC-FORM-REBIND-20261206-V224.json. The first run rejected
concurrent DAS source drift before any probes. Retain the exact
qualified v223/V5 source snapshots of das.c and Makefile, the same
v221 host binaries, and the frozen DSH Makefile from its published
commit. Record current V6 hashes separately; do not infer V6 host
acceptance or change parallel native work. No new standard guest
executions. Old model files and all historical evidence unchanged.

Current inventory: 2141 retained, 92 new bounded joins, 20 pending
floating. 2233/2253 have bounded policies (including one conditional
unlinked DPB). This is not G2/G5 or source completeness. Complete
floating joins, unobserved supported producers and remaining context
policies, residual size review, G6/G7. No production installation.
source_complete=false, deployment_ready=false.

## Reproduction

Work: HOME/tmp/gcc-integer-join-v224.tH2HUMs7; prefix:
HOME/tmp/gcc-runtime-v221.7VFGSCf8/prefix-v221. Registered manual
script audit-gcc-pdp6-integer-join-v224.py. Run with --prefix, --work
and --output in separate versioned directories. Original run-r2-v224,
repeat-v224. Qualified source snapshots in the v223 work directory.
Manifest: PDP6-GCC-INTEGER-JOIN-FINAL-20261206-V224.json.
SHA256: 7ac593233d2c3e086bb4a3c5dda1a6d8470865517a3a2620a86ca966876b1df7.
