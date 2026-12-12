# DSH startup code lifetime V313/V314

Private minimal non-PURE experiment on V312. Existing C compiler,
assembler, linker and frame optimizers reused; no handwritten native
code, kernel or resource limit changes. These are not installed builds.

V313 separates the worker receive/validate phase from its resident
execution wrapper. PIPE140 keeps argument vectors in the wrapper;
IR62 returns the admitted body before execution. Ordinary startup
releases the receive region without executing it. Decoder frames
unwind before reclaim. Nine compiler-generated receive routines,
622 explicit words, are placed immediately before the V305 initializer
in DATA. DAS's implicit literal pool remains resident. Five persistent
DATA words originally intervened; final layout keeps them outside the
region. Image10612 (+34 vs V312), BSS1016, fixed reserve800, reclaim
622+270, initial12668 (-588). Existing native V245 cases11 PASS each,
BRK/VM13312, external live0, SP13132,890 allocator returns, min lower
free29, no invalid diagnostics. Profile57 PASS, SP12846. Exact replay
SHA256 5c84847727f90ccbd73d246b9c819d809aa7980b5a849abd1b41104017cea20d.

V314 adds the one-time login continuation and its private helpers
and explicit literals,188 words; prompt and basic editor remain in
TEXT. Ordinary shells release receive code before profiles; workers
skip login and release its region before receiving. Login region is
released only after profiles return or when login is not needed.
Image10623 (+11), BSS828, reserve612, reclaim622+188+270, initial12491
(-177 vs V313). Total post-start heap reserve1692 unchanged.
Both V245 cases11 PASS, BRK/VM13312, external live0, SP13132,891 stable
returns, min lower free29. Profile57 PASS, SP12846. No invalid observer
diagnostics. Exact replay SHA256
0b3a0f4c6c3536491d43669282b00eee003d38855ec4625fae5737a2dce91af9.
158 native checks across the two candidates, 79 each.

Nominal initial deficit203 to12KW; actual mapped peak still13KW.
No claim of a universal 12KW bound. Existing observers, fixtures,
and automatic frame passes reused. No new verifier. DATA execution,
mutable private image swap behavior, post-init reachability and
remaining full-depth, refusal, other-profile and release qualification
still open; establish existing Policy coverage before integration.
V303 source c6bb078f unchanged; no install or merge.

Research sources, scripts, TSV and SQLite evidence in
daimos-tools/research/p10super-v313-v314/.
Evidence HOME/tmp/dsh-worker-reclaim-20261210-v313.rct7bL/layout-v313b
and HOME/tmp/dsh-login-reclaim-20261210-v314.zYjKjh.
