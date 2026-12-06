# GCC PDP-6 word/pair and integer arithmetic emission (G2.2, v125)

2026-12-04. Completed the bounded movement and integer arithmetic
subset of G2.2 against the retained V122-V124 source and v119 build.
No compiler, assembler or runtime implementation changes.

## Source inventory

Nine additional MD roots / 44 alternative paths are mapped. The
supplement preserves four shared C helper bodies, 39 helper branch
descriptions, 30 MD branch descriptions and 65 mapped output/format
sink expressions. Ordered sequences and exact source templates retain
operand transformations and branch displacements. The static spelling
envelope is not an exhaustive operand-reachability assertion.

Word MOVE and ADD paths include packed-parameter byte extraction,
history-based pointer and displacement correction, packed static word
fragments, and split stores across a physical word boundary. Indexed
local byte pointers require MOVEI followed by HRLI to preserve the
selector, whereas ordinary local word addresses fit MOVEI alone.
The cache-only inline constant branch is excluded by the nocache
pattern length, and extended-address branches remain out of scope.

Pair moves preserve simultaneous RTL semantics using low-first copies
where an address register or overlapping pair requires it. Dead-word
suppression is guarded by REG_UNUSED and volatile-source checks.
Negative immediate materialization distinguishes native71 sign
replication from raw72 MOVNI. Full literals use separate physical
words; later-CPU DMOVE/DMOVEM paths remain excluded.

Native71 addition/subtraction propagates across the 35-bit low
payload with CRY1, then reconstructs the redundant low sign bit.
Explicit native166 subtraction and the portable complement/ADD
sequence preserve their distinct carry polarity. Raw72 subtraction
instead uses CRY0 and does not normalize the low sign. Raw72 MUL
retains the minimum-value path and both cross products, including
relative control displacements. Wide native71 shifts retain the
constant >=36, short-mask and packed-variable branches. See the
earlier independent arithmetic evidence in
GCC-PDP6-SUBTRACTION-CARRY-20261202-V1.MD,
GCC-NORMALIZED-WIDE-CARRY-20261130-V60V.MD and
GCC-PDP6-RAW72-ARITHMETIC-20261204-V35.MD.

## Validation

All 39 subset spellings assemble to the expected full instruction
words at the direct numeric probe operand. Five additional spellings
relative to V123/V124: ADDM, HRLOI, HRROI, SETOM, TLZE. Combined
conservative envelope: 197 spellings and 196 numeric opcode fields.
Two independent inventory generations are byte-identical. Three
negative controls reject an omitted or duplicate root and a missing
wide template. This is not a relocation or full semantic form test.

Focused execution replay uses existing host-integer oracles and the
retained v119 compiler at -O2. Each row passes base/native166 on both
AAP and SIMH, checking physical result words and final test status.

| Fixture | ABI | PASS / total |
| --- | --- | ---: |
| gcc-wide-carry-v60v | native71 | 4/4 |
| gcc-wide-shift-rotate-v1 | native71 | 4/4 |
| arith72-v35 | raw72 | 4/4 |
| shift72-v24 | raw72 | 4/4 |
| Total | both | 16/16 |

Actual compiler/assembler/runner/emulator, fixture and emitted assembly
hashes are retained. The replay is limited to these four fixtures and
one optimization level, not a complete compiler regression sweep or
an exhaustive operand, address, flag or cost qualification.

## Status and evidence

G2.2: 95/119 dynamic roots, 148/190 alternatives reviewed. 24 roots
and 42 alternatives remain. Combined with static G2.1, 542/584
candidate output paths mapped. G2.3 and G3-G7 remain open.

Tool: pdp10-testkit/tools/inventory-gcc-pdp6-arithmetic-emission-v125.py.
Replay: pdp10-testkit/tools/test-gcc-pdp6-arithmetic-emission-v125.py.
Manifests in pdp10-testkit/manifests:
PDP6-GCC-ARITHMETIC-EMISSION-20261204-V125.json,
PDP6-GCC-ARITHMETIC-REPLAY-20261204-V125.json.
Inventory SHA256:
9cede124ea6a86584d4fdaeaba4e556149d66a7696b46d9ef36d9d123fd155ba.
Replay SHA256:
82739215a5383a1c25ba2266cea07f11803f6838af9007dc7113827669ff946a.
Evidence: HOME/tmp/gcc-task-g2-v125.U4owyi8C.
Ownership audit: 765 scripts, zero issues. V122-V124 unchanged.
No production installation. source_complete=false and
deployment_ready=false remain mandatory.
