# KCC ADD retargeting qualification and host deployment (V178)

V178 independently rebuilds the exact V177 source correction from
3f7bc1f plus source patch SHA256
c7bb1de6536b0fe4e1555b79e3a86783d2a4576f8128fd7a90d8e171d4b2b48d.
The independently built host binary differs from the earlier relink;
qualification uses the independent binary, not a byte-identity claim.
Host SHA256 c73516096e7514a2d7facdd9ad84e5154d5aeccfc5fb580c499013c83bf64545.

## Verification

- V173 indexed store 4/4 PASS; V172 record provider 48/48 PASS,
  both before and after deployment (GCC/KCC x SIMH/AAP for provider).
- Complete hosted phase byte-identity gate PASS: 138 input/mode cases,
  24 separate-TU executions, 24 identifier and 24 UCN linkage profiles,
  180 constraint and 40 translation-limit diagnostics. PDP-6, KA10,
  KI10, KS10; integrated, core and full hosted phase paths.
- Fresh baseline and candidate KINIT/KCORE links on identical private
  V172 source: both images byte-identical across old KCC, V174 and V178.
- Twelve existing native PDP-6 ABI/pointer fixtures, optimized and
  unoptimized, SIMH and AAP: baseline 48/48, candidate 48/48 PASS.
  All 24 AAP linked DXRs byte-identical; total 18514 image words and
  401530 AAP instructions for each compiler. No size/step delta in this
  sample; not an exhaustive compiler cost proof. Wrong-code baseline
  V173 is not a valid speed comparison.

| Image | Words (octal) | BSS (octal) | Old vs V178 |
| --- | ---: | ---: | --- |
| KCORE | 026342 | 000416 | exact |
| KINIT | 075736 | 000745 | exact |
| Regular minimal DSH | 046705 | 000351 | exact |

KCORE SHA256 3110a9c2fc1c812397fb0ec0752208e5ccb1451a9e605674df23416045ec9463.
KINIT SHA256 fab0b097603eebe3fcad5aa01fd44814132ec46bfd814955039c766dfe62848b.
DSH SHA256 2afd0df33fbbeeca00491f8901008f7dc4dd40f6c92ca75db353a61018ab9533.
The regular minimal DSH image exceeds the unchanged EXEC gate 036000;
full regular image build was rejected. This predates the compiler repair.

## Guest V172

Private 96K SIMH disk boot uses newly generated V178 KINIT/KCORE boot
words in the previously qualified V166 guest packaging with explicit
compact DSH/DSHOVL02 fixture. Other guest programs reused. No EXEC gate
relaxation; not a fresh regular shell or complete system image claim.
The V172 guest C witness was compiled by GCC, running on the KCC kernel.
All six DCS probes PASS, including RECORD PASS, external TRUE, PS and
HALT. Postflight d6fsck: 179196 blocks, 240 FCBs, CLEAN. This establishes
ordinary record syscall semantics on the KCC-built kernel, not crash
atomicity, concurrent process writers or complete native KCC acceptance.

## Deployment

Only $PDP10_PREFIX/bin/kcc replaced atomically after successful bounded
qualification. Native bootstrap and runtime libraries unchanged. Local
KCC source commit 5bca714c09d4e2b63d327df6ab0fd820f3576600 (Theseus).
Old host SHA256 05451a81eba0cb4ad11130a63604956be4339d436ef8a9034f27babf67ba03a4.
Backup HOME/tmp/kcc-v178-qualification.Jxh7W5CF/promotion-v178/kcc-before-v178.
Working host compiler promotion, not final full matrix or native bootstrap
qualification. No push. V172 DAIMOS patch remains unapplied.

Evidence HOME/tmp/kcc-v178-qualification.Jxh7W5CF (phase.log, build.log,
kernel-build.log, baseline-kernel.log, image.log, baseline-userland.log,
cost-v178.txt, guest.log, matrix-baseline.log, matrix-candidate.log,
promotion-v178/), HOME/tmp/edcore-dsh-live-v4-kcc-off.KDO3VN,
HOME/tmp/d6fs-record-guest-v172.NN8szr, postinstall witnesses
HOME/tmp/kcc-index-store-v173.ZgfZNH and
HOME/tmp/d6fs-record-outcomes-v172.Zo72cv.
