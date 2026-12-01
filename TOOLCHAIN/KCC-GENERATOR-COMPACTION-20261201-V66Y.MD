# KGEN 56K text milestone (v66y)

The requested linked TEXT ceiling is 57344 36-bit words. This
increment targets KGEN only, starting from the v66x candidate.
No optimizer, target, language mode or ABI feature is disabled.
KIR and KPCODED32 are unchanged.

## Compaction

- Consolidate the register increment/decrement paths in CCGEN2,
  retaining prefix/postfix allocation order, byte-pointer IBP
  profitability, early-CPU negative adjustment, scratch AC16,
  volatile fences and the original scalar operations. Memory and
  VLA paths retain their existing handling.
- Factor repeated packed scalar offset and lvalue predicates.
  Recognize the same 073/075/076/077 markers; exclude the 074
  aggregate marker. Keep dynamic pointer dispatch distinct.
- For KGEN, use shared functions for register-object and DImode
  classification instead of repeating their compound macros.
  The original full predicates and null-type check are retained.
  Other phases retain the original macros. This reduces text at
  the cost of possible compiler-side call overhead; native timing
  and peak stack use have not yet been measured.

The first consolidation reduced KGEN text to 57849 words (-80).
The complete candidate reduces it by another 695 words.

## Linked section measurements

All values are decimal 36-bit words, measured on the normal
PDP-6 native bootstrap build. Temporary section-instrumented DLINK
relinks match the normal DXRs byte for byte. All five named DXRs
pass dxrcheck; KCC and KCPP are identical copies.

| Phase | v66x text | v66y text | Data | BSS | Static |
| --- | ---: | ---: | ---: | ---: | ---: |
| KCC/KCPP | 32843 | 32843 | 794 | 3125 | 36762 |
| KPARSE | 60510 | 60510 | 1075 | 2283 | 63868 |
| KGEN | 57929 | 57154 | 886 | 1433 | 59473 |
| KOPT | 25455 | 25455 | 765 | 3805 | 30025 |

KGEN TEXT is 190 words below 56K. Its static total is 1967 words
below the hard 60K limit, but 2129 above the preferred static
56K target. Overall runtime fit is not established by linked
section sizes. Compared with v66u, KGEN has lost 1877 text words.
No other phase's sections grow in this increment.

## Verification

The new PDP10-testkit test-kcc-generator-compact-v66y.py runs eight
existing semantic fixtures on PDP-6, KA10, KI10 and KS10, with -O
and -n. All 64 actual split-pipeline guest executions pass. All
64 assemblies are byte-identical to v66x for the same KIR input.
The fixtures cover register prefix updates, byte-pointer decrements,
Boolean fields, wide fields and comparisons, packed tag layout and
casts, and VLA parameter bounds. The initial test harness failed
to resolve the wide comparison fixture's relative source include;
the corrected harness includes the original codegen bodies intact.

Full phase byte-identity gate PASS: 138 input/mode cases, 24
separate-TU executions, 24 identifier and 24 UCN linkage profiles,
180 constraint and 40 translation-limit diagnostics. Native
compiler execution, peak memory, timing and fresh full-matrix
verification remain open. No installation or commit is implied.

Evidence: relative to TMPDIR, kcc-balance-v66y.Gd5Kpi
(native-second-v66y.log, *-final-v66y.dxr and map files,
compact-final-v66y.log, identity-v66y.log).

The requested KGEN TEXT milestone is complete. Further phase
relocation is outside this increment.
