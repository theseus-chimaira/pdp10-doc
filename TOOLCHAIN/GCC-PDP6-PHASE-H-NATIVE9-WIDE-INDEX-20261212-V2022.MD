# GCC PDP-6 Phase H: shared Native9 and wide-field index shifts V2022

## Lowering policy

V2012 extends the existing postreload dead-register Native9 symbolic
and frame rules to O2 as well as Os. Legality continues to use existing
peephole liveness, register exclusions, and effective-address overlap
checks. No preallocation or raw-wrap semantics are changed. O2/256
passes,60 changed objects,-288 words/-52,028,720 ticks/0 stack,zero
absolute losses, but four relative Os deficits (38 excess words).

V2013/V2014 apply the established signed-index LSH lowering to dynamic
packed wide fields. The residual is 0..35. A load uses bit-36 for the
complementary right shift, and a store shares -bit and 36-bit through
the indexed effective address. The existing constant-field paths,
physical access count and ordering, partial-word masks, and volatile
semantics are unchanged. A shared shift helper is used in both levels.
Os256 saves628 words/114,082,650 ticks/2 aggregate peak-stack words;
O2/256 saves498 words/119,196,958 ticks/0 stack relative to V2012.
No absolute losses. Wide-grid size ranks reclose.

## Qualification

V2015/V2016 H1024 each PASS,76 changed objects relative to V2005.
Nofold -1414 resident words/-285,308,328 modeled ticks/-2 stack;
legacy -1414/-283,217,698/-2. G462 exact assembly identity to V2005.
V2018 reuses the established V202/V203 physical observer for both
compilers, both ABIs and architectures, O2 and Os:32 profiles PASS,
512 marked intervals and1584 ordered requests. All16 candidate whole
objects match measured H objects exactly. Existing Native9 frame and
symbolic controls (V2019/V2020) each pass32 guest checks. V373 passes
all eight corrected cases and reproduces all eight expected control
failures.

## Remaining relative ranks

O1 satisfies all256 comparisons. O2 has132 remaining violations and16
ties per mode. Os has two violations and34 ties per mode, each two
words in base DI Roots (71/72). The approved V1809 phase policy allows
these relative deficits during development, not absolute regressions.
Retain V2011 as the exact zero-Os-rank reference. Reconcile DI Roots
and continue the O2 control-flow and MOVE investigation. Independent
KCC comparison and consolidated release qualification remain open.
Installed V375 unchanged; V2014 is a private scoped candidate.

Manifest PDP6-GCC-PHASE-H-NATIVE9-WIDE-INDEX-20261212-V2022.json
SHA256 ed53d062e5ac4013c6dcf5155cf934de4d23ab27df6d8a560578bd9408643003.
