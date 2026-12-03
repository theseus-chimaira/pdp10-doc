# GCC PDP-6 execution-price adapter v26: floating scale

GCC 05f143bf; testkit bdffc856. Continues v25.

## Scope and implementation

FSC adjusts the floating exponent using the Type 166 exponent
calculation path, not the ordinary shift loop. The generator
derive-gcc-pdp6-prices-v26.py validates all 12288 existing FSC
measurements against the 4851-tick base and the effective-address
equation. The measured domain covers exponents 1, 128 and 254,
both signs, every effective scale count -256..255, and four ordinary
address forms. This is a sampled normalized-operand model, not an
exhaustive certification of every floating representation or state.

The GCC UNSPEC dispatch now recognizes SF UNSPEC_FSC with two
operands and a register value. The actual immediate K alternative
uses 4851 ticks; a nonzero index register adds 645 ticks, for a
5496-tick estimate. Other operand constructions retain the old
policy. DF scaling is not assigned the SF price. The price describes
the tied instruction, not a guarantee of no allocation copies.
No instruction template or runtime change. Size mode and other CPU
profiles remain unchanged. No new direct timing samples required.

Natural O2 instrumentation of the new fixture records 48 accepted
FSC price requests, covering both 4851 and 5496 ticks.

## Validation

The new gcc-pdp6-fsc-v26.c fixture constructs raw SF words and
host-generated exponent results. It checks both signs, two fractions
per sign, three exponents, selected positive/negative/zero scales
and count aliases separated by 512, with in-range expected results.
128 rows, six checks per row (768 reference comparisons per run).
All eight focused baseline and candidate configurations pass on
PDP-6 AAP, native and portable base at O0/O1/O2/Os. No compiler
correctness defect was reproduced in this fixture. Exceptional
floating representations and flags are not independently validated
by the new compiler-level fixture.

The full comparison reuses the 896 archived v25 baseline cells and
the eight new baseline cells. All 904 candidate cells pass. All
paired assembly, oracle, runtime archive, model, schema and measured
metrics match. No performance gain or regression is claimed.

| Metric | Baseline | Candidate |
| --- | ---: | ---: |
| Resident words | 992445 | 992445 |
| Object words | 473973 | 473973 |
| Logical ticks | 31795633434 | 31795633434 |
| Instruction intervals | 4448882 | 4448882 |

Final coverage: 149 observed opcodes, zero unpriced intervals.
Header generator passes; script ownership 705 scripts, zero issues.

Evidence: HOME/tmp/gcc-pdp6-fsc-v26.PeZs3T6A.
Baseline cc1 SHA256:
3690e00991051f92a718674125cd65acf6306a18f3965f00d5bf6978c772a65b
Candidate cc1 SHA256:
d57ccc34102c7f0861c4af4d83093baaeefb8107f5b7b269ebd0d078d4d8502a
Shared libgcc SHA256:
afeb6d6357e2065027fe1ca3e975f3f62fa657d31551ad524c72b57f516679c9

## Remaining work

The outstanding native subtraction/division worktree changes remain
unchanged and were present in both private compiler builds. Other
exceptional RTL and cost consumers, source/assembler/runtime
reachability, other 72-bit ABI operations and clean-source validation
are still open. Installed tools and DAIMOS source remain unchanged.
Deployment remains NOT READY.
