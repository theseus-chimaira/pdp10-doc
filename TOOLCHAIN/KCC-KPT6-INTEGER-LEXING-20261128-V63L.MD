# Native KCC v63l: integer literal conversion in KCPP

Compiler 13e16f8, parent f3a9640. DAIMOS-testkit 12be87c;
PDP10-testkit 94420970.

KPT6 transports a decoded T_ICONST value, with its original spelling.
The payload is a one-octet kind (int, unsigned int, long, unsigned
long, long long, unsigned long long), one-octet deferred diagnostic
mask and five octets of value. Wide kinds append a five-octet high
word. The remainder is the raw spelling for the historical aligned
attribute grammar and diagnostic messages. Narrow values use 36
bits; wide values use high36:low35. No host-dependent pointers or
integer sizes cross this boundary. The reader validates the length,
kind, target word widths and absence of embedded NUL in the spelling.
Float and other token layouts are unchanged. KPT5 is incompatible.

The decoder in ccintlit-v63l.h is included in CCPP. Integrated KCC
and the split writer call the same function. The #if evaluator
shares its bounded arithmetic but retains its separate grammar
and preprocessing type policy. Ordinary small values use one
multiply; larger values use 18/17-bit partial products. All
intermediates fit in a native word. Overflow is detected at
36 bits for narrow values and 71 bits for wide values.

The previous hosted decimal path could miss single-word overflow
and the native wide path could wrap silently. The new converter
uses identical arithmetic in both builds. Explicit LL suffixes use
the actual 71-bit sign boundary rather than a single-word overflow
or sign check. The previous narrow int/long/unsigned selection
policy and requirement for an explicit wide suffix remain; this
is not a redesign of the language's integer type rules.

KPARSE binds the type and reports lexical errors only when the
token is consumed. KIR2 and KPCODEC are unchanged.

## Native static image plus BSS (36-bit words)

| Phase | v63k | v63l | Delta |
| --- | ---: | ---: | ---: |
| KCC | 6300 | 6300 | 0 |
| KCPP | 31674 | 32113 | +439 |
| KPARSE | 65030 | 64542 | -488 |
| KGEN | 73104 | 73104 | 0 |
| KOPT | 29074 | 29074 | 0 |
| Total | 205182 | 205133 | -49 |

KPARSE has 994 words below 65536, excluding load base and
dynamic memory. It has saved 1082 words since v63j. KGEN
remains 7568 words over 65536. The token payload retains
the original spelling so stream bytes increase despite the
reduction in static memory.

## Validation

- 1140 independent integer literal word and suffix-type checks.
- 11 diagnostic cases, five malformed record and two incompatible
  version rejections. Errors in ignored attributes remain deferred.
- 120 split-phase differential pairs, 116 identical assembly and
  112 identical KIR. Four changed outputs are the new signedness
  fixture, two targets and modes; four additional KIR differences
  are the wide-field fixture with unchanged assembly.
- 22 successful PDP-6 program runs. The new signedness fixture
  fails with exit 1 on v63k in both modes and passes on v63l.
- The production decoder itself was cross-compiled and executed
  on PDP-6: 22 input cases in each of two optimization modes,
  including overflow and 71-bit boundaries. This is not execution
  of the complete native compiler.
- Integrated/split phase identity gate: all 80 cases passed.
- 42994 converted tokens; KPT bytes 16300180 -> 16613678
  (about +1.92 percent). All five native DXRs build and link.

The extended differential was resumed after supplying the existing
PDP-6 floating conversion and software D arithmetic runtime
dependencies to its test harness. Completed comparisons and guest
runs were retained; no compiler changes were made between runs.

Evidence: HOME/tmp/kcc-lex-v63l.miG4br (native.log, phase.log,
test-complete.log, test-resumed.log, stage.log, local.tar.gz).
Differential evidence: HOME/tmp/kcc-lex-v63l.v7crtv72.
Direct native decoder evidence: HOME/tmp/kcc-lex-native-v63l.OQPcxk.
Archive SHA256:
e540c929fafbf6d82a5fe59e4300c97da7827589cda603d24fac02df4f07cae0.

Install KCPP and KPARSE together. The archive is staged only,
with the live bootstrap unchanged. Peak dynamic memory, native
compiler execution and performance measurements remain open.

## Next lexical redistribution

Character and string escape decoding share CCLEX's cchar routine.
Move the common character translation upstream, preserving wide
values, deferred warnings/errors and original quoted-identifier
semantics. KPARSE must still manage string-pool lifetime and type
binding. Avoid a second literal pool or oversized transport buffer.
