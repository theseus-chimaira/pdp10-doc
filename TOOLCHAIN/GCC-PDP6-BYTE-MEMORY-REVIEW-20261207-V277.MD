## 2026-12-07: PDP-6 GCC original G2 byte memory review v277

Review original dynamic roots 42,45,46,48 (*LDBzqi,
*LDBEqi_sequence, *LDBqi, *DPBqi). For signed QI word-aligned
loads share the existing MOVE/ASH selection predicate between
printer and length; report 2 instead of 3 words on that path.
No emitted instruction changes. Frozen v276 baseline 696
accepted strict cases, 24 excessive lengths, 64 rejected
address shapes. Final all accepted lengths exact; all printer
sequences and rejections identical. Ten grouped guest cells,
1792 positive checks, four intentional negative model outcomes,
20 fresh model outcomes. Native QI9 register/core pointer,
PRE_INC and four constant byte positions; preserve unrelated
ACs, SP and neighboring memory. Six natural C fixtures, two
ABIs, O0/O2: 24 annotated outputs identical to v276. Actual
baseline final printer boundaries measured by GDB file offsets:
272 root invocations, all exact lengths. A textual annotation
heuristic falsely attributed a separate unannotated LDB to
the preceding DPB in two cells; actual boundaries disprove
those apparent deviations. Four baseline fixture cells lacked
include options; reused successful cells and recovered the
historical command before the compiler change. No new natural
guest replay or global rebind claimed. Compiled 625 rows
unchanged modulo anonymous MD line names, previous 64 target
profile states retained. Final audit passed; 7
manifests, 5 tools registered.
Thirteen original dynamic roots reviewed in bounded domains;
108 not yet reviewed (from 112). 197 original semantic groups
and 104 lowering roots unreviewed. Residual metadata/history-
dependent reconstruction, ordered access requests, timing and
full producer rebind remain open. No full historical restart,
installation or commit. v261 remains last integrated qualified
compiler; v277 bounded candidate.
Manifest: pdp10-testkit/manifests/PDP6-GCC-BYTE-MEMORY-BOUNDED-20261207-V277.json.
SHA256: 58bbaf9d6f84129c8e7b9ce0414471fcd946331973f5c2528f6e043d9513cb28.
source_complete=false, deployment_ready=false.

### Mechanism and qualification limits

The existing signed QI sequence selects a word/shift shortcut
only for a proven scalar or constant address with sufficient
pointer alignment. The helper pdp10_signed_qi_word_load_p
preserves the original predicate and supplies the same decision
to the length attribute. The other three roots retain their
existing code and length attributes in this bounded review.
The strict metadata-free domain includes register-held byte
pointers, core pointer slots, indirect slot forms, PRE_INC
and canonical symbolic 9-bit pointers at all four positions.
The rejected forms remain rejected and are not counted as
successful executions. The guest subset uses both PDP-6 integer
ABIs and independent masked/signed result and preservation
oracles. It does not assert ordered memory-request equivalence.

The natural context scanner initially counted unannotated
instructions following a DPB as part of that DPB. Actual
final_scan_insn printer entry/exit offsets identify the separate
LDB calls. Trace instrumentation preserves exact ordinary
assembly output; 272 calls were measured on v276. The v277
natural outputs are identical, not fresh simulator evidence.
Special metadata-dependent reconstruction and history-sensitive
store branches still require review. The old 24 natural cells
include four initially failed header-dependent compilations
which were corrected on the unchanged v276 compiler. No
compiler defect was inferred from these harness errors.

Private work: HOME/tmp/gcc-byte-memory-v277.Z74Pnu1Z.
Compiler SHA256: 373ce37d744683358c829ed65e847c7709f3f48d3f9839d9705e3b9706fa3f4e.
