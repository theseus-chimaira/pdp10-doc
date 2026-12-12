# KCC PDP-6 compatibility and near misses V665

2026-12-09. V657 reproduced the stack-narrow-array-v1 host crash with
and without optimization. gincdec calls codek4(P_IBP, 0, ra); codek4
unconditionally called vrstoreal on a null AC operand. V658 makes the
same null-AC distinction as code4 while preserving the index VREG.
Both original failing cells pass AAP and SIMH. All 80 previous passing
KCC objects are exact. V659 two unoptimized dual-emulator passes;
V661 activates the existing unchanged fixture in PDP6 base/native
KCC matrix columns, four opt/noopt SIMH passes. The first unregistered
V660 sweep selected zero cells and is not acceptance evidence.
V662 rebuilds eight freestanding archives, all byte-identical; 27/30
runtime source/archive files exact, three assembly spelling differences.
V663 promotes host KCC only, with backup and rollback, four postinstall
passes. Native phase binaries and other CPUs not requalified.
Source commit 7ce790fa2d533131d7a2d0119a2fcdd6172567ca, not pushed.

## Remaining compatibility limits

| Classification | Native71 cells | Families |
| --- | ---: | ---: |
| GNU complex syntax/types | 16 | 8 |
| GNU machine mode(QI) | 2 | 1 |
| Packed wide integer members | 8 | 4 |
| Packed float members | 6 | 3 |
| Packed double members | 10 | 5 |
| Member packed/aligned layout failure | 4 | 2 |
| Member packed/aligned layout mismatch despite pass | 2 | 1 |
| Passing comparison candidates | 80 | 40 |

42 compile gaps, four guest failures, 82 guest passes (two layout
mismatches excluded). Other 128 raw72 groups are not comparable.
The 80 remaining candidates all favor GCC O1, median 46.71 percent
model-time reduction, but semantic equivalence review remains open.
The unsupported complex/mode/packed-type combinations do not warrant
silent workload rewriting or implementing complex types.

All diagnosed compile-gap families (omit common gcc/pdp6 prefixes):

- Complex: packed-unaligned-complex-v1, packed-complex-words-v1,
  packed-pair-embedded-v204, packed-pair-parameter-v204, sc-dynamic,
  sc-root-fixed, sc-root-fixed-parameter, sc-root-parameter.
- Machine mode: packed-qi-array-v1.
- Packed wide integers: packed-di-roots-v199, packed-di-v199,
  packed-element-address-v204, packed-transactions-v202.
- Packed float: packed-sf-param-v197, packed-sf-v197,
  packed-sf-volatile-v197.
- Packed double: packed-mixed-pair-v195, packed-mixed-pair-words-v195,
  packed-pair-access-v198, packed-param-pair-v196, packed-volatile-pair-v196.

Member packed/aligned: packed-pointer-words-v60c and
packed-double-words-v60d fail sizeof because sdeclmem retains natural
word alignment; member-level SF_PACKED is not applied to placement.
The packed-union-identifier-v1 fixture passes its value-only checks,
but KCC stores a word-aligned pointer and GCC stores it in two halves.
Exclude these two cells from performance acceptance, not just failures.
Missing diagnostic for unsupported member layout is a separate open
compiler issue. Do not blanket reject all member attributes without
examining existing fixtures or claim the missing feature is implemented.
The older freestanding C99 policy describes other non-goals (complex,
nested functions/trampolines, GNU zero-length arrays/empty structures,
block-local labels, VLA struct members, initialized flexible array
members, machine modes, GNU89 inline; optional weak/alias, extended
asm and over-alignment). The current ccattr-v63r.h explicitly rejects
alias, common, constructor, destructor, dllexport, dllimport, mode,
nocommon, section, used, visibility, weak. It recognizes and ignores
always_inline, cold, const, deprecated, format, format_arg, hot,
malloc, pure, unused, warn_unused_result. Do not conflate ignored
optimization hints with demonstrated semantic equivalence.

## Near misses (PDP6 native71; base measurements identical)

| Fixture | GCC O1 ticks | KCC ticks | GCC reduction | GCC/KCC resident words | GCC/KCC stack words |
| --- | ---: | ---: | ---: | ---: | ---: |
| wide-bitfield-static-v60b | 383581 | 388232 | 1.198% | 600/608 | 2/1 |
| indirect-record-index-v1 | 2125964 | 2215494 | 4.041% | 802/858 | 4/6 |
| bitfield-cast-promotion-v1 | 1813773 | 1974473 | 8.139% | 834/914 | 18/4 |
| packed-volatile-param-v188 | 5874457 | 6794921 | 13.546% | 637/678 | 8/10 |

V664 binds the 8 near-miss cells to V588/V589 profile records and
reconciles all per-opcode delta ticks. <=15 percent is diagnostic,
not a tolerance. Static wide bitfields are a very short self-check
(49/52 steps); investigate low priority and account for startup.
Indirect-record-index has 310/304 steps, yet GCC is faster. KCC's
HLRE/HRRZ/HRRM/HRRE replace GCC's pointer construction and LDB/DPB
in several functions; useful lowering reference. KCC retains several
copies and an AC16 frame in mixed_address, worth independent review.
Bitfield-cast-promotion uses 18 GCC stack words vs four in KCC;
inspect unsigned division and register lifetimes on both sides.
Packed volatile parameter: KCC uses 9-bit chunks (DPB/IDPB,
LDB/ILDB) where GCC uses 27+9 split fields and word shifts, as well
as differing aggregate call homes. Consider shared word-boundary
split lowering only with exact volatile access and alias guarantees.
Across remaining 80 candidates KCC has 18 smaller resident images
and 19 lower stack peaks. For example PDP6 ABI71 scalar-domain-v172
uses 226 fewer resident words in KCC; ac0-crossword-v186 uses 181
fewer. Study KCC as a source of ideas for GCC, not to artificially
weaken either compiler. No additional optimization patch installed.

Manifest PDP6-GCC-PHASE-H-KCC-COMPATIBILITY-20261209-V665.json
SHA256 d0e413ab2b723e8b3b087e140b870eaeae9d4a828b55cc2b4564d96f615ba01e.
