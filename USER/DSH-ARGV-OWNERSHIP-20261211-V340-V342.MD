# DSH argument ownership simplification V340-V342

Private V339 GCC continuation, p10fold -m1. All argument limits
unchanged. V340 varies the main-owned LIFO arena capacity. V341
removes arena and dynamic vector promotion; V342 retains a smaller
payload arena and removes promotion. Each command owns a fixed
24-pointer array. All remaining records use the original heap
fallback with exact cleanup. No new ASM or allocator change.

| Variant | Arena | Image | BRK peak | VM peak | SP peak |
| --- | ---: | ---: | ---: | ---: | ---: |
| V339 | 360 | 10477 | 12288 | 12288 | 12245 |
| V340-288 | 288 | 10477 | 12288 | 12288 | 12173 |
| V340 heap-only | 0 | 10447 | 12547 | 13312 | 11879 |
| V341 | 0 | 10388 | 12463 | 13312 | 11987 |
| V342-192 | 192 | 10418 | 12301 | 13312 | 12185 |
| V342-216 | 216 | 10418 | 12288 | 12288 | 12209 |

Five new combined runs twelve probes each PASS, no heap-invalid
or stack-range diagnostics. Arena312 and360 size-only/replay.
V342-216 lower free min39, observed stack margin79, initial12288,
TEXT9339, BSS830, reserve614, reclaimed1073.
V342-192 exact replay; arena216 separate image identity SHA256
4da8917bd4db30a9a2c4c59e180df84d364cdde253cb82c8399fcd654b2e6876.
KCC executor compile/assemble TEXT8508->8452, DATA5 BSS18.
V342-216 full profile36 PASS then incomplete input
at bg-source-wait-02; VM12288, SP11879, no invalid diagnostics.
Remaining DCS/WAIT failure not diagnosed. Full qualification
not accepted. V342-216 measured 12KW, image deficit178 to10KW.
Full depth/SOURCE, DSH swap, DATA reachability, allocation
refusal, KCC/standard-111 and timing remain open. No install or
merge. Research daimos-tools/research/p10super-v340-v342/.
