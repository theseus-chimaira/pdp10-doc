# GCC PDP-6 static instruction emission (Task G2.1, v123)

2026-12-04. G2.1 complete for the V122 qualified bare local small
canonical D-format profiles. The dynamic-output review is partially
complete; G2 as a whole remains open. This inventory establishes
template families and spelling encodings, not all legal RTL operand
combinations or actual executed instruction forms.

## Inventory result

| Source output or lowering | Count |
| --- | ---: |
| Static instruction-output paths | 394 |
| Dynamic output roots | 119 |
| Dynamic alternative paths | 190 |
| Generated lowering roots | 106 |
| Reviewed dynamic roots | 52 |
| Reviewed dynamic alternative paths | 66 |
| Reviewed dynamic branch sequences | 117 |
| Unresolved dynamic roots | 67 |
| Unresolved dynamic alternative paths | 124 |

All 584 candidate V122 output alternative IDs reconcile without
omission or duplication. Static output contains 640 instruction
template occurrences, one split sentinel and four empty/comment-only
paths. The parser distinguishes logical instruction separators from
comment and indentation modifiers. Literal pools are classified
separately: 23 operand-value occurrences and one POINT byte-pointer
data occurrence, no executable literal sequence in the static corpus.
Unknown or nested literal syntax is rejected rather than guessed.

Comparison suffixes are expanded using the six valid conditions
accepted by pdp10_comparison_operator and emitted by condition_string.
DAS lookup_fixed_ac_alias encodes JCRY0 as opcode 255, AC 04 (octal).
The ordinary mnemonic table alone misses this alias. Fourteen SF
spellings carry the DAS historical strict-base flag; that flag must
not be mistaken for an authoritative Type 166 ISA exclusion.

The 394 static and 66 reviewed dynamic paths yield 407 template
families (mnemonic plus operand template), 187 distinct spellings and
186 distinct numeric opcode fields. An actual staged DAS DOBJ probe
assembles every spelling and checks all 36 bits against the expected
word at a direct numeric address. This is an encoding test only; the
representative operands are not semantic legality assertions for
each instruction, and G3 still must review transformation behavior.

## Bounded dynamic review and remaining work

The 52 reviewed output roots include local address moves, nine call
forms, fixed return, eight subreg word transfers, DF pair overlap,
four BLT setup alternatives, signed division, unsigned comparisons,
register masks, integer extension/truncation, nested constant addition,
stack adjustment, combined shifts and four old-style peepholes.
Retain conditions, operand mutations and source-bound C helper bodies;
some contextual or Cartesian branch combinations still require G5
feasibility and semantic checks. The remaining 67 dynamic roots are
explicitly unresolved, not implicitly covered by a mnemonic match.

Actual genemit regenerates the retained v119 insn-emit.c byte-for-byte.
The generated bodies of all 106 candidate lowering roots (82 expanders,
23 peephole2 and one split) are captured with call expressions. The
backend C/H output and stream-writer call inventories contain 147
direct output calls (including asm_fprintf) and 254 stream/label/data
writer calls. They include inactive and noninstruction paths and are
review queues, not counts of reachable emitters. Subsequent G2 work
must resolve shared emitters, lowering, indirect output, action guards
and executable data before declaring source completeness.

## Reproducible evidence

Tool: pdp10-testkit/tools/inventory-gcc-pdp6-emission-v123.py.
Manifest: pdp10-testkit/manifests/PDP6-GCC-EMISSION-20261204-V123.json.
The manifest binds V122, eight additional source identities, the
actual staged cc1, genemit, emitted table and DAS binary hashes.
Two independent complete generations are byte-identical. Six negative
controls reject missing static and dynamic paths, duplicate path,
unknown mnemonic, unknown literal payload and unknown suffix operand.
Ownership audit: 762 scripts, zero issues.
Manifest SHA256:
5f03ce24ad29ccb0a4501e75a9a7ab62f44f3d3395927c075722df1180126cf1.
Retained probe and replay: HOME/tmp/gcc-task-g2-v123.rGWcBHQT.
No compiler, assembler or runtime implementation changes, no guest
sweep and no production installation. source_complete=false and
deployment_ready=false remain mandatory.
