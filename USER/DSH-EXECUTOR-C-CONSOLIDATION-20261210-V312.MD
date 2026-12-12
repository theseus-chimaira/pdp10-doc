# DSH executor C consolidation V312

Private experiment on the exact V311 image and V310 executor source.
No additional C-to-assembly conversion or new toolchain transforms.
Existing V300/V301 frame passes reused. No resource limit, grammar,
stack reserve, kernel or production source change.

Exact executor control6707 TEXT/5 DATA/19 BSS reproduced. Thirteen
candidate comparisons: prefix6732, assignment6708, READ6702,
pipeline6708, numeric6705, all6727, READ+numeric6700, release6697,
store6707, job6713, buffer6697, selected-trial6696, candidate6690.
Select common READ store loop (preserve untrimmed single destination,
trim/split multiple destinations and partial store failures), shared
EXIT/RETURN status masking, signed comparisons of native 18-bit word
addresses in argv release. No hosted pointer portability claim.
Larger abstraction variants rejected on size. Existing automatic
frame/fold passes: image10595->10578 (-17), TEXT10319->10302,
DATA276/BSS1638/heap reserve1422 unchanged. Initial13273->13256,
nominal deficit968 words to12KW. Actual mapped peak still13KW.

Existing V262 host snapshot and all4225 RUN/EXEC length pairs PASS.
Both V245 pressure cases11 PASS, BRK/VM13312, external live0, SP13132,
889 stable allocator returns, min lower free29, no invalid diagnostics.
Existing V238 READ regression38 checks PASS (37 individual PASS lines
plus harness), including multiple destinations, spaces, EOF, overflow,
file, pipe, raw and cooked input. Profile32 PASS then timeout at
bg-source-wait-00. Earlier intermittent WAIT failures also occurred in
other variants; causal attribution unresolved. Not full acceptance.
Independent exact replay SHA256
0910525acdfb63cc13201d34f83e1528afde0ca87e7e0ea95e7b8193ba5a104c.
No whole-shell timing or universal memory bound. Earlier V310 startup
DATA/swap/post-init reachability/refusal/full-depth/other-profile and
release qualification remain open. No new verifier or install/merge.
V303 source c6bb078f unchanged. Evidence HOME/tmp/
dsh-exec-c-20261210-v312.6QhiW7; research source, scripts, TSV and SQLite
in daimos-tools/research/p10super-v312/.
