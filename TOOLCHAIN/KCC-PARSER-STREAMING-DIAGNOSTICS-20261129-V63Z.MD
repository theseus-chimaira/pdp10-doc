# Native KCC v63z: streaming parser diagnostics

Compiler 66ffcf9, parent c88a0d3; DAIMOS-testkit 1d84bba.
KPARSE emits diagnostics directly to its FILE stream, preserving
compiler-specific substitutions, prefixes, severity counters,
integer/string formatting and stdout/stderr routing. The old
unbounded writes into a fixed 2000-character message buffer are
eliminated in KPARSE; other phases retain their previous formatter.
No KPTA, KIR3 or KPCODED change.

Static image plus BSS (36-bit words):
KCC 6300, KCPP 33673, KPARSE 60462, KGEN 70450, KOPT 29257.
KPARSE delta -940, cumulative since v63t -4057; all four other
DXRs byte-identical. Cost ratio 0.00. KPARSE has 5074 words
headroom within 64K and is 978 below the hard static limit.
The 57344-word soft limit remains 3118 words away.

Validation: 132 four-stream byte-identities, 12 generated PDP-6
programs, 80 integrated/split cases. Native diagnostic fixture
and host oracle match bounded messages, and the candidate emits
a 3500-character message successfully. The first native oracle
contained an unescaped trigraph; the generated string was fixed
and the native comparison passed. Three prior build notes remain.
Mock syscalls, not a complete native DAIMOS compiler invocation.
No actual peak heap/stack or timing measurement.

Evidence: HOME/tmp/kcc-parse-diag-v63z.JdKgSY
(native-accepted.log, test.log, phase.log, diag-final.log, stage.log).
Native test: HOME/tmp/kcc-parse-diag-test-v63z.e921ob34.
Archive local.tar.gz in build directory, SHA256:
b31d040b78e1b1d73d1b8831faacf74f89d805ede8541f8fb6259227b2afc4ad.
Staged only; installed bootstrap unchanged.

## Further KPARSE-to-KCPP candidates

The requested 5000-word static headroom milestone is reached.
Additional capacity would help forthcoming KGEN-to-KPARSE work.
The main remaining lexical candidate is shared escape decoding:
reuse PPIFCHAR's existing KCPP machinery, not a duplicate decoder.
Preprocessing character constants have different error, width and
accumulation semantics; retain separate wrappers and test them.
A compact common deferred lexical diagnostic mechanism could also
serve integer/float/attribute diagnostics already replayed in
KPARSE. Preserve error ordering, source locations and ignored-token
semantics. No measured net savings yet.

C++ attribute skipping (previous gross 38 words) may reuse the
existing bracket state in KCPP's GNU scanner. Preserve adjacency
and an attribute barrier for string concatenation; distinguish
ordinary array subscripts. Quoted identifier normalization
(previous gross 106 words) is worthwhile only with shared escape
decoding. Builtin spelling classification alone has limited
potential; binding __func__ and va_list remains semantic.
String concatenation/encoding should be attempted only after a
shared decoder and cheap diagnostic transport are demonstrated.
The existing literal pool is live parser storage, not freely
relocatable. Do not remove consumer-side wire validation or
transfer scoped symbol/type binding to KCPP.

Previous rejected literal experiments remain documented in
KCC-KPT7-COMPACT-INTEGER-20261128-V63M.MD. The approval threshold
near 0.5 added KCPP words per removed KPARSE word still applies.
