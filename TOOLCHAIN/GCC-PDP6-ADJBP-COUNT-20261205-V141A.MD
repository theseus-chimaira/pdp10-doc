# GCC PDP-6 signed constant ADJBP count repair (G2.3d, v141a)

2026-12-05. Private v140/v141/v141a compiler comparison.

## Findings and implementation

The sole adjust_ps caller in pdp10_simplify_unspec narrowed a target
36-bit count to host int. Local slot addition and negative floor
normalization could also overflow host int. Direct actual cc1 RTL
probes reproduce nine wrong folds with counts outside the host int
range. These counts exceed the extent of valid local PDP-6 C objects;
no ordinary defined C miscompilation is asserted for those probes.

Interpret integer RTL counts as signed 36-bit words, with explicit
sign extension, and reject floating CONST_DOUBLE counts. Share one
floor quotient/remainder helper between local P/S adjustment, the
extended selector branch of adjust_ps and maybe_expand_ibp. Only add
the old slot to the bounded remainder. Neither full-count negation
nor full-count addition is needed by the division helper. Preserve
full-width counts in constant logical-pointer scaling, typed constant
IBP expansion, whole-word increments and the early symbolic fold.
The target-width count constructor also avoids host-width truncation.
Existing extended symbolic relocation handling is retained. The local
fold remains limited to canonical byte-array slots with a symbolic
base, including S=1 logical packed pointers.

The first v141 candidate passed the main replay but was rejected:
its whole-word fallback used a symbolic relocation constructor for
absolute numeric operands, producing a noncanonical CONST(PLUS of
two CONST_INTs). v141a preserves the numeric form and ordinary
representable symbolic plus_constant behavior. The historical v141
replay is retained, not used as accepted execution evidence.

## Qualification

- Nine old v140 incorrect folding controls reproduced. 2,116/2,116
  repaired v141a folding/predicate checks, four local architecture/ABI
  profiles, all canonical slots for 1,6,7,8,9,16,18 on the primary
  profile and first/last slots on the others. Both signed and raw
  CONST_INT encodings, host int boundaries and signed 36-bit extrema.
- 412/412 additional actual cc1 constructor checks, including explicit
  integer CONST_DOUBLE inputs (the first oracle uses CONST_INT only),
  floating count rejection, numeric and symbolic whole-word increments.
  64/64 emitted sequence checks verify full-width word quotient and
  bounded IBP count. One v141 numeric regression control reproduced.
- Six unchanged C fixtures, 72 compiler cells, both architectures,
  both integer ABIs, O0/O2/Os. 144/144 AAP/SIMH guest checks pass.
  All 72 assembly files identical to v140: no observed code-size or
  execution-path regression in this selected C corpus. No workload-wide
  timing claim, physical PDP-6 execution, 32-bit-host build, or new
  later-CPU execution qualification.
- All 20 target archives identical. All 567 MD definitions, 562 rows,
  64 profile states and six generated tables identical. 576 output
  paths and 104 lowering roots remain mapped. Three negative ledger
  controls reject. Two reconciliation runs byte-identical.
- Static audits: 801 scripts, zero issues; 2706 matrix sources, 655
  special suites, 64 companions, zero orphans.

## Evidence

Tools in pdp10-testkit/tools: test-gcc-pdp6-adjbp-count-v141.py,
test-gcc-pdp6-adjbp-construct-v141a.py,
rebase-gcc-pdp6-adjbp-count-v141a.py. Manifests in pdp10-testkit/manifests:

* PDP6-GCC-ADJBP-COUNT-REPLAY-20261205-V141.json (rejected candidate)
* PDP6-GCC-ADJBP-COUNT-REPLAY-20261205-V141A.json
* PDP6-GCC-ADJBP-CONSTRUCT-20261205-V141A.json
* PDP6-GCC-MD-INVENTORY-20261205-V141A.json
* PDP6-GCC-ADJBP-COUNT-REBASE-20261205-V141A.json

Accepted cc1 SHA256: b7e5b83edda5c002404908750756ae9ed7f5fead626812a7d49433802bd74c15.
Replay SHA256: a88259999bcce595332e5293efa850e4367edff8629ff435990cc5a0df10dd3a.
Constructor SHA256: 97f2ed13007adc29b9789c6624a40118e8bd69732a44fcf4957995da72a92da7.
MD SHA256: eb59d8ed1fba98c8f05fbf7252858cbb7b5daca46275cb0ef36f9ecf6ff1cbc6.
Rebase SHA256: d9c2c502bb6187842d134243a243cc475b9e9a953808c53c2db8fa2cf21aed9e.
Private evidence: HOME/tmp/gcc-task-adjcount-v141a.MEWMDL7c.
Rejected evidence: HOME/tmp/gcc-task-adjcount-v141.YaipplBI.

G2.3d closed in its bounded scope. G2.3e remains: typed pointer address
wrap, including intermediate effective address wrap, raw vs defined C
object domain and the full-word increment paths. G3-G7 remain open.
No production installation, commit, DAIMOS implementation change or
new target opcode. source_complete=false, deployment_ready=false.
