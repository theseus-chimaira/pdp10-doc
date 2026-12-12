# V108 selective DSH replay

Baseline DAIMOS 9c4861c3, installed V375 compiler. Review V303-V385
in PROJECT-STATE and USER DSH documentation. See data/selection-v108.tsv.
Three independent source builds: fixed-heap (V379 exact SHA), sparse-arena
(V384 plus V342-216 argv lifetime), fixed-arena (V379 plus V342-216).
Use selected/<variant>/source-v108.patch against an independent frozen
V385 tree. Build with GCC minimal profile and normal Makefile. All
variants retain PURE and APR padding, borrowed identity, corrected
compiler, existing resource bounds and 1024-word stack reserve.
No startup DATA reuse reinstated. Original V360 reverse patch had stale
header context; exact historical source blocks applied with only the
obsolete declaration removed from context. No source workaround.
Reuse V106 map-bound VM/BRK/stack observer, not stale heap hooks.
Depth and swap fixture same as V106. Initial swap invocations lacked
EDCORE_PREBUILT_BUILD and failed before guest execution; corrected
environment uses the exact V385 fixture and both pass.
See data/geometry-v108.tsv and data/vm-v108.tsv.
Fixed-arena is an experimental 13KW pressure candidate, not a production
selection or a 1KW DROP solution. At peak its retained-suffix geometry
is 2944 versus V385 3840 (-896), but at 12KW 1920 vs 1792 (+128).
Main-owned arena increases stack usage by 222 at depth; only 76 words
observed margin. No actual RAW DROP/restore or full maximum-depth proof.
Retain V385 production and both alternate source patches.

## Selection under the 1KW goal

V379 borrowed identity saves 11 BSS words without TEXT growth. Keep.
V380 adds 30 TEXT for five BSS words, never integrated. Do not select.
V384 sparse descriptor table vs V379: image +64, BSS -62; four allocated
chunks occupy68 additional heap words at full occupancy. Static
improvement is not a full-load saving. Fixed table gives better BRK
but worse normal PURE suffix geometry. V369 dynamic sink moves 43
static words to a 44-word attach-time allocation plus header and costs24
TEXT; no measured rounded VM gain. Retain pending real idle/drop
lifetime measurement. V378 APR gap improves actual BRK without reducing
limits. Keep. V313/V314 startup reclaim helps active RAM but increases
retained writable range; not reinstate blindly. V375 compiler correction
and V318-V358 qualified correctness changes are not size alternatives.

| Variant | Image | BSS | APR gap | PURE skip | Normal 12KW retained |
| --- | ---: | ---: | ---: | ---: | ---: |
| V385 |10487|83|678|10496|1792|
| Fixed heap |10423|145|680|10368|1920|
| Fixed arena |10453|147|648|10368|1920|
| Sparse arena |10517|85|646|10496|1792|

| Variant | Depth BRK | Depth VM | Swap BRK | Swap VM | Depth SP |
| --- | ---: | ---: | ---: | ---: | ---: |
| V385 |13572|14336|13515|14336|11990|
| Fixed heap |13501|14336|not run|not run|11990|
| Fixed arena |13307|13312|13250|13312|12212|
| Sparse arena |13379|14336|13322|14336|12212|

Fixed heap reduces depth BRK71, fixed arena additional194. Combined
265-word BRK reduction vs V385; only five words below the 13KW threshold.
Sparse arena reduces depth BRK193, does not cross threshold. Both arena
candidates pass profile56/56, depth12/12, swap11/11, actual DSH PID3
swapped and SWAPRC0, plus fixed heap depth12/12. 170 new probes;
zero invalid VM/BRK/stack markers; observer does not measure allocator
interior or physical allocation. No changed Policy, kernel or compiler.
Normal profile VM12288 for both arenas. Do not trade normal DROP cost
for a workload-specific pressure improvement without measuring actual
retained RAM. Use fixed-arena as second research candidate. All selected
source patches, linked DXR/map, plans and full measured logs retained.
No install, production change or commit. Exact retained 1KW target
still requires an architectural solution for live stack/heap and
existing PURE lifecycle facilities.
