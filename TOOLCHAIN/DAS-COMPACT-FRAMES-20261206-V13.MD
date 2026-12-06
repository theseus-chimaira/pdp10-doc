# DAS V13 compact native state

2026-12-06. Qualified isolated candidate based on V12.
Only staged native DAS changes. Host and legacy storage paths
retained. Corrected private KCC required as in V12.

## Storage

Each expansion frame is five instead of seven words: common
header, a four-word body/file union. File slot/end/comment state
fits one word; S6 remaining count and packed data remain full
width. Iterator name and next-value offset are in the active
iterator frame (eight additional automatic words maximum).
Parent/value semantics unchanged. 25 frames 175 -> 125 words.
Bucket links are already 18-bit in spill records; 64 heads
packed as 32 pairs of 18-bit fields. Explicitly refuse append
beyond the existing representable 18-bit record identity.
All seven symbol-cache slots retained; remove unused record
field (7 words). Native symbol copy uses fixed aggregate copy.
Remove five native-only diagnostic counters without removing
the existing work-budget validation. Host counters remain.
After layout returns, share the otherwise dead frame array
between the 64-word output queue and disjoint 32-word literal
stream input buffer; no extra buffer or changed I/O batch size.

BSS reduction 126 words; resident text reduction 17 words.
Image 2466 + BSS 11128 + stack 1024 + origin 16 = 14634.
Window 10528, tail 272, layout 10210, prepare 1813, emit 10523,
finish 8708, cold 10174, setup 1134; bundle 42590 words.
Rounded VM 15360, U-area 328, direct owned peak 15688.
143 logical words saved vs V12, no rounded reduction.
First packed-index experiments exceed window by 14 and 6
words. Aggregate copy closes the gap. A native short-array
alternative costs 15 additional emit words, rejected; no
gate relaxation.

## Qualification

SIMH/D6FS final candidate-v2/build-v3: deep expressions
18/18, mixed arithmetic 2/2 (86 independent values),
installed regression 21/21, stress 63/63. All 46 observed
exits direct peak 15688, bad=0. Stack maxima 566,573,727,568
respectively; max post-startup growth 675. V12 FORWARD 718
vs V13 727, a small stack regression noted for future work.
Both versions have the same language limits.

Matched user instruction-boundary counts V12 -> V13:
deep 6713541 -> 6684198; mixed 10408839 -> 10401194;
regression 46829434 -> 46882935; stress 64570906 -> 64527078.
Total essentially unchanged; not hardware cycles or elapsed
time. No additional cold dispatch or smaller cache.
No TSFS/DTFS test, kernel change, shared-prefix install or
Git commit. V11 remains standard pending fixed KCC deployment.

Evidence: /home/theseus/tmp/das-compact-frames-20261206-v1.OWrrDw
candidate-v2, build-v3, build-v1/v2/v4 logs (size experiments),
expr-v13, mixed-v13, regression-v13, stress-v13,
observer-v13. Reuse das-stack-20261206-v1 and
das-stream-20261206-v1 testkit suites.
Corrected compiler: /home/theseus/tmp/das-stack-20261206-v1.tuIWyp/kcc-aggregate-v1/new/kcc
SHA256:
candidate-v2/das.c: 13f71071289497fe3b9b68d23d1fa804306ab4120d19c397e6ecdd0a2e6cd647
candidate-v2/Makefile: 33dd8b4313bfa2daa4f5d484369a2c58cf72783f092c1c6db17beb3fe8ee7c60
build-v3/das.dxr: ab1b05ea35aa8b8b7e88e579aa5316edeb4facab25ce5557e426ce91c570b6ce
build-v3/DOVL02: f19f8053a40a57277c59e4968a1ef7004f94b4b00ce01bb98364eb1752120d73
