# KCC v62c: exact target floating constants

Date: 2026-11-28. KCC: 6a2a988. Testkit: b5c30099. Based on v62b (83747c9).

## Representation and evaluation

N_FCONST now carries the canonical target image as two INT words in the existing node union. Single precision uses the high word and a zero low word. Double precision uses the 62-bit fraction and the copied low-word sign. Lexer constants use the same representation. KIR2 carries exactly two words for a floating node, without child links; the reader validates the payload length and rejects KIR1. KPCODE3 is unchanged. KPARSE and KGEN must be rebuilt together.

The lexer parses decimal and hexadecimal constants using integer operations, preserving guard and sticky information. Decimal conversion uses 27 base-10^9 limbs (22 fractional, five integer), retaining 198 decimal places and a sticky tail. This covers the relevant binary rounding boundaries under the current exponent policy. There is no per-node allocation or persistent parser buffer. Hexadecimal input retains 62 significand bits and guard/sticky information. Strict C89 still rejects hex floating constants.

The evaluator implements signed magnitude unpacking, comparison, negation, casts, addition/subtraction with a split guard accumulator, multiplication using 31-bit partial products, and restoring division. Single precision is rounded directly, not via a rounded double result. Native 71-bit arithmetic suffices; no host 128-bit type is required. Literals/casts use nearest-even. Software double arithmetic retains nearest-even on PDP-6/KA10. KI10 DFDV truncates, as specified by DEC's 1982 Processor Reference Manual, sections 2-23 through 2-25 (https://bitsavers.trailing-edge.com/pdf/dec/pdp10/1982_ProcRefMan.pdf). Native double arithmetic on later profiles uses magnitude ties-away; existing single-precision instruction rounding policy is retained.

The evaluator uses exact target zero and unit comparisons and one-word integer conversions. Constant emission passes the canonical words directly to the v62b backend. Existing internal host converters for exact small operands remain where needed. Arithmetic code is in cceval.c, not ccoututil.c, avoiding its inclusion in native KGEN/KOPT.

## Split-phase symbol ownership correction

The unoptimized regression exposed a pre-existing KGEN crash on runtime helper creation: symtail was null after the memory-saving KIR root initialization. The allocator now adopts the reader's existing root and releases its generated symbols before imported module symbols are freed. No second dummy root is allocated. This fixes the tested runtime conversion helper path, not a general redesign of symbol interning. The manual execution harness required the existing signed and unsigned conversion runtime members in addition to the double arithmetic helpers.

## Verified results

- Exact rational oracle: 1691 constants per profile/mode, six architecture profiles, both optimization modes: 20292/20292. Final integrated binary tested.
- Native arithmetic core extracted from production source, compiled and executed on simulated PDP-6: 976 cases per mode, 1952/1952. Final repeat passed.
- New semantic fixture: v62b 0/22, v62c 22/22.
- Original 990127-2.c: 11/22 to 22/22. Initial candidate missed KI10; corrected the documented truncation rule.
- Floating guard replay: 906 cells, 882 runtime passes, 18 compile-only successes, six unchanged policy failures.
- Historical replay: 1042 cells, 892 passes, 84 compile failures, 66 run failures. Exact failure identities unchanged.
- Runtime replay: 416 cells, 336 passes, 68 run failures, 12 timeouts. Exactly 11 failures removed, all 990127-2.c; no added failure identities.
- Four final KCPP/KPARSE/KGEN/KOPT executions on PDP-6: both modes of v62b and v62c fixtures pass. Unoptimized assembly matches integrated assembly byte-for-byte. Raw KIR2 inspection confirms a low continuation bit of one, zero child references, 20 floating records in the unoptimized fixture. Obsolete magic and malformed payload length both rejected (exit 1).

## Native footprint

Cross-compiled/assembled object sizes using the same installed v62b compiler, revision-specific headers. Text words:

| Unit | Before | After |
|---|---:|---:|
| cceval | 7450 | 8859 |
| cclex | 4023 | 3925 |
| cccode | 7326 | 7325 |
| ccgen | 5471 | 5471 |
| ccgen2 | 26360 | 26340 |
| ccstmt | 9420 | 9378 |
| ccnode | 634 | 634 |
| cckirwrite | 2803 | 2762 |
| cckirread | 2416 | 2388 |
| ccsym-gen | 3138 | 3160 |

Sum of measured changed objects: +1201 text words; integrated changed objects +1248 text words. Lexer initialized data -2 words; measured BSS unchanged. These are object sizes, not linked phase sizes or peak RAM. Parser temporary digit array is 27 words. Per-node storage does not increase.

## Installation and evidence

Evidence: $HOME/tmp/kcc-exact-fp-v62c.6y6JGI. Installed archive: install-v62c/local.tar.gz (SHA256 efdf811d6a3211e41868de344bd869cf2238e9c59e9a6c7c0d3cfa3d2d8a7f5e). Installed $PDP10_PREFIX/bin/kcc SHA256 9bb03490fc0599974c2cea9848a40ff8307f3a4c945b19238f3a9dc3b6f98199; byte-identical to final tested candidate. Previous binary preserved in install-v62c/previous-kcc-v62b. Runtime libraries unchanged.

## Remaining limits

The prior exponent <= 0 flush-to-zero policy remains. Complete exponent-boundary behavior, arithmetic status flags, out-of-range conversions, wide integer/FP constant casts, and exhaustive hardware rounding behavior are not established by these tests. Wide casts retain their runtime path. Historical non-DAIMOS native formatting is not verified. Native lexer was cross-compiled but not executed as a complete self-hosted parser. Native phase executables have not been installed or fully self-hosted. Peak RAM, timing, linked sizes and full test matrix remain unmeasured. Next: investigate loop-3b optimized timeouts and large index failures, then native phase sizing and self-hosting.
