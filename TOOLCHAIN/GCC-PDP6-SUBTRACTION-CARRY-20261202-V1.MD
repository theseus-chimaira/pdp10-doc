# PDP-6 subtraction carry semantics (2026-12-02)

PDP-6 subtraction complements the minuend, adds the subtrahend,
then complements the result. PDP-10 subtraction instead adds the
complemented subtrahend plus one. The two carry flags consequently
have opposite polarity for subtraction; addition is unchanged.
The historical compatibility note explicitly documents this difference:
https://www.saildart.org/10TO6.TED%5BH%2CDOC%5D

AAP's pulse-level arithmetic already implements the PDP-6 behavior.
SIMH's PDP-6 build used the later PDP-10 flags, masking a corresponding
GCC code-generation defect. The SIMH SUB path now complements both
computed carries only for PDP-6 before setting sticky flags. The XOR
used for overflow detection is unaffected. No AAP arithmetic change
was required.

GCC distinguishes explicitly selected native 166/PDP-6 from the
portable base target. Native 71-bit subtraction branches on borrow;
portable subtraction uses complement, ADD, complement for the low
word, with the common ADD carry semantics. Negative small constants
use ADD with a negative literal in portable code. Native later CPU
sequences retain their previous semantics. The machine-description
length attributes account for the differing sequences. No extra
scratch accumulator or runtime helper is introduced.

Verification: 50/86 outstanding AAP runtime cells recovered, leaving
36 division-related cells. The 428-cell GCC guard set, including wide
arithmetic across profiles and the earlier VLA/prototype regressions,
passed under the corrected SIMH PDP-6 and other SIMH CPU builds.
Raw carry tests independently check result words and carry flags on
AAP and SIMH, using PDP-6-specific expectations for SUB.

Evidence: HOME/tmp/gcc-pdp6-borrow-v1.j2lQCq and
HOME/tmp/p10-simh-pdp6-carry-v1.agxBup.
The verified compiler (including the earlier VLA/prototype repairs)
and the normal-feature SIMH PDP-6 build were installed atomically
with previous binaries retained in those evidence directories.
Installed cc1 SHA256:
0b44aaba9839da0fb540521b351ca977308ec5c6d0bf0cac62bcc92d5d715f2e
Installed SIMH PDP-6 SHA256:
c74a031d8d4307a00942499a334ab237373299ad3ca439914d3eb45d9ba72656
All 59 installed-backend regression checks passed; evidence:
HOME/tmp/p10run-backend-regression-v1.vk8m_9z5.
This is targeted verification, not a new complete matrix sweep.

## Integration update (2026-12-04)

The previously pending arithmetic corrections and relevant backend tests
are committed and clean-build validated in
GCC-PDP6-NATIVE-INTEGRATION-20261204-V44.MD. The installed-binary hashes
and verification status above describe the original December 2 work.
