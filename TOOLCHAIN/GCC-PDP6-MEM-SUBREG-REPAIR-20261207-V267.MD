## 2026-12-07: PDP-6 GCC bounded memory SUBREG repair v267

Repair remaining memory field producers and move consumers.
Actual simplify_subreg baseline 352 cases / 144 shape deviations:
wrong highpart wrapper in all 18 narrow SI/DI field positions,
plus out-of-word positions for the six second-word DI fields.
Correct word offset and intra-word position independently, use
canonical lowpart of ZERO_EXTRACT. Actual gen_lowpart baseline
64/64 wrong wrappers, corrected separately after natural C
regressions exposed the additional producer. Respect actual
SUBREG offset in movqi/movhi and restrict pdp10_fixup_subreg to
lowparts. Eight old wrong highpart guest cells on both models.
Remove unjustified MOVEM shortcut for explicit low-half HI
insert: scalar flag is not proof of unused upper bits. All
16 scalar-write diagnostic cells reproduce neighbor corruption
on r2; final r3 correct. No new scratch AC or slot for direct
field operations. All started matrices finished before changes.
Final 416 shape cases, 320 strict cases / 2240 positive checks,
8 intentional negative model runs; 2080 pre-reload injections /
24960 positive checks, 96 natural C cells. First candidate 44
natural wrong-result cells; all corrected. All 48 prior injection
cells reused on exact image identity; 76 of 96 final natural
cells reused, 20 new dual-model runs. Final slice 72 fresh and
320 retained model outcomes. No global historical replay.
625 compiled rows and 64 profiles unchanged; two move expander
definitions changed, no code-number shift. Two final audits
identical. 39 manifests and 12 manual test tools registered.
No install or commit. v261 remains last integrated qualified
compiler, v267-r3 bounded repair candidate. Remaining arbitrary
nested SUBREG/bitfield consumers, memory transformations,
request/timing proof and dependency-scoped historical rebind
are open. Next review those consumer paths (including expmed,
reload address helpers, final cleanup) and affected producer
proofs, not an unconditional restart of earlier test suites.
Manifest: pdp10-testkit/manifests/PDP6-GCC-MEM-SUBREG-BOUNDED-20261207-V267.json.
SHA256: c0ad23e2b9604ddf174f1f2ab6fe7868fa96cb53478ae81bc2ce40e30fb3535b.
source_complete=false, deployment_ready=false.

### Repair details and qualification boundary

The baseline simplifier returned SUBREG offset zero over a
right-justified ZERO_EXTRACT. For DI byte offsets 4..7, it also
left the memory address at word zero and generated positions
36..63. The corrected simplify_subreg divides the C-unit byte
offset into a physical word index and an intra-word offset.
The narrow view of the extraction is explicitly its lowpart.
The tests distinguish the words and verify direct and indexed
addresses, all aligned QI/HI positions, volatile refusal, whole
SI views and narrow-inner refusal. The separate gen_lowpart
test checks four narrow SI/DI lowpart combinations, with both
address forms and volatile/nonvolatile memory.

The post-reload pdp10_fixup_subreg canonicalizer previously
discarded real highpart views of ZERO_EXTRACT. The original
eight wrong highpart cells (16 model failures) are retained.
The fix preserves these views; the existing highpart printer
patterns yield zero while keeping the memory read. The early
movqi/movhi source path materializes the extract and copies the
specified field, not a hardcoded lowpart. Destination canonical
lowpart guards preserve the meaning of field lvalues. The
first candidate passed all synthetic injection cells but failed
44 of 96 natural C cells: gen_lowpart was an independent
producer of the invalid highpart wrapper. A GDB trace from
gen_movhi through store_expr and RTL dumps identified this
producer; its canonical lowpart offset repaired the natural
failures. The final scalar-write probe exposes the separate
HI-store problem: MEM_SCALAR_P can also belong to a full word
or a DI value. Replacing an explicit ZERO_EXTRACT destination
by the entire MEM destroys the other half. Remove the shortcut
and retain the exact field insert. No extra machine pattern or
temporary is required for this direct store. The RMW request
cost may differ from a whole-word write; timing is not claimed.

The strict replay checks all 18 aligned positions in SI/DI with
two AC/address alias contexts and both read/write operations,
plus the explicit high/low extraction contexts. Seven input
patterns and neighboring-word/AC checks; the eight negative
model outcomes verify the test can detect wrong results. Final
320 printer sequences are byte-identical to the first passing
candidate. The early injection groups exercise 54 move cases,
36 sign/zero extension cases, four explicit extraction-view
cases, and 36 scalar-marked field writes, each across all 16
profiles/optimization combinations and six input pairs.
The new final scalar group is executed on both models; the
48 preceding injection cells retain exact earlier assembly,
objects, image, map and successful model logs. The natural
matrix uses six existing C fixtures, including packed volatile
pairs and packed wide fields. The final 96 cells pass; 76 retain
the prior image and 20 need fresh executions. Intermediate
reports remain separate from the passing final slice.

All test artifacts are independently hash-bound and linked
images and simulator log results are audited. No full v266
rebind or general memory SUBREG closure is claimed. In
particular, nested bitfield operations and general reload
address handling have additional consumers, and the historical
producer/cost evidence is not automatically transferred by
compiled table identity. The runtime archives remain retained
bytes. No deployed compiler, DAS or KCC installation.

Private work: HOME/tmp/gcc-mem-subreg-v267.zdKYqcjq.
Compiler SHA256: b33f4149d2bc367a1e4bfc7ae505a163db8c90c161c9d2cecf590c389a3920d2.
