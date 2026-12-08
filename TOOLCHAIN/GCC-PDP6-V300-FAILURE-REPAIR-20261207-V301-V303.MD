# PDP-6 GCC v300 failure repair, v301-v303

The test-only v300 run was terminated by the provider before the
finite G2/G5 coverage queue completed. Preserve its 637 records
(411 PASS, 132 FAIL, 94 BLOCKED) and immutable v287 compiler.
The user then explicitly authorized repair. Do not equate this
failure repair with completion of the coverage run.

## Three implementation corrections

The ten unsigned range patterns (20..29) previously implemented a
circular interval as two signed endpoint comparisons without checking
whether the interval crossed the signed boundary. The natural C
counterexample (x + 0x800000001U) < 5U, x=0x7ffffffffU, failed on
AAP and SIMH. Share a pure signed-36-bit endpoint selector between
the Boolean printer, branch printer and length attributes. Sort
endpoints, complement membership when required, preserve one-word
SKIP load/zero-test for register and memory sources, and the original
early-clobber constraints. Emit the real branch; do not omit backward
targets. Lengths match the emitted bounded templates.

Four enabled legacy IMUL folds (168..171) incorrectly represented
a modular SImode product using the mathematical product's sign on
overflow. The ordinary mulsi3 expander already uses MUL plus
canonicalize_mulsi_low. Disable only these unproved folds, retaining
their definitions and identities in the source inventory. No new
helper, scratch allocation, or fallback algorithm.

Native71 public unsigned __udivdi3 and __umoddi3 returned a clear
low-limb sign bit, unlike canonical DI RTL objects for both signed
and unsigned C values. The division core still uses unsigned 36+35
payload bits and clears the low sign. Restore the high sign into
the spare bit at the public return boundaries. No new subcall,
stack save, or register. This supersedes the old public unsigned
clear-sign result contract documented in v59m/v167; their historical
reports and tests remain valid only for their old helper identity.
The internal unsigned core is unchanged. The two native archives
each replace exactly one 162-word member with a 166-word member;
both raw72 archives and all other prefix files except cc1 are
byte-identical. Direct unsigned inputs with either clear or
canonical redundant bit are tested.

## Validation

v301: 196 actual direct range printer/guest blocks (both integer
ABIs, 2180 vectors), all 64 completed natural range blocks,
12 isolated natural cases, four wide-arithmetic producers,
six modular multiplication and six division/remainder C controls.
All 288 guest groups pass both models. All eight old synthetic
IMUL shapes now reject; the actual natural multiply controls pass.
The first replay incorrectly assumed that all 98 rows per ABI were
unique, then resumed a compiler after detached synthetic jump RTL
injection. The old v300 probe also terminated after printing in
this state. Retain the failed attempts; r3 deliberately terminates
the isolated printer after its complete output and tests ordinary
compilation separately. Do not count this as normal continuation
of the synthetic compiler.

v302: 72 direct helper groups across base/native and native71/raw72
archives; 4040 vector calls with signed and unsigned boundaries
and seeded cases, including both unsigned input sign-copy forms.
38 count groups test 19 previously failing scalar shift/rotate
shapes on both ABIs, 1526 valid-count vectors. Every original
vector in those 19 failing blocks had a mathematical count
outside 0..35; do not declare arbitrary rotate RTL or memory count
semantics qualified. No count instruction repair inferred.

v303: eight further exact scalar-range groups for the remaining
four old failures, 80 vectors. Final audit checks 406 linked
images and 812 new emulator outcomes. Independent link replay
with actual archives for all 288 v301 groups; v302/v303 already
perform link reconstruction. The 132 original FAIL records join
to 96 unsigned range, eight invalid modular IMUL, seven native
divider (including repeated controls), 19 outside the tested
count domain, and two historical timing-harness failures corrected
by v300 r2 (request direction and output buffering). All three
r2 timing primitive groups passed; no new whole-sequence timing
claim. 94 original BLOCKED attempts and untested original contexts
are not declared closed. No fresh full cross-CPU sweep.

Private compiler v301:
HOME/tmp/gcc-pdp6-repair-v301.VmYPON0y/prefix-v301
cc1 SHA256 61203e355aae2fe34b1d137d675de0dc5370b1d20ac2b24f9f9d448330ba1c3d.
Four manual test/audit entries registered. The old enabled
gcc-wide-divider-v59m direct-helper oracle still expects the
historical clear-sign return; migrate its active regression
contract before deploying the new runtime. Do not silently
rewrite old evidence. 36 existing script ownership issues remain.

Manifest PDP6-GCC-V300-FAILURE-REPAIR-20261207-V303.json.
SHA256 30ea36876a291acc59e47ee35ee578a52dec11daace6aa08f3933f43c2451055.
Reconcile all affected source/producer, archive, normalized-form
and timing evidence before G6/G7, and resume the incomplete
original coverage queue. v261 last integrated; no install, commit
or KA10 work. source_complete=false, deployment_ready=false.
