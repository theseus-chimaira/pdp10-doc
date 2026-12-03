# PDP-6 GCC special instruction domains v1

Date: 2026-12-03. Testkit commit 0c054564.
Extends P10PERF-PDP6-GCC-FORM-AUDIT-20261203-V1.MD.

## Scope

GCC remains the sole compiler price consumer. The new timing
probes use the existing Type 161C noninterleaved core, Type 162
fast accumulators, core-resident instructions and IT0-to-IT0
intervals. AAP source revision 8bb0fea122bb488c17fcf40981e5c52ea04dfe52.
No production emulator or compiler changes. These are nominal
logical ticks, not physical hardware calibration.

The four outer effective-address fixtures remain direct,
unit-indexed (X=1), one core indirect pointer, and unit-indexed
core indirect. The direct effective-address timing term is zero;
the unit-indexed path adds 645 plus the established carry-extra
term for ((EA-1)&0777777)+1. The two core-indirect paths add
4700 for the tested addresses. Arbitrary X/Y values, multilevel
indirection, AC aliases and memory-cycle configurations are not
implied by those rules.

## Shifts, scaling and control

test-aap-price-special-v1.c verifies 45192 intervals and the
corresponding arithmetic result and next-PC oracles.

- 24576 shifts: six opcodes, every effective count -256..255,
  two deterministic word/pair patterns, four outer address forms.
  Base 4650 single-word or 5550 paired, plus 75*abs(count) and
  the EA term. Shift overflow flags are not independently checked.
  Counts here represent the effective signed count, not every
  equivalent raw 18-bit encoding.
- 4 JRST AC0 and 4 JFCL AC0: ordinary jump and no-test form.
- 1024 JFCL: all 16 masks and all 16 initial sticky flag states,
  four outer address forms. Taken if mask intersects flags;
  a taken branch sets PC-change before selected flags clear.
  The probe seeds and verifies OV, carry0, carry1 and PC-change.
  JRST costs 4150; JFCL costs 3451 fallthrough or 4150 taken,
  plus the EA term. HALT and other JRST AC semantics remain
  separate from this ordinary branch model.
- 12288 FSC: effective counts -256..255, exponents 1,128,254,
  positive and negative normalized fractions, four address forms.
  The independent reference checks exponent wrap and the sticky
  overflow flag on an out-of-range signed scale sum. Base 4851
  plus EA term. Zero/unnormalized inputs and all exceptional
  processor states have not been independently certified.
- 7296 JUMP/AOJ/SOJ: all 24 conditional opcode variants,
  76 deterministic word values spanning increment/decrement
  carry lengths and signed boundaries, four address forms.
  Direct bases 5150,5215,5415 respectively. AOJ uses
  carry_extra(a,1,0); SOJ uses carry_extra(a,1,1). Add the EA
  term. The condition oracle uses the resulting signed word.
  Full arithmetic flag semantics of these instructions are
  not asserted.

The special-domain audit independently reconstructs all sample
keys, branch outcomes and timing predictions, rather than
accepting an opcode-level sample count.

## Byte domain

test-aap-price-byte-domain-v1.c independently computes pointer
updates, extracted values, deposited values and preserved words.
The fixture covers widths 1..36 and initial positions 0..36-S
for LDB/DPB, 0..36 for IBP/ILDB/IDPB. Incrementing instructions
either subtract S from P or roll to the next word at position
36-S. AC/core pointer and target residence and all four fixed
outer and inner address configurations are exercised. IBP does
not access the referenced data, so redundant inner/data cases
are omitted. The AC and core target windows and index/pointer
words are distinct.

| Opcode | Samples |
| --- | ---: |
| IBP | 10656 |
| ILDB | 85248 |
| LDB | 42624 |
| IDPB | 85248 |
| DPB | 42624 |
| Total | 266400 |

The generator tools/derive-pdp6-byte-price-v1.py checks the
complete expected key set and calibrates the timing components
from only the width-one and width-36 endpoints of each path.
For each non-IBP instruction the resulting model is

    T = 75*P_effective + max(A + 75*(S-1), B)

where P_effective is the original position for LDB/DPB or the
position after increment for ILDB/IDPB. The two fixed components
A and B depend on opcode, pointer and data residence, outer
and inner address forms, and rollover. The max term empirically
captures overlapping mask construction and memory service;
this is an observed fixed-fixture formula, not a derivation
of all memory-cycle schedules. The model predicts every
intermediate tested width and position exactly.

IBP has no byte-shift contribution and uses a constant component
for each pointer/address/rollover class. For example, direct
AC-held IBP costs 4746 without rollover or 5311 with rollover.
Direct AC pointer/data LDB has A=B=5458, yielding
5458+75*(P+S-1). The corresponding DPB base is 6033.

The 400-row component table replaces the need to retain the
266400 individual samples in a compiler-facing model. The raw
manifest remains test evidence. A GCC consumer for this model
has not yet been added. Invalid/nonstandard widths, out-of-range
positions, pointer-address wrap, aliasing and arbitrary pointer
contents are outside the verified domain.

## Reproducibility

Both enabled shell regressions replay exactly. The byte-domain
regression also regenerates and checks the compact component
table.

Manifests and SHA256:

- PDP6-PRICE-SPECIAL-20261203-V1.tsv
  514884f4bb20851cb8bbde988dca61990f87aa708953a67f9d410d878436398c
- PDP6-PRICE-BYTE-DOMAIN-20261203-V1.tsv
  3b03745fa35e6c9f217d40aa1a8a4448d632883bf716db57f73cf916fb64cfc2
- PDP6-PRICE-BYTE-DOMAIN-MODEL-20261203-V1.tsv
  63d28e60f34a632a58f715b327a29a76736a6d51c067919398aa8c4f442ef3fe

New rows: 311592. Cumulative direct sample rows: 478150,
including overlaps among suites. Script ownership audit:
673 scripts, zero issues.

Evidence: HOME/tmp/pdp6-price-special-v1.qOdbfZyw.

## Coverage gate

tools/audit-pdp6-gcc-price-forms-v2.py extends the hash-bound
ordinary audit. The 1324 ordinary fixed-address forms remain
sampled, and all 221 eligible GCC mnemonic names still have
opcode evidence. The 32 special mnemonic cases now distinguish:

- 29 fixed-domain formula-validated cases (including the five
  byte instructions and six shifts).
- 3 sample-only cases: BLT (1006 existing samples), PUSHJ
  (80 existing samples), POPJ (80 existing samples).

The ordinary audit recognizes the new special manifest schemas
without interpreting their keys as ordinary word operand forms.
V2 checks the byte component table against the full domain.
Report-only invocation succeeds. Strict deployment returns 1;
stale source hashes and injected excluded ADJBP return 2
without producing a result file. The reviewed source snapshot
is unchanged from the previous audit.

Remaining: static stack and BLT timing, arbitrary effective
addresses and byte-pointer contents, ordinary instruction
operand-dependent formulas, full target reachability including
dynamic mnemonics and linked runtime objects, and complete
GCC cost mapping. Source completeness and deployment remain
false. No new compiler workload sweep was performed, no
installed binary replaced, no KCC changes. Continue PDP-6
before KA10, KS10, KI10 and KL10.
