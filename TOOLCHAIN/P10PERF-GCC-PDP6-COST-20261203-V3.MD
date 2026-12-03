# GCC PDP-6 execution-price adapter v3

Date: 2026-12-03. GCC commit 6c94e3d5; testkit commit 66c11502.

## Scope

GCC remains the sole compiler price consumer. V3 extends the v2
adapter to aligned SImode/SFmode memory reads, ordinary memory-source
integer arithmetic, and rounded SF arithmetic. The first operand of
a binary expression must still be a register. The new MEM case
prices a standalone aligned word load in SET context. Direct local
addresses and ordinary index-register or register-plus-constant
addresses are supported. Indirect addresses, packed or unaligned
operands, wider modes, unsigned division and other unsupported RTL
shapes retain the legacy cost rules. The general ADDRESS_COST and
MEMORY_MOVE_COST hooks remain unchanged. Other processors, portable
defaults without explicit PDP-6 tuning and -Os retain prior behavior.

## Price generation and selection

The offline generator
pdp10-testkit/tools/derive-gcc-pdp6-prices-v3.py imports the
previous generator's manifest reader and produces the checked-in
gcc/config/pdp10/pdp6-prices-v3.h. The v3 header imports v2.
GCC builds require no emulator or Python. To verify the header:

    python3 tools/derive-gcc-pdp6-prices-v3.py --check \
        "$HOME/git/pdp10-gcc/gcc/config/pdp10/pdp6-prices-v3.h"

The normalization remains ceil(4*ticks/4351). The integer core
ADD/SUB prices include the verified full carry allowance.

| Operation | Register | Core |
| --- | ---: | ---: |
| ADD | 5701 | 9341 |
| SUB | 5901 | 9541 |
| AND/IOR/XOR | 4831 | 8471 |
| FADR | 10012 | 13652 |
| FSBR | 10651 | 14291 |
| FMPR | 14482 | 18122 |
| FDVR | 33007 | 36647 |

All values are nominal logical ticks. The four floating prices
are scalar tuning estimates: the largest verified direct-operand
sample from FLOAT, ROUND-ADDSUB and FP166 manifests, not proven
maxima for arbitrary floating operands. Rounded SF patterns map
to FADR/FSBR/FMPR/FDVR. Constant floating literals use core prices.
This policy does not replace the independently validated FP166
operand model or claim a complete static FAD/FSB timing formula.

Aligned word MOVE from core costs 8471 ticks. Indexed memory
expressions add a conservative 1350-tick estimate: the measured
645-tick indexed fast-operand path difference plus 705 ticks of
carry allowance. Core reads may overlap some or all of this
latency. The allowance is not a certified arbitrary-index bound.

A memory-source MUL includes the core base, full unknown-multiplier
Booth allowance, low-word correction and two copies as in v2.
The signed memory-divisor expansion forces the divisor to a
register, so the estimate adds the load to the register DIV path.
The generated STORE_CORE and INDIRECT_ALLOWANCE components
(5650 and 4700 ticks respectively) are not yet consumed by GCC.
No pricing is added for arbitrary indirect-word contents.

## Validation

The private v2 candidate binary from the previous milestone was
preserved as the baseline. The same private source snapshot and
build directory were reused for v3 after verifying the compiler
target sources matched the current checkout. The two builds
include the same unrelated native-subtraction working-tree edits;
the pricing commit excludes those edits.

The previous 372-cell semantic selection, the two v2 focused
arithmetic fixtures (16 cells), and the new mixed memory/SF
fixture (8 cells) pass for both compilers. All 396 paired cells
have identical generated assembly and measured metrics.

| Metric | V2 | V3 |
| --- | ---: | ---: |
| Semantic passes | 396 | 396 |
| Instruction intervals | 1228157 | 1228157 |
| Logical ticks | 8264790197 | 8264790197 |
| Summed object words | 179870 | 179870 |
| Summed resident words | 423122 | 423122 |

Resident words are decoded DXR image plus BSS reservation; object
words are decoded text/data/BSS, not file bytes. All paired timing
reports have matching model identities. The mixed fixture uses
volatile inputs and non-inlined functions to exercise aligned
direct/indexed integer and floating accesses with exact expected
results. Debugger checks return 1350 from the memory address
surcharge helper and 10012 from the SF helper during explicit
PDP-6 O2 compilation. Cross-CPU O2/Os compilation of the fixture
produces identical assembly for PDP-6, base, KA10, KI10, KS10
and KL10. No new optimization gain is demonstrated.

Generator verification passes. Script ownership audit: 662 scripts,
zero issues. Evidence: HOME/tmp/gcc-pdp6-price-v3.cE8rYdeo.
Candidate not installed. No KCC or emulator modification.

## Remaining

Price unsigned and multiword expansions without weakening the
reciprocal-division correctness guard. Extend pricing to reachable
byte and indirect forms, memory-result instructions, and other
GCC RTL contexts. Complete the source-derived instruction-form
inventory and static floating ADD/SUB timing model. Replace
sample-based scalar estimates with better justified policies as
evidence permits, and require complete coverage before deployment.
PDP-6 remains active before KA10, KS10, KI10 and KL10.
