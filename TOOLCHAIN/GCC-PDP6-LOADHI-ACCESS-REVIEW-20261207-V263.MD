## 2026-12-07: PDP-6 GCC bounded loadhi access review v263

Unchanged private v262 r3 compiler; v261 remains last qualified
checkpoint. Freeze and finish every planned independent matrix cell.
176 accepted / 16 rejected strict register/index contexts across
four profiles, 96 valid SP-slot printer cases. 272 valid guest cells,
544 AAP/SIMH runs (136 intentional wrong-result controls),
7144 positive result checks, 3640 marked request intervals; all pass.
All 200 initial guest cells retained and audited without re-execution.
Correct trace parser for fixture marker initialization. 24 invalid
SP+0 synthetic guest cells excluded (PLUS(SP,0) folded to register);
replace only those with SP-1; SP-3 and nonoverlapping synthetic SP+3
retained. 32 out-of-domain printer cases excluded. Three offline trace
negative controls: lost/extra read and malformed marker.
Native SP-slot path peak one temporary word, logical path peak two;
exact target/slot read order, stack write counts, full AC and SP
preservation except defined result, pointer and data/guard preservation
in the tested domain. No compiler change and no full rebind.
Constant logical pointer path and high SUBREG producer/legality
remain open, then dependency-scoped revalidation. No additional
semantic closure (86/283 historically qualified). 197 original groups,
121 dynamic roots and 104 lowering roots still open.
Manifest: pdp10-testkit/manifests/PDP6-GCC-LOADHI-BOUNDED-REVIEW-20261207-V263.json.
SHA256: 8de5314f9be060ad7d1711dd98cc21ae1b040237b897ad15eb313e13df93759a.
source_complete=false, deployment_ready=false.

### Bounded technical result

Codes 76/77, ordinary and volatile MEM, four base/PDP6 native71/raw72
profiles. Real strict recognizer and compiler printer used. Execute
volatile forms under both PDP-6 simulator models. Native 16/18-bit
byte pointers include selected nonzero indices, old destination as
index when distinct from pointer holder, tied/disjoint ACs, AC0
pointer and destination, and indexed pointer slots. Logical S=1
pointers have I=X=0 and selected in-word/cross-word positions.
The result oracle compares all fifteen ACs, SP, and fixture data.
Only the result register changes. The observer separately checks
core accesses; native slot reads the pointer twice, logical slot
once, as in the original emitter. Logical stream reads exactly
sixteen bits with preserved data. The SP-relative slot matrix uses
displacements -3, -1 and a nonoverlapping synthetic +3, not a claim
that positive displacements occur in naturally generated ABI frames.
The native stack path makes one temporary write and two total
temporary-slot requests. The logical stack path has two temporary
slots, seventeen writes total (one save, sixteen pointer writes)
and nineteen total temporary-slot requests. The preserved guards
and SP show no persistent stack allocation.

The first GDB script failed when restoring GDB state; its corrected
version completed all profiles. The first request evaluator incorrectly
counted fixture marker initialization; raw traces re-audited with an
exact setup/begin/end/teardown grammar, with no simulator reruns.
The SP+0 test was outside the intended slot domain. Entire matrix
completed, then only replacement -1 cases executed. Final audit typo
in report hash corrected before consolidation. All original diagnostic
reports preserved. The r3 future runner variants incorporate these
test-harness corrections; their combined matrices were not rerun
because the component evidence was already retained and audited.
Four manual tools registered, six manifests published.

The previous C test corpus uses runtime dispatch for all 152 logical
loop occurrences, so it does not independently establish the known
constant logical pointer branch. Indirect native byte-pointer
chains, arbitrary stack aliasing and unsupported logical I/X forms
are outside this bounded review. No universal compiler semantics,
timing or deployment claim. Candidate retains the measured v262
whole-program reduction of 236..346 initialized words and 5.3..7.3
percent model runtime; peak whole-program stack unchanged.
