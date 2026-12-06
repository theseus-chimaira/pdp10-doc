# GCC PDP-6 shared byte, halfword and bitfield emission (G2.2, v124)

2026-12-04. Completed a bounded subset of dynamic-output review on the
unchanged V122/V123 compiler baseline. G2.2 and G2.3 remain open.

## Source review

34 additional MD roots / 38 output alternatives map to 16 shared C
helper families. The supplement retains 87 parameterized branch
descriptions, exact source bodies, 132 output/helper/format sink
expressions mapped to branch IDs, and 21 additional printer/label calls.
The ordered family expressions preserve optional operations, nested
helper calls and bounded repetitions. They are conservative source
families, not assertions that every operand combination is reachable.

The common output_bitfield_move distinguishes nested memory pointers,
aligned halfword transfers, shift shortcuts and ordinary byte operations.
Halfword mnemonics are synthesized from the two half selections,
extension and store flags. Local POINT literals are byte-pointer data,
not instructions. Non-XKL2 extension aborts and excluded POST_INC/XKL2
branches remain explicit. The legitimate-address predicate and target
postincrement macro establish the relevant local profile restriction.

The QI load/store helpers recover position and word displacement from
MEM_EXPR, MEM_OFFSET and register history. Retain the distinct preinc
store fixup counts (2, 4, 5), unsigned load correction (0..3 envelope),
ordinary store correction (0..3), and native ILDB/IDPB cases. The signed
QI MD sequence invokes the signed helper only on its proven packed
PRE_INC branch; other branches use shift extraction or LDB/ILDB followed
by TRNE/ORCMI. Signed and unsigned extraction sequence families retain
whole-word, halfword, shift and mask paths, including precision hints
and redundant-extension suppression.

The local HI logical-pointer helper handles exact-width S=1 bit streams
and ordinary native pointers separately. Preserve scratch and pointer
saves, selector dispatch, the 16-bit load/store sequence (15 IBPs),
optional signed extension, cleanup and native fallback. The output
sequence is much larger than an ordinary LDB/DPB. Packed static scalar
fragments can straddle word boundaries, requiring two extracts and a
shift/merge. Insertions retain whole-word transfers, history-derived
POINT operations and halfword-preserving HRL/HRR paths.

## Encoding verification

Actual staged host DAS encodes all 36 mnemonic spellings in this subset.
Five are new relative to V123: CAIE, HLLE, HRLE, IDPB, ILDB. Some
computed halfword spellings form an overapproximation of the legal
operand domain. The combined spelling envelope is 192 distinct names
and 191 numeric opcode fields.

An independent finite local POINT domain test assembles every valid
in-word size/position pair (size 1..36, position 0..36-size), with both
direct and indexed numeric addresses. All 666 pairs / 1332 cases pass.
Check full 36-bit literal words using P=36-position-size, S=size,
I=0, X=0 or 3, and the selected octal Y. Check the referencing LDB/DPB
instruction placeholders separately. Final literal relocation linkage
and instruction semantics are not established by this probe.

## Status and evidence

G2.2 now 86/119 dynamic roots, 104/190 alternatives reviewed. 33 roots
and 86 dynamic paths remain. Combined with G2.1, 498/584 candidate
output paths have a template/family mapping. G2.3 remains open.
Remaining word/pair moves, integer arithmetic and shifts, pointer
adjustment and control-flow emitters are next. Operand feasibility,
metadata-sensitive address corrections, scratch and overlap behavior,
and exact-width extension/bitstream semantics remain G5 work.

Tool: pdp10-testkit/tools/inventory-gcc-pdp6-bitfield-emission-v124.py.
Manifest: pdp10-testkit/manifests/PDP6-GCC-BITFIELD-EMISSION-20261204-V124.json.
SHA256:
15afb5bb6cefe16c47cf840fb8600af945816866488e1c277fdd2993ce87b9ee.
Two independent full manifest generations are byte-identical. Testkit
ownership audit: 763 scripts, zero issues. Retained probes and replay:
HOME/tmp/gcc-task-g2-v124.0ScogZNk. The V122/V123 manifests remain
unchanged and bound by source identities. No compiler, assembler,
runtime or installation changes, no new guest execution. No new compiler
bug established. source_complete=false and deployment_ready=false.
