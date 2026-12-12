# P10OBJOPT native return entries V113

2026-12-12. Replay V111 against 17 historical selected native-tool
corpora (V90 plus V101 INIT/LOGIN/DTFSPROBE and V102 MAKE updates),
not fresh builds of current production sources. Exact V296 markers
and existing V301 native71 frame contracts. No new Policy or verifier.
Only direct reviewed MOVE1,4 or SETO1, followed by POP3, and MOVE1,4
before POP1; reject skip predecessors and known interior entries.
Test one prefix before the first POP3 entry or a separate complete
POP1 body. Do not insert before the original POP2/POP1 fallthrough.
Enumerate profitable gross-cost families, prohibit two POP3 prefixes
in one variant, use existing V80 exact selection and actual links.
17 reference DXR hashes reproduce; 33 links/DXRCHECK PASS. First
census assertion used SETOM opcode 0476 instead of SETO 0474; fixed
the research decoder expectation using exact assembled bytes.

| Domain | Reference | Selected | BSS | Gain |
| --- | ---: | ---: | ---: | ---: |
| alternatives-make |8560|8558|903|2|
| census-make |8643|8641|903|2|
| census-darc |2412|2410|557|2|
| census-dlink |5590|5588|2803|2|
| census-objdump |2885|2883|45|2|

Other 12 references retained; SETO alternatives lose existing folds
or tie. No added executed instructions or stack slots at transformed
sites. MAKE variants are alternatives, not additive. Most optimized
DARC/DLINK/OBJDUMP unchanged. Actual selected helper and original
POP1/2/3 entries tested on PDP-6 and KA10:10/10 PASS. First native
fixture omitted the actual V89 descriptor pool for three helpers;
repeated with real dependency, no helper modification. Testkit driver
 tests/experiments/daimos-p10objopt-native-return-20261212-v113.sh.
No complete native application runtime, physical peak or timing test.
No DSH, compiler, kernel, Policy, installed tools or production changes.
No commit. Research paths, selected images/maps, sources, plans and
logs retained. Historical inputs were not globally rehashed.
