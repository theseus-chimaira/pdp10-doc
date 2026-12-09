# DSH: typed eight-word AST nodes (v33)

This dated report records its own revision and test scope, not the current
DSH status. Current state: DSH.MD. Open implementation work: DAIMOS TODO_USERSPACE.MD.

P1.3 first typed-node experiment. IF's extra child and SIMPLE's flags
occupy a union word. Left/right and redirect/argument fields remain
unchanged. Initialization depends on node type and the function-clone
walk visits the third child only for IF. No changed grammar or limits.
The eight-word native stride allows shift-based indexed access.

A six-word trial shared three child/redirect/flag fields, but the
non-power-of-two stride and typed traversal grew code and the overlay
window. It was rejected after comparison, not because of a compiler
fault. A suspected wrong accumulator use in MULI output was resolved:
MULI returns a pair. The isolated six-word indexing regression in
 daimos-testkit/tests/validation/daimos-gcc-even-node-stride-20261207-v33.sh
passes GCC v248 and v258 on SIMH/AAP. DSH builds use v248 only.

| Minimal chained overlay | Initial words |
|---|---:|
| v32 nine-word nodes | 12755 |
| Six-word trial | 12960 |
| Eight-word trial, old window | 12732 |
| v33 eight-word nodes | 12692 |

Parser payload 2016 -> 1977, window 2020 -> 1980. Primary bundle
2433 -> 2394, optional 434 unchanged, combined 2828 words.
Initial rounded VM remains 13312. Matched 33-probe expansion workloads
both pass CLEAN: peak VM 14336 both, parent exact BRK 14059 -> 14040
(-19), including the same 426-word optional window. Max SP 12805 both.
Separate/in-place parser 493 comparisons each host/SIMH/AAP PASS;
AST host ownership, expansion, grammar and direct parser PASS.
V33 AST guest 23/23, matched v32/v33 33/33 each. Standard initial
14073, monolithic minimal 12675, GCC link PASS.

New extended nested SOURCE test exposed an existing stack overflow in
both v32 and v33: SP reaches 13329, crossing initial end 13312;
process exits after first successful function call. Both fail second
repeat. This is not a regression from the eight-word node layout.
V34 addresses these retained SOURCE stack frames; do not treat v33 as
fully accepted for nested operation. No new compiler or assembler
fault, install or commit. Stack limit unchanged. Full worst-case and
pipeline/full-GCC boot gates remain open.

Evidence under HOME/tmp:

    dsh-typed-node-v33.o56Ptm (source, trials, final, observer)
    dsh-inplace-ast-test-v22.HmdGz7
    edcore-dsh-live-v4-kcc-off.OxnRfT (23/23 AST)
    edcore-dsh-live-v4-kcc-off.E4ykg6 (v32 expansion)
    edcore-dsh-live-v4-kcc-off.y6XNgi (v33 expansion)
    edcore-dsh-live-v4-kcc-off.0cIoKc (v32 stack failure)
    edcore-dsh-live-v4-kcc-off.rh3ORc (v33 stack failure)

User clarified that physical/simulated tape movement is not required.
The acceptance is no overlay load after interactive startup within the
same process, with new workers accounted separately. V33 expansion
trace passes the automatic v34 no-reload checker; extended test needs
the SOURCE stack fix.
