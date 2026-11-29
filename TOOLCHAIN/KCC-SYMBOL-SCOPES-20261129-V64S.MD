# Native KCC v64s: bounded KPCODE symbol lifetimes

Compiler 829b254, parent f8c4706. DAIMOS-testkit eaecb55.
KPCODED version 20 adds a zero-length scope-end event following
each fully generated external definition, before KIR frees the
graph. The producer's symbol vector uses its one-based index as
ID and keeps only one pointer per entry, not a pointer/ID pair.
It resets the logical count before graph release; the consumer
releases all scope-owned symbol objects and retains vector
capacity. The final global-declaration list has its own scope
and is freed after replay. No pending PCODE block or initializer
may cross a scope end. Symbol references must resolve to existing
objects; invalid and oversized IDs are rejected rather than
implicitly creating undefined entries. KPT and KIR6 unchanged.

Remove KGEN's unused non-debug opcode mnemonic table. The
actual generator peephole flag and register-change tables stay.

| Phase | v64r | v64s | Delta |
| --- | ---: | ---: | ---: |
| KCC/KCPP | 34952 | 34952 | 0 |
| KPARSE | 60921 | 60921 | 0 |
| KGEN | 66176 | 65946 | -230 |
| KOPT | 29353 | 29416 | +63 |
| Total distinct images | 191402 | 191235 | -167 |

Image plus BSS in 36-bit words. KGEN is 410 words above 64K,
4506 above 60K and 8602 above 56K. The global list still scales
with the number of module symbols; this is not constant-RAM
compilation. The 160-function corpus fixture reduced the
definition-generation ID high-water mark from 169 to 5 in
both optimization modes and both requested target profiles.
Final declarations still use 161 IDs. Actual peak heap/stack
and timing are unmeasured.

Validation: 128 KPT/KIR/assembly byte identities, 14 PDP-6
simulator guest runs, four malformed scope/ID rejections,
both incompatible-version directions, 80 integrated/split
compiler comparisons and all native links passed. The wire
format deliberately changes; raw KPCODE identity is not expected.
Compact KGEN still targets PDP-6, including the KI10-profile
front-end cases. Full native compiler execution under DAIMOS
remains unverified.

Evidence HOME/tmp/kcc-symscope-v64s.wAqf9x (native.log,
test.log, phase.log, stage.log, local.tar.gz).
Archive SHA256:
11e947a1a6113750b555355d8cc5d19dbb2bb41bbfc698ef4b3071655f05662c.
Installed the matched development bootstrap into PDP10_PREFIX;
all five DXRs matched staged files and passed dxrcheck.
Rollback HOME/tmp/kcc-bootstrap-before-v64s.v2totc/local.tar.gz.

Next: consolidate arithmetic dispatch and duplicated scalar
increment/decrement paths with the same allocator-visible
PCODE operations. Do not trade away optimization visibility
for fixed records without native size measurements.
