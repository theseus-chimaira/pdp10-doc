# PDP-6 GCC Phase H: native record lvalue V1527

2026-12-11. V1516 retains V1495. KCC26/814 grouped into
12 crossword stores,8 indirect record member loads/stores,2 mixed
align main,2 bitfield displacement main,2 at_uchar6. KCC's
crossword byte deposits do not preserve the same volatile word
transaction contract. Do not copy that sequence merely for rank.

V1504/V1506 tried physical halfword access based on nominal
36-bit type alignment. Although H/G passed, an explicit packed
embedding can supply a nonzero native byte origin. Reject these
candidates; retain layout probes V1503/V1511 and V1513 failure.
V1512 instead uses the existing record address walk, computes
the selected record's word displacement before the residual IBP,
and keeps actual P/S. Only valid local Type166 nonvolatile native18
lvalues with whole-word strides use this shortened path. Existing
V1236 object-bound policy applies: selected record and field must
fit local Y; do not extend to address-taking, raw/synthetic wrap,
explicit native constructors or generic V142D typed adjustments.

V1513 also exposes an inherited direct member bug: p[i].r from
an embedded record used a fixed physical half instead of the
actual selector. V1516 handles native direct members through
the shared typed address builder, with existing bounded path for
volatile and O0, shortened valid-access path for optimized
nonvolatile. No presumed word origin, no ABI/runtime change.
V1517 and expanded V1522 each: V1495 32 FAIL (fail_id6), V1516
32 PASS, AAP/SIMH, all four levels, both ABI/arch profiles.
V1522 checks volatile direct members, neighbor words and both
halfword origins; V1526 existing record-domain64 PASS (32 per
compiler) with valid negative indices and one-past. No new
ordered physical transaction measurement or general raw proof.

H1024 both DAS modes pass,12 changed vs V1495, -144 words/
-1055176 ticks/0 stack, zero absolute loss. G462 exact assembly,
V1524 rebinds unchanged DAS identities. Cumulative vs V1454:
-560 words,-43388358 no-fold/-43404758 legacy ticks,-4 stack.
KCC18/814 from26: half_right4 vs5,half_write6 vs8,mixed_read5
vs5,mixed_write5 vs6 in both arch profiles. GCC776 shorter/20
equal. Os4/256(strict32),O2 160/256(strict172),O1 zero. Remaining
12 crossword stores,2 mixed align,2 bitfield displacement,
2 at_uchar6 (KCC includes library call but not shared body).
V1516 private incremental candidate; clean release gates open.

Manifest PDP6-GCC-PHASE-H-KCC-NATIVE-RECORD-LVALUE-20261211-V1527.json
SHA256 91fd8b3b184c7a0e116aba1e0e78377353e576ef4f0717983ebdbe3d47f08c6a.
