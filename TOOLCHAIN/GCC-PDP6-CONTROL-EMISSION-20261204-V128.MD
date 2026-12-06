# GCC PDP-6 signed dynamic ADJBP and conditional output (G2.2, v128)

2026-12-04. G2.2 closed at the MD template-family level for the
bare local small canonical D-format scope. No production installation.

## Signed dynamic byte-pointer adjustment

The constant logical pointer branch of pdp10_expand_addbp_elements
can emit raw ADJBP with a signed runtime displacement. The original
pre-KL10 dynamic pattern skipped its IBP loop for nonpositive counts,
returning the unchanged base on a negative adjustment. A C witness
uses the interior of a packed exact16 array and a volatile negative
index; v127 returns an incorrect pointer on both AAP and SIMH.

The corrected dynamic pattern retains its earlyclobber index-AC
destination and copies the source before changing SP. Positive
counts use the original IBP loop, zero leaves the pointer unchanged,
and negative counts use the direct P/S predecessor calculation from
GCC-PDP6-ADJBP-REPAIR-20261204-V127.MD. The negative count is advanced
toward zero, not negated. Negative local adjustment preserves the
other pointer fields; positive raw IBP retains Type166 carry semantics
at address wrap. Invalid P/S fields remain outside the contract.

Both alternatives now emit 30 instruction words instead of seven,
plus data literals as applicable. Positive/zero execution saves one
stack word; negative saves three. There is no permanent writable
storage or runtime helper. Negative execution remains linear in
displacement magnitude. No claim of optimal size or execution speed.

## Focused qualification

| Check | Result |
| --- | ---: |
| Registered exact16 witness, v127, native166 O2 | 2/2 reproduced failures |
| v128 exact16 native71 C witness | 12/12 PASS |
| Dynamic generated-template cases, AAP and SIMH | 6814/6814 PASS |
| Constant generated-template replay, AAP and SIMH | 3258/3258 PASS |
| Existing C pointer guard replay | 12/12 PASS |
| Additional exact16/raw72 and exact32/both ABIs | 36/36 PASS |

The direct dynamic test covers all 666 valid in-word P/S pairs at
negative, zero and positive counts, plus boundaries and literal and
stack-relative sources. It checks the count register, AC0 and SP.
The C witness checks that the actual raw dynamic pattern was emitted.
The additional exact32/ABI test and its completed replay appeared
separately in the workspace; source/tool/assembly hashes and each
guest log were checked before the fixture and script were registered.
The combined C witness evidence covers 48 cells, across base/native166,
both ABIs, AAP/SIMH and O0/O2/Os. No claim about O1 or later CPUs.

## Conditional-control output families

All remaining 23 dynamic roots / 39 paths mapped, with 45 root
branch descriptions, four shared output helpers with 40 branch
descriptions, and ten supporting routines. Record target comparison
suffix selection, swapped CAI operands, reverse-condition skip paths,
immediate vs literal range bounds and masks, conditional increment and
decrement, and label-following and cycle-guarded final_scan_insn.
The recursive unconditional-jump continuation refers to existing
jump/tail-call/return families, not new mnemonic spellings.

The generic cbranchsi comparison predicate is wider than the target
printer's six-condition domain. Reachability of unsupported condition
codes and unsigned sign-flip lowering remain G2.3/G5 obligations.
The inventory is a conservative family mapping, not exhaustive
operand-instantiated reachability or semantic equivalence.

The actual staged DAS encodes 73 subset spellings; 23 are additional
to the v127 envelope. Combined 221 spellings / 220 numeric opcode
fields. Focused comparison and live-loop-label regression execution
16/16 PASS (base/native166, O2/Os, both models); cyclic goto-1.c
compile/assemble 4/4 PASS, no execution of the infinite loop.

## Source rebase and evidence

Fresh private build and G1 inventory: 575 stable definition IDs,
570 generated rows, all 64 actual initialized profiles unchanged.
Only the raw dynamic ADJBP definition differs from v127. Generated
instruction codes and lowering remain byte-identical. All 393 static
and 189 dynamic output paths, including 119 dynamic roots, now have
template-family mappings. Two control ledger generations identical.
Previous semantic evidence remains historical unless replayed on v128.

Tools in pdp10-testkit/tools:

* inventory-gcc-pdp6-control-emission-v128.py
* test-gcc-pdp6-dynamic-adjbp-v128.py
* test-gcc-pdp6-control-emission-v128.py
* test-gcc-pdp6-signed-adjbp-abi-v128.py

Versioned manifests in pdp10-testkit/manifests:

* PDP6-GCC-MD-INVENTORY-20261204-V128.json
* PDP6-GCC-CONTROL-EMISSION-20261204-V128.json
* PDP6-GCC-CONTROL-GUARDS-20261204-V128.json
* PDP6-GCC-DYNAMIC-ADJBP-REPLAY-20261204-V128.json
* PDP6-GCC-CONSTANT-ADJBP-REPLAY-20261204-V128.json
* PDP6-GCC-SIGNED-ADJBP-ABI-REPLAY-20261204-V128.json

Control SHA256:
9474702828569fe7664baa76133f39c39316004ac2da4bef026fc05939a1c128.
Private cc1 SHA256:
3281f1a8a6a818ca66c824d80ec08303812bfc1dc9d4bf6637c1f1d2ea049e1b.
Private evidence: HOME/tmp/gcc-task-g2-v128.0oC6701s.
No DAIMOS, assembler or emulator implementation change. No commit.
G2.3 (lowering and non-MD output), G3-G7 remain open.
source_complete=false, deployment_ready=false.
