# PDP-6 live-result word increment and decrement

Date: 2026-12-03. GCC commit 6d6559c8; testkit commit e1a18b81.
Follows P10PERF-GCC-PDP6-COST.MD#complete-pattern-profitability.

## Cause and implementation

The v8 speed-mode RTL expansion of a preincrement returned the
memory reference. CSE replaced the subsequent load by a second
arithmetic expression using the old value. The store and duplicated
expression prevented combine from forming the existing two-result
AOS/SOS pattern. Size mode retained the memory update and load;
its existing peephole2 already produced the optimal instruction.

The optimized native Type 166 speed path in expand_increment now
returns the actual updated value for ordinary full-word integer
memory preincrements and predecrements by one. The target helper
pdp10_expand_word_preinc_v9 emits the existing named two-SET AOS/SOS
patterns. It uses a nonzero accumulator result and the original
memory attributes. Only nonvolatile, aligned, supported ordinary
word references are admitted. Queued addresses, narrow/promoted
byte fields, pointer operations, postincrements, ignored results,
and trapping signed arithmetic are excluded from this early path.
Other architectures, portable base, O0 and size mode retain their
existing expansion.

The first experimental build still emitted a register copy because
the allocator treats the two-result PARALLEL as conflicting with
its address register. A post-reload peephole2 retargets the result
of AOS/SOS to the following MOVE destination when the old result
register is dead and the new accumulator is nonzero. The processor
evaluates the effective address before writing the AC result.
This permits AOS 1,(1) and SOS 1,(1), without changing the general
allocator. The first experiment also regressed -Os by one word;
the final implementation preserves the original size-mode path.

For `unsigned inc(unsigned *p) { return ++*p; }`, the v8 O2 body
contained five moves and one arithmetic instruction before POPJ.
The v9 body is `aos 1,(1)` followed by `popj 17,`. The decrement
case similarly uses SOS. Each saves five instruction words.

## Validation

The new semantic fixture gcc-pdp6-preinc-v9.c checks wraparound,
old-value postincrement/decrement, indexed accesses, a live
address after update, two updates with both distinct and identical
pointers, volatile access, packed byte increment, signed ordinary
increment, and neighboring-word preservation. The separate manual
test-gcc-pdp6-preinc-v9.py checks exact O2/Os output for inc/dec
and the postfix, volatile and byte guard paths. Both the new
structural test and the previous v8 pattern-cost test pass.
All 17 unaffected O0/O2/Os profile pairs in the focused comparison
are assembly-identical (all six architectures, excluding PDP-6 O2).
The existing -ftrapv path for a signed increment was also inspected:
v8 already emits AOS followed by MOVE; v9 removes the copy. The
new early lowering excludes signed trapping operations; overflow
trap semantics of the existing path have not been independently
validated here. The AOS/SOS cost comparison still has two unknown
old memory-only costs and no naturally rejected combinations.

Both private compilers pass 756/756 profiled semantic cells.
The archive audit verifies matching semantic oracle, runtime
library and timing model identities. Four cells change, with no
regression in any measured metric. Three cells save resident and
object words, and four save execution ticks.

| Metric | Baseline v8 | Candidate v9 | Saved |
| --- | ---: | ---: | ---: |
| Summed resident words | 838441 | 838401 | 40 |
| Logical ticks | 27678222959 | 27677857377 | 365582 |
| Summed object words | 396213 | 396173 | 40 |
| Instruction intervals | 3954671 | 3954615 | 56 |

The focused v9 native O2 fixture improves from 741 to 712
resident words, 216 to 187 object words, 194 to 149 instruction
intervals, and 1352073 to 1105890 logical ticks (18.2% fewer).
The v8 pattern fixture native O2 saves ten words and ten
intervals, and decreases ticks from 1758392 to 1705026.
The dynamic audit has 756 complete cells, 138 observed opcodes,
and zero unpriced intervals. Script ownership: 689 scripts,
zero issues. No new direct calibration samples were generated.

Evidence: HOME/tmp/gcc-pdp6-aos-v1.b3yRoivY.
Baseline cc1 SHA256:
488c35720622b6208373b752f8074bf465610456140175ba2016cf3bb45a9954
Candidate cc1 SHA256:
2e2fad5f3f7309400384e4c75c00e2be9234366e9fc77370e9c73aace9f0c8e7

Both builds contain the same preexisting, uncommitted native
subtraction/signed-division changes, excluded from the new GCC
commit. Clean-only validation, installation and the strict
deployment gate remain open. Next: remaining byte extraction
and store patterns, nonregister multiword costs, length-dependent
BLT, and source/assembler/runtime reachability. Existing compiler
correctness issues take priority over additional optimizations.
