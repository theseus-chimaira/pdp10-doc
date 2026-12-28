# GCC optimization quality repairs

## Implementation and scope

The compiler changes address size-policy transition failures on
early PDP-10 target profiles. They were qualified in a staged prefix on Basilisk before installation
there on 2026-12-23. This is not a released toolchain.

- Early-target loop header copying is suppressed when duplicating
  a long RTL header containing a mandatory memory store. Short
  and pure headers, extended addressing and KL10+ remain outside
  this restriction.
- Target peepholes simplify a sign-bit XOR bias on a nonnegative
  masked operand compared with a negative signed bound. The mask
  is retained, and the bound is adjusted instead of performing
  an unnecessary XOR. Separate scratch results are eliminated
  only when dead.
- Optimized bare early D-format multiplication and division by
  positive constant powers of two use the separate libgcc
  __pdp10_dfscale member. See the [softdf reference](GCC-PDP10-SOFTDF-20261203-V1.MD)
  for its ABI and representation behavior. The test
  tests/semantic/regression/gcc-soft-dfscale.c compares constant
  scaling against ordinary arithmetic using volatile factors,
  including signs, zero, noncanonical fractions and exponent wrap.
- Size optimization can move a narrowly recognized invariant
  byte-pointer reconstruction group in a short call-free loop,
  subject to the existing loop-invariance proof. This includes
  position/size extraction, bounded IBP operations and a dependent
  typed merge; it is not unrestricted invariant motion.
- Prior repairs in the same candidate address built-in memory and
  string expansion and block layout.

The policy exception for GCC 20010119-1.c is not a compiler fix:
__OPTIMIZE__ changes the workload. Its semantic checks remain
mandatory, as specified by OPTIMIZATION_PROFILE_SEMANTIC_ONLY.tsv.

## Measured acceptance (2026-12-23)

Evidence below is scoped to the staged compiler and matching staged
runtime on Basilisk, compared with the installed baseline.
Size-only runs measure test object words and linked resident words;
AAP runs also measure logical ticks and peak stack. Counts are
policy comparison failures, not distinct sources or executions.

| Replay | Passing execution cells (candidate) | Baseline failures | Candidate failures | New failures |
| --- | ---: | ---: | ---: | ---: |
| Original targeted size-policy replay | 120/120 | 104 | 0 | 0 |
| Expanded late-source size replay | 80/80 | 51 | 20 | 0 |
| Expanded AAP timing/size/stack replay | 16/16 | 20 | 11 | 0 |
| Broader size-only guard | 404/404 | 134 | 50 | 0 |

All replay comparisons had zero unverified rows. The original
104 rows comprise 96 repaired by compiler changes and eight
excluded from resource comparison for the explicitly approved
profile-dependent source. The two additional setjmp size
transition failures are also resolved. All four early bare runtime
archive builds completed; the new scaling regression passed all
20 selected simulator executions.

Representative PDP-6 measurements:

- 990222-1.c: object/resident words at O1/O2/Os are each 34/560
  in the candidate; installed values were 47/573, 49/575, and
  47/573 respectively.
- fp_struct_array_call_more.c (O1): resident 1509 to 1250,
  peak stack 53 to 40, AAP ticks 15840517 to 12428930.
- built-in-setjmp.c (Os): resident 642 to 641 and AAP ticks
  9848225 to 5494994. All its measured optimization transition
  gates pass.

The scoped raw reports and matching audits originally resided in the test kit at
workdir/optimization-small-recheck (final-candidate, late-final,
late-timing-final-aap-v1, final-guard, and their baseline and audit
directories). These reports were scoped evidence, not a full sweep;
the workdir was subsequently reset for the fresh sweep.

## Deployment boundary

Passing within-compiler optimization comparisons is not the same
as beating the installed compiler in every profile. Previous
memory/string expansion changes have measured absolute performance
tradeoffs relative to the installed optimized profiles, including
slower string comparisons and aligned memory operations. Setjmp
O1 and O2 also measure slightly slower than installed despite the
large Os improvement. Remaining failures in the expanded replays
were already present in the baseline.

The compiler and four matching libgcc variants are now installed
on Basilisk. The restricted GCC sweep covers all applicable profiles:
41636 SIMH cells (PDP-6 and KA10) and 9267 AAP semantic cells (PDP-6).
All checkpoints pass after the eight wkali-1.c failures were replayed
with updated DAS (see WEAK-SYMBOLS.MD). The other cells used the earlier
DAS installation. Reports are in workdir/sweep and workdir/sweep-aap-v1.

Full optimization-policy re-audit, absolute per-profile qualification,
consumer coverage and release qualification remain open. No DAIMOS
source was changed.

## O0 to O1 qualification (2026-12-24)

The staged GCC candidate based on 7b513d7b repairs all 18 measured
O0-to-O1 failures in the December 23 PDP-6 AAP sweep. No policy
threshold, test workload, runtime library or emulator was changed.

The changes model full pseudo-pair loads as complete definitions,
preserve native word-pointer alignment, avoid unnecessary call-spanning
CSE carriers and conditional loop temporaries, and consolidate ignored
constant fputs output into one fwrite object on early machines.
The call-local DF add/subtract treatment deliberately trades occasional
recomputation for RAM: 960215-1.c and regstack-1.c each use 14 fewer
peak stack words and six fewer object words than the prior O1 candidate.
Their AAP execution is approximately 11-14 percent slower than that
candidate, but still faster than O0. The native stdio-opt-1.c O1
execution drops from 9786667 to 8909857 ticks (O0: 9036812).

The final focused replay passed 72 AAP and 156 SIMH cells. Comparing
16008 distinct archived positive O0/O1 compiler commands produced
14732 identical assembly results and 1276 changes across 320 sources,
with no compilation errors. Earlier targeted guards and the final
cumulative replay cover the changed sources; the final cumulative
replay passed 424/424 AAP and 2112/2112 SIMH executions. Its semantic
audit has no measured transition failures; two AAP stack comparisons
for 20011008-3.c remain unavailable.

Reconciling the original audits with the subsequent scoped replays
gives zero measured O0-to-O1 failures: 2308 AAP object, resident and
tick comparisons each pass, along with 2291 measured stack comparisons;
17 pre-existing stack comparisons remain unverified. SIMH has 5433
passing object and resident comparisons each. This is a differential
qualification, not a new complete emulator sweep. No timing or stack
claim is made from the SIMH size-only audit.

The staged cc1 SHA-256 is
d7c6801a9d489889966718bb098d2ccb3eb799b43d8a1db99ae178b52729bede.
Evidence remains in pdp10-testkit workdir/o1-recheck, alongside the
original sweep archives. No installation or release follows from this
scope; Os and O2 policy transitions remain separate work.

## O0-to-Os focused repair (2026-12-24)

All 26 original measured O0-to-Os failures have been cleared in the
focused 48-cell AAP replay.  The 24 paired workloads pass object,
resident and timing gates and all 24 have verified, nonincreasing stack.
The direct frame-address change also passes 40/40 AAP and 108/108 SIMH
affected-source guard executions, with no measured O0-to-Os failures.
The large memcpy workload has no verified AAP stack high-water; that
pre-existing limitation is not a measured pass.

The final six failures were saved-AC increases in string-opt-7.c,
string-opt-10.c and string-opt-12.c.  Aligned builtins now use the
fixed word address of a declared native-character stack array directly
when optimizing for size, preserving the original C byte pointer if
the result is needed.  The change avoids keeping both pointer
representations live across returning calls.  The three tests save
one peak stack word each, and 8, 2 and 19 resident words respectively
versus the previous Os compiler.  All three also become faster.

Earlier Os repairs extend the call-local DF handling, keep short-lived
direct word loads local to their call arguments, and eliminate an
increment/deposit/branch sequence in the packed-bit size loop.  The
packed-exact16 timing drops from 1648586 to 1488786 logical ticks
(O0: 1600481), at the cost of one additional Os static code word.

The focused qualified compiler cc1 SHA-256 is
2072a87514e26420cf2f9d8ae6302a0f1f5b0beed055f49ace9526f241808da4.
Comparing 24044 distinct archived positive O0/O1/Os compilation
commands against this compiler identifies 1846 changed results across
409 sources and no errors.  The cumulative affected-source replays
give 1087/1087 AAP functional passes.  Matching the original
archive with all changed-source AAP replays gives zero measured
O0-to-Os and O0-to-O1 failures (2308 object, resident and timing
comparisons each, and 2291 measured stack comparisons per transition).
The cumulative SIMH replay finished 4606/4606, with zero measured
O0-to-O1 or O0-to-Os object/resident failures in 5433 comparisons
per metric per transition. Evidence remains in pdp10-testkit
workdir/os-recheck.

## O1 to Os: independent call-live bit carriers

The O1-to-Os policy now gates object words, linked resident words and
peak stack; timing remains diagnostic. With the biased GIV size-cost
repair included, the differential AAP baseline has 330 stack, 106
object and 106 resident failures. SIMH has 286 object and 286 resident
failures (stack is not measured by this size-only audit).

On the early machine, retaining a one-bit argument across a returning
call can prevent direct TRNE/TRNN selection and force another saved
AC. CSE now expires the originally dead low-half single-bit argument
carrier at the call using the existing equivalence and usage lists.
GCSE also recognizes immediate local argument/branch consumers in
its profitability filter. This does not disable GCSE or change its
availability proof.

The final candidate changes 11 of 8061 archived positive Os compiler
commands, covering seven sources, with no compiler errors. All 24 AAP
and 66 SIMH affected-source replays pass. The differential AAP audit
clears two peak stack and four size/resident failures; no new policy
failures occur. Guarded returning calls improve from 9 to 7 peak
stack words, terminal fan-in from 12 to 9, and the return-chain switch
from 15 to 14 (the O1 baseline). The latter clears both AAP profiles.
The guarded returning-call object size improves from 125 to 122
words. SIMH clears four size/resident failures.

Remaining O1-to-Os measured failures: AAP 328 stack, 104 object, 104
resident; SIMH 284 object and 284 resident. Thirteen AAP stack
comparisons remain unverified. O2 work is deferred. This is a
differential archive re-audit, not a new complete sweep. The compiler
commit is 3497dcd2 and the policy commit is 96c4c360. The candidate
cc1 SHA-256 is e47be1acd7a185c1fc2ab2cdc250399b928aec35864c890b7c9e6dbe2152059d.
The testkit retains the original sweep archives and new replay evidence.

## O1 to Os: terminal-branch direct-load carriers

A fixed-symbol load and a copy of that load have the same instruction
count on the early machines, but keeping the value in an accumulator
across a chain of terminal diagnostic branches can increase saved
register pressure. Size-mode CSE expires originally dead double-word
load carriers in straight-line terminal-call chains. Classic GCSE
declines the unprofitable reuse of fixed direct loads; PRE applies
the same profitability decision to actual double-word deletion chains
without edge insertion. Availability, alias and volatility checks
remain unchanged.

For 20020226-1.c both PDP-6 profiles improve from 8 to 2 peak stack
words (O1: 2), 306 to 300 object words (O1: 301), and 832 to 826
resident words (O1: 827). The other affected source, string-opt-8.c,
improves from 102 to 101 object words on the base/PDP-6 profiles
(O1: 94); it remains a size failure. Native KA10 profiles are unchanged.

The candidate changes 4 of 8061 distinct archived positive Os compiler
commands across two sources, with no compiler errors. All 12 AAP and
30 SIMH affected-source executions pass. No new measured policy
failures or unverified comparisons arise; six metric violations
clear in each backend. The differential AAP totals are 326 stack,
102 object and 102 resident failures, with 13 unverified stack
comparisons. SIMH totals are 281 object and 281 resident failures.
O0-to-O1 and O0-to-Os still have zero measured failures. O2 remains
deferred. This is a differential archive re-audit, not a clean sweep.

Evidence: pdp10-testkit workdir/os-recheck/terminal-pre-guard-aap-v1,
terminal-pre-guard-simh and their corresponding audit directories.
Candidate cc1 SHA-256:
34a45dcfdcbc3ec55d92725fcc111b85419dedeac48cb6c75889add34cad6aeb.
The qualified compiler is GCC master 528cf258, committed and pushed.
The native builds are installed under the local toolchain prefix on
Basilisk, Charybdis, Phoinix, Kerberos, DevSpace2 (Termux), and the
ARMv7 Tab 3. All six produce byte-identical Os PDP-6 assembly for the
rotate test. Basilisk's installed AAP run reproduces all 168 qualified
comparison rows; Charybdis also passes all 12 affected-source AAP
executions and matches the three rotate policy metrics in each profile.
The Tab 3 needed its existing toolchain bin directory added to PATH
for the libgcc archive step. Kerberos used the existing isolated source
worktree; its original dirty checkout remains untouched.

Build stdout and stderr are retained in each host's
$HOME/tmp/pdp10-gcc-terminal-deploy.log. Native compiler commands are
also replayed without the inherited -w and -Wno-* diagnostic
suppression, into separate temporary objects (not installed), with
logs and a source/status/warning-line index in
$HOME/tmp/gcc-terminal-warnings. The logs distinguish the original
build diagnostics from the supplementary warning replay. They are
not counts of distinct defects.

## O0 to O1: early-target size repair (2026-12-27)

The archived PDP-6/KA10 source-only sweep contained 19 O0-to-O1,
19 O0-to-Os and five O2-to-Os object-size violations in five
sources. The historical installed compiler and a rebuilt source
baseline (7486fd6d) reproduced all 43. The qualified GCC changes
address the causes rather than relax optimization policy:

- Limit optional expansion of large public function bodies that
  must also be emitted out of line, including cumulative sibling
  inline expansions, in RAM-first profiles.
- Preserve explicitly declared GNU labels, but allocate nonlocal
  goto state only for labels actually targeted from a nested function.
- Price a complete division/remainder sequence when considering
  loop header copying. Avoid duplicating it on early machines even
  at O2: duplicated register pairs can introduce recurring copies.
- Shorten call-crossing register lifetimes by moving existing pure
  reductions of independent, single-use word arguments before a
  call, with the original arithmetic ordering and control-flow
  checks intact.
- Permit a single-use invariant sign-bit bias of an unsigned word
  comparison to move out of a call-free, nonnested loop at Os,
  only where the original operand does not need a competing live
  register.

All 84 selected code-generation cells pass the existing object-size
comparisons: all 43 original failure rows are resolved. O1/O2 size
rank remains diagnostic. For parms.c, the original PDP-6 O0/O1/O2/Os
word counts 46/48/68/48 become 46/42/68/40.

Qualification used a verified source baseline with the correct
freestanding prefix, separate revision-specific output directories,
unchanged policy, and the original semantic oracles. The 388-cell
SIMH guard passed all executions. Subsequent narrow fixes changed
five Os and five O2 cells of the division-loop fixture; their
re-execution passed, and the other assembly outputs were identical.
The final reviewed compiler reproduced all 472 codegen and semantic
assembly outputs of the qualified candidate byte for byte. The two
new division and call-lifetime fixtures have zero object/resident
size failures across all 40 PDP-6/KA10 SIMH cells.

The final installed smoke checks reproduced the qualified Policy
comparisons exactly: 40/40 SIMH, 36/36 profiled AAP and 52/52 KA10 PCjs
semantic executions. AAP had 36/36 stack measurements and no
unverified comparisons; its 30 baseline metric failures fell to 12,
with no new or worsened rows. The division-loop fixture measures
1,443,522 AAP logical ticks at O1, O2 and Os in both PDP-6 families.
The 20 KCC compatibility smoke cells also passed. All four libgcc
multilib archives and the shared native KCC freestanding runtime
retained their previous SHA-256 digests.

Qualified GCC master: 63242281; testkit main: df7b8e97. Installed
cc1 SHA-256 on DevSpace2:
40d7dc027c6dfe25fd89641c9d44cfa9ddbb823e7279dc7e5d509cc8db7188c3.
The old installed compiler, installation manifest, build/warning
logs, and targeted evidence are retained under
$HOME/tmp/optimization-baseline.AMcFRx on DevSpace2. The historical
sweep archives were not modified. No RTL backend was used.

This completes the archived O0-to-O1 and O0-to-Os size repair, not
an entire new sweep or full optimization-policy qualification.
Existing O1-to-Os and O2-to-Os size, stack and timing work remains.

## O1 to Os: destructive aggregate-call BLT carriers (2026-12-27)

The four ABI torture cases abi_call_torture_{04,08,12,16}.c
each load and pass a three-word aggregate repeatedly. With the
installed first-stage baseline (63242281), each of the 20 early
target/family combinations measures 140 object words at O1 and 147
at Os, with seven additional linked resident words. AAP also
reproduces the O1-to-Os and O1-to-O2 peak stack regressions.

BLT's effective end address is now retained directly where valid
in local addressing, including an indexed frame address. Both
block copy and clear share the lowering helper; the existing
fallback remains for addresses that cannot be represented directly.
The destructive two-instruction BLT control-word preparation has
also been priced consistently by classic GCSE and PRE. Reusing
short groups of such controls across calls requires copies plus
a live saved accumulator; the local sequences cost no more for
up to four immediate destructive uses. This applies to early
PDP-6 and KA10 size and speed profiles, without altering legality,
volatile operations or memory aliasing rules.

The qualified result for the four ABI cases at PDP-6 native
O0/O1/O2/Os is 206/140/141/140 object words. O1 and Os both use
665 resident words and 23 peak stack words. Across the four
cases, all 40 O1-to-Os object/resident failures and all 16
O1-to-Os/O1-to-O2 stack failures are resolved. AAP retained 16
inherited O2 timing failures: both O1-to-O2 and Os-to-O2 timing
deltas improved, with approximately 4,585 additional logical
ticks remaining. No valid policy rule was weakened.

All 80 SIMH, 32 AAP and 48 PCjs ABI executions passed. A further
780 source-only cells covered the previous repair groups and
23 existing copy/clear-related sources. The previous 472
assembly files were byte-identical. Of the 308 additional
BLT guard cells, 49 changed, all becoming smaller. The 14
affected sources were replayed at every supported profile:
180/180 SIMH and 80/80 AAP passed. Their existing size failures
did not increase, and one additional inherited AAP stack
failure (gcc-blt-memory-effects-v59y.c, gcc-base PDP-6, Os-to-O2)
was removed. Therefore 57 distinct archived required metric
rows are resolved by this group, in addition to the prior 43.
The remaining inherited failures are not a fresh global count.

Qualified GCC master: c957bb2af67b504c964b684886a29970c2b2b94f.
The installed DevSpace2 cc1 SHA-256 is
f81280dd57257b1e3ef5d125a6880521287149fceb079cac26d92fd4409ae9a5.
Of the 197 paths in the verified installation manifest,
only cc1 changed; every libgcc archive, freestanding KCC
runtime file and header retained its digest. Installed smoke
re-executed one ABI case across all 20 SIMH, 8 AAP and 12 PCjs
cells, and exactly reproduced all 300 qualified Policy
comparison rows. The pre-install backup, all candidate builds,
warnings, test logs and audits are retained under
$HOME/tmp/optimization-baseline.AMcFRx/os-repair on DevSpace2.
The original sweep archives are untouched. No RTL was used.
This is a targeted repair, not full-sweep qualification.

## O1 to Os: indexed-load register pressure (2026-12-27)

The 4096-comparison upstream 20001226-1.c source reproduces all
ten archived O1-to-Os and O2-to-Os object-size violations on the
verified c957bb2a installed compiler. Classic GCSE extends 64
indexed word loads across long control-flow regions, despite
only 14 allocatable accumulators. The subsequent size PRE pass
can recreate the same carriers even when classic GCSE rejects
them. O2 PRE has a related pressure problem.

The new shared profitability check estimates overlapping ranges
of available and anticipatable ordinary indexed SImode loads,
using the target's actual fixed-register set. A direct load and a
register copy both cost one MOVE; if the candidate carriers alone
exceed the entire allocatable register set, retaining all of them
can introduce stores, reloads and stack slots. The check applies
to classic GCSE and fully redundant PRE, ignoring expressions
already rejected or requiring edge insertion. It does not change
dataflow legality or aliasing and does not disable GCSE globally.

Original and qualified object sizes (PDP-6 native):

| Profile | Baseline | Qualified |
| --- | ---: | ---: |
| O0 | 40725 | 40725 |
| O1 | 17577 | 17577 |
| O2 | 19638 | 18972 |
| Os | 19746 | 17408 |

All twenty original source-only cells compile and assemble, with
zero required size regressions across the five PDP-6/KA10
compiler families. The KA10 native and PDP-10 families emit
17422 Os words, previously 19748. The maximum saving in the
original source is 2338 words. All 430 O2/Os guard outputs of
the earlier repairs are byte-identical; the 585 cells for 51
other archived O1-to-Os size-failure sources are also unchanged.
All 185 inherited size-failure rows in that latter scope are
unchanged; no new or worsened required size rule was measured.

The new GCC indexed-load-pressure fixture checks equal, greater,
less, late-group, signed and aliasing outcomes. It passes 20/20
SIMH, 8/8 AAP and 12/12 PCjs cases. Its baseline O2-to-Os
object/resident failures fall from ten to zero on SIMH. The
PDP-6 native O1/O2/Os object counts become 8313/6786/6525.
AAP Os peak stack falls from 33 to 5 words and O2 from 51 or 57
to 6; O1 remains 3. Twelve inherited AAP required failures
fall to six, with no new or worsened rows. These residual
stack differences remain open for the stack-repair phase.

Qualified GCC master: 8494f8fc36272756851e7adf4b8a26a219ab6050.
Testkit main: 40794ea33ea0b0fc11471b072780f677a013ed15.
Installed DevSpace2 cc1 SHA-256:
164da6bad4d65325548634f1c67143b1585847d65f5924475be23daf11daee51.
Only cc1 changed in the verified 197-path installation manifest;
the runtime libraries and headers remained byte-identical.
The installed original comparison-chain source-only run matched
all twenty qualified assembly and object outputs. Installed
fixture SIMH, AAP and PCjs repeated all forty semantic cells
and exactly matched all 300 qualified Policy comparison rows.
The backup, warning logs and targeted archives are retained in
$HOME/tmp/optimization-baseline.AMcFRx/compare-chain-analysis.

The three December 27 groups resolve 110 distinct required rows
in the original handoff. This is scoped qualification, not a
fresh full-sweep remaining-failure count. Remaining O1-to-Os
and O2-to-Os size, stack and timing causes are open. Original
archives were preserved and RTL was excluded.

## O1 to Os: local byte-pointer accumulator ties (2026-12-28)

The upstream charp-conversion.c code-generation test reproduces
six archived O1-to-Os and O2-to-Os object-size violations on
PDP-6/KA10 local addressing. Its size optimization was losing
destructive accumulator ties in two independent RTL passes.
Classic GCSE propagated only the input of an in-place pointer
addition immediately followed by the descriptor merge, keeping
the original pointer live across the residual advance. Backward
regmove discarded a tied local byte-index quotient when merging
its result into a nonlocal pointer accumulator.

GCSE now preserves the tied pointer addition when the adjacent
recognized descriptor merge consumes both the destination and
the carrier. Regmove preserves an in-place native shift whose
local result dies at the addition and whose reaching definition
is an incoming argument accumulator. Both profitability checks
are restricted to nonextended PDP-6/KA10 addressing at Os and
O2 or higher. They retain the existing dataflow and aliasing
rules and do not disable either optimization pass.

Object size in target words, before and after qualification:

| Target/family | O1 | Old O2 | New O2 | Old Os | New Os |
| --- | ---: | ---: | ---: | ---: | ---: |
| PDP-6 base | 6334 | 6418 | 6374 | 6442 | 6324 |
| KA10 base | 6334 | 6418 | 6374 | 6442 | 6324 |
| KA10 PDP-10 | 6315 | 6400 | 6372 | 6424 | 6306 |

All 12 final source-only cells compile and assemble. All six
original size violations are removed, saving 118 words in
each Os cell. O0 and O1 sizes are unchanged. The new GCC
pointer-accumulator-coalescing regression checks constant
6-bit-byte residuals, signed dynamic 9-bit-byte advances,
reads, writes, zero offsets and unaffected adjacent bytes.
It passes 20/20 SIMH, 8/8 AAP and 12/12 PCjs cases. The eight
baseline object/resident violations in the SIMH and PCjs
fixture audits fall to zero in both. The AAP full audit also
has zero failures or unverified required metrics; base and
native PDP-6 O2 ticks fall from 1601685 to 1586965 and Os
from 1633800 to 1591460, with peak stack unchanged at four
words. Thus the speed ordering is preserved as well as size.

The wider guard compiles and assembles 74 Os and 74 O2 cells
per compiler, with additional O0/O1 measurements for the
five initially changed code-generation sources. Thirteen Os
assembly outputs changed (12 smaller, one equal); 11 O2
outputs changed (seven smaller, four equal). No executable
semantic regression guard assembly changed in either profile.
Of the 18 inherited structural size-rule deviations in this
scope, three have smaller deltas and none is new or worsened.
The four December 27-28 groups therefore resolve 116 distinct
required rows of the original handoff, not a global new count.

Qualified GCC master: 6b0626a620bb8256ff781a0c000c716146cb79de.
Testkit main: 659f98a31f97bef11fc90fe20efe79422994e428.
Staged Charybdis cc1 SHA-256:
5c50f20f1bb57b1d4eb8c69f3101ae0dc53c1b001fc27d4790b998b0d8fbe08f.
Baseline and candidate used identical runtime archives and
emulator backends. The missing AAP batch backend was built
from the existing daimos-tools/PDP-6 sources into both staging
prefixes. The live compiler was not replaced. The complete
targeted evidence, builds and logs reside under
$HOME/tmp/gcc-pointer-size.OI96SK on Charybdis. Original
sweep archives remain untouched; RTL was not run and KA10
timing remains unverified. This is targeted qualification,
not approval of a full sweep or fleet installation.

## O1 to Os and O1 to O2: destructive pointer subtraction (2026-12-28)

Variable byte-pointer subtraction suffered the same split accumulator
lifetime as dynamic addition, with an additional NEG definition before
the quotient shift. Extend the existing local quotient profitability
check through one complete, dead-input negation and preserve the
adjacent destructive pointer addition/descriptor merge even when the
copy's source lacks the optional REG_POINTER annotation. These changes
leave ordinary copy propagation and register allocation enabled.

For speed-optimized native narrow bytes, retain the actual DIV
remainder only when the index's immediately preceding complete RTL
definition is a register negation and no selector/coordinate or carry
proof already applies. The floor correction remains explicit RTL;
unprofiled block reordering preserves its contiguous two-update
rejoining diamond instead of introducing a compensation JRST. The
first broader remainder-tie experiment was rejected: it introduced
one new and worsened one inherited timing gate in the indexed-byte
pointer regression. The final restriction restores that regression's
O2 assembly byte-for-byte, without assuming the index's runtime sign.
Measured branch profiles are unaffected by the layout rule.

The registered gcc-pointer-subtract-coalescing.c regression exercises
positive, negative, zero and word-aligned offsets, mutable cursors,
pointer differences, six- and nine-bit reads/writes and neighboring
bytes. It passes 20/20 SIMH, 8/8 profiled AAP and 12/12 PCjs cells.
All of its required measured resource comparisons pass.

PDP-6 base/native fixture measurements (object and resident 36-bit
words; AAP V3 logical ticks; instruction-boundary peak stack words):

| Profile | Object before/after | Resident before/after | Ticks before/after | Peak stack before/after |
| --- | ---: | ---: | ---: | ---: |
| O0 | 464 / 464 | 990 / 990 | 7187784 / 7187784 | 17 / 17 |
| O1 | 286 / 286 | 812 / 812 | 2676857 / 2676857 | 6 / 6 |
| O2 | 291 / 281 | 817 / 807 | 2777655 / 2663800 | 5 / 5 |
| Os | 291 / 279 | 817 / 805 | 2836315 / 2667475 | 5 / 5 |

Broader qualification used 27 selected sources and the existing Policy
and source-only auditors, on matching staged runtime libraries:

| Replay | Candidate successful cells | Baseline required failures | Final required failures | New/worsened |
| --- | ---: | ---: | ---: | ---: |
| PDP-6/KA10 SIMH semantic, size only | 300/300 | 42 | 28 | 0/0 |
| PDP-6 AAP semantic, full size/timing/stack | 126/126 | 71 | 65 | 0/0 |
| KA10 PCjs fixture, size only | 12/12 | 10 | 0 | 0/0 |
| PDP-6/KA10 codegen source-only, structural size | 102/102 | 8 | 3 | 0/0 |

The baseline also completed every selected cell. All runtime audits
have zero unverified required metrics in their stated scopes; AAP
stack coverage is 126/126. Absolute object/resident words improve in
10 SIMH cells and four AAP cells, with no increases. AAP logical ticks
improve in four cells, all other ticks and every peak stack unchanged.
The codegen guard has 20 smaller and 82 unchanged object sizes; its
five removed structural deviations are not runtime Policy evidence.
The KA10 PDP-10 decrement fixture's Os size falls 10920 to 10673
words, and the increment fixture 10226 to 10033; the native KA10
local-idempotent-cleanup decrement fixture likewise saves 247 words.
Existing required failures remain open; the replay scopes overlap
and must not be added as distinct global violations. No full sweep,
RTL or fleet installation was performed. KA10 timing was not qualified.

Qualified GCC master: a97f636c1a083f92ab63574f94c7cd4920e68889.
Testkit main: 1e92aa0340b482d92e0cd76aff3be86978be3817.
Staged Charybdis cc1 SHA-256:
f447cab6c390ca60bbe93356b1bfe551f3a98921b63ac0a0067495ef361e5e3b.
The traditional parser regeneration (07cde7f602ec71c32767895cbe3a34a96699ae14)
changes only canonical #line filenames and tradcif.o compiles.
Original installed compiler and sweep archives remain untouched.
Baseline, rejected experiments, final builds, archived runs and
Policy reports are retained under
$HOME/tmp/gcc-subtraction-qualification.eGdsFq on Charybdis.

## O1/O2 to Os: overlap-safe aggregate returns (2026-12-28)

The constant whole-word indirect structure-return expander now uses
an unsigned modular destination-minus-source difference to select the
backward copy when the destination begins inside the source range.
For valid non-wrapping word ranges, a difference at least as large
as the block length selects forward BLT. A zero difference safely
selects the backward loop as well. This replaces two unsigned address
comparisons and the source-end temporary. The existing native Type
166 non-size snapshot of up to six words remains unchanged; optimized
early local generic profiles snapshot up to five words, and size
profiles may snapshot six. All loads precede all stores.

The first six-word generic speed experiment increased peak stack and
was rejected. The final threshold retains the bounded-register path
for generic speed profiles at six words. The backend also lowers a
word multiplication by minus one directly to modular NEG/MOVN, rather
than an unnecessary MUL pair and low-word sign correction when
host-width restrictions exclude generic constant synthesis. Neither
change adds a guest helper, static storage, or ABI dependency.

PDP-6 native overlap-return fixture measurements (36-bit words, AAP
V3 logical ticks, instruction-boundary peak stack words):

| Profile | Object before/after | Resident before/after | Ticks before/after | Peak stack before/after |
| --- | ---: | ---: | ---: | ---: |
| O0 | 332 / 322 | 857 / 847 | 543919330 / 543856574 | 24 / 23 |
| O1 | 224 / 217 | 749 / 742 | 242607988 / 242332338 | 12 / 12 |
| O2 | 226 / 215 | 751 / 740 | 236516443 / 236285445 | 16 / 15 |
| Os | 259 / 214 | 784 / 739 | 260644566 / 258974116 | 15 / 14 |

Base PDP-6 object sizes fall from 402/255/253/259 to
374/225/219/214 for O0/O1/O2/Os. The fixture's eight required
object/resident comparisons are cleared. Five inherited stack
violations remain; none has a larger delta. The existing hidden-result
ABI test checks both overlap directions, identical ranges, disjoint
ends, ordinary C returns, and adjacent guards. Its structural test now
checks the snapshot ordering in both native O2 and Os and the fallback
at seven words. The existing low-product fixture checks multiplier
minus one against 17 independent 36-bit inputs, including the minimum
signed value and all-one word.

Qualification used matching staged compilers and runtime archives:

| Replay | Candidate successful cells | Baseline required failures | Final required failures | New/worsened |
| --- | ---: | ---: | ---: | ---: |
| PDP-6/KA10 SIMH semantic, size only | 456/456 | 56 | 48 | 0/0 |
| PDP-6 AAP semantic, full size/timing/stack | 202/202 | 108 | 100 | 0/1 |
| KA10 PCjs large structure return, size only | 8/8 | 4 | 4 | 0/0 |
| KI10/KS10 SIMH semantic smoke | 56/56 | unmeasured | unmeasured | unmeasured |
| PDP-6/KA10 codegen source-only, structural size | 102/102 | 3 | 3 | 0/0 |

The baseline also passed all selected semantic cells. All 102 source
objects are byte-for-byte identical to the preceding compiler. The
SIMH size audit has 30 improved object/resident cells and none larger;
PCjs has eight improved cells and none larger. The AAP audit has 20
improved object, resident and tick cells, six reduced stack peaks,
no increases in any absolute measure, complete required-metric
coverage, and matching model, schema, oracle and library identities.
The paired later-CPU smoke used identical copies of the installed
KI10 and KS10 emulators after the initial private prefix lacked those
backends. No later-CPU timing or stack qualification is claimed.

One existing relative timing violation actually widens despite both
profiles becoming faster: gcc-pdp6-mul-low-v1438.c, base O1 to O2,
29192 to 38492 ticks. O1 improves from 42345129 to 41847623 ticks
and O2 from 42374321 to 41886115 ticks; their multiplier-minus-one
function has the same six-to-one instruction change in both profiles.
Retain this absolute memory and speed improvement rather than degrade
O1 to manufacture a passing relative comparison. The gap is still a
Policy failure and is not waived. The remaining inherited rows are
not closed; the eight cleared rows in the overlapping SIMH and AAP
scopes must not be added as distinct global violations.

Qualified GCC master: 4e44b2ffa4595f879eb2f797c11ee88d1b5ff68a.
Testkit main: 9970252f32a6c7276fe7ae68808555a72fa34734.
Staged Charybdis cc1 SHA-256:
b43fdd2662eeaf3be51c077b60c6c3b57039acf5e5baa8534c6370b46424c9d2.
The original sweep archives and installed compiler are untouched.
Paired qualification, rejected experiments, private prefixes and
reports remain under $HOME/tmp/gcc-sret-cost.dbx7ZR on Charybdis.
No full sweep, RTL or fleet installation was performed. KA10 timing
was not qualified.

## O2 to Os: local constant right-shift extraction (2026-12-28)

The legacy variadic cursor uses unsigned fields in its packed register
descriptor. The word-right-shift RTL stores the hardware count inside
a NEG expression. With expensive transformations disabled at Os, the
combiner did not simplify that constant before substituting the shift
into a mask. O2 already produced ZERO_EXTRACT. Permit the existing
local simplification for constant word logical right shifts at Os;
existing combine legality and extraction recognition remain unchanged.
Do not enable expensive optimizations globally or change variable
shift counts or extended-addressing profiles.

The native KA10 variadic fixture replaces 38 shifts and 38 masks
with 37 LDB instructions, with fewer accumulator copies. A local
LDB plus its shareable literal costs no more than a shift and mask.
Measured object/resident sizes for the fixture are:

| Target/family | O2 object | Os object before/after | Os resident before/after |
| --- | ---: | ---: | ---: |
| PDP-6 native/base and KA10 base | 922 | 965 / 902 | 1506 / 1443 |
| KA10 native/PDP-10 | 924 | 986 / 922 | 1527 / 1463 |

The existing cursor oracle passes 20/20 SIMH, 8/8 AAP and 12/12
PCjs cells. SIMH's ten required size failures and PCjs's six matching
failures fall to zero, with no unverified required size comparisons.
The full PDP-6 AAP audit falls from 12 to eight required failures:
four size rows clear, six stack and two relative tick rows remain.
Os improves from 18418424 to 17930257 logical ticks in both PDP-6
families, with its peak stack unchanged at 25 words. O1 and O2 are
unchanged. The Os-to-O2 timing deltas widen from 121995/120485 to
610162/608652 ticks because Os becomes faster, not because O2 slows.
Retain the absolute RAM and speed benefit; do not waive these two
existing speed gates or degrade Os to pass them.

The seven-source semantic guard passes 78/78 SIMH cells per revision;
all 78 assembly outputs and absolute object/resident sizes are identical,
and the ten inherited size-policy rows are unchanged. The eight-source
source-only guard compiles and assembles 72/72 cells per revision: nine
Os objects shrink, 63 remain unchanged, and all six inherited structural
size deviations clear. In particular:

| Source/family | O2 words | Os before/after |
| --- | ---: | ---: |
| varargs.c, PDP-6/KA10 base | 2356 | 2552 / 2325 |
| varargs.c, KA10 PDP-10 | 2374 | 2557 / 2330 |
| stackvar-pointers.c, PDP-6/KA10 base | 10188 | 10245 / 10174 |
| convert-pointer.c, KA10 PDP-10 | 7331 | 7345 / 7329 |

These source-only comparisons do not establish guest correctness or
timing. KI10/KS10 SIMH cursor smoke passes 12/12 cells per revision.
No later-CPU timing or stack qualification is claimed. The candidate
uses the existing test cases and canonical Policy; there is no new
verification mechanism. Do not add overlapping emulator counts as
distinct global repairs.

Qualified GCC master: 8b1d1e77eb98a09ca6ef2296793d0fa8ba6a778b.
Testkit checkout on Phoinix: 659f98a3. Staged candidate cc1 SHA-256:
a9558ef0e4adf5fdec8f44f62ebe65c36a55c78437a30873021aedb9ba5e0f31.
Baseline cc1 SHA-256: ff0ea64830de5a4fbbfa0e327e45343fc25c367be8bff603ef0d83a2d37c9926.
Both use the same freestanding runtime library digest
e4eeeeedde14fb68016c351e2992e2cd9c83ed7f7c12fcaf015f52da8e9a5c61.
Evidence, separate prefixes, compiler dumps, source and semantic
archives and Policy reports: $HOME/tmp/gcc-byte-extract.aCzQhq on
Phoinix. The installed compilers and active full sweep on Charybdis
remain untouched; no RTL or fleet installation was performed.
