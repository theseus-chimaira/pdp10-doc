# PDP-6 GCC Os optimization results

Date: 2026-12-14

The Os optimization campaign is closed. The final candidate is committed
and installed in the local development toolchain. This is not a full
production qualification. The comparison baseline is the installed O2
campaign result, commit `38f5c14b73125ff82871a9562dbcff87660d3aa4`. RAM is the primary objective;
absolute per-profile size, execution time, peak stack, semantics and
applicable physical transactions remain independent acceptance checks.
Relative ranks are diagnostics, not acceptance gates.

## Results

| Measure | nofold | legacy |
| --- | ---: | ---: |
| Resident image word delta | -1944 | -1948 |
| Execution tick delta | -5245991334 | -5245948114 |
| Peak stack word delta | -8 | -8 |
| Improved Os objects | 128 | 128 |
| Absolute measured per-profile losses | 0 | 0 |
| Relative Os size deficits | 13/256 | 11/256 |
| Positive Os size gap (words) | 19 | 17 |
| Os size ties | 58 | 58 |
| Os strictly smallest | 185 | 187 |
| Relative O2 timing deficits | 66/256 | 66/256 |
| Positive O2 timing gap (ticks) | 2638024476 | 2638204946 |

Deltas are sums across independent measured profiles, not savings in one
loaded program. The nofold positive Os size gap fell from 1075 to 19
words (98.23 percent); legacy from 1083 to 17. O0, O1 and O2 objects are
byte-identical to the preceding installed compiler in both modes. The
new O2 relative timing deficits reflect faster Os code, not an absolute
O2 regression. Do not inflate or slow either optimization level to alter
relative ranks.

## Mechanisms

The cumulative patch reuses indexed physical raw pair loads and stores,
whole-word coordinate and signed residual calculations, redundant sign
extension cancellation, local shift-difference and byte-successor folds,
fixed packed pointer reconstruction, direct symbolic array origins,
shared crossing scalar reads and physical pair shifts, and bounded GCSE
selector and complete-product reuse. Native71 raw shifts preserve all
physical bits without 71-bit arithmetic normalization; raw72 uses the
existing paired-word instruction patterns. The final shared scalar read
selects a positive count after both word reads and takes the high word.
It saves 108 resident words and 21794096 ticks over 16 Os profiles in
both modes with no measured stack increase.

## Evidence and integration

H1024 nofold: `{'EXACT': 532, 'REUSED': 492}`; legacy: `{'EXACT': 532, 'PASS': 16, 'REUSED': 476}`. EXACT and REUSED
are verified identical results, not fresh execution of every cell.
G462: 462 assemblies identical to the predecessor. Canonical DAS
reproduced the 16 final changed objects. Reload 8/8 and V373 16/16
passed before and after installation. The existing V202/V203 transaction
objects (16 O2/Os profiles) are unchanged in both modes; the preceding
Os physical replay observed 256 marked intervals and 792 requests,
with exact object bindings. It does not separately qualify the changed
scalar or pair access paths.

Compiler master commit: `f2ce65ffb7ea600c16630b25a299ce9de7c85f01`. The Os branch was
fast-forward merged into master; both refs were pushed and verified.
The three committed source files are byte-identical to the qualified
source overlays. Concurrent local renames were reconciled but not
committed; their working tree has not been built or qualified.

Installed cc1 SHA256: `a6665954573c2e2388d4a01bdd6ad90e73d3244654978d7836efc47d1d780d3f`.

Previous cc1 SHA256: `2fd4e9988aad0a75103ff5479b4a106d74b5483f910276694a4fbb7f42b2fbf0`.

Cumulative patch SHA256: `24ac176eba920278048d4379dad472adae51a54b72807e0901c676388960d524`.

Final manifest SHA256: `fba2e7041c1797321a97c69f47f5d4923781e42a2e38e83a7e92dd9aba54b63b`.

Only cc1 was replaced; all 8904 other regular
non-symlink prefix files were verified unchanged. Previous cc1 backed
up locally. Remaining physical qualifications include SF/packed pointer
and dynamic scalar/array load and deposit paths, changed pair stores,
AC0 and byte-successor wrap, prior O2 halfword/V899 and other recorded
physical gaps. Independent KCC and cross-CPU qualification remain open.
Closing the optimization campaign does not waive production gates.

## Next optimization scope

Resume O2 using this installed compiler as the frozen baseline. The
largest positive O2 timing gaps are packed pair access, packed DI,
mixed pair words and volatile pair. Re-examine qualified Os physical
shift and address-coordinate mechanisms for O2 profit; keep Os and
other levels unchanged. Remaining small Os size ranks are diagnostic.
