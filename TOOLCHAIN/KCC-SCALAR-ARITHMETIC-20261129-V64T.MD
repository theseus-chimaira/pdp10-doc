# Native KCC v64t: shared scalar arithmetic generation

Compiler 3f601e2, parent 829b254. DAIMOS-testkit a234fd1.

Binary and compound assignment operators share a scalar opcode matrix
and one integer-specialization path. Wide integer operations retain
their existing dedicated routines. Register allocation, register pairs,
PCODE operations, division CSE and preserved-register restoration are
unchanged for valid source. No wire format changes.

Share the narrow scalar sign/zero normalization used by explicit casts
and integer promotion; retain the exact 32-bit promotion's shifts.
Packed and representation-polymorphic scalar increments/decrements
share the arithmetic and postfix handling, while retaining their
distinct address evaluation and store paths.

| Phase | v64s | v64t | Delta |
| --- | ---: | ---: | ---: |
| KCC/KCPP | 34952 | 34952 | 0 |
| KPARSE | 60921 | 60921 | 0 |
| KGEN | 65946 | 65642 | -304 |
| KOPT | 29416 | 29416 | 0 |
| Total distinct images | 191235 | 190931 | -304 |

Image plus BSS in 36-bit words. KGEN remains 106 words above 64K,
4202 above 60K and 8298 above 56K. Static sizes do not establish
actual runtime RAM or compiler execution speed.

Validation: 172 four-stream KPT/KIR/KPCODE/assembly identities,
14 generated PDP-6 programs and 80 integrated/split compiler
comparisons passed. Native phase builds and all five installed DXR
checks passed. The first new fixture used an unsupported type spelling;
corrected it to _KCCtype_char16 before the accepted run.
Evidence HOME/tmp/kcc-arith-v64t.2AG7WB (native.log,
test-final.log, phase.log, stage.log, local.tar.gz).
Archive SHA256:
5e5dbf6b63c43a9ce9371fa13e6bd4c0bf445854f201a4046ea4f8254870b019.
Installed the matched development bootstrap into PDP10_PREFIX.
Rollback HOME/tmp/kcc-bootstrap-before-v64t.ZkWrkL/local.tar.gz.
Full native compiler execution under DAIMOS remains unverified.
