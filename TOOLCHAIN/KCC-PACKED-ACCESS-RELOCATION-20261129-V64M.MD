# Native KCC v64m: polymorphic scalar access and AC16 preservation

Compiler 93261d7, parent e4970bc. DAIMOS-testkit ec3c5f8.

KGEN resolves scalar type and allocates a disposable pointer AC and
a value AC. KOPT selects native LDB/DPB or word access versus S=1
packed fragments within the existing scalar emitter. The value AC
survives a store; only the pointer and reserved AC16 may be
clobbered. Ordinary loads/stores no longer need address or value
stack anchors. Compound operations that require single evaluation
retain their saved address and load it into a disposable AC.

Packed record mode 6 is restricted to single-word load/store,
phase zero, AC16 scratch and a native-byte flag of zero or one.
KPCODED version 16 rejects prior versions.

The v64k/v64l pointer expansions introduced an AC16 preservation
defect in some otherwise scratch-free functions. The parser's
function summary now conservatively requests AC16 preservation
when a representation-polymorphic pointer occurs or a void-pointer
cast may reconstruct a byte pointer. This applies on all CPUs.
The integrated compiler shares the corrected summary.
KIR6 replaces KIR5 because old scratch summaries are unsafe with
the relocated operations. KPT is unchanged; use a matched chain.

## Static native DXR image plus BSS (36-bit words)

| Phase | v64l | v64m | Delta |
| --- | ---: | ---: | ---: |
| KCC/KCPP | 34922 | 34931 | +9 |
| KPARSE | 60887 | 60921 | +34 |
| KGEN | 68745 | 68447 | -298 |
| KOPT | 29829 | 29904 | +75 |
| Total distinct images | 194383 | 194203 | -180 |

KGEN needs 7007 further words removed to reach the 61440-word
hard limit, or 11103 for the preferred 57344-word limit.
KPARSE is 519 words below the hard limit; KOPT has 31536 words
of headroom. Peak physical RAM and compiler speed are unmeasured.

All native links and the final integrated/split gate (80 cases)
passed. Actual hosted split phases generated 26 successful PDP-6
guest runs. Fourteen malformed records and both directions of
mixed KIR and KPCODE versions were rejected. A separate assembly
caller reproduces the v64l AC16 failure in both modes and passes
against v64m in both modes. The first assembly fixture used an
unsupported comma-separated .word list; correcting the test
syntax allowed the actual baseline ABI failure to be observed.
The six other fixtures pass on both versions, including single
lvalue evaluation, assignment results and neighbor preservation.

Evidence HOME/tmp/kcc-maybit-v64m.jxXYy3 (native-final.log,
phase-final.log, test-final2.log, stage.log, local.tar.gz).
Final hosted/guest evidence HOME/tmp/kcc-packed-access-v64m.pco7rcjt.
Archive SHA256:
5839e0acb376f004ea02f92d9cb9174dbefc5a293f5fd9da2fc96bace631424b.
Installed into PDP10_PREFIX; all five DXRs matched the staged
files and passed dxrcheck. Rollback archive:
HOME/tmp/kcc-bootstrap-before-v64m.0gey2E/local.tar.gz.
Full native compiler execution under DAIMOS remains unverified.

Static initializer interpretation remains open. The layout counter
is shared by recursive aggregate initialization, padding, literals,
and generated runtime constructors. A correct transfer needs a
bounded stream of resolved layout operations, not a second full
NODE/TYPE graph in KOPT. Fixed ABI expansion is a lower-risk next
increment; retain evaluation and allocation in KGEN.
