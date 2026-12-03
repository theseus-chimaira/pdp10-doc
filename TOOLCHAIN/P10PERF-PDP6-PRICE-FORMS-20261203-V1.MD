# PDP-6 compiler instruction pricing: direct forms v1

Date: 2026-12-03. Status: initial direct measurement milestone.
Compiler cost tables are unchanged.

## Configuration and measurement

The testkit's test-aap-price-forms-v1.c executes the real AAP APR
with core-resident instructions, Type 161C core and Type 162 fast
accumulators. It measures the complete IT0-to-IT0 interval, including
instruction fetch. It verifies the destination accumulator, operand
preservation or memory store result, and the next instruction address.
There are no additional guest accesses in the measured interval.

The 18 tested opcode variants have 87 distinct sampled forms:
direct AC and core operands, indexed AC and core operands, one-level
indirect AC and core operands through a core pointer, and direct,
indexed and indirect immediate operands as applicable. Indexed
fixtures use a positive unit index; operand values are explicit in
the TSV. These measurements are logical ticks, not general timing
bounds or physical hardware measurements.

Example ticks:

| Instruction | AC | Core | Indexed AC | Indexed core |
| --- | ---: | ---: | ---: | ---: |
| MOVE | 4351 | 8471 | 4996 | 8471 |
| ADD | 5021 | 8661 | 5666 | 8661 |
| SUB | 5241 | 8881 | 5886 | 8881 |
| IMUL | 12262 | 15902 | 12907 | 15902 |

The measured indexed-core paths hide the index timing in the
memory cycle. The corresponding indexed AC paths add 645 ticks.
A uniform index penalty is therefore not a suitable general price.

The registered shell test compares all 87 rows with
pdp10-testkit/manifests/PDP6-PRICE-FORMS-20261203-V1.tsv.
All repeated runs match exactly. The baseline SHA256 is
e395b4cc1a59929e770d16afb30b16bb69e198c136d5bafd37d68ef311e27838.
Source APR commit: 8bb0fea122bb488c17fcf40981e5c52ea04dfe52.
The source-derived noninterleaved batch model identity matches
the installed sweep profile identity:
33c65aac396d2b00949e34906201e53764a90eca5f1edbf8d2542101bd367593.
The direct harness has its own measurement boundaries and validation;
do not infer arbitrary instruction-form prices from batch opcode means.

## Inventory evidence and limitations

The expanded PDP-6 base/native sweep passed all 720 selected cells
(372 GCC, 348 KCC) across all registered optimization levels.
2,080,643 intervals were priced, covering 136 observed opcodes.
The previous direct instruction reference test also passed.

The reusable testkit tool inventory-p10perf-source-v1.py reads the
DAS mnemonic tables, GCC machine descriptions and source templates,
KCC pseudocode families and output sources, selected runtime assembly,
and generated compiler assembly. It records source hashes and first
locations/counts per file. It captures multiline GCC templates and
conservatively expands KCC suffix candidates. The output contains
324 mnemonic candidates from 128 hashed files across targets;
all 131 mnemonic spellings in 720 generated assembly files appear
in the candidate set. This includes other-target and disabled
templates; no PDP-6 reachability claim follows from the count.

Evidence under HOME/tmp/p10perf-pdp6-form-inventory-v1.azcdq9sQ:
coverage-v1.json, source-candidates-v1-2.json,
price-forms-regression-v1.tsv and reference-v1.log.

Remaining: target reachability and dynamic mnemonic review, assembler
rewrites and linked runtime objects, complete operand/form inventory,
and validated price formulas/ranges and scalar selection. In particular,
a single arithmetic sample is not a general price. The inventory
explicitly reports source_complete=false.

The processor completion order is PDP-6, KA10, KS10, KI10, KL10.
Do not start the next processor until the current compiler-emittable
price coverage gate is satisfied. Stack profiling remains deferred.
