# PDP-6 static stack and BLT transfer timing

Date: 2026-12-03. Testkit commit 0629dbf8.
Extends P10PERF-PDP6-GCC-SPECIAL-DOMAINS-20261203-V1.MD.

## Model

The host reference tools/derive-pdp6-transfer-price-v1.py
predicts PUSH, POP, PUSHJ, POPJ and BLT without retaining an
instruction timing lookup table. Its inputs describe the ordinary
executive-mode fixture: core instruction fetch, single private
noninterleaved Type 161C bank, Type 162 fast accumulators, no
interrupts, direct E, X=1 indexed E, or one core indirect pointer
with or without that outer index. AAP revision 8bb0fea.

The core bank needs only its next available instant. At IT0=0
the instruction fetch accepts at tick 250, making the bank
available again at 4950; initial address decoding ends at 3150.
For subsequent requests the core accept instant is the maximum
of request+50 and the bank's availability. Reads return 2700
ticks after accept, writes 700 ticks after accept, and the next
bank availability is accept+4700. The ordinary write tail is
shorter than this occupancy. Fast AC reads/writes take 380/420
ticks from request, independently of bank occupancy.

The stack paths schedule the operand and stack-top accesses,
execution steps, and final AC writeback. Pair increment carry
delay includes the interaction of simultaneous LH/RH carry
waves; decrement adds the two 100-tick complements. BLT
schedules a source read and destination write per word, followed
by the destination/end comparison, both-half increment, and
the continuation path where required. The comparison uses the
existing SUB carry model. Core contention can hide part of
the address and arithmetic costs; fixed additive per-opcode
prices would miss this behavior.

These are nominal logical ticks of the existing emulator, not
physical hardware calibration. The model was derived from the
APR/memory paths and checked against the prior transfer fixture
before running a new operand matrix.

## Verification

All 1486 old rows and 3956 new rows match the static model
exactly, including all expected sample keys and next-PC outcomes.
The new fixture checks 15 stack end addresses, eight count
patterns, four address forms and all stack operations, including
PUSH/POP to AC and core. BLT covers 15 source/destination pairs,
19 lengths (1 through 100 selected words), overlapping and
identical regions, fast/core crossings, and four address forms.
Index-register alias cases are excluded. The oracle checks
ordered forward copies and preserved data; PUSHJ verifies the
saved PC field, not the full flags word. BLT final AC contents
remain unspecified. Stack/address wrap and arbitrary operand
aliases are outside the claim.

| Opcode | Total formula-checked rows |
| --- | ---: |
| PUSH | 1120 |
| POP | 1120 |
| PUSHJ | 560 |
| POPJ | 560 |
| BLT | 2082 |
| Total | 5442 |

The registered enabled test-aap-price-transfer-v2.sh reproduces
the versioned extended manifest exactly and checks both matrices
against the reference. Wrong tick, missing key and duplicate key
negative tests are rejected. Script ownership audit: 676 scripts,
zero issues.

Manifest: PDP6-PRICE-TRANSFER-20261203-V2.tsv
SHA256: 01ba76aee48c38e5d832b9cfa5e12719e25bacd0f61051f978373a15ad0571b5

Evidence: HOME/tmp/pdp6-transfer-model-v1.HcfUHRit.

## Gate and remaining work

The new audit-pdp6-gcc-price-forms-v3.py verifies both transfer
manifests and updates the three previously sample-only cases.
All 32 special mnemonic cases now have fixed-domain formula
validation, all 1324 ordinary fixed-address classes remain
sampled, and all 221 eligible names have direct opcode evidence.
The cumulative direct sample count is 482106, including overlaps.
Report-only passes; strict deployment still returns 1.

The reviewed GCC source snapshot was unchanged. These models
are host references, not integrated GCC instruction prices.
Remaining work: arbitrary effective-address and ordinary
operand-dependent formulas, static floating ADD/SUB timing,
dynamic mnemonics and linked-runtime reachability, actual GCC
cost consumers (including the compact byte and transfer models),
clean-build regression and deployment. No GCC, KCC or emulator
production files or installed binaries were changed. The native
subtraction/signed-division changes remain separate existing
working-tree work. Continue PDP-6 before KA10.
