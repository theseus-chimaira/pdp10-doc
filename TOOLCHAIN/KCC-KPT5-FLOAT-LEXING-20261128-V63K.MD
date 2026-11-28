# Native KCC v63k: floating literal conversion in KCPP

Compiler f3a9640, parent c406165. DAIMOS-testkit 4bf55d5;
PDP10-testkit 26fcde08.

KPT5 transports canonical floating literal images instead of raw
floating spellings. All other token and location record layouts
remain unchanged. A T_FCONST payload is 13 octets: suffix type
(double, float, long double), deferred diagnostic code, hex flag,
then two target 36-bit words, five octets each, high octet first.
The reader checks payload length, enum ranges and the unused high
bits of each word. KPT4 and KPT5 are not interchangeable.

KCPP and integrated KCC share the exact positive literal conversion
in ccfloatlit-v63k.h. The common rounding implementation in
ccfppack-v63k.h is also used by CCEVAL. No TYPE pointers or host
floating values cross the stream. KPARSE binds the suffix type and
reports any deferred error when the token is consumed. In particular
ignored attributes do not acquire new diagnostics. The strict C89
hexadecimal-literal restriction remains at the consuming lexer.
The native build explicitly compiles CCLEX-PARSE with the phase
define, rather than linking the integrated lexer.

KIR2 and KPCODEC are unchanged. Install KCPP and KPARSE together.

## Native static image plus BSS (36-bit words)

| Phase | v63j | v63k | Delta |
| --- | ---: | ---: | ---: |
| KCC | 6300 | 6300 | 0 |
| KCPP | 30523 | 31674 | +1151 |
| KPARSE | 65624 | 65030 | -594 |
| KGEN | 73104 | 73104 | 0 |
| KOPT | 29074 | 29074 | 0 |
| Total | 204625 | 205182 | +557 |

KPARSE is 506 words below 65536, excluding load base and dynamic
memory. KGEN remains 7568 words above 65536. The rounding core
must remain available to CCEVAL for constant-expression evaluation,
so this redistribution increases total static size. KCPP still
has ample static capacity. No peak dynamic RAM or speed measurements.

## Validation

- 108 baseline/candidate assembly comparisons, all byte-identical.
- All 108 KIR2 files byte-identical (PDP-6/KI10, both optimization
  modes; compiler source units and floating-point regressions).
- 205 independent rational-oracle floating literal images passed.
- Five diagnostic cases, including ignored attribute and strict
  C89; six malformed records and two incompatible versions rejected.
- Two successful PDP-6 program executions of the new macro/literal
  fixture, optimized and unoptimized.
- Integrated/split phase identity gate: all 80 cases passed.
- 274 converted tokens in the differential corpus; KPT byte totals
  15925882 -> 15925378. All five native DXRs build and link.

Evidence: HOME/tmp/kcc-lex-v63k.hYf1CP (native-final.log,
test-final.log, phase.log, stage.log, local.tar.gz).
Differential evidence: HOME/tmp/kcc-lex-v63k.r_6iv2a1.
Archive SHA256:
88089cc2712d756ab59e52746e077ced971197050e9abebe99b0e7a44951476e.

The archive is staged only. Native compiler execution and installed
bootstrap acceptance remain outstanding.

## Next lexical redistribution

Integer decoding is the next major candidate. Keep exact suffix and
wide-word semantics, deferred diagnostics and the raw spelling needed
for GNU attribute alignment parsing. Character escape decoding is
shared with strings and quoted identifiers; the parser still owns
literal-pool lifetime, adjacent-string concatenation and type binding.
Do not duplicate parser symbol tables in KCPP.
