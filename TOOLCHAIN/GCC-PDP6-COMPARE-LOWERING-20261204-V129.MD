# GCC PDP-6 comparison and conditional peephole lowering (G2.3, v129)

2026-12-04. Bounded source-constructor review and execution qualification
on the retained private v128 compiler. G2.3 remains open.

## Lowering inventory

Of 106 candidate generated lowering functions, 29 are reviewed in
this subset: ten setcc expanders, SI/SF/DF compare-state setup, ten
bcc expanders, and six increment/decrement branch peephole2 rules.
The ledger retains exact generated-body hashes, constructor calls,
38 branch descriptions, nine supporting C bodies, and links to 38
candidate downstream instruction-output families. Those family links
are conservative, not an exhaustive optimizer reachability proof.
The actual genemit output regenerates byte-identically.

The generated insn-opinit.c dispatch tables bind the ten signed and
unsigned condition codes to their setcc and bcc expanders. There is
no installed combined cbranch optab handler. Unsigned scalar lowering
uses the order-preserving transformation XOR bit 35 on each operand
and constructs the corresponding signed RTL relation. Constants are
folded directly; the other operand paths use xorsi3 (including TLC
for the sign mask). The local byte-pointer ordering helper uses a
different P-field inversion and rotate, not the scalar transform.

SI and SF compare-state expanders save operands without issuing a
comparison. DF zero retains DF comparison state; nonzero DF calls
__cmpdf2 on pre-KI10, then compares the signed result with zero.
The later-CPU DF subtract route is excluded in the v128 profiles.
DF setcc FAIL delegates to generic expansion. The DI helper invoked
by bne is currently a stub returning zero, not a second DI branch
emitter. Conditional peepholes preserve the updated value and label;
copy forms require the destination AC to be nonzero.

The generic comparison_operator predicate on cbranchsi accepts a
broader RTL condition class than condition_string supports. The
normal dispatch routes above produce EQ, NE, LT, LE, GT, GE. This
review does not prove that the generic optimizer can never introduce
another condition. The remaining universal reachability obligation
belongs to G2.3/G5; no unsupported condition was observed here.

## Execution and final RTL evidence

Independent Python integer arithmetic generates expected masks for
121 ordered pairs of 36-bit values, covering zero, signed extrema,
unsigned maxima and halfword boundaries. The guest computes signed
and unsigned comparisons both as materialized values and branch
controlled volatile writes. All 16 compiler cells execute successfully
on both AAP and SIMH (32/32 guest checks). Matrix: base/native166,
native71/raw72, O0/O1/O2/Os. No compiler implementation change.

The actual final machine RTL dumps contain 340 cbranchsi occurrences:

| Relation | Count |
| --- | ---: |
| EQ | 64 |
| NE | 72 |
| LT | 40 |
| LE | 60 |
| GT | 40 |
| GE | 64 |

All final occurrence counts reconcile, with zero unsupported condition
codes. This is sampled execution and selection evidence, not proof
of universal optimizer behavior. Three negative inventory controls
reject omitted/duplicate lowering roots and a missing unsigned sign
transformation. Two inventory generations are byte-identical.

## Reproducibility

Tools in pdp10-testkit/tools:

* inventory-gcc-pdp6-compare-lowering-v129.py
* test-gcc-pdp6-compare-lowering-v129.py

Manifests in pdp10-testkit/manifests:

* PDP6-GCC-COMPARE-LOWERING-20261204-V129.json
* PDP6-GCC-COMPARE-LOWERING-REPLAY-20261204-V129.json

Inventory SHA256:
8019e2e92ef53f771a19f3eeabe45de4e71f773c4c0397a62d34103b249445b8.
Replay SHA256:
d235bb6006a7b5f9ea03485d393118e9ff0242c020608faa1d535f60ce37c0b1.
Evidence: HOME/tmp/gcc-task-g23-v129.iYPAJUyq.
Compiler remains v128, cc1 SHA256:
3281f1a8a6a818ca66c824d80ec08303812bfc1dc9d4bf6637c1f1d2ea049e1b.
Ownership audit: 773 scripts, zero issues.

G2.3 progress: 29/106 lowering roots reviewed at the source-constructor
level; 77 remaining, plus the overlapping non-MD writer inventory.
G3-G7 remain open. No production installation or DAIMOS source change.
source_complete=false, deployment_ready=false.
