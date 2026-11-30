# KCC function instrumentation v66f (2026-12-01)

Compiler 839e49f; testkit dc10d1b1.

## Contract

GNU -finstrument-functions is opt-in; -fno-instrument-functions disables
it. Declaration-level no_instrument_function (including the GNU
double-underscore spelling) excludes functions. The parser transports
the decision on each N_FUNCTION through KIR9, rejecting older KIR
streams rather than silently dropping instrumentation. KPCODED remains
unchanged. The native driver forwards the options.

Normal local PDP-10 GAS C ABI: __cpfn at entry, __cpfx at exit, AC1
contains the function address, AC2 contains 01100,,return-PC (matching
GCC's local return-address representation). Entry precedes private
argument restacking; exit follows local frame teardown and precedes
private argument shim removal. Both calls preserve AC1-AC4, including
wide and aggregate results. Four transient stack words plus PUSHJ
return word are required. Tail transfers are suppressed in instrumented
functions only. Callbacks are excluded by attribute, not automatically
by name. No extended-addressing or non-C ABI support is claimed.

## Verification

Unmodified eeprof-1.c: KCC 22/22, GCC 44/44, with the required compile
option. GCC compiler unchanged. New ABI fixture 22/22, split pipeline
24/24, including independent assembly caller and callbacks destroying
AC0-AC7, exact function/caller addresses, disabled option and old
stream rejection. 82 integrated/split identities pass. Existing 392
policy assemblies and statuses identical (244 pass, 148 fail).
Historical ledger: KCC 258, GCC 2236; no unsupported reclassification.

Native image+BSS words: KCC/KCPP 35448 (+141), KPARSE 62949 (+92),
KGEN 60765 (+90), KOPT 29882 (+1). All DXRs validate. Native guest
execution, dynamic peak RAM and 64K fit remain unverified.

Isolated install only; shared installation unchanged.
Evidence: $HOME/tmp/kcc-instrument-v66f.j44UOYkJ.
Compiler SHA256 bf373099bf5ab92b644dc162fe709bec1d6196999f553f80c8ba54f7a338906c.
local.tar.gz SHA256 60f5004220f9de1fc967d40ca48101542b94e8c6bcc36059162f1e6705f542e9.
Manifest: pdp10-testkit/manifests/PDP10-PROFILING-REPLAY-20261201-v66f.tsv.
