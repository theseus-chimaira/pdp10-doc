# PDP-6 GCC current source inventory (G2, v230)

## Exact MD rebase

Regenerate genoutput, gencodes and genemit from current v225 sources.
The 568 definitions and 563 generated rows retain their stable IDs and
code map from v196a. All 64 actual initialized cc1 profile states
match; 79 context atoms, zero unresolved profile atoms. Seven MD
definitions changed: movsi expansion and the two MOVSI recognition
guards (v200b crossing-store repair), plus four QI/HI->SF/DF
conversion patterns (v225). The cache variant stays excluded; the
nocache guard is now context-dependent. Bind previous and current
source hashes and repair evidence. No new or removed MD definitions.
Three structural negative controls reject.

## Output and lowering domain

| Entry | Count |
| --- | ---: |
| Static output alternatives | 382 |
| Dynamic output alternatives / roots | 195 / 125 |
| All output alternatives | 577 |
| Generated lowering roots | 104 |
| Excluded definitions / metadata | 87 / 6 |

Reconcile each current alternative and generated body; all 121 ordinary
dynamic output bodies match v196a exactly, 103/104 lowering bodies
match (only movsi changes). This does not imply unchanged transitive
helpers. Four conversion actions explicitly select the v225 Type 166
FADR sequence and exclude the later-CPU FADRI branch. Check actual
TARGET_166 definitions and all profile flag values. The 121 other
dynamic roots and 104 lowering roots are queued for current-context
reconciliation, not a declaration that all prior review work is lost.

Static inventory: 673 instruction-template occurrences, 347 distinct
families, 178 mnemonic spellings, 177 numerical opcodes. Four empty
paths and one split sentinel accounted separately. Preserve the exact
POINT 6 payloads in the four already reviewed ADJBP alternatives and
zero literal in the v225 conversion; literal data not executable code.
Use qualified V8 packed alias table, verify actual JCRY fixed AC
fields and GCC condition predicates. Assemble numeric probes for all
178 spellings, compare every 36-bit word. Six negative controls reject
omitted and duplicate paths, unknown mnemonic, literal and suffix.
Two independent full audits give byte-identical reports and objects.

## Static opcode evidence gap

115 of 177 static opcodes appear in the current bounded 2254-form
ledger. The remaining 62 occur in 94 static alternatives; all 62
have exact historical sample references in the hash-bound v217
source ledger. No new opcode-level measurement gap in this domain.
Examples include FSC, FP memory/both destinations, ROTC, DIVM,
IMULB, Boolean and halfword destinations. The references give per-opcode
sample counts and files; this is deliberately not a per-operand-form
acceptance or an extension of the 2254 observed-form count. Join
actual operand/result/address classes and alias/interference policies
next. Dynamic helper reachability and generic lowering remain open.

## Scope and limits

The first audit failed on the obsolete alias-parser source anchor;
replace it with actual packed table decoding. The second failed on
MD-to-generated-C separator escaping; compare the actual generated
newline/tab escapes. Final runs pass all checks, no compiler or DAS
bug inferred from these harness errors. Current DAS V9 differs in
Makefile and das.c; retain exact V8 sources from v229 and the same
qualified tools. DSH Makefile freeze remains. Native acceptance is
separate. No new guest execution or compiler change. No production
installation or full cross-CPU sweep.
source_complete=false, deployment_ready=false.

## Reproduction

Work: HOME/tmp/gcc-source-v230.MgVy4AH5; private prefix:
HOME/tmp/gcc-floating-join-v225.zEfwlFQc/prefix-v225. Current build:
prefix parent/build-v225/gcc; v196a build:
HOME/tmp/gcc-task-g5-volatile-pair-v196.RCR84OqQ/build-v196a/gcc.
Host snapshot: HOME/tmp/gcc-provenance-v229.3gdTz2aU/das-v8-preview-v229.
MD inventory: tools/inventory-gcc-pdp6-md-v122.py, md-v230.json and
profiles-v230. Registered audit: tools/audit-gcc-pdp6-source-inventory-v230.py
with --md, --prefix, --build-gcc, --old-build-gcc, --host-snapshot,
--work, --output. Successful final-v230 and repeat-v230 runs.
Final manifest: PDP6-GCC-SOURCE-INVENTORY-FINAL-20261206-V230.json.
SHA256: f2c04e01ffe3abfa7782fcce1651396c671bcbbf7e2d78460692a57de33a2de9.
