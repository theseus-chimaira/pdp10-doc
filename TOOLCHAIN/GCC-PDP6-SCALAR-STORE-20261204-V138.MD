# GCC PDP-6 scalar-store peephole repair (G2.3, v138)

Private v137/v138 compiler comparison. This result closes the scalar
store peephole obligation identified in v130, not G2.3 as a whole.

## Failure and repair

A function which narrows an unsigned word to unsigned char or short,
stores the narrow value in a scalar global and returns its promoted
value loses the zero extension in the late peephole. The store itself
can be correct while the return AC still contains the original 36-bit
input. Volatile and nonvolatile destinations both reproduce the bug.
For input 0123456701234, the required char and short results are 0234
and 0701234 respectively (octal). Both models reproduce all four old
failures, with the expected guest failure ID and return status.

Remove four final-output scalar store peepholes (v137 codes 433, 435,
436, 438). The two late narrow-store rules do not check full-word result
liveness or address dependence. The two late SI-store rules also omit
extension semantics, and the HI rule incorrectly emits HRLM. Remove
both raw SI-store peephole2 rules (434, 437): MEM_SCALAR_P is not a
narrow-slot proof. GCC set_mem_attributes marks nonaggregate objects
and declarations as scalar, including ordinary 36-bit int objects.
A raw full-word copy is not equivalent to a zero-extended SI store.
No separate C-level failure of those SI-specific rules was reproduced.

Three replacement post-reload rules use peep2_reg_dead_p(2, result)
and reject result-register overlap with the memory address. QI and HI
narrow stores also require matching hard ACs and the existing scalar
predicate, and preserve the original narrow-mode store RTL. The SI
halfword store retains the ZERO_EXTEND expression and selects the
existing *zstorehi HRRZM instruction. There is no analogous raw QI
full-word replacement. No new instruction output family is introduced.
The ordinary narrow-store instructions themselves are unchanged.

## Qualification

New regression gcc-pdp6-scalar-store-v138.c: ten boundary and dirty
upper-bit input values, live and dead narrow stores, volatile/nonvolatile
stores, full-word stores, indexed packed arrays with adjacent sentinels,
addressed stack slots and indexed destinations. All 16 compiler cells
(base/native166, native71/raw72, O0/O1/O2/Os) pass on both AAP and SIMH.
Three existing fixtures (addressed stack parameter, narrow-register
truncation, scalar extraction) pass 24 additional compiler cells at
O2/Os. Total 40/40 new compiler cells, 80/80 guest checks; 4/4 old
negative cells, 8/8 expected failures. Negative controls require actual
missing extension in old assembly and expected failure ID, not merely
failure to execute. The earlier preliminary word-store probes passed.

At O2/Os, the four live-result functions retain the required ANDI or
HRRZI; dead QI/HI stores remain single MOVEM/HRRM instructions. The
observed dead-store controls are already simplified before peephole2,
so they do not prove execution of both new narrow peephole matchers.
The full-word HI store changes HRRZI plus MOVEM to one HRRZM, observed
in the final RTL and assembly. No additional storage or scratch AC
for this optimization. Correct live-result examples require one more
instruction than the invalid old output. No total program size or
modeled speed benchmark claimed. All 20 target archives byte-identical.

## Reconciliation

Six old definitions removed, three new, 564 unchanged by stable ID.
567 definitions, 562 generated rows, 387 static and 189 dynamic output
paths, 104 candidate lowering roots. All 64 actual compiler profile
states match v137. All 132 surviving dynamic output bodies and 120
surviving generated lowering bodies match after code renumbering.
The three new constructors link to existing scalar QI/HI store and
*zstorehi output families. Regenerated genoutput, gencodes and genemit
match build outputs. Two rebase runs byte-identical; omitted survivor,
retained invalid rule and missing liveness guard controls rejected.
Ownership audit: 792 scripts, zero issues. The full static test
inventory initially found three pre-existing unowned v132/v133/v134
fixtures. Registered their actual existing manual-suite owners (no
fixture changes or new execution scheduling). Recheck: 2704 matrix
sources, 646 special suites, 64 owned companions, zero orphans/errors.

Tools in pdp10-testkit/tools: test-gcc-pdp6-scalar-store-v138.py,
rebase-gcc-pdp6-scalar-store-v138.py. Manifests in pdp10-testkit:

* PDP6-GCC-MD-INVENTORY-20261204-V138.json
* PDP6-GCC-SCALAR-STORE-REPLAY-20261204-V138.json
* PDP6-GCC-SCALAR-STORE-REBASE-20261204-V138.json

MD SHA256: 488782144b781eaad852ccbf6cdc5a81e3093374a75a72d3d15dc9736476771e.
Replay SHA256: e8c90f483d46f7a705a838f32027d29d993a499b71c2a4801033edfb49b1cc12.
Rebase SHA256: 8c9ad2631cc69f7690939159064f0cbff002db328cc96ec8f18aa5532b59cd3e.
cc1 SHA256: a5cdeb4cc07949e84790d9205630d2cfc6f16c766c7ee6ddf7b333f9f0eaf53b.
Evidence: HOME/tmp/gcc-task-scalar-v138.tztgiN0o.

G2.3 remains open for combined-assignment alias/liveness, split pair
metadata, constant ADJBP count narrowing and typed pointer wrap.
The general scalar predicate and standalone store operand-domain
semantics remain subject to G5, as do unreplayed historical evidence
and general optimizer reachability. source_complete=false,
deployment_ready=false. No production install, commit or DAIMOS
implementation change.
