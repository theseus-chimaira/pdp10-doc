# Native KCC v64p: shared ABI entry map and tail reloads

Compiler 23371e4, parent d8c0b2c. DAIMOS-testkit 585a2ca.

Reuse the entry register/stack map for compatibility tail transfers.
KOPT expands the physical reloads from KCC's private parameter
image. Evaluation and stack accounting remain in KGEN.
KPCODED version 18; KIR6 and KPT unchanged.

A separate experiment moved parallel register-copy scheduling to
KOPT. It grew KGEN to 69551 words (+1316) and KPARSE to 61694
(+773), crossing the hard limit. Removing that change while keeping
the tail reload reduced KGEN to 68152. The fixed-operation boundary
interfered with existing generator peepholes; the specific lost
optimizations have not been individually quantified. Keep parallel
copies optimizer-visible until a suitable liveness/retargeting
contract exists. The experiment is retained locally at
HOME/tmp/kcc-abi-copy-v64p.axp66s/parallel-copy-experiment-v64p.patch.

| Phase | v64n | v64p | Delta |
| --- | ---: | ---: | ---: |
| KCC/KCPP | 34952 | 34952 | 0 |
| KPARSE | 60921 | 60921 | 0 |
| KGEN | 68235 | 68152 | -83 |
| KOPT | 30144 | 30246 | +102 |

Total static images grow 19 words; largest phase shrinks.
KGEN needs another 6712 words removed for 60K. The native
links, 80 integrated/split comparisons, 24 PDP-6 execution
tests, five malformed records and both mixed-version
rejections passed. An unrelated older test fixture defined its
own __test_exit, colliding with the harness CRT; it was excluded
from this suite, not classified as a compiler failure.

Installed matched development bootstrap into PDP10_PREFIX;
five DXRs matched the staged files and passed dxrcheck.
Evidence HOME/tmp/kcc-abi-tail-v64p.2TkFbJ (native.log,
test.log, phase.log, stage.log, local.tar.gz).
Archive SHA256:
75de6cff38b333a72cd1dafe07930e72a4e9a55beff02fe51218ceb82b31d214.
Rollback HOME/tmp/kcc-bootstrap-before-v64p.SqOoiz/local.tar.gz.
Full native execution and peak runtime RAM remain unverified.
