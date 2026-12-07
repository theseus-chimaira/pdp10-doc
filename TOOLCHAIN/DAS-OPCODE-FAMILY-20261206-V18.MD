# DAS V18 native opcode family decoder

2026-12-06. Representation and stage-lifetime optimization, not
an ISA extension. The host and legacy phase tables remain
unchanged. 390 main and 24 extra names share 157 descriptors
(151 short entries plus six six-letter exact exceptions).
75 complete families. Each short word combines right-aligned
five-bit alphabet key and eleven-bit descriptor. Bit 10 marks
a family; aligned base leaves low two bits for family class.
Bit 9 retains nonbase except for test families, where it holds
the low opcode bit. Nonrounded floating L/M/B is distinguished
from rounded I/M/B by the existing nonbase/opcode bits.
A 32-word suffix table provides three-bit offsets, zero for
invalid suffix. LE/GE are checked separately. Only complete,
disjoint family expansions are encoded; remaining names are
exact exceptions. No new names or relaxed syntax. Separate
fixed-AC aliases and I/O dispatch remain. Layout uses the
same five-bit key for ordinary names and I/O membership.

Native resident/prepare/setup no longer compile the old
opcode tables. V17 resident labels das_op_compact (364),
das_op_six (26), das_op_info_six (9) were unreferenced
in the resident stage. Explicit stage lifetime guards remove
399 words, without requiring an unproven linker optimization.

| Words | V17 | V18 |
| --- | ---: | ---: |
| Resident image | 2466 | 2067 |
| BSS incl window | 10830 | 10755 |
| Window | 10299 | 10224 |
| Protected tail | 273 | 273 |
| Layout | 10019 | 9948 |
| Cold | 9958 | 9887 |
| Emit | 10149 | 9960 |
| Bundle | 41672 | 40354 |
| Stack | 1024 | 1024 |
| Logical extent incl origin 16 | 14336 | 13862 |
| User VM | 14336 | 14336 |
| Direct peak incl U-area 328 | 14664 | 14664 |

Layout plus protected tail 10221, three words spare.
474 logical words saved, no new physical allocation step.
550 more to 13312 logical with unchanged stack.

## Qualification

Frozen V17 policy oracle, 414 names. Generator proves disjoint
exact expansion; actual C decoder 200495 key comparisons,
layout classifier 105144 case/near-miss comparisons incl
all 457 names. These are compatibility regressions, not a
hardware ISA oracle. Existing historical v1877 differences:
ADJBP 0133 -> 1133, ADJSP 0105 -> 1105, XMOVEI 1201 -> 1415
(10-bit descriptors; first two nonbase changes, last opcode
change). Predate V18; retain existing behavior. Independent
P3 policy reconciliation remains open.

SIMH/D6FS on clean DAIMOS 5ddb81d3 plus prior packaging;
all kernel maps and exact native pairs verified. 98/98 probes:
4 opcode, 21 standard, 10 startup, 63 stress. V17 baseline
opcode 4/4. The 439-word opcode fixture independently
encodes all ordinary/extra names, selected aliases/I/O,
invalid suffix symbols and relocation map. Both DXR/DOBJ
outputs match frozen host word for word. 17 observed V18
exits: opcode 2 max stack 634, standard 10 max 727,
startup 5 max 1011, all direct peak 14664 and bad=0.
Stress plain functional tests only. No universal peak bound.

| Workload | V17 user instructions | V18 user instructions |
| --- | ---: | ---: |
| Opcode DXR | 16107179 | 16012111 |
| Opcode DOBJ | 16116623 | 16021508 |
| Standard ten assemblies | 35895566 | 35553650 |

Instruction-boundary counts, not elapsed time/cycles.
Final regular source rebuild byte-identical to tested pair;
host binary unchanged, strict 14336 gate retained.
No commit, installation, ABI/KCORE or TSFS/DTFS tests.

Next audit: single-definition native memmove regions
(82 words in layout/cold/emit/finish), literal_operator
in emit (59 words). Verify closure and measure guarded
build before adopting. No section cutting.

Evidence: /home/theseus/tmp/das-op-family-20261206-v1.2B3qBJ
candidate-v1/v2/v3 and build-v1/v2/v3 (size experiments),
candidate-v4/build-v4, final-native-v18, qualified-v18-v1.txt,
opcode-v17/v18, regression-v18, startup-v18, stress-v18,
decoder-check-v2/v3, membership-check-v1, generated-table-v1.txt.
Testkit tests/validation/das-op-family-20261206-v1.

SHA256:
das.c: cc90b3ef3f7c098cb27bca18a5d5f6e3ab1057ac8d57617c3de1bd770ba0296a
Makefile: c924f2e852e19355aee2519e7148a7bae65a9635c12de557f093e60ce6c33338
/home/theseus/tmp/das-op-family-20261206-v1.2B3qBJ/final-native-v18/das.dxr: da69c9e795156fdf4fb13a791e33f7143312b414ceed37cd49ed9d86996a8c67
/home/theseus/tmp/das-op-family-20261206-v1.2B3qBJ/final-native-v18/DOVL02: 895f5f99cd88ddc00941dba24323fb31d66911eba47bc7e0682496e2a44956ea
