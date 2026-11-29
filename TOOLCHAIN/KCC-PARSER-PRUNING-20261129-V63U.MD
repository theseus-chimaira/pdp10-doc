# Native KCC v63u: parser-specific footprint reduction

Compiler 854c417, parent 9e0c37d; DAIMOS-testkit d264731.
Current policy: KCC-RELOCATION-OPPORTUNITIES-20261129-V63Q.MD.
No KPTA, KIR3 or KPCODED format change.

Native assembly reference survey established that KPARSE does
not call the loop-entry evaluator (istrue, value, lookup),
backend label rebasing/reference helpers, two unused node
constructors or strlit_get. The parser does not consume raw
token spelling tables, legacy SIXBIT/RAD50 character helpers,
the unused $BYTE symbol or raw source diagnostic context
storage. Unused jwarn and context translation code are excluded.
Keep shared code in integrated, CORE, and backend builds.
The native parser now selects CCEVAL-PARSE and CCNODE-PARSE.
Stale evaluator prototypes are removed.

## Static native DXR image plus BSS (36-bit words)

| Phase | v63t | v63u | Delta |
| --- | ---: | ---: | ---: |
| KCC | 6300 | 6300 | 0 |
| KCPP | 33673 | 33673 | 0 |
| KPARSE | 64519 | 63218 | -1301 |
| KGEN | 70450 | 70450 | 0 |
| KOPT | 29257 | 29257 | 0 |
| Total | 204199 | 202898 | -1301 |

Added KCPP / removed KPARSE = 0.00. No approval threshold
triggered. All other phase sizes are unchanged.

KPARSE static headroom within 64K is 2318 words. It remains
1778 above the hard static limit (61440), 2682 above the
approximately 5000-headroom target (60536), and 5874 above
the soft limit (57344). Combined image/BSS/stack limit remains
65536. Heap, load base, kernel reservation and peak process
RAM must be considered separately.

## Validation

- 132 compact phase differential comparisons: all four
  streams (KPTA, KIR3, KPCODED, assembly) byte-identical.
- Twelve generated PDP-6 program executions passed.
- Full historical integrated/split gate: 80/80 passed.
- All five native DXRs build and link.
- Three pre-existing build notes remain. Two stale static
  evaluator declarations found during the first build were
  removed; final native build retains the measured sizes.
- KI10 cases test preprocessing and parsing on that target;
  compact generation is fixed to PDP-6.
- Complete native compiler execution, peak process RAM and
  compilation speed remain unmeasured.

Evidence: HOME/tmp/kcc-parse-prune-v63u.SlJn1z (native-final.log,
phase.log, test.log, stage.log, local.tar.gz).
Archive SHA256:
b177d75b6c9dfe26232baf67a33c173a252a51fc6510b575dafa486830adb98c.

Archive staged only; installed bootstrap and DAIMOS unchanged.
Continue exclusively with parser reductions and KPARSE-to-KCPP
transfers. Prefer zero-cost changes; request approval before
any relocation approaching 0.5 added KCPP words per removed
KPARSE word. Do not trade away actual runtime capacity merely
to reduce the measured static footprint.
