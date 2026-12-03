# GCC PDP-6 execution-price adapter v11: wide memory operands

GCC commit 4995c495; testkit commit 5068fe18. Follows v10.

Ordinary aligned local DI/DF memory operands use two independent
word prices with the v7 effective-address overlap model. The second
address uses Y+1 target word, as in the %Z output modifier, rather
than UNITS_PER_WORD storage units. Direct integer AC addresses,
wrap, indirect and volatile forms are excluded. Wide ADD/SUB use
the direct memory arithmetic price when offsettable; materialized
operands use pair load prices. Positive small ADD constants use
the low-limb immediate sequence; larger literals use two core
arithmetic operands. MUL and runtime DIV/MOD admit ordinary memory
and supported constants through a materialization estimate. Small
negative constants retain the existing fallback. The DI/DF memory
move hook includes two word transfers. These are conservative
sequence estimates, not exact dynamic instruction simulations.

The initial pricing-only experiment passed 772 semantic cells
but regressed the new O1 fixture by nine resident/object words
and 47895 ticks. CSE preferred a materialized register pair to
the equivalent memory arithmetic without accounting for eliminated
loads. The early ADD/SUB expander used a strict offsettable test
before allocation, which rejects pseudos. The revised expansion
retains supported nonstrict offsettable references or materializes
only the address. A post-reload peephole folds adjacent word loads
into ADD/SUB when the pair is dead, the memory addresses are adjacent,
the result and temporary registers do not interfere with the address,
and the final DI memory constraint is satisfied. Volatile sources
are excluded. The O1 regression is eliminated; O2 now folds ordinary
direct and simple register-indexed sources. The indexed-displacement
case still needs investigation of the offsettable reload constraint.
The size mode and other CPU profiles retain prior behavior.

The registered gcc-pdp6-wide-memory-v11.c fixture checks memory
ADD/SUB/MUL/DIV/MOD, direct and indexed sources, constants, DI and
DF pair loads/stores and adjacent-object preservation. The initial
debugger observer confirmed 24 natural supported constant ADD cost
calls; the ordinary arithmetic in that first O2 build used register
pairs. No comprehensive direct diagnostic matrix for the new memory
price helpers has been completed. The final focused assembly confirms
four two-load folds. Eleven unaffected O2/Os profile comparisons are
identical across the six CPU profiles.

Both baseline and final candidate pass 772/772 profiled AAP semantic
cells. The paired archive audit confirms matching oracle, runtime
and timing model identities. One cell improves, none regress.

| Metric | Baseline v10 | Final v11 |
| --- | ---: | ---: |
| Resident words | 854053 | 854045 |
| Object words | 402009 | 402001 |
| Logical ticks | 27721807472 | 27721765624 |
| Instruction intervals | 3960366 | 3960358 |

Focused O2 fixture: 1087 to 1079 resident words, 385 to 377
object words, 2716913 to 2675065 ticks, 384 to 376 intervals.
Dynamic coverage: 772 complete cells, 138 opcodes, zero unpriced
intervals. No new direct calibration samples. Existing script
ownership audit passes (690 scripts, zero issues).

Evidence: HOME/tmp/gcc-pdp6-wide-v11.JKQtxwzS.
Baseline cc1 SHA256:
7dabc402e15cab09bc6973e1170cce30e173fee6ac3c1b8f5571836506df41dc
Final candidate cc1 SHA256:
c1ca49858d02382354bc5e8dfbe19a8034d6c54e58d85796002676b0146f5f32

Private builds share the preexisting native arithmetic correctness
edits; those are not staged in the v11 commit. Clean-only validation
and installation remain open. Other unresolved domains include
wide negation, small negative constants, complex memory operands,
BLT length prices, byte metadata and indirect forms, exceptional
instruction cases, source/assembler/runtime reachability, and
natural optimizer consumption of all new estimates. Strict deployment
gate remains open. Continue PDP-6 before KA10.
