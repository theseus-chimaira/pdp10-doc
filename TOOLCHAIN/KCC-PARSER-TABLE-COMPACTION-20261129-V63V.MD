# Native KCC v63v: compact parser diagnostic table

Compiler 46a2437, parent 854c417; DAIMOS-testkit 3b4a08d.
See KCC-PARSER-PRUNING-20261129-V63U.MD and the current
KCC-RELOCATION-OPPORTUNITIES-20261129-V63Q.MD policy.

The non-debug KPARSE build stores token/node names as one
NUL-separated character array derived from CCTOKS.H.
Diagnostics walk this array instead of indexing a pointer
table. There is no change in the names or out-of-range
fallback. No additional processing occurs on the normal
parse path; rare diagnostic lookup is linear. Debug,
integrated, CORE and backend builds retain the original table.

KPARSE accepts exact cooked-token input paths, never the
source-file .c fallback. Eliminate the unused construction
of this fallback pathname while retaining module filename
parsing and the input length limit. The unused
tischarpointer routine is excluded from KPARSE.

## Native static DXR image plus BSS (36-bit words)

| Phase | v63u | v63v | Delta |
| --- | ---: | ---: | ---: |
| KCC | 6300 | 6300 | 0 |
| KCPP | 33673 | 33673 | 0 |
| KPARSE | 63218 | 62869 | -349 |
| KGEN | 70450 | 70450 | 0 |
| KOPT | 29257 | 29257 | 0 |
| Total | 202898 | 202549 | -349 |

Cumulative v63t-to-v63v parser reduction: 1650 words, zero
KCPP growth. Cost ratio 0.00. KPARSE static headroom within
64K is 2667 words. Further reductions needed: 1429 to hard
static limit 61440; 2333 to approximately 5000 headroom
(60536); 5525 to soft static target 57344. Combined image,
BSS and stack limit remains 65536. Peak process RAM is not
established.

## Validation

- 168 diagnostic token-name cases identical.
- 132 compact phase comparisons: all four streams identical.
- Twelve generated PDP-6 program executions passed.
- Full integrated/split gate: 80/80 passed.
- All five native DXRs build and link; three prior build notes.
- Native compiler execution and compilation time unmeasured.

During development a guard inadvertently excluded the local
filename pointer, causing a compile error; fixed before the
accepted build. The host token-name harness initially omitted
CCNODE's NODEIDX dependency; corrected and rerun. No compiler
defect is established by those development mistakes.

Evidence: HOME/tmp/kcc-parse-tables-v63v.xIlfX3
(native-fixed.log, test-final.log, phase.log, stage.log, local.tar.gz).
Archive SHA256:
3a523a325cae7d77e9203b1d246f698afd8ccfb7e09353051bdeebcfdf102a48.
Installed bootstrap and DAIMOS unchanged.

## Remaining opportunities

The prior character/string transport experiments are documented
in KCC-KPT7-COMPACT-INTEGER-20261128-V63M.MD. Do not retry
their expensive diagnostic payload designs unchanged. A new
candidate would reuse KCPP's existing PPIFCHAR decoder rather
than duplicate it, with explicit semantic tests for preprocessing
and ordinary literal differences. No net saving established.

The bootstrap formatter and CCERR formatters duplicate some
integer/string formatting, but differ in flag support,
compiler-specific substitutions, and return/recovery semantics.
Do not substitute one without a compatibility audit. The
parser's remaining typed constant evaluation depends on its
semantic tree and cannot simply be moved into the preprocessor.
No reduction of fixed table capacity is included in v63v.

Continue KPARSE/KCPP work only; cheap alternatives before
relocations approaching 0.5 added KCPP words per removed
KPARSE word. Obtain user approval before committing such
a relocation. The current headroom target is not yet reached.
