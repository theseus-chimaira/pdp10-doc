# PDP-6 source-complete instruction-form coverage v54

## Required scope

Before KA10, finish the five v53 targeted reviews/benchmarks, implement
and qualify optional -mpdp6-float, and complete supported compiler-
generated instruction-form coverage. Portable D-format remains default.
The final ledger includes both floating modes, both integer ABIs and
supported PDP-6-compatible bare-target profiles. Formal verification,
exhaustive numerical operand enumeration, arbitrary inline assembly,
unsupported CPUs/features and physical machines are outside scope.

## Measured starting inventory

GCC 80c4b3d7 (implementation 6744f602), testkit 8cc31f39, V7 review.
A lexical count of top-level definitions in pdp10.md finds 434 insn,
97 expand, 10 peephole, 27 peephole2 and one insn_and_split definition.
Taking the largest match_operand constraint-list length per insn gives
698 alternative candidates. Ten definitions across the relevant kinds
have obvious false guards. Twenty-five insn blocks contain dynamic
output code or explicit output_asm_insn calls. pdp10.c has 140 lexical
output_asm_insn call sites. These counts include other CPUs, disabled
patterns, shared alternatives and repeated output paths; they are
review workload indicators, not a count of reachable PDP-6 forms.
The three main files contain 8406, 21894 and 1552 lines respectively.

The existing v8 audit and V7 ledger already bind 66 source hashes,
classify 32 exceptional RTL declarations (16 bounded, seven context,
eight excluded, one unused), review 32 known DAS rewrite opcodes,
and retain evidence for 1324 ordinary fixed forms and 32 special
formula cases. The 928-cell observed corpus contains 4493020 priced
intervals and 150 numeric opcodes; exact archive selection and linked
image replay are already implemented. Native libgcc has 56 members,
13 extracted by that corpus; native libc has 13 members, none extracted
by that particular corpus. Separate native/raw and optional-runtime
qualification exists and should be reused. No new full compiler sweep.
The existing audit deliberately reports source_complete=false and
assembler_review.complete=false; do not flip these flags on the basis
of mnemonic counts or observed execution alone.

## Implementation plan and incremental estimate

| Work package | Development days |
| --- | ---: |
| Machine-description inventory, guards and alternative classification | 1-2 |
| Dynamic emitters, expanders and peepholes; normalize emitted forms | 1-2 |
| Runtime source/member inventory and DAS rewrite classification | 1-2 |
| Missing operand/address classes, boundary and alias tests, cost gaps | 2-3 |
| Source-bound ledger integration, omission controls and final report | 1-2 |
| Existing portable-mode coverage total | 6-11 |
| Additional native-floating forms and final cross-mode ledger refresh | 1-3 |
| Combined coverage effort | 7-14 |

These are engineering estimates, not execution-time promises. The
native-floating increment overlaps its implementation qualification
and must not be added twice to the v53 native FP estimate. The five
mandatory v53 reviews also overlap the gap analysis above. Reassess
once target guards and alternative families have been classified.

## Acceptance criteria

1. Machine-readable source inventory: each supported instruction
   alternative, expansion, dynamic output branch and peephole has an
   explicit reviewed entry or shared family reference; inactive and
   unsupported paths have an exclusion reason. Distinguish aliases
   and data words from instructions.
2. Every supported emitted form has a reviewed opcode, operand and
   effective-address class, relevant destination/control outcomes,
   and a cost/model entry or explicitly documented applicable policy.
   Cover aliasing, skip/jump outcomes and exceptional boundaries where
   they affect the supported form. Use representative values and
   existing parameterized models, not all numeric combinations.
3. Inventory all shipped target runtime members, including optional
   libraries, and host DAS transformations used by the target. Reuse
   common-source and identical-object evidence across variants; test
   newly introduced or changed output classes directly.
4. Match source hashes, target options, model revisions and actual
   tool/runtime identities. Reject missing/stale ledger entries and
   unsupported forms observed in focused execution. Exercise negative
   controls by omitting a form and changing a source identity.
5. Report covered, excluded and unresolved entries explicitly. Require
   zero unresolved entries in the supported domain before KA10. Replace
   the historical always-false exhaustive gate with a finite supported-
   domain acceptance result only when this work is complete.

Coverage is a reviewed finite engineering inventory, validated by
source inspection, model checks and focused execution. It does not
require every alternative to be naturally triggered by a C benchmark
if its emitted instruction sequence has direct targeted validation.
Retain documented cost heuristics where a complete expression is not
priced as a single instruction; do not silently discard unsupported
cost cases. RAM is the first optimization criterion, then modeled
execution speed. Final cross-processor sweep remains deferred until
all CPU integration stages are complete.
