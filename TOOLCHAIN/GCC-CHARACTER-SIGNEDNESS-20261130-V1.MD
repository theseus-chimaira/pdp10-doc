# GCC character signedness and shared test oracles (v1)

Status: verified GCC testkit oracle correction, 2026-11-30.

## Target contract

GCC plain char is unsigned with nine value bits (0 through 511).
The built-in GCC char6 type is unsigned SIXBIT (0 through 63),
as documented in GCC-PDP10-SHORT16-BYTEPTR-20261124-V18.MD.
The testkit int6 typedef explicitly requests a signed six-bit type
through the GCC size attribute (-32 through 31). The testkit's
char7, char8 and char9 aliases are explicitly signed; the plain
language char and the fixture char9 are not interchangeable.
The existing KCC fixture aliases int6 and char6 are both signed.

## Verified corrections

All 296 audited GCC failures reproduced on the installed compiler
before changing the eight test sources. The raw first-failure
values matched the unsigned conversions:

| Original value | Actual value | Cells |
| --- | ---: | ---: |
| char6 -31 | 33 | 216 |
| char6 -7 | 57 | 36 |
| plain char -49 | 463 | 44 |

Seven shared fixtures now use int6 for operations intentionally
requiring signed six-bit data. Their original assertions, pointer
operations, negative values and failure identifiers are retained.
The base_struct_return_1w_2w.c fixture expects 463 + 150 - 150
for the mixed aggregate, consistent with unsigned plain char.
KCC's original expected result was already 463. No change to
either compiler's type model or implementation was needed.

## Acceptance and residual runtime failures

Corrected replay: 294/296 PASS. The only two failures are
runtime-array-subword-ref.c on the KS10 native O2/Os profiles.
Both reach assertion 0351 (octal) in the signed short18 test.
The source stores -012345 (octal) through p+11, but the array
element retains -07654 (octal). The original assertion remains
unchanged. This is a separate runtime symptom, not a signedness
oracle mismatch; its underlying cause is not yet established.

New gcc-character-signedness-v1.c regression: 44/44 GCC profiles
PASS. Ten checks per cell cover volatile loads and promotions
from native unsigned char6, signed int6, unsigned uchar6, plain
char, signed char and unsigned char, including boundary values.
Original matrix rows remain unchanged; one GCC-only row added.
No KCC replay was performed. No compiler or DAIMOS source changed
in this increment. The installed cc1 is unchanged:
2cf25d9cdcf75ac6a3a475cdd2d9b55baf0fffe0f85888d3f53e2975a3c9010d.

Evidence: $HOME/tmp/gcc-signedness-v1.8QAfHzUs/ (original-v1,
corrected-v1, before-v1, after-v1, contract-v1). Exact transition
manifest in pdp10-testkit:
manifests/PDP10-GCC-SIGNEDNESS-REPLAY-20261130-v1.tsv.
The manifest pins original/corrected source and before/after
simulator report hashes for each of the 296 cells.

The consolidated runtime-only selection is
manifests/PDP10-GCC-RUNTIME-REMAINING-20261130-v1.tsv.
It contains 1954 cells: 1947 unreplayed original runtime cells,
five exposed stdio failures and two exposed short18 failures.
The original audit and earlier transition manifests are preserved.
This is not a new complete compiler sweep.
