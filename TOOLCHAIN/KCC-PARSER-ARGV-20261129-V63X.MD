# Native KCC v63x: proportional startup storage and parser driver pruning

Compiler b1aa41d, parent be17833; DAIMOS-testkit b3a2840.
See KCC-PARSER-BOOTSTRAP-20261129-V63W.MD and
KCC-RELOCATION-OPPORTUNITIES-20261129-V63Q.MD.

The parser-specific startup adapter validates counted SIXBIT arguments
before allocating exactly the sum of decoded lengths including NULs.
The static 17-entry argv pointer vector remains because the indirect
argument-file expander distinguishes initial static argv from heap
vectors. Keep the text live across main, then free it on return.
Failure returns 126. Successful EXEC replaces the process.
The 16-argument, 102-character limits remain unchanged.

The old 412-word character array is removed. Net static savings are
392 words; live text requires ceil(sum(length+1)/4) words plus heap
overhead. Typical short vectors save RAM; maximum-length invocation
may consume slightly more total RAM. No peak heap claim is made.
Phase-specific help replaces the obsolete integrated help (251 words).
Remove unused machine capability initialization, version metadata and
mixed-listing/debug storage (156 words). Preserve accepted switches
and CPU normalization. No stream format change.

| Phase | v63w | v63x | Delta |
| --- | ---: | ---: | ---: |
| KCC | 6300 | 6300 | 0 |
| KCPP | 33673 | 33673 | 0 |
| KPARSE | 62437 | 61638 | -799 |
| KGEN | 70450 | 70450 | 0 |
| KOPT | 29257 | 29257 | 0 |
| Total | 202117 | 201318 | -799 |

Static image plus BSS in 36-bit words. Other DXRs byte-identical.
Cost ratio 0.00. KPARSE remains 198 above hard static limit.

Validation: 132 four-stream comparisons; 12 generated PDP-6 programs;
80 integrated/split cases; both bootstrap variants on PDP-6; startup
fixture tests maximal/invalid vectors, allocation failure, writable
entries and returning main. Full native compiler run untested.
Evidence: HOME/tmp/kcc-parse-argv-v63x.2l36vH
(native-prune.log, phase-final.log, test.log, runtime-regression.log,
argv-test.log, stage.log, local.tar.gz).
Archive SHA256: d67ebf85505e395d9ef6f3f9e9d4a2fadd1488baff96091f9aadeb12015c98b0.
Staged only.
