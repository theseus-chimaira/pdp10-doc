# P10OBJOPT shared frame variants V88

2026-12-11. Reuse existing V300/V301 closed ordinary native71 C
source passes, not a new verification scheme or generic assembler
rewriter. DSH remains primary. Fixed KCORE is a mature reference;
V37 retires the size-only campaign. MRES remains secondary. No
transformation of kernel, MRES, arbitrary handwritten assembly or
Libgcc. Source provenance from V81 GCC build commands and V82 exact
binding. Initial scanner used a literal ABI prefix without accepting
leading tabs; corrected to the existing first-line strip rule before
interpreting results. Eleven eligible DSH sources: no remaining
complete matching V300/V301 pairs. Existing DSH V73 unchanged.

17 native domains: exact source reassembly of every transformed input;
no change to application C. Enumerate six coherent family choices
(reference, large exit, large both, small, exit+small, both+small),
using existing helper generators and actual exact min1 fold selection.
Each family is a complete linked alternative, not independent per-object
choices; helpers are charged in full. 102 DXRCHECK PASS, all17 baseline
DXR hashes match V81 retained reference. BSS unchanged in all variants.
13 domains improve; four retain original (configctl/dtfsprobe/tsfsprobe/
xargs). MOUNTALL selects small on tie with exit+small; LOGDRAIN
exit+small; SED large-both. No aggregate double-counting between
current and optimized variants of the same program.

| Selected V81 variants | V81 image | V88 image | Gain | BSS |
| --- | ---: | ---: | ---: | ---: |
| MAKE |8759|8584|175|903|
| DLINK |5300|5133|167|73|
| DARC |2155|2119|36|557|
| OBJDUMP |2637|2593|44|45|

All four select both large and small frames; includes all helper words
and literal/relocation changes, exact folding losses where applicable.
No stack geometry changes expected under existing V300/V301 contract;
shared helper transfers add dynamic instruction cost. No new whole-tool
execution, timing or peak RAM qualification. Not an installation-ready
rewrite of arbitrary assembly. Existing V132 independent ABI caller
V300/V301 regression reused:16 SIMH/AAP runs PASS. Actual transformed
V88 DOBJ parser with the actual two helper sources passes existing V68
fixture on PDP6/KA10, reference/shared4/4 PASS. Native driver in
daimos-testkit/tests/experiments/daimos-p10objopt-frames-20261211-v88.sh.

Research p10super-p10fold-20261211-v88: census, coherent variants,
selected lists/plans, logs, hashes, cumulative SQLite integrity ok.
V87 hashes verified. Existing P10OBJOPT C binary unchanged; Python
source preparation reuses V300/V301. Next examine unused helper
shapes and frame descriptor sharing, and residual DSH epilogue forms.
No production changes, new Policy, install or merge.
