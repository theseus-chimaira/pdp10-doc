# GCC PDP-6 execution-price adapter v22: scalar unary operations

GCC correctness commit 7cc0e5a5; pricing commit 1b498a7a;
testkit e40a813a. Continues the pricing work after v19 and the
intervening checked-arithmetic and software D-format runtime fixes.

## Compiler correctness

The live memory complement pattern SETCMB had its output operands
reversed. For `return (*p = ~*p);` the old output was SETCMB (1),4
instead of SETCMB 4,(1). The assembler accepted the old text but
execution failed. The new unary fixture passed only two of eight
baseline cells; both native and portable O1/O2/Os failed. Changing
the template to the proper accumulator, effective-address order
recovers all six cells. The corrected operand order is confirmed by
compilation for base, PDP-6, KA10, KI10, KS10 and KL10, O2 and Os.
Only PDP-6 execution was tested here.

## Pricing

The generator derive-gcc-pdp6-prices-v22.py validates the existing
ordinary word model against its original and extended manifests,
then derives the following conservative direct-address prices.
No additional timing samples are required.

| Form | NEG | ABS | NOT |
| --- | ---: | ---: | ---: |
| AC operand | 5221 | 5201 | 4831 |
| Core operand, AC result | 9341 | 9321 | 8471 |
| AC operand, core result | 5650 | 5650 | 8216 |
| Core operand, core result | 9086 | 9066 | 8216 |
| Core operand, both results | 9606 | 9586 | 8736 |

NEG uses the maximum carry-wave length attained by zero. ABS has
the longest negative-input path for the sign-bit-only word. The
MOVN/MOVM memory operand paths use the ordinary read schedule;
MOVNM/MOVMM delay their independent core write by the longest
negation path (870/850 ticks). The direct memory write still overlaps
the initial instruction fetch bank cycle. SETCM/SETCAM/SETCMM and
the B forms use the binary fetch/RMW schedule. SETCAB with an AC
operand and both results has a direct core price of 8736, plus a MOVE
allowance if the result is not tied to the source AC.

The scalar unary helper is consumed by the existing RTX-cost and
complete-pattern combine hooks. It accepts SI and SF NEG/ABS,
SI NOT, ordinary aligned memory, and recognized single or both
results. It excludes packed bytes, volatile/side-effecting memory,
known numeric fast-AC aliases and unsupported address forms via the
existing ordinary-pattern address predicate. Untested immediate
or special unary forms retain their previous policy. Size mode and
unselected CPU timing profiles do not use these estimates. No ABI or
runtime change is introduced.

Natural debugger observations in the new O2 fixture include register
and memory expressions for all three operations, NEG/ABS independent
indexed stores, live NEG/ABS/NOT memory results, dead NOT self update,
and the SETCAB register-source both-result alternative. The latter
is rejected in the minimal speed-profile example in favor of SETCA
and MOVEM without an extra copy. This does not establish a general
profitability result. Some modeled forms were not observed in the
focused debugger run.

## Validation

The new gcc-pdp6-unary-v22.c fixture exercises integer and SF unary
operations, memory writeback, live results, zero, signed magnitude
boundary and neighboring-word preservation. Eight profile cells
extend the previous 872-cell suite. The final candidate passes all
880; the baseline passed 874, including the two new O0 cells.
For all 874 paired successful cells, the assembly and all four
metrics are identical, using the same optimized software D-format
archive, oracle, timing model and schema. The recovered six cells
are correctness results, not claimed optimization gains.

| Metric (874 paired successful cells) | Baseline | Candidate |
| --- | ---: | ---: |
| Resident words | 931786 | 931786 |
| Object words | 429064 | 429064 |
| Logical ticks | 24692812611 | 24692812611 |
| Intervals | 3505020 | 3505020 |

Final timing coverage: 880 complete cells, 3505996 intervals,
148 observed opcodes, zero unpriced intervals. The generated header
check passes; script ownership is complete (701 scripts, zero issues).
No new measured optimization gain is claimed.

Evidence: HOME/tmp/gcc-pdp6-unary-v22.SKndExTn.
Baseline cc1 SHA256:
704a524d559cfa5153883930249848d3051940b4b3abe517976c7de500524df3
Candidate cc1 SHA256:
b0a194e16394a17d262bfbf0c165699ad37a1ca5739ac1b89070b11115fea0e8
Shared libgcc SHA256:
afeb6d6357e2065027fe1ca3e975f3f62fa657d31551ad524c72b57f516679c9

The existing uncommitted native subtraction/division corrections
were present in both private compiler builds and are deliberately
excluded from these commits. Clean-only validation, full source and
runtime reachability, remaining variable shifts and exceptional
forms remain open. No installed tools or DAIMOS source were changed.
Deployment remains NOT READY.
