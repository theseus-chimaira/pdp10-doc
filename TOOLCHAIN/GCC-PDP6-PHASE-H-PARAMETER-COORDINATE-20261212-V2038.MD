# GCC PDP-6 Phase H: direct parameter pair coordinates V2038

## Lowering and PRE policy

The V2032 direct physical-coordinate path applies to dynamically indexed,
byte-aligned full-word pairs in word-addressed by-value parameters whose
existing declaration RTL is a memory home. Reuse the existing word
quotient and physical bit residual; no architectural byte pointer is
needed. Use the existing pair transfer, retaining the zero-residual
branch and physical access order. The even-residue scalar special case
remains limited to scalar width. Os applies this to loads and stores;
O2 applies it to loads. The unrestricted O2 transfer of both paths
reopened the two Base DI Roots size ranks despite absolute improvements.
The load-only speed selection retains size-rank closure and removes two
speed deficits relative to the Os-only candidate.

V2023 increases the existing bounded single-deletion PRE span from56
to72 compact RTL instruction positions. The 96 variant is object
identical; use the smaller bound. Existing CFG join, no-call and no-edge
insertion requirements are unchanged. Four parameter-array profiles
save16 words and6,292,248 ticks in total.

## Qualification

V2033/V2034 H1024 each PASS,36 changed objects (20 Os,16 O2).
Relative to V2022, nofold -344 resident words/-39,277,324 model ticks/0
stack; legacy -344/-39,230,695/0. No absolute regressions. All462 G
assemblies are exact to V2022. V373 passes all eight corrected cases
and reproduces the eight expected control failures. V202/V203 transaction
objects remain identical in both DAS modes; the previous observation
is retained by identity, not a fresh parameter-specific observation.

O1 and Os satisfy all256 comparisons. O2 has132 remaining violations
and16 ties per mode. The positive O2 gap increases as Os improves;
the count of violations is unchanged relative to V2022. Do not equate
absolute improvements with completion of the relative phase policy.

Late global dead-code refresh was neutral (V2025, after correcting
the initial incomplete link). Register-slice bypass caused32 absolute
losses. Broad signed pair-store counts caused8 timing losses. The
initial loop-invariant immediate probe was neutral. None of these
experiments is included. V2032 is a private scoped candidate; installed
V375 unchanged. Independent KCC, broader physical observations and
consolidated release remain open.

Manifest PDP6-GCC-PHASE-H-PARAMETER-COORDINATE-20261212-V2038.json
SHA256 e98cd81425752944181d46c7fe22cde559cf9431e8ad40d55431b8dcecf99762.
