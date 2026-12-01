# KGEN text headroom (v66z)

The v66y milestone left 190 words below the requested 56K text
ceiling. This pass targets at least 1024 words of headroom without
moving or removing optimizer functionality. KIR and KPCODED32
remain unchanged.

Share pointer-kind/flag predicates, packed aggregate and VLA checks,
canonical wide integer constant decoding, typed virtual-register
allocation, pair materialization/reload, ABI named-argument counting
and side-effect scans, and static-storage symbol classification.
The original allocation and physical register copies remain.

The first group reduced KGEN text to 56906. The final candidate
reaches 56223. An intermediate build failed because the new
constant-decoding declaration preceded NODE's definition; corrected
with an explicit struct node forward declaration.

## Native linked sections

Decimal 36-bit words. Instrumented DLINK relinks are byte-identical
to ordinary DXRs; all five DXRs pass dxrcheck.

| Phase | v66y text | v66z text | DATA | BSS | Static |
| --- | ---: | ---: | ---: | ---: | ---: |
| KCC/KCPP | 32843 | 32843 | 794 | 3125 | 36762 |
| KPARSE | 60510 | 60510 | 1075 | 2283 | 63868 |
| KGEN | 57154 | 56223 | 886 | 1433 | 58542 |
| KOPT | 25455 | 25455 | 765 | 3805 | 30025 |

KGEN saves 931 words; text headroom 1121, static headroom below
60K 2898. Preferred static 56K still exceeded by 1198. Other phases
unchanged. No wire or optimizer feature changes.

Expanded compact-generator regression: 96/96 actual split guest
executions and assembly identities against v66y. Frame/ABI test:
64 candidate/baseline executions, 56 malformed records rejected.
Full phase byte-identity gate PASS (138 input/mode, 24 separate-TU,
24 identifier and 24 UCN profiles, 180 constraints, 40 limits).
Native phase execution, peak memory, timing and full matrix
remain open. Shared helpers may add compiler-side call overhead.
No commit or installation performed.

Evidence: TMPDIR/kcc-balance-v66z.gG8Zw3.
