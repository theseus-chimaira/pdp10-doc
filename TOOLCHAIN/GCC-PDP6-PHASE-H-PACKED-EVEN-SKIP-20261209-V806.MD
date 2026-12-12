# PDP-6 GCC Phase H: packed even-slot skip V806

2026-12-09. V792 diagnostic trials of existing optimization flags did
not resolve the V782 Os rank deficit. No global policy change adopted.
V793 combines the qualified coordinate candidate with a compact native
same-word field access in Os. For a known even byte displacement the
physical residual is either zero or 18 bits. If the entire lower field
fits in a halfword, both possible positions fit in the same word.
Two complementary TRNN/TRNE skips select one LDB or DPB, avoiding
explicit branches. Whole-word MEM input/output preserves conservative
alias and volatile semantics. Load early-clobber prevents overlap with
selector or effective address. Other positions use existing constant
physical slices or dynamic masks. O0 unchanged.

| PDP6 ABI71 mixed grid | V791 words | V793 words | V793 ticks | Stack |
| --- | ---: | ---: | ---: | ---: |
| O1 | 1544 | 1121 | 688687440 | 15 |
| O2 | 1459 | 1043 | 515475948 | 18 |
| Os | 1451 | 1039 | 581997011 | 17 |

V793 1012 exact, 8 fresh passes, 4 reused exact passes. Twelve smaller,
faster and lower-stack programs; -5012 words summed across profiles.
Os restores all four V782 rank deficits; O2 improvements preserved.
V794 332 exact assemblies and 130 object identical. V795 existing
V776 boundary 32 guest passes. V802 additional signed18/signed1/
unsigned17 and neighbor18 fixture, independent byte oracle, index
side effects and both halfword positions: 32 guest passes.
V796 clean build runtime byte-identical; all 11 generated files
candidate-exact (9 changed vs V791). V799 1024 H and V800 462 extra G
exact. V801/V803 64 production guest passes. V804 installed cc1 only,
12 postinstall exact, freestanding selector PASS. V805 new fixture
registered and 8 regular SIMH passes. Commit bf85b5ce637e89b42ef393f5fc56abded7e4c0a6, not pushed.

H ranks O1 256/0/0, O2 92/12/152, Os 198/34/24. 34 ties and 54 small
wins remain. V797 refresh: 814 matched labels, 694 GCC shorter,
22 ties, 98 KCC shorter (was110). GCC O1 faster in all 80 comparable
cases; KCC smaller12 (was14), lower stack19. Text counts for triage,
not proof of layout equivalence. KCC and original host tools unchanged.
No new isolated physical rollover or non-PDP6 qualification.
Next examine ac0-crossword, mixed-stride and addressed-stack-parm.
Phase H open.

Manifest PDP6-GCC-PHASE-H-PACKED-EVEN-SKIP-20261209-V806.json
SHA256 9bb4ea1e4498d701a9955923de9897b8de967d8483f8e72d11a207e3925952d6.
