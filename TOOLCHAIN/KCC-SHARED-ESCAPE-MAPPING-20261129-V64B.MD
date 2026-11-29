# Native KCC v64b: shared simple escape mapping

Compiler 020f954, parent 66ffcf9; DAIMOS-testkit e2fe003.
See KCC-PARSER-STREAMING-DIAGNOSTICS-20261129-V63Z.MD and
KCC-RELOCATION-OPPORTUNITIES-20261129-V63Q.MD.

CCESCAPE-V64B.H defines a small packed key/value table for eleven
simple escapes, used by CCLEX cchar and CCPP ppifchar. The source
mapping is shared; each phase retains its local decoder. The
table avoids the two separate sparse switches. Ordinary characters
do not traverse the table. Numeric escapes, wide/universal
character handling, extension-dependent quoting and preprocessing
error recovery are unchanged. Linear search on escaped characters
is a size/speed tradeoff; compilation speed is not measured.
No KPTA, KIR3 or KPCODED format change.

## Static DXR image plus BSS (36-bit words)

| Phase | v63z | v64b | Delta |
| --- | ---: | ---: | ---: |
| KCC | 6300 | 6300 | 0 |
| KCPP | 33673 | 33623 | -50 |
| KPARSE | 60462 | 60443 | -19 |
| KGEN | 70450 | 70450 | 0 |
| KOPT | 29257 | 29257 | 0 |
| Total | 200142 | 200073 | -69 |

No positive KCPP growth; both phases shrink. Cumulative KPARSE
reduction since v63t 4076 words. Static headroom 5093 words;
997 below hard static ceiling, 3099 above preferred soft target.
Combined image/BSS/stack limit remains 65536. KCC, KGEN and KOPT
DXRs byte-identical to v63z.

Validation: 513 independent escape keys (-1..511); both focused
PDP-6 program executions and four-stream comparisons passed.
132 broader four-stream byte-identities, 12 generated PDP-6
programs, 80 integrated/split cases. All five native DXRs link.
Initial table string had an incorrectly escaped quote key;
replaced by explicit character pairs, then rebuilt and retested.
No new compiler defect established by this development error.
Evidence HOME/tmp/kcc-escape-core-v64b.fnbDPN (native-fixed.log,
phase.log, test.log, focused.log, stage.log, local.tar.gz).
Focused evidence HOME/tmp/kcc-escape-core-test-v64b.zq4_b6n8.
Staged archive SHA256:
91c8b378f2d3376d30fe0f051f29aa46511bd321025e228bccee547273badfc0.
Installed bootstrap unchanged. Full native compiler run, actual
peak heap/stack and speed unmeasured.

## Rejected v64a diagnostic transport experiment

Isolated source and native build:
HOME/tmp/kcc-lexdiag-v64a.VzVlBh (src, native.log).

The prototype transports deferred text messages as separate
records and strips diagnostic mask/flags from integer and
floating descriptors. Attribute integer diagnostics use the
same text mechanism. Attribute-specific diagnostic events
remain unchanged. Numeric record lengths are reduced, and
KPTB is experimental only. All native DXRs link.

Measured KCPP 33972 (+299), KPARSE 60239 (-223), other stages
unchanged. Cost ratio 299/223 = 1.34, exceeding the approval
threshold. Not accepted, not committed. These figures are
build measurements only: the experiment has not passed the
semantic, malformed-stream or phase regression gates. In
particular, event placement across raw lookahead/ignored tokens,
dialect-dependent float recovery and diagnostic ordering would
require explicit testing. Do not treat it as a ready patch.

Further work: investigate shared numeric escape scanning
with distinct #if and ordinary literal wrappers; then measure
a relocation only if the transport and replay overhead can
be made small enough. C++ attribute skipping offers only a
small gross saving and requires correct bracket lookahead,
source location and attribute barriers. No estimate of net
savings is established for either. Do not aggregate unrelated
savings to hide an expensive individual transfer.
