# PDP-6 GCC natural linked form and bounded word price rebind v291-v292

The unchanged private v287 compiler is the candidate. v291 reconciles
the natural-image portion of the v261 historical form ledger after the
v288 object/execution rebind. All 844 unchanged image identities are
retained. For 80 changed cells reconstruct both old and new linked
images using the exact historical assembler trace binary and independently
decoded objects, relocations, archive selection, map and entry. Verify
the retained old per-cell form digest and image identity. Bind all 263
archive member provenance records to the 20 retained archives.

All 924 cells pass. 62 normalized form population deltas; the net change
is -12640 instruction instances. No form disappears. Six forms are new
to the historical aggregate: 2254 -> projected 2260. The runtime, FP
and unlinked hook populations are retained provisionally for this delta;
a current FP/hook rebind remains necessary before a complete ledger
claim. Seven distinct actual linked words account for 284 occurrences.
Every occurrence is bound to the root object offset, linked PC, trace
and image. All numbers below use octal machine instruction fields.

| Opcode, AC, index | Occurrences | Exact words |
| --- | ---: | --- |
| ILDB 0,(17) | 216 | 134017000000 |
| MOVE 0,Y(16) | 20 | 200016000001, 200016777776 |
| JUMPGE 2,Y | 4 | 325100005173 |
| TLNE 0,7600 | 20 | 603000007600 |
| TLNN 0,100 | 20 | 607000000100 |
| TLNN 7,100 | 4 | 607340000100 |

v292 supplies bounded independent result and AAP interval comparisons
for the five ordinary word/control forms at their exact Y fields.
MOVE: 480 samples spanning all fast E addresses, representative core
addresses, dirty upper index halves and aliasing operand values.
Control: 178 samples, both outcomes for each of the four forms,
signed endpoints and asymmetric masks. The 658 intervals agree exactly
with the existing independent EA/word/control models. Repeated samples
are byte-identical; six missing/duplicate/one-tick negative controls
are rejected. Existing model/oracle source identities checked.
This is isolated Type 166 modeled timing, not physical hardware timing,
a whole-program timing result or an arbitrary operand/history proof.

ILDB with AC0 and index 17 remains pending (216 occurrences): validate
pointer increment, rollover, ordered pointer/data requests and aliases
in the actual bounded contexts. Existing nonincrementing byte price
qualification is not sufficient. No new guest runs or compiler changes.
Historical static and dynamic witness rebind, current runtime/FP/hook
dependencies, remaining ordered requests and cost contexts, original
G2/G5 work and G6/G7 remain open.

Three manual audits registered. Existing 36 script ownership issues
remain. No production installation or commit; v261 last integrated.

Private work HOME/tmp/gcc-pdp6-natural-form-v291.75lOmcDb.
Manifests:
PDP6-GCC-NATURAL-FORM-REBIND-20261207-V291.json
SHA256 bb97cd088a9eafff3869e6f63055663fffd8ecd4f18c32bf9258d8d4fd0c19fb.
PDP6-GCC-NATURAL-FORM-WORD-PRICE-20261207-V292.json
SHA256 bf4eb438864cc61f3dda4c1c569d6b1292d4ead01b92cffef1e869115116b596.
source_complete=false, deployment_ready=false.
