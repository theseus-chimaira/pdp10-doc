# DAS V15 native literal header

2026-12-06. Native staged implementation, V14 reference.
The private per-process literal header now holds character
count in bits 0..7 (numeric low bits) and a two-word extent
flag in bit 8. Upper bits must be zero. No additional record
words, resident cache or file. Host/legacy format unchanged.
At insertion classify the exactly terminated canonical text,
or its original bounded slice on canonicalization failure.
During lookup read headers, validate extent, skip payload
unless lengths match. Compare every character exactly in
native 9-bit lanes; never accept length alone. Advance image
offset by stored extent. Finish decodes each record and
rechecks the stored extent against the existing separator
classifier. The leading-token classifier copies with sequential
byte pointers rather than repeatedly calculating distances.
No change to the public DXR/DOBJ formats or accepted syntax.

First 27-bit fingerprint prototype layout 10363 exceeded
10271 protected limit. Length-only initial candidate layout
10313 also rejected. Final compact variant fits unchanged
window; no gate relaxation. A separate numeric parser experiment
reduces layout/cold/emit by another 11 words each, finish by
10; build-v4 only, not qualified or merged.

| Payload | V14 | V15 |
| --- | ---: | ---: |
| Layout | 10270 | 10260 |
| Cold | 10174 | 10167 |
| Emit | 10525 | 10358 |
| Finish | 8707 | 8687 |
| Prepare | 1813 | 1813 |
| Setup | 1134 | 1134 |
| Bundle words | 42651 | 42447 |

Image 2466 + BSS 11082 (window 10544, protected tail 273) +
stack 1024 + origin 16 = 14588 logical. Rounded VM 15360,
U-area 328, observed direct peak 15688. No physical RAM
reduction. Another 252 logical words would reach 14336
without reducing the fixed stack reserve. Per-image stack
support remains a separate open design task: EXEC admission,
startup base and MonitorFS swapped startup metadata currently
depend on the fixed 1024 reservation.

## Qualification

Stable DAIMOS 5ddb81d3 plus prior packaging, exact kernel maps.
V15 installed regression 21/21, plain stress 63/63, targeted
literal tests 4/4; baseline V14 targeted also 4/4.
Targeted source: 28 distinct literal spellings, 66 references,
97 independent image words and three relocation bitmap words.
First independent oracle mistakenly used loaded origin and
three-word header; corrected to relocatable two-word DXR and
relative addresses, checked exact image and bitmap. Independent
DOBJ comparison uses matched frozen host. Final regular native
pair byte-identical to tested candidate; host binary unchanged.

| Mode | Version | Literal seeks | Reads | Returned words | User instructions |
| --- | --- | ---: | ---: | ---: | ---: |
| DXR | V14 | 3802 | 3774 | 3960 | 6951655 |
| DXR | V15 | 2344 | 2316 | 2416 | 3271415 |
| DOBJ | V14 | 3802 | 3774 | 3960 | 6960167 |
| DOBJ | V15 | 2344 | 2316 | 2416 | 3279943 |

Read-only SIMH observer matches private literal descriptor by
counted SIXBIT name and exact executable manifest. Actual
successful syscall read counts and returned words, not inferred
storage traffic or elapsed speed. Position after writes is
not tracked; no physical movement claim. V15 two observed
exits peak 15688, stack 565/568, bad=0. Stress not instrumented.
The search remains quadratic in record count; bounded indexing
and stored image offsets remain open. No new overlay loads.
No TSFS/DTFS tests, kernel changes, commit or shared install.

Evidence: /home/theseus/tmp/das-literal-index-20261206-v1.ZfU0A8
build-v1/v2.log (size refusals), candidate-v3/build-v3,
final-native-v15, final-build-v15.log, regression-v15, stress-v15,
lit-v14, lit-v15, fixtures-v2, io-comparison-v1.tsv.
Testkit tests/validation/das-literal-index-20261206-v1.

SHA256:
das.c: 00d84f2c97393672f04eba12081ad2cf5d00fd1a30cb060024bbd6ca4a3f372c
Makefile: 41d6e2f7793fdbe7fc6c922303f1406ba275d589bc33aa85bb47fe986ecb8912
/home/theseus/tmp/das-literal-index-20261206-v1.ZfU0A8/final-native-v15/das.dxr: 369cb0491e6a049718106357f77e41c101973f6ec271de8c3ce15d8c78cc0df8
/home/theseus/tmp/das-literal-index-20261206-v1.ZfU0A8/final-native-v15/DOVL02: 77b69bf40b6733ce8d546d3098b24f96f7e4c70d98547205d80d384c7c5fd102
