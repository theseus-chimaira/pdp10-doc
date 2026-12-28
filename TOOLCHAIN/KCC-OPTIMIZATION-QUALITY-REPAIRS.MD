# KCC optimization quality repairs

## Implementation (2026-12-28)

KCC main a64d9e9ff1ccc505365c40483c502b1c2e62a117 and
pdp10-testkit main bac1a711d4c654d927e4dfc416f1c1e5d9be5942
repair the measured early-target optimization regressions, without
weakening size, stack, timing or semantic acceptance.

- Local symbol addresses in ADD/SUB/CAM use their equivalent
  immediate forms without a late, unaccounted clobber of AC16.
  The boolean immediate-op conversion is shared by the monolithic
  and split compiler phases.
- The private PDP-6 ADJBP helper uses two caller-owned memory slots
  and a three-word local frame. It updates the pointer slot in place,
  preserves AC13/14, and never needs to treat accumulators as
  low-core memory. Later targets retain the register helper ABI
  with a five-word frame. The assembly Policy verifies the new
  stack layout, balanced allocation and register preservation.
- Loop induction reserves a second address register only for
  repeated local word-array references; static arrays already
  admit indexed symbol addressing, and dynamic frames do not buy
  another optional fixed stack word.
- Left-associated scalar integer call chains retain left-first
  evaluation when their left operand already starts with a call.
  This prevents simultaneous live right-hand results.
- Address formation walks nested direct aggregate members without
  spuriously reading a volatile designated object, retaining
  actual pointer-expression side effects.
- GNU undeclared calls to exit, _Exit and abort acquire their
  library prototypes; undeclared printf and fprintf acquire the
  variadic ABI. Explicit declarations and local definitions already
  in scope take precedence. The existing GNU builtin handling and
  late _exit binding remain intact.

The last timing regression exposed a correctness defect: an undeclared
printf was called through the unprototyped register convention, with
incorrect printed arguments even though the previous exit-status oracle
passed. The new implicit-stdio test checks the return values and the
existing stream test verifies exact output. The new local-symbol-address
test verifies direct instructions and absence of the AC16 clobber.

## Qualification

The original handoff had 59 required peak-stack and nine required
timing failures, spanning 35 distinct sources and 68 optimization
pairs. The final candidate, staged together with its rebuilt
freestanding archives on DevSpace2 (Android AArch64), was replayed
using the existing Policy and AAP logical-tick measurement.

| Required metric | Passing pairs | Failures | Unverified |
| --- | ---: | ---: | ---: |
| Correctness | 68 | 0 | 0 |
| Peak stack words | 68 | 0 | 0 |
| Resident words | 68 | 0 | 0 |
| Object words | 68 | 0 | 0 |
| AAP logical ticks | 68 | 0 | 0 |

All 136 AAP execution cells had instruction-boundary AC17
high-water coverage. For the final repaired case 20020406-1.c,
PDP-6 native noopt to opt: object 475 to 295 words, resident
8144 to 7953 words, peak stack 130 to 110 words, and logical ticks
71371207 to 70572695. This compares optimization modes within
the candidate, not competing compilers or physical elapsed times.

Additional qualification:

- 196/196 affected-cell SIMH replay, across applicable target profiles.
- 282/282 installed code-generation Policy cells; 60 source contracts
  and 673 rejected deliberate mutations or mode mismatches.
- 144 declaration/linkage controls, 16 full split-pipeline executions,
  and rejection of two obsolete stream versions.
- 22/22 explicit GNU stdio and 22/22 implicit variadic stdio exact
  transcripts with the rebuilt runtime. The implicit test failed
  all four PDP-6 cells before the prototype fix.
- Two local-symbol and two ADJBP helper installed smoke cells passed.

All eight freestanding archives were rebuilt. Six were byte-identical
to the previous DevSpace2 installation; the integer and floating-point
formatters changed and were requalified. The host binary and all eight
installed archives match the qualified build.

The raw replay and audit remain on DevSpace2 in the qualification
directory recorded by ~/tmp/kcc-qualification-current: runtime-aap-aap-v1,
runtime-audit, final-simh, final-noreturn.log, stage-stdio-final.log,
and installed-policy.log. The earlier saved sweep was not replaced.

This is scoped qualification of the identified failures, not a new
full compiler sweep, RTL run, or DAIMOS release requalification.

## Host deployment

DevSpace2, Charybdis and Phoinix rebuilt/installed KCC and its
freestanding runtime and passed installed smoke tests. Charybdis
required the missing PDP-6 SIMH executable to be built. Its
glibc 2.36 build exposed unportable strlcpy calls in sim_sock.c.
The separate sims commit 35034314f9cc038723526f330130c31fae5560cc
uses bounded standard snprintf calls, and SIMH register sanity
checks and all 12 KCC smoke cells passed. This is a local Charybdis
commit; GitHub denied permission to push the sims repository.
No KCC or testkit push was blocked.

Kerberos also built and installed the same KCC source and all eight
freestanding archives. SHA-256 comparison confirmed that every one
of the eight runtime archives is identical across all four hosts.
The host compiler executables are native to their respective OS/CPU.
Basilisk was unreachable, and the already-offline Alekto and Medousa
were not included.

### Unix-host Make portability (2026-12-28)

KCC main 533073cdf9d9e30a2d6ba2da2893a5282afd497b makes the
Unix-host cross.mk and native.mk recipes independent of GNU Make's
$^, explicit-rule $< and filter-out expansion. Input order is retained;
the DAIMOS-native daimos.mk and build.sh are unchanged. The OpenBSD
native make previously linked without object arguments. The ordinary
build.sh now completes on Kerberos with native Make, including all
eight freestanding archives. The installed binary and all eight
archives match the build artifacts, and an installed KCC PDP-6
assembly-generation smoke test passes. Charybdis, Phoinix and
DevSpace2 pulled the Makefile-only commit and their focused dry runs
passed; their installed KCC also passes the compilation smoke test on
Phoinix and DevSpace2. No KCC rebuild was requested on these other
hosts for the Makefile-only change. The native DAIMOS bootstrap and
full compiler matrix are not requalified by these checks.
Evidence: Kerberos HOME/tmp/kcc-bsd-repair.log and the corresponding
build directory named in that log.
