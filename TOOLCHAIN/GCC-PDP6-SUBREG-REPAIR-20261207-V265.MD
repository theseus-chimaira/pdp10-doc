## 2026-12-07: PDP-6 GCC bounded intra-word SUBREG repair v265

Private v265 candidate repairs v264 synthetic SI-to-QI/HI non-lowpart
field loss. Prevent lossy same-AC simplification and generic operand
acceptance; explicit early move lowering via full SI extraction/
insertion; direct late read, zero/sign extension, plain and strict
field writes. Retain neighbor bits, no extra stack for direct forms.
Correct old high-part-of-ZERO_EXTRACT patterns to return zero after
the word read. Scope: SI register fields, QI offsets 0/1/2 and HI
offset 0; lowpart controls unchanged. 464 strict printer cases,
64 guest runs incl 4 intentional negatives, 3248 positive checks.
448 pre-reload injections across 16 cells, 32 guest runs / 6272
positive checks. All 64 natural regression cells / 128 model runs
pass, with identical assembly, objects and linked images to v264.
580 compiled rows, 17 new instructions, 4 changed old instruction
rows and 2 changed move expanders. Old insn codes 0..433 preserved;
old codes 434..562 shift by 17, full mapping recorded. All 64
target profile states identical. Prior 32 synthetic wrong-result
model outcomes repaired in tested domain. No natural failing C case
previously demonstrated. Initial injector blocked in GDB Python
stop callback; abort blocked infrastructure only (zero completed
cells), run corrected command-list injector, keep prior matrices.
Two final audits identical. 8 manifests, 4 manual tools registered.
No full historical rebind, no install or commit. v261 remains last
integrated qualified compiler; v265 is bounded repair candidate.
Next: dependency-scoped revalidation, including pressure/spill
contexts and remaining narrow mode pairs/producer reachability;
rebind changed code identities and timing, retain unaffected proofs
only after dependency checks. No global semantic closure claim.
Manifest: pdp10-testkit/manifests/PDP6-GCC-SUBREG-REPAIR-BOUNDED-20261207-V265.json.
SHA256: f91379c52d65386c3d48b044afdbc7a92f7118e18af70d6fdb7240983c673c15.
source_complete=false, deployment_ready=false.

### Repair details and bounded scope

The compiler formerly simplified high SUBREGs of an SI register to
the same physical AC in a narrow mode, thereby reading its low
bits. PDP10_INTRAWORD_SUBREG_P and PDP10_HIGH_REG_SUBREG_P identify
the affected SI-to-HI/QI field views. simplify_subreg no longer
discards their position; generic general/register/nonmemory
predicates reject them as bare narrow ACs. final operand cleanup
asserts that unlowered upper register fields are not treated as
ordinary register aliases. This is an invariant, not a substitute
for lowering. The early movqi/movhi expanders use explicit SI
ZERO_EXTRACT operations and lowpart moves. The destination insert
preserves the rest of the word; source fields are extracted before
the destination is changed, including same-word copies. The QI
packed insertion shortcut is restricted to true lowpart sources.

Existing code 208 (upper QI sign extension) now shifts
arithmetically, with tied/disjoint alternatives. Code 424 extracts
the top QI by tied shift or disjoint LDB. Code 425 HLRZ becomes
reachable for the upper HI; ordinary codes 41 and 50 retain the
lowpart move semantics. Codes 427/428 select the high portion of
a zero-extended extraction, which is zero. Keep a word read then
SETZ. Seventeen explicit instructions (434..450) cover additional
QI reads, extensions and field writes, and HI extensions/writes.
Ordinary and STRICT_LOW_PART writes preserve adjacent bits using
DPB or HRL. No scratch AC or stack words are introduced by these
direct patterns. Early lowering may allocate a pseudo; broader
register-pressure behavior remains to be measured.

The strict test uses actual recognition, constraints, operand
cleanup and printer; compares all other ACs/SP and data, defined
low result bits for narrow reads, full results for extensions and
field writes. Includes AC0, tied/disjoint, AC14 result contexts,
seven input words and indexed memory extraction controls. The
injection test exercises actual move expansion, signed/unsigned
conversion, constants, same-word and cross-word copies at all
four upper field positions through ordinary optimization/reload.
Seven input pairs per injection, independent expected words.
The GDB callback version could not call inferior functions
without blocking; no compiler failure was observed there.
The command-list replacement completed the entire grid. Both
audits replay link and guest logs without rerunning the simulator.

The v265 source delta includes generic simplification, recognition
and final cleanup, not only the target MD. The table mapping does
not prove all transitive producer identities. Candidate is not
installed or integrated qualified; the prior v263/v264 loadhi
evidence remains on its original compiler until affected contexts
are rebound. QI-from-HI, subword views of wider/multi-register
values and arbitrary high-field consumers have not been globally
qualified. The proof does not claim that every possible producer
can create the synthetic input RTL. No full test suite restarted.

Private work: HOME/tmp/gcc-subreg-v265.KI7KGWPa.
Compiler SHA256: 0ee90e7e77b9c5fbf9bc4bd20430fbad2486b08a09b8b07afde049b19ff4dc9e.
