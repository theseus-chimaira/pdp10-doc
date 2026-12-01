# GCC runtime oracle and environment corrections (v2)

Status: verified testkit corrections, 2026-11-30.

The v2 runtime classification identified three initial groups,
A01-A03, containing 364 historical GCC failure cells. Fresh strict
replay reproduced all 364 failures before editing. The corrected
replay passes 292 cells and preserves 72 newly exposed runtime
failures. The installed compiler is unchanged.

## Explicit signed six-bit data

Four shared fixtures now use signed int6 instead of GCC's unsigned
SIXBIT char6 for cases expecting negative values. See
GCC-CHARACTER-SIGNEDNESS-20261130-V1.MD for the target contract.
runtime-return-promote.c and runtime-subword-stack.c pass all 36
GCC cells each. runtime-struct-pointer-fields.c and
runtime-struct-subword.c each retain 36 failures, but now advance
past their original signedness assertions. In the first fixture,
assertion 01111 observes 0176 (126 decimal) instead of -12 after
a char8 pointer store. In the second, assertion 036 observes
0177777 instead of -10 after a short18 pointer store. These are
distinct remaining runtime symptoms; root causes are not proven.
The original negative-value assertions are not weakened. KCC's
int6 fixture alias is signed, but KCC was not replayed.

## Native-width expectations

980526-2.c performs its device encoding with unsigned arithmetic
and compares against 0xD15800078 modulo the destination width.
The original 0x15800078 expected truncation at 32 bits; the PDP-10
word is 36 bits. The original register-pressure path remains.

991118-1.c and bf64-1.c use independent signed decimal field
values rather than positive 64-bit sign-pattern constants in
the wider target long long type. Compute the low w bits of the
original XOR/OR result, then subtract 2^w when bit w-1 is set:

| Operation | Width | Signed value |
| --- | ---: | ---: |
| XOR | 52 | -1876791358784075 |
| XOR | 53 | -1818956999141768 |
| OR | 52 | -738197547393 |

These expectations match the independent signed field-operation
companion and prior GCC-WIDE-BITFIELD-LIMBS-20261127-V60B.MD.
The original 991118-1.c sizeof guard remains; its operations
are executed on the PDP-10 profiles, not skipped by the guard.

bf-sign-2.c tests whether the field range fits INT_MAX rather
than relying on four eight-bit bytes and fixed 32-bit int.
The tested GNU long/long long narrow-bitfield promotion policy
is retained. All four corrected originals pass 44/44 GCC cells
each (176 total). No backend change or data-model change.

## Profiling invocation

The original eeprof-1.c source is unchanged. The GCC test runner
selects -finstrument-functions specifically for this test.
All 44 cells pass, checking the original entry/exit counts and
function identities. All 44 emitted assembly files contain
calls to both __cpfn and __cpfx. No fake hooks are introduced.

## Acceptance and provenance

364 fresh baseline failures, 292 corrected passes, 72 residual
run_fail. The intermediate return-promote fixture rename error
was corrected and the 36 affected cells rerun; intermediate
link failures are excluded from final transitions. Exact per-cell
source/report hashes are in pdp10-testkit/manifests/
PDP10-GCC-ORACLE-ENV-REPLAY-20261130-v2.tsv. The versioned v3
runtime classification retains 1662 cells across 49 sources,
with the 72 residual cells reclassified into B02. A04-A06
(138 cells) still require preliminary investigation.

Evidence: $HOME/tmp/gcc-runtime-oracles-v2.Kl2vD04E/.
Installed cc1 SHA256 unchanged:
2cf25d9cdcf75ac6a3a475cdd2d9b55baf0fffe0f85888d3f53e2975a3c9010d.
No full matrix, KCC or DAIMOS replay in this increment.

## Original source provenance (2026-12-01)

The four A02 adaptations above are now separate GCC regression fixtures
in pdp10-testkit/tests/semantic/regression:
gcc-native-oracle-980526-2-v1.c, gcc-native-oracle-991118-1-v1.c,
gcc-native-oracle-bf-sign-2-v1.c and gcc-native-oracle-bf64-1-v1.c.
The original upstream files retain their byte-exact historical identity
and observation-only registration. All 176 adapted regression cells
pass on the installed GCC; these passes are not attributed to the
unmodified upstream bytes. See testkit 4fd91e0f and its consolidation
replay manifest. The historical evidence and previous results remain
unchanged.
