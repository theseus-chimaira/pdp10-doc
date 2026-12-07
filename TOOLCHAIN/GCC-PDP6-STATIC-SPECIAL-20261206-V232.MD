# PDP-6 GCC static special context extension (G2, v232)

## Exact finite measurements

Unchanged v225 cc1 and retained V8 host tools. Complete the twelve
additional static opcodes left in v231, without modifying the
production compiler, assembler or existing arithmetic references.

| Opcode | Samples |
| --- | ---: |
| 132 | 147456 |
| 245 | 147456 |
| 146 | 25478 |
| 147 | 25478 |
| 156 | 25478 |
| 157 | 25478 |
| 166 | 14991 |
| 167 | 14991 |
| 176 | 14991 |
| 177 | 14991 |
| 223 | 20403 |
| 236 | 19500 |
| Total | 496691 |

ROTC and FSC: 147456 intervals each. Every signed count class on
all AC/X fields (X=0 means no index read), selected redundant
middle bits, full-word index values and both disjoint indirect
pointer classes. Preserve physical index aliases with the result
AC/pair. Check all ACs, pointer, next PC and seeded sticky flags.
Use 5550 + 75*abs(count) or 4851 plus EA time, respectively.
FSC uses selected canonical signed nonzero fractions and exponent
endpoints; exponent wraps and out-of-range flag follows the existing
model. This is not arbitrary noncanonical input qualification.

Rounded FADR/FSBR/FMPR/FDVR M/B: 161876 intervals. Reuse independent
normalized add/sub and mul/div references, stage and normalization
checks, all ACs and memory result. Store via a separate request,
not ordinary integer RMW; both-result adds the AC write. Derive
fixed mul/div tails 5851/5551 from the retained component table,
check all 32 historical M/B fixed EA components. Separate host
predictor produces the exact measured TSV. Selected normalized
operand pairs and exponent gaps, selected alias/address classes,
including direct and one-hop indirect. No flags/exceptional input
claim, and no application to v225 unnormalized conversion.

IMULB 20403 and DIVM 19500 intervals. Retain the Booth and successful
canonical division models. Python supplies exact quotient/remainder
independently, C division model also checks them and 36 iterations.
Check all ACs and memory result, including low-pair operand aliases
when canonical, selected AC/X aliases and disjoint pointers. Only
successful nonoverflowing cases. DIVM high-AC divisor aliases are
outside the sampled success domain; no exceptional division or
sticky flag claim. Fixed direct fast/core components checked against
historical table, exact original Git blob retained. Long arithmetic
releases the core bank before the result write.

## Reproducibility and scope

First execution passed all three groups and their negative sample
controls, then rejected live native DAS source drift at publication.
The qualified V8 snapshots and actual prefix hashes are unchanged;
record live drift before/after separately rather than promoting it.
The second execution checks the historical FP store decomposition
and retains exact source bindings. All vectors, probe binaries,
sample TSVs match the first run byte for byte. Twelve negative
controls reject missing/duplicate/opcode/timing corruptions. No
claim of identical reports: the first publication was refused.
One smoke vector with wrong effective address was corrected before
the full runs; no simulator/compiler defect inferred.

All 62 additional static opcode values, across all 94 gap paths,
now have bounded sampled contexts (791936 intervals from v231 and
v232). This is separate from the 2254 current observed forms. Full
source constraint and sequence reconciliation remains required;
121 ordinary dynamic roots and 104 lowering roots remain open.
G2/G5-G7 remain open. No new standard guest runs, production
installation or cross-CPU sweep. Native DAS development separate;
V8 host snapshot and DSH Makefile freeze retained.
source_complete=false, deployment_ready=false.

## Reproduction

Work: HOME/tmp/gcc-special-v232.EnadFPGx; prefix:
HOME/tmp/gcc-floating-join-v225.zEfwlFQc/prefix-v225.
Registered script tools/audit-gcc-pdp6-static-special-v232.py
with --prefix, --work, --output. First run-v232 and repeat-v232
contain count/fp/muldiv vectors, samples, executable and logs.
Deterministic gzip TSVs retained, raw sample hashes in report.
Final manifest: PDP6-GCC-STATIC-SPECIAL-FINAL-20261206-V232.json.
SHA256: fdaeba86c17402d6622b1e0aa39731937349efbd0c9fc0925fa7a1484f516279.
