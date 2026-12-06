# GCC PDP-6 raw constant byte-pointer adjustment repair (v127)

2026-12-04. Task G2.2, pre-KL10 local byte-pointer output. The
repair supersedes the v126 private candidate. No production install.

## Correctness and cost

The raw constant adjustment and minus-one patterns now use an index
AC destination; reload must materialize memory operands before stack
adjustment. Constant-size emission replaces host string construction.
Positive counts retain IBP and SOJG, loading a full-word literal when
the immediate field is insufficient. Negative counts remain negative
in the saved loop counter, avoiding signed negation of the minimum.

For valid in-word P/S, S>0 and P+S<=36, a predecessor in the same word
has P'=P+S when P+2*S<=36. Otherwise P'=P mod S in the preceding word.
The emitted sequence computes this directly, using a bounded remainder
loop. The right half changes without borrowing into S/I/X. Invalid
pointer fields are outside this contract. The v126 reverse-search
candidate failed the raw address-space boundary checks on both AAP
and SIMH; the failure evidence is retained. The final implementation
does not search through IBP states. Positive raw IBP retains actual
Type166 carry at address wrap; do not infer later-CPU ADJBP equivalence
for that raw boundary. Ordinary defined C object arithmetic does not
cross the local address-space boundary.

| Path | Instruction words, tied/distinct | Saved stack words |
| --- | --- | ---: |
| Positive constant | 5/6 | 1 |
| Negative one | 19/20 | 2 |
| Other negative constant | 24/25 | 3 |

Count and POINT data literals are additional words, subject to literal
pool deduplication. The negative path trades some fixed code words for
bounded emission, correct predecessor calculation and termination in
the valid P/S domain. No extra permanent writable storage or runtime
helper. Negative code size no longer depends on adjustment magnitude.
Length attributes match emitted instruction counts, including copy
prefixes. The direct negative calculation preserves nonzero I/X
fields; it does not dereference the pointer being adjusted.

## Validation and source rebase

Fresh private build succeeded. Actual generated templates instantiated
in compact assembly fixtures: 1629/1629 cases each on AAP and SIMH.
All 666 valid in-word P/S combinations at -1 and -5, canonical size
and position variations, raw boundaries, full-width positive count,
scratch and stack preservation, and stack-relative source copy are
included. The independent oracle uses coordinate division/remainder
for negative adjustment and actual native IBP carry semantics for
positive raw wrap. Existing byte-pointer C torture regression passes
12/12 base/native166 AAP/SIMH O0/O2/Os cells. That C guard does not
instantiate the repaired negative raw pattern. Actual C reachability
and reload witness remain unestablished; do not describe the direct
template test as a complete compiler lowering replay.

G1 regenerated from v127: 575 stable definition IDs, 570 generated
rows, 64 actual initialized profiles identical to v119. Exactly two
MD definitions changed; the other 573 match modulo source-line names.
Generated insn-codes.h and insn-emit.c are byte-identical to v119.
The removed memory alternatives reduce the candidate domain to 582
paths (393 static, 189 dynamic). G2.2 is now 96/119 dynamic roots and
150/189 dynamic paths mapped; 543/582 total mapped. Seventeen repair
mnemonic spellings encode correctly, including one additional CAIG.
Rebase generations byte-identical. Older V122-V125 source and execution
ledgers are preserved: old execution evidence is not a replay on v127.

## Evidence

Tools in pdp10-testkit/tools: test-gcc-pdp6-adjbp-v127.py and
rebase-gcc-pdp6-md-v127.py. Manifests in pdp10-testkit/manifests:

* PDP6-GCC-MD-INVENTORY-20261204-V127.json
* PDP6-GCC-MD-REBASE-20261204-V127.json
* PDP6-GCC-ADJBP-REPLAY-20261204-V127.json

Rebase SHA256:
82900972527936e5aca9e7d3e65443c1c81d7185fc65bf53e5c983709a9c1f5e.
Private cc1 SHA256:
e7a233f8742de2b3317dfe70b7b529103d96db32a026f746c96027f85909cb08.
Private evidence: HOME/tmp/gcc-task-g2-v127.ulMUZtgB.
Failed predecessor: HOME/tmp/gcc-task-g2-v126.ShCr7Qvw.
Ownership audit: 767 scripts, zero issues.
G2.2/G2.3 and G3-G7 remain open. No assembler, emulator or DAIMOS
source change, no production installation. source_complete=false,
deployment_ready=false.
