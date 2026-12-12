# GCC PDP-6 Phase H: signed wide-field residual V2054

## Lowering policy

For dynamic partial wide-field stores at Os on local Type166,
form the signed residual P-(27+intra-byte bit offset) directly.
Reuse the existing signed-index shifts. Reverse the middle-word
threshold comparison; the aligned case, equality test and physical
access count and ordering remain unchanged. The nonnegative-residual
interface remains a wrapper for existing callers. No new verification
scheme is introduced.

## Qualification

V2048/V2049 H1024 each PASS,12 changed exclusively Os. Both DAS
modes save504 resident words,81,816,492 model ticks and8 summed
peak-stack words relative to V2046. No absolute regressions.
All462 G assemblies match V2046. Existing V202/V203 physical
observer V2051 passes32 profiles,512 marked intervals and1584
ordered requests; all16 candidate whole objects match H exactly.
V373 reproduces eight expected control failures and eight corrected
passes. No fresh parameter-specific physical observation.

O1 and Os satisfy all256 comparisons. Os has34 ties. O2 has132
remaining violations and16 ties. Positive nofold gap3,283,179,400
ticks, legacy3,284,718,788 ticks. V2053 extending signed residual
lowering to O2 passes256,12 changed, saving504 words/69,412,456
ticks/8 summed stack words without absolute losses, but reopens
two one-word Wide Transactions71 size ranks. Retain V2047 as
the qualified closed-size reference; V2053 remains a diagnostic.

Fresh independent KCC comparison and consolidated clean release
qualification remain open. No production installation; V375 unchanged.

Manifest PDP6-GCC-PHASE-H-WIDE-SIGNED-RESIDUAL-20261212-V2054.json
SHA256 6b25131c93fdb86b559524cee86e0edf849ef389a103dd6ea67b24ff1ffde75b.
