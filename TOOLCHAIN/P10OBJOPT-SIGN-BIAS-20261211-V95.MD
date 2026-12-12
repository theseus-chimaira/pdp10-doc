# P10OBJOPT sign-bias comparisons V95

2026-12-11. Operator retires the 10 KW DSH TEXT/image guide. Separate
peak logical VM limit <=12288 remains unchanged, with all admitted
functionality, resource limits and stack reserve. Active TODO_USERSPACE
and DSH_DESIGN updated; historical size measurements preserved.
Optimize resident/peak RAM and execution cost, not a TEXT threshold.

Four manually reviewed alternatives in exact V94 ordinary-C execution
source. Unsigned zero tests: sign-biased x >= signed_min+1, or x >
signed_min, iff original full-width unsigned x != 0. Replace compare
and JRST by JUMPE on unmodified original operand; keep biased registers
where subsequent loop comparisons use them. Sites in build_view and
wait_inner_pipeline cancellation/reap loops. Reap also loses one
unique automatic literal. Bounded argument-count loop in
expand_node_argv: LDB POINT 5 yields 0..31, upper bound030 checked,
AC13 incremented from zero once per iteration, AC12/13 preserved by
ordinary C calls. Use CAILE and JUMPE on unbiased count and remove
counter bias. No general signedness inference or new verifier/Policy.
One execution source reassembled byte-identical. All16 combinations
scored, all41 folding words retained; unique minimum applies all four.
Reference/all/selected actual images10264/10257/10257, BSS933.
Net seven words (six instruction words and one literal), no added
helpers, stack storage or control transfers. DXRCHECK/layout3/3 PASS.
Reference DXR/map byte-identical to V94. Selected SHA256
00c565053903490f1d329124ce2170724ca8362afbcb9239b09807dfa5d61e5e.
Frozen V363 96K GCC guest profile56/56 PASS, orderly halt; PS12288
logical words, not high-water or execution-time measurement. No direct
site coverage, depth/swap/peak regression or production qualification.
Paired sign bias for unconstrained full-width operands not removed.
KCORE unchanged, MRES secondary. No production installation or Policy
change. All8258 V94 hashes verified. Research p10super-p10fold-
20261211-v95 contains source patch, review, scores, selected plans,
guest logs and cumulative SQLite. Existing testkit reused.
