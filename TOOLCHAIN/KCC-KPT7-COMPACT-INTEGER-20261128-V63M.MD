# Native KCC v63m: compact integer transport and quoted identifiers

Compiler 5ed7eff, parent 13e16f8. DAIMOS-testkit f290ec8;
PDP10-testkit a5aaf904.

KPT7 changes the integer payload: kind, diagnostic mask, one-octet
historical aligned() prefix (0..79), five octets of value and, for
wide kinds, five octets of high word. Original spelling is appended
only for bad hex/binary diagnostics that require it. The parser
reads the alignment prefix without repeating the old prefix parser.
The prefix grammar is intentionally distinct from the ordinary
integer grammar. The reader validates lengths, kind, alignment
range, target word widths and conditional spelling.

The split reader now leaves quoted identifiers uninterned, exactly
as the integrated preprocessor does. CCLEX normalizes the escaped
identifier before looking it up. Previously the split reader could
intern the raw spelling and bypass the normal quoted-identifier
path. The focused fixture rejects on v63l and passes on v63m in
both optimization modes.

KPT6 and KPT7 are incompatible; install KCPP and KPARSE together.
KIR2 and KPCODEC are unchanged.

## Static native DXR image plus BSS (36-bit words)

| Phase | v63l | v63m | Delta |
| --- | ---: | ---: | ---: |
| KCC | 6300 | 6300 | 0 |
| KCPP | 32113 | 32198 | +85 |
| KPARSE | 64542 | 64508 | -34 |
| KGEN | 73104 | 73104 | 0 |
| KOPT | 29074 | 29074 | 0 |
| Total | 205133 | 205184 | +51 |

KPARSE is 1028 words below 65536; KGEN is 7568 words above.
Load base, kernel reservation, heap and stack are excluded.

## Validation

- 104 differential pairs: all KIR and assembly files identical.
- Eight ordinary and two quoted-identifier PDP-6 program executions.
- 23 independent integer/alignment payload checks; five malformed
  records, two incompatible versions and two spelling diagnostics.
- Integrated/split identity gate: all 80 cases passed.
- 40310 converted integer records; KPT bytes 16421990 -> 16371188.
- All five native DXRs build and link.

Evidence: HOME/tmp/kcc-lex-v63m.tSMsGj (native-accepted.log,
test-accepted.log, phase-accepted.log, stage.log, local.tar.gz).
Differential evidence: HOME/tmp/kcc-lex-align-v63m.uzkf9qky.
Archive SHA256:
9b753b90c2256b487bc13fe8b71997aed82f9002c857c37224e1e3a4fb1055fe.

## Rejected escape-decoder relocation

Several implementations moved character/string decoding and quoted
identifier normalization to KCPP. The event encoding and fixed-width
runs with compact diagnostic codes failed to reduce KPARSE. A
fixed-width version with transported diagnostic text saved 52 words
in KPARSE but grew KCPP by 1113 words in its final measured build.
It also expanded repeated diagnostic messages enough to threaten the
16-bit record-length limit. The bounded compact-code version increased
KPARSE by 103 words. The underlying decoding was exercised on PDP-6
and the value/diagnostic tests passed, but the memory tradeoff did not
justify accepting the larger interface. No character or string
transport change remains in the accepted compiler. Experimental
diffs, test sources and evidence remain under the versioned TMPDIR
directory above, not in the live source tree.

Future relocation work should prioritize function-level dependency
measurement, semantic summaries, and independent finalized backend
operations rather than repeat the same literal transport design.

The installed bootstrap remains unchanged. Full native compiler
execution and peak dynamic RAM remain unmeasured.
