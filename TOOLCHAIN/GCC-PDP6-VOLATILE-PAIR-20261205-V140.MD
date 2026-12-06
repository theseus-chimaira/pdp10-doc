# GCC PDP-6 split pair memory correctness (G2.3, v140)

2026-12-05. Private v139/v140 compiler comparison. Bounded closure of
split DI/DF memory metadata, volatility, address units and pair ordering.

## Findings and repairs

Ordinary C discarded volatile DI/DF expressions, including direct
record members, lost required physical memory reads. The split helper
pdp10_expand_dmove constructed fresh SI MEMs without copying original
attributes. A volatile pointer in a stack slot was evaluated twice
at O0: the first access used an indirect EA, the second loaded the
pointer again to compute the second word address. At O2 both volatile
pointee reads could be deleted, leaving only the pointer read. These
failures are observed in actual compiler RTL and assembly. Plain RAM
values alone cannot witness an omitted volatile read; the regression
checks the access sequence directly rather than pretending that guest
value checks establish volatility.

- Reject a memory-held DI/DF address in the pre-KI10 legitimate-address
  predicate, preserving the existing ordinary word/byte and later-CPU
  address domains. Normal address legalization evaluates the pointer
  once. Direct expander callers also stabilize indirect addresses before
  splitting. Actual v139 GDB trace identifies pre-reload C producers;
  the late address predicate excludes indirect pair operands.
- Split with adjust_address_nv and adjust_automodify_address_nv, retaining
  volatility, alias sets, MEM_EXPR, MEM_KEEP_ALIAS_SET_P and alignment.
  Physical addresses advance by one 36-bit word; field-relative metadata
  advances by UNITS_PER_WORD (four C units). Both resulting sizes are
  four C units. Correct the low-word alignment and retain the existing
  register/address-overlap ordering helper.
- A split MEM/MEM SET must acquire the full source before modifying the
  destination. Load into a pair first, then store the pair. The reload
  patterns already require a register pair on one side. The observed
  optimized volatile copies still use four instructions, in read/read/
  write/write order, with no explicit memory scratch.
- The generic store_field path separately confused physical word and
  C-unit offsets. expand_assignment biases the field-relative MEM_OFFSET
  by -bitpos/BITS_PER_UNIT, but store_field added only the physical word
  offset. A field at word displacement 1 had metadata -3, not 0. Fix the
  direct field-store producer to advance each in its own units, validating
  the resulting address. Source and destination split members now have
  the expected 0 and 4 offsets and adjacent physical addresses. Other
  historical generic MEM offset producers and alias-domain reasoning
  remain subject to the G5 audit; no global alias rewrite is claimed.

## Qualification

Eight old compiler cells (both ABIs, base/native166, O0/O2) reproduce
omitted reads, duplicate pointer evaluation or dropped field metadata.
These are negative code-generation/RTL controls, not guest failures.
Sixteen new fixture compiler cells (O0/O1/O2/Os) verify twelve
functions, including discarded/repeated volatile reads, direct field
reads, full and partial result use, one pointer evaluation, stores,
copy/self-copy, physical word stride, alias/size metadata and neighboring
object sentinels. Both models pass all 32 guest checks. Seven existing
adjacent regression fixtures add 52 compiler cells and 104 guest checks;
28 have identical assembly. Total main replay 76/76 compiler cells
including negative controls, 136/136 repaired guest checks.

A separate ten-fixture field-offset replay covers both ABIs, both
architectures, O0/O2: 80/80 cells, 160/160 guest checks, 72 unchanged
assembly cells. Its initial 72/80 run failed in the old compiler's
string.h syntax with the initial harness header selection; accepted
replay adds the testkit support/include directory, not a GCC change. The final script, fixture
and compiler identities match its manifest. Both static ownership audits
pass (798 scripts, zero issues; 2706 matrix sources, 652 special suites,
64 companions, zero orphans). No later-CPU execution claimed.

## Resident storage

DAS DOBJ header counts (text + data + BSS, excluding linking overhead)
for 60 matched before/after compiler configurations: 41 identical in
size, eight save one word, eleven grow. DF reload-overlap saves one word
in each of its eight cells. Aggregate-copy grows by five words in two
cells and eight words in one, unchanged in five. The new volatile-pair
fixture grows by 10/13 words at O2 (native71/raw72) and 41/42 at O0:
these comparisons include the old invalid omitted-access code. No
workload-wide RAM or speed claim, nor measured hardware timing. The
20 shipped target archives are byte-identical.

## Source reconciliation

The v140a ledger supersedes the earlier v140 rebase after a concurrent
ledger-generation path collision. The original manifest is retained,
but its original generating script was overwritten and is not claimed
reproducible at the old hash. The current versioned rebase binds both
accepted replay manifests and verifies the 60 retained size comparisons
against both DOBJ artifact sets. The compiler and its tests are unchanged.
It also regenerates genpeep, bringing the unchanged-table count to six;
checks all 15 v137 generic source hashes (only expr.c changed); and
rejects missing MD definitions, changed profiles and unexpected MD
source hash changes. Two independent v140a runs are byte-identical.

Only pdp10_legitimate_address_p, pdp10_expand_dmove and the direct
store_field block changed. All 567 MD definitions, 562 generated rows
and 64 profile states unchanged. Actual genoutput, gencodes, genemit,
genrecog and genopinit outputs match both builds byte-for-byte. Existing
576 output paths and 104 lowering roots remain mapped; prior execution
evidence is historical except where replayed. Three negative source
controls reject; two independent rebase outputs identical.

Tools in pdp10-testkit/tools: test-gcc-pdp6-volatile-pair-v140.py,
rebase-gcc-pdp6-volatile-pair-v140a.py,
test-gcc-pdp6-field-offset-v140.py.
Regression: tests/semantic/regression/gcc-pdp6-volatile-pair-v140.c.
Manifests in pdp10-testkit/manifests:

* PDP6-GCC-MD-INVENTORY-20261205-V140.json
* PDP6-GCC-VOLATILE-PAIR-REPLAY-20261205-V140.json
* PDP6-GCC-VOLATILE-PAIR-REBASE-20261205-V140A.json (current)
* PDP6-GCC-VOLATILE-PAIR-REBASE-20261205-V140.json (historical)
* PDP6-GCC-FIELD-OFFSET-REPLAY-20261205-V140.json

MD SHA256: 0360d4033ab3a12482ed6f74628e1203ed4cb28107a84c5e2ea663dcf34d98b5.
Replay SHA256: 49c157922b00059ddc19967127acb576e0f56449feeaf4e34570a17a757a19a1.
Current v140a rebase SHA256: 158239bc99d14835bd21d1768b5816bf0a0095c5b26297847ae7c4ff444b3317.
Historical v140 rebase SHA256: 4d85035bfc4b9094bbc3b052561ae3e198757c116cd28d65ac51d60f8d40b231.
Field replay SHA256: d07a0c6e5ff42b63d00712001deb62580d8548af3a0296a1d43d194263197534.
cc1 SHA256: 631aa1f1881bdbd6f8800ae7c185b6c96a321b09c5477edc6752a6dd1527669d.
Evidence: HOME/tmp/gcc-task-pair-v140.n0FWBS69.

G2.3 remains open for constant ADJBP count narrowing and typed pointer
wrap. G3-G7 remain open. No production installation, commit, DAIMOS
implementation change, or new target opcode. source_complete=false,
deployment_ready=false.
