# PDP-6 GCC Phase H: volatile packed halfwords V910

2026-12-09. V898 replaces dynamic word-mask lowering for volatile
18-bit byte-aligned fields in the existing local native packed pointer
path, Type 166 and Os only. The canonical 9-bit selector P=0 denotes
crossing. Otherwise preserve P/Y, subtract 9 from P, set S=18 and use
the existing nativehi LDB/DPB. Crossing uses the existing constant
physical slice helpers at position 27. I/X are discarded as in the
original physical word path. Keep signed extension and assignment value;
no ABI, source workload, runtime or global flag change.

| PDP6 ABI71 mixed-align Os | V894 | V898 | KCC |
| --- | ---: | ---: | ---: |
| Resident words | 1079 | 1032 | 1057 |
| AAP ticks | 3964521 | 3567091 | not remeasured |
| Stack peak words | 11 | 10 | not remeasured |

V898 full H: 1008 exact, 12 fresh independently linked and dual-model
passes, four exact reused passes. All 16 changed cells faster; 12
smaller, four lower stack, no absolute size/time/stack regressions.
Mixed-align -47 words/profile; packed-di and packed-pair-access -16
each/profile; packed-di-roots same size but faster. -316 summed words
across repeated profiles, not one image. H ranks unchanged O1 256/0/0,
O2 92/12/152, Os 202/34/20. All 80 comparable Os images now smaller
than optimized KCC; O1 comparison unchanged 80/80 faster, 75/80 smaller,
KCC lower stack19. V890 O1 label inventory still exact (73 KCC shorter).

V895 initial mode guard never selected the path because the caller uses
SImode. V896 corrected guard but exposed a noncanonical mask CONST_INT
ICE in the trial. V897 normalized target-width constant and saved11
words/profile. V898 tests P directly, avoids physical-coordinate
construction on noncrossing path, saves47. No rejected variant installed.
V899 tests signed/unsigned values, all four unknown native byte positions,
assignment truncation and every neighboring byte. First fixture lacked
__test_exit; corrected before V900. V900/V906 32 AAP/SIMH passes each.
V902/V907 reuse the existing V202 observer and V60A native DPB policy;
1792 marked intervals and 3080 requests each, no extra or reordered
word access. Os uses one combined RMW per owned partial word rather
than separate read and write. No new observer or physical calibration.

V901 462 extra G objects exact. V903 clean runtime and all 11 generated
files exact; V904 1024 H and V905 462 G objects exact to candidate.
V908 promotes only cc1; 16 exact postinstall objects and freestanding
selector PASS. V909 eight registered SIMH cells PASS. Source commit
e48c69921bbae1031a518e3156097b4440c2e0e8, not pushed.
cc1 SHA256 9ebace00855f5e3efd5f0780a2367a7cb1032e8cb8288b996ddd7149a9ae902c.

Remaining: O1 resident deficits in addressed-stack-parm, mixed-align
and base packed-volatile-array; stack differences, strict internal
O2/Os ranks and ties; V814 and other unpromoted candidates. No isolated
physical rollover or new non-PDP6 qualification. Phase H remains open.

Manifest PDP6-GCC-PHASE-H-VOLATILE-HALFWORD-20261209-V910.json.
SHA256 1acb4db524a2fb8b77cd3a76bae4dc6865e78377ece41280cefe11b103c6cf70.
