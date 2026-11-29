# Native KCC v63w: parser bootstrap specialization

Compiler be17833, parent 46a2437; DAIMOS-testkit 717fb46.
See KCC-PARSER-TABLE-COMPACTION-20261129-V63V.MD and
KCC-RELOCATION-OPPORTUNITIES-20261129-V63Q.MD.

KPARSE now links its own bootstrap runtime variant. The unused
puts, ungetc, fread, fseek, rewind, clearerr, printf, ctime
and clock entry points and stream pushback state are omitted.
The other phases retain the full runtime. Binary token/KIR
streams and ASCII7/S6REC text argument files remain supported.
Host and native build recipes select the parser runtime; the
bootstrap archive includes the specialized object.

## Native static DXR image plus BSS (36-bit words)

| Phase | v63v | v63w | Delta |
| --- | ---: | ---: | ---: |
| KCC | 6300 | 6300 | 0 |
| KCPP | 33673 | 33673 | 0 |
| KPARSE | 62869 | 62437 | -432 |
| KGEN | 70450 | 70450 | 0 |
| KOPT | 29257 | 29257 | 0 |
| Total | 202549 | 202117 | -432 |

All four unaffected DXRs are byte-identical. KPTA, KIR3 and
KPCODED are unchanged. Cumulative parser reduction since v63t:
2082 words; zero KCPP growth; cost ratio 0.00.

Static headroom within 64K is 3099 words. Further reductions:
997 to hard static limit 61440; 1901 to approximately 5000
words headroom (60536); 5093 to soft static target 57344.

## Validation

- All five native DXRs build and link.
- Both actual native bootstrap assembly variants pass the PDP-6
  runtime fixture with mock syscalls, covering binary ninth-bit
  bytes, NUL, EOF, partial word flush, ASCII7 and S6REC text,
  diagnostics, counted SIXBIT startup arguments and invalid counts.
- Repeatable test: daimos-testkit/tests/validation/kcc-parse-runtime-v63w/run-v63w.sh.
- Test fixture include path and strchr prototype were corrected
  during development; both final variants pass.
- Full native compiler invocation under DAIMOS, native guest
  self-build, stack/heap peak and timing remain unmeasured.

Build evidence: HOME/tmp/kcc-parse-runtime-v63w.x0Z4XW.
Repeatable test evidence: HOME/tmp/kcc-parse-runtime-test-v63w.EDRWYz.
Staged archive: local.tar.gz in the build evidence directory.
SHA256: b88eed764ad3b54a86befea6757df5e71a52905b1079e9450dcee8ce5528cce7.
Not installed over the existing bootstrap while KPARSE remains
above the hard static limit.

## Remaining work

Prioritize parser-only reductions and KPARSE-to-KCPP relocation.
Do not reduce supported argument-file or compiler functionality.
Do not treat moving fixed storage to the heap as a working-set
saving. An allocation proportional to actual input may reduce
both static size and typical memory use; measure worst-case
cost separately. Earlier literal relocation experiments had
unacceptable KCPP growth; revisit only with a materially
different design. KGEN/KOPT changes remain deferred.
