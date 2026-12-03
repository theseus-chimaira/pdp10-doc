# PDP-6 compiler pricing: extended direct samples v1

Date: 2026-12-03. Testkit commit 194351b1.

## Measurement

The new test-aap-price-control-v1.c harness uses the existing AAP
APR source, with Type 161C core-resident instructions and Type 162
fast accumulators, noninterleaved configuration. As with the preceding
price-form v1 harness, it measures IT0-to-IT0 logical ticks including
instruction fetch. The semantic oracle independently checks the next
PC and relevant accumulator and memory results. Unspecified BLT
AC contents are not asserted; PUSHJ verifies the saved PC field,
not the complete flags word. The shift oracle checks result words,
not all overflow flags. These are nominal model measurements, not
calibrated hardware latencies or exhaustive operand bounds.

The registered shell test compares a new execution against the
3,825-row manifest PDP6-PRICE-CONTROL-20261203-V1.tsv. All rows
have unique (form, opcode_octal, parameter) keys.

| Family | Rows |
| --- | ---: |
| Conditional compare, jump, skip, AOJ/SOJ, AOS/SOS | 288 |
| Byte operations | 232 |
| Stack and BLT | 12 |
| Boolean | 112 |
| Halfword | 224 |
| Logical tests | 192 |
| Shifts and rotates | 2616 |
| Moves, arithmetic, exchange, JRST/JFCL, floating | 149 |
| Total | 3825 |

With the previous 87-row price-form manifest the structured
measurement set contains 3912 rows and 332 distinct opcode numbers.
Every one of the 136 opcodes dynamically observed in the previous
720-cell PDP-6 GCC/KCC sweep has a direct sample. No new compiler
sweep is claimed here.

### Manifest interpretation

The exact test inputs and expected results are in the versioned C
probe; the numeric parameter column is family-specific:

- Compare/control: parameter 0,1,2 selects initial relation -1,0,+1.
  Direct AC/core memory variants and immediate compare are explicit.
- Byte load/deposit: decimal parameter = 1000*S+10*P+2*f+g.
  S in {6,7,8,9,18,36}; P=0 or 36-S. f=1 means core pointer,
  g=1 means core byte data; 0 means fast AC. Increment forms use
  10*rollover rather than 10*P, testing a normal increment from P=36
  and a word crossing from P=0. IBP has no byte data access.
- BLT: parameter is the word count (1,2,4,8,16,32);
  non-overlapping core source and destination.
- Shift: parameter=2*(signed_count+256)+k. k selects the positive
  or negative high-word operand in the C fixture; the original low
  word intentionally has opposite sign. Counts range -36..36 for
  single-word and -72..72 for combined operations. Direct and
  unit-indexed E forms are measured, not every possible EA encoding.
- Other families: parameter selects the explicit sample in the C
  probe, or zero when only one sample is supplied. Boolean and
  halfword test all 64 opcode variants per family. Logical-test
  covers all 64 opcode variants with zero/nonzero mask tests.
  Floating tests use exact positive results, excluding long-result
  and rounded-immediate variants. FSC has its own sample.

The control_transfer column is one if the next PC differs from
the sequential successor. All costs are logical ticks.

Core-stack PUSH AC/core: 6345/10870 ticks. POP AC/core:
9955/10870 ticks. PUSHJ/POPJ: 6170/9535 ticks.
BLT samples for 1,2,4,8,16,32 words are respectively
11280,20685,39505,77125,152345,302765 ticks. An approximate
incremental 9405 ticks/word describes these specific examples,
but residual deviations from 11280+9405*(N-1) are
0,0,10,10,-10,-70 ticks. Do not treat it as an exact or
universal formula.

## Inventory correction

inventory-p10perf-source-v2.py strips assembly labels before
matching mnemonic candidates. The earlier lexical v1 inventory
falsely counted function labels DMUL and EQV as generated
instructions. The corrected scan of the same 720 generated
assembly files contains 129 mnemonic spellings rather than 131;
all are present in the 324 cross-target lexical source candidates
and in the direct price opcode set. This is not a proof of
compiler target reachability or all operand forms.

## Reproducibility

Evidence directories under HOME/tmp:

    p10perf-pdp6-control-v1.9j1ZbjKI/control-regression-v1.tsv
    p10perf-pdp6-form-inventory-v1.azcdq9sQ/source-candidates-v2.json
    p10perf-pdp6-form-inventory-v1.azcdq9sQ/coverage-v1.json

Price-control manifest SHA256:
23caf845ebcae541c051c9b7ee08225ae94d97ed4cd8009df0145cfeddc4a6ca

The final regression exactly reproduced the baseline. Ownership
audit: 651 scripts, zero issues. No CPU or compiler code changed.

## Remaining coverage

Opcode coverage is no longer the observed-workload bottleneck.
Need source reachability/assembler lowering/runtime inventory,
all compiler-relevant addressing and AC-field variants, signed
and carry-dependent arithmetic costs, byte pointer indexing and
indirection and intermediate positions, BLT memory/overlap paths,
and exceptional and other floating operand classes. Establish
form-specific ranges/formulas and an explicit compiler scalar
selection policy. Do not substitute global opcode averages.
Compiler cost tables remain unchanged; PDP-6 remains active.
