# DSH parser C consolidation V311

Private experiment on the V310 image and V303 source. No additional
C-to-assembly conversion or new toolchain transform. Existing V300/V301
frame passes reused. No grammar, resource limit, stack reserve, kernel
or production source change.

Cache admitted keyword ID in the parser cursor, including synthetic
separator handling (zero keyword during separator, recompute on restored
lookahead). Use bit zero of the existing stop set for right parenthesis.
Combine named FOR, DEF and CASE parser paths, retaining reservation and
error order, mandatory delimiters, and independent CASE arm recursion.
Exact base DOBJ reproduced. Candidate TEXT sizes:

| Variant | TEXT |
| --- | ---: |
| Base |1252|
| Keyword cache |1243|
| Shared closing helper |1255|
| Named consolidation |1218|
| Shared finish |1260|
| Stop test |1252|
| Combined extra helpers |1221|
| Named + cache |1209|
| Named + stop |1218|
| Named + finish |1227|
| Named + closing |1221|
| Named + cache + stop (selected) |1205|

Five expansion size comparisons: base304, numeric303, quotes300,
digit304, combined299. Not selected or runtime qualified.
After existing frame/fold passes, actual image10633->10595 (-38),
TEXT10357->10319, DATA276/BSS1638/heap reserve1422 unchanged.
Nominal initial13311->13273, remaining985 to12KW before rounding.
The parser entry local frame increases one word. Both V245 cases11 PASS,
BRK13312/external live0/VM13312/SP13132,889 stable returns, minimum lower
free29, no invalid observer diagnostics. Actual mapped peak still13KW;
1024 mapped words remain. No claimed additional mapped RAM saving.

Existing V242 oracle: 168550 cases,33131 parsed,60056 relocated subtrees,
365693 negative checks PASS. V311 profile57 PASS (79 native checks in
all), BRK/VM13312/SP12851. Earlier WAIT timeout did not recur; no causal
claim. Exact independent replay SHA256
3fed4638c422366d9523f8409b10ca3cd3838d6ebef4dc1a64447dcb406d9ced.
No whole-shell timing or universal memory bound. V310 startup DATA,
swap, post-init reachability, allocation-refusal, full-depth and other
profile qualifications still open. No new verifier or install/merge.
V303 source c6bb078f unchanged. Evidence HOME/tmp/
dsh-parser-c-20261210-v311.93in2T; research scripts, source snapshots,
input hashes, TSV and SQLite in daimos-tools/research/p10super-v311/.
